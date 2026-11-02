# Rodar localmente

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

## Pré-requisitos

| Item | Observação |
|---|---|
| **.NET 10 SDK** | Todos os projetos usam `net10.0`. |
| **Docker** | Para o PostgreSQL 16 (e para os testes de integração). |
| **Workload `maui-android`** | `dotnet workload install maui-android`. O projeto do aplicativo está na solução, então o workload é necessário **até para `dotnet restore` e `dotnet build` da solução inteira**. O CI usa `--version 10.0.402`. |
| `dotnet-ef` | Só se você for aplicar migrations à mão. |

## Passo a passo (site e API)

```bash
git clone https://github.com/RondineleG/Monburan.git
cd Monburan
git switch dev

# 1. Configuração do Compose: copie o modelo e preencha a chave do JWT
cp .env.example .env
openssl rand -base64 48        # cole o resultado em JWT_SIGNING_KEY, dentro do .env
# O banco do compose chama "monburan"; o appsettings.Development.json usa "monburan_dev".
# Para alinhar, defina também DB_NAME=monburan_dev no .env.

# 2. Banco de dados
docker compose up -d postgres

# 3. Aplicação (cria o esquema no boot; em Development o seed também roda)
APPLY_MIGRATIONS=true dotnet run --project src/Monburan.Web
```

No PowerShell: `$env:APPLY_MIGRATIONS = "true"; dotnet run --project src/Monburan.Web`.

> **Atenção, o `JWT_SIGNING_KEY` é obrigatório no `.env`.** Ele vem vazio no `.env.example` e o `docker-compose.yml` o exige (`${JWT_SIGNING_KEY:?}`). O Docker Compose valida o arquivo inteiro, então **até `docker compose up -d postgres` falha** com *"required variable JWT_SIGNING_KEY is missing a value"* se você não o preencher. O `.env` é lido pelo Compose, **não pelo `dotnet run`**: em Development o `dotnet run` usa a chave de desenvolvimento do `appsettings.Development.json`. Em produção a aplicação recusa subir sem a chave (mínimo de 32 bytes).

### Endereços

| O quê | Endereço |
|---|---|
| Site e API (perfil `http` do `dotnet run`) | <http://localhost:5095> |
| Perfil `https` | <https://localhost:7222> |
| Swagger (só em Development) | <http://localhost:5095/swagger> |
| Saúde, sem consultar o banco | `/health` e `/health/live` |
| Saúde, consultando o banco | `/health/ready` |

### O que o `Development` faz sozinho

- **Seed de desenvolvimento:** dados iniciais (vagas, planos, usuários) e os provedores de IA conhecidos.
- **Migrations:** só rodam com `APPLY_MIGRATIONS=true` (faz `MigrateAsync()` no boot). Sem isso o banco fica sem esquema.
- **Massa de demonstração:** com `Seed:DemoData=true` e `Seed:DemoPassword` (12 empresas, 40 candidatos, 61 vagas, 120 candidaturas). Roda em qualquer ambiente **menos Production**. As contas ficam no domínio `demo.monburan.com.br`, que não recebe e-mail.
- **Primeiro administrador:** vem de `Admin:Emails` (o e-mail precisa estar confirmado). No `dotnet run`, use `Admin__Emails`; `ADMIN_EMAILS` é o nome encaminhado pelo Compose.
- **Planos pagos (PR #107):** a contratação é habilitada em Development para demonstração e testes; fora dele, é recusada por padrão.

## Com Docker

O script `docker-build.sh` (ou `docker-build.ps1`) embrulha o Compose:

| Comando | O que faz |
|---|---|
| `./docker-build.sh dev` | Sobe o banco e o app em `Development` (porta 8080). |
| `./docker-build.sh prod` | Sobe a configuração de produção local, em `127.0.0.1:8080`. |
| `./docker-build.sh stop` | Para tudo. |
| `./docker-build.sh logs [dev]` | Mostra os logs. |
| `./docker-build.sh db` | Sobe só o banco. |
| `./docker-build.sh clean` | Limpa contêineres e volumes. |

> **Limitações conhecidas:** o script usa `docker-compose` (v1), e os arquivos `docker-compose.yml` e `docker-compose.dev.yml` **não definem `APPLY_MIGRATIONS`**. Sem essa variável o app sobe sem esquema de banco. O compose de produção da VPS (`infra/vps`) já define. O `.env.example` lista `ADMIN_EMAILS`, `REQUIRE_ADMIN_2FA` e `ALLOWED_HOSTS` como opcionais comentadas; copiar o arquivo não as habilita.

## Aplicativo Android

```bash
# 1. API de pé em http://127.0.0.1:5095 (passos acima)
# 2. Emulador ou aparelho (depuração USB), expondo a porta da API para dentro dele
adb reverse tcp:5095 tcp:5095

# 3. Compilar e executar
dotnet build src/Monburan.Mobile -f net10.0-android -c Debug -t:Run

# ou gerar um APK Debug autocontido
dotnet build src/Monburan.Mobile -f net10.0-android -c Debug -p:EmbedAssembliesIntoApk=true
```

Em **Debug** o app fala com `http://127.0.0.1:5095/`; em **Release** fala com `https://monburan.com.br/`. O tráfego sem TLS só é liberado em Debug. Mais detalhes em [Aplicativo Android](Aplicativo-Android).

## Testes

```bash
dotnet test tests/Monburan.UnitTests
dotnet test tests/Monburan.ApiTests
dotnet test tests/Monburan.IntegrationTests     # precisa de Docker
```

No PR #107, as verificações rápidas abaixo dispensam MAUI, navegador, emulador e servidor:

```bash
dotnet run --project tests/ux-mobile-preview/ux-mobile-preview.csproj --configuration Release -- --verify-external-applications
bash .github/scripts/tests/wait-for-server-deploy.sh
```

Os testes E2E e os testes de tela do app exigem ambiente próprio. Veja [Testes](Testes).

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| `required variable JWT_SIGNING_KEY is missing a value` | `.env` sem a chave. Gere com `openssl rand -base64 48`. |
| O app sobe e as telas dão erro de banco | Faltou `APPLY_MIGRATIONS=true`. |
| `dotnet restore` falha pedindo o workload | `dotnet workload install maui-android`. |
| O aplicativo mostra "Sem conexão com o servidor" | A API não está no ar, ou faltou o `adb reverse tcp:5095 tcp:5095`. |
