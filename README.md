## 데이터 흐름을 설계하고, 측정해서 개선하고, 필요하면 직접 뜯어봅니다

백엔드 엔지니어입니다. Kotlin/Spring과 Python/FastAPI로 서비스를 만듭니다.
수집부터 서빙까지 전체를 그린 뒤 트레이드오프를 따지는 쪽을 선호합니다.

근본은 단단하게, 도구는 유연하게 — 기본기가 있으니 새로운 도구를 빠르게 흡수한다고 생각합니다.

[포트폴리오](https://coffee-sale-1d3.notion.site/99e4ec15001e822da59c01a38500490c) · [기술 블로그](https://velog.io/@hotbari) · [tangycaco@gmail.com](mailto:tangycaco@gmail.com)

---

### Stack

| | |
|---|---|
| **Backend** | Kotlin · Spring Boot / Python · FastAPI · Django |
| **Data** | PostgreSQL · PostGIS · MongoDB · Redis · Qdrant · Elasticsearch |
| **Search** | RAG (Hybrid Search · RRF · CrossEncoder Rerank) · SPARQL · GraphDB |
| **Pipeline** | LangGraph · LangChain · Celery · RabbitMQ |
| **Frontend** | Next.js · TypeScript |
| **Infra** | Docker · Jenkins · Gitea CI · Prometheus · Grafana |

---

### 무엇을 증명할 수 있나

| 저장소 | 내용 |
|---|---|
| [**BariRead**](https://github.com/hotbari/BariRead) | 외국어 원서를 원문 그대로 읽으며 문맥 기반 AI 분석·번역을 받는 서비스. FastAPI + Next.js, 테스트 73개, GitHub Actions CI, 공개 전 라이선스·비밀값 점검 문서 |
| [**wbs**](https://github.com/hotbari/wbs) | 인력 가동률·프로젝트·회의실 통합 관리. Kotlin/Spring + Next.js. **같은 성격의 불변식을 두 방법으로 풀었다** — 회의실 중복은 PostgreSQL `EXCLUDE USING gist` 제약으로, 가동률 100% 상한은 `SERIALIZABLE` + 비관적 락으로. 테스트 92개 |
| [**ocr_skills**](https://github.com/hotbari/ocr_skills) | PDF → OCR → LLM 문맥 분석 → 벡터 저장 RAG 파이프라인 |
| [**matchpoint**](https://github.com/hotbari/matchpoint) | 대회 운영 Django REST API. 트랜잭션 경계 설계와 N+1 해결 |

회사에서 맡은 일은 코드를 공개할 수 없어 [포트폴리오](https://coffee-sale-1d3.notion.site/99e4ec15001e822da59c01a38500490c)에 설계와 의사결정 중심으로 정리해 뒀습니다.

- 옥외 디지털 광고(DOOH) 편성·모니터링 CMS — 기획부터 배포·운영까지 1인 완주. Kotlin/Spring + Next.js + RabbitMQ(MQTT). 외부 Player 개발사와 인터페이스 계약 직접 조율
- 재난관리 뉴스 수집·정제 시스템 — LangGraph 상태 머신 5개, 수집→구조화 추출→지오코딩→클러스터링
- 재난 대응 매뉴얼 챗봇 — GraphDB 오픈소스를 분석해 도메인에 맞게 커스텀. SPARQL + RAG 하이브리드, **응답 110초 → 48초(56% 단축)**
- 사내문서 RAG 챗봇 — Query Rewriting → Hybrid Search → RRF → Rerank. nDCG·MRR·Recall 4단계 평가

---

### 요즘

AI가 코드를 대신 써주면서 써보지 못한 언어와 스펙까지 쓸 수 있게 됐지만, 그만큼 기술부채가 쌓이기 쉬워졌다고 봅니다. 그래서 오히려 CS 기본기 쪽을 더 파고드는 중입니다.
