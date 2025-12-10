# Flyway 설정 가이드 (핵심 요약)

## 1. Flyway 의존성 추가

Gradle (Kotlin DSL):

```kotlin
dependencies {
    implementation("org.flywaydb:flyway-core")
    implementation("org.postgresql:postgresql")
}
```

Spring Boot 3.x 이상에서는 `flyway-core`만 추가하면 자동 설정됨.

---

## 2. application.yml 설정

```yaml
spring:
  flyway:
    enabled: true               # Flyway 활성화
    locations: classpath:db/migration
    baseline-on-migrate: true   # 기존 DB가 있어도 baseline 생성
  jpa:
    hibernate:
      ddl-auto: validate        # 스키마는 Flyway가 관리
```

### 핵심

* **ddl-auto=validate** 로 Hibernate 스키마 자동 변경을 끊고, Flyway가 전부 관리.
* migration 파일은 `classpath:/db/migration` 아래에 둔다.

---

## 3. Migration 파일 관리 규칙

### 디렉터리 구조

```
src/main/resources/db/migration/
  ├── V1__create_users_table.sql
  ├── V2__create_credentials_table.sql
  └── V3__add_user_deleted_at.sql
```

### 파일 이름 규칙

```
V{버전번호}__{설명}.sql
```

예)

```
V1__create_users_table.sql
V2__add_user_status.sql
V3__create_auth_credentials.sql
```

### 파일 작성 규칙

* DDL은 명령형 SQL로 작성
* 한번 실행된 파일은 절대 수정하지 않는다(새 버전으로 변경)
* Git으로 반드시 버전 관리한다

---

## 4. 버전 관리 전략

### 기본 원칙

1. **모든 DB 변경은 새로운 migration 파일로 만든다.**
2. 이미 배포된 파일은 절대 수정 금지.
3. 컬럼 추가/삭제/타입 변경도 반드시 새 파일로 작성.
4. 팀 작업 시 번호 충돌 방지를 위해 "선점" 방식 권장.

### 예)

```
A 개발자: 다음 버전 V5 예정
B 개발자: 다음 버전 V6 예정
```

서로 파일 충돌 없이 작업 가능.

---

## 5. 테스트 코드에서 Flyway 사용

### Spring Boot 테스트는 Flyway를 자동 실행함

* 테스트 실행 시 H2 또는 Testcontainers PostgreSQL 시작
* Flyway migration 파일 전체 실행 → 스키마 자동 생성

그래서 테스트에서도 운영/개발 DB와 동일한 스키마가 유지됨.

예)

```java
@SpringBootTest
class UserRepositoryTest {

    @Autowired
    JdbcTemplate jdbc;

    @Test
    void testInsert() {
        jdbc.update("INSERT INTO users(email, status) VALUES(?, ?)",
            "test@test.com", "ACTIVE");
    }
}
```

→ Flyway가 users 테이블을 미리 만들어줌.

---

## 6. Flyway 사용 흐름 요약

```
1) Migration 파일 작성 (V1, V2, V3...)
2) Git으로 버전 관리
3) 앱 실행 시 Flyway가 순서대로 실행하여 스키마 생성/업데이트
4) Hibernate는 validate로 스키마 검증만 수행
5) 테스트 환경에서도 동일한 Migration 실행
```

---

## 핵심 요약 (쉬운 버전)

* Flyway = DB 스키마의 “Git 버전관리 도구”
* Hibernate ddl-auto 대신 Flyway가 모든 스키마 변경을 담당
* Migration 파일은 반드시 번호 순서대로 작성 (수정 금지)
* 개발/운영/테스트 스키마가 완전히 동일해져 안정성 극대화

원하면 여기에 **Flyway + Testcontainers 구성**, **팀 협업 전략**, **Zero-downtime Migration 패턴**도 이어서 추가해줄게!
