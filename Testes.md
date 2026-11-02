# Testes

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

O projeto tem cinco projetos de teste na solução, do mais barato ao mais caro. Documento de estratégia no repositório: `TEST_STRATEGY.md`.

| Camada | Projeto | Ferramentas | O que valida | Tamanho |
|---|---|---|---|---|
| **Unitários** | `Monburan.UnitTests` | xUnit, NSubstitute, FluentAssertions | Casos de uso, validações, regras de domínio, mapeadores, serviços, cliente e sessão do aplicativo, guardas de CSS e contraste, paridade de tokens com o app | 1.315 passando no snapshot do PR #107 (02/11/2026) |
| **Integração** | `Monburan.IntegrationTests` | xUnit, Testcontainers (PostgreSQL 16 real) | Repositórios, migrations e serviços contra um banco de verdade | 63 passando no mesmo snapshot |
| **API** | `Monburan.ApiTests` | `WebApplicationFactory` com EF InMemory em Development | Os endpoints de ponta a ponta: login e renovação de token, vagas, candidaturas, arquivos, assinaturas, limites de requisição, CSP, feature flags, administração e o **contrato consumido pelo aplicativo** | 277 passando no mesmo snapshot |
| **E2E do site** | `Monburan.E2ETests` | Playwright (Chromium) | Fluxos do site: público, candidato, empresa, administração, CSP e varredura de rotas | Conferir no run da promoção; não reexecutados nesta revisão |
| **Telas do aplicativo** | `Monburan.MobileUiTests` | Appium 3 + UiAutomator2, xUnit | O aplicativo Android real, em emulador | 24 |

Fora da solução há também `tests/ux-smoke` (Playwright que captura todas as telas, por papel, nos dois temas e mede contraste, texto pequeno e overflow) e `tests/ux-mobile-preview` (roda as telas reais do app no navegador e, no PR #107, oferece uma verificação de 12 cenários com HTTP falso).

> Evidência: commit [`bd6035f`](https://github.com/RondineleG/Monburan/commit/bd6035f665aaff1ead3b9668708008be69987e26), [CI aprovado](https://github.com/RondineleG/Monburan/actions/runs/41450479445) e [CodeQL aprovado](https://github.com/RondineleG/Monburan/actions/runs/41450479473). **1.655 testes** unitários, de API e integração passaram localmente. As contagens são desta execução, não uma promessa fixa para a branch; cada `[InlineData]` conta como um cenário.

## Como rodar

```bash
dotnet test tests/Monburan.UnitTests
dotnet test tests/Monburan.ApiTests
dotnet test tests/Monburan.IntegrationTests          # precisa de Docker
```

### Verificações rápidas do app e da publicação

Disponíveis no PR #107 e executadas pelo CI, sem servidor, navegador nem emulador:

```bash
dotnet run --project tests/ux-mobile-preview/ux-mobile-preview.csproj --configuration Release -- --verify-external-applications
bash .github/scripts/tests/wait-for-server-deploy.sh
```

- **12 cenários mobile:** site, WhatsApp, e-mail e presencial, no detalhe com e sem sessão e na candidatura com sessão. Renderizam os componentes reais; o HTTP falso recusa chamadas indevidas a currículos ou candidaturas internas.
- **6 cenários de publicação:** sucesso, falha, job ignorado, job ausente, run ausente e timeout. O teste usa respostas falsas do GitHub e não publica nada.
- **Regressões de dados:** links de currículos/perfis excluídos, revogação, rascunho tardio preservando moderação e decisões concorrentes em PostgreSQL.

Essas verificações não substituem Appium, abertura de links no Android, assinatura do APK nem teste em aparelho físico.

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
dotnet test tests/Monburan.UnitTests --collect:"XPlat Code Coverage" --settings tests/coverlet.runsettings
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

# Prepare o .env com JWT_SIGNING_KEY e DB_NAME conforme Rodar localmente antes de subir o banco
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

- **Histórico:** quatro execuções registradas tiveram 22, 23, 23 e 22 aprovações em 24 testes, com falhas variando entre as rodadas. Há evidências de problemas de partida, WebView, túnel e testes; isso não permite presumir que toda falha futura seja infraestrutura.
- **Execução posterior:** o [run 21 de Mobile UI](https://github.com/RondineleG/Monburan/actions/runs/41441029162), no commit da `dev` `92fa5e8`, concluiu com sucesso. Uma rodada verde não demonstra estabilidade definitiva.
- **PR #107:** compilação Android, 12 cenários Razor e CI passaram; a suíte Appium não foi reexecutada nesse PR para a `dev`. O cache do AVD e a action fixada por commit ainda precisam acumular evidência em emulador.
- **Ponto em aberto:** logo depois de **reabrir o app**, a tela física mostra "Carregando…" enquanto o teste lê o painel já carregado. Precisa de checagem manual.
- Os testes usam o APK **Debug**, não o Release assinado, e não rodam em aparelho físico.
- O registro completo das execuções, com o teste que falhou em cada uma e as capturas de tela, está na pasta `docs/evidencias/` do repositório.

## No CI

| Job | O que roda |
|---|---|
| `build-and-test` | Unitários, integração (com Testcontainers) e API, com cobertura; no PR #107, também as 12 verificações Razor e seis da publicação. |
| `e2e` | Playwright, **só em PR para a `main`** (e disparo manual), com uma retentativa. |
| `mobile-ui` | Appium, só em PR para a `main` e disparo manual. |

Detalhes em [CI/CD e fluxo de branches](CI-CD-e-fluxo-de-branches).
