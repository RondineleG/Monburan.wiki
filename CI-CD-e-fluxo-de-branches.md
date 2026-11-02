# CI/CD e fluxo de branches

![Fluxo de entrega](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/fluxogramas/fluxo-entrega.png)

## Branches

| Branch | Papel |
|---|---|
| `dev` | Base de todo PR de trabalho. Recebe o dia a dia. |
| `main` | **Só recebe PR vindo da `dev`** (promoção). É dela que sai tudo o que vai ao ar. |
| Branches de trabalho | Criadas **a partir da `dev` atualizada** (`feat/...`, `fix/...`, `docs/...`, `ci/...`, `test/...`). |

O workflow `main-only-from-dev.yml` reprova o PR para a `main` que não venha da `dev` (ou que venha de fork).

> **Nada é publicado a partir da `dev`.** APK, iOS e imagem Docker só publicam no push na `main`. Enquanto a `dev` não é promovida, a versão em produção continua a antiga.

## Workflows

| Workflow | Quando roda | O que faz |
|---|---|---|
| `ci-cd.yml` | Push e PR em `main` e `dev`; manual | `build-and-test` (build Release, unitários, integração e API com cobertura). `e2e` (Playwright) **só em PR para a `main`**. `security-scan` (procura formatos de chave nos arquivos e pacotes NuGet vulneráveis). |
| `codeql.yml` | Push e PR em `main` e `dev`; toda segunda; manual | Análise de código em C#, JavaScript/TypeScript e GitHub Actions. |
| `docker-ghcr.yml` | Push na `main` com mudança em `src/**` ou `infra/vps/**`; manual; disparado pelo rebuild semanal | Constrói e publica a imagem no GHCR (com SBOM e procedência) e **faz o deploy na VPS**. |
| `rebuild-semanal.yml` | Segunda-feira, 03:00 (Brasília); manual | Dispara o `docker-ghcr.yml` para renovar a imagem base. |
| `android-release.yml` | PR e push na `main` com mudança em `Mobile`, `Mobile.Shared` ou `Core`; manual | Compila, assina e confere o APK. No push, cria a release `v<versão>`. |
| `ios-build.yml` | Igual ao Android | Gera uma captura em simulador e um `.ipa` **sem assinatura**, anexado à mesma release. |
| `mobile-ui.yml` | PR para a `main`; manual | Testes de tela do aplicativo em emulador (Appium). |
| `infra-scripts.yml` | Mudanças em `infra/vps/**` na `main`; manual | ShellCheck e testes de fumaça dos scripts da VPS. |
| `main-only-from-dev.yml` | PR para a `main` | Garante que o PR vem da `dev`. |

Há ainda o **Dependabot** (toda segunda, 06:00 em São Paulo, sempre com `dev` como base): pacotes NuGet (atualizações menores e de correção agrupadas), GitHub Actions, imagens Docker e o compose da VPS.

### Segredos necessários

Só os nomes, nunca os valores. Ficam nos *secrets* do GitHub.

| Para | Segredos |
|---|---|
| Assinar o APK | `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_ALIAS`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_PASSWORD` |
| Deploy na VPS (ambiente `prod`) | `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`, `VPS_HOST`, `VPS_USER` |
| Deploy no Azure (opcional, só com a variável `AZURE_RESOURCE_GROUP`) | `AZURE_CREDENTIALS`, `AZURE_WEBAPP_PUBLISH_PROFILE`, `JWT_SIGNING_KEY` |

O iOS não usa segredo (não há conta Apple). Sem a *keystore*, o workflow do Android **falha de propósito** ao publicar, para não gerar um APK com chave de depuração que ninguém conseguiria atualizar.

## Do código ao ar

1. **Branch de trabalho** a partir da `dev`, com commits no padrão (veja [Como contribuir](Como-contribuir)).
2. **PR para a `dev`**: roda build, testes (sem E2E) e varredura de segurança. Revisão e merge.
3. **PR da `dev` para a `main`** (promoção): roda também o E2E, o ensaio do APK, o `mobile-ui` e a verificação de origem.
4. **Merge na `main`** dispara:
   - a release do aplicativo (se a versão do `csproj` for nova);
   - a imagem no GHCR e o **deploy na VPS**, que roda as migrations novas no boot.

### Deploy da web

O job `deploy-vps` envia `infra/vps` por SSH e roda o `deploy.sh`: faz backup, cria uma tag de rollback (mantém 3), baixa a imagem, reinicia e espera o `/health`. O *rollback* volta a imagem, **mas não desfaz migrations**. Veja [Produção e backup](Producao-e-backup).

### Versão do aplicativo

O número vem do `src/Monburan.Mobile/Monburan.Mobile.csproj` (`ApplicationDisplayVersion` e `ApplicationVersion`). Se a tag `v<versão>` já existe, o workflow não republica. Para lançar uma nova versão, suba a versão em um PR para a `dev`. Passo a passo em [Aplicativo Android](Aplicativo-Android#publicar-uma-versão).

## Proteções e regras

- A descrição de regras de proteção da branch está em `.github/workflows/README.md` e em `docs/SEGURANCA.md`; as duas divergem sobre exigir aprovação de revisão, então vale conferir as configurações reais do repositório.
- Funcionalidade nova entra atrás de [feature flag](Feature-flags).
- O `mobile-ui` e o `e2e` aparecem como verificações do PR para a `main`. O `mobile-ui` ainda é instável (veja [Testes](Testes#estado-e-limitações)); se virar verificação obrigatória, uma rodada ruim pode bloquear a promoção, e reexecutar costuma resolver.
