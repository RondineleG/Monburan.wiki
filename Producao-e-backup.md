# Produção e backup

Os scripts e modelos estão em `infra/vps/` no repositório. Documentos de apoio: `docs/SEGURANCA.md` (hardening, backup e roteiro de restauração) e `docs/pre-prod.md` (checklist de lançamento).

## Arquitetura de produção

```
internet ──► nginx no servidor (443, TLS do certbot)
                 └─► 127.0.0.1:8080 ──► contêiner monburan-app (sem root)
                                              └─► PostgreSQL (rede interna do Docker, sem porta publicada)
```

- **Uma VPS** com nginx, Docker e certbot (Let's Encrypt). Hoje com **1 GB de memória**, o que deixa o primeiro carregamento lento.
- O nginx descarta acessos por IP ou por domínio de terceiros, limita o corpo das requisições a 20 MB, esconde a versão do servidor e **mascara o token** dos links públicos de currículo nos logs.
- O contêiner roda como usuário comum (UID 1654), escuta na 8080 e tem volumes persistentes: envios (`app_uploads`), chaves de sessão (`app_keys`), imagens das sugestões (`app_evidence`), logs (`app_logs`) e o banco (`postgres_data`).
- A imagem vem do GHCR (`ghcr.io/rondineleg/monburan:latest`) e é publicada com SBOM e procedência.

## Scripts de `infra/vps`

| Script | O que faz |
|---|---|
| `provision.sh` | Prepara um servidor novo (Debian 12 ou 13, Ubuntu 22.04 ou 24.04): Docker, nginx, certbot, `age` e `rclone`; limita os logs; cria swap e `/opt/monburan`. Sem `--apply` só mostra o plano. |
| `harden.sh` | Firewall (SSH, 80 e 443), SSH só por chave, fail2ban e atualizações automáticas, com travas para não perder o acesso. |
| `deploy.sh` | Primeira vez: cria o `.env` (senha do banco e chave JWT geradas), sobe tudo, emite o certificado e instala o nginx. Depois: backup, tag de rollback (guarda 3), `pull`, reinício e espera do `/health`. |
| `validate.sh` | **Somente leitura.** Confere de fora (DNS, portas, HTTPS, cabeçalhos, cookies) e por dentro, via SSH. Saídas `[ok]`, `[AVISO]` e `[FALHA]`. |
| `backup.sh` | Backup do banco, dos envios e das imagens das sugestões, criptografado. |
| `restore-test.sh` | Restaura em um banco descartável e confere se os dados e os arquivos abrem. |

Há também `systemd/monburan-backup.service` e `.timer` (todo dia às 03:30) e `tests/` com testes de fumaça de cada script (rodam no CI).

## Backup e restauração

| Item | Como é |
|---|---|
| O que entra | Dump do PostgreSQL (`pg_dump -Fc`), pasta de envios e pasta de evidências. **As chaves de sessão (`app_keys`) não entram.** |
| Criptografia | Com `age` (chave pública), **antes** de gravar em disco. A **chave privada fica fora da VPS**. |
| Destino | Disco local (7 dias) e remoto via `rclone` (30 dias). `HEALTHCHECK_URL` é opcional. |
| Teste | `restore-test.sh` restaura em um Postgres descartável e confere contas, vagas, empresas, candidatos e migrations. Aceita `--latest-remote` com a chave privada. |
| Antes de cada deploy | O `deploy.sh` faz um backup. |

> O backup remoto (`BACKUP_REMOTE`) vem **vazio por padrão**, o que deixa o backup só no disco da VPS. Configurá-lo, gerar a chave `age` fora da VPS e executar um teste de restauração real são **itens bloqueantes** do lançamento.

## Banco de dados

A decisão provisória (29/10/2026) é **manter o PostgreSQL na própria VPS**, com o backup externo funcionando de verdade. Um banco gerenciado só será reavaliado se faltar memória ou CPU, se for preciso mais de uma instância do app ou recuperação a um instante. O plano completo (comparação de custos e latência) está na branch `infra/banco-gerenciado`, no arquivo `docs/PLANO-BANCO-VALKEY.md`, e **não foi para a `dev`**.

## Checklist de lançamento

O `docs/pre-prod.md` tem o checklist completo. Em 29/10/2026 havia **42 itens bloqueantes** em aberto, nenhum marcado (os quadrados ficam vazios até a validação no ambiente real). Por seção:

| Seção | Bloqueantes |
|---|---|
| Infraestrutura (servidor, backup, firewall, SSH) | 17 |
| Módulos novos (sugestões e links) | 4 |
| Qualidade e testes | 4 |
| Android | 4 |
| Bloqueios técnicos | 3 |
| Lançamento | 3 |
| E-mail | 2 |
| Segurança | 2 |
| Produto, observabilidade e LGPD | 1 cada |

Veja o resumo em [Pendências e roadmap](Pendencias-e-roadmap).

## Operação do dia a dia

- **Saúde:** `/health` (vivo) e `/health/ready` (consulta o banco). Não há `HEALTHCHECK` no Dockerfile.
- **Logs:** volume `app_logs` (arquivo diário de 50 MB, 7 arquivos) e logs do Docker (limitados).
- **Verificar o servidor:** `bash infra/vps/validate.sh --ssh ...` (somente leitura).
- **Sobe o app** com `APPLY_MIGRATIONS=true`: as migrations novas rodam no boot. Por isso, **backup antes do deploy**.
- **Rollback:** pela tag de rollback criada em cada deploy; **não desfaz migrations**.
