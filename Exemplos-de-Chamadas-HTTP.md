As requisições abaixo assumem que a API está rodando em `http://localhost:4000`.

## Autenticação
### Obter tokens (Basic Auth)
```bash
curl -u mlet:mlet \
  http://localhost:4000/api/v1/auth/login
```
**Resposta**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Renovar accessToken
```bash
curl -H "Authorization: Bearer <refreshToken>" \
  http://localhost:4000/api/v1/auth/refresh
```
**Resposta**
```json
{
  "accessToken": "<novo token>",
  "refreshToken": "<mesmo refreshToken enviado>"
}
```

## Rotas Públicas
### Health-check
```bash
curl http://localhost:4000/api/v1/health | jq
```
**Resposta resumida**
```json
{
  "status": "ok",
  "mode": "csv",
  "checks": {
    "csv": {
      "ok": true,
      "path": "src/data/raw/all_books_with_images.csv",
      "count": 1000
    },
    "database": {
      "skipped": true
    }
  }
}
```

### Listar livros
```bash
curl http://localhost:4000/api/v1/books | jq '.[0:2]'
```
**Resposta truncada**
```json
[
  {
    "id": "7f3c4a1b",
    "title": "It's Only the Himalayas",
    "price": 45.17,
    "rating": 2,
    "category": "Travel",
    "image": "https://books.toscrape.com/media/cache/...jpg",
    "product_page": "https://books.toscrape.com/catalogue/its-only-the-himalayas_981/index.html",
    "availability": 1,
    "stock": 19
  },
  {
    "id": "4b91a0c2",
    "title": "Tipping the Velvet",
    "price": 53.74,
    "rating": 1,
    "category": "Historical Fiction",
    "image": "https://books.toscrape.com/media/cache/...jpg",
    "product_page": "https://books.toscrape.com/catalogue/tipping-the-velvet_999/index.html",
    "availability": 1,
    "stock": 20
  }
]
```

### Buscar por título
```bash
curl "http://localhost:4000/api/v1/books/search?title=himalayas" | jq '.[] | {id, title}'
```

## Rotas Privadas (JWT obrigatório)
Para os exemplos a seguir, exporte primeiro o accessToken:
```bash
export TOKEN="<accessToken retornado pelo login>"
```
No PowerShell use: `$Env:TOKEN = "<token>"`.

### Estatísticas gerais
```bash
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:4000/api/v1/stats/overview | jq
```
**Resposta**
```json
{
  "total_books": 1000,
  "average_price": 35.74,
  "rating_distribution": [
    { "rating": 1, "count": 160 },
    { "rating": 2, "count": 200 },
    { "rating": 3, "count": 250 },
    { "rating": 4, "count": 230 },
    { "rating": 5, "count": 160 }
  ]
}
```

### Top livros por rating
```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:4000/api/v1/books/top-rated?limit=5" | jq '.items'
```
**Resposta**
```json
[
  {
    "id": "a1b2c3d4",
    "title": "The Requiem Red",
    "rating": 5.0,
    "price": 22.65,
    "category": "Horror",
    "product_page": "https://books.toscrape.com/catalogue/the-requiem-red_995/index.html"
  },
  {
    "id": "e5f6g7h8",
    "title": "A Light in the Attic",
    "rating": 5.0,
    "price": 51.77,
    "category": "Poetry",
    "product_page": "https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html"
  }
]
```

### Faixa de preço
```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:4000/api/v1/books/price-range?min=10&max=15" | jq '.count'
```

### Dataset de features (limitar 3 linhas)
```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:4000/api/v1/ml/features?limit=3" | jq
```
**Resposta**
```json
{
  "items": [
    {
      "id": "7f3c4a1b",
      "price": 45.17,
      "rating": 2.0,
      "category": "Travel",
      "stock": 19,
      "feature_popularity": 0.62
    },
    { "id": "4b91a0c2", "price": 53.74, "rating": 1.0, "feature_popularity": 0.41 },
    { "id": "f9031ad7", "price": 12.99, "rating": 4.0, "feature_popularity": 0.88 }
  ],
  "returned": 3,
  "total": 1000,
  "limit": 3
}
```
*(Campos específicos de features podem variar conforme a pipeline gerar novas colunas.)*

### Split treino/teste
```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:4000/api/v1/ml/training-data?ratio=0.8&limit=2&seed=42" | jq '.metadata, .train_returned, .test_returned'
```

### Validação de predições
```bash
curl -X GET -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data '[{"title":"Sample","price":19.9,"rating":4.2,"category":"Fiction","availability":"in stock","stock":12}]' \
  http://localhost:4000/api/v1/ml/predictions | jq
```
**Resposta**
```json
{
  "message": "Predictions validated successfully",
  "items_received": 1
}
```

> Observação: embora o verbo seja `GET`, o FastAPI aceita corpo na requisição. Alguns clientes HTTP podem bloquear esse padrão; nesses casos, utilize bibliotecas que permitam envio de payload em GET ou considere alterar o verbo para `POST` em integrações próprias.

### Disparar pipeline de processamento
```bash
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  http://localhost:4000/api/v1/data-process | jq
```
**Possíveis respostas**
- `202 Accepted`: `{ "message": "Data processing started in background" }`
- `409 Conflict`: `{ "detail": "Data processing is already running" }`

### Executar scraping e monitorar status
```bash
curl -X PUT -H "Authorization: Bearer $TOKEN" \
  http://localhost:4000/api/v1/scraping/trigger

curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:4000/api/v1/scraping/status | jq
```
