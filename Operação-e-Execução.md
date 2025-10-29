## Iniciando a API (sem Docker)
1. Certifique-se de que o ambiente virtual está ativo e dependências instaladas.
2. Exporte as variáveis mínimas (`JWT_SECRET`, `USE_DATABASE`).
3. Utilize o script específico do seu sistema operacional:
   - **Linux/macOS**
     ```bash
     ./devops/start_local.sh
     ```
   - **Windows (PowerShell)**
     ```powershell
     .\devops\start_local.ps1
     ```
4. O servidor inicia em `http://0.0.0.0:4000`, com reload automático habilitado (`--reload`).
5. A documentação interativa fica disponível em `http://localhost:4000/docs`.

Os scripts `start_local` limpam variáveis antigas antes de definir novos valores, garantindo que o ambiente use a configuração esperada.

## Executando com Docker Compose
1. Crie o `.env` com variáveis compatíveis com Docker (incluindo credenciais de banco):
   ```ini
   JWT_SECRET=secret_here
   USE_DATABASE=False
   DB_HOST=postgres
   DB_USER=admin
   DB_PASSWORD=admin
   ```
2. Suba os serviços:
   ```bash
   docker compose up --build
   ```
3. Serviços expostos:
   - API: `http://localhost:4000`
   - PostgreSQL: `localhost:5432`
   - pgAdmin4: `http://localhost:5050` (login `admin@admin.com` / senha `admin`).
4. Para carregar schema e seed automaticamente, monte `init/` no container do banco ou execute manualmente via `docker exec`.

## Testes Automatizados
Execute na raiz do projeto (ambiente virtual ativo):
```bash
pytest
```
- `tests/unit_tests/` cobre pipelines, estatísticas e rotas críticas.
- `tests/smoke_tests/` pode ser usado após deploy para validar disponibilidade básica.

## Atualizando o Dataset
1. **Scrapper**: dispare `PUT /api/v1/scrapper` (JWT necessário) ou execute diretamente:
   ```bash
   python -c "from src.scripts.scrapper_lib import trigger_scrap; trigger_scrap()"
   ```
2. **Pipeline de processamento**: execute `PUT /api/v1/data-process` ou rode o script:
   ```bash
   python -m src.scripts.data_processing_pipeline
   ```
3. Os artefatos serão escritos em `src/data/raw/`, `src/data/processed/` e `src/data/features/`.
4. As rotas invalidam caches automaticamente quando detectam novos `mtime` nos arquivos.

## Variáveis e Segredos
- Não commitar o `.env`. Use ferramentas como `direnv`, `dotenv` ou secrets do GitHub Actions.
- Em ambientes produtivos, defina `JWT_SECRET` com um valor forte e rotacione periodicamente.
- Para ativar observabilidade via OpenTelemetry, exporte as variáveis `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME`, etc., antes de iniciar a API.

## Check-list pós-deploy
- `GET /api/v1/health` deve retornar `status: ok` (com banco validado, se habilitado).
- `GET /api/v1/version` deve exibir o hash da versão implantada.
- `GET /api/v1/books` deve retornar dados (garanta que o CSV processado esteja disponível).
- Realize login com credenciais seed ou com usuários provisionados no banco.
- Execute smoke tests (`tests/smoke_tests/`) contra o ambiente para garantir regressão zero.