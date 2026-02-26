# BaseExporter API Reference

## Class: `BaseExporter` (ABC)

위치: `src/exporters/base.py`

### Abstract Properties

#### `file_extension -> str`

출력 파일의 확장자. 점(`.`)을 포함해야 한다.

```python
@property
@abstractmethod
def file_extension(self) -> str:
    """예: '.xlsx', '.md', '.txt', '.csv'"""
```

### Abstract Methods

#### `export(data: ReportData, output_path: Path) -> Path`

리포트 데이터를 파일로 내보내고 생성된 파일 경로를 반환한다.

| Parameter     | Type       | Description        |
|---------------|------------|--------------------|
| `data`        | ReportData | 정제된 리포트 데이터 |
| `output_path` | Path       | 출력 디렉토리 경로   |
| **Returns**   | Path       | 생성된 파일 전체 경로 |

### Helper Methods

#### `_build_filename(data: ReportData, output_path: Path) -> Path`

타임스탬프 기반 파일명을 자동 생성한다. 출력 디렉토리가 없으면 자동으로 생성한다.

패턴: `worklog_report_{YYYYMMDD_HHMMSS}{file_extension}`

예시: `output/worklog_report_20250226_143052.csv`

## Class: `ReportData`

위치: `src/models.py`

Exporter에서 접근 가능한 주요 속성:

| Attribute         | Type                   | Description              |
|-------------------|------------------------|--------------------------|
| `entries`         | `list[WorklogEntry]`   | 워크로그 항목 리스트     |
| `generated_at`    | `datetime`             | 리포트 생성 시각         |
| `title`           | `str`                  | 리포트 제목              |
| `total_hours`     | `float` (property)     | 총 작업 시간             |
| `author_summary`  | `dict[str, float]` (property) | 작성자별 시간 합계 |

## Class: `WorklogEntry`

위치: `src/models.py`

| Attribute            | Type       | Description              |
|----------------------|------------|--------------------------|
| `issue_key`          | `str`      | 이슈 키 (예: DEV-101)   |
| `issue_summary`      | `str`      | 이슈 제목               |
| `author`             | `str`      | 작성자 이름             |
| `time_spent_seconds` | `int`      | 작업 시간 (초)          |
| `started`            | `datetime` | 작업 시작 시각          |
| `comment`            | `str`      | 코멘트                  |
| `time_spent_hours`   | `float` (property) | 시간 단위 변환   |
| `started_date`       | `str` (property)   | YYYY-MM-DD 문자열 |

## Class: `ExporterRegistry`

위치: `src/exporters/__init__.py`

### 등록 방법

`_EXPORTERS` 딕셔너리에 key-value 추가:

```python
_EXPORTERS: dict[str, type[BaseExporter]] = {
    "excel": ExcelExporter,
    "markdown": MarkdownExporter,
    "md": MarkdownExporter,       # 약어 별칭
    "text": TextExporter,
    "txt": TextExporter,           # 약어 별칭
    "csv": CsvExporter,           # ← 새로 추가
}
```

- key: CLI에서 `--format` 인자로 사용되는 문자열
- value: `BaseExporter` 서브클래스 (인스턴스 아님, 클래스 자체)
- 약어 별칭을 함께 등록하면 사용자 편의성이 올라간다
