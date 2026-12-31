# ASAK - Backend

---
**ASAK(아삭)** 은 검증된 AI 활용법을 레시피로 공유하고, 직접 따라 한 사람들의 결과로 성공률을 보여 주는 서비스입니다.
<br/><br/>
본 저장소는 ASAK 서비스의 백엔드 서버로, 회원 · 레시피 · 결과 기록 · 크레딧 데이터를 관리하고 레시피 탐색, 따라하기, 결과 기록, 작성과 Claude 연결(MCP)까지의 API를 제공합니다.
<br/>

## **✨ Contributors**

| <a href="https://github.com/seunghee0321"><img width="120" alt="강승희 프로필" src="https://github.com/user-attachments/assets/228c2a2e-2918-489e-9648-8df0552dc36e" /></a> | <!-- 프로필 사진 추가 예정 --> | <!-- 프로필 사진 추가 예정 --> |
|:---:|:---:|:---:|
| **강승희** <br> [@seunghee0321](https://github.com/seunghee0321) | **김서현** <br> [@seohyeonS2](https://github.com/seohyeonS2) | **김민성** <br> [@minseongid](https://github.com/minseongid) |

<br/>

## **🔗 Links**

| 구분 | 주소 |
| :--- | :--- |
| 배포 서버 | 추가 예정 |
| Swagger | 추가 예정 (로컬: http://localhost:8080/swagger-ui/index.html) |
| ERD | 추가 예정 |

<br/>

## **⚒️ Tech Stack**

| 항목 | 기술 스택 |
| :--- | :--- |
| Language / Runtime | Java 21 |
| Framework | Spring Boot 4.1.2 |
| Architecture | Layered Architecture (도메인별 패키지) |
| Build Tool | Gradle |
| Database | PostgreSQL 17 (Supabase) |
| Migration | Flyway |
| ORM | Spring Data JPA |
| API Docs | springdoc-openapi (Swagger UI) |
| Infra / CI-CD | GCP(예정), Docker, GitHub Actions |

<br/>

## **✨ 주요 기능**

> 개발 예정인 기능입니다. 완성되면 이 표를 업데이트합니다.

| 묶음 | 기능 |
| :--- | :--- |
| 로그인 · 회원 | 구글 · 카카오 로그인, 프로필, 탈퇴 |
| 홈 · 탐색 | 홈 추천 목록, 레시피 검색 · 필터 |
| 레시피 | 상세 조회, 크레딧으로 열기, 작성자 프로필, 신고 |
| 따라하기 | 단계별 진행 저장, 빈칸 채우기, 이어서 하기 |
| 내 AI로 실행 | Claude 연결(MCP), 실행 코드 발급, 실행 결과 받기 |
| 결과 기록 | 성공 · 실패 기록, 성공률 · 검증 상태 계산, 내 버전 저장 |
| 레시피 작성 | Claude에서 초안 받기, 양식 붙여넣기, 임시 저장, 공개 전환 |
| 보관함 · 마이 | 저장한 · 연 · 내 레시피, 크레딧 내역, 샐러드 볼 |

<br/>

## **💻 로컬 실행**

준비물: JDK 21, Docker Desktop

1. `.env.example`을 복사해 `.env`를 만들고 `DB_PASSWORD`를 정합니다.
2. PostgreSQL을 켭니다. 5432 포트를 이미 쓰고 있으면 `.env`의 `DB_PORT`를 5433 등으로 바꿔 주세요.
   ```
   docker compose up -d
   ```
3. IntelliJ에서 `AsakApplication`을 실행합니다. `.env`는 자동으로 읽습니다.
4. http://localhost:8080/swagger-ui/index.html 이 열리면 끝입니다.

직접 설치한 PostgreSQL을 쓰려면 `CREATE DATABASE asak;`를 실행하고 3번부터 진행하세요. <br/>
테이블을 바꿀 때는 [마이그레이션 규칙](src/main/resources/db/migration/README.md)을 먼저 읽어 주세요. <br/>
빌드와 테스트는 `./gradlew clean build`로 하고, DB 설치 없이 돌아갑니다.

<br/>

## **🚀 배포 & 운영**

- **CI**: `develop` 대상 PR을 올리면 GitHub Actions로 빌드 · 테스트 · 마이그레이션 자동 검증
- **CD**: 첫 배포 때 추가 예정

<br/>

## **🌿 Branch Strategy**

| 브랜치 | 역할 |
| :--- | :--- |
| `develop` | 개발 통합 (기본 브랜치) |
| `{유형}/#{이슈번호}-{작업내용}` | 이슈 하나의 작업 → `develop` 으로 PR (예: `feat/#12-kakao_login`) |

모든 작업은 PR을 올리고, 나머지 팀원 2명이 모두 승인한 뒤 머지합니다. <br/>
커밋 · PR 컨벤션은 [CLAUDE.md](CLAUDE.md)와 노션 [커밋 컨벤션](https://app.notion.com/p/44734d1b95e68012ad15d5acf024df39) · [ISSUE & PR 템플릿](https://app.notion.com/p/44734d1b95e68082989df8b538477b52), 구조와 공통 응답은 [ARCHITECTURE.md](docs/ARCHITECTURE.md) 참고

<br/>

## **🗂️ Project Structure**

```text
🗃️ asak_backend
└── 📂 src/main
    ├── 📂 java/com/asak
    │   ├── 📂 domain              # 기능별 패키지 (개발하면서 추가)
    │   │   └── 📁 {도메인}         # controller, service, repository, entity, dto
    │   │
    │   └── 📂 global
    │       ├── 📁 common          # BaseTimeEntity, 페이지 응답
    │       ├── 📁 config          # CORS, JPA, Swagger, 시간(Clock) 설정
    │       ├── 📁 response        # 공통 응답(ApiResponse), 성공·에러 코드
    │       └── 📁 exception       # 비즈니스 예외, 전역 예외 처리
    │
    └── 📂 resources
        └── 📂 db/migration        # Flyway SQL (테이블 변경)
```
