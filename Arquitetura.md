# Arquitetura

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

![Arquitetura do Monburan](https://raw.githubusercontent.com/RondineleG/Monburan/bd6035f665aaff1ead3b9668708008be69987e26/docs/fluxogramas/arquitetura.png)

## Visão geral

O Monburan é uma solução .NET 10 com **um host único** (`Monburan.Web`) que serve o site Blazor e a API REST, e um **aplicativo Android** que consome a mesma API. O banco é PostgreSQL.

| Projeto | Papel | Depende de |
|---|---|---|
| `src/Monburan.Core` | Entidades, enums, DTOs, **casos de uso**, validações, value objects, regras puras e interfaces de repositório e serviço. | só pacotes (EF Core e `PdfPig`) |
| `src/Monburan.Web` | Host: site Blazor (Server + WASM), API (`Endpoints/`), `ApplicationDbContext`, repositórios, migrations, Identity/JWT, serviços de infraestrutura. | `Core`, `Web.Client` |
| `src/Monburan.Web.Client` | Quase vazio: só o estado de autenticação no navegador e o redirecionamento ao login. **Não tem páginas.** | pacotes WASM |
| `src/Monburan.Mobile.Shared` | Rede e sessão do aplicativo: cliente HTTP tipado, renovação de token, estado das feature flags. | `Core` |
| `src/Monburan.Mobile` | Aplicativo MAUI Blazor Hybrid (Android; iOS só em macOS). Telas próprias. | `Mobile.Shared` |

O aplicativo **não acessa o banco**: usa o `Core` para DTOs, enums e a regra compartilhada de canal de candidatura (`JobChannel`) e fala com a API por HTTP.

## Padrão adotado

É uma *Clean Architecture* parcial. As interfaces de repositório ficam no `Core` e as implementações no `Web`. O `Core` ainda depende do pacote EF Core e do `PdfPig` (extração de texto de PDF), então não é totalmente puro.

| Peça | Como é |
|---|---|
| **Caso de uso** | Classe com `ExecuteAsync(request)` que devolve `RequestResult<T>` (interface `IUseCase<TRequest,TResponse>`). Registrada uma a uma como `Scoped` no `Program.cs`, sem varredura automática. Endpoints e páginas injetam o caso de uso concreto. São 74 classes de casos de uso (`*UseCase`, sem DTOs auxiliares) em `Core/UseCases`, agrupadas por tema. |
| **Resultado** | `RequestResult` com um status (`EResultStatus`): `Success`, `HasValidation`, `HasError`, `EntityNotFound`, `EntityHasError`, `EntityAlreadyExists`, `DomainError`, `NoContent`. Não há exceção para regra de negócio. |
| **Resposta HTTP** | `ResultMapper` converte o status em `ProblemDetails`: não encontrado → 404, já existe → 409, erro de domínio ou geral → 400, validação → 400 com `errors`, `NoContent` → 204. |
| **Repositório** | `IBaseRepository<T>` (criar, atualizar, excluir, obter, listar paginado) mais interfaces específicas (`IJobRepository`, `IApplicationRepository`...). |
| **Validação** | Validadores do `Core` (`IEntityValidator<T>`) para vaga, candidato, empresa, currículo e provedor de IA, mais CPF, CNPJ e a política de senha. |
| **Value objects** | `Id`, `Email`, `Name`, `Title`, `Url`. |
| **Entidade base** | `BaseEntity` com `Id`, auditoria de criação e atualização, **exclusão lógica** (`IsDeleted`) e `TenantId` (sempre `"default"`; a lógica multi-inquilino não existe). |

## Fluxo de uma requisição: candidatar-se a uma vaga

1. O aplicativo chama `POST /api/v1/applications` (o site usa `/candidatar/{jobId}`).
2. O JWT é validado. A API confere se a conta continua ativa e exige `token_use=access`.
3. O endpoint lê o `candidate_id` **da claim**, nunca do corpo (evita acesso a dados de outra pessoa). Sem perfil de candidato, responde 403.
4. `CreateApplicationUseCase` busca a vaga e exige que esteja **ativa** e que **não seja externa** (essas recebem candidatura fora da plataforma). Se vier um currículo, confere que é do próprio candidato.
5. Cria a candidatura com status `Sent`. Um índice único `(CandidateId, JobId)` impede candidatura duplicada.
6. Sem bloquear a candidatura se falhar: grava o histórico, incrementa o contador de candidaturas da vaga (de forma atômica) e notifica a empresa (na plataforma e por e-mail).
7. O `ResultMapper` devolve 201 com a candidatura.

## Serviços em segundo plano

| Serviço | O que faz |
|---|---|
| `JobExpirationBackgroundService` | A cada hora marca as vagas vencidas como `Expired` e notifica a empresa. |
| `EvidenceRetentionBackgroundService` | Uma vez por dia apaga as imagens de sugestões rejeitadas ou duplicadas com mais de 90 dias (configurável); no PR #107, acompanha o intervalo já processado em memória. |

## Identidade e perfis

O ASP.NET Core Identity guarda as contas no esquema `Identity` (`ApplicationUser`). A ligação entre a conta e o perfil de **candidato** ou de **empresa** é feita pelo **e-mail**, sem chave estrangeira. O JWT carrega `candidate_id` ou `advertiser_id`.

## Dados e transversais

| Tema | Como é |
|---|---|
| Banco | PostgreSQL 16 com EF Core 10 (`Npgsql`). `DbContext` registrado por *factory*. Extensão `pg_trgm` para a busca textual. Detalhes: [Modelo de dados](Modelo-de-dados). |
| Cache | `IMemoryCache` apenas para a checagem de conta ativa e para as feature flags. Os limites de requisição e de uso da IA também ficam em memória, por isso o app funciona com **uma instância**. |
| E-mail | SMTP via MailKit (Resend em produção), com SendGrid como alternativa. |
| Arquivos | Uploads em volume do contêiner. Imagens de sugestões em `Evidence:StoragePath`, com SHA-256. |
| IA | Dois protocolos (compatível com OpenAI e Anthropic), configurados no banco, com a chave só no ambiente do servidor. Veja [Inteligência artificial](Inteligencia-artificial). |
| Logs | Serilog (console e arquivo diário), com o token de links públicos mascarado. |
| Saúde | `/health` (vivo) e `/health/ready` (consulta o banco). |

## Decisões que valem saber

- **A moderação de vagas é posterior à publicação**: a vaga de empresa fica ativa na hora, e a administração pode ocultá-la ou reprová-la depois. Veja [Regras de negócio](Regras-de-negocio).
- **A gestão administrativa é Blazor**. No PR #107, o endpoint HTTP `GET /admin/sugestoes/evidencias/{id:guid}` entrega as imagens privadas sob `AdminOnly`, sem transformá-las em arquivos públicos.
- **Rascunho e decisão têm gravações separadas**: o rascunho não pode sobrescrever a moderação; decisões da mesma sugestão são serializadas no PostgreSQL, sem migration adicional.
- **Links públicos verificam o dono e o currículo**: exclusão lógica impede a resposta pública e o fluxo de exclusão revoga os links.
- **O aplicativo cobre só o candidato**, e fica atrás da mesma API do site.
- **Funcionalidades novas entram desligadas**, atrás de [feature flag](Feature-flags).
