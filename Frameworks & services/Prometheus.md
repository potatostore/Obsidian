---
tags:
  - seed
aliases:
  - 프로메테우스
  - Micrometer
  - Spring Actuator
created: 2026-11-25
---

Prometheus는 "숫자로 된 상태값(메트릭)을 일정 간격으로 직접 가져와서(pull), 시간 순서대로 저장하고, 질의어(PromQL)로 꺼내 보게 해 주는" 메트릭 수집·저장 서버다. 모니터링 스택(Prometheus + [[Loki]] + [[Grafana]])에서 *숫자*를 맡고, 부하는 [[k6]]가 만든다. 세 도구가 어떻게 합쳐져 돌아가는지는 [[Grafana]] 노트 1장에 정리했다.

# 0. 왜 필요한가

## 0-1. CI 테스트가 있는데 왜 모니터링이 또 필요한가
결론부터 말하면, CI(빌드+테스트)와 모니터링은 *완전히 다른 시점, 다른 질문에 답하는 도구*다.

- *CI/CD가 답하는 질문*: "이 커밋을 배포해도 안전한가?" — 딱 그 순간, 깨끗한 임시 환경(Runner VM)에서 미리 짜둔 테스트 코드로 한 번 검증하고 끝난다. 검증이 끝나면 그 환경 자체가 사라진다.
- *모니터링이 답하는 질문*: "지금 이 순간, 실제로 돌아가고 있는 서버가 잘 버티고 있는가?" — 배포가 끝난 뒤에도 서비스는 몇 시간, 며칠, 몇 달을 계속 운영된다. 그 기간 동안:
	- 실제 사용자 트래픽이 예상보다 몰릴 수 있다
	- 메모리 누수로 서버가 점점 느려질 수 있다(유닛 테스트는 몇 초 안에 끝나니 이런 걸 못 잡는다)
	- 특정 시간대에만 에러율이 튀는 패턴이 있을 수 있다
	- DB 커넥션 풀 고갈, 디스크 부족, 외부 API(Toss 등) 지연처럼 *코드 로직과 무관한 인프라 문제*가 생길 수 있다

테스트는 *"정해진 입력 → 정해진 출력이 맞는가"*를 확인하고, 모니터링은 *"예측 못 한 실제 상황에서 시스템이 어떻게 반응하는가"*를 계속 관찰한다. 검증 대상 자체가 달라서 서로 대신할 수 없다.

1. CI/CD = 배포 *전* 게이트 (이 코드가 맞는 로직인가) — [[CI-CD(GitHub Actions)]]
2. 모니터링(Prometheus, [[Loki]], [[Grafana]]) = 배포 *후* 지속 관찰 (지금 살아 있는 시스템이 건강한가)
3. 부하 테스트([[k6]], [[nGrinder]]) = 배포 *전후* 간헐적 검증 (실제 트래픽 규모를 버틸 수 있는가)

## 0-2. 메트릭(Metric) vs 로그(Log)
관측 데이터는 두 종류이고, Prometheus는 그중 *메트릭*을 맡는다. 로그는 [[Loki]]가 맡는다.
- *메트릭*: 숫자로 된 시계열. "CPU 사용률 몇 %", "1분 동안 요청 몇 건", "응답 시간 p95가 얼마". *"얼마나 / 몇 번"*에 답하고, 그래프로 추세를 보기에 최적화되어 있다.
- *로그*: 특정 시점에 무슨 일이 있었는지 서술한 텍스트. "몇 시 몇 분, 어떤 요청에서, 어떤 예외가 터졌는지". *"무슨 일이 있었는지"*에 답한다.

둘 다 필요한 이유: 메트릭으로 *"방금 에러율이 튀었다"*는 이상 징후를 먼저 알아채고(경보), 그 시간대의 로그를 뒤져 *"왜 그랬는지"*를 찾는다(수사). 메트릭만 있으면 "뭔가 이상하다"까지만 알고, 로그만 있으면 방대한 텍스트 더미에서 언제·어디를 봐야 할지 모른다.

## 0-3. 이 프로젝트에서 붙인 이유
로그만으로는 "지금 초당 몇 건이 들어오고, 그중 느린 요청이 얼마나 되는가" 같은 *추세*를 알 수 없다. 로그 수만 줄을 세면서 계산할 수는 없으니까. Prometheus는 애플리케이션이 스스로 계산해 둔 숫자(요청 수, 응답 시간 분포, 커넥션 풀 사용량, 힙 메모리)를 15초마다 가져와 쌓아 두고, "최근 1분 동안 초당 몇 건" 같은 계산을 질의어 한 줄로 해 준다.

고기서고기 프로젝트에서는 *SQL 튜닝 전후를 같은 조건에서 숫자로 비교*하려고 붙였다. 예를 들어 주문 목록 API의 p95 응답 시간과 "요청 1건당 SQL 수"를 튜닝 전후로 비교하는 식이다.

# 1. 동작 원리

## 1-1. Pull(scrape) 방식
```
[Spring Boot]  GET /actuator/prometheus  ◀──── 15초마다 ──── [Prometheus]
   (현재 값들을 텍스트로 응답)                              (받은 값에 시각을 붙여 저장)
```
- 애플리케이션은 "지금 값"을 보여 주는 HTTP 엔드포인트 하나만 열어 둔다. 누가 언제 가져가는지는 모른다.
- Prometheus가 설정 파일(`prometheus.yml`)에 적힌 대상(target)을 주기적으로 찾아가서 긁어간다(scrape).
- Prometheus가 죽어도 애플리케이션은 영향을 받지 않는다. 반대로 애플리케이션이 죽으면 그 대상이 `DOWN`으로 표시되는데, 그 자체가 장애 신호가 된다.

> [!note] 예외: Push(remote write)
> 짧게 돌고 끝나는 작업(배치, 부하 테스트)은 Prometheus가 긁으러 오기 전에 끝나 버린다. 그래서 이런 쪽이 결과를 직접 밀어 넣는 *remote write*를 쓴다. 이 프로젝트에서는 [[k6]]가 테스트 결과를 이 방식으로 넣는다. Prometheus를 `--web.enable-remote-write-receiver` 옵션으로 띄워야 받는다.

## 1-2. 시계열(time series)과 라벨
Prometheus가 저장하는 단위는 *"메트릭 이름 + 라벨 조합"마다 하나의 시계열*이다.
```
http_server_requests_seconds_count{method="GET", uri="/products", status="200"}  →  시각별 값들
http_server_requests_seconds_count{method="GET", uri="/orders",   status="200"}  →  별도의 시계열
```
- 라벨로 같은 지표를 API별, 상태 코드별로 나눠 볼 수 있다.
- 각 값에는 수집된 시각(timestamp)이 찍혀 저장된다. 그래서 "지금 값이 얼마인가"뿐 아니라 "지난 1시간 동안 어떻게 변해 왔는가"를 그대로 조회할 수 있고, 이게 그래프로 추세를 볼 수 있는 이유다. 저장은 Prometheus 내장 시계열 DB(TSDB)가 하고, 이 프로젝트는 7일만 보관한다.
- *주의(카디널리티)*: 라벨 값의 종류가 무한히 늘어나면(예: `userId`, `orderId`를 라벨로) 시계열 수가 폭발해서 Prometheus 메모리가 터진다. 라벨에는 종류가 몇 개로 정해진 값(API 경로 템플릿, 상태 코드)만 넣는다. Spring이 `uri`에 `/orders/22`가 아니라 `/orders/{orderId}`를 넣는 이유가 이것이다.

## 1-3. 메트릭 타입 4가지
| 타입 | 의미 | 예 | 보는 법 |
| --- | --- | --- | --- |
| Counter | 계속 증가만 하는 누적값 (재시작 시 0) | 처리한 요청 수, 실행한 SQL 수 | 값 자체보다 `rate()`로 *초당 증가량*을 본다 |
| Gauge | 올라갔다 내려갔다 하는 현재값 | 사용 중 커넥션 수, 힙 메모리 | 값 그대로 본다 |
| Histogram | 값을 구간(bucket)별로 센 것 | 응답 시간 분포 | `histogram_quantile()`로 p95, p99 계산 |
| Summary | 앱이 직접 계산한 분위수 | (이 프로젝트에선 안 씀) | 여러 서버 값을 합칠 수 없어 Histogram을 더 많이 쓴다 |

## 1-4. 실제로 오가는 데이터 (Exposition format)
`curl localhost:8080/actuator/prometheus`를 치면 이런 텍스트가 나온다. Prometheus가 이걸 그대로 읽는다.
```
hikaricp_connections_active{application="meat-to-meat-backend",pool="HikariPool-1"} 0.0
hibernate_statements_total{application="meat-to-meat-backend",entityManagerFactory="entityManagerFactory",status="prepared"} 0.0
http_server_requests_seconds_count{application="meat-to-meat-backend",method="GET",outcome="SUCCESS",status="200",uri="/products"} 2480
http_server_requests_seconds_bucket{...,uri="/products",le="0.05"} 2391
```
`_bucket{le="0.05"}`은 "0.05초 이하로 끝난 요청이 2391건"이라는 뜻이다. 이 구간별 개수로 p95를 계산한다.

# 2. Spring Boot에 붙이는 법

## 2-1. 구성 요소 역할
| 라이브러리 | 역할 |
| --- | --- |
| *Micrometer* | 계측(instrumentation) 라이브러리. 앱 안에서 요청 수, 응답 시간, JVM, 커넥션 풀 수치를 계산한다. 벤더 중립이라 Prometheus, Datadog 등 어디로든 내보낼 수 있다(로깅의 SLF4J 같은 존재) |
| *micrometer-registry-prometheus* | Micrometer가 계산한 값을 *Prometheus 형식의 텍스트*로 바꿔 주는 어댑터 |
| *Spring Boot Actuator* | `/actuator/*` 운영용 엔드포인트를 만들어 주고, 위 레지스트리를 `/actuator/prometheus`로 노출한다. HTTP, JVM, HikariCP 지표를 자동으로 등록한다 |
| *hibernate-micrometer* | Hibernate 통계(실행된 SQL 문 수 등)를 Micrometer 지표로 연결한다. N+1 측정에 쓴다 |

## 2-2. build.gradle
```gradle
dependencies {
    // /actuator/* 엔드포인트 + 기본 지표 자동 등록
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    // 지표를 Prometheus 형식으로 출력 (컴파일 시 필요 없고 실행 시에만 필요 → runtimeOnly)
    runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
    // Hibernate 통계 → hibernate_statements_total 등
    implementation 'org.hibernate.orm:hibernate-micrometer'
}
```
*버전을 적지 않는다.* `io.spring.dependency-management` 플러그인이 Spring Boot 버전에 맞는 버전을 골라 준다(Boot 3.3.11 기준 actuator 3.3.11, micrometer 1.13.x, hibernate-micrometer 6.5.x). 버전을 직접 적으면 Boot와 어긋나서 런타임 오류가 날 수 있다. [[DB Migration (Flyway)]]의 `flyway-core`와 같은 원리다.

## 2-3. application.properties
```properties
# 노출할 actuator 엔드포인트 (기본은 health 만 열려 있다)
management.endpoints.web.exposure.include=health,prometheus
management.endpoint.health.show-details=never
# 모든 지표에 공통 라벨을 붙인다 → 여러 서비스를 한 Prometheus에서 구분
management.metrics.tags.application=meat-to-meat-backend
# 응답 시간을 히스토그램(bucket)으로도 내보낸다 → p95, p99 계산 가능
management.metrics.distribution.percentiles-histogram.http.server.requests=true
# Hibernate 통계 수집 (hibernate-micrometer 가 이걸 지표로 노출)
spring.jpa.properties.hibernate.generate_statistics=true
```
`percentiles-histogram`을 켜지 않으면 `_count`, `_sum`(평균 계산용)만 나오고 `_bucket`이 없어서 p95를 계산할 수 없다.

## 2-4. Spring Security
Prometheus는 토큰 없이 긁어가므로 해당 경로를 열어 준다.
```java
.requestMatchers("/auth/**", "/error", "/actuator/health", "/actuator/prometheus").permitAll()
```
> [!warning] 운영에서는
> `/actuator/prometheus`에는 내부 정보(경로, 메모리, 커넥션 수)가 다 보인다. 실제 서비스에서는 별도 관리 포트(`management.server.port`)로 분리하고, 내부망이나 Prometheus IP에서만 접근하게 막는다.

## 2-5. 확인
```bash
curl -s localhost:8080/actuator/prometheus | grep -E "^(http_server_requests_seconds_count|hikaricp_connections_active)"
```
값이 나오면 백엔드 쪽은 끝이다.

## 2-6. 자동으로 생기는 주요 지표
| 지표 | 타입 | 의미 |
| --- | --- | --- |
| `http_server_requests_seconds_count/_sum/_bucket` | Histogram | API별(`uri`, `method`, `status`) 요청 수와 응답 시간 |
| `hikaricp_connections_active / idle / pending / max` | Gauge | DB 커넥션 풀. `pending > 0`이면 커넥션을 기다리는 요청이 있다는 뜻 |
| `hibernate_statements_total{status="prepared"}` | Counter | 실행된 SQL 문 수 |
| `jvm_memory_used_bytes{area="heap"}` | Gauge | 힙 메모리 |
| `process_cpu_usage`, `system_cpu_usage` | Gauge | CPU 사용률(0~1) |

## 2-7. 직접 지표 만들기 (예시, 프로젝트엔 아직 없음)
비즈니스 숫자(주문 성공 수 등)도 지표로 만들 수 있다.
```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final MeterRegistry meterRegistry;

    public OrderResponseDTO createOrder(...) {
        ...
        meterRegistry.counter("shop_orders_created_total").increment();  // Counter
    }
}
```
`/actuator/prometheus`에 `shop_orders_created_total`이 생기고 Grafana에서 `rate(shop_orders_created_total[1m])`로 볼 수 있다.

# 3. Prometheus 서버 설정 (이 프로젝트)
`monitoring/prometheus/prometheus.yml`
```yaml
global:
  scrape_interval: 15s            # 15초마다 긁는다
scrape_configs:
  - job_name: meat-to-meat-backend
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["backend:8080"]   # docker compose 서비스 이름으로 접근
```
`docker-compose.yml`의 `monitoring` 프로필
```yaml
prometheus:
  image: prom/prometheus:v3.5.0
  command:
    - --config.file=/etc/prometheus/prometheus.yml
    - --storage.tsdb.retention.time=7d       # 7일 보관
    - --web.enable-remote-write-receiver     # k6 결과 받기
  ports: ["9090:9090"]
```
> [!note] 백엔드를 IntelliJ로 띄울 때
> 컨테이너 안에서 맥의 `localhost`는 컨테이너 자신이다. 맥에서 돌고 있는 백엔드는 `host.docker.internal:8080`으로 찾아가야 한다. `prometheus.yml`에 주석으로 넣어 두었다. Docker 백엔드와 동시에 켜면 같은 서버를 두 번 수집해서 합계가 두 배가 되니 하나만 켠다.

# 4. 데이터 보는 법

## 4-1. Prometheus 웹 UI (http://localhost:9090)
- *Status → Target health*: 수집 대상이 `UP`인지 제일 먼저 확인한다. `DOWN`이면 그래프가 비는 원인은 거의 여기다.
- *Query*: PromQL을 직접 쳐서 표와 그래프로 본다. 보통은 [[Grafana]]의 Explore를 더 많이 쓴다.

## 4-2. PromQL 기본
```promql
# 1) 그대로 조회 (Gauge)
hikaricp_connections_active

# 2) 라벨로 거르기
http_server_requests_seconds_count{uri="/orders", status="200"}
http_server_requests_seconds_count{uri!~"/actuator.*"}     # 정규식 제외

# 3) Counter → 초당 증가량 (최근 1분 기준)
rate(http_server_requests_seconds_count[1m])

# 4) 묶어서 합치기 (API별 초당 요청 수)
sum by (uri) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))

# 5) p95 응답 시간 (Histogram)
histogram_quantile(0.95, sum by (le, uri) (rate(http_server_requests_seconds_bucket[1m])))

# 6) 요청 1건당 SQL 수 (N+1 지표) = 초당 SQL 수 ÷ 초당 요청 수
sum(rate(hibernate_statements_total{status="prepared"}[1m]))
  / sum(rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```
- `rate(x[1m])`: 최근 1분 동안 Counter가 늘어난 양 ÷ 60초. *Counter는 항상 rate로 감싸서 본다.*
- `sum by (라벨)`: 그 라벨별로 합친다. `by`가 없으면 전부 하나로 합친다.
- `histogram_quantile(0.95, ...)`: bucket 분포에서 95번째 백분위수를 추정한다. `le` 라벨은 반드시 남겨야 한다.

> [!note] 짧은 테스트가 안 보이는 이유
> 15초마다 수집하는데 1초 만에 끝난 테스트(동시 주문 테스트)는 새 시계열이 한 번만 찍혀서 `rate()`로 계산이 안 된다. 이런 경우는 [[k6]] 결과나 [[Loki]] 로그로 확인한다.

# 5. 이 프로젝트에서 실제로 측정한 것 (2026-11-25)
| 시나리오 | 지표 | 해석 |
| --- | --- | --- |
| 주문 목록 20 VU | 요청 1건당 SQL 약 9개 | 주문 목록이 N+1 (주문 1번 + 주문마다 상품 조회) |
| 상품 조회 30 VU | p95 37.8ms | 데이터가 20건뿐이라 아직 빠르다 |

# 6. 문제 해결
| 증상 | 원인 / 확인 |
| --- | --- |
| Target이 DOWN | 백엔드가 안 떠 있거나, 주소(`backend:8080` / `host.docker.internal:8080`)가 틀림 |
| `/actuator/prometheus`가 404 | `exposure.include`에 `prometheus`가 없거나, `micrometer-registry-prometheus` 의존성이 빠짐 |
| `/actuator/prometheus`가 401 | Security에서 permitAll 안 함 |
| p95 패널만 비어 있음 | `percentiles-histogram` 설정이 꺼져서 `_bucket`이 없음 |
| `hibernate_statements_total`이 없음 | `hibernate-micrometer` 의존성 또는 `generate_statistics=true` 누락 |
| 값이 두 배로 나옴 | 같은 서버를 두 대상으로 중복 수집 |

# 7. 확장: DB·캐시 자체의 지표 (exporter)
지금은 *애플리케이션 지표*(백엔드 안에서 본 커넥션 풀, SQL 수)만 수집한다. DB나 캐시 *자체*의 상태는 전용 익스포터(exporter)를 붙이면 같은 방식으로 Prometheus에 노출할 수 있다.
- *mysqld_exporter*: MySQL의 커넥션 수, 초당 쿼리 수, InnoDB 락 대기, 버퍼 풀 히트율 등을 `/metrics`로 노출한다. 컨테이너 하나를 추가하고 `prometheus.yml`에 대상만 등록하면 된다.
- *redis_exporter*: [[Redis]]를 쓰게 되면 캐시 히트율, 메모리 사용량을 같은 방식으로 본다.

Exporter는 "자기가 지표를 못 내보내는 프로그램 옆에 붙어서, 그 프로그램의 상태를 읽어 Prometheus 형식으로 번역해 주는 작은 서버"다. Spring Boot는 Micrometer가 그 역할을 앱 안에서 하기 때문에 별도 exporter가 필요 없다. 락 대기가 많은 동시 주문 튜닝 단계에서 MySQL 쪽 지표가 더 필요해지면 mysqld_exporter를 추가한다.
