# Produção e backup

> **Referência da revisão:** código validado no [PR #107](https://github.com/RondineleG/Monburan/pull/107), ainda aberto para a `dev`. Isso não confirma implantação. Veja [Estado das entregas](Estado-das-entregas).

Os scripts e modelos estão em `infra/vps/` no repositório. Documentos de apoio: `docs/SEGURANCA.md` (hardening, backup e roteiro de restauração) e `docs/pre-prod.md` (checklist de lançamento).

## Arquitetura de produção

```
internet ──► nginx no servidor (443, TLS do certbot)
                 └─► 127.0.0.1:8080 ──► contêiner monburan-app (sem root)
                                              └─► PostgreSQL (rede interna do Docker, sem porta publicada)
```

- **Topologia prevista nos arquivos de infraestrutura:** uma VPS com nginx, Docker e certbot (Let's Encrypt). Memória, carga, backup remoto e configuração efetiva precisam ser conferidos no servidor; esta revisão foi do código e da documentação, sem acesso à VPS.
- O nginx descarta acessos por IP ou por domínio de terceiros, limita o corpo das requisições a 20 MB, esconde a versão do servidor e **mascara o token** dos links públicos de currículo nos logs.
- O compose revisado configura o contêiner para usar um usuário comum (UID 1654), escutar na 8080 e manter volumes persistentes: envios (`app_uploads`), chaves de sessão (`app_keys`), imagens das sugestões (`app_evidence`), logs (`app_logs`) e o banco (`postgres_data`).
- A imagem vem do GHCR (`ghcr.io/rondineleg/monburan:latest`); o workflow revisado publica SBOM e procedência. A versão instalada só pode ser confirmada no ambiente.
- O PR #107 inclui `SUBMITTER_HASH_KEY` e confere o dono dos volumes antes de iniciar o app. A publicação do APK aguarda o sucesso do deploy do mesmo commit.

## Scripts de `infra/vps`

| Script | O que faz |
|---|---|
| `provision.sh` | Prepara um servidor novo (Debian 12 ou 13, Ubuntu 22.04 ou 24.04): Docker, nginx, certbot, `age` e `rclone`; limita os logs; cria swap e `/opt/monburan`. Sem `--apply` só mostra o plano. |
| `harden.sh` | Firewall (SSH, 80 e 443), SSH só por chave, fail2ban e atualizações automáticas, com travas para não perder o acesso. |
| `deploy.sh` | Primeira vez: cria o `.env` (senha do banco, chave JWT e `SUBMITTER_HASH_KEY` geradas no PR #107), sobe tudo, emite o certificado e instala o nginx. Depois: backup se configurado, tag de rollback (guarda 3), `pull`, reinício e espera do `/health`. |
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
| Antes de cada deploy | O `deploy.sh` executa o backup se `backup.sh` e `backup.env` estiverem presentes, o app já existir e `--no-backup` não for usado. Se o backup executado falhar, interrompe a atualização. Não pressupor que a mera execução do deploy comprovou um backup. |

> O backup remoto (`BACKUP_REMOTE`) vem **vazio por padrão**, o que deixa o backup só no disco da VPS. Configurá-lo, gerar a chave `age` fora da VPS e executar um teste de restauração real são **itens bloqueantes** do lançamento.

## Banco de dados

Os arquivos de infraestrutura mantêm o PostgreSQL na própria VPS. Uma eventual migração para banco gerenciado deve considerar memória/CPU, número de instâncias, latência, custo e recuperação a um instante, com backup e restauração verificados.

A documentação antiga citava `infra/banco-gerenciado` e `docs/PLANO-BANCO-VALKEY.md`. Nesta revisão, a branch não aparece nas referências remotas e o arquivo não existe na `dev` nem no snapshot do PR #107. Recuperar e versionar a proposta antes de tratá-la como plano disponível.

## Checklist de lançamento

O [`docs/pre-prod.md` revisado](https://github.com/RondineleG/Monburan/blob/bd6035f665aaff1ead3b9668708008be69987e26/docs/pre-prod.md) distingue correções de código de validações ainda necessárias no ambiente real. Os checkboxes não comprovam nem negam sozinhos que o código foi corrigido: registre a evidência operacional antes de marcá-los.

Para a promoção em revisão:

1. Integrar o PR #107 na `dev` e revalidar o PR #89 antes de promover.
2. Conferir backup do banco e arquivos, cópia remota, chave privada `age` fora da VPS e restauração de teste.
3. Acrescentar `SUBMITTER_HASH_KEY` ao `.env` existente. O script só a gera ao criar um `.env` novo.
4. Conferir SMTP, hosts, administradores com e-mail confirmado, 2FA, firewall, SSH e permissões dos arquivos.
5. Testar as cinco migrations novas numa cópia do banco, preparar a restauração e conferir a imagem realmente instalada.
6. Conferir `deploy-vps` do mesmo commit antes de publicar o APK, inclusive no disparo manual.

Veja as pendências comerciais e jurídicas em [Pendências e roadmap](Pendencias-e-roadmap).

## Operação do dia a dia

- **Saúde:** `/health` (vivo) e `/health/ready` (consulta o banco). Não há `HEALTHCHECK` no Dockerfile.
- **Logs:** volume `app_logs` (arquivo diário de 50 MB, 7 arquivos) e logs do Docker (limitados).
- **Verificar o servidor:** `bash infra/vps/validate.sh --ssh ...` (somente leitura).
- **Sobe o app** com `APPLY_MIGRATIONS=true`: as migrations novas rodam no boot. Por isso, **backup antes do deploy**.
- **Rollback da aplicação:** a tag de rollback preserva a imagem anterior; **não desfaz migrations**.
- **Rollback do banco:** se o esquema novo for incompatível, planejar janela de manutenção e restaurar o backup anterior antes de voltar à imagem antiga. `restore-test.sh` valida restauração em banco descartável; ele não é um comando de rollback da produção. Siga o procedimento de restauração de `docs/SEGURANCA.md` e registre a evidência.
