# Sistema de Backup

> Atualizado em Ago/2026

---

## Status

**Sistema ativo.** O stack anterior (Alist + Rclone no LXC 130) foi removido e o CT 130 destruido.

**Sistema atual:** rclone no CT 105 (LXC, Debian 12) com sync espelhado para Google Drive 2TB. Web GUI do rclone (rcd) na porta 5572.

**Painel web:** [vvy-backup](https://github.com/mviniciusy/vvy-backup) — aplicação Go no CT 105 (porta 8080) para agendar, executar e monitorar os syncs pelo `rclone rcd` e receber resultados dos scripts do host via `bm-run`.

## Container CT 105 — backup-manager

| Parametro | Valor |
|---|---|
| CTID | 105 |
| Hostname | backup-manager |
| IP | <BACKUP_MANAGER_IP> |
| CPU | 4 cores (2 → 4 em 21/11/2026) |
| RAM | 8192 MiB + 512 MiB swap (OOM em 512 MiB com rclone --transfers=4) |
| Storage | nvme128, rootfs 4GB |
| OS | Debian 12 (Bookworm) |
| Unprivileged | sim (nesting=1) |
| onboot | sim |

### Mount points (SEM HD Seagate)

| Mount | HD | Caminho no CT |
|---|---|---|
| mp0 | HD-WD500GB (ext4) | /mnt/wd500gb |
| mp1 | HD-WD-1TB (NTFS) | /mnt/wd1tb |

### Storage backup-dump (vzdump)

| Item | Valor |
|---|---|
| Storage | backup-dump |
| Path (host) | /mnt/pve/HD-WD500GB/Dados-WD500GB/vzdump |
| Path (CT 105) | /mnt/wd500gb/vzdump |
| Content | backup (vzdump) |

### Software instalado

- rclone 1.60.1 (apt) — motor de sync espelhado
- Python 3.11 + venv com google-api-python-client, fastapi, apscheduler (backup)
- Scripts de sync em /root/backup-manager/app/ (ver seção Scripts de backup abaixo)

### Google Drive — rclone remote gdrive

| Item | Valor |
|---|---|
| Projeto Google Cloud | vvy-backup |
| OAuth Client ID | rclone-vvy (Desktop app) |
| Escopo | .../auth/drive (read/write/delete) |
| App publicado | sim (publicado 08/08/2026 — refresh token nao expira mais) |
| Pasta base no Drive | 1. vvy/vvy-server-backup/ |
| Token | /root/.config/rclone/rclone.conf (CT 105) |
| credentials.json | /root/backup-manager/config/credentials.json |

### Web GUI (rclone rcd)

| Item | Valor |
|---|---|
| URL | http://<BACKUP_MANAGER_IP>:5572 |
| Usuario | admin |
| Senha | <RCLONE_RCD_PASSWORD> |
| Servico systemd | rclone-rcd.service (enable + active) |

## vvy-backup (app web, CT 105) — 21/11/2026

Painel para agendar, rodar, simular e acompanhar **todos** os backups. Mesmo formato espelhado no Drive (nada é reenviado).
- URL: http://<BACKUP_MANAGER_IP>:8080 — login em `/etc/vvy-backup.env` (CT 105)
- Serviço `vvy-backup.service`, binário `/usr/local/bin/vvy-backup`, banco `/var/lib/vvy-backup/vvy-backup.db`
- `rclone-rcd.service` ganhou `--drive-chunk-size 64M`
- Código e planejamento: `C:\1 Projetos\3 Servidores\vvy\ProjetoBackupManager`

| Job no app | Quem agenda | Como |
|---|---|---|
| HD-WD-1TB (SEG 03:00) | app | rclone rcd, mesmo destino e lixeira do antigo `sync_wd1tb.sh` |
| HD-WD500GB (TER 03:00) | app | idem `sync_wd500gb.sh`, agora **excluindo `/vzdump/**`** (os vzdumps já vão por `snapshot_*.sh`) |
| Lixeira (DOM 04:00) | app | idem `clean_lixeira.sh` (apaga com 14d+ de idade do arquivo) |
| Config Proxmox, Snapshot semanal, Snapshot mensal, Pastas do /root | cron do host | crontab chama `bm-run "<nome>" <script>`, que roda o script e informa o resultado ao app |

- Crontab do CT 105: as 3 linhas antigas ficaram comentadas (`# migrado para o vvy-backup...`). Backup: `/root/crontab.bak.20261121` (no CT).
- Crontab do host: backup em `/root/crontab.bak.20261121`. O mensal agora é `30 1 8-14 * * [ "$(date +\%u)" = 7 ] && bm-run ...` (só no 2º domingo; a guarda do script continua).
- `bm-run`: `/root/scripts/backup/bm-run`; credenciais em `/root/.config/vvy-backup.env` (600). Se o app estiver fora do ar, o backup roda igual e só fica um aviso no log.
- `sync_snapshots.sh` (CT 105) não está em nenhum cron e não entrou no app.
- **Atenção:** `sync_wd1tb.sh --dry-run` NÃO simula (só escreve no log e faz o sync de verdade). Use **Simular** no app.
- 21/11/2026: apagados `HD-WD500GB/vzdump/` (70 GB, cópia repetida) e `SSD-NVMe-128GB/CT-104-hermes-agent/` (12,6 GB) do Drive (foram para a lixeira do Google, 30 dias), e os `vzdump-lxc-104-*` locais (16 GB).

## Scripts de backup

Scripts executados no **CT 105** (rclone sync dos HDs):

### sync_wd1tb.sh (CT 105)

Sync espelhado da pasta "1. Geral" do HD-WD-1TB para Google Drive com lixeira:
- Origem: /mnt/wd1tb/1. Geral (NTFS)
- Destino: gdrive:"1. vvy/vvy-server-backup"/HD-WD-1TB/1. Geral/
- --backup-dir: move arquivos removidos para lixeira com timestamp
- Flags: --verbose --transfers=8 --drive-chunk-size=64M --checkers=16
- --dry-run disponível para preview
- Proteções: flock, mountpoint check (verifica /mnt/wd1tb + se "1. Geral" existe), log em /var/log/sync_wd1tb.log
- Cron: SEG 03:00
- Nota: Antes sincronizava o HD inteiro; alterado para só "1. Geral" em Ago/2026 (ISOs/WavesCentral fora do escopo)

### sync_wd500gb.sh (CT 105)

Sync espelhado do HD-WD500GB para Google Drive com lixeira:
- Origem: /mnt/wd500gb (ext4)
- Destino: gdrive:"1. vvy/vvy-server-backup"/HD-WD500GB/
- --backup-dir: move arquivos removidos para lixeira com timestamp
- Flags: --verbose --transfers=4 --drive-chunk-size=64M --checkers=8
- --dry-run disponível para preview
- Proteções: flock, mountpoint check, log em /var/log/sync_wd500gb.log
- Cron: TER 03:00

### clean_lixeira.sh (CT 105)

Limpeza semanal da lixeira no Google Drive:
- Destino: gdrive:"1. vvy/vvy-server-backup"/lixeira/
- rclone delete --min-age 14d --rmdirs (remove arquivos e pastas vazias com 14+ dias)
- --dry-run disponível para preview
- Proteções: flock, log em /var/log/clean_lixeira.log
- Cron: DOM 04:00

### sync_snapshots.sh (CT 105)

Upload de snapshots vzdump para Google Drive:
- /mnt/wd500gb/vzdump/ → gdrive:"1. vvy/vvy-server-backup"/SSD-Snapshots/
- Flags: --transfers=2 --drive-chunk-size=64M
- Executado após os scripts de snapshot do host (Fase 5)

Scripts executados no **host vvy** (vzdump + tar + sync para CT 105):

### Backup diário do CT 104: removido (03/11/2026)

O CT 104 foi destruído e o job `snapshot_hermes.sh` (vzdump diário às 02:45) saiu do crontab; o script foi movido para `/root/scripts/backup/desativados/`. Os backups do CT 104 (locais e no Drive) foram apagados em 21/11/2026.

### snapshot_semanal.sh (host vvy) — Fase 5

vzdump semanal dos CTs principais:
- Destino: storage backup-dump (/mnt/pve/HD-WD500GB/Dados-WD500GB/vzdump)
- Conteudo: CTs 101, 199, 200, 160, 161
- Cron: DOM 01:00
- Retention local: 3 backups mais recentes por CT (contagem, via find)
- Retention Drive (rclone_keep.sh): 3 backups mais recentes por CT (contagem)

### snapshot_mensal.sh (host vvy) — Fase 5

vzdump mensal dos CTs de baixa frequencia:
- Destino: storage backup-dump (/mnt/pve/HD-WD500GB/Dados-WD500GB/vzdump)
- Conteudo: CTs 112, 120
- Cron: todo domingo 01:30 (30 1 * * 0) + guarda no script (dias 8-14) = efetivamente 2º domingo
  - NOTA: cron Vixie faz OR entre day-of-month e day-of-week; `0 1 8-14 * 0` rodava ~10x/mês. Corrigido 17/08/2026.
- Retention local: 3 backups mais recentes por CT (contagem, via find)
- Retention Drive (rclone_keep.sh): 3 backups mais recentes por CT (contagem)

### backup_proxmox_config.sh (host vvy) — Fase 6

Backup diario da configuracao do Proxmox:
- Conteudo: tar de /etc/pve/ + configs do host (/etc/network/interfaces, /etc/hostname, /etc/hosts, /etc/resolv.conf, /etc/crontab, /root/.bashrc, /root/.zshrc)
- Destino local: /mnt/pve/HD-WD500GB/Dados-WD500GB/vzdump/dump/etc-pve-YYYY-MM-DD.tar.gz (mesmo dir do storage backup-dump; envio via CT 105)
- Cron: diario 02:00
- Retention local: 3 arquivos etc-pve-*.tar.gz mais recentes (contagem)
- Retention Drive (rclone_keep.sh): 3 backups mais recentes → gdrive:"1. vvy/vvy-server-backup"/Proxmox-Config/
- Log: /var/log/backup_proxmox_config.log

### sync_root.sh (host vvy) — Fase 4-bis

Backup semanal de 7 pastas de /root:
- Conteudo: tar.gz de 7 pastas — "1 Documentação Privada", "1 Documentação GITHUB", "1 Obsidian", "2 Oracle", "iac", "logs", "scripts"
- Staging local: /mnt/pve/HD-WD500GB/Dados-WD500GB/vvy-server-backup/staging/ (limpo apos upload; nao mantem copia local)
- Cron: QUA 03:00 (semanal, quartas)
- Retention local: N/A (staging temporario; tarballs por pasta no Drive, nomes fixos = sobrescrevem)
- Retention Drive (rclone_keep.sh): 3 backups mais recentes → gdrive:"1. vvy/vvy-server-backup"/Host-Root/
- Log: /var/log/sync_root.log

## Estrutura no Google Drive

```
1. vvy/vvy-server-backup/
├── HD-WD-1TB/                (mp1: pasta "1. Geral" do HD WD 1TB — sync segunda)
│   └── 1. Geral/
├── HD-WD500GB/               (mp0: dados do HD WD 500GB — sync terça)
├── SSD-NVMe-128GB/           (vzdump de CTs/VMs no NVMe — snapshot_semanal.sh)
│   ├── CT-199-minecraft/
│   └── VM-200-debian/
├── SSD-SATA-128GB/           (vzdump de CTs no SATA — snapshot_semanal.sh, snapshot_mensal.sh)
│   ├── CT-101-pihole/
│   ├── CT-160-zabbix/
│   ├── CT-161-grafana/
│   ├── CT-112-handbrake/
│   └── CT-120-qbit-vpn/
├── Proxmox-Config/           (tar /etc/pve/ diário — backup_proxmox_config.sh)
├── Host-Root/                (tar.gz /root semanal — sync_root.sh)
└── lixeira/                  (arquivos removidos pelo sync — retenção 14 dias)
    ├── HD-WD-1TB/YYYY-MM-DD/
    └── HD-WD500GB/YYYY-MM-DD/
```

> HD-SEA1TB nao entra no backup nem e montado no CT 105.
> VM 200 disco de dados (scsi1, 100 GB HD-WD500GB) tem backup=0 — vazio, sera usado depois.



## Pitfalls

### pct exec não preserva aspas em paths com espaços

O `pct exec 105 -- rclone copy "$src" "gdrive:1. vvy/path/"` **NÃO** funciona — o `pct exec` (via `lxc-attach`) re-parseia os argumentos via shell do container e quebra o path no espaço, criando pastas `'1. vvy` na raiz do Drive.

**Solução:** usar `bash -c` com argumentos posicionais ($1, $2, ...):

```bash
pct exec 105 -- bash -c 'rclone copy "$1/" "$2"' _ "$src" "gdrive:1. vvy/path/"
```

O `_` ocupa `$0` (nome do shell), e os valores reais ficam em `$1` e `$2` — preservando os espaços sem aspas literais no path.

Validado em Ago/2026. Todos os scripts de snapshot, config e sync_root foram corrigidos para este padrão.

### DUMP_DIR_BASE com path incompleto

Os scripts de snapshot usavam `/mnt/pve/HD-WD500GB/vzdump/dump` mas o path real é `/mnt/pve/HD-WD500GB/Dados-WD500GB/vzdump/dump` (o storage `HD-WD500GB` monta em `/mnt/pve/HD-WD500GB` e os dados estão na subpasta `Dados-WD500GB/`). Sem o `Dados-WD500GB/` no path, a retention local não encontra os arquivos e não remove snapshots antigos. Corrigido em Ago/2026.

### VM 200 backup=0 no disco de dados

O VM 200 (debian) tem 2 discos: scsi0 (32 GB NVMe, rootfs) e scsi1 (100 GB HD-WD500GB, montado em /mnt/dados). O disco de 100 GB estava vazio (só lost+found) e era desnecessário no vzdump — o snapshot passou de 132 GB para 6.4 GB. Configurado `backup=0` no scsi1 via `qm set 200 -scsi1 HD-WD500GB:200/vm-200-disk-0.raw,backup=0,size=100G`. Para reverter: remover `,backup=0`.

### Retention local apagava o backup real em vez do log (BUG — corrigido 17/08/2026)

Os scripts de snapshot usavam `find -name "vzdump-*${VMID}*"` na retention local, que casa TANTO o `.tar.zst`/`.vma.zst` quanto o `.log` da mesma execucao. Com keep=1, o sort por mtime mantinha o `.log` (criado por ultimo) e **deletava o `.tar.zst` recém-criado** — o backup de verdade. Em 16/08/2026, com o token OAuth morto, o upload falhou e a retention local apagou os `.tar.zst` semanais/mensais (restaram so os `.log`) — perda real dos snapshots de 16/08.

**Fix aplicado**: retention local agora casa apenas arquivos de backup (`vzdump-*.tar.zst` OR `vzdump-*.vma.zst`), `.log` nao ocupa slot; log de backup podado e removido junto. Retention remota (Drive) trocada de `--min-age Nd` por contagem via novo helper `rclone_keep.sh` (mantem N backups mais recentes; .log nao conta; log orfao removido). Todos os 5 scripts atualizados com keep=3.

### OAuth do Google Drive expira em 7 dias (modo teste) — RESOLVIDO

O app `vvy-backup` no Google Cloud Console estava em "modo teste" (nao publicado). O Google revoga refresh tokens de apps de teste apos 7 dias sem uso. Sintoma: `invalid_grant` / "Token has been expired or revoked". O token OAuth foi revogado em 05/08/2026 (apos 7 dias sem uso), causando falha em todos os uploads de 05-07/08. Reautorizado em 08/08/2026. **ATUALIZACAO 17/08/2026 (19h)**: token reautorizado com sucesso via flow OOB (redirect localhost:53682). `refresh_token_expires_in` AUSENTE — token sem expiracao por tempo. `rclone lsd gdrive:` OK. Uploads pendentes reenviados (config 16-17/08, agente 17/08). **ATENCAO**: nao reautorizar novamente sem necessidade — cada reautorizacao gera um novo token e Google revoga silenciosamente os mais antigos (~50 por cliente).

### Crontab do root perdido (07/08/2026) — RESOLVIDO

O `/var/spool/cron/crontabs/root` foi reinstalado vazio em 07/08 12:45:05 — apenas o header, sem nenhum job. Os 5 cronjobs de backup foram perdidos. Restaturado em 08/08 com os 5 jobs + `PATH=/usr/sbin:/usr/bin:/sbin:/bin` no header. O `backup_proxmox_config.sh` coleta o crontab para /tmp/ e o inclui no tar.gz como `root-crontab.txt` (via `--transform`; confirmado no script em 03/11/2026) — o crontab ja e restauravel a partir do backup diario.

### PATH do cron (corrigido 07/08/2026)

O `PATH` do cron e `/usr/bin:/bin`, mas `pvesm` e `pct` estao em `/usr/sbin`. Os 5 scripts de backup do host falhavam silenciosamente (exit 127 mascarado por `2>/dev/null`). Correcao: `export PATH=/usr/sbin:/usr/bin:/sbin:/bin` apos `set -euo pipefail` em todos os 5 scripts.

### OAuth do Google Drive expira em 7 dias (modo teste) — ATUALIZADO 17/08/2026 (reincidência)

O app `vvy-backup` no Google Cloud Console estava em "modo teste" (não publicado). O Google revoga refresh tokens de apps de teste após 7 dias sem uso. Sintoma: `invalid_grant` / "Token has been expired or revoked". Reautorizado em 08/08/2026. **ATUALIZAÇÃO 17/08/2026**: token morreu DE NOVO (último sucesso 15/08 02:51; expiry no rclone.conf = 15/08 03:00, exatamente 7 dias após a reautorização) — padrão idêntico ao modo teste. Provavelmente o app AINDA não está publicado de verdade. Pendente: verificar OAuth consent screen (In production) no Google Cloud Console e reautorizar.

### PATH do cron (corrigido 07/08/2026)

O `PATH` do cron e `/usr/bin:/bin`, mas `pvesm` e `pct` estao em `/usr/sbin`. Os 5 scripts de backup do host falhavam silenciosamente (exit 127 mascarado por `2>/dev/null`). Correcao: `export PATH=/usr/sbin:/usr/bin:/sbin:/bin` apos `set -euo pipefail` em todos os 5 scripts.

## Plano de Backup

Documento detalhado em \\<HOST_IP>\HD-WD-500GB\Dados-WD500GB\Plano_Backup\:
- Plano_Backup.md — inventario completo de storage, plano de backup e cronograma

> Os planos anteriores (baseados em TeraBox Premium) foram abandonados. O destino de backup agora e Google Drive 2TB.

## Fases

- [x] Fase 1 — CT 105 + dependências
- [x] Fase 2 — OAuth Google Drive
- [x] Fase 3 — Web GUI (rclone rcd porta 5572)
- [x] Fase 4 — Scripts de sync dos HDs + lixeira (14 dias) + cronjobs
- [x] Fase 4-bis — Backup dos arquivos em /root (sync_root.sh, 7 pastas, semanal QUA 03:00)
- [x] Fase 5 — Scripts de snapshot (snapshot_semanal.sh, snapshot_mensal.sh + sync_snapshots.sh; o do CT 104 foi retirado em 03/11/2026)
- [x] Fase 6 — Script de config Proxmox (backup_proxmox_config.sh, tar /etc/pve/ diário 02:00)
- [ ] Fase 7 — Validação e restore de teste (pendente: restaurar CT do Drive, restaurar arquivo da lixeira, documentar procedimento de restore)

> **Nota (03/11/2026):** CT 199 (minecraft) continua em `snapshot_semanal.sh` mesmo parado (onboot=0). CT 100 (nextcloud), CT 103 (n8n) e CT 130 (alist) foram destruídos e não constam em nenhum script.
