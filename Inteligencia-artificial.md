# Inteligência artificial

A IA é **opcional e controlada**: só entra quando há um provedor ativo com chave configurada, e nada é publicado nem gravado sem decisão humana.

## Onde a IA é usada

| Recurso | Quem usa | Como funciona |
|---|---|---|
| **Rascunho de vaga por imagem** | Administração | Em `/admin/sugestoes`, lê as imagens de uma sugestão e propõe campos (com um grau de confiança por campo). Exige um provedor com visão. Nada é publicado: a pessoa revisa e decide. |
| **Melhoria de currículo** | Candidato com plano Premium | Sugere melhorias de texto. **Exige autorização expressa a cada uso** (`acceptsExternalProcessing`). O texto passa por limpeza de dados pessoais antes de sair, e o resultado não é gravado. |
| **Importação de currículo em PDF** | Candidato | Tenta extrair os campos por IA se o candidato autorizar e houver provedor; em qualquer falha usa uma extração local por heurística. PDF sem texto vira rascunho vazio. |

## Provedores

Dois protocolos:

| Protocolo | Chamada |
|---|---|
| Compatível com OpenAI | `POST {url}/chat/completions`, com `Authorization: Bearer` |
| Anthropic | `POST {url}/v1/messages`, com `x-api-key` |

Provedores pré-cadastrados no primeiro boot (todos **desativados até haver chave**):

| Provedor | Protocolo | Variável da chave |
|---|---|---|
| Xiaomi MiMo (**padrão**) | OpenAI | `AI_KEY_XIAOMI` |
| Xiaomi MiMo (Anthropic) | Anthropic | `AI_KEY_XIAOMI` |
| DeepSeek | OpenAI | `AI_KEY_DEEPSEEK` |
| Anthropic | Anthropic | `AI_KEY_ANTHROPIC` |
| OpenRouter | OpenAI | `AI_KEY_OPENROUTER` |
| OpenAI e "Outro compatível" | OpenAI | `AI_KEY_OPENAI` / `AI_KEY_...` (não cadastrados automaticamente) |

A IA só liga se houver um **provedor padrão ativo e a chave definida**.

## Onde fica a configuração

- **Endereço, modelo, protocolo e o *nome* da variável** ficam no banco, cadastrados em `/admin/provedores-ia` (cadastrar, testar com uma chamada mínima, escolher o padrão).
- **A chave nunca fica no banco nem no repositório**: vem só do ambiente do servidor, em variáveis `AI_KEY_*` (em produção, o arquivo `ai-keys.env` com `chmod 600`; em desenvolvimento, User Secrets). Só são lidos nomes no formato `AI_KEY_[A-Z0-9_]`.
- Ajustes gerais na seção `Ai` do `appsettings.json`: `MaxRequestsPerHour` (5), `AllowPrivateNetworks` (`false`) e `CatalogRefreshSeconds` (60).

## Proteções

| Proteção | O que faz |
|---|---|
| **Rede** | Bloqueia conexão a endereços internos ou reservados (contra SSRF); sem redirecionamento nem proxy. |
| **Tamanho e tempo** | Resposta de no máximo 2 MB; conexão em 15 s; tempo por provedor (padrão 90 s). |
| **Limite de uso** | Janela de 1 hora, **5 chamadas** por recurso: `resume-ai:{candidato}`, `resume-import:{candidato}` e `submission-ai:{sugestão}`. Se a importação estourar o limite, cai na extração local. |
| **Consentimento** | Currículo só vai ao provedor com autorização do candidato a cada uso. |
| **Dados pessoais** | O texto do currículo é limpo antes do envio (`PersonalDataScrubber`). |
| **Interface** | Provedor e modelo ficam fora da interface do usuário. |

> O limite de uso é **global** (`Ai:MaxRequestsPerHour`), e não por plano: o plano só liga ou desliga o assistente de currículo. Os contadores ficam em memória, então com mais de uma instância cada uma conta por conta própria.

## Privacidade

- As imagens das sugestões podem ser analisadas por IA; o formulário público avisa isso e orienta a ocultar dados pessoais.
- A política de privacidade cobre a coleta, o envio ao provedor e a retenção de 90 dias das imagens.
- **Pendente** (`docs/pre-prod.md`): verificar com o provedor escolhido a política de retenção e de treinamento sobre as imagens enviadas.
