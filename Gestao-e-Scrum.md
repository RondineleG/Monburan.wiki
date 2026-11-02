# Gestão e Scrum

O Monburan é um projeto de estudantes do curso de **Análise e Desenvolvimento de Sistemas** da Universidade do Vale do Itajaí (Univali), tocado em **Scrum** e acompanhado em um quadro Kanban no **GitHub Projects**.

| | |
|---|---|
| **Quadro (board)** | <https://github.com/users/RondineleG/projects/14> |
| **Backlog** | [Issues do repositório](https://github.com/RondineleG/Monburan/issues) |
| **Marcos** | *Etapa 1* (prazo 25/10/2026) e *Etapa 2* |
| **Documento de apoio no repositório** | `docs/scrum.md` |

## Equipe e papéis

| Papel | Quem |
|---|---|
| **Product Owner** | Mario Cesar Góes |
| **Scrum Master** | Arthur Quaresma |
| **Time de desenvolvimento** | Nathan Voltolini Silva e Rondinele Sousa Guimarães |

Também assinam o relatório do projeto Iurilene Sousa dos Santos e Matheus Henrique Vargas.

## Como o Scrum está configurado

| Elemento do Scrum | Onde vive |
|---|---|
| **Product Backlog** | Issues do repositório, com rótulo por tipo (`feat`, `fix`, `chore`, `ci`, `test`, `docs`, `mobile`) e o campo de **Prioridade**. |
| **Sprint Backlog** | Itens atribuídos ao ciclo pelo campo **Fase** (*Etapa 1* ou *Etapa 2*) e pela coluna do quadro. |
| **Incremento** | Entrega funcional a cada ciclo: build sem erro, testes aprovados e funcionalidade verificável (PRs mesclados e releases). |
| **Daily** | O acompanhamento diário é feito pelo quadro, ligado ao código (branches, PRs e commits). |
| **Revisão e retrospectiva** | Ao fim de cada ciclo, com o que foi entregue (PRs concluídos e releases). |

![Fluxo do board](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/fluxogramas/fluxo-board.png)

### Colunas do quadro

| # | Coluna | Significado | Critério para entrar |
|---|---|---|---|
| 1 | **Backlog** | Ideias e demandas futuras. | Descrição mínima do problema. |
| 2 | **Ready for Dev** | Aprovado para execução, refinado e estimado. | Especificação completa, sem dúvida técnica. |
| 3 | **In Progress** | Em desenvolvimento (limite de 1 a 2 cartões por pessoa). | Existe branch ou PR em rascunho. |
| 4 | **In Review** | Revisão de código e verificações do CI. | PR aberto, verificações passando. |
| 5 | **In QA** | Validação e testes. | Funcionalidade testada sem regressão. |
| 6 | **Done** | Concluído, mesclado e disponível. | PR mesclado. |

Campos personalizados: **Fase** (*Etapa 1* / *Etapa 2*) e **Prioridade** (*Alta* / *Média* / *Baixa*).

## Definição de "feito"

Código revisado em PR para a `dev`, testes aprovados, build sem erros e documentação atualizada. A promoção para a `main` exige as verificações completas (veja [CI/CD e fluxo de branches](CI-CD-e-fluxo-de-branches)).

## Etapas

| Etapa | Foco | Entregas principais |
|---|---|---|
| **Etapa 1** | Escopo, prova de conceito e plataforma base | Definição do problema e do escopo, site em produção, API, autenticação com dois perfis, aplicativo Android (APK), pipeline de CI/CD, suíte de testes automatizados e configuração do Scrum. |
| **Etapa 2** | Aplicação mobile, testes e validação | Aplicativo consolidado (1.6.0), exclusão de conta pelo app, feature flags, sugestões de vagas, links públicos de currículo, endurecimento de segurança e infraestrutura, e **testes de tela do aplicativo em emulador** com evidências. |

## Evidências no repositório

| Documento | Conteúdo |
|---|---|
| `docs/evidencias/mobile-ui-etapa2.md` | Testes de tela do aplicativo: resultados, histórico de cada execução, o teste que falhou em cada uma e capturas de tela. |
| `docs/AUDIT-REPORT.md` e `docs/AUDIT-MATRIX.md` | Auditoria de 17/10/2026 (interface e API, funcionalidade e segurança). |
| `docs/pre-prod.md` | Checklist de pré-produção. |
| `docs/scrum.md` | Configuração do Scrum e distribuição das issues. |

## Issues

O backlog tem issues concluídas (trabalho entregue, registrado para o quadro) e issues abertas (trabalho futuro). Veja [Pendências e roadmap](Pendencias-e-roadmap) para o que está em aberto e com quem.
