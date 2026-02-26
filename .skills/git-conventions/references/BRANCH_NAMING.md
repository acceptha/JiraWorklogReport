# Branch Naming Convention — Detailed Reference

## Slug Generation Algorithm

```python
import re

def generate_slug(summary: str, max_length: int = 40) -> str:
    slug = summary.lower()
    slug = re.sub(r"[^a-z0-9]+", "-", slug)
    slug = re.sub(r"-+", "-", slug)
    slug = slug.strip("-")
    slug = slug[:max_length].rstrip("-")
    return slug
```

## Prefix Selection Algorithm

```python
ISSUE_TYPE_PREFIX = {
    "bug": "bugfix",
    "story": "feature",
    "task": "task",
    "epic": "epic",
    "improvement": "improve",
    "sub-task": "feature",
}

HOTFIX_PRIORITIES = {"critical", "blocker"}

def get_prefix(issue_type: str, priority: str = "") -> str:
    issue_type_lower = issue_type.lower()
    if issue_type_lower == "bug" and priority.lower() in HOTFIX_PRIORITIES:
        return "hotfix"
    return ISSUE_TYPE_PREFIX.get(issue_type_lower, "feature")
```

## Full Branch Name Generation

```python
def generate_branch_name(
    issue_key: str,
    summary: str,
    issue_type: str,
    priority: str = "",
) -> str:
    prefix = get_prefix(issue_type, priority)
    slug = generate_slug(summary)
    if slug:
        return f"{prefix}/{issue_key}-{slug}"
    return f"{prefix}/{issue_key}"
```

## Base Branch Detection

```python
import subprocess

def find_base_branch(preferred: str | None = None) -> str:
    if preferred:
        return preferred
    for candidate in ["develop", "main", "master"]:
        result = subprocess.run(
            ["git", "rev-parse", "--verify", candidate],
            capture_output=True,
        )
        if result.returncode == 0:
            return candidate
    raise RuntimeError("No base branch found")
```

## Edge Cases

| Scenario                          | Result                              |
|-----------------------------------|-------------------------------------|
| 한글만 있는 Summary               | prefix + issue key만 사용           |
| 특수문자가 많은 Summary           | 하이픈으로 치환 후 축약             |
| Summary가 40자 초과               | 40자에서 잘림, 마지막 하이픈 제거   |
| Issue type을 알 수 없음           | `feature/` 기본값 사용              |
| Priority 정보 없는 Bug            | `bugfix/` 사용 (hotfix 아님)        |
