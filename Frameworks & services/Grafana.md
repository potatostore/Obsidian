---
tags:
  - seed
aliases:
  - 그라파나
  - Grafana Dashboard
created: 2026-11-25
---

Grafana는 "데이터를 직접 모으지 않고, 이미 저장된 곳(Prometheus, Loki, MySQL 등)에 질의를 보내서 그 결과를 그래프·표·로그 화면으로 한 대시보드에 모아 보여 주는" 시각화 도구다. 지표는 [[Prometheus]], 로그는 [[Loki]], 부하 결과는 [[k6]] 노트를 보면 된다.

# 0. 왜 필요한가
Prometheus 웹 UI로도 그래프는 볼 수 있고, Loki는 API로 로그를 조회할 수 있다. 그런데 장애나 성능 문제를 볼 때는 *같은 시간축 위에 숫자와 로그를 나란히* 놓아야 원인이 보인다.

> 동시 주문 테스트 때 "에러 응답이 튀었다(Prometheus)" → 같은 시각의 "백엔드 로그에 Deadlock(Loki)" → "MySQL 슬로우 쿼리에 order_item INSERT의 Lock_time 0.11초(Loki)"

이 흐름을 한 화면에서 따라가게 해 주는 것이 Grafana의 역할이다.

# 1. 동작 원리

## 1-0. 세 도구가 합쳐진 전체 흐름
Grafana / Loki / Prometheus는 "배포된 시스템이 지금 이 순간 살아서 잘 돌아가고 있는가"를 계속 지켜보는 *관측성(Observability) 스택*이다. [[Prometheus]]는 숫자(메트릭)를 모으고, [[Loki]]는 로그를 모으고, Grafana는 이 둘을 하나의 대시보드로 보여 준다. (CI와 모니터링의 차이, 메트릭과 로그의 차이는 [[Prometheus]] 노트 0장)
```
[Spring Boot 앱] --(/actuator/prometheus 노출)--> [Prometheus가 15초마다 긁어감]
[Docker 컨테이너 로그, MySQL 슬로우 로그] --(Alloy가 tail)--> [Loki로 전송]
[k6 부하 테스트 결과] --(remote write)--> [Prometheus]

[Grafana] --(PromQL로 Prometheus에 질의)--> 메트릭 그래프
[Grafana] --(LogQL로 Loki에 질의)--> 로그 조회
```
운영자는 결국 *Grafana 화면 하나만 열어 두면*, 메트릭 그래프에서 이상 징후를 발견하고 → 같은 화면에서 그 시간대 로그로 바로 넘어가 원인을 찾는 흐름을 만들 수 있다.

## 1-1. Grafana는 데이터를 저장하지 않는다
```
[브라우저] ── 대시보드 열기 ──▶ [Grafana]
                                  ├─ PromQL ──▶ [Prometheus] ──▶ 시계열 결과
                                  └─ LogQL  ──▶ [Loki]       ──▶ 로그 결과
                               결과를 패널(그래프/로그)로 그려서 브라우저에 전달
```
- Grafana가 직접 저장하는 것은 *대시보드 설정, 사용자, 데이터 소스 연결 정보*뿐이다(내부 SQLite, `grafana-data` 볼륨).
- 패널이 새로 고쳐질 때마다(이 프로젝트는 10초) 데이터 소스에 질의를 다시 보낸다. 그래서 Prometheus가 내려가면 그래프는 비지만 대시보드 자체는 남는다.

## 1-2. 핵심 용어
| 용어 | 의미 |
| --- | --- |
| Data source | 질의를 보낼 저장소 연결 정보 (Prometheus 주소, Loki 주소) |
| Dashboard | 패널 묶음 화면. 실체는 JSON 한 개 |
| Panel | 질의 하나(또는 여러 개) + 표현 방식(Time series 그래프, Logs, Stat, Table) |
| Row | 패널을 묶는 접이식 줄 |
| Time range / Refresh | 화면 위쪽의 "Last 30 minutes", "10s". 모든 패널이 같은 시간 범위를 쓴다 |
| Explore | 대시보드를 만들지 않고 질의를 바로 쳐 보는 화면. 원인 조사할 때 제일 많이 쓴다 |
| Provisioning | 데이터 소스와 대시보드를 *UI 클릭 대신 설정 파일로* 자동 등록하는 방식 |

# 2. 설치와 연결 (Spring Boot 의존성은 없다)
Grafana는 Spring Boot 애플리케이션에 붙이는 라이브러리가 아니다. 백엔드는 [[Prometheus]] 노트의 의존성(actuator + micrometer)으로 숫자를 내보내기만 하고, Grafana는 *그 숫자가 저장된 Prometheus*를 바라본다. 그래서 Grafana 쪽 작업은 전부 *인프라 설정*이다.

## 2-1. docker-compose (monitoring 프로필)
```yaml
grafana:
  image: grafana/grafana:12.1.1
  environment:
    GF_SECURITY_ADMIN_USER: admin
    GF_SECURITY_ADMIN_PASSWORD: admin
    GF_AUTH_ANONYMOUS_ENABLED: "true"      # 로그인 없이 대시보드 보기 (로컬 과제용)
    GF_AUTH_ANONYMOUS_ORG_ROLE: Viewer     # 익명 사용자는 보기만
    GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH: /var/lib/grafana/dashboards/meat-to-meat.json
  volumes:
    - ./monitoring/grafana/provisioning:/etc/grafana/provisioning:ro   # 자동 등록 설정
    - ./monitoring/grafana/dashboards:/var/lib/grafana/dashboards:ro   # 대시보드 JSON
    - grafana-data:/var/lib/grafana
  ports: ["3001:3000"]   # 프론트엔드가 3000을 쓰므로 3001
```
- `GF_` 접두사 환경변수는 Grafana 설정 파일(`grafana.ini`)의 항목을 덮어쓴다. `GF_<섹션>_<키>` 규칙이다(`[security] admin_user` → `GF_SECURITY_ADMIN_USER`).

## 2-2. Provisioning — 클릭 대신 파일로 등록
UI에서 데이터 소스를 손으로 등록하면 팀원마다 설정이 달라지고, 볼륨을 지우면 사라진다. 그래서 파일로 남긴다. [[DB Migration (Flyway)]]가 스키마를 파일로 남기는 것과 같은 발상이다.

`monitoring/grafana/provisioning/datasources/datasources.yml`
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus           # 대시보드 JSON 이 이 uid 로 데이터 소스를 찾는다
    type: prometheus
    url: http://prometheus:9090   # 컨테이너끼리는 서비스 이름으로 통신
    isDefault: true
  - name: Loki
    uid: loki
    type: loki
    url: http://loki:3100
```
`monitoring/grafana/provisioning/dashboards/dashboards.yml`
```yaml
apiVersion: 1
providers:
  - name: meat-to-meat
    folder: 고기서고기
    type: file
    options:
      path: /var/lib/grafana/dashboards   # 이 폴더의 *.json 을 대시보드로 등록
```
Grafana가 시작될 때 `/etc/grafana/provisioning` 아래 파일을 읽어서 자동으로 등록한다.

## 2-3. 대시보드 JSON과 생성 스크립트
대시보드의 실체는 `monitoring/grafana/dashboards/meat-to-meat.json`이다. 패널이 18개라 손으로 쓰기 어려워서 `monitoring/grafana/generate_dashboard.py`로 생성한다.
```bash
python3 monitoring/grafana/generate_dashboard.py      # JSON 재생성
docker compose --profile monitoring restart grafana    # 반영
```
> [!note] UI에서 고쳤다면
> Grafana 화면에서 패널을 고치면 그 변경은 `grafana-data` 볼륨에만 남는다. 팀원과 공유하려면 대시보드 우측 상단 *Export → Export as JSON*으로 내려받아 `dashboards/` 폴더에 덮어쓰고 커밋해야 한다. 이 프로젝트는 스크립트를 원본으로 쓰므로 스크립트를 고치는 편이 낫다.

# 3. 보는 법

## 3-1. 접속
- http://localhost:3001 → 홈에 바로 "고기서고기 - API · DB · 부하 테스트" 대시보드가 뜬다.
- 편집하려면 우측 상단 Sign in → `admin / admin`.

## 3-2. 대시보드 구성과 읽는 법
| 줄(Row) | 패널 | 질의(요약) | 읽는 법 |
| --- | --- | --- | --- |
| API | 초당 요청 수 | `sum by (method, uri) (rate(..._count[1m]))` | 부하가 실제로 들어왔는지 |
| | p95 응답 시간 | `histogram_quantile(0.95, ...)` | *튜닝 전후 비교의 핵심*. 평균보다 체감 성능에 가깝다 |
| | 에러 응답 | `status=~"4..\|5.."` | 4xx(재고 부족 등), 5xx(서버 오류) |
| DB | HikariCP 커넥션 풀 | `hikaricp_connections_*` | "커넥션을 기다리는 요청" > 0이면 커넥션 부족 |
| | 초당 SQL 실행 수 | `rate(hibernate_statements_total[1m])` | DB에 얼마나 많은 SQL이 가는지 |
| | 요청 1건당 SQL 수 | SQL/s ÷ 요청/s | *N+1 지표*. 1~3이 정상, 수십이면 N+1 |
| 서버 | JVM 힙, CPU | `jvm_memory_used_bytes`, `process_cpu_usage` | 메모리 누수, CPU 포화 |
| k6 | VU, 초당 요청, 응답 시간 | `k6_vus`, `k6_http_req_duration_p95` | 클라이언트 쪽에서 잰 값 (네트워크 왕복 포함) |
| 로그 | 백엔드 에러 로그 | `{service="backend"} \|~ "(?i)(error\|exception)"` | 예외 원인 |
| | MySQL 슬로우 쿼리 | `{job="mysql-slow"}` | 0.1초 이상 걸린 SQL과 Lock_time |

## 3-3. 조작 팁
- *시간 범위*: 우측 상단 시계 아이콘. 부하 테스트 직후에는 "Last 15 minutes"가 보기 편하다.
- *구간 확대*: 그래프에서 드래그하면 그 구간으로 모든 패널의 시간이 맞춰진다. 그 상태로 아래 로그 패널을 보면 같은 시각의 로그만 남는다.
- *범례 클릭*: 한 시리즈만 보기. Cmd+클릭으로 여러 개 선택.
- *패널 → View(키보드 v)*: 패널 하나를 크게 본다.
- *패널 → Explore*: 그 패널의 질의를 Explore로 가져가 수정해 본다.

## 3-4. Explore로 직접 질의
왼쪽 메뉴 *Explore* → 위쪽에서 데이터 소스 선택.
- Prometheus를 고르면 PromQL, Loki를 고르면 LogQL을 쓴다(문법은 각 노트 참고).
- Builder 모드(클릭으로 질의 조립)와 Code 모드(직접 입력)를 오갈 수 있다. 처음엔 Builder로 라벨을 골라 보고 Code로 바꿔서 문법을 익히면 된다.
- 화면을 좌우로 나눠(Split) 왼쪽 Prometheus, 오른쪽 Loki를 같은 시간으로 볼 수 있다.

# 4. 알림(Alerting) — 아직 설정하지 않음
특정 조건을 만족하면 Slack, 이메일, Discord 등으로 알리는 기능을 Grafana 안에서 설정할 수 있다. 이게 있으면 대시보드를 계속 쳐다보지 않아도 문제가 생기면 먼저 알려 준다.

구성 요소는 세 가지다.
1. *Alert rule*: 언제 울릴지. 질의 + 조건 + 지속 시간. 예: `5xx 비율 > 1%`가 *5분 동안 계속*되면 (순간 튐은 무시)
2. *Contact point*: 어디로 보낼지. Slack Webhook URL, 이메일 주소 등
3. *Notification policy*: 어떤 알림을 어느 contact point로 보낼지, 묶어서 보낼지

알림 후보로 좋은 것들
| 조건 | 의미 |
| --- | --- |
| `up{job="meat-to-meat-backend"} == 0` 1분 지속 | 백엔드 다운 |
| p95 응답 시간 > 1초 5분 지속 | 느려짐 |
| `hikaricp_connections_pending > 0` 5분 지속 | DB 커넥션 부족 |
| `{service="backend"} \|= "Deadlock"` 건수 > 0 (Loki 알림) | 데드락 발생 |

텀 프로젝트는 측정·비교가 목적이라 아직 설정하지 않았다. 운영 단계에서 붙인다.

# 5. 문제 해결
| 증상 | 원인 / 확인 |
| --- | --- |
| 모든 패널 No data | Explore에서 `up`을 쳐 보기. 결과가 없으면 Prometheus 연결 문제, `up=0`이면 백엔드 수집 실패([[Prometheus]] 노트 6장) |
| 로그 패널만 No data | Explore → Loki → `{service="backend"}`. 비어 있으면 Alloy 수집 문제([[Loki]] 노트) |
| 대시보드가 안 보임 | `docker logs m2m-grafana`에서 provisioning 오류 확인. JSON 문법 오류가 흔하다 |
| 고친 패널이 재시작 후 사라짐 | Provisioning 대시보드는 파일이 원본이다. 스크립트나 JSON을 고쳐야 한다 |
| 3001 포트 접속 불가 | `docker ps`에서 `m2m-grafana`가 Up인지 |

# 6. 처음부터 다시 구성할 때 순서
새 프로젝트에 같은 스택을 붙인다면 이 순서로 한다. 이 프로젝트도 이 순서로 구성했다.
1. 백엔드에 `spring-boot-starter-actuator`, `micrometer-registry-prometheus` 의존성 추가 ([[Prometheus]] 2장)
2. `application.properties`에서 `/actuator/prometheus` 노출, Security에서 경로 열기
3. `docker-compose.yml`에 prometheus, loki, alloy, grafana 서비스 추가 ([[Docker]] 노트와 같은 방식으로 서비스 블록이 늘어나는 것뿐이다)
4. `prometheus.yml`에 백엔드 주소를 수집 대상(scrape target)으로 등록
5. Alloy 설정으로 컨테이너 로그를 Loki로 보내기 ([[Loki]] 3장)
6. Grafana provisioning으로 Prometheus·Loki 데이터 소스와 대시보드 자동 등록 (이 노트 2장)
7. [[k6]]로 부하를 걸어 대시보드에 데이터가 들어오는지 확인
8. (확장) MySQL·Redis exporter 추가 ([[Prometheus]] 7장)
