# Hardware

> **Versão:** Abril/2026 | **Autor:** Vinícius Souza

---

## 1.1 Hardware do Host (PC SERVIDOR)

### Processador

|Modelo|Núcleos|Threads|Clock Base|Clock Max|Cache L3|
|---|---|---|---|---|---|
|Intel Xeon E5-2470 v2|10|20 (HT)|2.40 GHz|3.2 GHz|25 MiB|

> **Dez/2026:** Turbo Boost desativado via sistema (`no_turbo=1`, teto em 2.40 GHz) e governor em `schedutil` via `cpu-no-turbo.service` para mitigar aquecimento/droop do VRM da QIYIDA X79. Detalhes em [bios-vvy.md](bios-vvy.md).

### Memória RAM

| Total | Tipo | Slot 1 | Slot 2 | ECC |
| ----- | -------------- | ---------------- | --------------- | --------------- |
| 24 GB | DDR3 1600 MT/s | 8 GB Registered (Samsung) | 16 GB Registered (Micron) | Multi-bit Ativo |

> **Jul/2026:** O pente de 16GB (Micron) apresenta erros corrigíveis (CE) contínuos detectados via EDAC — causa raiz dos hard freezes do servidor. Pente de 8GB (Samsung) saudável. Pentes reposicionados após limpeza física. Script `mce-collector.sh` em `/usr/local/bin/` (o cron do CT 104 agente de IA foi removido em 03/Nov/2026).

### Armazenamento de Sistema (SSDs – ambos 128 GB)

|Disco|Capacidade|Uso|
|---|---|---|
|**sda** (SATA SSD)|128 GB|Instalação do Proxmox, Swap e containers base (local / local-lvm)|
|**nvme128** (NVMe M.2)|128 GB|Pool exclusivo para containers e VMs de alta performance|

---

## 1.2 Hardware Cliente e Infraestrutura de Rede

### PC Principal: ACER NITRO V15

|Componente|Especificação|
|---|---|
|CPU|Intel Core i5 13420H|
|RAM|24 GB DDR5 5200 MHz|
|Armazenamento|2x SSD 512 GB|

### Rede

|Conexão|Velocidade|Roteadores|
|---|---|---|
|Fibra Óptica|450 Mbps|ZTE F670L (Principal) + MERCUSYS F670L (Secundário via cabo)|
