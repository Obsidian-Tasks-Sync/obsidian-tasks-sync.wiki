# 코드 컨벤션 가이드

## 1. Branch 규칙

- 소문자 사용
- 하이픈(-)으로 단어 구분
- 간결하고 기능을 명확히 드러낼 것

---

## 📌 type 종류

| type       | 설명 |
|------------|------|
| `feat`     | 새로운 기능 추가 |
| `fix`      | 버그 수정 |
| `refactor` | 코드 리팩터링 (기능 변화 없음) |
| `docs`     | 문서 작성 또는 수정 |
| `test`     | 테스트 코드 관련 작업 |
| `chore`    | 설정, 의존성, 빌드 등 기타 작업 |
| `style`    | 코드 스타일 / 포매팅 변경 |

---

## 2. 프로젝트 구조

```bash
src/
├── main.ts                 # 플러그인 엔트리포인트
├── commands/               # Cmd+P 명령어 정의
├── controllers/            # 이벤트 기반 흐름 제어
├── models/                 # Task 등 도메인 모델 정의
│   └── remote/             # ??
├── repositories/           # 데이터 저장/동기화 레이어
├── views/                  # UI 구성 및 사용자 상호작용 처리
test/                       # 테스트 코드
```

---

## 3. 네이밍 컨벤션

| 항목        | 규칙                    | 예시                   |
|-------------|-------------------------|------------------------|
| 변수        | camelCase               | `taskList`, `isEnabled` |
| 함수        | camelCase               | `syncWithGoogle()`     |
| 클래스/타입 | PascalCase              | `TaskItem`, `TagInfo`  |
| 파일명      | kebab-case              | `sync-service.ts`      |
| boolean     | is/has/can prefix       | `isValid`, `canSave`   |

---

본 프로젝트는 아래의 코드 스타일 가이드를 따릅니다:

- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [airbnb-typescript ESLint config](https://github.com/iamturns/eslint-config-airbnb-typescript)