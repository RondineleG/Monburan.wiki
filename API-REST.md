# API REST

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

A API é servida pelo mesmo projeto do site (`Monburan.Web`), na mesma origem: `https://monburan.com.br`. O aplicativo Android e qualquer cliente externo usam estes endpoints. Os arquivos ficam em `src/Monburan.Web/Endpoints/`.

- **Swagger:** `/swagger` (somente em Development).
- **Autenticação:** JWT no cabeçalho `Authorization: Bearer <accessToken>`. Detalhes em [Autenticação e segurança](Autenticacao-e-seguranca).
- **Erros:** `ProblemDetails` (RFC 7807), com títulos em português.
- **Enums:** viajam como texto (`JsonStringEnumConverter`).

Os grupos de `/api/v1` exigem a política `ApiBearer` (token válido, usuário autenticado e `token_use=access`; um *refresh token* não vale como sessão), **exceto** as rotas marcadas como anônimas.

## Autenticação (`/api/auth`, anônimo)

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/auth/login` | Devolve `accessToken` e `refreshToken`. 401 se falhar. |
| POST | `/api/auth/refresh` | Renova o par de tokens. Sem `refreshToken` devolve 400. |
| POST | `/api/auth/register` | Cria a conta (`accountType` = `candidate` ou `advertiser`), manda e-mail de confirmação, faz login e devolve 201 com os tokens. |
| POST | `/api/auth/forgot-password` | Envia o link de redefinição. Responde 200 mesmo se o e-mail não existir (não revela contas). |

## Vagas

| Método | Rota | O que faz | Quem |
|---|---|---|---|
| GET | `/api/v1/jobs` | Lista com filtros e paginação (`page`, `size`, `searchTerm`, `city`, `state`, `isRemote`, `type`, `salaryMin`/`Max`, `category`, `sortBy`, `sortDescending`, `contractType`, `salaryPeriod`, `publishedWithinDays`). Oculta salário não divulgado. | anônimo |
| GET | `/api/v1/jobs/{id}` | Detalhe. Vaga fora do ar só aparece para a empresa dona; para os demais é 404. | anônimo |
| POST | `/api/v1/jobs/{id}/views` | Registra visualização (a da empresa dona não conta). 204. | anônimo |
| GET | `/api/v1/jobs/mine` | Vagas da empresa. | anunciante |
| POST | `/api/v1/jobs` | Cria vaga (o anunciante vem do token). | anunciante |
| PUT, DELETE | `/api/v1/jobs/{id}` | Edita ou remove. 403 se for de outra empresa. | anunciante |
| GET | `/api/v1/jobs/recommended` | Vagas recomendadas. | candidato |
| GET | `/api/v1/jobs/saved` | Vagas salvas. | candidato |
| PUT, DELETE | `/api/v1/jobs/{id}/save` | Salva ou remove das salvas (idempotente). | candidato |

## Candidaturas e alertas

| Método | Rota | O que faz | Quem |
|---|---|---|---|
| POST | `/api/v1/applications` | Candidata-se a uma vaga. | candidato |
| GET | `/api/v1/applications/mine` | Minhas candidaturas. | candidato |
| GET | `/api/v1/applications/{id}/history` | Histórico de etapas. | candidato dono ou empresa dona da vaga |
| PUT | `/api/v1/applications/{id}/status` | Muda o status da candidatura. | anunciante dono |
| GET | `/api/v1/jobs/{jobId}/applications` | Candidaturas recebidas na vaga. | anunciante dono |
| GET, POST | `/api/v1/job-alerts` | Lista e cria alertas de vaga (409 acima de 10). | candidato |
| PUT, DELETE | `/api/v1/job-alerts/{id}` | Edita ou exclui um alerta. | candidato |

## Perfis

| Método | Rota | O que faz | Quem |
|---|---|---|---|
| GET, PUT | `/api/v1/candidates/me` | Perfil do candidato. | candidato |
| GET, PUT | `/api/v1/candidates/me/career-profile` | Perfil de carreira. | candidato |
| GET | `/api/v1/candidates/me/progress` | Completude do perfil, candidaturas por situação, salvas e alertas. | candidato |
| GET, PUT | `/api/v1/advertisers/me` | Perfil da empresa. | anunciante |
| POST | `/api/v1/advertisers/logo` | Envia a logo (multipart, só imagem). | anunciante |
| GET | `/api/v1/dashboard` | Indicadores da empresa. | anunciante |

## Currículos

| Método | Rota | O que faz |
|---|---|---|
| GET | `/api/v1/resumes/mine` | Lista os currículos. |
| GET | `/api/v1/resumes/{id}` | Detalhe (403 se for de outro candidato). |
| POST | `/api/v1/resumes` | Cria. |
| PUT, DELETE | `/api/v1/resumes/{id}` | Edita ou remove. |
| GET | `/api/v1/resumes/improvements/availability` | Diz se a IA está disponível (plano Premium) e qual provedor recebe o conteúdo. |
| POST | `/api/v1/resumes/{id}/improvements` | Sugestões de melhoria por IA. Exige `acceptsExternalProcessing: true`. |

Todas exigem o perfil de **candidato**.

## Arquivos, notificações, planos e conta

| Método | Rota | O que faz | Quem |
|---|---|---|---|
| POST | `/api/v1/files/upload` | Envio multipart (`file` e `fileType`: Image ou Pdf). | qualquer usuário autenticado |
| GET | `/api/v1/notifications/mine` | Lista as notificações. | candidato ou anunciante |
| GET | `/api/v1/notifications/mine/unread-count` | Quantas não lidas. | candidato ou anunciante |
| PUT | `/api/v1/notifications/mine/read-all` | Marca todas como lidas. | candidato ou anunciante |
| PUT | `/api/v1/notifications/{id}/read` | Marca uma como lida. | candidato ou anunciante |
| GET | `/api/v1/plans` | Planos (com a assinatura atual se for anunciante logado). | anônimo |
| POST | `/api/v1/subscriptions/upgrade` | Troca de plano; no PR #107, plano com preço maior que zero é recusado se `Billing:SelfServicePaidPlans=false`. | anunciante |
| POST | `/api/v1/subscriptions/cancel` | Cancela a assinatura. | anunciante |
| POST | `/api/v1/account/delete` | **Exclui a conta**: confere a senha, anonimiza os perfis e revoga os links públicos antes de apagar o usuário. Senha errada: 400 com erro em `password`; a quinta falha e as tentativas durante o bloqueio retornam 429. Sucesso: 204. | qualquer usuário autenticado |
| GET | `/api/v1/features` | Lista de [feature flags](Feature-flags) ligadas para quem chama. | anônimo (token opcional) |

## Fora de `/api`

| Rota | Para que serve |
|---|---|
| `GET /robots.txt`, `GET /sitemap.xml` | SEO. |
| `GET /health`, `/health/live` | Responde "Healthy" sem consultar o banco. |
| `GET /health/ready` | JSON, com verificação do banco. |
| `GET /admin/sugestoes/evidencias/{id:guid}` | No PR #107, entrega a imagem privada em fluxo. Exige a política `AdminOnly` da moderação; não é arquivo estático público. |

## Erros

Todos os erros vêm como `ProblemDetails`. Em 5xx o detalhe é genérico ("Algo deu errado do nosso lado. Tente novamente em instantes."), e a exceção nunca é exposta.

| Status | Título | Quando |
|---|---|---|
| 400 | Requisição inválida | Validação ou regra de domínio. Erros de campo vêm em `errors`. |
| 401 | Não autenticado | Sem token, token inválido ou conta inativa. |
| 403 | Acesso negado | Perfil errado ou recurso de outra pessoa. |
| 404 | Recurso não encontrado | Inclui vaga fora do ar para quem não é dono. |
| 409 | Conflito | Por exemplo candidatura repetida, limite de alertas. |
| 429 | Muitas requisições | [Limite de requisições](Autenticacao-e-seguranca#limite-de-requisições), com `Retry-After` no limitador por IP. O bloqueio de senha na exclusão também retorna 429, sem esse cabeçalho. |

## Observações

- As vagas externas trazem `PublicationType`, `ApplicationChannel`, `ApplicationUrl`, `ApplicationContact` e `ApplicationInstructions`. O cliente deve abrir o canal indicado; `POST /api/v1/applications` recusa candidatura interna a elas.
- Nenhum endpoint usa hoje `RequireFeature`; o mecanismo existe e está descrito em [Feature flags](Feature-flags).
- O aplicativo Android consome apenas os endpoints de **candidato**. Os de anunciante existem na API, mas não têm telas no app.
- O documento do repositório `docs/API.md` traz exemplos de requisição; esta página lista as rotas conferidas no código.
