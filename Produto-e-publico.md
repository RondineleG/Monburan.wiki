# Produto e público

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

## O problema

Encontrar emprego e preencher uma vaga ainda são processos fragmentados na comunidade local. Candidatos acompanham vagas espalhadas em sites, murais e grupos de mensagens, sem saber se a oportunidade ainda está aberta. Pequenas e médias empresas recebem currículos por canais dispersos e não têm uma forma organizada de gerenciá-los.

## A proposta

Um **portal de vagas em português do Brasil**, com site e aplicativo Android com a mesma identidade, que reúne em um só lugar:

- perfis separados de **candidato** e de **empresa**;
- **busca de vagas** com filtros, vagas salvas e alertas;
- **candidatura** com acompanhamento de cada etapa;
- **currículos** criados na plataforma ou importados de PDF, com link público opcional;
- **notificações** na plataforma e por e-mail;
- **planos** para quem anuncia.

Para o candidato o uso é gratuito.

![Fluxo de uso: candidato e empresa](https://raw.githubusercontent.com/RondineleG/Monburan/bd6035f665aaff1ead3b9668708008be69987e26/docs/fluxogramas/fluxo-uso.png)

## Quem usa

| Perfil | O que faz na plataforma |
|---|---|
| **Visitante** | Navega pelas vagas, vê planos, sugere uma vaga encontrada fora, abre links públicos de currículo. |
| **Candidato** | Cria currículos, busca e salva vagas, cria alertas, candidata-se e acompanha as candidaturas, recebe avisos. Pode usar o site e o aplicativo. |
| **Empresa (anunciante)** | Publica e gerencia vagas, recebe candidaturas e muda o andamento de cada uma, escolhe um plano. Usa o site (o aplicativo não tem telas de empresa). |
| **Administração** | Modera vagas e sugestões, gerencia contas, configura provedores de IA, acompanha a auditoria. |
| **Produto** | Gerencia as [feature flags](Feature-flags) e os grupos de acesso. |

Detalhes do que cada perfil pode fazer: [Regras de negócio](Regras-de-negocio).

## Funcionalidades

| Área | Funcionalidades |
|---|---|
| Vagas | Publicação e edição, busca com filtros (cidade, UF, modalidade, salário, categoria, tipo de contrato, período), vagas recomendadas, salvar vagas, vagas externas (de outros sites, aprovadas pela administração). |
| Candidaturas | Candidatar-se com currículo e mensagem, histórico de etapas, status: enviada, visualizada, selecionada, rejeitada, arquivada. |
| Currículos | Edição completa (experiência, formação, idiomas, habilidades), importação de PDF, link público com campos à escolha e revogação, sugestões de melhoria por IA (plano Premium). |
| Alertas e avisos | Alertas de vaga (até 10 por candidato), notificações na plataforma e e-mails. |
| Planos | Gratuito, Premium e Enterprise para empresas; gratuito e Premium para candidatos. |
| Conta | Cadastro, confirmação de e-mail, recuperação de senha, 2FA, exportação e exclusão dos dados pessoais. |
| Administração | Moderação, contas, auditoria, provedores de IA, feature flags. |

## Princípios de experiência

Resumo do documento de produto do repositório (`PRODUCT.md`):

- **Tom confiante e discreto**, sem termos técnicos expostos (provedor e modelo de IA ficam fora da interface).
- **Divulgação progressiva:** o essencial primeiro, o resto sob demanda.
- **Preservação de dados:** o que a pessoa digitou não se perde.
- **Ações diretas** e **responsivo de verdade**, com ação principal fixa no celular.

O design system está descrito em [Site web](Site-web#design-system).

## Telas

| Início | Busca de vagas | Detalhe da vaga |
|---|---|---|
| ![Início](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/01-inicio-claro.png) | ![Busca](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/02-busca-vagas-claro.png) | ![Vaga](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/03-detalhe-vaga-claro.png) |

| Planos | Minhas candidaturas | Meus currículos |
|---|---|---|
| ![Planos](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/04-planos-claro.png) | ![Candidaturas](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/08-candidato-minhas-candidaturas-claro.png) | ![Currículos](https://raw.githubusercontent.com/RondineleG/Monburan/dev/docs/prints/09-candidato-curriculos-claro.png) |

O site segue a preferência de tema da pessoa (claro ou escuro). Telas do **aplicativo** em [Aplicativo Android](Aplicativo-Android).

## Escopo e limites atuais

**Dentro do escopo:** site responsivo, API, aplicativo Android para o candidato, autenticação com dois perfis, busca e candidatura, currículos, notificações, planos.

**Fora do escopo hoje:**

- **Publicação nas lojas** (Play Store e App Store). O APK é distribuído pela página de releases do GitHub.
- **Aplicativo iOS distribuível:** existe o projeto e uma esteira que gera um `.ipa` sem assinatura, mas não há conta de desenvolvedor Apple.
- **Telas de empresa no aplicativo.**
- **Notificações push** e **chat em tempo real** (as notificações são consultadas sob demanda).
- **Pagamento:** não há integração com meio de pagamento. O PR #107 recusa a contratação de planos pagos pelo próprio anunciante fora de Development, por padrão; o catálogo e os benefícios ainda precisam da definição comercial.
- **Isolamento de dados por inquilino (*tenant*):** o campo existe nas entidades, mas a lógica multi-inquilino não foi implementada.

Veja também [Pendências e roadmap](Pendencias-e-roadmap).
