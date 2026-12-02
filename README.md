# Quiz Cafe

Android 앱과 Kotlin Spring 서버를 함께 관리하는 개인 운영 저장소입니다.

```text
android/             Android 앱 (독립 Gradle 프로젝트)
server/              Spring Boot 서버 (독립 Gradle 프로젝트)
.github/workflows/   Android / 서버별 CI
compose.yaml         로컬 MySQL, Redis, MongoDB
```

## 원본과 이력

- Android: [Quiz-Cafe-Android](https://github.com/Kotlin-Android-Study-with-SSAFY/Quiz-Cafe-Android), `develop`의 `a61d2ec9de4a117a8a8bb4580f2b03b58f529b02` 기준 fork
- 서버: [Quiz-Cafe-Server](https://github.com/Kotlin-Android-Study-with-SSAFY/Quiz-Cafe-Server), `main`의 `465cc2b2114cbec53976ee8ea64379028d84c4a0` 기준 import
- 원본 기여자의 커밋 이력을 보존했습니다. 서버는 squash 없이 subtree로 가져왔으며 이후 일반 폴더로 관리합니다.
- 기존 컴퓨터의 별도 재구축 프로젝트는 포함하지 않았습니다. Android 원본 문서는 [android/README.md](android/README.md)에 있습니다.

## 개발 환경

JDK 17, Android SDK 35, Docker Compose가 필요합니다. 두 프로젝트의 Gradle Wrapper와 의존성 버전은 각각 유지합니다.
Android Studio에서는 `android/`, 서버 IDE에서는 `server/`를 엽니다.

### Android

1. `android/local.properties.example`을 `android/local.properties`로 복사합니다.
2. Android SDK 경로와 Google Web Client ID를 설정합니다. 에뮬레이터에서는 서버 주소가 `http://10.0.2.2:8080/`이며, 실제 기기는 개발 컴퓨터의 LAN 주소를 사용합니다.
3. 루트에서 실행합니다.

```sh
cd android
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

CI는 빌드용 주소와 Google ID 예시 값을 사용합니다. 실제 Google 로그인은 본인 OAuth 클라이언트와 앱 서명 설정이 필요합니다.

### 서버

루트에서 `.env.example`을 `.env`로 복사하고 Google OAuth 및 Gmail 설정을 채웁니다.
아래 명령은 루트에서 실행하며, `bootRun`은 호스트의 JDK 17을 사용합니다.

```sh
cp .env.example .env
docker compose up -d --wait
set -a
. ./.env
set +a
cd server
./gradlew bootRun
```

Swagger: `http://localhost:8080/swagger-ui/index.html`

로컬 프로필은 JPA 엔티티로 빈 DB 테이블을 생성·갱신합니다. 기존 `server/init.sql`은 DB 삭제 명령과 과거 샘플 데이터를 포함하므로 자동 실행하지 않습니다.
메일과 Google 로그인은 실제 자격 증명을 채운 뒤 사용할 수 있습니다. `.env`와 `local.properties`는 Git에 올리지 않습니다.

```sh
cd server
./gradlew test bootJar
```

컨테이너 중지는 루트에서 `docker compose down`으로 합니다. 데이터는 Docker 볼륨에 유지됩니다.

## 운영 방식

- `main`과 짧은 작업 브랜치를 사용합니다. 변경사항은 개인 fork의 `main`을 대상으로 PR을 만듭니다.
- Android 변경은 Android CI, 서버 변경은 Server CI에서 빌드와 단위 테스트를 실행합니다. 두 CI 모두 수동 실행을 지원합니다.
- 기존 팀의 Docker Hub / EC2 자동 배포는 가져오지 않았습니다. 배포 대상과 자격 증명을 정한 후 별도 배포 workflow를 추가합니다.
- 앱과 서버의 버전·출시 주기는 각각 관리합니다.
- 루트 구조를 변경했으므로 GitHub의 Sync fork로 원본을 자동 병합하지 말고 필요한 변경을 검토해서 반영합니다.

원본을 조회하려면 다음 remote를 등록합니다.

```sh
git remote add upstream-android https://github.com/Kotlin-Android-Study-with-SSAFY/Quiz-Cafe-Android.git
git remote add upstream-server https://github.com/Kotlin-Android-Study-with-SSAFY/Quiz-Cafe-Server.git
```
