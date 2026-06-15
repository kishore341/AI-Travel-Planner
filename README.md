# ✈️ AI Travel Itinerary Planner — LLMOps Project

A production-ready **AI-powered Travel Itinerary Generator** built with LangChain and Groq's LLaMA model. Users enter a city and their interests to instantly receive a personalized day trip itinerary. Deployed on Google Cloud via Docker and Kubernetes (Minikube), with full log observability powered by the **ELK Stack** (Elasticsearch + Logstash + Kibana + Filebeat).

---

## 📸 Screenshots

| App UI — Goa Trip | App UI — Delhi Trip |
|---|---|
| Enter city + interests → get a structured itinerary | Multi-interest planning (Red Fort, Qutub Minar) |

---

## 🧠 How It Works

1. **User Input** — City name and interests entered via Streamlit UI.
2. **LangChain Chain** — A `ChatPromptTemplate` formats the input and invokes Groq's `llama-3.3-70b-versatile` model to generate a bulleted day trip itinerary.
3. **TravelPlanner Class** — Manages state (city, interests, message history) and wraps the chain with logging and exception handling.
4. **Log Shipping** — Filebeat (DaemonSet) collects container logs from `/var/log/containers/`, ships them to Logstash, which indexes them into Elasticsearch. Kibana provides a real-time log discovery UI.

---

## 🗂️ Project Structure

```
├── app.py                          # Streamlit app entry point
├── Dockerfile                      # Container build instructions (port 8501)
├── k8s-deployment.yaml             # Kubernetes Deployment + LoadBalancer Service
├── setup.py                        # Package setup
├── requirements.txt
├── elasticsearch.yaml              # Elasticsearch Deployment + PVC + Service
├── logstash.yaml                   # Logstash Deployment + ConfigMap + Service
├── kibana.yaml                     # Kibana Deployment + NodePort Service
├── filebeat.yaml                   # Filebeat DaemonSet + RBAC + ConfigMap
└── src/
    ├── chains/
    │   └── itinerary_chain.py      # LangChain prompt + Groq LLM chain
    ├── config/
    │   └── config.py               # Env-based config (GROQ_API_KEY)
    ├── core/
    │   └── planner.py              # TravelPlanner class (state + orchestration)
    └── utils/
        ├── logger.py               # Daily rotating file logger
        └── custom_exception.py     # Structured exception handler
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **LLM** | Groq — `llama-3.3-70b-versatile` |
| **LLM Framework** | LangChain (`ChatPromptTemplate`, `ChatGroq`) |
| **Frontend** | Streamlit |
| **Containerization** | Docker (`python:3.10-slim`) |
| **Orchestration** | Kubernetes via Minikube |
| **Cloud** | Google Cloud VM (Ubuntu 24.04 LTS, E2 Standard, 16GB RAM) |
| **Log Collection** | Filebeat (DaemonSet) |
| **Log Processing** | Logstash |
| **Log Storage** | Elasticsearch 7.17 (with PersistentVolumeClaim) |
| **Log Visualization** | Kibana 7.17 |

---

## ⚙️ Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Create and Activate Virtual Environment
```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -e .
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:
```env
GROQ_API_KEY=your_groq_api_key
```

### 5. Run the App
```bash
streamlit run app.py
```
Open `http://localhost:8501` in your browser.

---

## 🐳 Docker

### Build
```bash
docker build -t streamlit-app:latest .
```

### Run
```bash
docker run -p 8501:8501 --env-file .env streamlit-app:latest
```

---

## ☸️ Kubernetes Deployment (Minikube on GCP VM)

### Prerequisites
- Docker installed and running
- Minikube installed and started (`minikube start`)
- `kubectl` installed

### Steps

```bash
# Point Docker to Minikube's internal registry
eval $(minikube docker-env)

# Build the image inside Minikube
docker build -t streamlit-app:latest .

# Create Kubernetes secrets
kubectl create secret generic llmops-secrets \
  --from-literal=GROQ_API_KEY="your_groq_api_key"

# Apply the deployment
kubectl apply -f k8s-deployment.yaml

# Verify pods
kubectl get pods

# Forward the service port
kubectl port-forward svc/streamlit-service 8501:80 --address 0.0.0.0
```

Access the app at `http://<VM-External-IP>:8501`.

---

## 📊 Log Observability — ELK Stack

The project uses the full ELK stack deployed inside Kubernetes for centralized log management.

### Architecture

```
App Container Logs
       ↓
  Filebeat (DaemonSet)     ← collects from /var/log/containers/
       ↓
   Logstash :5044          ← processes and routes logs
       ↓
 Elasticsearch :9200       ← stores logs (index: filebeat-YYYY.MM.dd)
       ↓
   Kibana :5601            ← visualize and search logs
```

### Deploy ELK Stack

```bash
# Create logging namespace
kubectl create namespace logging

# Deploy Elasticsearch (with PersistentVolumeClaim for data)
kubectl apply -f elasticsearch.yaml

# Deploy Logstash (with ConfigMap for pipeline config)
kubectl apply -f logstash.yaml

# Deploy Kibana
kubectl apply -f kibana.yaml

# Deploy Filebeat (DaemonSet with RBAC)
kubectl apply -f filebeat.yaml

# Access Kibana
kubectl port-forward --address 0.0.0.0 svc/kibana -n logging 5601:5601
```

Open `http://<VM-External-IP>:5601` → Go to **Discover** → Select `filebeat-*` index pattern to view live logs.

### What Gets Logged
- Every `TravelPlanner` action: city set, interests set, itinerary generated
- Errors with file name and line number via `CustomException`
- Kubernetes pod metadata automatically added by Filebeat (`add_kubernetes_metadata`)
- GCP cloud metadata (project ID, instance name, zone) via `add_cloud_metadata`

---

## 🔑 Environment Variables Reference

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Groq API key for LLaMA inference |

---

## 📌 Key Features

- ✅ LangChain prompt chain with Groq LLaMA 3.3 70B
- ✅ Clean Streamlit UI with form-based input
- ✅ TravelPlanner class managing message history (HumanMessage + AIMessage)
- ✅ Kubernetes-native deployment with secret management
- ✅ Full ELK stack for log collection, processing, storage, and visualization
- ✅ Filebeat DaemonSet with Kubernetes + Cloud metadata enrichment
- ✅ Persistent storage for Elasticsearch via PersistentVolumeClaim
- ✅ Custom logger (daily rotating logs) and structured exception handler
