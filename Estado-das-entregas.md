# Estado das entregas

Retrato conferido em **02/11/2026**. Esta página registra as referências usadas na revisão da Wiki e distingue código integrado, mudanças em revisão e publicação. A Wiki é publicada separadamente do código; editar uma página não faz deploy do produto.

## Referências desta revisão

| Referência | Estado confirmado | O que significa |
|---|---|---|
| [`main` em `7a02bae`](https://github.com/RondineleG/Monburan/tree/7a02bae465a830d212f3abbe61fe400e2e030857) | Branch de publicação | É a origem dos workflows de produção; o commit da branch não comprova sozinho qual imagem está instalada na VPS. |
| [`dev` em `92fa5e8`](https://github.com/RondineleG/Monburan/tree/92fa5e83d6f1c904fc366bdada451ba8bd748a01) | Integração | Contém o trabalho acumulado para a próxima promoção. Não publica o site nem o APK. |
| [PR #89 — `dev` → `main`](https://github.com/RondineleG/Monburan/pull/89) | Aberto | Promoção ainda não mesclada. Deve receber as correções da `dev` e ser revalidado antes da publicação. |
| [PR #107 — correções → `dev`](https://github.com/RondineleG/Monburan/pull/107) | Aberto, head [`bd6035f`](https://github.com/RondineleG/Monburan/tree/bd6035f665aaff1ead3b9668708008be69987e26) | Correções implementadas e validadas; ainda não integradas à `dev` nem promovidas. |
| [Último APK publicado](https://github.com/RondineleG/Monburan/releases/latest) | Release disponível no GitHub | Para baixar o app, usar esse endereço. O número no `csproj` não significa que o APK já foi publicado. |
| VPS em produção | Não inspecionada nesta revisão | Configuração efetiva, backup remoto, restauração, imagem em execução e capacidade do servidor exigem evidência do ambiente. |

As páginas técnicas desta revisão usam o código validado do PR #107 como referência e sinalizam esse escopo no início. As capturas históricas do app e do site não comprovam que uma mudança já chegou à release. Os fluxogramas atualizados apontam para o commit revisado.

## Correções validadas no PR #107

| Tema | Comportamento corrigido |
|---|---|
| Compilação | O teste de concorrência do limitador usa descarte de `TimeSpan` corretamente, sem capturar o parâmetro `int` do `Select`. |
| Links públicos | Excluir currículo ou conta revoga os links. A consulta pública recusa currículo e candidato excluídos, inclusive em links antigos. |
| Moderação | Gravar um rascunho tardio preserva a decisão e seu histórico. Decisões da mesma sugestão são serializadas no PostgreSQL. |
| Canais no app | Site, WhatsApp, e-mail e presencial aparecem no detalhe e na candidatura. Vagas externas não são enviadas como candidatura interna. |
| Exclusão de conta | A quinta senha errada já bloqueia e retorna 429; o teste reflete esse comportamento. A anonimização ocorre antes de apagar o usuário. |
| Publicação manual | O APK só é publicado após sucesso do `deploy-vps` da `main` para o mesmo commit, inclusive no disparo manual. Sem deploy elegível, a publicação é interrompida. |

O PR também inclui validação dos uploads antes da transferência, HMAC do remetente, bloqueio de contratação de planos pagos por padrão, evidências privadas em fluxo, retenção incremental, cache de falhas das flags, action do emulador fixada por commit e remoção do deploy Azure do CI.

## Evidências

| Verificação | Resultado | Evidência |
|---|---|---|
| Testes unitários | 1.315 passaram | Execução local do snapshot `bd6035f`; repetidos pelo CI. |
| Testes de API | 277 passaram | Incluem exclusão, links antigos e preservação da moderação. |
| Integração | 63 passaram | PostgreSQL real por Testcontainers, incluindo decisões concorrentes. |
| Telas mobile sem emulador | 12 cenários passaram | Componentes Razor reais, quatro canais externos, com HTTP falso. |
| Bloqueio de publicação | 6 cenários passaram | Sucesso, falha, job ignorado, job ausente, run ausente e timeout. Sem publicar uma release real. |
| CI/CD | Aprovado | [Run 227](https://github.com/RondineleG/Monburan/actions/runs/41450479445), incluindo compilação Android. |
| CodeQL | Aprovado | [Run 155](https://github.com/RondineleG/Monburan/actions/runs/41450479473). |
| Appium no PR #107 | Não executado | O workflow é de PR para `main` ou disparo manual; os cenários Razor não substituem o emulador. |
| E2E do site no PR #107 | Não executado | O job é de PR para `main` ou disparo manual. O [CI do PR #89](https://github.com/RondineleG/Monburan/actions/runs/41441028881) é uma evidência anterior, em outro commit. |

Total local do snapshot: **1.655 testes** unitários, de API e de integração, além dos 18 cenários rápidos. Contagens são evidências de uma execução, não valores permanentes da branch.

## Próxima promoção

1. Revisar e integrar o PR #107 na `dev`.
2. Revalidar o PR #89, incluindo E2E, ensaio do APK e testes em emulador conforme as verificações configuradas.
3. Conferir backup, restauração, configuração e migrations em [Produção e backup](Producao-e-backup).
4. Promover a `dev` para a `main`; conferir o deploy e a release efetivamente publicados.
5. Atualizar esta página com os novos commits e evidências. Usar `releases/latest` para o download do app.

Pendências comerciais, jurídicas, de infraestrutura e do produto permanecem em [Pendências e roadmap](Pendencias-e-roadmap).
