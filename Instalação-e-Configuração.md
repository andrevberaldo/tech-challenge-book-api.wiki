## Pré-requisitos
- Python 3.11+ instalado (testado localmente com 3.11).
- `pip` atualizado (`python -m pip install --upgrade pip`).
- (Opcional) Docker e Docker Compose para subir a stack completa.
- (Opcional) PostgreSQL 14+ se desejar persistir usuários e tokens fora da memória.

## Passo a passo (ambiente local)
1. **Crie e ative um ambiente virtual**
   ```bash
   python -m venv .venv
   # Linux/macOS
   source .venv/bin/activate
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   ```
2. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```
3. **Crie o arquivo `.env` na raiz do projeto** com os valores mínimos:
   ```ini
   JWT_SECRET=secret_here
   USE_DATABASE=False
   ```
4. **Inicie a API** (detalhes na página [Operação e Execução](05-operacao.md)).

## Variáveis de ambiente
| Nome | Obrigatório | Padrão | Descrição |
|------|-------------|--------|-----------|
| `JWT_SECRET` | Sim | — | Chave usada para assinar e validar os tokens JWT. |
| `USE_DATABASE` | Não | `False` | Quando `True`, usa PostgreSQL para usuários/tokens. |
| `BOOKS_CSV_PATH` | Não | `src/data/raw/all_books_with_images.csv` | CSV bruto consumido pelo health-check. |
| `BOOKS_PROCESSED_PATH` | Não | `src/data/processed/books_processed.csv` | CSV usado pelas rotas públicas (`/books`). |
| `BOOK_SCRAPER_OUTPUT` | Não | `src/data/raw/` | Diretório de saída do scrapper. |
| `GIT_HASH` | Não | `unknown-version` | Hash/versão exibido em `/api/v1/version`. |
| `DB_HOST` | Quando `USE_DATABASE=True` | — | Host do PostgreSQL. |
| `DB_PORT` | Não | `5432` | Porta do PostgreSQL. |
| `DB_USER` | Quando `USE_DATABASE=True` | — | Usuário com acesso às tabelas `users` e `jwt_tokens`. |
| `DB_PASSWORD` | Quando `USE_DATABASE=True` | — | Senha do usuário de banco. |
| `DB_NAME` | Não | `book-api` | Nome do banco de dados. |
| `DB_SSLMODE` | Não | `prefer` | Modo SSL para psycopg3 (health-check). |
| `DB_CONNECT_TIMEOUT` | Não | `3` | Timeout em segundos para conexão via psycopg3. |
| `DB_TCP_TIMEOUT` | Não | `2.5` | Timeout em segundos para teste TCP alternativo. |

> Outros parâmetros de OpenTelemetry (`OTEL_EXPORTER_OTLP_ENDPOINT`, etc.) podem ser adicionados caso deseje instrumentar a aplicação.

## Configuração do PostgreSQL (opcional)
1. Crie o banco de dados definido em `DB_NAME`.
2. Execute os scripts SQL de `init/` para montar o schema e dados iniciais:
   ```sql
   \i init/01-schema.sql
   \i init/02-seed.sql
   ```
3. Ajuste as variáveis de ambiente para refletir host, porta, usuário e senha.
4. Configure o `.env` com `USE_DATABASE=True` para trocar os repositórios em memória pelos repositórios reais (`DBUserRepository`, `DBAuthRepository`).

Credenciais geradas pelo seed:
- `mlet:mlet` (admin)
- `user:user` (customer)
- `ds:ds` (ds)
- `smoke:smoke` (test)

## Dados de exemplo
O repositório já inclui arquivos prontos em `src/data/`:
- `raw/all_books_with_images.csv`
- `processed/books_processed.csv`
- `features/books_features.csv`

Sempre que o scrapper ou a pipeline rodarem, estes arquivos são atualizados e as rotas passam a servir os novos dados automaticamente (graças ao cache baseado no `mtime`).
