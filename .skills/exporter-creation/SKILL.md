---
name: exporter-creation
description: >
  새로운 Export 형식을 추가하는 절차적 가이드.
  Use when adding a new output format (e.g. CSV, PDF, HTML) to the JiraWorklogReport pipeline.
  Covers BaseExporter 상속, ExporterRegistry 등록, 테스트 작성까지의 전체 워크플로우.
metadata:
  author: acceptha
  version: "1.0"
---

# Exporter Creation Guide

새 출력 형식을 추가할 때 이 스킬을 따른다. Pipeline 코드는 수정하지 않는다.

## Step-by-step

### Step 1: Exporter 파일 생성

`src/exporters/{format}_exporter.py` 파일을 생성한다.

```python
"""CSV 형식 Exporter."""

from pathlib import Path

from src.exporters.base import BaseExporter
from src.models import ReportData


class CsvExporter(BaseExporter):
    """워크로그 데이터를 CSV 파일로 내보낸다."""

    @property
    def file_extension(self) -> str:
        return ".csv"

    def export(self, data: ReportData, output_path: Path) -> Path:
        filepath = self._build_filename(data, output_path)
        # 구현
        return filepath
```

필수 규칙:
- `BaseExporter`를 상속한다
- `file_extension` 프로퍼티를 구현한다 (점 포함, 예: `.csv`)
- `export()` 메서드를 구현하고 생성된 파일 경로를 반환한다
- 파일명은 `self._build_filename(data, output_path)`로 생성한다
- 클래스명은 `{Format}Exporter` PascalCase를 따른다

### Step 2: Registry에 등록

`src/exporters/__init__.py`의 `ExporterRegistry._EXPORTERS`에 추가한다.

```python
from src.exporters.csv_exporter import CsvExporter

_EXPORTERS: dict[str, type[BaseExporter]] = {
    # ... 기존 항목 ...
    "csv": CsvExporter,
}
```

약어가 있으면 함께 등록한다 (예: `"md": MarkdownExporter`).

### Step 3: 테스트 작성

`tests/test_exporters.py`에 테스트 클래스를 추가한다.

```python
class TestCsvExporter:
    def test_export_creates_file(self, sample_data, tmp_output):
        exporter = ExporterRegistry.get("csv")
        filepath = exporter.export(sample_data, tmp_output)
        assert filepath.exists()
        assert filepath.suffix == ".csv"

    def test_export_contains_data(self, sample_data, tmp_output):
        exporter = ExporterRegistry.get("csv")
        filepath = exporter.export(sample_data, tmp_output)
        content = filepath.read_text(encoding="utf-8")
        assert "DEV-101" in content
```

최소 2개 테스트: 파일 생성 확인 + 데이터 포함 확인.

### Step 4: 확인

```bash
pytest tests/test_exporters.py -v
python main.py -f csv
```

## Checklist

- [ ] `src/exporters/{format}_exporter.py` 생성
- [ ] `BaseExporter` 상속, `file_extension` + `export()` 구현
- [ ] `ExporterRegistry._EXPORTERS`에 등록
- [ ] `tests/test_exporters.py`에 테스트 추가
- [ ] `pytest` 통과 확인
- [ ] `__init__.py`의 `__all__`에 추가

## Common Mistakes

- `file_extension`에서 점(`.`)을 빠뜨리면 파일명이 `report_20250226csv`가 된다
- `_build_filename` 대신 직접 파일명을 만들면 타임스탬프 형식이 일관성 없어진다
- Registry에 등록하지 않으면 `main.py --format`의 choices에 나타나지 않는다

상세 인터페이스 스펙은 [references/BASE_EXPORTER_API.md](references/BASE_EXPORTER_API.md) 참고.
