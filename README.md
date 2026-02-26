# Jira Worklog Report

Jira 이슈의 워크로그 데이터를 조회하여 리포트를 생성하는 CLI 도구입니다.

## 지원 형식

- **Excel** (.xlsx) - 상세 + 요약 시트
- **Markdown** (.md) - 테이블 형식
- **Text** (.txt) - 일반 텍스트

## 아키텍처

**Pipeline + Strategy 하이브리드 패턴**을 사용합니다.

```
                    ┌─────────────────────────────────────────────┐
                    │              Pipeline (ETL)                  │
                    │                                             │
  config.yaml ─►   │  ┌──────────┐   ┌──────────────┐            │
                    │  │  Jira    │   │   Worklog    │            │
  Jira REST API ──►│  │ Fetcher  │──►│   Parser     │──► ReportData
                    │  │(Extract) │   │ (Transform)  │       │    │
                    │  └──────────┘   └──────────────┘       │    │
                    │                                        │    │
                    └────────────────────────────────────────┼────┘
                                                             │
                           ┌─────────────────────────────────┼──────────┐
                           │         ExporterRegistry        │          │
                           │           (Strategy)            ▼          │
                           │  ┌───────────┬────────────┬──────────┐    │
                           │  │   Excel   │  Markdown  │   Text   │    │
                           │  │ Exporter  │  Exporter  │ Exporter │    │
                           │  └─────┬─────┴─────┬──────┴────┬─────┘    │
                           │        │           │           │          │
                           └────────┼───────────┼───────────┼──────────┘
                                    ▼           ▼           ▼
                                 .xlsx         .md         .txt
```

### 핵심 설계 원칙

- **Pipeline**: 데이터 흐름은 `Extract → Transform → Load` 단방향으로만 흐른다
- **Strategy**: 출력 형식은 `BaseExporter`를 상속하여 확장한다. 새 형식 추가 시 Pipeline 코드 수정 불필요
- **단일 책임**: 각 클래스는 하나의 역할만 수행한다

> 개발 규칙, 코딩 컨벤션, 확장 방법 등 상세한 개발 가이드는 [CLAUDE.md](CLAUDE.md)를 참고하세요.

## 프로젝트 구조

```
JiraWorklogReport/
├── CLAUDE.md              # 에이전트 스킬 & 개발 가이드
├── main.py                # CLI 엔트리포인트
├── src/
│   ├── models.py          # 데이터 모델 (dataclass)
│   ├── config.py          # YAML 설정 로더
│   ├── fetcher.py         # Extract - Jira API 조회
│   ├── parser.py          # Transform - 데이터 변환
│   ├── pipeline.py        # 파이프라인 오케스트레이터
│   └── exporters/
│       ├── base.py        # BaseExporter (ABC)
│       ├── excel_exporter.py
│       ├── markdown_exporter.py
│       ├── text_exporter.py
│       └── __init__.py    # ExporterRegistry (팩토리)
├── output/                # 생성된 리포트
└── tests/
```

## 설치

```bash
pip install -r requirements.txt
```

## 설정

```bash
cp config.yaml.example config.yaml
# config.yaml에 Jira 서버, 이메일, API 토큰을 입력하세요
```

## 사용법

```bash
# Excel 리포트 (기본)
python main.py

# Markdown 리포트
python main.py -f markdown

# Text 리포트 + 상세 로그
python main.py -f text -v

# 커스텀 JQL
python main.py -q "project = DEV AND updated >= -7d" -f excel
```

## 새 Exporter 추가하기

1. `src/exporters/`에 `{format}_exporter.py` 생성
2. `BaseExporter`를 상속하고 `export()` 메서드 구현
3. `ExporterRegistry`에 한 줄 등록

Pipeline 코드 수정은 필요 없습니다.
