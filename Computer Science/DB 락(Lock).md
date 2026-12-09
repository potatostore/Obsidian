---
tags:
  - seed
  - type/concept
  - domain/database
aliases:
  - DB Lock
  - Lock
  - InnoDB Lock
  - 데이터베이스 락
created: 2026-12-09
---

# DB 락(Lock)

> 여러 [[트랜잭션]]이 같은 데이터에 동시에 접근할 때 데이터 정합성과 고립성을 지키기 위해 DBMS가 사용하는 동시성 제어 메커니즘이다.
> 기초에서 배우는 S-Lock(`ls`)·X-Lock(`lx`) 외에도 실제 DB(MySQL InnoDB 기준)는 **권한(호환성) · 잠금 범위(인덱스) · 계층/전략** 세 가지 축으로 락이 동작한다.

---

## 1. 권한(호환성) 기준

| 락 종류 | 약칭 | 허용/차단 규칙 | 대표 SQL |
|---|---|---|---|
| **S-Lock (Shared Lock, 공유 락)** | `ls` | 읽기 락. S-Lock끼리는 동시 획득 가능, X-Lock과는 충돌 | `SELECT ... FOR SHARE` |
| **X-Lock (Exclusive Lock, 배타 락)** | `lx` | 쓰기 락. 다른 트랜잭션의 S-Lock·X-Lock 모두 차단 | `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` |
| **IS / IX-Lock (Intention Lock, 의도 락)** | `IS` / `IX` | 행에 S/X 락을 걸기 전에 **테이블 레벨에 붙여두는 표식** | InnoDB가 행 락 획득 전 자동 부여 |

- **의도 락(IS/IX)의 존재 이유**: 어떤 트랜잭션이 테이블 전체 락(`LOCK TABLES` 등)을 걸려고 할 때 수백만 개 행을 일일이 검사하지 않고, 테이블 레벨의 IS/IX 표식만 보고 즉시 충돌 여부를 판단하기 위해 존재한다.

---

## 2. 잠그는 범위 기준 (MySQL InnoDB 인덱스 락 4종)

MySQL InnoDB의 행 락은 테이블 행 자체가 아니라 **인덱스 레코드**에 걸린다. (인덱스가 없는 컬럼으로 `FOR UPDATE`를 걸면 스캔한 모든 행과 갭에 락이 퍼져 테이블 락처럼 동작할 수 있다.)

### 1) Record Lock (레코드 락)
- 인덱스 레코드 **딱 1건**만 잠근다.
- PK 또는 `UNIQUE` 인덱스로 **이미 존재하는 단일 행**을 조회할 때 걸린다.
- 예: `SELECT * FROM orders WHERE order_id = 1 FOR UPDATE`

### 2) Gap Lock (갭 락)
- 레코드 자체가 아니라 **인덱스 레코드 사이의 '빈 공간(구간)'**을 잠근다.
- 다른 트랜잭션이 그 구간에 새 행을 `INSERT`하지 못하게 막아 **팬텀 리드(Phantom Read)**를 방지한다.
- 범위 조건 조회나 **테이블에 아직 존재하지 않는 값**을 `FOR UPDATE`로 조회할 때 걸린다.

### 3) Next-Key Lock (넥스트 키 락)
- **Record Lock + 바로 앞 Gap Lock**을 합친 락이다.
- MySQL InnoDB 기본 격리 수준(`REPEATABLE READ`)의 기본 행 락 단위다.

### 4) Insert Intention Lock (삽입 의도 락)
- `INSERT` 직전에 "이 갭 안에 새 행을 넣겠다"고 거는 특수한 갭 락이다.
- 같은 갭 구간이라도 **서로 다른 위치**에 삽입하는 `INSERT`끼리는 충돌하지 않아 동시 INSERT 성능을 유지한다.
- 단, 이미 다른 트랜잭션이 잡아 둔 **Gap Lock과는 충돌**한다.

---

## 3. 계층 및 기타 DB 락

### Latch (래치) vs Lock (락)
- **Latch (래치)**: B+Tree 메모리 페이지(16KB), 버퍼 풀 등 **DB 엔진 내부 메모리 자료구조**가 깨지지 않도록 스레드 간 물리적 끼어들기를 막는 초단기 락 (나노~마이크로초 단위, RW-Lock).
- **Lock (락)**: 테이블·행·인덱스의 **논리적 데이터 정합성**을 보호하기 위해 트랜잭션 `COMMIT`/`ROLLBACK`까지 유지되는 락.

### Metadata Lock (MDL, 메타데이터 락)
- 테이블 스키마(구조)를 보호하는 락이다.
- 진행 중인 `SELECT`/트랜잭션이 있으면 `ALTER TABLE`이 MDL 대기에 들어가고, 반대로 `ALTER TABLE`이 대기 중이면 뒤따르는 일반 `SELECT`까지 줄줄이 막혀 운영 장애로 이어질 수 있다.

### Auto-Increment Lock (자동 증가 락)
- `AUTO_INCREMENT` PK를 채번할 때 중복 번호가 나오지 않도록 잠깐 거는 테이블 레벨 락이다.

---

## 4. JPA / 애플리케이션 동시성 제어 전략

| 전략 | 동작 방식 | 장점 / 주의점 | 적합한 상황 |
|---|---|---|---|
| **비관적 락 (Pessimistic Lock)** | DB의 X-Lock(`SELECT ... FOR UPDATE`)을 직접 획득 | 충돌을 원천 차단. 락 대기가 길어지면 처리량 저하·데드락 주의 | 충돌이 잦고 정합성이 치명적인 결제·주문 상태 전이 |
| **낙관적 락 (Optimistic Lock)** | DB 락 없이 `@Version` 컬럼으로 `UPDATE ... WHERE id=? AND version=?` 검사 | 락 대기가 없어 읽기 성능 우수. 충돌 시 예외 발생 → 애플리케이션 재시도 로직 필요 | 충돌이 드문 프로필·게시글 수정 |
| **조건부 원자적 UPDATE** | `UPDATE product SET stock = stock - ? WHERE id = ? AND stock >= ?` | 조회+락+수정을 SQL 1문장으로 끝내 락 유지 시간 최소화 | 재고 차감, 포인트/잔액 증감 |
| **분산 락 (Redis / Named Lock)** | DB 행이 아닌 임의의 문자열 키를 락으로 사용 | 다중 서버 인스턴스 간 동시성 제어 가능. 별도 인프라/타임아웃 관리 필요 | 외부 결제 API 중복 호출 방지, 배치 중복 실행 방지 |

---

## 5. 핵심 원리: UNIQUE 제약과 동시성 (MySQL InnoDB)

### 1) `REPEATABLE READ`에서도 이메일 중복 경합이 발생하는 이유
- InnoDB의 `REPEATABLE READ`는 일반 `SELECT`를 **MVCC 스냅샷 읽기**로 처리해 같은 트랜잭션 안에서의 팬텀 리드를 막는다.
- 하지만 `INSERT` / `UPDATE`는 스냅샷이 아니라 **최신 실제 데이터(Current Read)와 `UNIQUE` 인덱스**를 기준으로 실행된다.
- 따라서 `existsByEmail()`(스냅샷 조회) 시점에는 없던 이메일이라도, 그 사이 다른 트랜잭션이 먼저 커밋했다면 `UPDATE`/`INSERT` 시점에 유니크 제약 위반(`DataIntegrityViolationException`)이 발생한다. (TOCTOU / Write Skew 계열 경합)

### 2) 아직 없는 값에 X-Lock(`FOR UPDATE`)을 걸면 안 되는 이유
- `SELECT ... FROM users WHERE email = 'exam@gmail.com' FOR UPDATE` 실행 시 해당 행이 **아직 테이블에 없으면**, InnoDB는 잠글 레코드가 없어 해당 인덱스 구간에 **Gap Lock**을 건다.
- **불필요한 블로킹**: `'exam@gmail.com'` 주변 구간의 무관한 다른 회원가입·이메일 변경까지 대기하게 된다.
- **데드락 발생**: T1과 T2가 동시에 없는 이메일로 `FOR UPDATE`를 호출하면 **Gap Lock끼리는 호환되어 둘 다 획득**한다. 직후 둘 다 실제 `INSERT`/`UPDATE`(Insert Intention Lock 필요)를 시도하는 순간 서로의 Gap Lock을 기다리며 **데드락**이 발생한다.

### 3) `UNIQUE` 인덱스만으로 나노초 단위 동시 요청이 막히는 이유 (2단계 직렬화)
T1(`INSERT 'exam@gmail.com'`)과 T2(`UPDATE 'exam@gmail.com'`)가 동시에 도착해도 **테이블 락 없이** 완벽히 직렬화된다.

1. **1단계 — 페이지 래치(Page Latch)**: `email` 유니크 B+Tree의 해당 리프 페이지(16KB)를 수정하려면 스레드가 페이지 X-Latch를 잡아야 한다. CPU 레벨에서 둘 중 한 스레드만 먼저 페이지에 진입하므로 "INSERT 도중 UPDATE가 끼어드는 상태"가 물리적으로 불가능하다.
2. **2단계 — 유니크 인덱스 엔트리 락**: 먼저 진입한 T1이 `'exam@gmail.com'` 엔트리를 기록(T1 트랜잭션 ID 표시)하고 래치를 해제하면, 뒤이어 진입한 T2가 그 미커밋 엔트리를 발견한다.
3. **3단계 — S-Lock 대기 후 확정**: T2는 해당 인덱스 엔트리에 **S-Lock**을 요청하며 T1이 끝날 때까지 대기한다.
   - T1 커밋 → T2는 중복 확정으로 즉시 `Duplicate entry` 에러(`DataIntegrityViolationException`) 발생
   - T1 롤백 → T2가 정상 통과하여 저장 성공

> 컬럼 전체가 잠기는 것이 아니라 **정확히 같은 유니크 값의 인덱스 엔트리 1개**에서만 직렬화되므로, 다른 이메일 요청은 병렬로 처리된다.

### 4) JPA에서 `UPDATE` 직후 `flush()`가 필요한 이유
- `User.userId`가 `GenerationType.IDENTITY`일 때 `save()`(INSERT)는 PK 채번을 위해 즉시 SQL이 나가지만, Dirty Checking 기반 `UPDATE`는 **메서드 종료 후 Spring 트랜잭션 프록시의 `commit()` 시점**에 실행된다.
- `flush()` 없이 그대로 반환하면 유니크 충돌이 `try-catch` 밖에서 터져 클라이언트에 **500 Internal Server Error**가 나간다.
- `try { userRepository.flush(); }`로 `UPDATE` 전송 시점만 서비스 내부로 앞당기면 `DataIntegrityViolationException`을 잡아 **400 (`USER_ALREADY_EXIST`)**으로 정확히 변환할 수 있고, DB 왕복 횟수도 늘어나지 않는다.

---

## 6. 실전: ShoppingMall 적용 기준

| 도메인 / 작업 | 선택 전략 | 이유 |
|---|---|---|
| 주문 결제 승인·수정·취소·삭제 (`OrderService`) | **Record Lock (`PESSIMISTIC_WRITE`, `FOR UPDATE`)** | 이미 존재하는 단일 `order_id` / `order_uid` 행의 상태 전이와 재고 복구 이중 실행 방지 |
| 상품 재고 차감 (`ProductRepository.decreaseStock`) | **조건부 원자적 `UPDATE`** | `stock >= quantity` 검사와 차감을 단일 SQL로 처리해 락 유지 시간 최소화 |
| 회원가입·이메일 변경 (`UserService`), 장바구니 생성 (`CartService`) | **DB `UNIQUE` 제약 + `flush()` 예외 변환 (400)** | 존재하지 않는 키의 `FOR UPDATE` 갭 락 데드락을 피하면서 DB 유니크 인덱스로 정합성 100% 보장 |

> [!info]- 🔗 위키 연결
> - 상위: [[데이터베이스 지도]]
> - 수업: [[University/3-1/DB]] (3-1)
> - 개념: [[DB(DataBase)]] · [[트랜잭션]] · [[무결성 제약조건]] · [[ORM(Oriented Relational Mapping)|ORM]]
> - 프로젝트: [[ShoppingMall - 트러블 슈팅 기록]]
