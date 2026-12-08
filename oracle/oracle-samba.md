# Samba da VM Oracle (acesso às pastas pelo Windows)

> **Versão:** Nov/2026 | **Autor:** Vinícius Souza | **Última verificação no servidor:** 2026-11-03

---

## 1. Visão geral

A VM Oracle (`vvy-vnic`) compartilha a pasta pessoal do usuário `ubuntu` por Samba (SMB), para ser aberta no Windows como a unidade **`J:` ("Oracle")**. O Samba escuta **somente no loopback e no IP do Tailscale**; ele nunca é exposto pela internet. Por isso o notebook precisa estar com o **Tailscale ligado** para acessar.

## 2. Especificações

| Item | Valor |
|---|---|
| Servidor | VM Oracle `vvy-vnic` (Ubuntu 24.04, arm64) |
| Endereço de acesso | `<TAILSCALE_ORACLE_VM_IP>` (IP Tailscale da Oracle) |
| Compartilhamento | `oracle` → `\\<TAILSCALE_ORACLE_VM_IP>\oracle` |
| Caminho no Linux | `/home/ubuntu` (somente dentro dessa pasta; links simbólicos para fora são bloqueados) |
| Usuário | `ubuntu` (conta Samba separada da senha do Linux) |
| Porta | 445 (TCP), só em `127.0.0.1` e `<TAILSCALE_ORACLE_VM_IP>` |
| Serviços | `smbd` ativo e habilitado; `nmbd` desativado |
| Arquivo de configuração | `/etc/samba/smb.conf` (backup `smb.conf.bak.20261103`) |
| Ordem de inicialização | drop-in `/etc/systemd/system/smbd.service.d/after-tailscale.conf` (sobe depois do `tailscaled`) |
| No Windows | unidade `J:` mapeada por `C:\Scripts\SwitchDrives.ps1` |

Tradução de caminhos: `J:\` = `/home/ubuntu`, por exemplo `J:\.opencode\` = `/home/ubuntu/.opencode/`. Ficam **fora** do `J:`: `/opt` (Vaultwarden e OpenBot), `/var/lib/openbot`, `/etc` e o resto do sistema.

## 3. Tutorial de uso

### Passo 1 — Ligar o Tailscale (notebook Windows)

Abrir o Tailscale pela bandeja e clicar em **Connect**, ou no PowerShell:

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" up
```

Conferir (deve aparecer `vvy-vnic` com `<TAILSCALE_ORACLE_VM_IP>`):

```powershell
& "C:\Program Files\Tailscale\tailscale.exe" status
```

### Passo 2 — Definir a senha do Samba (na Oracle)

```powershell
ssh ubuntu@<ORACLE_PUBLIC_IP>
```

Dentro da Oracle:

```bash
sudo smbpasswd ubuntu
```

Informar a nova senha duas vezes (não aparece ao digitar). É uma senha **só do Samba**, diferente da do Linux. Sair com `exit`.

### Passo 3 — Guardar a senha no Windows (notebook Windows)

```powershell
cmdkey /add:<TAILSCALE_ORACLE_VM_IP> /user:ubuntu /pass:SUA_SENHA
```

A credencial fica no Gerenciador de Credenciais do Windows; o script não guarda senha.

### Passo 4 — Mapear o `J:` (notebook Windows)

```powershell
& "C:\Scripts\SwitchDrives.ps1"
```

Ou só o mapeamento:

```powershell
net use J: \\<TAILSCALE_ORACLE_VM_IP>\oracle /persistent:no
```

O `J:` aparece como "Oracle" e mostra `/home/ubuntu`. O script só mapeia o `J:` se o ping ao IP do Tailscale responder.

## 4. Configuração (resumo do `smb.conf`)

```ini
[global]
   workgroup = WORKGROUP
   server role = standalone server
   interfaces = lo <TAILSCALE_ORACLE_VM_IP>/24
   bind interfaces only = yes
   hosts allow = 127.0.0.1 100.64.0.0/10
   hosts deny = 0.0.0.0/0
   disable netbios = yes
   smb ports = 445
   server min protocol = SMB2
   restrict anonymous = 2
   map to guest = Never

[oracle]
   path = /home/ubuntu
   valid users = ubuntu
   read only = no
   follow symlinks = no
   wide links = no
```

Camadas de proteção: não há porta 139/445 na Security List da Oracle; o firewall da VM rejeita tudo que não vem do Tailscale; o Samba só escuta no IP do Tailscale e só aceita `100.64.0.0/10`.

Detalhe importante: com `interfaces = tailscale0` o Samba **não** escuta no IP do Tailscale (a interface é ponto a ponto). A forma que funcionou foi informar o endereço com máscara `/24`. Se o IP do Tailscale da Oracle mudar, atualizar essa linha e reiniciar o `smbd`.

## 5. Manutenção

| Tarefa | Como |
|---|---|
| Trocar a senha | `sudo smbpasswd ubuntu` (e refazer o `cmdkey` no Windows) |
| Ver quem está conectado | `sudo smbstatus` |
| Reiniciar | `sudo systemctl restart smbd` |
| Ver onde escuta | `sudo ss -tlnp \| grep :445` (só `127.0.0.1` e `<TAILSCALE_ORACLE_VM_IP>`) |
| Validar a configuração | `sudo testparm -s` |
| Adicionar outro compartilhamento | acrescentar uma seção `[nome]` com `path`, `valid users`, e garantir permissão de leitura do usuário no caminho |
| Desativar | `sudo systemctl disable --now smbd` |
| Remover o usuário Samba | `sudo smbpasswd -x ubuntu` |
| Logs | `/var/log/samba/` |

## 6. Troubleshooting

| Sintoma | Causa provável | Correção |
|---|---|---|
| Script: "Oracle não responde (Tailscale desligado?)" | Tailscale parado no notebook | passo 1; testar `ping <TAILSCALE_ORACLE_VM_IP>` |
| "A senha é inválida" ou o Windows pede senha | credencial errada ou ausente | `cmdkey /delete:<TAILSCALE_ORACLE_VM_IP>` e repetir o passo 3 |
| Erro 53 / caminho de rede não encontrado, mas o ping responde | `smbd` parado ou escutando só no loopback | `systemctl status smbd` e `ss -tlnp \| grep :445`; conferir a linha `interfaces` |
| Funciona e depois de reiniciar a VM não | `smbd` subiu antes do Tailscale | o drop-in `after-tailscale.conf` resolve; `sudo systemctl restart smbd` |
| Não vejo `/opt` ou `/var/lib/openbot` | só `/home/ubuntu` é compartilhado | criar outro compartilhamento com permissões adequadas (cuidado com o Vaultwarden) |

## 7. Segurança

- O `J:` dá acesso de leitura e escrita a tudo em `/home/ubuntu`, inclusive `.ssh` e as credenciais do OpenCode (`.local/share/opencode/auth.json`). Proteger a senha do Samba e do Windows.
- Não abrir 139/445 na Security List nem no firewall da VM.
- Não compartilhar `/opt/vaultwarden` nem a pasta de dados do OpenBot.

## 8. Histórico de mudanças

- 2026-11-03 — Instalação do Samba na Oracle, compartilhamento `oracle` só pelo Tailscale, criação do usuário Samba, drop-in do systemd, e mapeamento do `J:` no `SwitchDrives.ps1`.