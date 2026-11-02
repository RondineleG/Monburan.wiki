# Pendências e roadmap

Retrato do que ainda falta, levantado da revisão do código e da documentação em 02/11/2026. Quando uma pendência virar issue ou for resolvida, atualize esta página.

## Issues abertas

| # | Título | Responsável | Situação no código |
|---|---|---|---|
| [#24](https://github.com/RondineleG/Monburan/issues/24) | Middlewares de segurança e rate limit | RondineleG | Provavelmente pronta para fechar: os dois middlewares existem e têm testes (CSP, limite de requisições, cabeçalhos). |
| [#3](https://github.com/RondineleG/Monburan/issues/3) | Testes E2E com Playwright no CI | RondineleG | Quase feita: o job `e2e` existe. Faltam o trace do Playwright como artefato e ajustar o tempo limite (30 min; a issue pede 15). |
| [#1](https://github.com/RondineleG/Monburan/issues/1) | Substituir o secret scan improvisado | RondineleG | Parcial: o `super-linter` saiu e o job falha em vazamento, mas é um `git grep` próprio, sem `gitleaks`, sem varredura do histórico e sem relatório. |
| [#8](https://github.com/RondineleG/Monburan/issues/8) | API do anunciante (Fase 2 do app) | RondineleG | Em grande parte feita (a API tem os endpoints, com `PUT` no status da candidatura em vez de `PATCH`). Falta o aplicativo usá-los e conferir cobertura e Swagger. |
| [#6](https://github.com/RondineleG/Monburan/issues/6) | Notificações em tempo real (SignalR) | RondineleG | Pendente. |
| [#9](https://github.com/RondineleG/Monburan/issues/9) | Cache nas listagens de vagas | (a atribuir) | Pendente. |
| [#10](https://github.com/RondineleG/Monburan/issues/10) | OpenTelemetry | (a atribuir) | Pendente. |
| [#12](https://github.com/RondineleG/Monburan/issues/12) | Documentação de arquitetura e guia de contribuição | Mariogoes45 | Esta wiki cobre grande parte do que a issue pede. |

## Antes do lançamento público

Do `docs/pre-prod.md` (42 itens bloqueantes em aberto em 29/10/2026). Os principais:

| Tema | O que falta |
|---|---|
| **Backup** | Configurar o backup remoto, gerar a chave `age` fora da VPS, concluir o primeiro backup e o timer diário, e **executar um teste de restauração**. |
| **Servidor** | Confirmar sistema operacional com suporte, firewall, SSH e fail2ban (`validate.sh`), e a permissão de escrita no GHCR. |
| **Configuração de produção** | `JWT_SIGNING_KEY` próprio, `ADMIN_EMAILS`, `REQUIRE_ADMIN_2FA=true`, `ALLOWED_HOSTS`, `App__PublicBaseUrl`, SMTP e permissões `chmod 600`. |
| **Migrations** | Backup antes do deploy das migrations novas e teste sobre uma cópia do banco de produção. |
| **Cobrança** | "Fazer upgrade" ativa Premium e Enterprise **sem pagamento**. |
| **LGPD** | Validar com o jurídico a retenção e o tratamento na exclusão de conta; verificar com o provedor de IA a retenção e o treinamento sobre as imagens. |
| **Android** | Conta de desenvolvedor, ficha da loja e classificação de conteúdo, caso se opte pela Play Store. |

## Lacunas conhecidas do produto

| Tema | Situação |
|---|---|
| **Benefícios de plano** | Limite de currículos, impulso, destaque e análises aparecem na página de planos, mas o código **não os aplica**. Só o limite de vagas e o assistente de IA valem de fato. |
| **Pagamento** | Não existe integração com meio de pagamento. |
| **Preço do plano anual do candidato** | O seed e a migration definem R$ 19,90 no anual contra R$ 9,90 no mensal, o que parece inconsistente. A confirmar com o dono do produto. |
| **Transições de candidatura** | Qualquer situação é aceita pela empresa. Não há regra de fluxo (por exemplo, não arquivar uma candidatura já selecionada). |
| **Moderação de vagas** | É posterior à publicação: a vaga nasce ativa. Não há fila de aprovação prévia. |
| **Exclusão de conta** | É lógica e deixa dados em tabelas filhas (experiências, formação, habilidades, idiomas, PDF original, endereço, notificações, links públicos). O nome da empresa é mantido. |
| **Alertas de vaga** | Só são avaliados na criação da vaga, não na edição, e não cobrem vagas externas aprovadas. Só geram aviso na plataforma, sem e-mail. |
| **Multi-inquilino** | O campo `TenantId` existe, mas a lógica não foi implementada. |
| **Limites em memória** | Limite de requisições e de uso da IA só funcionam com **uma instância** do app. |
| **Candidato sem upgrade** | O plano do candidato só é aplicado pela administração. |

## Aplicativo

| Tema | Situação |
|---|---|
| **Publicação da 1.6.0** | Pronta na `dev`; sai com a promoção para a `main`. |
| **Lado da empresa** | Sem telas no app (issue #8). |
| **2FA** | Não suportado no app: a API recusa o login de contas com verificação em duas etapas. |
| **Lojas e iOS** | Fora das lojas; iOS apenas com `.ipa` sem assinatura. |
| **Testes de tela** | Cobrem os fluxos principais, mas a suíte ainda é instável no emulador do CI (22 ou 23 de 24 por execução). |
| **Tela depois de reabrir o app** | A captura mostra "Carregando…" enquanto o teste lê o painel pronto; precisa de verificação manual em emulador ou aparelho. |
| **Aparelho físico** | Não há teste em dispositivo real. |

## Dívida de documentação e infraestrutura

| Tema | Situação |
|---|---|
| **Primeiros passos no README** | Corrigido no [PR #103](https://github.com/RondineleG/Monburan/pull/103) (em revisão): o `docker compose up -d postgres` falhava sem `JWT_SIGNING_KEY` no `.env`. O passo a passo novo não foi validado de ponta a ponta (banco e app subindo). |
| **Docker de desenvolvimento** | Os arquivos `docker-compose.yml` e `docker-compose.dev.yml` continuam **sem** `APPLY_MIGRATIONS`, então o app sobe sem esquema se a variável não for definida. O `.env.example` já documenta as variáveis opcionais (PR #103). |
| **Documentos defasados** | `TEST_STRATEGY.md`, `docs/CI-CD.md`, `DOCKER.md`, `docs/API.md`, `docs/APP-MOBILE.md`, `docs/IA-PROVEDORES.md`, `docs/fluxo-projeto.md`, `docs/pre-prod.md` e o README foram atualizados no PR #103. Restam: as **imagens** `docs/fluxogramas/*.png` (o fluxo de uso ainda mostra a moderação antes da publicação) e a divergência entre `.github/workflows/README.md` e `docs/SEGURANCA.md` sobre exigir aprovação de revisão (depende das configurações reais do GitHub). |
| **Checklist de pré-produção** | O PR #103 anotou nos itens já resolvidos no código (logs, health checks, contêiner sem root, rotas) que falta só confirmar no servidor. Os quadrados seguem vazios de propósito, até a validação no ambiente real. |
| **Quadro de gestão** | Várias issues antigas continuam abertas mesmo com o trabalho entregue. |
| **`HEALTHCHECK`** | O Dockerfile não define verificação de saúde (só o banco tem). |
| **Cobertura** | Só o `Monburan.Core` entra; o percentual não está registrado. |
| **Banco gerenciado** | Decisão provisória de manter na VPS; o plano está só na branch `infra/banco-gerenciado`. |

## Ideias do backlog

Cache de listagens (#9), observabilidade com OpenTelemetry (#10), notificações em tempo real com SignalR (#6) e as telas de empresa no aplicativo (#8).
