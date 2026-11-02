# Modelo de dados

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

Banco **PostgreSQL 16** com **Entity Framework Core 10** (`Npgsql`). O `DbContext` é o `ApplicationDbContext` (um `IdentityDbContext`), em `src/Monburan.Web/Data/`. Todo `DateTime` é gravado em UTC.

## Entidades

Todas herdam `BaseEntity` (id, auditoria, exclusão lógica `IsDeleted` e `TenantId`), salvo os tipos auxiliares.

### Pessoas e perfis

| Entidade | Finalidade | Campos e relações principais |
|---|---|---|
| `Candidate` | Perfil do candidato | Nome, e-mail, telefone, LinkedIn, data de nascimento, situação, plano ativo. Tem muitos currículos e candidaturas. Endereço opcional. |
| `Advertiser` | Empresa anunciante | Nome, e-mail, pessoa física ou jurídica, CPF/CNPJ, situação, plano ativo, logo, site. Tem muitas vagas. |
| `Address` | Endereço reutilizável | Rua, número, cidade, UF, CEP, país. |
| `CareerProfile` | Perfil profissional | Cargo desejado, categoria, cidade, UF, modalidade, tipo de contrato, salário mínimo. |
| `ApplicationUser` | Conta (Identity) | Nome, `IsActive`, dados de desativação, último acesso. Ligada ao perfil **pelo e-mail**, sem chave estrangeira. |

### Vagas e candidaturas

| Entidade | Finalidade | Campos e relações principais |
|---|---|---|
| `Job` | Vaga | Título, descrição, situação, validade, tipo de publicação (direta ou externa), `AdvertiserId` (**nulo em vaga externa**), canal de candidatura e contato, código CBO, empresa, fonte, tipo de contrato, categoria, tags, vagas abertas. Embutidos: local, salário, moderação, destaque, impulsionamento, contadores. |
| `Application` | Candidatura | Candidato, vaga, currículo (opcional), situação, datas de envio, visualização, seleção e rejeição, observações. |
| `ApplicationStatusHistory` | Trilha de etapas | Candidatura, situação, data, nota, responsável. |
| `SavedJob` | Vaga salva | Candidato e vaga. |
| `JobAlert` | Alerta de vaga | Nome, palavras-chave, cidade, UF, modalidade, categoria, salário mínimo, ativo, último casamento. |

### Currículos

| Entidade | Finalidade | Campos e relações principais |
|---|---|---|
| `Resume` | Currículo | Candidato, título, resumo, ativo, arquivo de origem (importação). Coleções: experiências, formação, idiomas e habilidades (`ResumeSkill`: nome, nível, anos). |
| `ResumeShare` | Link público | Currículo, **hash SHA-256** do token, rótulo, campos visíveis (nome, resumo, experiência, formação, habilidades, idiomas), validade, revogação. |

### Sugestões de vagas

| Entidade | Finalidade | Campos e relações principais |
|---|---|---|
| `JobSubmission` | Sugestão anônima | Título, empresa, local, descrição, fonte, e-mail de contato, situação, nota e autor da moderação, vaga criada, duplicidade, hash do remetente (HMAC-SHA256 no PR #107), rascunho de IA. |
| `JobSubmissionEvidence` | Imagem da sugestão | Nome, tipo, tamanho, SHA-256, chave de armazenamento. |
| `JobSubmissionHistory` | Histórico de decisões | Situação, autor, nota. |

### Planos, avisos e administração

| Entidade | Finalidade | Campos e relações principais |
|---|---|---|
| `SubscriptionPlan` | Plano | Nome, preço, `MaxJobs` (-1 = ilimitado), `MaxResumes`, benefícios (impulso, destaque, análises, assistente de IA), público, período, ativo. |
| `Subscription` | Assinatura | Plano, **empresa ou candidato** (uma restrição garante um só dono), início, fim, situação, pagamento, motivo de cancelamento. |
| `Notification` | Aviso na plataforma | Destinatário, título, mensagem, tipo, lida. |
| `AiProvider` | Provedor de IA | Nome, protocolo, endereço, modelo, **nome da variável** da chave (nunca a chave), ativo, padrão, limites e opções. |
| `FeatureFlag` | Flag | Nome, descrição, liberada para todos, grupos, data prevista de remoção. |
| `AccessGroup` | Grupo de acesso atribuído | Nome e descrição. |
| `AdminAuditEntry` | Auditoria | Ação, autor, alvo, detalhes. Só de acréscimo. |
| `TenantConfig` | Configuração de inquilino | Endereço base, nome, logo, cor. **Sem uso multi-inquilino real.** |

## Valores dos enums

| Enum | Valores |
|---|---|
| Situação da vaga | `Active`, `Expired`, `Hidden`, `Rejected`, `Paused` |
| Situação da candidatura | `Sent`, `Viewed`, `Selected`, `Rejected`, `Archived` |
| Moderação da vaga | `Pending`, `Approved`, `Rejected` |
| Situação da sugestão | `Pending`, `NeedsMoreInformation`, `Approved`, `Rejected`, `Duplicate` |
| Tipo de publicação | `Direct`, `External` |
| Canal de candidatura | `InternalPlatform`, `ExternalUrl`, `WhatsApp`, `Email`, `OnSite` |
| Tipo de contrato | `Clt`, `Pj`, `Internship`, `Apprenticeship`, `Temporary`, `Freelance` |
| Período do salário | `Hour`, `Day`, `Week`, `Month`, `Year` |
| Escolaridade | `Elementary`, `HighSchool`, `Technical`, `Bachelor`, `Postgraduate`, `Master`, `Doctorate` |
| Situação do curso | `Ongoing`, `Completed`, `Dropped`, `Incomplete` |
| Nível de idioma | `Basic`, `Intermediate`, `Advanced`, `Fluent`, `Native` |
| Situação da conta | `Incomplete`, `Active`, `Blocked` |
| Tipo de aviso | `NewJob`, `ApplicationStatus`, `JobExpired`, `System`, `Promotional` |
| Público do plano | `Advertiser`, `Candidate` |
| Período da assinatura | `Monthly`, `Annual`, `None` |
| Situação da assinatura | `Pending`, `Active`, `Expired`, `Cancelled` |
| Protocolo de IA | `OpenAiCompatible`, `Anthropic` |

A **modalidade de trabalho não é enum**: são os textos `OnSite`, `Remote` e `Hybrid`. Há 17 categorias fixas de vaga em `Core/Catalogs/JobCategories.cs`, mas a API aceita texto livre. Os enums `ESponsorshipPlan` e `ESponsorshipStatus` existem no código sem uso, assim como os campos de destaque e impulsionamento da vaga (nada os ativa hoje).

## Migrations

17 migrations em `src/Monburan.Web/Migrations`, em ordem. **Só rodam no boot com `APPLY_MIGRATIONS=true`.**

| # | Migration | O que faz |
|---|---|---|
| 1 | `InitialPostgres` | Esquema inicial: Identity, endereços, avisos, planos, empresas, candidatos, vagas, assinaturas, currículos e candidaturas. |
| 2 | `RequireOwnedDependents` | Torna obrigatórios os dados embutidos (moderação, destaque). |
| 3 | `ApplicationResumeId` | Currículo na candidatura. |
| 4 | `SeedPlansAndSyncEmailVerified` | Planos Free, Premium e Enterprise; sincroniza o e-mail verificado com o Identity. |
| 5 | `AddAiProviders` | Tabela de provedores de IA. |
| 6 | `AddAdminAuditTrail` | Tabela de auditoria. |
| 7 | `AddAccountDeactivation` | Desativação de conta (data, autor, motivo). |
| 8 | `AddCandidateJourney` | Tipo de contrato e período do salário; perfil profissional, alertas e vagas salvas; histórico de candidaturas retroativo. |
| 9 | `FiltraIndiceCandidaturaPorRemovida` | Índice único de candidatura ignora as removidas. |
| 10 | `PlanosPorAudienciaEPeriodo` | Planos por público e período; assinatura de candidato; planos anuais e de candidato. |
| 11 | `IndicesDeBuscaTextual` | Extensão `pg_trgm`; e-mails únicos (sem diferenciar maiúsculas); índices de trigramas para busca. |
| 12 | `OrigemDeImportacaoDoCurriculo` | Arquivo de origem do currículo importado. |
| 13 | `PublicacaoExternaECanais` | Vaga externa: empresa opcional, canais e fonte. |
| 14 | `SugestoesDeVagas` | Sugestões, evidências e histórico. |
| 15 | `RascunhoIaEVisao` | Rascunho de IA nas sugestões; provedor com visão. |
| 16 | `LinksPublicosDeCurriculo` | Links públicos de currículo. |
| 17 | `FeatureFlagsEGruposDeAcesso` | Flags e grupos (cria `candidato-beta` e `recrutador-beta`). |

> A migration 11 **aborta com erro claro** se já houver e-mails duplicados nas tabelas de candidatos ou empresas. Antes de aplicar em produção, o `docs/pre-prod.md` pede testar a migração sobre uma cópia do banco real.

As correções do PR #107 não acrescentam migrations: revogam `ResumeShare` usando os campos existentes, conferem `Resume.IsDeleted` e `Candidate.IsDeleted` na leitura pública e serializam decisões com `FOR UPDATE` na linha de `JobSubmissions`. O rascunho atualiza apenas seus próprios campos.

## Dados iniciais (seed)

| Seed | Quando roda | O que cria |
|---|---|---|
| `SeedData` | Só em Development, e só se não houver empresas | Inquilino "Monburan", duas empresas, vagas, candidatos e os planos. |
| `DevelopmentIdentitySeedData` | Só em Development | Papel `Admin`, dois administradores de desenvolvimento e usuários para os e-mails do seed. As senhas são fixas **só para desenvolvimento** (o repositório é público, nunca as reutilize). |
| `DemoSeedData` | Com `Seed:DemoData=true` e `Seed:DemoPassword`; **nunca em Production** | 12 empresas, 40 candidatos, 61 vagas (incluindo pausadas, expiradas, em moderação e externas), currículos, 120 candidaturas, avisos e perfis. Domínio `demo.monburan.com.br`. |
| Provedores de IA | A cada boot, em qualquer ambiente | Cadastra os provedores conhecidos, desativados até haver chave (Xiaomi MiMo como padrão). |

Em produção **nada é semeado** além dos provedores e dos planos (que a migration 4 e a 10 inserem). O primeiro administrador vem de `ADMIN_EMAILS`.
