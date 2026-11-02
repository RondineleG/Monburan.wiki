# Monburan

> **Plataforma de recrutamento que conecta candidatos e empresas que publicam vagas.** O lema do projeto: *"o trabalho certo muda tudo"*.

O Monburan é um **site**, uma **API REST** e um **aplicativo Android** para anunciar vagas, receber candidaturas e acompanhar cada etapa do processo. A solução centraliza perfis, currículos, vagas e candidaturas em um só lugar, em vez de espalhá-los por sites, murais e grupos de mensagens.

| | |
|---|---|
| **Site** | <https://monburan.com.br> |
| **Código** | <https://github.com/RondineleG/Monburan> |
| **Aplicativo Android** | [última versão publicada](https://github.com/RondineleG/Monburan/releases/latest) — APK assinado; [histórico de releases](https://github.com/RondineleG/Monburan/releases) |
| **Quadro de gestão** | <https://github.com/users/RondineleG/projects/14> |
| **Licença** | MIT |

![Início do site no tema escuro](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/01-inicio-escuro.png)

## Por onde começar

| Quero... | Página |
|---|---|
| Conferir o que foi publicado, integrado ou está em revisão | [Estado das entregas](Estado-das-entregas) |
| Entender o que o produto faz e para quem | [Produto e público](Produto-e-publico) |
| Rodar o projeto na minha máquina | [Rodar localmente](Rodar-localmente) |
| Entender como o código está organizado | [Arquitetura](Arquitetura) e [Modelo de dados](Modelo-de-dados) |
| Saber quem pode fazer o quê, planos e moderação | [Regras de negócio](Regras-de-negocio) |
| Integrar com a API | [API REST](API-REST) e [Autenticação e segurança](Autenticacao-e-seguranca) |
| Conhecer as telas do site e do app | [Site web](Site-web) e [Aplicativo Android](Aplicativo-Android) |
| Liberar uma funcionalidade aos poucos | [Feature flags](Feature-flags) |
| Ver como a IA é usada | [Inteligência artificial](Inteligencia-artificial) |
| Rodar ou entender os testes | [Testes](Testes) |
| Entender o fluxo de branches, PRs e releases | [CI/CD e fluxo de branches](CI-CD-e-fluxo-de-branches) |
| Operar o servidor de produção | [Produção e backup](Producao-e-backup) |
| Contribuir com código | [Como contribuir](Como-contribuir) |
| Ver a gestão do projeto (Scrum e board) | [Gestão e Scrum](Gestao-e-Scrum) |
| Saber o que ainda falta | [Pendências e roadmap](Pendencias-e-roadmap) |

## O projeto em números

Contagens feitas no código da branch `dev` em 02/11/2026.

| | |
|---|---|
| Projetos de código | 5 (`Core`, `Web`, `Web.Client`, `Mobile`, `Mobile.Shared`) |
| Entidades de domínio | 31 |
| Classes de casos de uso (`*UseCase`, sem DTOs auxiliares) | 74 |
| Telas do site (`@page`) | 71 |
| Telas do aplicativo | 16 |
| Migrations do banco | 17 |
| Projetos de teste | 5 na solução (unitários, integração, API, E2E e testes de tela do app) |

## Tecnologias

- **.NET 10**, **Blazor** (site) e **.NET MAUI Blazor Hybrid** (aplicativo Android)
- **PostgreSQL 16** com **Entity Framework Core 10**
- **ASP.NET Core Identity** + **JWT** (API)
- Testes com **xUnit**, **Playwright** e **Appium**
- **Docker**, **GitHub Actions**, nginx e TLS (Let's Encrypt) em uma VPS

## Estado atual

- O site está em produção em <https://monburan.com.br>.
- As mudanças da `dev` aguardam a promoção no [PR #89](https://github.com/RondineleG/Monburan/pull/89).
- As correções de segurança, moderação, canais externos no app e publicação do APK foram validadas no [PR #107](https://github.com/RondineleG/Monburan/pull/107), que ainda está aberto para a `dev`.
- Código validado em PR não comprova deploy nem atualização do APK. Consulte [Estado das entregas](Estado-das-entregas) para as referências e evidências desta revisão.
- Antes do lançamento público ainda há itens bloqueantes de operação. Veja [Pendências e roadmap](Pendencias-e-roadmap).

> Esta wiki descreve o que existe no repositório. Quando ela e o código divergirem, vale o código, e vale abrir uma issue ou corrigir a página.
