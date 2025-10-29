Base URL padrão em desenvolvimento: `http://localhost:4000`

## Resumo por Categoria
| Rota | Método | Descrição | Autenticação |
|------|--------|-----------|--------------|
| `/` | GET | Landing page com integrantes e link da doc. | Pública |
| `/api/v1/health` | GET | Health-check de CSV e, se configurado, PostgreSQL. | Pública |
| `/api/v1/version` | GET | Exibe versão (hash) publicada. | Pública |
| `/api/v1/books` | GET | Lista completa do catálogo processado. | Pública |
| `/api/v1/books/search` | GET | Busca por título e/ou categoria. | Pública |
| `/api/v1/books/{id}` | GET | Detalhes de um livro por ID. | Pública |
| `/api/v1/categories` | GET | Lista de categorias distintas. | Pública |
| `/api/v1/auth/login` | GET | Emite accessToken + refreshToken (Basic Auth). | Basic (usuário/senha) |
| `/api/v1/auth/refresh` | GET | Renova accessToken a partir do refreshToken. | Bearer (refresh) |
| `/api/v1/data-process` | PUT | Executa pipeline de limpeza + features em background. | Bearer (access) |
| `/api/v1/scrapper` | PUT | Dispara scrapper de livros em background. | Bearer (access) |
| `/api/v1/scrapper/status` | GET | Consulta status/resultado do scrapper. | Bearer (access) |
| `/api/v1/stats/overview` | GET | Estatísticas gerais do catálogo. | Bearer (access) |
| `/api/v1/stats/categories` | GET | Métricas agregadas por categoria. | Bearer (access) |
| `/api/v1/books/top-rated` | GET | Top livros por rating e preço. | Bearer (access) |
| `/api/v1/books/price-range` | GET | Filtra livros por faixa de preço. | Bearer (access) |
| `/api/v1/ml/features` | GET | Dataset de features pronto para ML. | Bearer (access) |
| `/api/v1/ml/training-data` | GET | Split treino/teste parametrizável. | Bearer (access) |
| `/api/v1/ml/predictions` | GET | Valida payload de predições. | Bearer (access) |
| `/api/v1/diagrams/*` | GET | Retorna HTML com artefatos arquiteturais. | Bearer (access) |

> **Atenção**: todas as rotas privadas utilizam `Depends(JWTUtils.validate_token)`; envie `Authorization: Bearer <accessToken>` emitido pelo endpoint de login.

## Endpoints Públicos
### `GET /`
Retorna o arquivo `templates/home.html` contendo a landing page com os integrantes e link para Swagger (`/docs`).

### `GET /api/v1/health`
Retorna o status da API e da infraestrutura:
- `status`: `ok` quando todas as verificações passam; `degraded` caso CSV ou banco apresentem erro.
- `mode`: indica se a API está operando em modo `csv` ou `database` (com base em `USE_DATABASE`).
- `checks.csv`: informações sobre o dataset bruto (`BOOKS_CSV_PATH`).
- `checks.database`: resultado do teste PostgreSQL (apenas se `DB_HOST` estiver definido).

### `GET /api/v1/version`
Retorna `{ "version": "<GIT_HASH>" }`. Útil para smoke tests e monitoramento.

### `GET /api/v1/books`
Retorna um array com os livros presentes em `books_processed.csv`. Campos garantidos:
`id`, `title`, `price`, `rating`, `category`, `image`, `product_page`, `availability`, `stock`.

### `GET /api/v1/books/search`
Parâmetros de query opcionais (pelo menos um deve ser enviado):
- `title`: filtro case-insensitive por título.
- `category`: filtro case-insensitive por categoria.

Retorna `422` se nenhum parâmetro for informado.

### `GET /api/v1/books/{book_id}`
Busca por ID (string). Retorna `404` quando não encontrado.

### `GET /api/v1/categories`
Devolve lista ordenada alfabeticamente das categorias únicas do dataset processado.

## Autenticação
### `GET /api/v1/auth/login`
- **Cabeçalho**: `Authorization: Basic base64(username:password)`.
- **Resposta**:
  ```json
  {
    "accessToken": "<jwt curto>",
    "refreshToken": "<jwt longo>"
  }
  ```
- Credenciais padrão: vide seed SQL (`mlet:mlet`, `user:user`, etc.).

### `GET /api/v1/auth/refresh`
- **Cabeçalho**: `Authorization: Bearer <refreshToken>`.
- Renova o accessToken mantendo o refresh inalterado.
- Erros comuns: `401` se refresh token não existir ou estiver expirado/invalidado.

## Pipelines e Scrapper (privados)
### `PUT /api/v1/data-process`
Dispara `run_pipeline` em background e retorna imediatamente:
- `202 Accepted` com `{ "message": "Data processing started in background" }`.
- `409 Conflict` caso já exista execução em andamento.

### `PUT /api/v1/scrapper`
Aciona o scrapper assíncrono que varre o site `books.toscrape.com` e gera o CSV bruto.
- `202 Accepted` em caso de disparo bem-sucedido.
- `409 Conflict` se já estiver rodando.

### `GET /api/v1/scrapper/status`
Retorna:
```json
{
  "is_running": false,
  "last_result": {
    "status": "success",
    "message": "Scrapping completed successfully"
  }
}
```
`last_result` contém detalhes de sucesso ou erro da última execução.

## Insights (privados)
### `GET /api/v1/stats/overview`
Resumo do catálogo: total de livros, preço médio e distribuição de ratings.

### `GET /api/v1/stats/categories`
Retorna um objeto com lista de categorias (`categories`) e a contagem total (`total_categories`). Cada item inclui preço médio, mínimo e máximo.

### `GET /api/v1/books/top-rated`
Parâmetro opcional:
- `limit` (1-100, padrão 10).
Retorna livros ordenados por rating (desc) e preço (desc).

### `GET /api/v1/books/price-range`
Parâmetros obrigatórios:
- `min` (`min_price` no código) e `max` (`max_price`): números positivos.
Retorna livros dentro da faixa informada. Validações garantem `min <= max`.

## ML-Ready (privados)
Prefixo `/api/v1/ml`.

### `GET /api/v1/ml/features`
Parâmetro opcional `limit` (>=1). Retorna metadados (`total`, `returned`) e a lista de dicionários com features para modelos.

### `GET /api/v1/ml/training-data`
Parâmetros:
- `ratio` (0-1, padrão 0.7) define tamanho do treino.
- `limit` (opcional) limita quantidade de linhas em `train_data` e `test_data`.
- `seed` (opcional) garante reprodutibilidade na amostragem.

Resposta inclui `metadata` com contagens e o split em listas de registros.

### `GET /api/v1/ml/predictions`
Espera um corpo JSON com lista de itens seguindo o schema `PredictionItem`:
```json
[
  {
    "title": "string",
    "price": 0,
    "rating": 0,
    "category": "string",
    "availability": "string",
    "stock": 0
  }
]
```
Retorna apenas uma confirmação (`message` e `items_received`). Ideal para validar payload antes da integração com modelos.
> Nota: o endpoint usa verbo `GET` com corpo JSON (compatível com FastAPI). Certifique-se de que o cliente HTTP adotado suporte esse padrão ou adapte o verbo a `POST` em integrações internas.

## Diagramas (privados)
Prefixo `/api/v1/diagrams`.

| Caminho | Descrição |
|---------|-----------|
| `/auth_flow` | Estratégia de autenticação (HTML). |
| `/cicd` | Pipeline de CI/CD. |
| `/observability` | Estratégia de observabilidade. |
| `/scaling_strategy` | Estratégia de escala horizontal/vertical. |
| `/scrapping_process` | Detalhamento do fluxo de scraping. |

Todos retornam arquivos HTML armazenados em `src/docs/`.