# 05 — Hostname e /etc/hosts

## 1. Hostname (FQDN)

Cada VM recebe como nome o FQDN completo: hostname curto + domínio do grupo.

```bash
sudo hostnamectl set-hostname g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab
hostname
cat /etc/hostname
```

| VM | Comando |
|:--|:--|
| g3-pc1-vm1 | `sudo hostnamectl set-hostname g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab` |
| g3-pc1-vm2 | `sudo hostnamectl set-hostname g3-pc1-vm2.grupo3.bsi-26-2.maceio.lab` |
| g3-pc2-vm1 | `sudo hostnamectl set-hostname g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab` |
| g3-pc2-vm2 | `sudo hostnamectl set-hostname g3-pc2-vm2.grupo3.bsi-26-2.maceio.lab` |
| g3-pc3-vm1 | `sudo hostnamectl set-hostname g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab` |
| g3-pc3-vm2 | `sudo hostnamectl set-hostname g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab` |
| g3-pc4-vm1 | `sudo hostnamectl set-hostname g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab` |
| g3-pc4-vm2 | `sudo hostnamectl set-hostname g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab` |

Depois do reboot, a tela de login mostra o nome novo, por exemplo:

```
Ubuntu 26.04 LTS g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab tty1

g3-pc1-vm1 login:
```

## 2. /etc/hosts

Como a rede do grupo não tem servidor DNS, a resolução de nomes é local. O `/etc/hosts` das 8 VMs tem uma linha por máquina no formato `IP  FQDN  apelido` ([configs/hosts](configs/hosts)).

A única linha diferente em cada VM é a `127.0.1.1`, que aponta para o nome da própria VM. Exemplo na `g3-pc1-vm1`:

```
127.0.0.1 localhost
127.0.1.1 g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab g3-pc1-vm1
```

Nas VMs clonadas, a linha foi ajustada a partir da base, por exemplo:

```bash
sudo sed -i '/^127.0.1.1/s/pc4-vm1/pc1-vm1/g' /etc/hosts
grep 127.0.1.1 /etc/hosts
```

Conteúdo final (exemplo da `g3-pc4-vm1`):

```
127.0.0.1 localhost
127.0.1.1 g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab g3-pc4-vm1

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
192.168.26.49 g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab g3-pc1-vm1
192.168.26.50 g3-pc1-vm2.grupo3.bsi-26-2.maceio.lab g3-pc1-vm2
192.168.26.51 g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab g3-pc2-vm1
192.168.26.52 g3-pc2-vm2.grupo3.bsi-26-2.maceio.lab g3-pc2-vm2
192.168.26.53 g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab g3-pc3-vm1
192.168.26.54 g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab g3-pc3-vm2
192.168.26.55 g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab g3-pc4-vm1
192.168.26.56 g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab g3-pc4-vm2
```

## 3. Conferência da resolução de nomes

```bash
getent hosts g3-pc4-vm2
getent hosts g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab
```

Na própria VM, o nome dela resolve para `127.0.1.1`; nas outras, para o IP da tabela.

![Rede e /etc/hosts: G3-PC1-VM1, G3-PC1-VM2, G3-PC2-VM1 e G3-PC2-VM2](imagens/rede_hosts_pc1_pc2.png)

![Rede e /etc/hosts: G3-PC3-VM1, G3-PC3-VM2, G3-PC4-VM1 e G3-PC4-VM2](imagens/rede_hosts_pc3_pc4.png)
