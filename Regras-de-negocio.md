# Regras de negócio

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

Conferidas no código (casos de uso em `src/Monburan.Core/UseCases`). Onde a documentação antiga diz outra coisa, vale o que está aqui.

## Perfis e permissões

| Perfil | Como é identificado | Pode |
|---|---|---|
| **Visitante** | sem login | Listar e ver vagas, registrar visualização, ver planos, enviar [sugestão de vaga](#sugestões-de-vagas), abrir link público de currículo, consultar `/api/v1/features`. |
| **Candidato** | claim `user_type=candidate` | Candidatar-se, acompanhar candidaturas, gerenciar currículos (inclusive importar PDF), perfil profissional, alertas, vagas salvas e recomendadas, links públicos de currículo, notificações, IA de currículo (plano com assistente), excluir a conta. |
| **Empresa** | claim `user_type=advertiser` | CRUD das próprias vagas, pausar e reativar, ver e mudar o andamento das candidaturas, logo e perfil, trocar de plano, painel. |
| **Admin** | papel `Admin` **e** 2FA | Moderar vagas, decidir sugestões, gerir contas, provedores de IA, auditoria, empresas e candidatos, feature flags. |
| **Produto** | papel `Produto` e 2FA | Só `/admin/funcionalidades` (flags e grupos). |

Não há papel de moderador separado: quem modera é o **Admin**. A gestão administrativa usa telas Blazor, sem API REST de CRUD administrativo. O PR #107 acrescenta um endpoint HTTP autorizado para baixar as imagens privadas da moderação.

### Gestão de contas pela administração

Inativar e reativar, desbloquear (após erros de senha), confirmar e-mail, revogar sessões, redefinir o 2FA, conceder ou revogar os papéis Admin e Produto e aplicar um plano. Todas as ações vão para a auditoria.

## Planos e assinaturas

Valores do código (`SeedData` e migrations):

| Plano | Público | Período | Preço | Vagas ativas | Currículos | Impulso | Destaque | Análises | IA |
|---|---|---|---|---|---|---|---|---|---|
| Free | Empresa | — | R$ 0 | 5 | 5 | não | não | não | não |
| Premium | Empresa | Mensal | R$ 12,90 | 10 | 25 | sim | sim | não | não |
| Enterprise | Empresa | Mensal | R$ 49,90 | ilimitado | ilimitado | sim | sim | sim | não |
| Premium Anual | Empresa | Anual | R$ 129,00 | 10 | 25 | sim | sim | não | não |
| Enterprise Anual | Empresa | Anual | R$ 499,00 | ilimitado | ilimitado | sim | sim | sim | não |
| Free | Candidato | — | R$ 0 | — | 3 | não | não | não | não |
| Premium | Candidato | Mensal | R$ 9,90 | — | ilimitado | não | não | não | **sim** |
| Premium Anual | Candidato | Anual | R$ 19,90 | — | ilimitado | não | não | não | **sim** |

### O que de fato é aplicado

| Benefício | Situação |
|---|---|
| **Limite de vagas ativas** | **Aplicado.** Ao criar uma vaga ou reativar uma pausada ou vencida, o sistema conta as vagas ativas da empresa. Sem assinatura ativa vale o plano Free. Ao exceder: erro 400 "Seu plano X permite até N vagas ativas...". |
| **Assistente de IA** | **Aplicado.** A melhoria de currículo exige assinatura ativa de candidato com o benefício. |
| Limite de currículos, impulso, destaque e análises | **Só exibidos** na página de planos. O código não os aplica hoje. |

### Upgrade e cancelamento

- O upgrade é **só para empresas**. No PR #107, um plano com preço maior que zero só pode ser ativado pelo próprio anunciante se `Billing:SelfServicePaidPlans=true`; o padrão é `false` fora de Development. A regra vale no site e na API.
- Enquanto não houver cobrança, a tela mostra “Em breve” para os planos pagos. Uma troca permitida cancela a assinatura anterior e cria a nova numa transação (validade de 1 mês ou 1 ano; o Free não expira).
- **Não existe integração com meio de pagamento.** Em Development a contratação paga vem habilitada para demonstração e testes; o registro usa `manual_{método}`. Isso não representa confirmação de pagamento.
- O cancelamento volta o plano ativo para Free.
- O **candidato não tem fluxo de upgrade** no site nem na API; o plano dele só é aplicado pela administração.

## Vagas

### Publicação e moderação

- A vaga de empresa nasce **ativa** e com moderação `Pending`. **Não há aprovação prévia**: a busca pública filtra só por situação ativa.
- A moderação é **posterior**, feita pela administração:
  - situações permitidas: ativa, pausada, oculta e reprovada;
  - ocultar ou reprovar exige **motivo de 5 a 500 caracteres**, que a empresa vê;
  - reativar uma vaga vencida exige nova validade de até 365 dias;
  - não é possível ativar a vaga de empresa bloqueada;
  - cada decisão gera aviso à empresa e registro de auditoria.
- Vagas vencidas são marcadas como `Expired` automaticamente, de hora em hora.

### Vagas externas

Vagas encontradas em outros sites. Não têm conta anunciante vinculada (`AdvertiserId` nulo); a empresa contratante fica em `CompanyName`. Elas indicam um canal de candidatura (endereço, WhatsApp, e-mail ou presencial) e **não recebem candidatura pela plataforma**. Só nascem da aprovação de uma sugestão.

## Sugestões de vagas

Qualquer visitante pode sugerir uma vaga encontrada fora, em `/sugerir-vaga`.

1. **Envio.** Título (3 a 200 caracteres), descrição (até 2000), empresa, cidade e UF (até 200), **fonte** (endereço http(s) *ou* descrição de pelo menos 10 caracteres), e-mail de contato opcional, e **de 1 a 5 imagens** (JPEG, PNG ou WebP, até 5 MB cada e 15 MB no total; a assinatura dos bytes é conferida).
2. **Proteções.** Limite de **5 envios por hora** por remetente (IPv4 ou bloco /64 do IPv6) e um campo-isca invisível: robô que preenche tudo recebe a tela de sucesso e nada é gravado.
3. **Rascunho por IA (opcional).** A administração pode gerar um rascunho a partir das imagens. Nada é publicado automaticamente, o rascunho é reaproveitado enquanto as imagens forem as mesmas e há limite de 5 por hora por sugestão.
4. **Decisão** (em `/admin/sugestoes`): aprovar, rejeitar, marcar como duplicada ou pedir mais informações. Rejeitar e pedir informações exigem nota; duplicada exige apontar a vaga ou a sugestão original. Estados decididos são finais.
5. **Aprovar** cria uma **vaga externa** ativa, com canal e validade.
6. **Retenção.** As imagens de sugestões rejeitadas ou duplicadas são apagadas após 90 dias; o registro e o hash ficam.

O formulário avisa que as imagens podem ser analisadas por IA e que dados pessoais visíveis devem ser ocultados.

No PR #107, quantidade, formato e tamanho são conferidos antes de transferir as imagens; o IP vem do prerender pelo estado persistido, e o identificador gravado usa HMAC-SHA256 com chave secreta. As evidências só são entregues ao administrador pelo endpoint autorizado, sem base64 no circuito.

A gravação do rascunho altera somente os campos do rascunho: não desfaz decisões feitas enquanto o provedor respondia. Decisões concorrentes são serializadas pela linha da sugestão no PostgreSQL. A retenção é incremental durante o processo; depois de reiniciar, a primeira passada confere novamente o histórico vencido.

## Candidaturas

- **Para se candidatar:** vaga ativa, **não externa**; currículo (se informado) do próprio candidato; uma candidatura por candidato e vaga.
- **Situações:** `Sent` (inicial), `Viewed`, `Selected`, `Rejected`, `Archived`.
- **Quem muda:** apenas a **empresa dona da vaga**. O sistema **não restringe as transições**: qualquer situação é aceita. Ele grava as datas de visualização, seleção e rejeição, registra o histórico e avisa o candidato.
- **Na tela do candidato** as candidaturas se agrupam em *em andamento* (enviada ou visualizada), *selecionadas* e *encerradas* (rejeitada ou arquivada).

## Currículos

- Criados na plataforma ou **importados de PDF** (extração por IA, se o candidato autorizar e houver provedor; senão, por heurística local; PDF sem texto vira rascunho vazio).
- **Melhoria por IA:** só no plano com assistente, e **exige autorização expressa a cada uso**. O texto enviado passa por limpeza de dados pessoais, e nada é gravado.
- **Link público** (somente no site):
  - o token tem 256 bits e **só o hash é guardado**; o token aparece uma única vez, na criação;
  - até **5 links ativos** por currículo;
  - validade opcional, futura e de até 1 ano;
  - o candidato escolhe os campos (nome, resumo, experiência, formação, habilidades, idiomas); **contato, identificador interno e o PDF original nunca saem**;
  - a revogação é imediata, e um link inexistente, revogado ou vencido responde com a mesma mensagem genérica;
  - a página sai com `noindex`;
  - no PR #107, excluir o currículo ou a conta revoga os links. A consulta pública também recusa currículo ou candidato excluído, inclusive para links antigos ainda sem revogação registrada.

## Notificações e alertas

| Evento | Quem recebe | Como |
|---|---|---|
| Nova candidatura | Empresa | Na plataforma e por e-mail |
| Mudança de situação da candidatura | Candidato | Na plataforma e por e-mail |
| Vaga vencida | Empresa | Na plataforma |
| Moderação de vaga | Empresa | Na plataforma |
| Vaga nova que casa com um alerta | Candidato | **Só na plataforma** |

**Alertas de vaga:** até **10 por candidato** (acima disso, conflito 409). Casam por palavra-chave (qualquer uma, em título, tags, categoria ou descrição), cidade, UF, modalidade e categoria (igualdade exata) e salário mínimo (só se a vaga informar valor). **Só são avaliados na criação da vaga**: editar uma vaga não dispara alerta, e vagas externas aprovadas por sugestão também não.

**Recomendações:** pontuam cargo desejado (+3), categoria (+2), local (+2), modalidade (+1), salário (+2) e habilidades do currículo ativo (+1 por habilidade, até +3).

## Exclusão de conta (LGPD)

Disponível no site (`/conta/excluir-dados`) e no aplicativo. Quando a conta tem senha, exige a confirmação. No PR #107, erros contam para o bloqueio do Identity (cinco falhas, 15 minutos); ambas as rotas entram também no limite por IP. A ordem é **anonimizar os perfis e revogar os links, depois apagar o usuário**:

| | Candidato | Empresa |
|---|---|---|
| Nome | vira "Conta excluída" | mantido |
| E-mail | vira um endereço `.invalid` | trocado |
| Telefone e dados pessoais | apagados | apagados (inclusive CPF/CNPJ) |
| Currículos | resumo apagado e exclusão lógica | — |
| Vagas | — | exclusão lógica |
| Links públicos de currículo | revogados; consulta pública recusa os registros excluídos | — |

**O que não é limpo:** as candidaturas permanecem, ligadas a um candidato anônimo; as experiências, a formação, as habilidades e os idiomas dos currículos permanecem nas tabelas filhas; o arquivo PDF original não é removido; endereço e notificações não são removidos por esse fluxo. A exclusão dos perfis e currículos é **lógica**, não física; os links públicos são revogados. Se a anonimização falhar, a exclusão do usuário é interrompida e a pessoa pode tentar novamente. A anonimização e a exclusão do Identity são operações separadas; a ordem não equivale a uma transação única entre elas. A validação jurídica desse tratamento está pendente (veja [Pendências e roadmap](Pendencias-e-roadmap)).
