# 뉴스 분석 에이전트

산업별 뉴스를 검색해 시장 분석 보고서를 작성하는 프로그램입니다.<br>
같은 작업을 LangGraph와 CrewAI로 각각 구현했습니다.

## 기간

- 2026.05

## 주요 기능

- 뉴스 수집
  - 한국과 미국 시장의 산업별 뉴스 검색
  - 관심 종목 뉴스 검색
- 분석 보고서
  - 산업별 요약, 주요 신호, 위험 요인 정리
  - 전체 시장 흐름을 종합해 마크다운 파일로 저장

## 구현 내용

- LangGraph
  - 검색, 산업별 분석, 종합 순서로 실행
  - 검색 결과가 없으면 다시 검색
- CrewAI
  - 뉴스를 모으는 에이전트와 분석하는 에이전트로 역할 분리

## 사용 기술

- Python
- LangGraph
- CrewAI
- Ollama
- Tavily
- Docker

## 실행

`.env.example`을 `.env`로 복사하고 Ollama 주소와 Tavily API 키를 설정합니다.

```
pip install -r requirements.txt
python graph_agent.py --engine langgraph --market KR
python graph_agent.py --engine crewai --market US
```
