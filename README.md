# note-log

개인 노트 정리 웹사이트. 노트를 쓰고 카테고리·태그별로 모아 볼 수 있어요.

## 기술 스택
- Java 21, Spring Boot 4.2
- Spring Data JPA, MySQL 8.4
- Spring Security (세션 로그인)
- Thymeleaf + Bootstrap
- Gradle, Docker

## 주요 기능 (예정)
- 회원가입 / 로그인
- 노트 작성, 수정, 삭제 (마크다운 지원)
- 카테고리·태그로 노트 분류
- 제목·본문 검색과 중요 노트 고정

## 로컬 실행
필요한 것: JDK 21, Docker

```bash
./gradlew bootRun
```

`compose.yaml`의 MySQL 컨테이너가 자동으로 함께 실행돼요. 브라우저에서 http://localhost:8080 을 열면 돼요.

```bash
./gradlew test   # 테스트 (메모리 DB H2 사용, MySQL 불필요)
```

## 환경 변수 (배포 시)
| 이름 | 설명 |
|---|---|
| `DB_URL` | 예: `jdbc:mysql://호스트:3306/notelog` |
| `DB_USERNAME` | DB 사용자 |
| `DB_PASSWORD` | DB 비밀번호 |

비밀 값은 `.env`에 두고 커밋하지 않아요 (`.gitignore`에 포함).

## 작업 규칙
커밋 메시지와 이슈 작성 규칙은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요.
