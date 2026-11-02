# CI/CD e fluxo de branches

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

![Fluxo de entrega](https://raw.githubusercontent.com/RondineleG/Monburan/bd6035f665aaff1ead3b9668708008be69987e26/docs/fluxogramas/fluxo-entrega.png)

## Branches

| Branch | Papel |
|---|---|
| `dev` | Base de todo PR de trabalho. Recebe o dia a dia. |
| `main` | **Só recebe PR vindo da `dev`** (promoção). É dela que sai tudo o que vai ao ar. |
| Branches de trabalho | Criadas **a partir da `dev` atualizada** (`feat/...`, `fix/...`, `docs/...`, `ci/...`, `test/...`). |

O workflow `main-only-from-dev.yml` reprova o PR para a `main` que não venha da `dev` (ou que venha de fork).

> **Nada é publicado a partir da `dev`.** APK, iOS e imagem Docker publicam somente na `main`, por push ou pelos disparos manuais previstos nos workflows. PRs fazem validação e ensaio, sem publicar. Enquanto a `dev` não é promovida, a versão em produção continua a antiga.

## Workflows

| Workflow | Quando roda | O que faz |
|---|---|---|
| `ci-cd.yml` | Push e PR em `main` e `dev`; manual | `build-and-test` (build Release, unitários, integração e API com cobertura; no PR #107, também 12 cenários Razor do app e seis do bloqueio de publicação). `e2e` (Playwright) **só em PR para a `main`**. `security-scan` (procura formatos de chave nos arquivos e pacotes NuGet vulneráveis). |
| `codeql.yml` | Push e PR em `main` e `dev`; toda segunda; manual | Análise de código em C#, JavaScript/TypeScript e GitHub Actions. |
| `docker-ghcr.yml` | Push na `main` com mudança em `src/**`, `infra/vps/**` ou no próprio workflow; manual; disparado pelo rebuild semanal | Constrói e publica a imagem no GHCR (com SBOM e procedência) e **faz o deploy na VPS**. |
| `rebuild-semanal.yml` | Segunda-feira, 03:00 (Brasília); manual | Dispara o `docker-ghcr.yml` para renovar a imagem base. |
| `android-release.yml` | PR e push na `main` com mudança em `Mobile`, `Mobile.Shared`, `Core`, no workflow ou no script de conferência do deploy; manual | Compila, assina e confere o APK. No fluxo do PR #107, publicação por push ou manual só segue após o deploy do mesmo commit na `main` ter sucesso; cria a release `v<versão>`. |
| `ios-build.yml` | PR e push na `main` com mudanças em `Mobile`, `Mobile.Shared`, `Core` ou no próprio workflow; manual | Gera uma captura em simulador e um `.ipa` **sem assinatura**, anexado à mesma release. |
| `mobile-ui.yml` | PR para a `main`; manual | Testes de tela do aplicativo em emulador (Appium). No PR #107, action fixada por commit e snapshot do AVD em cache. |
| `infra-scripts.yml` | Push e PR para a `main` com mudanças em `infra/vps/**` ou no próprio workflow; manual | ShellCheck e testes de fumaça dos scripts da VPS. |
| `main-only-from-dev.yml` | PR para a `main` | Garante que o PR vem da `dev`. |

Há ainda o **Dependabot** (toda segunda, 06:00 em São Paulo, sempre com `dev` como base): pacotes NuGet (atualizações menores e de correção agrupadas), GitHub Actions, imagens Docker e o compose da VPS.

### Segredos necessários

Só os nomes, nunca os valores. Ficam nos *secrets* do GitHub.

| Para | Segredos |
|---|---|
| Assinar o APK | `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_ALIAS`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_PASSWORD` |
| Deploy na VPS (ambiente `prod`) | `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`, `VPS_HOST`, `VPS_USER` |


No código revisado do PR #107, o `ci-cd.yml` só valida: o deploy Azure foi removido. O deploy do servidor é o `docker-ghcr.yml` → `deploy-vps`, na VPS.

O iOS não usa segredo (não há conta Apple). Sem a *keystore*, o workflow do Android **falha de propósito** ao publicar, para não gerar um APK com chave de depuração que ninguém conseguiria atualizar.

## Do código ao ar

1. **Branch de trabalho** a partir da `dev`, com commits no padrão (veja [Como contribuir](Como-contribuir)).
2. **PR para a `dev`**: roda build, testes (sem E2E) e varredura de segurança. Revisão e merge.
3. **PR da `dev` para a `main`** (promoção): roda também o E2E, o ensaio do APK, o `mobile-ui` e a verificação de origem.
4. **Merge na `main`** dispara:
   - o build do aplicativo (se os filtros de caminhos forem atendidos);
   - a imagem no GHCR e o **deploy na VPS**, que roda as migrations novas no boot;
   - no fluxo corrigido do PR #107, a release do aplicativo espera o deploy do mesmo commit terminar com sucesso e exige uma versão ainda não publicada.

### Deploy da web

O job `deploy-vps` envia `infra/vps` por SSH e roda o `deploy.sh`: executa o backup se `backup.sh` e `backup.env` estiverem configurados (e não houver `--no-backup`), cria uma tag de rollback (mantém 3), baixa a imagem, reinicia e espera o `/health`. O *rollback* volta a imagem, **mas não desfaz migrations**; incompatibilidade com o esquema novo exige restauração planejada do backup do banco. Veja [Produção e backup](Producao-e-backup).

### Versão do aplicativo

O número vem do `src/Monburan.Mobile/Monburan.Mobile.csproj` (`ApplicationDisplayVersion` e `ApplicationVersion`). Se a tag `v<versão>` já existe, o workflow não republica. Para lançar uma nova versão, suba a versão em um PR para a `dev`. Passo a passo em [Aplicativo Android](Aplicativo-Android#publicar-uma-versão).

### Recuperar uma publicação manual do APK

No PR #107, a mesma verificação se aplica a `workflow_dispatch`: procura um run do `docker-ghcr.yml` na `main` para o SHA exato, seja de push ou manual. Se não existir, execute o workflow do servidor nesse commit antes de tentar publicar o APK. A conferência espera o run terminar e exige sucesso do job `deploy-vps`; ausência de job, falha, cancelamento, job ignorado ou timeout impedem a release. Veja [Aplicativo Android](Aplicativo-Android#publicar-uma-versão).

## Proteções e regras

- A descrição de regras de proteção da branch está em `.github/workflows/README.md` e em `docs/SEGURANCA.md`; as duas divergem sobre exigir aprovação de revisão, então vale conferir as configurações reais do repositório.
- Funcionalidade nova entra atrás de [feature flag](Feature-flags).
- O `mobile-ui` e o `e2e` aparecem como verificações do PR para a `main`. Há histórico de instabilidade no `mobile-ui` (veja [Testes](Testes#estado-e-limitações)); uma falha deve ser investigada pelos logs e artefatos antes de atribuí-la ao emulador ou reexecutar.
