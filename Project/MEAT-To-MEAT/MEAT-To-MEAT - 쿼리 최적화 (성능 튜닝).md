---
tags:
  - seed
  - type/project
aliases:
  - 고기서고기 성능 튜닝
  - MEAT-To-MEAT 쿼리 최적화
created: 2026-11-25
---

# MEAT-To-MEAT - 쿼리 최적화 (성능 튜닝)

- 대상: 고기서고기(데이터베이스 설계 텀 프로젝트) 백엔드 API 24개 전체
- 방법: 같은 데이터·같은 부하로 *튜닝 전 측정 → 병목 분석 → 최적화 → 튜닝 후 재측정*
- 도구: [[k6]](부하) · [[Prometheus]](API·SQL·커넥션 지표) · [[Grafana]](대시보드) · [[Loki]](데드락 로그) · MySQL `EXPLAIN ANALYZE` · `performance_schema`
- 날짜: 2026-11-25 (튜닝 전 15:19:55~15:22:59, 튜닝 후 15:29:03~15:32:08)

# 0. 결과 요약

| 지표 (3분 부하, 동시 사용자 46명) | 튜닝 전 | 튜닝 후 | 변화 |
| --- | --- | --- | --- |
| 전체 응답 시간 p95 | 84.56ms | 25.62ms | -70% |
| 전체 응답 시간 평균 | 18.47ms | 9.91ms | -46% |
| 실패 요청 | 70건 (0.18%) | 0건 | 데드락 해소 |
| 처리 요청 수 | 39,300건 | 41,135건 | +5% |
| 실행된 SQL 수 | 1,072,943개 | 156,805개 | -85% |
| 요청 1건당 SQL 수 | 27.30개 | 3.81개 | -86% |
| 사용 중 DB 커넥션 (평균 / 최대, 풀 10개) | 2.92 / 9 | 1.08 / 3 | 커넥션 포화 해소 |
| 백엔드 CPU 평균 | 22.0% | 13.9% | -37% |
| 동시 주문 재고 정합성 (재고 18, 30명) | 성공 5건 / 재고 감소 3개 | 성공 18건 / 재고 감소 18개 | Lost Update 해소 |

| # | 병목 (측정 근거) | 원인 | 해결 | API 결과 (p95) |
| --- | --- | --- | --- | --- |
| 1 | 주문 목록 요청당 SQL 151개, 상품 PK 조회 49.8만 회 | 지연 로딩 N+1 | `default_batch_fetch_size=100` | `GET /orders` 155.9 → 22.0ms (-86%) |
| 2 | 상품 삭제 요청당 SQL 2,007개 | 장바구니 전체를 메모리로 로딩 | `DELETE` 쿼리 한 번 | `DELETE /products/{id}` 685.6 → 26.0ms (-96%) |
| 3 | 상품 목록 3만 행 전체 스캔 + 정렬 | 정렬 순서에 맞는 인덱스 없음 | 복합 인덱스 (Flyway V3) | `GET /products` 60.7 → 32.8ms (-46%) |
| 4 | 주문 5xx 70건, 재고 차감 누락 | FK 공유 락 → 배타 락 승격 데드락, 락 없는 읽기-수정-쓰기 | `SELECT ... FOR UPDATE` (id 순서) | `POST /orders` 5xx 70 → 0, 30.2 → 22.1ms |

# 1. 측정 방법 — 같은 조건을 어떻게 보장했나
튜닝 효과를 "인과"로 말하려면 전후의 차이가 *코드 변경 하나뿐*이어야 한다. 그래서 데이터, 부하, 순서를 모두 고정했다.

## 1-1. 데이터 (매번 같은 상태로 초기화)
`loadtest/reset-db.sh`가 MySQL 볼륨을 지우고 → 백엔드 기동(Flyway가 V1 스키마 + V2 목데이터, 튜닝 후에는 V3 인덱스까지) → `db/bench/bulk-data.sql`로 대량 데이터를 넣는다. 난수 대신 고정 공식으로 만들어서 두 번 모두 같은 값이 들어간다.

| 테이블 | 행 수 | 내용 |
| --- | --- | --- |
| users | 2,003 | 목데이터 3명 + bench0001~bench2000 |
| product | 30,020 | 카테고리 4종 균등, 등록일 1년에 분산 |
| orders | 100,200 | bench 회원당 50건, 목데이터 회원당 60건 |
| order_item | 200,560 | 주문당 2~3개 |
| cart / cart_item | 2,003 / 6,020 | 회원당 장바구니 1개, 상품 3개 |

데이터가 적으면(목데이터 상품 20개) 인덱스가 있든 없든 똑같이 빨라서 병목이 보이지 않는다. 그래서 대량 데이터를 먼저 만들었다.

## 1-2. 부하 (`loadtest/k6/all-apis.js`, 3분)
24개 API가 모두 호출되도록 사용자 유형 5개를 동시에 돌렸다. 측정 전에 30초 예열(JVM JIT, 커넥션 풀)을 하고 20초 쉬었다.

| 유형 | 동시 사용자 | 호출 API |
| --- | --- | --- |
| 둘러보기 (비로그인) | 20 | 카테고리, 상품 목록(카테고리·정렬·검색·페이지), 상품 상세 |
| 쇼핑 회원 | 15 | 로그인, 내 정보, 장바구니 조회·담기·수량 변경, 주문 목록·상세, 주문, 주문 취소 |
| 인기 상품 주문 | 8 | 같은 상품(id 21)을 담고 바로 주문 반복 → 동시성 |
| 가입~탈퇴 | 2 | 회원가입, 로그인, 정보 수정, 비밀번호 변경, 장바구니 삭제·비우기, 주문 상태 변경·삭제, 로그아웃, 탈퇴 |
| 관리자 | 1 | 상품 생성·수정·삭제 |

## 1-3. 관측 (세 층위로 원인을 좁힌다)
1. *API 층 — 어떤 API가 느린가*: Grafana "API별 요약" 표 (요청 수, 평균, p95, p99, 5xx)
2. *SQL 층 — 그 API가 SQL을 몇 개 쓰는가*: `loadtest/sql-per-api.py` (요청 하나씩 보내고 `hibernate_statements_total` 증가량을 셈)
3. *DB 층 — MySQL이 어떤 쿼리에 시간을 썼고, 왜 느린가*: `loadtest/top-queries.sh` (`performance_schema` 쿼리 모양별 집계) + `EXPLAIN ANALYZE`

> [!note] 측정의 한계
> k6, 백엔드, MySQL, 모니터링이 같은 맥북(M1, 8GB)에서 돈다. 절대 수치(초당 몇 건)는 실제 서버와 다르고, *같은 조건에서의 전후 비교*로만 해석한다. 처리량은 시나리오에 사용자 대기 시간(`sleep`)이 있어서 동시 사용자 수가 같으면 크게 늘지 않는다. 그래서 처리량보다 응답 시간·SQL 수·실패 수를 핵심 지표로 본다.

# 2. 튜닝 전 측정

## 2-1. API별 응답 시간 (Grafana)
![[m2m-tuning-before-api-summary.png]]

- 가장 느린 것은 `DELETE /products/{id}`(p95 685.6ms)이고, 그다음은 `GET /orders`(p95 155.9ms), `GET /products`(p95 60.7ms) 순이다.
- `POST /orders`에서 5xx가 70건 났다.
- `PATCH /members/me/password`, `POST /auth/login`, `POST /auth/signup`이 느린 이유는 BCrypt 해시 계산이다. 비밀번호를 일부러 느리게 해시해서 무차별 대입을 막는 *의도된 CPU 비용*이라 DB 튜닝 대상이 아니다.

대시보드 전체 (튜닝 전)
![[m2m-tuning-before-dashboard.png]]

- 요청 1건당 SQL 수가 평균 25, 최대 32이고 *시간이 갈수록 올라간다*. 부하 중에 회원들의 주문이 늘어날수록 N+1도 커지기 때문이다.
- DB 커넥션 사용 중이 최대 9/10까지 올라가서 거의 포화 상태다.
- 에러 로그 패널(Loki)에 `MySQLTransactionRollbackException: Deadlock found when trying to get lock`이 찍혀 있다.

## 2-2. API별 요청당 SQL 수 (`sql-per-api.py`, 부하 없이 1건씩)

| API | SQL 수 | 비고 |
| --- | --- | --- |
| `DELETE /products/{id}` | *2,007* | 상품 하나 지우는 데 장바구니 2,003개를 모두 읽음 |
| `GET /orders` | *151* | 주문 50건 = 주문 1 + 주문 상품 50 + 상품 100 |
| `POST /cart/items`, `PATCH /cart/items/{id}` | 7 | 장바구니 상품마다 상품 조회 |
| `GET /cart` | 5 | 같은 원인 (장바구니 3개) |
| `GET /products` | 2 | 목록 + count. *SQL 수가 아니라 실행 계획 문제* (2-4) |
| 그 외 | 0~6 | 정상 |

## 2-3. MySQL이 시간을 쓴 쿼리 순위 (`performance_schema`, 예열·측정 구간 합계)

| 순위 | 쿼리 | 호출 수 | 총 시간 | 평균 | 평균 읽은 행 |
| --- | --- | --- | --- | --- | --- |
| 1 | COMMIT | 36,225 | 68.2s | 1.88ms | 0 |
| 2 | 상품 1건 조회 (PK) | *498,073* | 46.4s | 0.09ms | 1 |
| 3 | 주문 상품 조회 (주문 id별) | *327,592* | 34.6s | 0.11ms | 1 |
| 4 | 상품 목록 count | 3,563 | 33.4s | *9.37ms* | *7,208* |
| 5 | 장바구니 상품 조회 (장바구니 id별) | 191,682 | 15.6s | 0.08ms | 3 |
| 6~8 | 상품 목록 (정렬 3종) | 각 ~700 | 각 ~10s | *13~14ms* | *11,800~12,600* |

- 2·3·5위는 *한 번은 빠르지만(0.1ms) 수십만 번 불렸다* → N+1. 쿼리 하나를 빠르게 만드는 문제가 아니라 *횟수*를 줄이는 문제다.
- 4·6~8위는 *횟수는 적은데 한 번이 느리다(9~14ms)*. 한 번에 수천~수만 행을 읽는다 → 인덱스 문제.
- 이렇게 "횟수 문제"와 "한 번의 비용 문제"를 구분해야 처방이 달라진다.

## 2-4. 상품 목록 실행 계획 (`EXPLAIN ANALYZE`)
| 쿼리 | 실행 계획 | 시간 |
| --- | --- | --- |
| 전체 최신순 | `Table scan` 30,020행 → `Sort` | 17.3ms |
| 카테고리 최신순 | `idx_product_category`로 7,505행 → `Sort` | 6.1ms |
| 카테고리 가격순 | `idx_product_category`로 7,505행 → `Sort` | 6.0ms |
| 페이지 count | 커버링 인덱스 7,505행 | 1.3ms |
| 상품명 검색 `LIKE '%123%'` | `Table scan` 30,020행 → `Filter` → `Sort` | 11.0ms |
| 내 주문 목록 | `idx_orders_user_created` 역방향, 50행 | 0.1ms (정상) |

화면에는 12개만 보여 주는데 DB는 수천~수만 행을 읽고 *전부 정렬한 뒤* 12개를 고른다.

# 3. 병목 분석과 최적화

## 3-1. [튜닝 1] N+1 → batch fetch
*원인*
엔티티 연관관계가 모두 `LAZY`(지연 로딩)라, 주문 목록을 DTO로 바꾸면서 `order.getOrderItems()`, `item.getProduct()`를 만나는 순간마다 SQL이 한 번씩 나간다.
```
SELECT * FROM orders WHERE user_id=? ORDER BY create_at DESC          -- 1번 (주문 50건)
SELECT * FROM order_item WHERE order_id=?                             -- 50번 (주문마다)
SELECT * FROM product WHERE product_id=?                              -- 100번 (주문 상품마다)
```
회원의 주문이 늘수록 SQL이 비례해서 늘어서, 부하 중에 요청당 SQL 수가 계속 올라갔다(2-1 그래프).

*해결*: `application.properties`
```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=100
```
지연 로딩을 할 때 같은 종류의 엔티티를 하나씩 가져오지 않고, 아직 안 불러온 것들을 최대 100개씩 `IN`으로 묶어서 가져온다.
```
SELECT * FROM orders WHERE user_id=? ORDER BY create_at DESC          -- 1번
SELECT * FROM order_item WHERE order_id IN (?, ?, ... 50개)            -- 1번
SELECT * FROM product WHERE product_id IN (?, ?, ... 100개)            -- 1번
```

*택하지 않은 대안*
- *fetch join*(`JOIN FETCH o.orderItems oi JOIN FETCH oi.product`): 쿼리 1번으로 끝나지만, 컬렉션을 fetch join하면 페이지네이션을 DB에서 할 수 없다(Hibernate가 전부 메모리로 가져와 자름). 또 주문 × 주문 상품만큼 행이 늘어 중복 전송이 생긴다. API마다 쿼리를 따로 써야 하는 것도 단점이다.
- *`@EntityGraph`*: fetch join과 같은 한계가 있다.
- batch fetch는 설정 한 줄로 장바구니·주문 상세 등 *모든 지연 로딩에 함께 적용*되고 페이지네이션과도 충돌하지 않는다. 쿼리는 1번이 아니라 3번이지만 N에 비례하지 않는다.

*결과*: `GET /orders` 요청당 SQL 151 → 3, p95 155.9 → 22.0ms. `GET /cart` SQL 5 → 3. 상품 PK 조회 호출 498,073 → 29,851회, 주문 상품 조회 327,592 → 4,847회(한 번에 평균 102행).

## 3-2. [튜닝 2] 상품 삭제의 장바구니 전체 로딩 → 단일 DELETE
*원인*: `ProductService.deleteProduct`
```java
for (Cart cart : cartRepository.findAll()) {                 // 장바구니 2,003개 전부 SELECT
    cart.getCartItems().removeIf(...);                        // 장바구니마다 상품 목록 SELECT (2,003번)
}
```
지울 상품이 어느 장바구니에도 없어도 모든 장바구니를 읽는다. 장바구니(=회원) 수에 비례해서 느려지는 구조다.

*해결*: 새 `CartItemRepository`
```java
@Modifying(clearAutomatically = true)
@Query("DELETE FROM CartItem ci WHERE ci.product.productId = :productId")
int deleteAllByProductId(@Param("productId") Long productId);
```
DB에 "이 상품이 담긴 장바구니 항목을 지워라"를 한 번에 시킨다. `cart_item.product_id`에는 FK 인덱스가 있어서 해당 행만 찾는다. `clearAutomatically`는 벌크 DELETE가 영속성 컨텍스트를 거치지 않으므로, 메모리에 남은 옛 상태를 비우는 옵션이다.

*결과*: SQL 2,007 → 5, p95 685.6 → 26.0ms (-96%). 장바구니 상품 조회 호출 191,682 → 18,283회.

## 3-3. [튜닝 3] 상품 목록 정렬 → 복합 인덱스 (Flyway V3)
*원인*: 2-4 실행 계획. `WHERE product_category = ?`는 인덱스로 찾지만 `ORDER BY create_at DESC`는 인덱스 순서와 달라서, 찾은 7,505행을 *전부 정렬(filesort)한 뒤* 12개를 고른다. 카테고리가 없으면 30,020행 전체 스캔이다.

*원리*: B-Tree 인덱스는 컬럼 순서대로 이미 정렬되어 저장된다. `(product_category, create_at, product_id)` 인덱스에서 `product_category='PORK'` 구간은 *이미 create_at 순서*로 놓여 있다. 그래서 MySQL이 그 구간을 뒤에서부터 12개만 읽고 멈춘다. 정렬도, 나머지 7,493행도 필요 없다.

*해결*: `V3__add_product_list_indexes.sql`
```sql
CREATE INDEX idx_product_category_created ON product (product_category, create_at, product_id);
DROP INDEX idx_product_category ON product;   -- 새 인덱스의 앞부분과 같아서 중복
CREATE INDEX idx_product_created         ON product (create_at, product_id);
CREATE INDEX idx_product_category_price  ON product (product_category, product_price, product_id);
CREATE INDEX idx_product_price           ON product (product_price, product_id);
CREATE INDEX idx_product_category_name   ON product (product_category, product_name);
```
함께 바꾼 코드: 가격순 동점 정렬이 `price ASC, id DESC`처럼 방향이 섞여 있으면 인덱스 하나로 처리할 수 없다. 그래서 `price ASC, id ASC` / `price DESC, id DESC`로 방향을 맞췄다(`ProductService.toSort`). 사용자에게 보이는 가격 순서는 그대로다.

이미 적용된 V1을 고치지 않고 V3로 추가한 이유는 [[DB Migration (Flyway)]] 규칙 때문이다. 적용된 버전 파일을 바꾸면 체크섬이 달라져서 앱 기동이 실패한다.

*결과 (`EXPLAIN ANALYZE`)*

| 쿼리 | 튜닝 전 | 튜닝 후 |
| --- | --- | --- |
| 전체 최신순 | Table scan 30,020행 + Sort, 17.3ms | `idx_product_created` 역방향 *12행*, 1.06ms |
| 카테고리 최신순 | 7,505행 + Sort, 6.1ms | `idx_product_category_created` 역방향 *12행*, 0.89ms |
| 카테고리 가격순 | 7,505행 + Sort, 6.0ms | `idx_product_category_price` *12행*, 0.37ms |
| 상품명 검색 | Table scan 30,020행, 11.0ms | 최신순 인덱스로 1,896행 읽고 멈춤, 2.9ms |

부하 중 상품 목록 쿼리는 평균 13~14ms → 2.7~3.1ms, 평균 읽은 행 1만 2천 → 1,400. `GET /products` p95 60.7 → 32.8ms.

## 3-4. [튜닝 4] 주문 동시성 → 비관적 락 (SELECT ... FOR UPDATE)
*현상*: 인기 상품 동시 주문에서 5xx 70건, 백엔드 로그(Loki)에 `Deadlock found when trying to get lock`. 별도 정합성 테스트(`stock-race.js`, 재고 18개를 30명이 동시 주문, 모니터링 구성 직후 첫 측정)에서는 *주문 성공 5건인데 재고는 3개만 감소*(2건이 재고 차감 없이 판매), 실패 25건 중 23건이 데드락.

*원인 1 — 데드락*: 주문 트랜잭션의 순서는 `order_item INSERT → product UPDATE(재고 차감)`이었다.
1. `order_item`을 INSERT하면 InnoDB가 FK 검사를 위해 부모 행 `product`에 *공유 락(S)*을 건다.
2. 트랜잭션 A, B가 같은 상품에 대해 둘 다 S 락을 쥔다(S끼리는 충돌하지 않음).
3. 둘 다 재고 UPDATE를 위해 같은 행에 *배타 락(X)*을 요청한다. X는 다른 트랜잭션의 S와 충돌한다.
4. A는 B의 S가, B는 A의 S가 풀리기를 기다린다 → 순환 대기 → MySQL이 한쪽을 강제 롤백(5xx).

*원인 2 — Lost Update*: 재고를 락 없이 읽고(`stock=18`) → 자바에서 빼고(`17`) → 저장했다. 두 트랜잭션이 같은 18을 읽으면 둘 다 17을 저장해서 한 번의 차감이 사라진다.

*해결*: 재고를 바꾸기 전에 상품 행을 *먼저 X 락으로* 잡는다.
```java
// ProductRepository
@Lock(LockModeType.PESSIMISTIC_WRITE)                        // → SELECT ... FOR UPDATE
@Query("SELECT p FROM Product p WHERE p.productId IN :ids ORDER BY p.productId")
List<Product> findAllByIdForUpdate(@Param("ids") Collection<Long> ids);

// OrderService.createOrder / cancelOrder
Map<Long, Product> locked = lockProducts(상품 id 목록);       // TreeSet 으로 id 오름차순
product.removeStock(quantity);                                // 잠근 최신 재고로 차감
```
- 뒤에 온 트랜잭션은 앞 트랜잭션이 커밋할 때까지 `FOR UPDATE`에서 기다리고, *커밋된 최신 재고*를 읽는다 → Lost Update 해소.
- 이미 X 락을 쥐고 있으므로 이어지는 `order_item` INSERT의 FK 검사(S)가 막히지 않는다 → S→X 승격 데드락 해소.
- 여러 상품을 주문할 때 *항상 id 오름차순*으로 잠가서, A가 1→2, B가 2→1 순서로 잡으며 서로 기다리는 데드락도 막는다.
- 주문 취소의 재고 복구에도 같은 락을 건다.

*택하지 않은 대안*
- *낙관적 락(`@Version`)*: 충돌하면 예외를 내고 재시도해야 한다. 인기 상품처럼 *충돌이 잦은* 곳에서는 재시도가 폭증해서 오히려 느리다. 충돌이 드문 데이터에 맞는 방식이다.
- *조건부 UPDATE*(`UPDATE product SET stock = stock - ? WHERE id = ? AND stock >= ?`): DB 한 문장으로 원자적으로 처리돼서 락 시간이 가장 짧다. 하지만 엔티티를 거치지 않는 벌크 쿼리라 영속성 컨텍스트와 상태가 어긋날 수 있다. 처음 적용하기에는 JPA 엔티티 흐름을 그대로 쓰는 비관적 락이 이해하기 쉬워서 이쪽을 택했다. 다음 단계 후보다.
- *재시도로 데드락만 숨기기*: 원인(락 순서)을 그대로 두고 증상만 가린다.

*결과*: 부하 중 `POST /orders` 5xx 70 → 0, 데드락 로그 0. 정합성 테스트 재실행 결과 *주문 성공 18건 / 재고 감소 18개 (18 → 0)*, 나머지 12건은 재고 부족(400)으로 정상 거절. 대신 같은 상품을 주문하는 요청은 이제 *순서대로 기다린다*. `FOR UPDATE` 쿼리의 락 대기 합계가 3.7초로 기록됐다. 데드락(실패)을 대기(지연)로 바꾼 것이다.

# 4. 튜닝 후 측정

## 4-1. API별 응답 시간 (Grafana)
![[m2m-tuning-after-api-summary.png]]

5xx는 0이고, BCrypt 계열 3개를 빼면 모든 API의 p95가 33ms 이하다.

## 4-2. 24개 API 전후 비교 (Prometheus, 각 3분 측정 구간 기준)

| API | 요청 수 (전→후) | 평균 ms (전→후) | p95 ms (전→후) | p95 변화 | 5xx (전→후) | 관련 튜닝 |
| --- | --- | --- | --- | --- | --- | --- |
| `DELETE /products/{id}` | 75 → 90 | 463.9 → 10.6 | 685.6 → 26.0 | -96% | 0 → 0 | 2 |
| `PATCH /members/me/password` | 244 → 257 | 207.0 → 182.3 | 329.9 → 225.6 | -32% | 0 → 0 | 간접 (BCrypt) |
| `POST /auth/login` | 242 → 255 | 105.9 → 92.7 | 169.4 → 124.5 | -27% | 0 → 0 | 간접 (BCrypt) |
| `POST /auth/signup` | 242 → 255 | 111.6 → 99.7 | 169.4 → 146.1 | -14% | 0 → 0 | 간접 (BCrypt) |
| `GET /orders` | 2,411 → 2,597 | 82.1 → 10.8 | 155.9 → 22.0 | -86% | 0 → 0 | 1 |
| `GET /products` | 3,568 → 3,605 | 24.1 → 14.1 | 60.7 → 32.8 | -46% | 0 → 0 | 3 |
| `DELETE /cart/items/{id}` | 314 → 257 | 9.2 → 4.8 | 30.4 → 10.8 | -64% | 0 → 0 | 1 |
| `POST /orders` | 5,457 → 5,694 | 10.6 → 8.8 | 30.2 → 22.1 | -27% | *70 → 0* | 4 |
| `POST /cart/items` | 5,945 → 6,208 | 9.8 → 8.0 | 28.6 → 21.0 | -27% | 0 → 0 | 1 |
| `PATCH /cart/items/{id}` | 2,411 → 2,597 | 10.0 → 7.6 | 27.7 → 19.7 | -29% | 0 → 0 | 1 |
| `POST /orders/{id}/cancel` | 2,412 → 2,597 | 8.8 → 7.2 | 23.8 → 18.1 | -24% | 0 → 0 | 1, 4 |
| `PATCH /orders/{id}` | 244 → 257 | 7.2 → 5.0 | 22.4 → 11.0 | -51% | 0 → 0 | 1 |
| `DELETE /cart` | 244 → 257 | 6.5 → 4.6 | 21.0 → 10.1 | -52% | 0 → 0 | 1 |
| `DELETE /members/me` | 244 → 257 | 7.9 → 5.5 | 21.0 → 12.1 | -43% | 0 → 0 | 간접 |
| `DELETE /orders/{id}` | 244 → 257 | 6.9 → 4.7 | 16.8 → 9.6 | -43% | 0 → 0 | 1 |
| `POST /products` | 74 → 90 | 5.9 → 6.4 | 15.9 → 18.5 | *+16%* | 0 → 0 | 3 (역효과) |
| `PATCH /products/{id}` | 74 → 90 | 5.9 → 5.8 | 15.0 → 18.5 | *+23%* | 0 → 0 | 3 (역효과) |
| `PATCH /members/me` | 242 → 255 | 6.1 → 5.6 | 14.1 → 12.4 | -12% | 0 → 0 | 간접 |
| `GET /orders/{id}` | 2,411 → 2,597 | 4.4 → 3.5 | 13.3 → 8.2 | -38% | 0 → 0 | 1 |
| `GET /cart` | 2,411 → 2,597 | 5.2 → 3.6 | 12.7 → 7.2 | -43% | 0 → 0 | 1 |
| `GET /members/me` | 2,411 → 2,597 | 3.3 → 2.3 | 9.1 → 5.3 | -42% | 0 → 0 | 간접 |
| `GET /products/{id}` | 3,568 → 3,605 | 3.0 → 2.1 | 7.9 → 4.4 | -44% | 0 → 0 | 간접 |
| `GET /categories` | 3,567 → 3,605 | 0.8 → 0.5 | 2.7 → 1.3 | -52% | 0 → 0 | 간접 (DB 미사용) |
| `POST /auth/logout` | 244 → 257 | 0.7 → 0.5 | 1.7 → 1.0 | -41% | 0 → 0 | 간접 (DB 미사용) |

*간접 효과*: `GET /categories`, `POST /auth/logout`은 DB를 아예 쓰지 않는데도 40~50% 빨라졌다. N+1 요청들이 DB 커넥션과 CPU(백엔드 22.0% → 13.9%)를 오래 붙잡고 있던 것이 풀리면서, 같은 서버의 다른 요청이 덜 기다리게 된 것이다. 병목 하나가 *전체 서버의 대기열*을 늘리고 있었다는 증거다.

## 4-3. 그래프 전후 비교
요청 1건당 SQL 수 — 평균 25.3(계속 증가) → 3.75(평평)
![[m2m-tuning-compare-sql-per-request.png]]

초당 SQL 실행 수 — 5,831/s → 848/s
![[m2m-tuning-compare-sql-rate.png]]

DB 커넥션 풀 — 사용 중 평균 2.92(최대 9) → 1.08(최대 3)
![[m2m-tuning-compare-hikari.png]]

API별 p95 응답 시간
![[m2m-tuning-compare-p95.png]]

에러 응답 — 튜닝 전 500 응답이 계속 발생 → 튜닝 후 없음
![[m2m-tuning-compare-errors.png]]

API별 초당 요청 수 — 같은 부하가 들어갔는지 확인용 (튜닝 후 약간 많음)
![[m2m-tuning-compare-rps.png]]

대시보드 전체 (튜닝 후)
![[m2m-tuning-after-dashboard.png]]

# 5. 트레이드오프와 남은 과제

## 5-1. 이번 튜닝의 대가
- *쓰기가 느려졌다*: 상품 생성·수정 p95가 16~23% 늘었다. 상품 테이블의 보조 인덱스(PK 제외)가 2개(이름 UNIQUE, 카테고리)에서 6개로 늘어, INSERT·UPDATE마다 갱신할 인덱스가 많아졌기 때문이다. 쇼핑몰은 상품 조회가 등록보다 훨씬 많아서(이번 부하에서 3,605 대 90) 받아들일 만하다. 다만 표본이 90건이라 오차가 크다.
- *같은 상품 주문은 직렬화된다*: 데드락은 없어졌지만, 인기 상품 하나에 주문이 몰리면 줄을 서서 처리된다. 정말 많은 트래픽이라면 조건부 UPDATE(락 시간 최소화)나 재고 예약·큐 같은 구조가 필요하다.

## 5-2. 튜닝 후 남은 1순위 병목: 상품 목록 count 쿼리
튜닝 후 `performance_schema` 1위(COMMIT 제외)는 상품 목록 페이지의 count 쿼리다. 3,590회 호출, 평균 9.62ms, 평균 7,129행을 읽는다. 페이지 번호를 보여 주려고 매 요청마다 해당 카테고리 상품을 전부 센다. 인덱스로는 "세는 행 수" 자체를 줄일 수 없다.

후보
1. 무한 스크롤로 바꾸고 count 없이 다음 페이지 유무만 확인한다(Spring Data `Slice`). API 계약(`totalPages`)이 바뀐다.
2. 카테고리별 상품 수를 따로 저장하는 집계 테이블. 상품 등록·삭제 때 함께 갱신한다(반정규화).
3. count 결과를 짧게 캐싱한다([[Redis]]).

## 5-3. 그 밖의 한계
- *상품명 검색 `LIKE '%검색어%'`*: 앞에 `%`가 있으면 B-Tree 인덱스를 쓸 수 없다. 지금은 최신순 인덱스를 훑다가 12개를 찾으면 멈춰서 흔한 검색어는 빠르다. 하지만 드문 검색어는 결국 전부 읽는다. MySQL `FULLTEXT ... WITH PARSER ngram`(한국어 2글자 단위 색인)과 `MATCH ... AGAINST`로 바꾸는 것이 다음 단계다.
- *주문 목록에 페이지가 없다*: 지금은 회원의 주문을 전부 돌려준다. batch fetch로 SQL 수는 고정됐지만 주문이 수천 건이면 응답 크기와 메모리가 커진다. `Pageable`을 추가해야 한다.
- *BCrypt*: 로그인·가입·비밀번호 변경은 일부러 느린 해시라서 DB와 무관하다. 줄이려면 cost를 낮춰야 하는데 보안이 약해지므로 손대지 않았다.

# 6. 재현 방법
```bash
# 앱 + 모니터링
docker compose --profile full --profile monitoring up -d --build

# 1) 데이터 초기화 (V1~V3 + 대량 데이터, 약 40초)
./loadtest/reset-db.sh
# 2) API별 SQL 수 (부하 없이)
python3 loadtest/sql-per-api.py
# 3) 예열 30초 → 본 측정 3분
docker compose --profile loadtest run --rm k6 run -e WARMUP=1 /scripts/all-apis.js
docker compose --profile loadtest run --rm k6 run /scripts/all-apis.js
# 4) MySQL 쿼리 순위
./loadtest/top-queries.sh 15
# 5) Grafana 캡처 (결과 폴더에 start.epoch / end.epoch 가 있어야 함)
./loadtest/capture-grafana.sh loadtest/results/after
# 6) 동시 주문 정합성
docker compose --profile loadtest run --rm k6 run -e PRODUCT_ID=2 -e USERS=30 /scripts/stock-race.js
```
측정 원본(SQL 수, 쿼리 순위, 실행 계획, k6 출력, 캡처)은 저장소의 `loadtest/results/before`, `loadtest/results/after`에 있다.

# 7. 변경 파일
| 파일 | 내용 |
| --- | --- |
| `backend/.../application.properties` | `default_batch_fetch_size=100` (튜닝 1) |
| `backend/.../repository/CartItemRepository.java` (신규) | 상품별 장바구니 항목 벌크 DELETE (튜닝 2) |
| `backend/.../service/ProductService.java` | 상품 삭제에 벌크 DELETE 사용, 가격순 동점 정렬 방향 통일 (튜닝 2, 3) |
| `backend/.../db/migration/V3__add_product_list_indexes.sql` (신규) | 상품 목록 복합 인덱스 5개 (튜닝 3) |
| `backend/.../repository/ProductRepository.java` | `findAllByIdForUpdate` (`PESSIMISTIC_WRITE`) (튜닝 4) |
| `backend/.../service/OrderService.java` | 주문·취소 시 상품을 id 순서로 잠근 뒤 재고 변경 (튜닝 4) |
| `db/bench/bulk-data.sql` (신규) | 측정용 대량 데이터 |
| `loadtest/reset-db.sh`, `sql-per-api.py`, `top-queries.sh`, `capture-grafana.sh` (신규) | 측정 자동화 |
| `loadtest/k6/all-apis.js` (신규) | 24개 API 부하 시나리오 |
| `monitoring/grafana/generate_dashboard.py` | "API별 요약" 표 패널 추가 |
