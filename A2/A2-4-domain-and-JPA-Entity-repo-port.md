# DDD AuthServer 핵심 정리 문서

본 문서는 **Domain Entity vs JPA Entity 분리 원칙**, **Setter/메서드 배치 기준**, **Repository Port의 위치(Application vs Domain)** 등
AuthServer 설계 시 반드시 알아야 할 핵심 개념만 요약한 문서입니다.

---

# 1. Domain Entity vs JPA Entity

## ▶ Domain Entity (순수 도메인 모델)

* **비즈니스 규칙의 중심**
* 외부 기술(JPA, Spring, DB)에 완전히 독립
* **Setter 금지**, 상태 변경은 반드시 의미 있는 도메인 메서드로만 수행
* 값 검증은 Value Object에서 처리
* 예)

  ```java
  public class User {
      private final UserId id;
      private Email email;
      private UserStatus status;

      public void activate() { this.status = ACTIVE; }
      public void delete() { this.status = DELETED; }
  }
  ```

## ▶ JPA Entity (Persistence 전용 모델)

* DB 테이블과 1:1 매핑되는 **데이터 구조체**
* 영속성 보존이 목적 (행동 최소화)
* Setter 최소화 or protected 유지
* Domain Entity로 변환하는 팩토리/Mapper만 존재
* 예)

  ```java
  @Entity
  class UserJpaEntity {
      @Id @GeneratedValue
      private Long id;
      private String email;
      private String status;
  }
  ```

## ▶ 둘을 분리하는 이유

1. 도메인을 외부 기술로부터 완전히 분리해 유지보수성 극대화
2. 도메인 테스트가 쉬워짐
3. 인프라 교체(JPA→Mongo) 시 도메인이 영향받지 않음
4. "행동은 도메인, 데이터 구조는 JPA" 라는 역할 분리가 명확함

---

# 2. Setter 금지 + 도메인 행동 메서드 규칙

## ▶ Domain Entity → Setter 금지

* 상태 변화는 반드시 **의미 있는 행동 메서드로 표현**
* 예: deactivate(), restore(), changeEmail(), revokeCredential()

## ▶ JPA Entity → Setter 최소한 허용 가능

* 단, 도메인 규칙을 적용하지 말 것
* 대부분 **protected constructor + no setter** + Builder/Mapper로 처리

## ▶ 왜 Setter를 금지하는가?

* 도메인 규칙이 사라지고 외부에서 무분별하게 변경됨
* 절차적 코드로 퇴화
* 불변성이 깨짐 → 버그 증가
* 명확한 이벤트/상태 전이가 사라짐

---

# 3. Repository Port 위치 (Application vs Domain)

## ◼ 두 가지 관점이 존재한다

1. **전통 Layered DDD**: Port를 **Domain Layer에 위치**
2. **Hexagonal / Clean Architecture**(현대 실무): Port를 **Application Layer에 위치**

## ▶ 권장: Port는 Application Layer에 둔다 (현대 표준)

```
domain/
  User.java
  UserDomainService.java

application/
  port/
    UserRepository.java   ← Port
  service/
    UserService.java

infrastructure/
  JpaUserRepositoryAdapter.java ← Adapter
```

## ▶ 이유

### 1) Repository는 도메인 규칙이 아니다

* 저장/조회는 **도메인을 활용하는 프로세스(Application)의 책임**

### 2) Domain을 더 순수하게 유지 가능

* Domain은 오직 규칙/모델만 포함

### 3) Hexagonal 구조의 책임 분리가 명확함

* Application = 외부와 통신하는 주체
* Domain = 규칙
* Infrastructure = 기술 구현

### 4) 실무 대규모 서비스 대부분 Application Port 구조

---

# 4. 패키지 구조 Best Practice (Domain-first + Hexagonal)

```bash
user/
  domain/ # domain entity, VO, 
    User.java
    UserStatus.java

  application/
    port/
      UserRepository.java
    service/
      RegisterUserService.java
      DeleteUserService.java

  infrastructure/
    persistence/
      UserJpaEntity.java
      JpaUserRepositoryAdapter.java
      UserJpaRepository.java  # interface
```

* Domain은 누구에게도 의존하지 않음
* Application이 Port 보유
* Infrastructure가 Port 구현
* JPA Entity는 Infrastructure 전용

---

# 5. 삭제/복구 도메인 정책 요약

## ▶ Soft Delete 방식 (정석)

* User.status = DELETED
* User.deletedAt = now()
* Credential 등도 동일 정책 적용

## ▶ 복구 가능 기간 체크

```java
boolean canRestore() {
    return deletedAt != null &&
           deletedAt.plusDays(30).isAfter(now());
}
```

## ▶ 영구 삭제 처리

* 배치 스케줄러가 30일 지난 soft-deleted 레코드 물리 삭제

---

# 6. 핵심 요약 (짧게)

### ✔ Domain Entity

* 진짜 비즈니스 규칙과 행동
* 로직 존재, JPA 모름, Setter 금지

### ✔ JPA Entity

* 데이터 구조체
* Setter 최소, 행동 없음
* Domain과 분리

### ✔ Repository Port는 Application Layer가 정석

* Domain은 더 순수해짐
* Hexagonal/Clean Architecture 표준
* Infra 구현체는 Infrastructure에 둠

### ✔ 삭제/복구 정책

* Soft delete + deletedAt 비교
* 30일 내 복구, 이후 물리 삭제

---

필요하면 **전체 구조 UML**, **User/Credential Aggregate 설계도**,
**실제 프로젝트 템플릿**, **코딩 컨벤션 문서화 버전**까지 확장해줄 수 있습니다.
