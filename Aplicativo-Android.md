# Aplicativo Android

Aplicativo **.NET MAUI Blazor Hybrid** para o **candidato**. Pacote `com.monburan.app`, código em `src/Monburan.Mobile` (telas e plataforma) e `src/Monburan.Mobile.Shared` (rede e sessão).

| | |
|---|---|
| **Versão no código** | 1.6.0 (build 6) |
| **Última release publicada** | [v1.5.0](https://github.com/RondineleG/Monburan/releases/tag/v1.5.0). A 1.6.0 sai quando a `dev` for promovida para a `main`. |
| **Android mínimo** | 7.0 (API 24) |
| **iOS** | O projeto aceita iOS (só compila em macOS) e há uma esteira que gera um `.ipa` **sem assinatura**; não há distribuição. |

## O que o aplicativo faz

| Tela | Rota | Para que serve |
|---|---|---|
| Início | `/` | Boas-vindas, ou "Continue sua jornada" com o progresso do perfil e vagas recomendadas. |
| Oportunidades | `/jobs`, `/jobs/{id}` | Busca com filtros de modalidade e detalhe da vaga, com salvar. |
| Candidatar-se | `/apply/{id}` | Escolhe o currículo, escreve uma mensagem e confirma. |
| Candidaturas | `/applications` | Três abas: candidaturas, vagas salvas e alertas. |
| Avisos | `/notifications` | Notificações. |
| Perfil | `/profile` | Dados pessoais, **sair da conta** e **excluir a conta**. |
| Perfil de carreira | `/career-profile` | Cargo, local, modalidade e salário desejados. |
| Currículos | `/resumes`, `/resumes/new`, `/resumes/{id}`, `/resumes/{id}/edit` | Lista (com envio de PDF), criação, detalhe (com melhoria por IA) e edição. |
| Plano | `/plans` | Só leitura: o plano atual e os planos para empresas. |
| Entrar, criar conta, esqueci a senha | `/login`, `/register`, `/forgot-password` | Acesso. O cadastro cria sempre uma conta de **candidato**. |

A **barra inferior** tem cinco destinos: Início, Vagas, Candidaturas, Avisos (com contador de não lidos) e Perfil. O botão de tema fica no cabeçalho.

### Capturas do aplicativo

Capturadas pelos [testes de tela](Testes#testes-de-tela-do-aplicativo-appium) em um emulador Android 14.

| Boas-vindas | Painel | Lista de vagas |
|---|---|---|
| ![Boas-vindas](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/01-boas-vindas.png) | ![Painel](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/03-painel-apos-login.png) | ![Vagas](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/08-lista-de-vagas.png) |

| Detalhe da vaga | Candidatura enviada | Vagas salvas |
|---|---|---|
| ![Detalhe](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/09-detalhe-da-vaga.png) | ![Candidatura](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/13-candidatura-enviada.png) | ![Salvas](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/14-vagas-salvas.png) |

| Currículo criado | Exclusão de conta | Tema claro |
|---|---|---|
| ![Currículo](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/15-curriculo-criado.png) | ![Exclusão](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/16-confirmacao-exclusao-de-conta.png) | ![Tema claro](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/evidencias/mobile-ui/17-tema-alternado.png) |

## O que o aplicativo **não** faz

- Não tem telas de **empresa** (vagas, candidaturas recebidas, painel, assinatura, logo) nem de administração. A API já oferece os endpoints de empresa, mas o aplicativo não os usa.
- Não suporta contas com **2FA**: a API recusa o login e pede para entrar pelo site.
- Não faz upgrade de plano (a tela de plano é só leitura).
- Não tem links públicos de currículo (existem só no site).
- Não está nas lojas.

## Como o aplicativo fala com a API

- Clientes HTTP tipados (`MonburanApiClient` e `AuthApiClient`). Em **Debug** apontam para `http://127.0.0.1:5095/` (use `adb reverse tcp:5095 tcp:5095`); em **Release**, para `https://monburan.com.br/`.
- **Sessão:** o `TokenService` guarda o par de tokens no **SecureStorage** do aparelho (KeyStore no Android). Quando uma chamada volta 401, ele tenta renovar **uma vez** e repete a chamada.
  - Renovação recusada: a sessão é limpa e o app mostra "Sua sessão expirou", levando ao login. Depois de entrar, a pessoa **volta à tela em que estava**.
  - Falha temporária (sem rede, tempo esgotado, 5xx): a sessão **é mantida**.
- **Sem internet:** as telas mostram "Sem conexão" com "Tentar novamente".
- **Exclusão de conta:** em Perfil, pede a senha e uma confirmação em diálogo, e chama `POST /api/v1/account/delete`.
- **Feature flags:** o app busca `GET /api/v1/features` ao abrir e a cada login ou logout; offline mantém a última lista. Veja [Feature flags](Feature-flags).

## Compilar e rodar

```bash
dotnet workload install maui-android
adb reverse tcp:5095 tcp:5095                      # API local
dotnet build src/Monburan.Mobile -f net10.0-android -c Debug -t:Run
```

Passo a passo completo em [Rodar localmente](Rodar-localmente#aplicativo-android).

## Publicar uma versão

1. Em um PR para a `dev`, suba `ApplicationDisplayVersion` e `ApplicationVersion` em `src/Monburan.Mobile/Monburan.Mobile.csproj`.
2. O PR da `dev` para a `main` roda o `android-release.yml` em ensaio (compila, assina e confere; o APK fica como artefato).
3. No merge, o workflow lê a versão do arquivo e cria a tag e a release `v<versão>` com `Monburan-v<versão>.apk`. Se a tag já existir, não republica.

O APK é assinado com a chave do projeto, guardada nos *secrets* do GitHub. A esteira confere que o certificado é o mesmo da release anterior, para que as atualizações funcionem por cima da versão instalada.

## Observações técnicas

- O manifesto de Release mantém `allowBackup=true`.
- O tráfego sem TLS só é liberado em Debug (`network_security_config`).
- A tela do app é uma WebView; por isso os testes de tela usam seletores CSS e só funcionam com o APK **Debug** (a WebView só é depurável nele).
