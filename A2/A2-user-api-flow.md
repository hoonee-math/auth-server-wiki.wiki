# User 모듈 API 요청 흐름 정리

> User BC (Bounded Context)의 핵심 API 흐름과 파일 구조 매핑
>
> **작성일**: 2025-01-XX (A3-1 진행 중)
> **목적**: User 모듈의 요청 흐름을 파일 트리와 테스트 코드에 매핑하여 아키텍처 이해도 향상

---

## 📂 User 패키지 구조 및 흐름 표기

```
user/
├── domain/                                    # [1] Domain Layer - 순수 비즈니스 로직
│   ├── User.java                             # [1A][1B][1C] Aggregate Root
│   │                                         #   - create()      : [1C] 신규 사용자 생성
│   │                                         #   - reconstruct() : [1A][1B] DB에서 복원
│   │                                         #   - markAsDeleted(): [1B] 탈퇴 처리
│   ├── UserId.java                           # [1A][1B][1C] Value Object - 사용자 ID
│   ├── Email.java                            # [1A][1B][1C] Value Object - 이메일 (소문자 정규화)
│   ├── Username.java                         # [1A][1B][1C] Value Object - 사용자명 (trim)
│   ├── UserStatus.java                       # [1A][1B][1C] Enum (ACTIVE, DELETED, SUSPENDED)
│   ├── UserNotFoundException.java            # [1A][1B] Domain Exception
│   ├── InvalidEmailException.java            # [1A][1B][1C] Domain Exception
│   └── InvalidUsernameException.java         # [1A][1B][1C] Domain Exception
│
├── application/                               # [2] Application Layer - UseCase 구현
│   ├── port/
│   │   ├── in/                               # Driving Ports (외부 → 애플리케이션)
│   │   │   ├── GetUserProfileUseCase.java   # [2A] 프로필 조회 인터페이스
│   │   │   └── DeleteUserUseCase.java       # [2B] 사용자 탈퇴 인터페이스
│   │   └── out/                              # Driven Ports (애플리케이션 → 외부)
│   │       └── UserRepository.java          # [2A][2B][2C] Repository Port 인터페이스
│   │
│   ├── service/
│   │   ├── UserProfileService.java          # [2A] 프로필 조회 구현체 (applicaiton/port/in/GetUserProfileUseCase.java 구현체)
│   │   │                                     #   ① Repository에서 User 조회
│   │   │                                     #   ② UserProfileResult 생성
│   │   └── DeleteUserService.java           # [2B] 사용자 탈퇴 구현체 (applicaiton/port/in/DeleteUserUseCase 구현체)
│   │                                         #   ① Repository에서 User 조회
│   │                                         #   ② User.markAsDeleted() 호출
│   │                                         #   ③ Repository.save()
│   └── dto/
│       ├── UserProfileResult.java           # [2A] 프로필 조회 결과 (userId, email, username)
│       └── DeleteUserCommand.java           # [2B] 탈퇴 요청 명령 (userId)
│
└── infrastructure/                            # [3] Infrastructure Layer - 기술적 구현
    └── persistence/
        ├── UserJpaEntity.java               # [3A][3B][3C] JPA Entity (users 테이블 매핑) (BaseEntity 상속 createdAt, updatedAt 필드 포함)
        │                                     #   - create()              : [3C] 신규 생성
        │                                     #   - applyDomainChanges()  : [3B] Domain 변경사항 반영
        ├── UserJpaRepository.java           # [3A][3B][3C] Spring Data JPA Repository
        ├── JpaUserRepositoryAdapter.java    # [3A][3B][3C] Repository Port 구현체 (applicaiton/port/out/UserRepository.java 구현체)
        │                                     #   - save()   : [3B][3C] Domain → JPA Entity 변환 및 저장
        │                                     #   - findById(): [3A][3B] JPA Entity → Domain 변환
        └── UserMapper.java                  # [3A][3B][3C] Domain ↔ JPA Entity 변환
                                              #   - toDomain()   : [3A][3B] JPA Entity → Domain
                                              #   - toJpaEntity(): [3C] Domain → JPA Entity (신규만)
```

---

## 🔄 API 요청 흐름 상세

### Flow A: 사용자 프로필 조회 (GET /api/me)

**요청 흐름**:
```
[Controller] (A7-4 예정)
    ↓ UserId
[2A] UserProfileService.getProfile(userId)
    ↓ ① userRepository.findById(userId)
[3A] JpaUserRepositoryAdapter.findById(userId)
    ↓ ② jpaUserRepository.findById(id)
[3A] UserJpaRepository (Spring Data JPA)
    ↓ ③ SQL: SELECT * FROM users WHERE id = ?
[DB] PostgreSQL - users 테이블
    ↑ ④ UserJpaEntity (createdAt, updatedAt 포함)
[3A] UserMapper.toDomain(entity)
    ↑ ⑤ User.reconstruct() 호출
[1A] User Domain Entity 생성
    ↑ ⑥ Optional<User> 반환
[2A] UserProfileService
    ↑ ⑦ new UserProfileResult(userId, email, username)
[Controller] UserProfileResult 응답
```

**관련 테스트**:
- `UserProfileServiceTest.getProfile_ExistingUser_ReturnsProfile()`
  - Repository Mock으로 User 조회
  - UserProfileResult 반환 검증
- `UserProfileServiceTest.getProfile_NonExistingUser_ThrowsException()`
  - 존재하지 않는 사용자 조회 시 UserNotFoundException 발생
- `JpaUserRepositoryAdapterTest.findById_ExistingUser_ReturnsUser()`
  - 실제 DB 조회 통합 테스트
  - JPA Entity → Domain Entity 변환 검증

**핵심 파일**:
- `[1A]` `User.java` - `reconstruct()` 팩토리 메서드
- `[2A]` `GetUserProfileUseCase.java`, `UserProfileService.java`
- `[3A]` `JpaUserRepositoryAdapter.java`, `UserMapper.toDomain()`

---

### Flow B: 사용자 탈퇴 (DELETE /api/me)

**요청 흐름**:
```
[Controller] (A7-4 예정) - DELETE /api/me
    ↓ UserId (from @AuthenticationPrincipal)
[2B] DeleteUserService.delete(command)
    ↓ ① userRepository.findById(userId)
[3B] JpaUserRepositoryAdapter.findById(userId)
    ↓ ② DB 조회 (Flow A와 동일)
[1B] User Domain Entity (status = ACTIVE)
    ↓ ③ user.markAsDeleted()  # 비즈니스 로직 실행
[1B] User Domain Entity (status = DELETED)
    ↓ ④ userRepository.save(user)
[3B] JpaUserRepositoryAdapter.save(user)
    ↓ ⑤ jpaRepository.findById(id)  # 기존 JPA Entity 조회 (영속성 컨텍스트)
[3B] UserJpaEntity (영속 상태)
    ↓ ⑥ entity.applyDomainChanges(email, username, status)
[3B] UserJpaEntity (status = DELETED, updatedAt 갱신 대기)
    ↓ ⑦ JPA Dirty Checking (트랜잭션 커밋 시)
[DB] SQL: UPDATE users SET status = 'DELETED', updated_at = NOW() WHERE id = ?
    ↑ ⑧ Domain Entity 반환
[Controller] 204 No Content 응답
```

**관련 테스트**:
- `DeleteUserServiceTest.delete_ActiveUser_StatusChangedToDeleted()`
  - markAsDeleted() 호출 및 status 변경 검증
  - Repository.save() 호출 검증
- `DeleteUserServiceTest.delete_AlreadyDeletedUser_ThrowsException()`
  - 이미 탈퇴한 사용자 재탈퇴 시 IllegalStateException
- `JpaUserRepositoryAdapterTest.save_UpdatedUser_StatusChangedAndUpdatedAtRefreshed()`
  - 실제 DB 업데이트 + updatedAt 갱신 검증
  - Dirty Checking 동작 확인
- `JpaUserRepositoryAdapterTest.fullFlow_SignupToWithdrawal()`
  - 회원가입 → 조회 → 탈퇴 전체 플로우 통합 테스트

**핵심 파일**:
- `[1B]` `User.java` - `markAsDeleted()` 비즈니스 로직
- `[2B]` `DeleteUserUseCase.java`, `DeleteUserService.java`
- `[3B]` `JpaUserRepositoryAdapter.save()`, `UserJpaEntity.applyDomainChanges()`

**아키텍처 포인트**:
- **Domain Layer**: 비즈니스 규칙 결정 (`markAsDeleted()`)
- **Infrastructure Layer**: 영속성 동기화 (`applyDomainChanges()` + Dirty Checking)
- **DDD 준수**: Infrastructure가 Domain의 결정을 반영 (기술적 동기화 ≠ DDD 위반)

---

### Flow C: 신규 사용자 생성 (회원가입)

**요청 흐름**:
```
[Auth Facade] (A6 예정) - SignupUseCase
    ↓ email, username
[1C] User.create(email, username)
    ↓ ① Email.of(email)  # 소문자 정규화
    ↓ ② Username.of(username)  # trim
[1C] User Domain Entity (id = null, status = ACTIVE)
    ↓ ③ userRepository.save(user)
[3C] JpaUserRepositoryAdapter.save(user)
    ↓ ④ UserMapper.toJpaEntity(user)
    ↓ ⑤ user.getId() == null 확인 (신규 생성 검증)
    ↓ ⑥ UserJpaEntity.create(email, username, status)
[3C] UserJpaEntity (id = null, createdAt/updatedAt = null)
    ↓ ⑦ jpaUserRepository.save(entity)
[DB] SQL: INSERT INTO users (email, username, status, created_at, updated_at) VALUES (?, ?, ?, NOW(), NOW())
    ↑ ⑧ UserJpaEntity (id = 생성됨, createdAt/updatedAt = JPA Auditing 자동 설정)
[3C] UserMapper.toDomain(savedEntity)
    ↑ ⑨ User.reconstruct(id, email, username, status)
[1C] User Domain Entity (id = 생성됨)
    ↑ ⑩ User 반환
[Auth Facade] 회원가입 완료
```

**관련 테스트**:
- `JpaUserRepositoryAdapterTest.save_NewUser_AssignsIdAndAuditFields()`
  - 신규 User 저장 시 ID 자동 할당
  - JPA Auditing 필드 (createdAt, updatedAt) 자동 설정 검증
- `JpaUserRepositoryAdapterTest.mapping_ValueObjects_PreservedCorrectly()`
  - Email 소문자 정규화 검증 (`VALUE@EXAMPLE.COM` → `value@example.com`)
  - Username trim 검증 (`"  김테스트  "` → `"김테스트"`)
- `UserTest.create_ValidInput_CreatesActiveUser()`
  - Domain Entity 생성 로직 단위 테스트

**핵심 파일**:
- `[1C]` `User.java` - `create()` 팩토리 메서드
- `[1C]` `Email.java`, `Username.java` - Value Object 검증 및 정규화
- `[3C]` `UserMapper.toJpaEntity()`, `UserJpaEntity.create()`
- `[3C]` `BaseEntity.java` - JPA Auditing 필드 제공

**아키텍처 포인트**:
- **Value Object 검증**: Domain Layer에서 이메일 형식, 사용자명 길이 검증
- **JPA Auditing**: Infrastructure Layer에서 createdAt/updatedAt 자동 관리
- **ID 생성**: DB의 IDENTITY 전략 사용 (JPA가 관리)

---

## 🧪 테스트 코드 매핑

### 1. 단위 테스트 (Mocking)

| 테스트 클래스 | 테스트 대상 | 검증 항목 | 관련 Flow |
|--------------|------------|----------|-----------|
| `UserProfileServiceTest` | UserProfileService | - 존재하는 사용자 조회<br>- 존재하지 않는 사용자 예외 | Flow A |
| `DeleteUserServiceTest` | DeleteUserService | - 정상 탈퇴 (status 변경)<br>- 존재하지 않는 사용자 예외<br>- 이미 탈퇴한 사용자 예외 | Flow B |
| `UserTest` | User Aggregate | - create() 팩토리<br>- markAsDeleted() 로직<br>- equals/hashCode | Flow C, Flow B |
| `EmailTest` | Email Value Object | - 유효한 이메일 형식<br>- 소문자 정규화<br>- 잘못된 형식 예외 | Flow A, B, C |
| `UsernameTest` | Username Value Object | - 유효한 길이 (1~20자)<br>- trim 처리<br>- 잘못된 길이 예외 | Flow A, B, C |

### 2. 통합 테스트 (Real DB)

| 테스트 클래스 | 테스트 대상 | 검증 항목 | 관련 Flow |
|--------------|------------|----------|-----------|
| `JpaUserRepositoryAdapterTest` | JpaUserRepositoryAdapter | **save() 메서드:**<br>- 신규 User 저장 (ID, Audit 필드 자동 할당)<br>- User 상태 변경 후 업데이트 (Dirty Checking)<br><br>**findById() 메서드:**<br>- 존재하는 User 조회<br>- 존재하지 않는 User 조회 (empty)<br><br>**Domain ↔ JPA 변환:**<br>- 저장 후 조회한 User equals 검증<br>- Value Object 정규화 보존<br><br>**비즈니스 시나리오:**<br>- 회원가입 → 조회 → 탈퇴 전체 플로우 | Flow A, B, C |

### 3. 테스트 커버리지

```
user/
├── domain/          ✅ 단위 테스트 (UserTest, EmailTest, UsernameTest)
├── application/     ✅ 단위 테스트 (Service Mocking)
└── infrastructure/  ✅ 통합 테스트 (실제 DB)
```

**총 테스트 수**: 61개 (단위 53개 + 통합 8개)

---

## 🏗️ 아키텍처 패턴 요약

### 1. Port-Adapter (Hexagonal) 패턴

| Layer | 역할 | Flow에서의 책임 |
|-------|------|---------------|
| **Domain** | 비즈니스 로직 | `[1A][1B][1C]` Aggregate Root, Value Object, 도메인 규칙 |
| **Application** | UseCase 구현 | `[2A][2B]` Port-In 구현, Port-Out 호출 |
| **Infrastructure** | 기술적 구현 | `[3A][3B][3C]` Repository Adapter, JPA Entity, DB 연동 |

### 2. DDD + JPA 현실 조합 패턴

**핵심 원칙**: "Domain은 비즈니스 규칙을 결정하고, Infrastructure는 영속성 동기화를 담당한다"

| 작업 | Domain Layer | Infrastructure Layer |
|------|--------------|---------------------|
| **조회** `[Flow A]` | User.reconstruct() | JPA 조회 → Domain 변환 |
| **생성** `[Flow C]` | User.create() + VO 검증 | JPA Entity 생성 + Auditing |
| **수정** `[Flow B]` | User.markAsDeleted() | applyDomainChanges() + Dirty Checking |

**Flow B의 UPDATE 패턴**:
```java
// Domain: 비즈니스 규칙 결정
user.markAsDeleted();  // status = DELETED

// Infrastructure: 영속성 동기화
entity.applyDomainChanges(user.getEmail(), user.getUsername(), user.getStatus());
// JPA Dirty Checking이 updatedAt 갱신
```

### 3. Value Object 패턴

| Value Object | 검증 규칙 | 정규화 |
|--------------|----------|--------|
| `Email` | 정규표현식 (RFC 5322 간소화) | 소문자 변환 |
| `Username` | 길이 1~20자, null/blank 불가 | 앞뒤 공백 제거 |
| `UserId` | null 불가 | - |

**불변성**: Java `record` 사용 (생성자에서 검증 후 불변)

---

## 📌 Plan A에서의 User 모듈 역할

| UseCase | 구현 상태 | 사용처 |
|---------|----------|--------|
| `GetUserProfileUseCase` | ✅ 완료 (A2-8) | - Auth Facade (로그인 후 사용자 정보 조회)<br>- UserController (GET /api/me, A7-4 예정) |
| `DeleteUserUseCase` | ✅ 완료 (A2-8) | - Auth Facade의 DeleteAccountUseCase (A6-7)<br>  User + Credential + Session + Token 동시 삭제<br>- UserController (DELETE /api/me, A7-4 예정) |

**참고**:
- Plan A에서는 User BC가 **자기 자신의 삭제만 책임**
- 실제 회원탈퇴는 **Auth Facade**에서 User/Credential/Session/Token을 하나의 트랜잭션으로 처리 (Strong Consistency)

---

## 🔗 관련 문서

- [Architecture Patterns](../../docs/architecture/architecture-patterns.md) - DDD, Port-Adapter 패턴 상세
- [A3-1 JPA Entity Update Pattern](../../docs/architecture/decisions/A3-1-jpa-entity-update-pattern.md) - applyDomainChanges 의사결정
- [A2 User Module 작업 정리](../../docs/plan/A2-auth-user-module.md) - User 모듈 구현 히스토리
- [Plan A 진행 상황](../../docs/plan/plan-A-auth.md) - 전체 개발 계획
