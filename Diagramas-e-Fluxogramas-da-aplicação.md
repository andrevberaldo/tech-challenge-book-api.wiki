# Arquitetura Atual
<img width="641" height="431" alt="arquiterua_atual" src="https://github.com/user-attachments/assets/c797dd82-7297-478f-8f01-21ccc6c8073b" />

# Arquitetura para Escalabilidade Futura

```mermaid
graph LR
    subgraph Edge[Camada de Borda]
        CDN[CDN]
        LB[Load Balancer]
    end

    subgraph Compute[Plano de Execução]
        subgraph Cluster[Kubernetes / ECS]
            API1[API Pod/Task 1]
            API2[API Pod/Task 2]
            APIHPA[Horizontal Pod Autoscaler]
        end
        SIDE[Sidecar de Observabilidade]
    end

    subgraph Data[Camada de Dados]
        CACHE[(Cache Redis)]
        DB[(PostgreSQL)]
        STORAGE[(Object Storage
S3/GCS - Artefatos CSV)]
        QUEUE[(Fila SQS/EventHub)]
        
    end

    subgraph Tooling[Operações & Observabilidade]
        CI[CI/CD
GitHub Actions]
        MON[Monitoramento
Grafana/Prometheus]
        LOG[Logs Centralizados]
        TRACE[Traces/Metricas]
    end

    CLIENTS[Usuários & Integrações] --> CDN --> LB --> API1
    LB --> API2
    LB --> APIHPA

    API1 --> CACHE
    API1 --> DB
    API1 --> STORAGE
    API1 --> QUEUE
    API2 --> CACHE
    API2 --> DB
    API2 --> STORAGE
    API2 --> QUEUE

    QUEUE --> WORKERS[Lambdas / Jobs Assíncronos]
    WORKERS --> STORAGE
    WORKERS --> DB

    SIDE --> TRACE
    SIDE --> LOG
    MON --> DB
    MON --> STORAGE
    TRACE --> MON


    classDef infra fill:#ffffff,stroke:#8c8c8c,stroke-width:1px;
    classDef compute fill:#f0f5ff,stroke:#2f54eb,stroke-width:1px;
    classDef data fill:#f6ffed,stroke:#389e0d,stroke-width:1px;
    classDef ops fill:#fff7e6,stroke:#fa8c16,stroke-width:1px;

    class CDN,LB infra;
    class API1,API2,APIHPA,SIDE,WORKERS compute;
    class CACHE,DB,STORAGE,QUEUE,REGISTRY data;
    class CI,MON,LOG,TRACE ops;
```

# Fluxograma de Autenticação
<img width="1211" height="384" alt="auth_flow" src="https://github.com/user-attachments/assets/5771b991-b458-48a8-9abf-1c9ec1407c8b" />


# Pipeline: Ingestão → Processamento → API → Consumo

```mermaid
flowchart LR
    subgraph Ingestao[Ingestão]
        SCR[Scraping
PUT /api/v1/scraping/trigger]
        RAW[(CSV Raw
src/data/raw)]
    end

    subgraph Processamento[Processamento]
        PIPE[Pipeline Runner
PUT /api/v1/data-process]
        CLEAN[Limpeza & Validação]
        PROC[(CSV Processado
src/data/processed)]
        FEATENG[Feature Engineering]
        FEAT[(CSV Features
src/data/features)]
    end

    subgraph API[API FastAPI]
        ROUTES_PUBLIC[Rotas Públicas
/books, /categories]
        ROUTES_PRIVATE[Rotas Privadas
/stats, /ml, /diagrams]
        AUTH[Autenticação
/login, /refresh]
    end

    subgraph Consumo[Consumo]
        CLIENTS[Aplicações Externas
Dashboards, Portais]
        DS[Data Scientists
Notebooks/ML]
        OPS[Execuções Automatizadas
CI/CD, Jobs]
    end

    SCR --> RAW
    RAW --> PIPE
    PIPE --> CLEAN --> PROC
    PROC --> FEATENG --> FEAT
    FEAT --> ROUTES_PRIVATE
    PROC --> ROUTES_PUBLIC
    AUTH --> ROUTES_PRIVATE

    ROUTES_PUBLIC --> CLIENTS
    ROUTES_PRIVATE --> DS
    ROUTES_PRIVATE --> OPS

    classDef storage fill:#f0f5ff,stroke:#4c6ef5,stroke-width:1px,color:#1c1f2a;
    classDef service fill:#fff7e6,stroke:#fa8c16,stroke-width:1px,color:#262626;
    classDef endpoint fill:#f6ffed,stroke:#52c41a,stroke-width:1px,color:#10261a;
    class RAW,PROC,FEAT storage;
    class SCR,PIPE,CLEAN,FEATENG service;
    class ROUTES_PUBLIC,ROUTES_PRIVATE,AUTH endpoint;
```

# Cenário de Uso: Cientistas de Dados / ML

```mermaid
sequenceDiagram
    participant DS as Data Scientist
    participant AUTH as /api/v1/auth/login
    participant API as Rotas Privadas
    participant STORAGE as CSV Features
    participant LAB as Notebook/ML Workspace
    participant REG as Model Registry

    DS->>AUTH: Solicita tokens (Basic Auth)
    AUTH-->>DS: accessToken + refreshToken

    DS->>API: GET /api/v1/ml/features?limit=... (Bearer accessToken)
    API-->>STORAGE: Leitura de books_features.csv
    STORAGE-->>API: Dataset polars
    API-->>DS: JSON com features

    DS->>LAB: Carrega dataset em notebook
    LAB->>LAB: Exploração, treino e avaliação

    alt Modelo aprovado
        LAB->>REG: Publica artefato (pickle/onx) + metadados
        REG-->>API: Disponibiliza endpoint de inferência futuro
    else Reprocessamento necessário
        LAB->>API: PUT /api/v1/data-process (regera datasets)
    end
```

# Plano de Integração com Modelos de ML

```mermaid
flowchart TD
    subgraph Dataset
        RAW[(Raw CSV)]
        PROC[(Processed CSV)]
        FEAT[(Features CSV)]
    end

    subgraph TrainingPipeline[Treinamento Automatizado]
        SCHED["Scheduler<br/>(cron ou evento)"]
        PREP[Preparação de Dados]
        TRAIN[Treinar Modelo]
        EVAL[Avaliar Métricas]
        REG["Registrar Modelo<br/>(Model Registry)"]
    end

    subgraph Deployment[Disponibilização]
        CI[CI/CD de ML]
        SERVE["Serviço de Inferência<br/>(REST / gRPC)"]
        SHADOW[Shadow / Canary]
        MON[Monitor de Drift]
    end

    subgraph API[Integração na API]
    ROUTE_PRED["/api/v1/ml/predictions"]
    WEBHOOK["Webhook para Atualização de Modelo / Consulta ativa ao model registry"]
    end

    RAW --> PREP
    PROC --> PREP
    FEAT --> PREP
    SCHED --> PREP
    PREP --> TRAIN --> EVAL
    EVAL -->|aprovado| REG
    EVAL -->|reprovar| PREP
    REG --> CI --> SERVE
    SERVE --> SHADOW --> MON
    SERVE --> ROUTE_PRED
    MON --> WEBHOOK --> CI
    REG --> ROUTE_PRED

    classDef data fill:#f0f5ff,stroke:#1890ff;
    classDef ml fill:#fff7e6,stroke:#fa8c16;
    classDef deploy fill:#f6ffed,stroke:#52c41a;
    classDef api fill:#fff0f6,stroke:#eb2f96;

    class RAW,PROC,FEAT data;
    class PREP,TRAIN,EVAL,REG,SCHED ml;
    class CI,SERVE,SHADOW,MON deploy;
    class ROUTE_PRED,WEBHOOK api;
```




