---
name: python-style
description: >
  Python 코딩 컨벤션과 스타일 가이드.
  Use when writing or reviewing Python code in any project.
  Covers type hints, docstrings, naming, imports, error handling, and formatting rules.
  Reusable across multiple Python projects.
metadata:
  author: acceptha
  version: "1.0"
---

# Python Style Guide

## Type Hints

모든 함수의 파라미터와 반환값에 타입 힌트를 명시한다.

```python
# Good
def fetch_issues(self, jql: str | None = None, max_results: int = 100) -> list[dict]:

# Bad
def fetch_issues(self, jql=None, max_results=100):
```

- Python 3.11+ 문법 사용: `str | None` (Union 대신), `list[dict]` (List 대신)
- `Any` 사용을 지양한다. 구체적인 타입을 명시할 수 없으면 `object`를 쓴다
- 클래스 변수도 타입 힌트를 명시한다

## Docstring

reST(Sphinx) 스타일을 따른다. 모든 public 클래스와 함수에 작성한다.

```python
def parse(self, raw_issues: list[dict]) -> ReportData:
    """raw 이슈 데이터를 ReportData로 변환한다.

    :param raw_issues: JiraFetcher.fetch_issues()의 반환값.
    :return: 정제된 ReportData 객체.
    :raises ValueError: raw_issues의 형식이 잘못된 경우.
    """
```

규칙:
- 첫 줄은 동사로 시작하는 한 줄 요약 (`"""...한다."""`)
- `:param`, `:return`, `:raises` 지시자는 필요한 경우에만 작성
- private 메서드(`_`prefix)는 한 줄 docstring이면 충분
- 자명한 메서드(`__init__`, 단순 getter)는 생략 가능

## Naming

| 대상         | 규칙         | 예시                       |
|--------------|--------------|----------------------------|
| 변수/함수    | snake_case   | `fetch_issues`, `raw_data` |
| 클래스       | PascalCase   | `WorklogParser`, `ReportData` |
| 상수         | UPPER_SNAKE  | `MAX_RESULTS`, `DEFAULT_FORMAT` |
| private      | `_` prefix   | `_parse_single`, `_client` |
| 파일/모듈    | snake_case   | `excel_exporter.py`        |

- 약어도 PascalCase 규칙을 따른다: `HttpClient` (not `HTTPClient`)
- boolean 변수는 `is_`, `has_`, `can_` prefix를 사용한다

## Imports

순서: 표준 라이브러리 → 서드파티 → 로컬. 그룹 사이에 빈 줄을 넣는다.

```python
import logging
from datetime import datetime
from pathlib import Path

from openpyxl import Workbook

from src.exporters.base import BaseExporter
from src.models import ReportData
```

- `import *` 금지
- 순환 import 발생 시 TYPE_CHECKING 블록을 사용한다

## Error Handling

```python
# Good: 구체적인 예외를 잡는다
try:
    config = load_config()
except FileNotFoundError as e:
    logger.error("설정 파일 없음: %s", e)
    raise

# Bad: 모든 예외를 삼킨다
try:
    config = load_config()
except Exception:
    pass
```

규칙:
- `except Exception` 은 최상위 엔트리포인트에서만 사용
- 예외 메시지는 사용자가 다음 행동을 알 수 있게 작성
- 로깅 시 `%s` 포매팅 사용 (f-string 아님, lazy evaluation을 위해)

## Formatting

- 라인 길이: 100자 이내
- 문자열: f-string 사용 (`.format()`, `%` 지양)
- 컬렉션: trailing comma 사용

```python
# Good
results.append({
    "key": issue.key,
    "summary": issue.fields.summary,
    "worklogs": worklogs,  # trailing comma
})
```

## Data Classes

불변 데이터는 `frozen=True`를 사용한다. 계산된 값은 `@property`로 제공한다.

```python
@dataclass(frozen=True)
class WorklogEntry:
    issue_key: str
    time_spent_seconds: int

    @property
    def time_spent_hours(self) -> float:
        return round(self.time_spent_seconds / 3600, 2)
```

상세 예시와 안티패턴은 [references/ANTIPATTERNS.md](references/ANTIPATTERNS.md) 참고.
