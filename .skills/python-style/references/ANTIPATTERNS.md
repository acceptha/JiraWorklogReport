# Python Antipatterns & Fixes

## Mutable Default Arguments

```python
# Bad: 리스트가 호출 간에 공유된다
def add_entry(entries: list = []):
    entries.append("new")
    return entries

# Good
def add_entry(entries: list | None = None):
    if entries is None:
        entries = []
    entries.append("new")
    return entries

# Best: dataclass에서는 field(default_factory=...)
@dataclass
class ReportData:
    entries: list[WorklogEntry] = field(default_factory=list)
```

## God Method

```python
# Bad: 하나의 메서드에서 fetch + parse + export 전부 수행
def generate_report(self):
    issues = self._client.search_issues(...)
    entries = []
    for issue in issues:
        for wl in self._client.worklogs(issue.key):
            entries.append(WorklogEntry(...))
    wb = Workbook()
    # ... 50줄의 Excel 생성 코드 ...
    wb.save("report.xlsx")

# Good: 단계별로 분리
raw = self._fetcher.fetch_issues()        # Extract
data = self._parser.parse(raw)            # Transform
path = self._exporter.export(data, path)  # Load
```

## Bare Except

```python
# Bad
try:
    response = api.call()
except:
    print("error")

# Bad
try:
    response = api.call()
except Exception:
    pass

# Good
try:
    response = api.call()
except ConnectionError as e:
    logger.error("API 연결 실패: %s", e)
    raise
```

## String Concatenation in Loops

```python
# Bad: O(n²) 메모리 할당
result = ""
for entry in entries:
    result += f"{entry.issue_key}\n"

# Good
lines = [f"{entry.issue_key}" for entry in entries]
result = "\n".join(lines)
```

## isinstance Over Type Comparison

```python
# Bad
if type(value) == str:

# Good
if isinstance(value, str):
```

## Unnecessary Else After Return

```python
# Bad
def get_prefix(issue_type: str) -> str:
    if issue_type == "bug":
        return "bugfix"
    else:
        return "feature"

# Good
def get_prefix(issue_type: str) -> str:
    if issue_type == "bug":
        return "bugfix"
    return "feature"
```

## Magic Numbers

```python
# Bad
if len(slug) > 40:
    slug = slug[:40]

# Good
MAX_SLUG_LENGTH = 40

if len(slug) > MAX_SLUG_LENGTH:
    slug = slug[:MAX_SLUG_LENGTH]
```
