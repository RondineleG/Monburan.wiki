# Testes

O projeto tem cinco projetos de teste na solução, do mais barato ao mais caro. Documento de estratégia no repositório: `TEST_STRATEGY.md`.

| Camada | Projeto | Ferramentas | O que valida | Tamanho |
|---|---|---|---|---|
| **Unitários** | `Monburan.UnitTests` | xUnit, NSubstitute, FluentAssertions | Casos de uso, validações, regras de domínio, mapeadores, serviços, cliente e sessão do aplicativo, guardas de CSS e contraste, paridade de tokens com o app | 1.286 testes passando (medido em 29/10/2026) |
| **Integração** | `Monburan.IntegrationTests` | xUnit, Testcontainers (PostgreSQL 16 real) | Repositórios, migrations e serviços contra um banco de verdade | 57 |
| **API** | `Monburan.ApiTests` | `WebApplicationFactory` com EF InMemory em Development | Os endpoints de ponta a ponta: login e renovação de token, vagas, candidaturas, arquivos, assinaturas, limites de requisição, CSP, feature flags, administração e o **contrato consumido pelo aplicativo** | 266 passando (29/10/2026) |
| **E2E do site** | `Monburan.E2ETests` | Playwright (Chromium) | Fluxos do site: público, candidato, empresa, administração, CSP e varredura de rotas | cerca de 99 |
| **Telas do aplicativo** | `Monburan.MobileUiTests` | Appium 3 + UiAutomator2, xUnit | O aplicativo Android real, em emulador | 24 |

Fora da solução há também `tests/ux-smoke` (Playwright que captura todas as telas, por papel, nos dois temas e mede contraste, texto pequeno e overflow) e `tests/ux-mobile-preview` (roda as telas do app no navegador, com a API ou com dados falsos).

> Os números de `TEST_STRATEGY.md` (1276 e 256) divergem um pouco dos medidos acima. As contagens variam conforme o que se conta (cada `[InlineData]` vira um caso de teste).

## Como rodar

```bash
dotnet test tests/Monburan.UnitTests
dotnet test tests/Monburan.ApiTests
dotnet test tests/Monburan.IntegrationTests          # precisa de Docker
```

### E2E do site

```bash
# Com o app no ar em Development (http://localhost:5095)
cd tests/Monburan.E2ETests
dotnet build
pwsh bin/Debug/net10.0/playwright.ps1 install
dotnet test
```

O teste confere o `/health` antes de começar; o endereço vem de `E2E_BASE_URL`.

### Cobertura

```bash
dotnet test --collect:"XPlat Code Coverage" --settings tests/coverlet.runsettings
```

A cobertura inclui **só o `Monburan.Core`** (Web, Mobile.Shared e Mobile não entram). O CI gera um relatório HTML como artefato. O percentual não está registrado em nenhum documento.

## Testes de tela do aplicativo (Appium)

Abrem o APK **Debug** num emulador Android, entram na WebView do Blazor Hybrid e usam seletores CSS, como um teste de navegador.

| Classe | Testes | O que cobre |
|---|---|---|
| `AuthFlowTests` | 5 | Boas-vindas, login com senha errada e correta, sessão que sobrevive a fechar e reabrir, sair da conta |
| `RegisterFlowTests` | 5 | Criar conta, senhas diferentes, formulário vazio, senha curta, login com campos vazios |
| `AccountFlowTests` | 6 | Excluir conta (com a senha, sem senha, cancelando), navegação inferior, tema, filtro por modalidade |
| `ApplyFlowTests` | 3 | Candidatar-se e conferir na lista, vagas salvas, lista de candidaturas |
| `ResumeFlowTests` | 3 | Criar currículo, título vazio, título curto |
| `JobsFlowTests` | 2 | Lista e detalhe de vagas, busca sem resultado |

Cada teste apaga os dados do app e cria uma conta de candidato nova pela API: não há ordem entre os testes nem massa fixa. Sem `MOBILE_UI=1` eles são **pulados**, então `dotnet test` da solução continua verde em máquinas sem Android.

### Rodar localmente

```bash
npm install --global appium@3.9.0
appium driver install uiautomator2@8.7.3
appium --allow-insecure=uiautomator2:chromedriver_autodownload      # deixe rodando

docker compose up -d postgres
APPLY_MIGRATIONS=true dotnet run --project src/Monburan.Web         # API em :5095
dotnet build src/Monburan.Mobile -f net10.0-android -c Debug -p:EmbedAssembliesIntoApk=true
adb reverse tcp:5095 tcp:5095                                       # com o emulador ligado

MOBILE_UI=1 MOBILE_APK=src/Monburan.Mobile/bin/Debug/net10.0-android/com.monburan.app-Signed.apk \
  dotnet test tests/Monburan.MobileUiTests
```

Variáveis: `MOBILE_UI`, `MOBILE_APK`, `APPIUM_URL` (padrão `http://127.0.0.1:4723/`), `MOBILE_API_URL` (padrão `http://127.0.0.1:5095/`), `MOBILE_DEVICE`. Requisitos: JDK 17, Android SDK com emulador, Node 20 ou superior e o workload `maui-android`.

### No CI

O workflow `mobile-ui.yml` sobe PostgreSQL, a API com a massa de demonstração, o APK Debug, o Appium e um emulador Android 14. Roda em PR para a `main` e por disparo manual (*Actions → Mobile UI (Appium) → Run workflow*).

### Estado e limitações

- **A suíte ainda não é estável no emulador do CI.** Nas quatro execuções com os 24 testes passaram 22, 23, 23 e 22. O teste que falha muda a cada rodada. Nenhuma falha foi defeito de tela do aplicativo: foram partida a frio, WebView ou túnel perdidos e erros dos próprios testes (já corrigidos).
- **Ponto em aberto:** logo depois de **reabrir o app**, a tela física mostra "Carregando…" enquanto o teste lê o painel já carregado. Precisa de checagem manual.
- Os testes usam o APK **Debug**, não o Release assinado, e não rodam em aparelho físico.
- O registro completo das execuções, com o teste que falhou em cada uma e as capturas de tela, está em `docs/evidencias/mobile-ui-etapa2.md` no repositório.

## No CI

| Job | O que roda |
|---|---|
| `build-and-test` | Unitários, integração (com Testcontainers) e API, com cobertura. |
| `e2e` | Playwright, **só em PR para a `main`** (e disparo manual), com uma retentativa. |
| `mobile-ui` | Appium, só em PR para a `main` e disparo manual. |

Detalhes em [CI/CD e fluxo de branches](CI-CD-e-fluxo-de-branches).
