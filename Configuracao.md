# Configuração

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

A aplicação lê configuração de `appsettings.json`, de variáveis de ambiente e (em produção) de arquivos de ambiente do servidor. **Segredos nunca vão para o repositório.** O documento de referência no código é `docs/CONFIGURACAO.md`.

## Variáveis de ambiente principais

| Variável | Para que serve |
|---|---|
| `JWT_SIGNING_KEY` (`Jwt__SigningKey`) | **Obrigatória.** Chave de assinatura dos tokens, mínimo de 32 bytes. A aplicação falha no boot sem ela. Gerar: `openssl rand -base64 48`. Em produção, diferente da de desenvolvimento. |
| `SUBMITTER_HASH_KEY` (`Submissions__HashKey`) | No PR #107, segredo do HMAC que pseudonimiza quem envia sugestões. Gerar com `openssl rand -base64 48`; sem valor, usa chave aleatória por processo e não mantém a correlação após reinício. |
| `ConnectionStrings__DefaultConnection` | Conexão com o PostgreSQL (execução fora do Docker). |
| `DB_PASSWORD`, `DB_SERVER`, `DB_NAME`, `DB_USER` | Banco usado pelo Docker. |
| `APPLY_MIGRATIONS` | `true` aplica as migrations no boot. Definido no compose de produção da VPS. |
| `ADMIN_EMAILS` (`Admin__Emails`) | Quem vira administrador, separados por vírgula ou ponto e vírgula. Vale **só com o e-mail confirmado**. |
| `REQUIRE_ADMIN_2FA` | Exige 2FA dos administradores (padrão `true`; em Development `false`). Válvula de emergência: `false`. |
| `ALLOWED_HOSTS` | Hosts aceitos, por exemplo `monburan.com.br;www.monburan.com.br;127.0.0.1`. |
| `APP_PUBLIC_BASE_URL` (`App__PublicBaseUrl`) | Base dos links enviados por e-mail quando há proxy TLS na frente. |
| `ASPNETCORE_ENVIRONMENT`, `ASPNETCORE_URLS` | Ambiente e endereço do Kestrel. |

Os nomes curtos (`JWT_SIGNING_KEY`, `SUBMITTER_HASH_KEY`, `SMTP_*` etc.) são entradas dos arquivos Compose e modelos. Para executar fora do Compose, use as chaves de configuração do .NET com `__`, como `Jwt__SigningKey`, `Submissions__HashKey` e `Smtp__Password`. O `dotnet run` não carrega o `.env` automaticamente; o Compose só encaminha ao app as variáveis previstas no seu arquivo.

Em uma VPS que já tem `.env`, acrescentar `SUBMITTER_HASH_KEY` é uma etapa manual: o `deploy.sh` só a gera quando cria um arquivo novo. Não divulgar a chave; quem a possui consegue testar possíveis IPs contra os hashes.

## E-mail

| Variável | Observação |
|---|---|
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM_EMAIL`, `SMTP_FROM_NAME` | Envio por SMTP (em produção, Resend). |
| `SENDGRID_API_KEY`, `SendGrid__FromEmail`, `SendGrid__FromName` | Alternativa quando `SMTP_HOST` está vazio. |

Sem nenhum dos dois, o envio é ignorado com um aviso no log (a aplicação continua funcionando).

## Inteligência artificial

As chaves dos provedores ficam **só em variáveis `AI_KEY_*`**, no arquivo `ai-keys.env` do servidor (`chmod 600`). O `appsettings.json` traz as chaves vazias. A tela `/admin/provedores-ia` cadastra os provedores e escolhe o padrão; o cadastro guarda o *nome* da variável de ambiente, nunca a chave. Veja [Inteligência artificial](Inteligencia-artificial).

## Segurança

| Chave de configuração | Efeito |
|---|---|
| `Security:RequireTwoFactorForAdmins` | 2FA obrigatório para administradores. |
| `Security:CspReportOnly` | `true` troca a CSP por `Content-Security-Policy-Report-Only` (só avisa). |
| `Billing:SelfServicePaidPlans` | No PR #107, permite contratação de plano pago pelo anunciante. Padrão `false`; `true` no `appsettings.Development.json` para demonstração/testes. Não habilitar como substituto de cobrança. |
| `Evidence:RetentionDays` | Dias de guarda das imagens de sugestões rejeitadas ou duplicadas (padrão 90; `0` desliga). |
| `Evidence:StoragePath` | Pasta das imagens de evidência (`/app/App_Data/evidencias` no contêiner). |
| `DataProtection:KeysPath` | Onde as chaves de sessão ficam guardadas (`/app/keys`). |

## Seed

| Chave | Efeito |
|---|---|
| `Seed:DemoData` | Liga a massa de demonstração (nunca em Production). |
| `Seed:DemoPassword` | Senha das contas de demonstração. Fica fora do repositório. |

## Arquivos de ambiente por ambiente

| Onde | Arquivo | Observação |
|---|---|---|
| Desenvolvimento local | `.env` (copiado de `.env.example`) | Fora do Git. |
| Servidor de produção | `.env` e `ai-keys.env` em `/opt/monburan` | `chmod 600`. O `deploy.sh` cria o `.env` inicial; o operador prepara `ai-keys.env` a partir do modelo. |
| Modelos | `.env.example`, `infra/vps/env.example`, `infra/vps/ai-keys.env.example`, `infra/vps/backup.env.example` | Só nomes de variáveis, sem valores reais. |

> Os segredos do CI (chaves de assinatura do APK, SSH da VPS) ficam nos *secrets* do GitHub. Veja [CI/CD e fluxo de branches](CI-CD-e-fluxo-de-branches).
