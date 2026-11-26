---
tags:
  - seed
aliases:
  - 로키
  - Grafana Alloy
  - LogQL
created: 2026-11-25
---

Loki는 "로그 본문 전체를 색인하지 않고, 라벨(어느 컨테이너·어느 서비스의 로그인지)만 색인해서 싸고 가볍게 로그를 모아 두고, LogQL로 골라 보게 해 주는" 로그 저장소다. 로그를 Loki까지 실어 나르는 수집기는 *Grafana Alloy*를 쓴다. 숫자(메트릭)는 [[Prometheus]], 화면은 [[Grafana]] 노트에 있고, 메트릭과 로그가 왜 둘 다 필요한지는 [[Prometheus]] 노트 0-2에 정리했다.

# 0. 왜 필요한가
`docker logs m2m-backend`로도 로그는 볼 수 있다. 하지만:
1. 컨테이너가 여러 개(백엔드, MySQL, 프론트)면 터미널을 여러 개 열어 시간을 맞춰 가며 봐야 한다.
2. 컨테이너를 다시 만들면 이전 로그가 사라진다.
3. 부하 테스트 2분 동안 쌓인 수천 줄에서 "Deadlock"만 골라 세기 어렵다.

Loki에 모아 두면 *Grafana 한 화면에서, 원하는 시간대의, 원하는 서비스 로그를, 문자열로 걸러서* 볼 수 있다. 실제로 이 프로젝트의 동시 주문 테스트에서 실패 25건 중 23건이 `Deadlock found when trying to get lock`이라는 걸 Loki 질의 한 줄로 찾았다.

# 1. 동작 원리

## 1-1. 라벨만 색인한다
```
스트림(stream) = 라벨 조합 하나       예) {service="backend", container="m2m-backend"}
   └─ 그 스트림의 로그 줄들을 시간순으로 묶어 압축(chunk)해서 저장
```
Loki는 Grafana Labs가 만든 "로그계의 Prometheus"다. 기존에 로그 수집에 널리 쓰이던 *Elasticsearch(ELK 스택)*와 비교하면 이해가 빠르다.

| | Elasticsearch (ELK) | Loki |
| --- | --- | --- |
| 색인 대상 | 로그의 *모든 단어*(full-text indexing) | *라벨(메타데이터)만* — 컨테이너 이름, 서비스, 로그 레벨 |
| 본문 저장 | 색인과 함께 저장 | 압축해서 싼 스토리지(로컬 파일, S3)에 통째로 |
| 검색 | 본문 어떤 단어로든 빠름 | 라벨로 좁힌 뒤 본문을 훑으며 거름 — 넓게 찾으면 느릴 수 있음 |
| 자원·비용 | 색인 계산과 저장 공간을 많이 씀 | 훨씬 가볍고 운영 비용이 낮음 |

이건 [[Redis]] 노트의 "일관성을 조금 포기하고 성능·비용을 챙긴다", [[Docker]] 노트의 "컨테이너는 VM보다 기능은 적지만 훨씬 가볍다"와 같은 결의 선택이다. *"완벽하게 다 되는 것"보다 "이 프로젝트 규모에 필요한 만큼만, 훨씬 싸고 가볍게"*를 택한 것이다.
- 결론: *라벨로 최대한 좁히고 → 본문 필터는 그 다음*에 거는 것이 빠른 질의다.

> [!warning] 라벨에 넣으면 안 되는 것
> [[Prometheus]]와 같은 카디널리티 문제가 있다. `userId`, `orderId`, 요청 ID처럼 값이 무한히 많은 것을 라벨로 만들면 스트림이 폭발한다. 이런 값은 본문에 두고 필터(`|= "orderId=22"`)로 찾는다.

## 1-2. 전체 흐름
```
[backend / mysql / frontend 컨테이너] ── stdout, stderr ──▶ Docker
                                                            │ (docker.sock 으로 읽음)
[MySQL slow.log 파일] ──────────────────────────────────┐   │
                                                        ▼   ▼
                                                     [Grafana Alloy] ── push ──▶ [Loki :3100] ◀── LogQL ── [Grafana]
```
- Prometheus와 반대로 *수집기가 Loki로 밀어 넣는(push)* 구조다.
- *수집 에이전트가 따로 필요한 이유*: Loki는 로그를 받기만 하는 저장소라, 서버·컨테이너의 로그 파일이나 `docker logs` 출력을 실어 나르는 별도 프로그램이 있어야 한다. 이 에이전트가 각 로그를 계속 tail(꼬리 읽기)하면서 Loki로 전송한다.
- *Alloy*: Grafana Labs의 통합 수집기. 예전에 많이 쓰던 *Promtail*은 지원이 종료되는 추세라 Alloy를 썼다. 역할은 같다.

# 2. Spring Boot 쪽 설정

## 2-1. 방법 A (이 프로젝트): 의존성 없음, 표준 출력 그대로
Spring Boot는 기본적으로 로그를 *콘솔(stdout)*에 찍는다. 컨테이너로 띄우면 Docker가 이 출력을 저장하고, Alloy가 Docker에서 읽어 간다. 그래서 *백엔드에는 아무 의존성도 추가하지 않았다.*

- 장점: 앱 코드가 Loki를 전혀 몰라도 된다. Loki가 죽어도 앱은 영향이 없다.
- 단점: 맥에서 IntelliJ로 띄운 백엔드는 Docker 컨테이너가 아니라서 수집되지 않는다. 부하 테스트는 Docker 백엔드(`--profile full`)로 한다.

부하 테스트 중에는 SQL 로그가 초당 수백 줄씩 쌓여 Loki와 결과를 덮기 때문에, Docker 백엔드에서는 끈다.
```properties
spring.jpa.show-sql=${SHOW_SQL:true}   # docker-compose 에서 SHOW_SQL=false
```

## 2-2. 방법 B (참고): 앱이 Loki로 직접 전송
Docker 없이 띄운 앱의 로그도 보내고 싶다면 Logback appender를 붙인다.
```gradle
// 버전은 Boot 관리 대상이 아니므로 직접 명시해야 한다. Maven Central 에서 최신 버전을 확인해 넣는다.
implementation 'com.github.loki4j:loki-logback-appender:<버전>'
```
`src/main/resources/logback-spring.xml`
```xml
<configuration>
  <include resource="org/springframework/boot/logging/logback/base.xml"/>
  <appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
    <http><url>http://localhost:3100/loki/api/v1/push</url></http>
    <format>
      <label><pattern>service=backend,level=%level</pattern></label>
      <message><pattern>%d %-5level [%thread] %logger{36} - %msg%n</pattern></message>
    </format>
  </appender>
  <root level="INFO"><appender-ref ref="CONSOLE"/><appender-ref ref="LOKI"/></root>
</configuration>
```
- 장점: 어디서 띄우든 로그가 간다. `level` 같은 라벨을 앱에서 붙일 수 있다.
- 단점: 앱이 Loki 주소를 알아야 하고, 의존성과 설정이 늘어난다.
- Spring Boot는 이 라이브러리의 버전을 관리하지 않아서, [[Prometheus]] 의존성과 달리 버전을 직접 적는다.

> [!note] 구조화 로그(JSON)
> 로그를 JSON으로 찍으면 Loki에서 `| json`으로 필드를 꺼내 거를 수 있다. Spring Boot 3.4부터는 `logging.structured.format.console=ecs` 한 줄로 되지만, 이 프로젝트는 3.3이라 쓰지 않았다.

# 3. Loki · Alloy 설정 (이 프로젝트)

## 3-1. Loki: `monitoring/loki/loki-config.yml`
```yaml
auth_enabled: false            # 로컬: 멀티테넌트 인증 끔
server:
  http_listen_port: 3100
common:
  storage:
    filesystem:                # 운영에선 S3 같은 오브젝트 스토리지
      chunks_directory: /loki/chunks
schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb              # 라벨 색인 형식 (현재 권장)
      schema: v13
limits_config:
  retention_period: 168h       # 7일 보관
compactor:
  retention_enabled: true      # 보관 기간 지난 로그 삭제
```

## 3-2. Alloy: `monitoring/alloy/config.alloy`
Alloy 설정은 *컴포넌트를 선으로 잇는* 방식이다. 앞 컴포넌트의 출력을 `forward_to`로 다음 컴포넌트에 넘긴다.
```
discovery.docker ─▶ discovery.relabel ─▶ loki.source.docker ─┐
                                                              ├─▶ loki.write ─▶ Loki
local.file_match ─▶ loki.source.file ─▶ loki.process(multiline)┘
```
```alloy
// 1) Docker 에 떠 있는 컨테이너 목록을 찾는다
discovery.docker "containers" { host = "unix:///var/run/docker.sock" }

// 2) 컨테이너 메타데이터를 라벨로 바꾼다
discovery.relabel "containers" {
  targets = discovery.docker.containers.targets
  rule {   // "/m2m-backend" → container="m2m-backend"
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
  rule {   // compose 서비스 이름 → service="backend"
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service"
  }
}

// 3) 각 컨테이너의 stdout/stderr 를 읽는다
loki.source.docker "containers" {
  host          = "unix:///var/run/docker.sock"
  targets       = discovery.relabel.containers.output
  relabel_rules = discovery.relabel.containers.rules
  forward_to    = [loki.write.local.receiver]
}

// 4) MySQL 슬로우 쿼리 로그 파일. 한 건이 여러 줄이라 "# Time:" 기준으로 묶는다
local.file_match "mysql_slow" {
  path_targets = [{"__path__" = "/mysql-data/slow.log", "job" = "mysql-slow", "service" = "mysql"}]
}
loki.source.file "mysql_slow" {
  targets    = local.file_match.mysql_slow.targets
  forward_to = [loki.process.mysql_slow.receiver]
}
loki.process "mysql_slow" {
  stage.multiline { firstline = "^# Time:" }
  forward_to = [loki.write.local.receiver]
}

// 5) Loki 로 전송
loki.write "local" { endpoint { url = "http://loki:3100/loki/api/v1/push" } }
```
docker-compose에서 Alloy에 두 가지를 *읽기 전용*으로 마운트한다.
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock:ro   # 컨테이너 로그 읽기
  - mysql-data:/mysql-data:ro                       # MySQL 데이터 볼륨 안의 slow.log
```

## 3-3. MySQL 슬로우 쿼리 로그
`docker-compose.yml`의 mysql `command`에 추가했다.
```yaml
- --slow-query-log=ON
- --slow-query-log-file=/var/lib/mysql/slow.log
- --long-query-time=0.1        # 0.1초 이상 걸린 쿼리 기록
```
한 건은 이렇게 생겼다(동시 주문 테스트 때 실제로 잡힌 것).
```
# Time: 2026-11-25T02:35:37.766673Z
# User@Host: meat-to-meat[meat-to-meat] @  [172.18.0.7]  Id: 15
# Query_time: 0.111871  Lock_time: 0.111330 Rows_sent: 0  Rows_examined: 0
insert into order_item (create_at,order_id,order_price,product_id,quantity, ...) values (...);
```
| 필드 | 의미 | 튜닝에서 보는 법 |
| --- | --- | --- |
| Query_time | 전체 실행 시간(초) | 0.1초 이상만 기록되므로 이 값 자체가 튜닝 대상 목록 |
| Lock_time | 락을 기다린 시간 | 위 예처럼 Query_time ≈ Lock_time이면 *쿼리가 느린 게 아니라 락 경합* |
| Rows_examined | 읽은 행 수 | Rows_sent보다 훨씬 크면 인덱스를 못 타고 많이 훑은 것 |
| Rows_sent | 돌려준 행 수 | |

# 4. 로그 보는 법

## 4-1. Grafana에서
- 대시보드 아래쪽 "로그 (Loki)" 줄: 백엔드 에러 로그, MySQL 슬로우 쿼리.
- *Explore → 데이터 소스 Loki*: 직접 질의. *Label browser* 버튼을 누르면 쓸 수 있는 라벨(`service`, `container`, `job`)과 값 목록이 나온다. 처음엔 여기서 골라 보면 된다.
- 위쪽 그래프에서 구간을 드래그하면 로그 패널도 그 시간대만 보여 준다.

## 4-2. LogQL 문법
```logql
# 1) 스트림 고르기 (라벨) — 반드시 하나 이상 필요
{service="backend"}
{container=~"m2m-(backend|mysql)"}          # 정규식

# 2) 줄 필터 (본문)
{service="backend"} |= "Deadlock"           # 포함
{service="backend"} != "actuator"           # 제외
{service="backend"} |~ "(?i)(error|exception)"   # 정규식, (?i)=대소문자 무시

# 3) 슬로우 쿼리 중 특정 테이블
{job="mysql-slow"} |= "order_item"

# 4) 지표로 바꾸기 — 1분마다 Deadlock 몇 건?
sum(count_over_time({service="backend"} |= "Deadlock" [1m]))

# 5) 파서로 필드 꺼내기 (로그가 key=value 형식일 때)
{service="backend"} | logfmt | level="ERROR"
```
라벨 `{}`로 스트림을 좁히고, `|=`, `!=`, `|~`로 본문을 거르고, `count_over_time` 같은 함수로 숫자로 바꾸는 3단계 구조다. PromQL과 모양이 닮았다.

## 4-3. 터미널에서 (Loki HTTP API)
Grafana 없이도 조회할 수 있다. 결과를 스크립트로 집계할 때 쓴다.
```bash
curl -s -G localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="backend"} |= "Deadlock"' \
  --data-urlencode "start=$(($(date +%s)-600))000000000" \
  --data-urlencode "limit=100"
```
`start`는 나노초 단위 유닉스 시간이다(위 예는 10분 전부터).

## 4-4. Alloy 상태 보기
http://localhost:12345 에 Alloy UI가 있다. 컴포넌트 그래프에서 각 컴포넌트가 정상(초록)인지, 몇 개의 대상을 읽고 있는지 확인할 수 있다.

# 5. 문제 해결
| 증상 | 원인 / 확인 |
| --- | --- |
| `{service="backend"}`가 비어 있음 | 백엔드를 Docker가 아니라 IntelliJ로 띄움(방법 A의 한계). 또는 `docker logs m2m-alloy`에 docker.sock 권한 오류 |
| 슬로우 쿼리가 안 나옴 | 0.1초를 넘는 쿼리가 없으면 정상. MySQL에서 `SELECT @@slow_query_log, @@long_query_time` 확인 |
| `Ingester not ready` | Loki 시작 직후 약 15초는 준비 중. 기다리면 된다 |
| 질의가 느림 | 라벨을 안 좁히고 넓은 범위를 본문 필터로 훑는 중. 라벨과 시간 범위를 줄인다 |
| 로그가 너무 많음 | `SHOW_SQL=false`인지 확인. SQL 로그가 켜져 있으면 부하 중 초당 수백 줄 |
