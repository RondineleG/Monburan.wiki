# Feature flags

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

Permitem liberar uma funcionalidade nova **aos poucos** (equipe, grupo beta, todos) sem publicar outra versão do site ou do aplicativo. Guia completo no repositório: `docs/FEATURE-FLAGS.md`.

> **Regra do projeto:** funcionalidade nova entra **desligada**, atrás de uma flag. Depois de liberada para todos, a flag sai do código.

## Como uma flag decide

Uma flag está **ligada** para uma conta se:

- ela está marcada como **liberada para todos** (inclusive visitantes), **ou**
- a conta pertence a **pelo menos um dos grupos** da flag.

Flag inexistente conta como **desligada**. Não há liberação por percentual. Leituras bem-sucedidas ficam em cache (flags por 30 segundos, grupos atribuídos por um minuto). No PR #107, a falha de leitura também fica em cache por cinco segundos: falhar ao ler a lista de flags produz uma lista vazia; falhar ao ler grupos ignora os atribuídos, preservando os implícitos. Dados ainda válidos em cache podem continuar sendo usados até o vencimento; não é um desligamento instantâneo por queda do banco.

### Grupos

| Tipo | Grupos | De onde vêm |
|---|---|---|
| Implícitos | `admin`, `produto`, `candidato`, `recrutador` | Do papel (Admin, Produto) e do perfil da conta (candidato ou anunciante). |
| Atribuídos | `candidato-beta` e `recrutador-beta` (já criados); outros podem ser criados | Da claim do Identity `monburan:grupo`. O nome segue `a-z`, `0-9` e hífen, até 40 caracteres. |

## Gestão: `/admin/funcionalidades`

Tela para **administradores** e para o papel **Produto** (política `FeatureManagers`, com 2FA). Permite criar flags, ligá-las a grupos ou a todos, criar grupos, ver e mudar as contas de cada grupo e, **só para administradores**, gerir a equipe de produto. Tudo vai para a [auditoria](Autenticacao-e-seguranca#auditoria-e-logs).

A tela de gestão invalida o cache do servidor ao mudar flags ou grupos, sem exigir novo login. A atualização de uma tela já aberta depende de nova avaliação. O aplicativo busca a lista ao abrir e ao entrar ou sair da conta; offline mantém a última lista conhecida. A gestão não envia uma atualização automática às telas já abertas do app.

## Como usar no código

| Onde | Como |
|---|---|
| Página Blazor (site e app) | Componente `FeatureGate` com o nome da flag |
| Endpoint da API | `.RequireFeature("nome-da-flag")` (responde **404** com a flag desligada) |
| Código C# | `await flags.IsEnabledAsync("nome", user)` (instância de `IFeatureFlags`) |
| Aplicativo | `FeatureFlagsState`, alimentado por `GET /api/v1/features`, que lista as flags ligadas para quem chama |

## Ciclo de vida de uma flag

1. A flag nasce **sem grupos** (desligada para todos).
2. Liberada para `admin` e `produto`, para testar.
3. Liberada para um grupo beta.
4. Liberada para todos.
5. **Sai do código.**

> **Uma flag não é um plano.** Regra de negócio permanente, como "quem paga tem o recurso", vive em `SubscriptionPlan`, não em flag. Veja [Regras de negócio](Regras-de-negocio#planos-e-assinaturas).

## Estado atual

O mecanismo está completo e coberto por testes, mas **hoje nenhuma flag está em uso no código**: nenhum endpoint usa `RequireFeature` e nenhuma tela do aplicativo usa `FeatureGate`. As flags ficam na tabela `FeatureFlags` e são criadas pela tela de gestão.
