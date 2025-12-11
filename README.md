# AuthServer Wiki

[AuthSever Repo - secret repo](https://github.com/hoonee-math/boilerplate-authserver) </br>
[Wiki 문서로 바로가기](https://github.com/hoonee-math/auth-server-wiki/wiki) </br>

본 문서는 AuthServer 프로젝트의 전체 아키텍처를 기술 스택, 설계 철학(DDD, Hexagonal), 레이어 규칙, 디렉터리 구조 중심으로 정리한 문서입니다.

---

# 1. 기술 스택 상세

## Java

* Java 17
* Spring Boot 3.4.12
* Spring Web, Validation, Data JPA
* Spring Security + OAuth2 Resource Server (Nimbus JWT)
* Gradle (Kotlin DSL)

## 데이터베이스 및 마이그레이션

* PostgreSQL 15+
* Flyway (DB migration)
* Testcontainers (테스트 환경에서 PostgreSQL 자동 관리)

## 개발/운영 환경

* Docker / Docker Compose (로컬 인프라 구성)
* spring-dotenv (환경 변수 자동 로드)

---

# 2. 설계 철학

프로젝트는 다음 두 가지 아키텍처 철학을 결합한다.

## 2.1 Domain-Driven Design (DDD)

* Domain 중심 구조
* Entity, Value Object, Aggregate Root 를 중심으로 모델링
* 비즈니스 규칙은 Domain 에 위치
* 도메인 계층은 기술(JPA, DB, Web 등)을 알지 않는다
* UseCase 와 도메인 로직을 분리

## 2.2 Hexagonal Architecture (Ports & Adapters)

* 시스템을 Application Core 와 Infrastructure 로 분리
* Domain 과 Application 은 기술 의존성을 가지지 않는다
* Adapter 가 기술(JPA, Redis, 외부 API)을 담당
* Port 를 통해 의존성 방향을 “밖에서 안으로” 고정

핵심 규칙:

* Domain → 아무것에도 의존하지 않는다
* Application → Domain 에만 의존한다
* Infrastructure → Domain/Application 의 Port 를 구현한다
* Presentation → Application 을 호출하는 외부 인터페이스

---

# 3. 레이어 규칙

## 3.1 Presentation Layer

* Controller, Request/Response DTO 위치
* 외부 요청을 Application Layer 의 UseCase 로 전달
* Validation 수행 가능
* Domain 과 Infrastructure 를 직접 접근하지 않는다

## 3.2 Application Layer

* UseCase / Application Service 존재
* 트랜잭션 단위 정의
* 여러 Aggregate 조합
* Repository Port 호출
* 비즈니스 로직은 하지 않고 Domain 에 위임

## 3.3 Domain Layer

* Entity, Value Object, Aggregate Root 로 구성
* 상태 전이, 규칙, 검증 모두 Domain 에 존재
* 기술 의존성 없음
* 필요한 경우 Domain Service 를 둠 (여러 Aggregate 협력이 필요할 때)

## 3.4 Infrastructure Layer

* JPA Entity
* Repository Adapter (Port 구현체)
* 외부 API Client, Security Adapter 등 포함
* Domain 이 필요로 하는 기술적 구현을 담당

---

# 4. 디렉터리 구성 원칙

```
{bounded-context}/
  presentation/      # Controller, DTO
  application/
    port/
      in/            # Driving Ports (UseCase 인터페이스)
      out/           # Driven Ports (Repository 등 외부 의존성 인터페이스)
    dto/             # Command, Result DTOs
    service/         # UseCase 구현체 (Application Service)

  domain/
    entity, vo, aggregate
    domain service (필요한 경우)

  infrastructure/
    persistence/     # JPA Entity, Repository Adapter
    external/        # 외부 API Adapter (필요 시)
```

## 각 폴더 역할 설명

### presentation/

* 외부 요청을 받는 첫 지점
* Request → Command 변환
* Response 로 변환하여 반환

### application/

* UseCase 실행 계층
* **port/in/** (Driving Port): 외부에서 애플리케이션을 구동하는 포트
  - UseCase 인터페이스 정의 (예: `GetUserProfileUseCase`, `DeleteUserUseCase`)
  - Presentation Layer(Controller)나 다른 모듈에서 호출
* **port/out/** (Driven Port): 애플리케이션이 외부 시스템에 의존하는 포트
  - Repository 인터페이스 정의 (예: `UserRepository`)
  - Infrastructure Layer에서 구현
* **dto/**: Command, Result 객체 (불변 record 권장)
* **service/**: UseCase 구현체 (Application Service)

### domain/

* 순수 도메인 모델
* 상태 전이 메서드 포함 (예: delete(), activate())
* Value Object 를 통한 불변성 보장
* DomainService 는 Aggregate 간 규칙에 한해 허용

### infrastructure/

* 모든 기술 의존성 위치
* JPA Entity
* Repository Adapter
* PasswordEncoder, TokenSigner 등 기술 구현체

---

# 5. 전체 아키텍처 흐름

1. Presentation Layer 가 외부 요청을 수신한다
2. Application Service 가 UseCase 를 실행한다
3. Repository Port 를 이용해 Domain Aggregate 를 조회한다
4. Domain Entity 가 규칙에 따라 상태를 전이한다
5. Application Service 가 다시 Port 를 호출하여 저장한다
6. Infrastructure Adapter 가 DB 에 반영한다

---

# 6. 핵심 결정사항 요약

* 프로젝트는 DDD + Hexagonal Architecture 를 결합하여 사용한다
* Presentation / Application / Domain / Infrastructure 레이어를 명확히 구분한다
* Domain 은 기술을 모르며, Aggregate 기반 모델링을 따른다
* Repository Port 는 Application Layer 의 port/out/ 에 위치한다
* UseCase 인터페이스는 Application Layer 의 port/in/ 에 위치한다
* Infrastructure Layer 는 JPA, 외부 API, Redis 등 기술 구현만 담당한다
* DB 스키마는 Flyway 로 관리하며 Hibernate ddl-auto 는 사용하지 않는다
* Presentation Layer 는 Controller 와 DTO 역할만 수행한다
* Application Layer 는 비즈니스 규칙을 수행하지 않는다

---
