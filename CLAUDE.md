# CLAUDE.md

## 프로젝트 개요

ASAK(아삭)의 백엔드 서버.

검증된 AI 작업 순서를 레시피로 공유하고, 따라 한 사람들의 성공·실패 기록으로 검증하는 서비스.
기능 범위는 노션 기능명세서를 따른다.

## 기술 스택

- Java 21 / Spring Boot 4.1.2
- Spring Data JPA
- DB: PostgreSQL 17, 테이블 변경은 Flyway (`src/main/resources/db/migration/README.md` 규칙을 따른다)
- springdoc-openapi (Swagger)
- 패키지 루트: `com.asak`

## 아키텍처

계층형 아키텍처 (Controller - Service - Repository).
패키지는 도메인별로 묶는다.

상세 구조는 @docs/ARCHITECTURE.md 참조.

---

## 깃 컨벤션

### 브랜치 전략

`develop` 하나를 기준으로 개발하고 배포한다. `main`은 쓰지 않는다.

| 브랜치 | 역할 | 분기 | 머지 |
|---|---|---|---|
| `develop` | 개발 통합, 배포 (기본 브랜치) | - | - |
| `{유형}/#{이슈번호}-{작업내용}` | 이슈 하나의 작업 | `develop` | `develop` |

**`develop`에 직접 push하지 않는다. 모든 변경은 PR로 올린다.**

### 브랜치 네이밍

{유형}/#{이슈번호}-{작업내용}

- 유형은 커밋 유형과 같고 소문자로 쓴다
- 작업내용은 영어 소문자로 쓰고 단어는 `_` 로 잇는다

예시
- `feat/#12-kakao_login`
- `fix/#34-credit_duplicate`
- `docs/#1-readme_rules`

금지
- `feature/login` (유형 이름 틀림, 이슈 번호 없음)
- `Feat/#12-Login` (대문자 사용)

### 커밋 메시지

[유형/#이슈번호] 작업 내용

**유형**

| 유형 | 설명 |
|---|---|
| `feat` | 새로운 기능 구현 |
| `mod` | 코드 수정, 내부 파일 수정 |
| `add` | 부수적인 코드·라이브러리 추가, 새 파일 생성 |
| `chore` | 버전 수정, 패키지 구조 변경, 타입·변수명 변경 등 작은 작업 |
| `del` | 쓸모없는 코드나 파일 삭제 |
| `fix` | 버그, 오류 해결 |
| `hotfix` | 급한 버그, 오류 해결 |
| `merge` | 다른 브랜치와의 머지 |
| `move` | 파일이나 코드 이동 |
| `rename` | 파일 이름 변경 |
| `refactor` | 전면 수정 |
| `docs` | README 등 문서 수정 |

**작성 규칙**

- 유형은 소문자로 쓴다
- 제목은 한 줄로 짧게 쓰고 마침표를 붙이지 않는다
- 설명이 더 필요하면 한 줄 띄우고 본문에 `-` 목록으로 적는다
- `Co-Authored-By` 등 트레일러를 붙이지 않는다

**좋은 예시**

[feat/#12] 회원가입 API 구현
[fix/#34] 닉네임 중복 검사 오류 수정
[refactor/#56] UserService 검증 로직 분리
[add/#78] JWT 라이브러리 추가

**나쁜 예시**

수정함
Update code
[feat] 작업
feat: 회원가입 API 구현 (#12)

**머지 커밋**

`develop`에 머지할 때는 GitHub 기본 메시지 대신 `[MERGE] #이슈번호 -> develop` 으로 바꿔 적는다.

### 이슈 / PR

- 이슈 제목: `[유형] 작업 내용`, 유형은 대문자 (예: `[FEAT] 회원가입 API`)
- PR 제목: `[유형/#이슈번호] 작업 내용`, 유형은 대문자 (예: `[FEAT/#12] 회원가입 API`)
- PR 템플릿의 모든 항목을 작성하고 본문에 `closes #이슈번호` 를 적는다
- CI를 통과하고 나머지 팀원 2명이 모두 승인한 뒤 머지한다

---

## 코드 컨벤션

### 네이밍

- Controller: `{Domain}Controller`
- Service: `{Domain}Service`
- Repository: `{Domain}Repository`
- Request DTO: `{Action}{Domain}Request`
- Response DTO: `{Domain}Response`

### 의존성 주입

- 생성자 주입을 사용하고 주입 필드는 `private final` 로 선언한다
- `@RequiredArgsConstructor` 사용을 허용한다
- 필드 주입(`@Autowired` 필드)을 사용하지 않는다

### API

- URL은 복수형 명사 + 케밥케이스 (`/api/v1/users`)
- 응답은 반드시 `ApiResponse<T>` 로 감싼다
- 예외는 `BusinessException` 을 던지고 `ErrorCode` 를 사용한다

### DTO

- `record` 를 사용한다
- Entity를 Controller 밖으로 노출하지 않는다
- 변환은 DTO 내부 `from()` 정적 팩토리 메서드로 처리한다
- 입력 검증은 요청 DTO에 Bean Validation(`@NotNull`, `@Size` 등)으로 선언하고 Controller에서 `@Valid` 로 트리거한다

### Entity

- `@Setter` 를 사용하지 않는다
- 모든 Entity는 `BaseTimeEntity` 를 상속한다
- 기본 생성자는 `@NoArgsConstructor(access = PROTECTED)` 로 제한한다

### 테스트

- 테스트명은 한국어로 무엇을 검증하는지 서술한다 (메서드명 또는 `@DisplayName`)
- given-when-then 구조를 따른다
- 테스트 패키지는 main 패키지 구조를 그대로 따른다
- 스프링 컨텍스트를 띄우는 테스트에는 `@ActiveProfiles("test")` 를 붙인다

---

## Claude 스킬

`.claude/skills/` 에 작업별 스킬이 있다. 작업 전에 호출하고 끝난 뒤 체크리스트로 자가 검증한다.

| 스킬 | 사용 시점 |
|---|---|
| `/conventions` | 코드 작성·리뷰 |
| `/git` | 커밋·브랜치·이슈·PR 작성 |

---

## 작업 규칙

- 한 브랜치에서는 하나의 기능만 개발한다
- 한 PR은 하나의 기능만 다룬다
- 작업 시작 전 `git pull` 을 실행한다
- 팀 전체에 영향을 주는 결정은 `docs/adr/` 에 ADR로 남긴다

## 하지 말 것

- Controller에 비즈니스 로직 작성
- `application.yml` 에 비밀값 하드코딩 (환경변수 사용)
- 기획 범위 밖 기능의 임의 추가
- 테스트 없이 대규모 리팩토링
- `develop` 에 직접 push, 리뷰 없이 머지
