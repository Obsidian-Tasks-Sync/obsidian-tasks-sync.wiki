# 📘 Sync - Todo: Obsidian × Google Tasks 연동 플러그인

## 1. 프로젝트 개요

**Sync - Todo**는 Obsidian과 Google Tasks를 실시간으로 양방향 동기화하는 오픈소스 플러그인입니다.  
사용자는 Obsidian에서 작성한 할 일을 Google Tasks로 자동 등록할 수 있고,  
반대로 Google Tasks에서 생성한 일정도 Obsidian 문서 내에 자동 삽입됩니다.

> 팀명: **이게 대체 merge?**

---

## 2. 배경 및 문제 정의

- **Obsidian**은 로컬 기반 마크다운 메모 툴로, 생산성 도구로 각광받고 있음
- 강력한 커스터마이징 API를 제공하지만, 외부 일정 연동은 제한적임
- 기존 플러그인은 **단방향(읽기 전용)** 중심 → **작성 및 수정이 불가능**

> ✨ 우리는 Obsidian 문서 흐름을 유지하면서, Google Tasks와 **완전한 양방향 동기화**를 제공하고자 합니다.

---

## 3. 주요 기능

### ✅ Google Tasks → Obsidian
- 사용자의 Google Tasks 일정을 Obsidian 문서 하단에 자동 삽입
- 실시간으로 로컬 메모에서 일정 확인 및 편집 가능

### ✅ Obsidian → Google Tasks
- 마크다운 문서 내 작성된 태스크를 Google Tasks에 등록
- 태그(`@tag`) 및 날짜(`📅 2024-05-15`) 인식 → Google Tasks 속성에 자동 반영

### ⚙️ 설정창 UI/UX
- OAuth 로그인 연동
- 동기화 주기, 문서 경로, 필터 조건 등 사용자 맞춤 설정 제공

---

## 4. 시스템 아키텍처

- **Plugin Core**: Obsidian 이벤트 및 파일 처리
- **Google API Adapter**: Google Tasks와 통신
- **Settings UI**: 플러그인 내 사용자 설정
- **Test & Deploy**: CI/CD 및 버전 관리 자동화

### 기술 스택

| 영역 | 기술 |
|------|------|
| 개발언어 | TypeScript |
| 인증 | Google OAuth 2.0 |
| 테스트 | Vitest |
| 배포 | Changesets, GitHub Actions |

---

## 5. 향후 확장 계획

- ✅ AI 기반 서브태스크 자동 생성
- ✅ Task 생성 시 마크다운 문서 자동 생성
- ✅ Linear, Notion, Jira 등 외부 도구와의 연동 확장
- ✅ Google Task에 Obsidian 문서 링크 자동 삽입

---

## 6. 프로젝트 목표

- ✅ MVP: Google Tasks ↔ Obsidian 간 양방향 동기화 구현
- 🔜 향후: Obsidian Community Plugin 등록 (사용자 배포)

