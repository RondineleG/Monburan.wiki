# Autenticação e segurança

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

Esta página resume o que existe **de fato** no código e na infraestrutura. O documento detalhado do repositório (com o roteiro de restauração) é `docs/SEGURANCA.md`.

## Autenticação

### Na API (JWT)

| Item | Valor |
|---|---|
| Assinatura | HMAC, chave de **pelo menos 32 bytes** (`Jwt:SigningKey`). Validada no boot. |
| Emissor e público | `monburan.api` e `monburan.app` |
| Validade do *access token* | 1 hora |
| Validade do *refresh token* | 30 dias |
| Tolerância de relógio | 1 minuto |

**Claims do *access token*:** `sub`, `email`, `jti`, `iat`, `token_use=access`, papéis (`role`), `candidate_id` ou `advertiser_id` e `user_type` (`candidate` ou `advertiser`). O *refresh token* leva `token_use=refresh` e o `security_stamp`.

**Renovação:** `POST /api/auth/refresh` valida assinatura e validade, exige `token_use=refresh` e **rejeita** se o usuário não existir, estiver inativo ou bloqueado, ou se o `security_stamp` mudou (trocar a senha revoga os tokens antigos).

**Conta inativa:** a cada token validado a API confere se a conta continua ativa (resultado em cache de cerca de 1 minuto). Se não, devolve 401 "Sua sessão expirou ou é inválida. Entre novamente."

**2FA e a API:** a API **não suporta** verificação em duas etapas. Se a conta tem 2FA, o login pela API responde 401 pedindo que a pessoa entre pelo site. Por isso o aplicativo não atende contas com 2FA.

### No site (cookies)

- Cookies `HttpOnly`, `SameSite=Lax` e `Secure` (sempre, fora de Development).
- A sessão é revalidada a cada 2 minutos (`SecurityStamp`), e as chaves de proteção de dados ficam num volume persistente, então um deploy não desloga todo mundo.

### Senhas e bloqueio

| Regra | Valor |
|---|---|
| Tamanho | 10 a 100 caracteres |
| Composição | dígito, letra minúscula e maiúscula (não exige símbolo) |
| Senhas comuns | recusadas (`CommonPasswordValidator`) |
| Bloqueio | 5 erros seguidos bloqueiam a conta por 15 minutos |

### Autorização

| Política | Quem passa |
|---|---|
| `ApiBearer` | Token de acesso válido (API). |
| `CandidateOnly` / `AdvertiserOnly` | Claim `user_type` do perfil. |
| `AdminOnly` | Papel Admin **e** 2FA (exceto em Development). |
| `FeatureManagers` | Admin ou Produto, com 2FA. Abre só `/admin/funcionalidades`. |

O **primeiro administrador** vem de `ADMIN_EMAILS` e só vale com o e-mail confirmado.

## Limite de requisições

Por IP (IPv6 por bloco /64), em memória (funciona com **uma** instância do app). Resposta 429 com `Retry-After`. `/health` é isento.

| Camada | Limite | Onde vale |
|---|---|---|
| Geral | 50 requisições/s por IP, rajada de 100 | Todas as rotas |
| Autenticação | 20 por minuto por IP | `POST` em login, 2FA, código de recuperação, cadastro, esqueci a senha, reenviar confirmação, redefinir senha, e `/api/auth/login`, `/register`, `/refresh`, `/forgot-password`, `/conta/excluir-dados` e `/api/v1/account/delete` |

O 429 do limitador por IP inclui `Retry-After`. No PR #107, a exclusão de conta também conta senhas incorretas no Identity: a quinta já retorna 429 e inicia o bloqueio de 15 minutos, inclusive para a senha correta. Esse 429 de bloqueio não define `Retry-After`.

Os limites sobem para 1000 em Development. As sugestões públicas de vaga têm um limite próprio (veja [Regras de negócio](Regras-de-negocio)).

## Cabeçalhos de segurança

| Cabeçalho | Valor |
|---|---|
| `Content-Security-Policy` | `default-src 'self'`; `script-src 'self'` (**sem** `unsafe-inline` nem `unsafe-eval`); `object-src 'none'`; `base-uri 'self'`; `form-action 'self'`; `frame-ancestors 'none'`; `upgrade-insecure-requests` em HTTPS |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | geolocalização, microfone, câmera, pagamento e USB desligados |
| `Strict-Transport-Security` | fora de Development |

> O `style-src` ainda permite `'unsafe-inline'` (estilos). Só os scripts são estritos. Para observar sem bloquear, `Security:CspReportOnly=true`.

## Proteção de dados (LGPD)

| Tema | O que existe |
|---|---|
| Exclusão de conta | No site (`/conta/excluir-dados`) e no aplicativo (`POST /api/v1/account/delete`). No PR #107, **anonimiza** os perfis e revoga os links antes de apagar o usuário; se a anonimização falhar, interrompe a exclusão. As candidaturas ficam ligadas ao perfil anônimo no histórico das empresas. |
| Exportação | `/conta/dados-pessoais` baixa os dados da pessoa. |
| Imagens de sugestões | O serviço `EvidenceRetentionBackgroundService` apaga, uma vez por dia, as imagens de sugestões **rejeitadas ou duplicadas** com mais de 90 dias. O registro (nome, tamanho, hash) permanece para achar repetidas. No PR #107, a passagem é incremental em memória e as imagens são lidas em fluxo pelo endpoint `AdminOnly`. |
| Links públicos de currículo | O banco guarda só o **SHA-256** do token; resposta com `noindex`. O token sai **mascarado** dos logs do nginx e do app. No PR #107, os links são revogados ao excluir currículo/conta e a consulta recusa perfis excluídos. |
| Identificador de quem sugere | No PR #107, HMAC-SHA256 do IPv4 ou bloco IPv6 /64, com `Submissions:HashKey`; o IP não é gravado em claro na sugestão. Não confundir com o SHA-256 do token do currículo ou da imagem. |
| Provedor de IA | Currículos exigem consentimento do candidato; imagens de sugestões podem ser enviadas pelo moderador após o aviso no formulário público. Veja [Inteligência artificial](Inteligencia-artificial). |

> **Pendente:** a validação jurídica da política de retenção e do tratamento na exclusão de conta ainda não foi feita (`docs/pre-prod.md`).

## Auditoria e logs

- `AdminAuditLog` registra ator, alvo, motivo e detalhes das ações administrativas, **só de acréscimo**. Tela: `/admin/auditoria`.
- Logs com Serilog: console e arquivo diário (50 MB, 7 arquivos). Em produção ficam em um volume.
- Os tokens de `/curriculo/{token}` não aparecem nos logs.

## Segredos e cadeia de suprimentos

| Tema | O que existe |
|---|---|
| Segredos | Chaves de IA só em variáveis `AI_KEY_*` (arquivo `chmod 600`). O CI procura formatos conhecidos de chave nos arquivos versionados. |
| Dependências | Dependabot semanal (NuGet, GitHub Actions, Docker). O CI falha com pacotes NuGet vulneráveis. |
| Análise de código | CodeQL em C#, JavaScript/TypeScript e GitHub Actions. No PR #107, a action do emulador Android está fixada por SHA de commit. |
| Imagem | A imagem publicada leva SBOM e procedência. O contêiner roda **sem root**. |

## Fora de escopo hoje

WAF/CDN, CAPTCHA (o formulário público de sugestão usa campo-isca), monitoramento de queda, Trivy, teste de invasão e revisão jurídica da LGPD.
