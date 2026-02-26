---
name: git-conventions
description: >
  Git branch naming, commit message formatting, and workflow rules for Jira-integrated projects.
  Use when creating branches from Jira issues, writing commit messages, or pushing code.
  Covers branch prefix selection by issue type, summary slug generation, commit type conventions,
  and personal project exception rules.
metadata:
  author: acceptha
  version: "1.0"
---

# Git Conventions

이 스킬은 Git 브랜치 생성, 커밋 메시지 작성, push 워크플로우에 대한 규칙을 정의한다.

## Branch Naming

### Format

```
{prefix}/{issue-key}-{summary-slug}
```

### Prefix Rules

| Jira Issue Type          | Branch Prefix | 설명           |
|--------------------------|---------------|----------------|
| Bug                      | `bugfix/`     | 버그 수정      |
| Bug (Critical/Blocker)   | `hotfix/`     | 긴급 버그 수정 |
| Story                    | `feature/`    | 새 기능 개발   |
| Task                     | `task/`       | 일반 작업      |
| Epic                     | `epic/`       | 대규모 기능    |
| Improvement              | `improve/`    | 기존 기능 개선 |
| Sub-task                 | `feature/`    | 하위 작업      |
| 기타                     | `feature/`    | 기본값         |

### Summary Slug Rules

1. 모두 소문자로 변환
2. 영문 알파벳과 숫자만 유지
3. 나머지 문자는 하이픈(`-`)으로 치환
4. 연속된 하이픈은 하나로 축약
5. 앞뒤 하이픈 제거
6. 최대 40자로 제한
7. 슬러그가 비어있으면(한글만 있는 경우 등) 이슈 키만 사용

### Examples

| Jira Issue                              | Branch Name                              |
|-----------------------------------------|------------------------------------------|
| BUG PROJ-101 "Fix login error"          | `bugfix/PROJ-101-fix-login-error`        |
| BUG(Critical) PROJ-100 "Server crash"   | `hotfix/PROJ-100-server-crash`           |
| STORY PROJ-202 "Add user profile page"  | `feature/PROJ-202-add-user-profile-page` |
| TASK PROJ-303 "Update CI/CD pipeline"   | `task/PROJ-303-update-ci-cd-pipeline`    |
| EPIC PROJ-404 "Payment system"          | `epic/PROJ-404-payment-system`           |
| Improvement PROJ-450 "Optimize query"   | `improve/PROJ-450-optimize-query`        |
| STORY PROJ-505 "로그인 기능 구현"        | `feature/PROJ-505`                       |
| STORY PROJ-606 "Add OAuth2 로그인"      | `feature/PROJ-606-add-oauth2`            |

### Base Branch

브랜치 생성 시 base 브랜치 탐색 순서:

1. `develop` (기본)
2. `main`
3. `master`

## Commit Messages

### Format

```
{type}: {간결한 설명}
```

### Type Rules

| Type       | 용도                      |
|------------|---------------------------|
| `feat`     | 새 기능 추가              |
| `fix`      | 버그 수정                 |
| `refactor` | 리팩토링 (기능 변경 없음) |
| `docs`     | 문서 수정                 |
| `test`     | 테스트 추가/수정          |
| `chore`    | 빌드, 설정 등 기타 작업   |

### Examples

```
feat: Jira 워크로그 Excel 리포트 생성 기능 추가
fix: 날짜 파싱 시 timezone 오프셋 누락 수정
refactor: ExporterRegistry를 팩토리 패턴으로 전환
docs: README에 아키텍처 다이어그램 추가
test: WorklogParser 빈 입력 케이스 테스트 추가
chore: requirements.txt에 openpyxl 버전 고정
```

## Workflow

### Personal Project Exception

이 프로젝트는 개인 프로젝트이므로 별도 브랜치를 생성하지 않고 `main` 브랜치에 직접 커밋한다.

```bash
git add .
git commit -m "{type}: 작업 내용"
git push origin main
```

상세 브랜치 네이밍 규칙은 팀 프로젝트 전환 시 적용한다.
자세한 내용은 [references/BRANCH_NAMING.md](references/BRANCH_NAMING.md) 참고.
