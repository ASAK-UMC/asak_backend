# ASAK - Backend

검증된 AI 워크플로우를 레시피로 공유하고 따라 하는 서비스, **ASAK(아삭)** 의 백엔드 서버입니다.

## 팀원

마레(강승희) · 초코(김서현) · 민스(김민성)

## 기술 스택

Java 21 · Spring Boot 4.1.2 · Gradle · Spring Data JPA · PostgreSQL 17 · Flyway · springdoc-openapi(Swagger UI)

## 로컬 실행

준비물: JDK 21, Docker Desktop

1. `.env.example`을 복사해 `.env`를 만들고 `DB_PASSWORD`를 정합니다.
2. PostgreSQL을 켭니다. 5432 포트를 이미 쓰고 있으면 `.env`의 `DB_PORT`를 5433 등으로 바꿔 주세요.
   ```
   docker compose up -d
   ```
3. IntelliJ에서 `AsakApplication`을 실행합니다. `.env`는 자동으로 읽습니다.
4. http://localhost:8080/swagger-ui/index.html 이 열리면 끝입니다.

직접 설치한 PostgreSQL을 쓰려면 `CREATE DATABASE asak;`를 실행하고 3번부터 진행하세요.

테이블을 바꿀 때는 [마이그레이션 규칙](src/main/resources/db/migration/README.md)을 먼저 읽어 주세요.

## 빌드 · 테스트

```
./gradlew clean build
```

테스트는 H2를 쓰므로 DB 설치 없이 돌아갑니다.

## 브랜치

| 브랜치 | 역할 |
| --- | --- |
| `main` | 배포 안정 버전 |
| `develop` | 개발 통합(기본 브랜치) |
| `feat/#이슈번호/기능명` | 기능 개발 → `develop`으로 PR |
| `hotfix/#이슈번호/버그명` | 긴급 수정 |

커밋·PR·코드 규칙은 [CLAUDE.md](CLAUDE.md), 구조와 공통 응답은 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)를 참고하세요.
