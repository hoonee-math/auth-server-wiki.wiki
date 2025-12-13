## 0. 전체 공통 아키텍처 규칙 (Plan 전체에 공통 적용)

### 0-0. Bounded Context 패키지 구조

* **두 개의 주요 Bounded Context**:
  1. **User BC**: 사용자 계정 상태 관리
  2. **Auth BC**: 인증/인가 (Identity & Access Management)

* **Auth BC 내부 서브모듈**:
  * `auth/credential/` - 인증 수단 관리 (LOCAL password, OAuth providers)
  * `auth/session/` - 세션 관리 (device sessions)
  * `auth/token/` - 토큰 관리 (JWT, RefreshToken)
  * `auth/facade/` - Auth Facade (통합 API: 회원가입, 로그인 등)

* **최종 패키지 구조**:
```
com.example.authserver/
├── common/              # 공통 인프라
├── user/                # User BC
│   ├── domain/
│   ├── application/port/{in,out}/
│   └── infrastructure/persistence/
├── auth/                # Auth BC
│   ├── credential/      # 인증 수단 서브모듈
│   │   ├── domain/
│   │   ├── application/port/{in,out}/
│   │   └── infrastructure/{persistence,security}/
│   ├── session/         # 세션 관리 서브모듈
│   │   ├── domain/
│   │   ├── application/port/{in,out}/
│   │   └── infrastructure/persistence/
│   ├── token/           # 토큰 관리 서브모듈
│   │   ├── domain/
│   │   ├── application/port/{in,out}/
│   │   └── infrastructure/{persistence,jwt}/
│   └── facade/          # Auth Facade
│       ├── application/port/in/
│       └── presentation/
└── presentation/security/  # 공통 Security Filter
```

* **장점**:
  * BC 경계가 명확함 (`user` vs `auth`)
  * Auth BC 내부는 논리적으로 응집된 서브모듈로 구성
  * OAuth, MFA 등 추가 인증 수단도 `auth` 하위에 자연스럽게 확장

* **Plan 문서 적용**:
  * A3~A5 작업 시 패키지 경로를 `auth/credential/`, `auth/session/`, `auth/token/`으로 명시
  * A6 Auth Facade는 `auth/facade/`로 위치

### 0-1. Repository Port 위치 통일

* 모든 Repository 인터페이스는 **Application Layer의 Driven Port**로 둔다.

  * 위치:

    * `user/application/port/out/UserRepository`
    * `auth/credential/application/port/out/AuthCredentialRepository`
    * `auth/session/application/port/out/DeviceSessionRepository`
    * `auth/token/application/port/out/RefreshTokenRepository`
  * Infrastructure:

    * `.../infrastructure/persistence/*RepositoryAdapter` 등으로 구현

### 0-2. UseCase 인터페이스 패키지 통일 (Port-In)

* 모든 유스케이스 인터페이스는 **Port-In**으로 본다.

  * 위치:

    * `*/application/port/in/...UseCase`
  * Plan 문서 내에 `application/usecase` 라고 돼 있으면 전부
    `application/port/in` 으로 수정.

### 0-3. PasswordHashingService 최종 권장 방향

> **"비밀번호 해싱/검증은 외부 기술이므로 Port-Out으로 둔다."**

* Port 정의:

  * `auth/credential/application/port/out/PasswordHashingPort` (이름은 Port임이 드러나게)
  * 책임:

    * `String hash(RawPassword raw)`
    * `boolean matches(RawPassword raw, PasswordHash hashed)` 등
* 구현체:

  * `auth/credential/infrastructure/security/BcryptPasswordHashingAdapter`
  * Bcrypt/Argon2 같은 암호 라이브러리에 의존하는 코드는 전부 여기로.
* Domain 쪽 원칙:

  * Domain 엔티티/도메인 서비스는 **해싱 알고리즘을 직접 몰라야 한다.**
  * 다만, “비밀번호가 일치하는지 판단하는 규칙”은 Domain이 갖고,

    * 구현은 Port를 통해서만 호출.
  * 예:

    * `AuthenticationDomainService`(domain)가 `PasswordHashingPort`에 의존.

### 0-4. TokenProvider (JWT 등) 권장 방향

* `JwtTokenProvider` 같은 외부 라이브러리 의존이 강한 컴포넌트도 **Port-Out으로 추상화**하는 방향을 권장.

  * `auth/token/application/port/out/TokenProvider`

    * `String createAccessToken(UserId, ...)`
    * `ParsedToken parse(String token)`
    * `boolean isExpired(Token)` 등
  * `auth/token/infrastructure/jwt/JwtTokenProviderAdapter` 에서 구체 구현.
* 필수는 아니지만, PasswordHashing과 같은 기준을 적용하면 구조가 일관됨.

### 0-5. DB 제약과 soft delete 정책의 정렬

* User 삭제 정책:

  * 비즈니스 플로우: `User.status = DELETED` 로 soft delete
  * 실제 물리 삭제는 운영/관리용 시나리오에서만 사용.
* 이 정책에 맞춰:

  * FK `ON DELETE CASCADE`는 "강제 물리 삭제 시 보호장치"라는 주석을 Plan에 명시.
  * `users.email` unique 조건은

    * **정책 먼저 확정**:

      * `status = 'ACTIVE'`만 막을지,
      * `status <> 'DELETED'`를 막을지.
    * 그리고 A2 요약 + ERD 둘 다 같은 조건으로 맞추기.

### 0-6. JPA Entity Update 패턴 (DDD + JPA 현실 조합)

> **"Domain은 비즈니스 규칙을 결정하고, Infrastructure는 영속성 동기화를 담당한다"**

* **핵심 원칙**:
  * Domain Entity에서 비즈니스 로직 실행 (`user.markAsDeleted()`)
  * Repository Adapter는 **영속성 컨텍스트 활용 + 동기화**만 수행
  * Infrastructure에서 JPA Entity를 수정하는 것 ≠ DDD 위반
  * 비즈니스 **판단**이 Infrastructure에 있으면 위반, **기술적 동기화**는 정당한 책임

* **JPA Entity 수정 패턴** (UPDATE 시):
  1. ❌ **reconstruct() + merge**: 새 객체 생성 → merge 시 null 필드 덮어씀 위험
  2. ❌ **Setter 남발**: 캡슐화 위배, 어디서든 변경 가능
  3. ✅ **find + applyDomainChanges + dirty checking**:
     - 영속성 컨텍스트 내 엔티티 조회
     - Domain 결정을 JPA Entity에 반영
     - JPA Auditing(`@LastModifiedDate`) 정상 작동
     - Dirty Checking으로 자동 UPDATE

* **JpaEntity 메서드 네이밍**:
  * `applyDomainChanges(...)` 권장 - "Domain의 결정을 반영"이라는 의도 명확
  * `update(...)` - 간결하지만 능동적 수정으로 오해 가능
  * **선택 기준**: 프로젝트 일관성 우선

* **Repository Adapter 구현 패턴**:
  ```java
  @Override
  public User save(User domain) {
      if (domain.getId() == null) {
          // 신규: JPA Auditing이 createdAt/updatedAt 자동 설정
          UserJpaEntity entity = UserMapper.toJpaEntity(domain);
          return UserMapper.toDomain(jpaRepository.save(entity));
      }

      // 수정: 영속성 컨텍스트 활용
      UserJpaEntity entity = jpaRepository.findById(domain.getId().value())
          .orElseThrow();

      // Domain의 결정을 JPA Entity에 반영 (기술적 동기화)
      entity.applyDomainChanges(
          domain.getEmail().value(),
          domain.getUsername().value(),
          domain.getStatus()
      );

      // save() 호출도 가능하지만 Dirty Checking만으로도 충분
      return UserMapper.toDomain(jpaRepository.save(entity));
  }
  ```

* **UserMapper.toJpaEntity() 간소화**:
  * UPDATE 시에는 이 메서드를 호출하지 않음
  * ID가 있으면 예외를 던지거나, 신규 생성만 처리하도록 명확화

* **reconstruct() 메서드**:
  * **제거 가능**: UPDATE 패턴에서 사용하지 않음
  * **유지 가능**: 유틸성 메서드로 간주, 미래 확장성 고려
  * **선택 기준**: 코드 명확성 vs 확장성

* **참조**:
  * 의사결정 문서: `docs/architecture/decisions/A3-1-jpa-entity-update-pattern.md`
  * 적용 시점: A3-1 (User 모듈 리팩토링)

---

## 1. A2 – User 모듈

### 1-1. 삭제 방식 설명 통일

* Plan A2 초반부에 남아 있는 “User 삭제 시 Domain Event 발행해서 각 모듈 동기화” 문구 제거.
* 최종 설계는 다음처럼 명시:

  * User 삭제는

    * `DeleteAccountUseCase`(Auth Facade)에서
    * User / Credential / Session / Token을 **한 트랜잭션**에서 처리.
  * User 모듈에서 별도 DomainEvent를 발행해 각 모듈이 비동기 처리하는 구조가 아님.

### 1-2. UserRepository 역할 명확화

* `UserRepository`는 다음 정도만 책임:

  * `findById`, `save`, 상태 기반 조회 등 “계정 상태 관리” 중심.
* 이메일 중복 검사:

  * 더 이상 `UserRepository.existsByEmail()` 같은 메서드는 두지 않는다.
  * 이메일/로그인은 Credential BC 책임 (A3, A6에서 설명).

### 1-3. users.email Unique 조건 문구 정리

* 정책 결정에 따라 Plan A2에 명시:

  * 예) “`users(email)` unique index는 `status <> 'DELETED'` 조건으로 걸린다” 또는
  * “`status = 'ACTIVE'` 기준으로만 유일성을 보장한다”
* 같은 내용을 ERD 문서에도 동일하게 반영.

---

## 2. A3 – Credential 모듈

### 2-1. AuthCredentialRepository 위치 수정

* Plan A3에 나오는 위치를 다음으로 변경:

  * `auth/credential/application/port/out/AuthCredentialRepository`
* 설명:

  * “AuthCredential Aggregate의 영속화를 담당하는 Driven Port”
  * JPA 구현체는 Infrastructure에 둔다.

### 2-2. PasswordHashingPort 반영

* Plan A3-4 (PasswordHashingService 관련 부분)를 아래처럼 정리:

1. Port 정의

   * `auth/credential/application/port/out/PasswordHashingPort`
2. Domain 사용 방식

   * Domain(Service or Entity)은 이 Port를 의존성으로 받아서 사용.
   * ex) `AuthenticationDomainService`:

     * `authenticate(email, rawPassword)`

       * `AuthCredential` 조회
       * `hashingPort.matches(rawPassword, credential.getPasswordHash())` 호출
3. 구현체 위치

   * `auth/credential/infrastructure/security/BcryptPasswordHashingAdapter`

* “Domain에 PasswordHashingService 인터페이스를 둔다”는 식의 표현은 삭제하고,

  * “Domain에서 사용하는 기술 Port는 Application Layer에 정의된다”로 문구 통일.

### 2-3. CredentialFactory / 생성 책임 정리

* 만약 `AuthCredentialFactory`를 쓴다면:

  * Domain에 둘 수 있지만 **raw password를 받지 않는다**:

    * `AuthCredentialFactory.create(email, PasswordHash hash, ...)`
  * raw → hash 변환은 Application Layer에서 `PasswordHashingPort`를 통해 끝낸 뒤 넘겨준다.
* Plan에 “Factory가 Port에 직접 의존하는 형태”를 피하도록 서술.

### 2-4. 이메일 중복 검사 책임 명시

* A3 또는 A6에 걸쳐 분산되어 있던 내용을 정리해서 A3 쪽에도 명확히 적는다:

  * 이메일/로그인 중복 검사는 **Credential BC 책임**.
  * 대표 시그니처 예:

    * `boolean existsByEmailAndProvider(Email email, AuthProvider provider)`
  * User 모듈에서는 이메일 기반 중복 검사를 하지 않는다.

---

## 3. A4 – Session 모듈

### 3-1. DeviceSessionRepository 위치 수정

* `auth/session/domain/DeviceSessionRepository` →
  `auth/session/application/port/out/DeviceSessionRepository` 로 변경.
* Plan 설명도:

  * “Session Aggregate용 Repository Port”로 정리.

### 3-2. FK + soft delete 주석 추가

* `user_device_sessions.user_id` FK에 대해 Plan A4-6에 다음 내용 반영:

  * FK는 `ON DELETE CASCADE`이지만,
  * 실제 계정 삭제 플로우는

    * User soft delete + `DeviceSessionRepository.deleteAllByUserId(...)`로 처리.
  * CASCADE는 “운영에서 강제 물리 삭제할 때의 안전장치”라는 점을 명시.

---

## 4. A5 – Token 모듈

### 4-1. RefreshTokenRepository 위치 수정

* `auth/token/domain/RefreshTokenRepository` →
  `auth/token/application/port/out/RefreshTokenRepository`
* 설명:

  * “RefreshToken Aggregate Root를 위한 Repository Port”

### 4-2. FK + soft delete 주석 추가

* `refresh_tokens.user_id` FK 역시:

  * Plan A5-6에

    * “실제 DeleteAccountUseCase에서는 soft delete + `deleteAllByUserId`로 처리하며,
      CASCADE는 물리 삭제 시를 위한 것”이라는 설명 추가.

### 4-3. TokenProvider Port-Out 도입(권장)

* A5-7 등에서 `JwtTokenProvider`를 직접 사용하는 부분이 있다면 다음처럼 정리:

1. Port

   * `auth/token/application/port/out/TokenProvider`
2. 책임

   * Access/Refresh 토큰 발급, 파싱, 검증
3. 구현체

   * `auth/token/infrastructure/jwt/JwtTokenProviderAdapter`
4. 다른 모듈(예: Security Filter)은 이 Port를 통해서만 JWT 기능 사용

---

## 5. A6 – Auth Facade 모듈

### 5-1. 이메일 중복 검사 로직 수정 (가장 중요한 부분)

* Plan A6-2에서 `UserRepository.existsByEmail()` 기반으로 중복 검사하던 설명을 전부 변경:

1. 중복 검사는 Credential 모듈을 통해 수행:

   * `AuthCredentialRepository.existsByEmailAndProvider(email, LOCAL)`
   * 또는 `findByEmailAndProvider(...)` 후 존재 여부 판단
2. User 모듈은 계정 상태(활성/삭제/정지 등)만 담당.

* 테스트/시나리오 설명에도:

  * “이미 같은 이메일의 LOCAL Credential이 존재할 때 예외 발생”으로 정리.

### 5-2. Login 흐름에서 PasswordHashingPort 사용 방식 명확화

* Plan A6-3의 흐름을 다음 구조로 맞춘다:

1. 의존성

   * `AuthCredentialRepository` (port/out)
   * `PasswordHashingPort` (port/out)
   * (선택) `AuthenticationDomainService` (domain)
2. 처리 흐름

   * Credential 조회
   * Domain(Service)에 `PasswordHashingPort`를 넘기거나, 주입된 상태에서

     * `authDomainService.authenticate(email, rawPassword)` 호출
3. PasswordHashingPort를 Application 곳곳에서 직접 호출하기보다는:

   * “비밀번호 일치 판단”은 Domain(Service)에 모아두고,
   * Application은 그 결과(성공/실패)만 사용.

### 5-3. DeleteAccountUseCase 의존 구조(권장 방향)

* 현재 구조(Repo 직접 호출)도 동작은 하지만, 권장 리팩토링 방향은 다음과 같이 정리:

1. 각 BC에 Port-In UseCase 추가

   * `DeleteUserUseCase` (User BC)
   * `DeleteCredentialsByUserUseCase` (Credential BC)
   * `RevokeAllSessionsUseCase` (Session BC)
   * `DeleteTokensByUserUseCase` (Token BC)
2. Auth Facade의 `DeleteAccountUseCase`는

   * 위 네 Port-In을 같은 트랜잭션 안에서 순서대로 호출하는 **조합 유스케이스**로 정의.
3. Plan A6-7에:

   * “1차 구현에서는 Repository Port에 직접 접근해도 되지만,
     권장 구조는 ‘각 BC의 UseCase를 조합하는 Orchestrator’로 리팩토링하는 것”이라고 명시할 수 있음.

### 5-4. Port-In/Out 경로 표기 정리

* A6 전체에서 의존성 표기에 다음처럼 경로를 명시:

  * Port-In:

    * `auth/application/port/in/SignupUseCase`
    * `auth/application/port/in/LoginUseCase`
    * `auth/application/port/in/DeleteAccountUseCase`
  * Port-Out:

    * `user/application/port/out/UserRepository`
    * `auth/credential/application/port/out/AuthCredentialRepository`
    * `auth/session/application/port/out/DeviceSessionRepository`
    * `auth/token/application/port/out/RefreshTokenRepository`
    * `auth/credential/application/port/out/PasswordHashingPort`
    * `auth/token/application/port/out/TokenProvider`(도입 시)

---

## 6. A7 – Security & /api/me

### 6-1. Filter에서 사용하는 의존성의 레이어 정리

* JwtAuthenticationFilter (또는 SecurityFilter) 등에서 사용하는 의존성 정리:

  * Port-Out:

    * `auth/session/application/port/out/DeviceSessionRepository`
    * `auth/token/application/port/out/TokenProvider` (또는 JwtTokenProviderAdapter)
  * Port-In:

    * `user/application/port/in/GetUserProfileUseCase`
    * `user/application/port/in/DeleteUserUseCase` 등

* Plan A7-2, A7-4에서 이런 UseCase/Repository를 사용할 때,

  * “어느 레이어의 Port인지”를 명확히 적어준다.

### 6-2. /api/me, 삭제 API에서의 UseCase 위치

* `/api/me` 관련된 컨트롤러는:

  * `GetUserProfileUseCase` (Port-In)를 사용
* 계정 삭제 API는:

  * `auth/application/port/in/DeleteAccountUseCase`를 사용
  * 내부에서 User/Credential/Session/Token을 조합하는 Orchestrator 역할이라고 Plan에 설명.

---