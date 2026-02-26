# JiraWorklogReport - Agent Skills

## 프로젝트 개요
Jira 이슈의 워크로그 데이터를 조회하여 리포트(Excel, Markdown, Text)를 생성하는 CLI 도구.

## 아키텍처: Pipeline + Strategy 하이브리드 패턴

### 핵심 원칙
- **Pipeline (Pipe & Filter)**: 데이터 흐름은 `Extract → Transform → Load` 단방향
- **Strategy (Export 계층만)**: 출력 형식은 `BaseExporter`를 상속하여 확장
- **단일 책임 원칙**: 각 클래스는 하나의 역할만 수행

### 데이터 흐름
```
[JiraFetcher] → raw API response
     ↓
[WorklogParser] → list[WorklogEntry]
     ↓
[Pipeline] → Exporter 선택 및 실행
     ↓
[ExcelExporter | MarkdownExporter | TextExporter] → 파일 출력
```

### 디렉토리 구조
```
JiraWorklogReport/
├── CLAUDE.md              # 이 파일 - 프로젝트 레벨 지시사항
├── .skills/               # Agent Skills (git-conventions 등)
├── README.md
├── requirements.txt
├── config.yaml            # Jira 연결 설정 (gitignore 대상)
├── main.py                # CLI 엔트리포인트
├── src/
│   ├── __init__.py
│   ├── models.py          # 데이터 모델 (dataclass)
│   ├── fetcher.py         # Extract - Jira REST API 조회
│   ├── parser.py          # Transform - 응답 데이터 가공
│   ├── pipeline.py        # 파이프라인 오케스트레이터
│   └── exporters/
│       ├── __init__.py    # ExporterRegistry (팩토리)
│       ├── base.py        # BaseExporter (ABC)
│       ├── excel_exporter.py
│       ├── markdown_exporter.py
│       └── text_exporter.py
├── output/                # 생성된 리포트 (gitignore 대상)
└── tests/
```

## 코딩 컨벤션

### 스타일
- Python 3.11+, 타입 힌트 필수
- docstring: reST(Sphinx) 스타일 (`:param`, `:return`, `:raises`)
- 변수/함수: snake_case, 클래스: PascalCase
- 라인 길이: 100자 이내
- f-string 사용 권장, .format() 지양

### 새 Exporter 추가 방법
1. `src/exporters/` 에 `{format}_exporter.py` 생성
2. `BaseExporter`를 상속하고 `export()` 메서드 구현
3. `src/exporters/__init__.py`의 `ExporterRegistry`에 등록
4. 끝. Pipeline 코드 수정 불필요

### 의존성 관리
- Jira 연동: `jira` 라이브러리
- Excel 생성: `openpyxl`
- 설정 관리: `pyyaml`
- 테스트: `pytest`

### 테스트 규칙
- 테스트 파일: `tests/test_{모듈명}.py`
- Jira API 호출은 반드시 mock 처리
- Exporter 테스트는 실제 파일 생성 후 내용 검증

## 자주 쓰는 명령어
```bash
# 실행
python main.py --format excel --output ./output
python main.py --format markdown
python main.py --format text

# 테스트
pytest tests/ -v

# 특정 테스트
pytest tests/test_parser.py -v
```

## 주의사항
- `config.yaml`에 Jira 토큰이 포함되므로 절대 커밋하지 않는다
- `output/` 디렉토리의 생성된 파일도 커밋하지 않는다
- 새 기능 추가 시 이 CLAUDE.md도 함께 업데이트한다
- Git 브랜치/커밋/워크플로우 규칙은 `.skills/git-conventions/SKILL.md`를 따른다
- 새 Exporter 추가 시 `.skills/exporter-creation/SKILL.md`의 절차를 따른다
- Python 코딩 스타일은 `.skills/python-style/SKILL.md`를 따른다
