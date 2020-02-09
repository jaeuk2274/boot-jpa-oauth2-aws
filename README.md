# boot-jpa-oauth2-aws

Spring Boot · Spring Data JPA · Spring Security OAuth2 기반 웹 애플리케이션 구현과 AWS(EC2 · RDS · S3 · CodeDeploy) + Travis CI + Nginx 무중단 배포 파이프라인 구축 실습 저장소입니다.

## Stack

- **Backend**: Java 8, Spring Boot 2.1.7, Spring Web, Spring Data JPA, Spring Security OAuth2 Client, Spring Session JDBC, Mustache, Lombok
- **Database**: H2 (local / test), MariaDB (AWS RDS)
- **CI/CD & Infra**: Travis CI, AWS S3, AWS CodeDeploy, AWS EC2, Nginx

## Core Implementation

- **Domain & Persistence**
  - `BaseTimeEntity` 기반 JPA Auditing(`createdDate`, `modifiedDate`) 적용
  - `Posts` / `User` 엔티티와 `PostsRepository` · `PostsService` · `PostsApiController` CRUD 구성
- **OAuth2 인증 및 세션 관리**
  - `CustomOAuth2UserService`와 `OAuthAttributes`로 Google · Naver 소셜 로그인 연동
  - `@LoginUser` 커스텀 어노테이션 및 `LoginUserArgumentResolver`로 컨트롤러에서 세션 사용자(`SessionUser`) 직접 주입
  - `spring-session-jdbc`를 통한 DB 기반 세션 영속화
- **Test Coverage**
  - `PostsRepositoryTest`, `PostsApiControllerTest`, `IndexControllerTest`, `HelloControllerTest`, `ProfileControllerTest`, `ProfileControllerUnitTest` 작성

## Zero-Downtime Deployment Pipeline

Travis CI 빌드 산출물을 AWS S3에 업로드하고, CodeDeploy 훅(`appspec.yml`)으로 Nginx와 연결되지 않은 유휴 포트(`real1: 8081` ↔ `real2: 8082`)에 신규 버전을 기동·헬스체크한 뒤 `service nginx reload`로 트래픽을 전환합니다.

```text
Git Push (master)
  -> Travis CI (./gradlew clean build -> tar.gz)
  -> AWS S3 -> AWS CodeDeploy (appspec.yml)
  -> stop.sh (유휴 포트 기존 프로세스 종료)
  -> start.sh (유휴 프로파일 real1/real2로 신규 JAR 기동)
  -> health.sh (/profile 헬스체크 최대 10회 검증)
  -> switch.sh (/etc/nginx/conf.d/service-url.inc 갱신 & nginx reload)
```

### Deployment Scripts (`scripts/`)

| File | Role |
| --- | --- |
| `profile.sh` | `/profile` 응답을 조회해 현재 미사용 프로파일(`real1`/`real2`)과 포트(`8081`/`8082`) 탐색 |
| `stop.sh` | 유휴 포트에서 실행 중인 기존 애플리케이션 종료 |
| `start.sh` | 신규 JAR 복사 및 유휴 프로파일(`real1` 또는 `real2`)로 백그라운드 기동 |
| `health.sh` | 신규 포트 `/profile` 응답 검증 후 `switch_proxy` 호출 |
| `switch.sh` | Nginx upstream URL(`service-url.inc`) 교체 및 무중단 `reload` |
| `deploy.sh` | 초기 단일 인스턴스 배포용 스크립트 |

## Build & Test

```bash
./gradlew clean build
```
