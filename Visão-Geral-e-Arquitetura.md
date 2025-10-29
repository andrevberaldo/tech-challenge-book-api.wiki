# Visão Geral e Arquitetura

## Objetivo do Projeto
A Tech Challenge Book API expõe um catálogo de livros obtido via web scraping do site `books.toscrape.com`, oferecendo tanto rotas públicas de consulta quanto rotas privadas para operações de dados, estatísticas e preparação de insumos de Machine Learning. A API serve como referência de boas práticas de engenharia de dados e backend adotadas no desafio proposto.

## Stack Principal
- **FastAPI** para servir a API REST e a documentação automática (Swagger/Redoc).
- **Polars** para processamento tabular de alto desempenho (limpeza, agregações e preparação de features).
- **Requests + BeautifulSoup** para o scraping resiliente do catálogo.
- **PyJWT** para autenticação e autorização via JWT.
- **PostgreSQL** opcional para persistir usuários e tokens (fallback em memória disponível para desenvolvimento).
- **Docker Compose** para orquestrar API, banco e pgAdmin quando necessário.

## Camadas e Organização de Pastas
```
tech-challenge-book-api/
├─ src/app.py                  # Configura FastAPI e registra os routers
├─ src/routes/                 # Endpoints públicos e privados
│  ├─ public/                  # Saúde, home e consultas de livros
│  └─ private/                 # Autenticação, insights, ML, pipelines e scrapper
├─ src/domain/                 # Regras de negócio (serviços e repositórios)
│  ├─ auth/                    # JWT e persistência de tokens
│  └─ user/                    # Usuários, perfis e repositórios
├─ src/scripts/                # Pipelines de dados, scrapper e utilitários de ML
├─ src/data/                   # Camadas de dados (raw, processed, features)
├─ init/                       # DDL e seeds para PostgreSQL
└─ devops/                     # Scripts de boot local (Windows/Linux)
```

- **Camada de rotas** (`src/routes`): orquestra entradas HTTP e delega para serviços.
- **Camada de domínio** (`src/domain`): concentra regras de negócio, padrões de repositório e validações.
- **Camada de dados/scripts** (`src/scripts`): pipelines reexecutáveis para limpeza (`data_cleaning.py`), feature engineering (`feature_engineering.py`), estatísticas (`book_statistics.py`) e consumo de datasets de ML (`ml_data.py`).
- **Infraestrutura** (`devops`, `init`, `docker-compose.yml`): facilita execução local, provisionamento de banco e automação.

## Fluxo de Dados
```
 Scrapper (src/scripts/scrapper_lib.py)
             ↓ gera CSV bruto
     src/data/raw/all_books_with_images.csv
             ↓ limpeza + validação (data_processing_pipeline)
     src/data/processed/books_processed.csv
             ↓ feature engineering (feature_engineering.py)
     src/data/features/books_features.csv
             ↓ consumo pela API (rotas Books/Insights/ML)
```

- O scrapper pode ser disparado via endpoint privado (`PUT /api/v1/scrapper`) ou script direto.
- A pipeline (`PUT /api/v1/data-process`) limpa, valida e gera artefatos padronizados, invalidando caches utilizados pelas rotas.
- Rotas de insights e ML trabalham sempre com os datasets processados/featureizados.

## Autenticação e Autorização
1. **Login básico** (`GET /api/v1/auth/login`): exige cabeçalho `Authorization: Basic`, gera `accessToken` (curto prazo) e `refreshToken`.
2. **Renovação** (`GET /api/v1/auth/refresh`): recebe `Authorization: Bearer <refreshToken>` e devolve um novo access token.
3. **Proteção de rotas privadas**: `Depends(JWTUtils.validate_token)` valida o JWT no cabeçalho `Authorization: Bearer <accessToken>`.
4. **Repositórios pluggables**: quando `USE_DATABASE=True`, tokens e usuários são lidos/grava dos no PostgreSQL (`DBAuthRepository`, `DBUserRepository`). Com `USE_DATABASE=False`, a aplicação usa repositórios in-memory para rápido desenvolvimento.

## Persistência e Configuração
- **PostgreSQL** (opcional): scripts em `init/` criam tabelas `users` e `jwt_tokens` e populam credenciais padrão.
- **Arquivos CSV**: armazenados dentro de `src/data`, podem ser substituídos via variáveis `BOOKS_CSV_PATH`, `BOOKS_PROCESSED_PATH` e `BOOKS_SCRAPER_OUTPUT`.
- **Cache**: leituras de datasets usam `functools.lru_cache`; caches são invalidados automaticamente ao detectar alterações de arquivo (ex.: `books.py`).

## Observabilidade
Dependências de OpenTelemetry já estão incluídas (`opentelemetry-instrumentation-fastapi`, etc.). Ao definir variáveis como `OTEL_EXPORTER_OTLP_ENDPOINT`, a aplicação pode ser instrumentada sem alterações estruturais, permitindo coleta de traces e métricas em ambientes observáveis.

## Testes
- **Smoke tests** (`tests/smoke_tests/`): verificam a disponibilidade das rotas principais.
- **Unit tests** (`tests/unit_tests/`): cobrem pipelines, estatísticas e rotas. Utilizam Polars e fixtures para validar comportamento.
- Execução recomendada: `pytest` na raiz do projeto (requer ambiente virtual configurado).
