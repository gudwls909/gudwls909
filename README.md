## 김형진 (Hyungjin Kim) · AI Agent Engineer

LLM 에이전트가 **검증된 지식과 경험을 쌓아 다시 쓰는 구조**를 만들고, 그 구조가 정말 에이전트를 낫게 하는지 **사전 등록한 평가로** 잽니다.
서울대학교 전기·정보공학부 박사 (2027.02 졸업 예정) · 학위논문 *Deployment-Time Enhancement of Pretrained Decision-Making Systems without Retraining*

### Projects

| 프로젝트 | 무엇을 | 핵심 결과 |
|---|---|---|
| [**HR Context Agent**](https://github.com/gudwls909/labor-law-rag-agent) · [데모](https://hr.hyungjinkim.dev) | 노동법·사내규정 RAG Agent + 조문 참조 그래프, 대화 → 업무 규칙 추출, 검증·승인된 피드백만 지식으로 쓰는 게이트 | held-out 24문항 22.3 vs RAG 17.0 · 규칙 추출 10/10, 함정 0 · 검증 없는 피드백은 12문항 중 11개 답을 오염, 게이트(승인 전) 11/12 |
| [**AutoSkill**](https://github.com/gudwls909/autoskill-ieee) | Voyager형 마인크래프트 LLM Agent의 스킬 중복 제거·재사용 (IEEE Access, under review, 제1저자) | Tech Tree Score +29.7% (10회), 스킬 라이브러리 31% 축소, 재사용률 0.2% → 36.9% |
| [**Experiment Ops Agent**](https://github.com/gudwls909/exp-ops-agent) | GPU 학습 장애를 진단하고 사람 승인 후 고쳐 재시작 (MCP, 승인 게이트, 런북 메모리) | held-out 좋은 수정 8/10 vs 재시작 2/10 · 런북 메모리로 첫 라운드 해결 12/14 vs 0/14 |
| [**Agent KV Bench**](https://github.com/gudwls909/agent-kv-bench) | Agent 트레이스(LLM 호출 225개)를 vLLM으로 재생해 Prefix Caching과 KV cache 용량 효과 측정 | 프롬프트 74% 재사용, 처리량 2.0배 · KV 용량이 동시 에이전트 × 대화 길이보다 작으면 hit rate 72% → 48% |
| [**EDA Sizing Agent**](https://github.com/gudwls909/analog-sizing-agent) | SKY130 5T OTA를 ngspice 도구로 사이징 (15개 corner·온도 조건) | 처음 보는 시작점 10개 중 9개를 3회 중 2회 이상 해결 (실행 25/30) vs 교과서 규칙 3/10 |

### Publications

- **AutoSkill**: Semantic Deduplication and Reuse-Aware Skill Learning for Open-World LLM Agents — IEEE Access, under review (first author)
- **SAS**: Lyapunov-Guided Self-Alignment: Test-Time Adaptation for Offline Safe Reinforcement Learning — AISTATS 2026 (joint first author)
- **REST**: Performance Improvement of a Black Box Model via RL-based Spatial Transformation — AAAI 2020 (joint first author)

### Stack

Python · LangGraph · vLLM · OpenAI API · MCP · BM25 + embedding hybrid retrieval · FastAPI · SQLite · pytest · PyTorch · Docker · Linux + systemd + Cloudflare Tunnel
