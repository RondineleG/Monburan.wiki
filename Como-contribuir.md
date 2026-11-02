# Como contribuir

As regras abaixo vêm do `AGENTS.md` do repositório e valem para qualquer pessoa ou ferramenta que trabalhe nele.

## Fluxo de trabalho

1. **Atualize a `dev`** e crie sua branch a partir dela. Nomes usados: `feat/...`, `fix/...`, `docs/...`, `ci/...`, `test/...`, `infra/...`.
2. **Abra o PR com a `dev` como base.** Nunca abra PR de uma branch de trabalho direto para a `main`: a `main` só recebe a promoção vinda da `dev`, e o workflow `main-only-from-dev.yml` reprova o resto.
3. **Aguarde as verificações** (build, testes, CodeQL, varredura de segurança) e a revisão.
4. **Funcionalidade nova entra desligada**, atrás de uma [feature flag](Feature-flags).

Mais sobre o caminho até a produção em [CI/CD e fluxo de branches](CI-CD-e-fluxo-de-branches).

## Commits

Padrão **Conventional Commits**, em **português do Brasil**, **um assunto por commit**:

```
tipo(escopo): descrição curta no imperativo ou no presente
```

| Tipo | Quando |
|---|---|
| `feat` | Funcionalidade nova |
| `fix` | Correção de defeito |
| `refactor` | Mudança de código sem mudar comportamento |
| `test` | Testes |
| `docs` | Documentação |
| `ci` | Pipelines e workflows |
| `chore` | Manutenção, dependências, infraestrutura |

Exemplos reais do histórico:

```
feat(mobile): exclusão de conta pelo app e volta à tela após sessão expirada
fix(vagas): trata vaga sem anunciante nas regras de candidatura e moderação
test(mobile): testes de tela do app Android com Appium
ci(dev): remove o deploy da dev no GearHost
```

**Sem atribuição de ferramentas de IA** em commits, PRs, releases, comentários, issues e arquivos do repositório (nada de `Co-Authored-By` de IA, rodapé "gerado com..." ou link de sessão). Isso tem precedência sobre qualquer modelo ou configuração padrão de ferramenta.

## Antes de abrir o PR

```bash
dotnet build
dotnet test tests/Monburan.UnitTests
dotnet test tests/Monburan.ApiTests
```

- Mudou comportamento? **Escreva ou ajuste o teste.** Mudança em endpoint pede teste em `ApiTests`; mudança em regra de negócio, em `UnitTests`.
- Mudou a API usada pelo aplicativo? Confira o teste de contrato (`MobileClientContractTests`).
- Mudou uma tela do aplicativo? Os [testes de tela](Testes#testes-de-tela-do-aplicativo-appium) cobrem os fluxos principais.
- Mudou o banco? Crie uma **migration** e confira o impacto em produção (as migrations rodam no boot). Veja [Modelo de dados](Modelo-de-dados).
- Mexeu em tela do site? Respeite o design system (`DESIGN.md`): há testes de contraste e de tokens.

## Convenções de código

- **Regra de negócio fica em caso de uso** (`Core/UseCases`), que devolve `RequestResult`. Endpoints e telas só orquestram. Veja [Arquitetura](Arquitetura).
- **Nada de segredo no repositório.** Chaves vão para variáveis de ambiente; arquivos `*.publishsettings` e `.env` ficam fora do Git.
- **Identificadores em inglês, textos para o usuário em português.**
- **O aplicativo não acessa o banco**: tudo passa pela API.
- **Nunca confie em identificadores vindos do corpo da requisição para saber quem é a pessoa**: o `candidate_id` e o `advertiser_id` vêm sempre do token (evita acesso a dados de outra pessoa).

## Issues e rótulos

Rótulos usados: `feat`, `fix`, `chore`, `ci`, `test`, `docs`, `mobile`. As issues seguem o modelo:

```
## Contexto
## O que foi implementado  (ou "Critérios de aceite")
```

Cada issue tem um **marco** (*Etapa 1* ou *Etapa 2*) e responsável. Mais em [Gestão e Scrum](Gestao-e-Scrum).

## Ambiente

Passo a passo para rodar o projeto: [Rodar localmente](Rodar-localmente). Configuração e variáveis: [Configuração](Configuracao).
