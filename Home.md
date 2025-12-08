# Auth Server – Knowledge Wiki

이 Wiki는 JWT 기반 인증 서버를 개발하면서 얻은 **아키텍처적 고민**,  
**도메인 모델링 방식**, **기술 선택 이유**, **설계 결정(Design Decisions)** 등을  
학습 목적 중심으로 정리해 둔 공간입니다.

운영 관련 민감한 문서나 내부 정책은 포함하지 않으며,  
오직 *설계적 가치가 있는 지식*만 다룹니다.

---

## 목적

- 인증 서버를 구축하면서 나온 고민들을 기록하고 재사용한다.  
- 각 도메인의 역할을 명확히 정의한다.  
- Java 코드에 흩어진 복잡한 주석을 **한곳에 정리**한다.  
- "왜 이렇게 설계했는가?" 에 대한 모든 답을 문서화한다.

---

## 문서 구조

전체 문서는 다음 기준으로 구성된다:

1. **Overview**  
   프로젝트 개요, 기술 스택 선택 과정, 아키텍처 개념 정리

2. **Architecture**  
   선택한 아키텍처 패턴(DDD, Layered + Port & Adapter)의 이유와 구조 정리

3. **Domain Model**  
   User / Credential / Session / Token / AuthFacade  
   각 도메인의 개념, 책임, 상태, 규칙을 설명

4. **Design Decisions (설계 결정)**  
   패턴 채택 이유, 대안 비교, 트레이드오프

5. **Class Documentation**  
   Java 클래스 상세 설명(로직 흐름, 책임, 다이어그램)  
   → 코드에는 링크만 남기도록 설계됨

---

- [[Overview]]
- [[Architecture-Overview]]
- [[Domain-Overview]]

