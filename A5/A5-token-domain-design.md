# A5. Token 모듈 도메인 설계 검토

> **작성일**: 2026-01-01
> **목적**: RefreshToken Aggregate 경계 확정 및 JWT 처리 전략 정리

---

## 1. 설계 개요

### 책임 분리
Token 모듈은 **JWT Access Token 발급**과 **RefreshToken 수명 관리**를 담당합니다.

| Token 유형 | 저장 여부 | 수명 관리 | Plan A 특징 |
|-----------|---------|---------|------------|
| **Access Token** | ❌ 저장 안 함 (stateless) | JWT 자체 만료 시각 | deviceId, tokenVersion claim 포함 |
| **Refresh Token** | ✅ DB 저장 | Aggregate로 상태 관리 | 단순 재발급 (Rotation 없음) |

**핵심 설계 원칙**:
- Access Token은 **도메인 객체가 아님** → Infrastructure(JwtTokenProvider)에서만 처리
- RefreshToken은 **Aggregate Root** → 상태 관리 필요 (VALID, EXPIRED, REVOKED)

---

## 2. RefreshToken Aggregate 설계

### 2.1 Aggregate 경계

**Aggregate Root**: `RefreshToken`
- **식별자**: `TokenId` (jti 값을 래핑한 VO)
- **연관**: `UserId`, `DeviceId` (다른 Aggregate 참조)
- **상태**: `TokenStatus` (VALID, EXPIRED, REVOKED)

```java
class RefreshToken {
    private Long id;              // DB PK (내부 관리)
    private TokenId tokenId;      // jti (비즈니스 식별자)
    private UserId userId;
    private DeviceId deviceId;
    private TokenStatus status;
    private Instant expiresAt;
    private Instant createdAt;
}
```

**왜 id와 tokenId를 분리하는가?**
- `id`: DB 내부 PK (BIGSERIAL, 성능 최적화)
- `tokenId`: JWT jti (외부 노출, 토큰 재발급/검증 시 사용)
- Domain Layer에서는 `tokenId`를 비즈니스 식별자로 사용

### 2.2 팩토리 메서드

```java
// Plan A: 새 RT 발급
RefreshToken.create(UserId userId, DeviceId deviceId, Duration validity)
  → tokenId = UUID.randomUUID()
  → status = VALID
  → expiresAt = now + validity

// DB 조회 시 재구성
RefreshToken.reconstruct(Long id, TokenId tokenId, UserId userId, ...)
```

### 2.3 도메인 메서드

```java
// 상태 확인
boolean isExpired()      // expiresAt < now
boolean isValid()        // status == VALID && !isExpired()

// 무효화
void revoke()            // status = REVOKED
```

**Plan B 확장**:
```java
// RT Rotation 시 사용
void rotate()            // status = ROTATED
void blacklist()         // status = BLACKLISTED (재사용 공격 감지)
```

---

## 3. Access Token 처리 전략

### 3.1 Stateless 설계

**Access Token은 DB에 저장하지 않습니다.**
- **이유**: 요청마다 DB 조회하면 성능 저하
- **검증**: JWT 서명 + 만료 시각 + deviceId 기반 세션 상태 확인

### 3.2 JWT Claims 구조

```json
{
  "sub": "user-123",                    // UserId
  "deviceId": "550e8400-e29b-41d4-...", // DeviceId (UUID)
  "tokenVersion": 1,                    // TokenVersion (Plan A: 1 고정)
  "iat": 1609459200,                    // 발급 시각
  "exp": 1609462800                     // 만료 시각 (Plan A: 30분)
}
```

**deviceId claim의 역할**:
- 요청마다 `DeviceSessionRepository.findByDeviceId()` 조회
- 세션 상태 확인 (ACTIVE/REVOKED)
- REVOKED 세션이면 AT 유효해도 거부

**tokenVersion claim의 역할** (Plan B):
- RT Rotation 시 Session의 tokenVersion 증가
- AT의 tokenVersion과 Session의 tokenVersion 불일치 → 거부

---

## 4. Plan A vs Plan B 차이점

### 4.1 Plan A: 단순 재발급

**Refresh 흐름**:
1. RT의 jti로 DB 조회
2. 상태 확인 (VALID? 만료 안 됨?)
3. 새 AT 발급 (RT는 재사용)
4. RT의 expiresAt 갱신 안 함 (Rolling Window 미적용)

**특징**:
- RT는 만료 전까지 계속 재사용
- RT Rotation 없음 (보안 취약점 존재)
- TokenStatus: VALID, EXPIRED, REVOKED만 사용

### 4.2 Plan B: RT Rotation

**Refresh 흐름**:
1. 기존 RT 조회 → status = ROTATED
2. 새 RT 발급 (새 jti) → status = VALID
3. 새 AT 발급 + Session.tokenVersion 증가
4. 기존 RT 재사용 시도 → 재사용 공격 감지 → 모든 세션 무효화

**확장 포인트**:
- `TokenStatus.ROTATED`, `BLACKLISTED` 추가
- `RefreshToken.rotate()`, `blacklist()` 메서드
- `DeviceSession.incrementTokenVersion()` 연동
- Redis 저장 옵션 (성능 최적화)

---

## 5. Repository Port 설계

### DeviceSession vs RefreshToken 연관

**1:1 관계** (Plan A):
- 하나의 DeviceSession = 하나의 RefreshToken
- Session 생성 시 RT 함께 발급
- Session 무효화 시 RT도 revoke

**Repository 메서드**:
```java
interface RefreshTokenRepository {
    Optional<RefreshToken> findByTokenId(TokenId tokenId);  // RT 검증 시
    Optional<RefreshToken> findByUserIdAndDeviceId(UserId, DeviceId);  // 특정 기기 RT 조회
    RefreshToken save(RefreshToken token);
    void deleteByUserId(UserId userId);  // 회원 탈퇴 시
}
```

**Plan B 확장**:
```java
List<RefreshToken> findByDeviceId(DeviceId deviceId);  // Rotation Family 조회
void deleteByDeviceId(DeviceId deviceId);  // 재사용 공격 시 전체 무효화
```

---

## 6. Infrastructure 계층 설계

### 6.1 Port-Out: TokenProvider

**역할**: JWT 발급/파싱 추상화 (Nimbus 구현체에 의존하지 않음)

```java
interface TokenProvider {
    // AT 발급 (stateless)
    String generateAccessToken(UserId userId, DeviceId deviceId, TokenVersion version);

    // RT jti만 발급 (실제 토큰은 Domain에서 생성)
    String generateRefreshToken(TokenId tokenId, UserId userId, DeviceId deviceId);

    // 파싱
    ParsedAccessToken parseAccessToken(String token);
    ParsedRefreshToken parseRefreshToken(String token);

    // 서명 검증 + 만료 확인
    boolean validateToken(String token);
}
```

### 6.2 Adapter: JwtTokenProviderAdapter

**구현**:
- `JwtEncoder`, `JwtDecoder` 주입 (Spring Security Nimbus 구현)
- `JwtProperties`에서 secret, expiration 설정 주입
- HS256 사용 (Plan A 범위, RS256은 Plan B 고려)

---

## 7. 보안 고려사항

### Plan A에서 알려진 취약점

1. **RT 재사용 공격 취약**
   - RT가 만료 전까지 무한 재사용 가능
   - RT 탈취 시 만료 전까지 계속 사용 가능
   - **완화**: RT expiresAt을 짧게 설정 (7일 권장)

2. **RT 탈취 후 탐지 불가**
   - Rotation 없어서 정상/비정상 사용 구분 안 됨
   - **완화**: security_events 테이블에 IP, User-Agent 로깅 (Plan D)

3. **AT 만료 후에만 검증**
   - AT는 stateless이므로 중간 revoke 불가
   - **완화**: AT 만료를 짧게 설정 (30분 권장)

### Plan B로 해결

- RT Rotation으로 재사용 공격 감지
- 재사용 탐지 시 모든 세션 강제 무효화
- AT의 tokenVersion과 Session의 tokenVersion 비교

---

## 8. 다음 구현 단계

### A5-2 ~ A5-5: Domain Layer
- TokenId, TokenStatus VO
- RefreshToken Aggregate
- Repository Port
- Domain Exception

### A5-6: Database Schema
- V4 Migration: refresh_tokens 테이블
- UNIQUE(token), INDEX(user_id, device_id), INDEX(status, expires_at)

### A5-7: JWT Infrastructure
- JwtProperties, JwtConfig
- TokenProvider Port 정의
- JwtTokenProviderAdapter 구현

### A5-8: Persistence Infrastructure
- RefreshTokenJpaEntity
- JpaRefreshTokenRepositoryAdapter

### A5-9: Application Layer
- IssueTokenUseCase
- IssueTokenCommand, TokenResult DTO
- IssueTokenService (AT 발급 + RT 생성 및 저장)

---

## 참조 문서

- [plan-A-auth.md](../../docs/plan/plan-A-auth.md) - A5 작업 체크리스트
- [erd-auth.md](../../docs/architecture/erd-auth.md) - refresh_tokens 테이블 스키마
- [architecture-patterns.md](../../docs/architecture/architecture-patterns.md) - Port-Adapter 패턴
