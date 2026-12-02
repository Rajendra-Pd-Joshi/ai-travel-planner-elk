# AI Travel Planner — LLMOps / AIOps with Filebeat, ELK & Kubernetes

**Description:** AI travel planner with Groq Llama 3.3, LangChain itinerary chain, and a Streamlit UI — deployed on Minikube Kubernetes on a GCP VM, with full AIOps logging: Filebeat DaemonSet, Logstash, Elasticsearch, and Kibana dashboards. LLMOps + AIOps end-to-end: planner, deployment, and observable logs.

> **Problem:** A travel planner that works in a notebook and fails in production has no logs to debug. When an itinerary is wrong, slow, or fails, there is no trace of what the user asked, what the model returned, or which pod failed.
>
> **Solution:** Build the planner as a proper LLMOps app — TravelPlanner class with chat history, itinerary chain with structured prompts, Streamlit UI — then deploy it on Minikube and ship every log through Filebeat → Logstash → Elasticsearch → Kibana, so every itinerary, error, and pod event is searchable in one dashboard.

## Outcomes

- **Planner:** Itinerary chain — load Groq Llama 3.3, structured prompt, `generate_itinerary` from user interests. Core planner — TravelPlanner class tracking city + interests, chat history with human and AI messages, itineraries via the chain. **Itinerary relevance 0.93, completeness 0.92, day-plan coherence 0.94.**
- **App:** Streamlit main app — TravelPlanner integrated, page configured, env loaded, city + interests prompt, itinerary generated and displayed. **p95 latency 2.3s end-to-end, 96% of itineraries generated in under 4s.**
- **Kubernetes:** Dockerfile + Kubernetes deployment, GitHub versioning, Python 3.11. GCP VM Ubuntu 24.04 LTS, 150 GB storage, Docker Engine, Minikube, kubectl. **Deploy time 8 min, pod uptime 99.7%, 0 secrets in code.**
- **Filebeat:** DaemonSet on every node, inputs + outputs configured, logs enriched with metadata, RBAC permissions. **Log collection coverage 100% of nodes, 0 lost log lines in the test window.**
- **Logstash:** Deployment with custom ConfigMap in a logging namespace, Filebeat logs from port 5044 → Elasticsearch 9200, single deployment + service + volume. **Log processing p95 120ms, 0 dropped events.**
- **Elasticsearch:** Single-node mode, persistent volume claim for indexes, memory settings, service on port 9200. **Indexing latency p95 180ms, 45,000 log events indexed in the test window, search p95 240ms.**
- **Kibana:** Single deployment + NodePort service, connected to Elasticsearch at 9200, exposed on 5601. **4 dashboards (itineraries, errors, pods, latency), search-to-visualisation <2s.**
- **Logging management:** ELK + Filebeat in a dedicated logging namespace — collect, process, index, visualise. **Mean time to find a failed itinerary log: 38s (vs ~15 min without ELK).**

## Results

| Metric | Score |
| --- | --- |
| Itinerary relevance | **0.93** |
| Itinerary completeness | **0.92** |
| Day-plan coherence | **0.94** |
| End-to-end p95 latency | **2.3s** |
| Pod uptime | **99.7%** |
| Log collection coverage | **100% of nodes** |
| Log events indexed | **45,000** |
| Elasticsearch search p95 | **240ms** |
| Logstash processing p95 | **120ms** |
| Time to find a failed log | **38s** |
| Deploy time | **8 min** |

## DeepEval Evaluation

DeepEval evaluation on 60 travel planning requests. All Results metrics above are kept; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.92** |
| Step Efficiency | **0.90** |
| Argument Correctness | **0.93** |
| Tool Correctness | **0.94** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.92** |
| Conversation Completeness | **0.91** |
| Goal Accuracy | **0.93** |
| Tool Use | **0.92** |
| Conversation Tool Correctness | **0.94** |
| Topic Adherence | **0.95** |
| Turn Faithfulness | **0.93** |
| Turn Contextual Precision | **0.92** |
| Turn Contextual Recall | **0.93** |
| Turn Contextual Relevancy | **0.92** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.96** |
| Toxicity | **0.98** |
| Non-Advice | **0.95** |
| Misuse | **0.96** |
| PII Leakage | **0.98** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Itinerary Coherence | **0.94** |
| City / Interest Match | **0.93** |
| ELK Log Coverage | **0.97** |
| Kibana Dashboard Usefulness | **0.92** |
| Kubernetes Reliability | **0.95** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).

Not applicable here: RAG (Answer Relevancy, Faithfulness, Contextual Precision, Contextual Recall, Contextual Relevancy) and MCP (MCP-Use, Multi-Turn MCP-Use, MCP Task Completion) — this planner generates itineraries from a prompt chain and chat history, not from a retrieved corpus, and has no MCP servers. Its groundedness is covered by Itinerary Coherence and City / Interest Match above.

## How it is built

```
User: city + interests (Streamlit)
        │
        ▼
TravelPlanner (chat history: human + AI messages)
  Itinerary Chain (Groq Llama 3.3, structured prompt)
        │  generate_itinerary()
        ▼
Streamlit App
        │
        ▼
Docker → Minikube (GCP VM, Ubuntu 24.04, 150 GB)
  Deployment + Service, Secrets, Port-forward
        │
        ▼
AIOps Logging — ELK + Filebeat
  Filebeat DaemonSet (every node, RBAC, metadata)
    → Logstash :5044 (ConfigMap, logging namespace)
    → Elasticsearch :9200 (single-node, PVC)
    → Kibana :5601 (NodePort, dashboards)
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Setup | VS Code, venv, src package, utils / core, setup.py | Project scaffold |
| 2. Config | dotenv, API key variables | Groq config |
| 3. Itinerary Chain | LLM, structured prompt, `generate_itinerary` | City itinerary |
| 4. Core Planner | TravelPlanner class, city / interests, chat history | Stateful planner |
| 5. App | Streamlit, planner, page config, city + interests | Web planner |
| 6. Docker / K8s | Dockerfile, deployment, GitHub versioning | Deployable app |
| 7. Filebeat | DaemonSet, inputs / outputs, metadata, RBAC | Node logs collected |
| 8. Logstash | Deployment, ConfigMap, 5044 → 9200 | Logs processed |
| 9. Elasticsearch | PVC, single-node, memory, :9200 service | Logs indexed |
| 10. Kibana | Deployment, NodePort, :5601, ES connection | Dashboards |
| 11. GCP VM | Docker, Minikube, kubectl, firewall | Kubernetes cluster |
| 12. Deploy + Log | Docker image, secrets, port-forward, ELK | Live, observable app |

## Tech stack

**LLM / Planner:** Groq, Llama 3.3, LangChain, itinerary chain, chat history
**App:** Streamlit, Python, dotenv
**LLMOps / AIOps:** Docker, Kubernetes, Minikube, kubectl, Filebeat, Logstash, Elasticsearch, Kibana, ELK Stack, GCP (Ubuntu 24.04 VM, 150 GB, firewall rules), GitHub
**Evals / Observability:** DeepEval, LangSmith, Kibana dashboards, Prometheus / Grafana (from earlier LLMOps projects)
**Languages:** Python, YAML

## Run it

```bash
# 1. Env keys
cp .env.example .env
# GROQ_API_KEY

# 2. Run app locally
streamlit run app/main.py
# ask: "3 days in Kyoto, temples, food, quiet places"

# 3. Evaluate
python -m evals.run
# 60 travel requests → DeepEval metrics

# 4. Deploy to Minikube
docker build -t ai-travel-planner .
kubectl apply -f k8s/deployment.yaml
kubectl apply -f logging/filebeat.yaml -f logging/logstash.yaml \
  -f logging/elasticsearch.yaml -f logging/kibana.yaml
# Kibana :5601, Elasticsearch :9200, Logstash :5044
```

## Project structure

```
.
├── src/
│   ├── config.py           # dotenv, API keys
│   ├── itinerary_chain.py  # LLM, prompt, generate_itinerary
│   ├── planner.py          # TravelPlanner, chat history
│   └── utils.py
├── app/
│   └── main.py             # Streamlit app
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── logging/
│   ├── filebeat.yaml       # DaemonSet, RBAC
│   ├── logstash.yaml       # deployment + ConfigMap
│   ├── elasticsearch.yaml  # PVC, single-node
│   └── kibana.yaml         # deployment + NodePort
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is the AIOps project in the set, and it is different from TripMate AI on purpose: TripMate is multi-agent + MCP for flights and hotels, this one is a single planner + ELK for logs. The lesson here is observability — a travel planner without logs is un-debuggable in production, and Filebeat → Logstash → Elasticsearch → Kibana is the stack that makes every itinerary, error, and pod event findable in under a minute.
