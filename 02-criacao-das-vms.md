# 02 — Criação das VMs

## 1. Hardware de cada VM

| Item | Valor |
|:--|:--|
| Hipervisor | Oracle VirtualBox |
| Sistema | Ubuntu Server 26.04 LTS (64-bit), kernel 7.0.0-14-generic |
| CPU | 1 |
| Memória RAM | 512 MB |
| Disco | VDI de 15 GB, alocação dinâmica |
| Placa de rede | Adaptador 1, Intel PRO/1000 MT Desktop, `enp0s3` |
| Modo da placa | NAT durante a preparação; Placa em Ponte no projeto |
| Serviço | OpenSSH Server |

> O enunciado sugere Ubuntu Server 22.04 LTS e disco de 32 GB. A VM base do grupo usa Ubuntu Server 26.04 LTS com disco de 15 GB; os comandos do projeto (Netplan, `hostnamectl`, OpenSSH) funcionam da mesma forma.

![VirtualBox com as 8 VMs do grupo](imagens/pc4_virtualbox_vms.jpg)

## 2. Estratégia: VM base + clonagem

Em vez de instalar o Ubuntu 8 vezes, o grupo preparou **uma VM base** (`G3-PC4-VM1`) e gerou as outras 7 a partir dela, como sugere o Roteiro 07.

A VM base foi reaproveitada de uma instalação existente do laboratório e **reconfigurada para o Grupo 3**:

1. Acesso administrativo recuperado pelo modo de recuperação do GRUB (*recovery mode → root*), com `mount -o remount,rw /` e `passwd administrador`.
2. Remoção dos usuários antigos com `deluser --remove-home` e conferência de arquivos órfãos com `sudo find / -xdev -nouser` (nenhum resultado).
3. Atualização dos pacotes e instalação dos utilitários, ainda em NAT:

   ```bash
   sudo apt update
   sudo apt install -y net-tools traceroute
   wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
   ```

4. Criação dos usuários do grupo ([03-usuarios.md](03-usuarios.md)), ajuste do `/etc/hosts` ([05-hostname-e-hosts.md](05-hostname-e-hosts.md)) e do Netplan ([04-rede-netplan.md](04-rede-netplan.md)).
5. Edição do script de validação com `GRUPO=3`, `TURMA="bsi-26-2"` e os usuários do grupo.
6. Limpeza antes de clonar:

   ```bash
   sudo rm -rf ~/.ssh /root/.ssh
   rm -f ~/.bash_history
   sudo rm -f /root/.bash_history
   sudo truncate -s 0 /var/log/wtmp /var/log/btmp /var/log/lastlog
   sudo journalctl --rotate
   sudo journalctl --vacuum-time=1s
   sudo rm /etc/ssh/ssh_host_*          # chaves de host SSH herdadas
   sudo truncate -s 0 /etc/machine-id   # novo machine-id em cada VM no boot
   sudo poweroff
   ```

## 3. Clonagem

1. *Arquivo → Exportar Appliance* da `G3-PC4-VM1`, gerando um `.ova`.
2. *Arquivo → Importar Appliance* do `.ova` 7 vezes, uma para cada VM: `G3-PC1-VM1`, `G3-PC1-VM2`, `G3-PC2-VM1`, `G3-PC2-VM2`, `G3-PC3-VM1`, `G3-PC3-VM2`, `G3-PC4-VM2`.
3. Em cada VM importada, **endereço MAC novo**: *Configurações → Rede → Adaptador 1 → Avançado → gerar novo MAC*. Duas VMs com o mesmo MAC no mesmo switch não se comunicam corretamente.

Endereços MAC do Adaptador 1 de cada VM (todos diferentes):

| VM | Endereço MAC |
|:--|:--|
| G3-PC1-VM1 | 08:00:27:2C:FE:1F |
| G3-PC1-VM2 | 08:00:27:7C:E2:FE |
| G3-PC2-VM1 | 08:00:27:BC:5E:A0 |
| G3-PC2-VM2 | 08:00:27:CB:61:F6 |
| G3-PC3-VM1 | 08:00:27:3A:F5:FD |
| G3-PC3-VM2 | 08:00:27:40:78:46 |
| G3-PC4-VM1 | 08:00:27:64:B4:FC |
| G3-PC4-VM2 | 08:00:27:32:A0:34 |

![Geração de novo MAC no Adaptador 1](imagens/pc4_virtualbox_mac.jpg)

## 4. Identidade própria de cada VM

Ligada cada VM, foram feitos o hostname, a linha `127.0.1.1` do `/etc/hosts` e o IP do Netplan (ver arquivos 04 e 05), além das chaves SSH novas:

```bash
sudo dpkg-reconfigure openssh-server   # recria as chaves de host SSH
sudo systemctl enable --now ssh
sudo reboot
```

O `machine-id` foi zerado na base; cada VM gera o seu no primeiro boot. Conferência: `cat /etc/machine-id` mostra um valor diferente em cada VM.

Recriação das chaves SSH e conferência na `g3-pc4-vm1`:

![Chaves SSH, hostname, IP e serviço SSH na g3-pc4-vm1](imagens/g3-pc4-vm1_ip_ssh.jpg)

Comandos aplicados na `g3-pc3-vm1`:

![Configuração da g3-pc3-vm1](imagens/g3-pc3-vm1_config.jpg)

## 5. Recriação das VMs do PC4

As VMs originais do PC4 foram apagadas do computador antes da etapa final. As duas foram recriadas a partir da `G3-PC1-VM1`, que já estava configurada:

1. Exportação da `G3-PC1-VM1` (*Arquivo → Exportar Appliance*) e importação duas vezes no PC4, como `G3-PC4-VM1` e `G3-PC4-VM2`.
2. No VirtualBox: Placa em modo Bridge na placa cabeada do PC4 e endereço MAC novo em cada uma.
3. Dentro de cada VM, nova identidade (exemplo da `G3-PC4-VM1`):

```bash
sudo hostnamectl set-hostname g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab
sudo sed -i '/^127.0.1.1/s/pc1-vm1/pc4-vm1/g' /etc/hosts
sudo sed -i 's/192.168.26.49/192.168.26.55/' /etc/netplan/00-installer-config.yaml
sudo rm /etc/ssh/ssh_host_*                  # chaves SSH herdadas
sudo dpkg-reconfigure openssh-server         # chaves SSH novas
sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup                # machine-id novo
sudo systemctl enable --now ssh
sudo reboot
```

Na `G3-PC4-VM2`, os mesmos comandos com `pc4-vm2` e `192.168.26.56`.

![Recriação da g3-pc4-vm1](imagens/g3-pc4-vm1_recriacao.jpg)

![Conferência da g3-pc4-vm1](imagens/g3-pc4-vm1_recriacao_conferencia.jpg)

![IP e SSH da g3-pc4-vm1](imagens/g3-pc4-vm1_ip_addr.jpg)

![Recriação da g3-pc4-vm2](imagens/g3-pc4-vm2_recriacao.jpg)

![Conferência da g3-pc4-vm2](imagens/g3-pc4-vm2_recriacao_conferencia.jpg)

![IP e SSH da g3-pc4-vm2](imagens/g3-pc4-vm2_ip_addr.jpg)

## 6. Distribuição nos PCs

| PC do laboratório | VMs |
|:--|:--|
| PC1 | g3-pc1-vm1, g3-pc1-vm2 |
| PC2 | g3-pc2-vm1, g3-pc2-vm2 |
| PC3 | g3-pc3-vm1, g3-pc3-vm2 |
| PC4 | g3-pc4-vm1, g3-pc4-vm2 |
