# Site web

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

Site em **Blazor** (modos Server e WebAssembly), servido pelo projeto `Monburan.Web`. **Todas as páginas ficam em `src/Monburan.Web/Components`**; o projeto `Web.Client` não tem páginas. As rotas foram padronizadas em português, e as antigas em inglês (`/Account/*`) redirecionam com 301 (`LegacyRouteRedirects`).

## Páginas por área

### Públicas

| Rota | Finalidade |
|---|---|
| `/`, `/painel` | Início e painel |
| `/jobs`, `/jobs/{jobId}` | Busca e detalhe de vaga |
| `/empresas/{advertiserId}` | Perfil público da empresa |
| `/plans` | Planos |
| `/curriculo/{token}` | Currículo compartilhado por link |
| `/sugerir-vaga` | Visitante sugere uma vaga encontrada fora |
| `/privacidade`, `/termos` | Política de privacidade e termos de uso |
| `/404`, `/Error` | Páginas de erro |

### Entrada e conta

| Rota | Finalidade |
|---|---|
| `/entrar`, `/entrar/2fa`, `/entrar/codigo-recuperacao`, `/entrar/externo` | Login, segundo fator, código de recuperação, login externo |
| `/criar-conta`, `/criar-conta/confirmacao` | Cadastro |
| `/confirmar-email`, `/confirmar-email/alteracao`, `/reenviar-confirmacao` | Confirmação de e-mail |
| `/esqueci-senha`, `/redefinir-senha` (e etapas) | Recuperação de senha |
| `/conta-bloqueada`, `/acesso-negado` | Bloqueio e acesso negado |
| `/conta`, `/conta/email`, `/conta/alterar-senha`, `/conta/definir-senha` | Dados da conta, e-mail e senha |
| `/conta/dados-pessoais`, `/conta/excluir-dados` | Exportação e exclusão dos dados |
| `/conta/seguranca-2fa` (e `ativar-autenticador`, `redefinir-autenticador`, `desativar-2fa`, `codigos-recuperacao`) | Verificação em duas etapas |
| `/conta/logins-externos` | Logins externos |

### Candidato

| Rota | Finalidade |
|---|---|
| `/perfil/candidato`, `/perfil-profissional` | Perfil e perfil de carreira |
| `/candidatar/{jobId}` | Candidatar-se |
| `/minhas-candidaturas` | Acompanhar candidaturas |
| `/curriculos`, `/curriculos/novo`, `/curriculos/upload` | Lista, novo e importação de PDF |
| `/curriculos/{id}`, `/curriculos/{id}/editar`, `/curriculos/{id}/cv` | Detalhe (com link público), edição e CV para impressão |
| `/curriculos/assistente`, `/curriculos/{id}/assistente` | Assistente de currículo |
| `/notifications` | Avisos |
| `/enderecos` (e `novo`, `editar`, `excluir`) | Endereços |

### Empresa

| Rota | Finalidade |
|---|---|
| `/perfil/empresa`, `/empresa/logo` | Perfil e logo |
| `/minhas-vagas`, `/vagas/nova`, `/vagas/{jobId}/editar` | Gestão de vagas |
| `/candidaturas-recebidas`, `/vagas/{jobId}/candidaturas` | Candidaturas recebidas |
| `/minha-assinatura` | Assinatura e plano |

### Administração

| Rota | Quem | O que faz |
|---|---|---|
| `/admin/contas` | Admin | Todas as contas: inativar, desbloquear, papéis, 2FA, plano. |
| `/admin/vagas` | Admin | Vagas de todas as empresas, em qualquer situação; tirar do ar com motivo. |
| `/admin/empresas`, `/admin/candidatos` | Admin | Consulta de empresas e candidatos. |
| `/admin/sugestoes` | Admin | Revisão das sugestões de vaga; só a aprovação cria uma vaga (sempre externa). |
| `/admin/provedores-ia` | Admin | Cadastro de provedores de IA e escolha do padrão. |
| `/admin/auditoria` | Admin | Registro das ações administrativas, com filtros. |
| `/admin/funcionalidades` | Admin ou Produto | [Feature flags](Feature-flags), grupos de acesso e equipe de produto. |

A política `AdminOnly` exige o papel Admin **e** 2FA (exceto em Development).

## Design system

Documento normativo no repositório: `DESIGN.md`. Seis princípios:

1. **A tarefa primeiro.**
2. **Uma fonte de orientação:** trilha na barra superior e um único `h1`.
3. **Um padrão por problema.**
4. **Estado sempre explícito** (carregando, vazio, erro).
5. **Acessível por construção.**
6. **Identidade quente e sóbria:** dourado e marrom; a fonte Cinzel só no logotipo e no título da página inicial.

| Tema | Como é |
|---|---|
| **Tema claro e escuro** | O servidor lê o cookie `monburan-theme`; um script inicial evita o "piscar"; o botão de tema fica no cabeçalho. Sem escolha salva vale o tema do sistema. |
| **Marca** | Maleta com sino e pico; ouro `#E0B252` no escuro e bronze `#8A5500` no claro. |
| **CSS** | Sem Bootstrap. Camadas `tokens`, `base`, `components`, `utilities`. Tokens de cor, tipografia (escala 12 a 36 px), espaço (base de 4 px), forma, altura de controle (44 px) e contêineres (1240, 1100 e 760 px). Pontos de quebra em 576, 768, 992 e 1200 px. |
| **Componentes compartilhados** | `PageHeader`, `StatusBadge`, `EmptyState`, `ErrorState`, `LoadingState`, `SkeletonBlock`, `SkeletonCard`, `AccessRestricted`, `Pager`, `ConfirmDialog`, `ToastHost`, `UnsavedChangesGuard`, `Icon`, `Brand`, `ThemeToggle`, `FeatureGate`. |
| **Verificação** | As regras marcadas no `DESIGN.md` são conferidas por testes (contraste, tokens e paridade de tokens com o aplicativo). |

### Os dois temas

| Início | Busca | Detalhe da vaga |
|---|---|---|
| ![Início escuro](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/01-inicio-escuro.png) | ![Busca escura](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/02-busca-vagas-escuro.png) | ![Vaga escura](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/03-detalhe-vaga-escuro.png) |

O site em largura de celular (não é o aplicativo):

| Início | Busca |
|---|---|
| ![Início no celular](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/06-inicio-celular-claro.png) | ![Busca no celular](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/07-busca-celular-claro.png) |
