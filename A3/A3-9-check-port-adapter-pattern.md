# Port-Adapter 패턴의 핵심                                                                                                                                                                                                                                                        

## 현재 개발 순서를 보면:
```
A3-2~A3-5: Domain + Port 인터페이스 정의
├── Domain Layer (A3-2, A3-3)
│   ├── AuthCredential.createLocal(hashedPassword)  ✅ 이미 해시된 것만 받음
│   └── AuthenticationDomainService
│
└── Application Port (A3-4, A3-5)
    ├── PasswordHashingPort (interface)  ← 인터페이스만!
    └── AuthCredentialRepository (interface)  ← 인터페이스만!

↓

A3-6~A3-8: Infrastructure 구현
├── BcryptPasswordHashingAdapter implements PasswordHashingPort  ✅ 나중에 구현
└── JpaAuthCredentialRepositoryAdapter  ✅ 나중에 구현

↓

A6-2: Application Service 구현 (예정)
└── SignupService
    ├── passwordHashingPort.hash(plainPassword)  ← Port 사용
    ├── AuthCredential.createLocal(userId, hashedPassword)
    └── credentialRepository.save(credential)  ← Port 사용
```

## A3-9의 실제 의미

A3-9는 "Application Service 구현"이 아니라 "설계 검증"입니다:

1. Domain이 raw password를 받지 않는다 ✅
   - A3-3에서 이미 올바르게 설계함
   - createLocal(hashedPassword) - 해시된 것만 받음
2. Application Service에서 해싱 처리하도록 설계 ✅
   - PasswordHashingPort 인터페이스 정의 (A3-4)
   - BcryptPasswordHashingAdapter 구현 (A3-8)
   - 실제 Application Service는 A6-2에서 만들 예정
3. 독립적으로 개발 가능 ✅
   - Port 인터페이스만 있으면 됨
   - Infrastructure 구현체는 나중에 만들어도 됨
   - Application Service도 나중에 만들어도 됨

---

## Hexagonal Architecture의 장점

```
Domain Layer (순수 비즈니스 로직)
    ↑
    │ 의존 (Port 인터페이스)
    │
Application Layer (UseCase, Port 정의)
    ↑
    │ 구현
    │
Infrastructure Layer (JPA, BCrypt 등)
```

### 각 레이어를 독립적으로 개발할 수 있어요:
- Domain: 먼저 완성
- Port: 인터페이스만 정의
- Infrastructure: 나중에 구현 (Port만 맞추면 됨)
- Application Service: 나중에 구현 (Port만 사용하면 됨)

---

결론: A3-9는 이미 완료된 것으로 봐야 합니다.

- Domain 설계가 올바름 (A3-3)
- Port 정의 완료 (A3-4, A3-5)
- Infrastructure 구현 완료 (A3-8)
- 실제 Application Service는 A6-2에서 만들 예정
