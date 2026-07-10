# 김만재 | Backend Developer

> Java & Spring Boot 기반 백엔드 개발자 · 4년 6개월 경력

---

## 소개

끊임없이 발전하는 것을 좋아하고, 내가 만든 서비스가 이용되는 것이 보람되어 개발자로 진로를 결정했습니다.

API가 느려지는 현상이 발생하면 퇴근 후 강의를 찾아 학습하고 다음 날 바로 적용하는 **능동적인 문제 해결력**을 갖추고 있습니다.  
데이터베이스 모델링·최적화, 서버 아키텍처 설계, API 개발을 수행하며 안정적인 서비스 제공에 기여하였습니다.

| 항목 | 내용 |
|---|---|
| **경력** | 4년 6개월 |
| **회사 경험** | 4곳 |
| **포트폴리오** | 8개 |
| **최대 성능 개선** | 96% |

---

## 기술 스택

**Backend**
`Java` `Spring Boot` `Spring MVC` `Spring Framework` `Spring Cloud` `JPA / Hibernate` `Spring Security` `MSA` `CompletableFuture`

**Database**
`MySQL` `Oracle` `SQL` `Redis` `Redisson` `HikariCP`

**DevOps / Infra**
`AWS` `Git / GitHub` `Spring Cloud Config` `Eureka` `API Gateway`

**자격증**
- SQLD (2022.12)

---

## 경력 사항

### 미로아이티주식회사 — 개발 대리
**2025.10 — 2025.12 · 3개월**

항공사 직원 관리 웹 페이지 유지보수

- Spring Cloud 기반 MSA 환경 구성 (Config, Eureka, API Gateway)
- API Gateway 필터를 통한 공통 인증/인가 모듈 설계 및 적용
- Spring 기반 MSA 서비스 유지보수 및 공통 설정 관리 환경 구축

---

### 주식회사지비소프트 — 개발 매니저
**2023.11 — 2024.12 · 1년 2개월**

생체 인증을 통한 정보를 키오스크로 보여주는 서비스 개발 및 유지보수

- 커버링 인덱스 생성 및 조건절 수정으로 공사자 조회 쿼리 **2,000ms → 0.8ms** 개선
- Caffeine Cache 적용으로 공지사항 API **1,000ms → 192ms** 개선
- 비관적 락으로 라이센스 수량 동시 차감 정합성 문제 해결
- Facade 패턴 + Spring Event 활용하여 트랜잭션 커밋 후 비동기 알림 처리

---

### (주)인터페이스정보기술 — 개발 주임
**2020.08 — 2022.09 · 2년 2개월**

제약회사 문서화 작업 온라인 서비스 설계 및 개발

- Spring Scheduler 도입으로 외부 병원 업체 API 연동 자동화
- `@Order` 적용으로 SecurityFilterChain 우선순위 분리, 인증 오류 해결
- 인덱스 컬럼 함수 적용 문제 수정으로 Full Scan 방지 및 쿼리 성능 개선

---

### (주)아이엠애드리퍼블릭 — 개발 사원
**2018.08 — 2019.05 · 10개월**

온라인 신문사 광고 웹서비스 개발 및 유지보수

- 광고 고객 정보 기반 내부 영업/사업 부서 매칭 시스템 개발
- 데이터 품질 개선을 위한 중복 고객 정제 및 관리 기능 추가

---

## 포트폴리오

> Spring Boot 성능 최적화 실험 포트폴리오 → [github.com/ei1111/spring-boot-performance-portfolio](https://github.com/ei1111/spring-boot-performance-portfolio)

| 프로젝트 | 설명 | 결과 |
|---|---|---|
| **MySQL 파티셔닝 성능 개선** | 10만 건 대량 로그 테이블에 RANGE 파티션 + 커버링 인덱스 적용 | 1,382ms → 959ms (23% 개선) |
| **비동기 처리 (CompletableFuture)** | 외부 API 3개 순차 호출을 @Async + CompletableFuture.allOf()로 병렬 처리 | 15,019ms → 5,019ms (66% 개선) |
| **동시성 제어 락 방식 비교** | 32스레드 100요청 환경에서 비관적 락·낙관적 락·Synchronized 비교 | 비관적 락 748ms · 정합성 100% |
| **대량 데이터 저장 방식 비교** | JPA save() / saveAll() / Native Bulk Insert 3가지 성능 비교 | 53,319ms → 553ms (96% 개선) |
| **Redis Queue + 분산락 데이터 처리** | Redis 큐로 실시간 3만 건 수집, Redisson 분산락으로 중복 실행 방지 | 분산락 · Bulk Insert · 수백ms 완료 |
| **JPA N+1 문제 해결 실험** | Fetch Join / EntityGraph / @BatchSize 3가지 방식 비교 | N+1 → 쿼리 1회로 최적화 |

---

## 학력

**한국방송통신대학교** — 컴퓨터과학과  
2018.03 — 2023.02 · 졸업

---

## 연락처

- **GitHub**: [github.com/ei1111](https://github.com/ei1111)
- **Email**: manjaegim@gmail.com
