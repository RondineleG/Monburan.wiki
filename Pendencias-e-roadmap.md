# Pendências e roadmap

Retrato conferido em **02/11/2026**, com o código e os PRs abertos. As correções validadas no [PR #107](https://github.com/RondineleG/Monburan/pull/107) ainda aguardam integração na `dev`; a promoção [#89](https://github.com/RondineleG/Monburan/pull/89) também continua aberta. Consulte [Estado das entregas](Estado-das-entregas) para commits e evidências.

## Integração e publicação

- Revisar e integrar o PR #107 antes da promoção do #89. Compilação, CI e CodeQL passaram; isso não representa deploy do servidor nem uma release nova do APK.
- Revalidar E2E e testes em emulador na promoção. Os 12 cenários Razor de canais externos não substituem a validação no Android.
- Usar [releases/latest](https://github.com/RondineleG/Monburan/releases/latest) para a última versão publicada, sem deduzir disponibilidade pelo número do `csproj`.

## Issues abertas

Situação no código confrontada com as issues abertas. Responsáveis e andamento de gestão devem ser consultados nas próprias issues e no [board](https://github.com/users/RondineleG/projects/14); trabalho existente no código não fecha a issue automaticamente.

| # | Tema | Situação no código |
|---|---|---|
| [#24](https://github.com/RondineleG/Monburan/issues/24) | Middlewares de segurança e rate limit | Implementados e cobertos por testes. Ainda requerem a revisão e o aceite descritos na issue. |
| [#3](https://github.com/RondineleG/Monburan/issues/3) | E2E com Playwright no CI | O job `e2e` existe. Restam critérios da issue, como trace como artefato e a diferença entre o timeout atual de 30 minutos e os 15 propostos. |
| [#1](https://github.com/RondineleG/Monburan/issues/1) | Scanner de segredos dedicado | Parcial: o job atual procura padrões nos arquivos versionados, mas não substitui `gitleaks`/`trufflehog` com varredura de histórico e relatório. |
| [#8](https://github.com/RondineleG/Monburan/issues/8) | API do anunciante | Os endpoints existem, com algumas diferenças de rotas e verbos em relação à proposta antiga. Conferir os critérios de aceite; as telas de empresa no app continuam pendentes. |
| [#6](https://github.com/RondineleG/Monburan/issues/6) | Notificações em tempo real | Pendente. O SignalR usado pelo Blazor não equivale a um hub de notificações. |
| [#9](https://github.com/RondineleG/Monburan/issues/9) | Cache de listagens de vagas | Pendente. Os caches de conta ativa e flags não implementam cache das listagens. |
| [#10](https://github.com/RondineleG/Monburan/issues/10) | OpenTelemetry | Pendente. Serilog e health checks não substituem tracing distribuído. |
| [#12](https://github.com/RondineleG/Monburan/issues/12) | Arquitetura e contribuição | Wiki e documentos cobrem grande parte do conteúdo; conferir os critérios e caminhos de arquivos pedidos antes de encerrar. |

## Antes da promoção para produção

O [`docs/pre-prod.md` revisado](https://github.com/RondineleG/Monburan/blob/bd6035f665aaff1ead3b9668708008be69987e26/docs/pre-prod.md) é a referência operacional. Itens corrigidos no código e checkboxes de validação no servidor são coisas diferentes; esta revisão não inspecionou a VPS.

| Tema | O que falta confirmar |
|---|---|
| Backup | Destino remoto, chave privada `age` fora da VPS, timer, cópia recuperável e teste real de restauração. O deploy só executa backup quando estiver configurado. |
| Servidor | Sistema com suporte, firewall, SSH, fail2ban, saúde, imagem instalada e permissões do GHCR. |
| Configuração | `JWT_SIGNING_KEY`, `ADMIN_EMAILS`, `REQUIRE_ADMIN_2FA=true`, `ALLOWED_HOSTS`, URL pública e SMTP. No PR #107, acrescentar `SUBMITTER_HASH_KEY` ao `.env` que já existe. |
| Migrations e rollback | Testar as cinco migrations novas numa cópia do banco e preparar backup/restauração. Voltar a imagem não desfaz alterações no esquema. |
| Cobrança | Integrar um meio de pagamento ou concluir a política comercial. O PR #107 já bloqueia a contratação de planos pagos pelo anunciante por padrão fora de Development. |
| Publicação do APK | No PR #107, push e disparo manual exigem sucesso do deploy do mesmo commit. Validar o fluxo real na promoção; os testes rápidos usam respostas falsas do GitHub. |
| LGPD | Revisar juridicamente retenção e exclusão; conferir os termos de retenção/treinamento do provedor de imagens. Revogar links não significa remover fisicamente todo dado do banco ou do armazenamento. |
| Lojas | Conta de desenvolvedor, ficha, política de privacidade e classificação, se a distribuição nas lojas for adotada. |

## Lacunas conhecidas do produto

| Tema | Situação |
|---|---|
| Benefícios de plano | Limite de currículos, impulso, destaque e análises são exibidos, mas não aplicados. Limite de vagas e assistente de currículo são aplicados. |
| Pagamento | Sem gateway. Habilitar `Billing:SelfServicePaidPlans` permite contratar sem cobrança; a chave não integra pagamento. |
| Anual do candidato | O seed/migration define R$ 19,90 no anual e R$ 9,90 no mensal; confirmar a intenção comercial. |
| Transições de candidatura | A empresa pode escolher qualquer situação; falta uma regra de transições de negócio. |
| Moderação de vagas de empresa | Posterior à publicação. Sugestões de vagas externas têm aprovação prévia; são fluxos diferentes. |
| Exclusão de conta | Perfis e currículos têm exclusão lógica; dados de experiência, formação, habilidades, idiomas, PDF original, endereços e notificações não são removidos integralmente por esse fluxo. O nome da empresa é mantido. No PR #107, links públicos são revogados e a leitura pública recusa registros excluídos. |
| Alertas | Avaliados na criação da vaga, sem reavaliação na edição; não incluem vagas externas aprovadas por sugestão e só geram aviso na plataforma. |
| Multi-inquilino | `TenantId` existe, mas o isolamento multi-inquilino não foi implementado. |
| Limites em memória | Os contadores são por processo; não coordenam múltiplas réplicas e reiniciam com a instância. |
| Upgrade de candidato | Só a administração aplica o plano; não existe contratação pelo próprio candidato. |

## Aplicativo

| Tema | Situação |
|---|---|
| Canais externos | Corrigidos no PR #107, com 12 cenários Razor aprovados; aguardam integração e promoção. |
| Empresa | Sem telas para anunciante no app. |
| 2FA | A API recusa login de contas com segundo fator; usar o site. |
| Lojas e iOS | APK no GitHub; iOS gera `.ipa` sem assinatura, sem distribuição oficial. |
| Appium | Há histórico de falhas intermitentes e execução posterior verde. Cache do AVD no PR #107 ainda precisa de evidência em novas execuções de emulador. |
| Reabertura do app | A captura histórica mostrou “Carregando…” enquanto o teste leu o painel; conferir em emulador ou aparelho. |
| Aparelho físico | Sem evidência registrada nesta revisão. |

## Documentação e infraestrutura

- O [PR #103](https://github.com/RondineleG/Monburan/pull/103) foi mesclado: corrigiu o passo a passo do `.env`/JWT e atualizou os guias. O Compose de desenvolvimento ainda não encaminha `APPLY_MIGRATIONS` automaticamente.
- Os fluxogramas atualizados estão no PR #107; a Wiki aponta para esse commit, sem pressupor merge na `dev`.
- As regras declaradas em `.github/workflows/README.md` e `docs/SEGURANCA.md` não substituem a conferência dos rulesets reais do GitHub.
- O Dockerfile não define `HEALTHCHECK` da aplicação; existem endpoints de saúde e conferência no deploy.
- A cobertura configurada inclui só `Monburan.Core`; esta revisão registra testes aprovados, não um percentual de cobertura.
- A antiga referência a `infra/banco-gerenciado` / `docs/PLANO-BANCO-VALKEY.md` não está disponível nas branches remotas atuais nem no código revisado. Recuperar/versionar a proposta antes de citá-la como plano vigente; a infraestrutura atual define PostgreSQL na VPS.
