# 04 — Placa em Ponte e IP estático (Netplan)

## 1. Placa em Ponte no VirtualBox

Com a VM desligada: *Configurações → Rede → Adaptador 1 → Conectado a: **Placa em modo Bridge*** e, em **Nome**, a placa de rede cabeada do PC.

No modo Bridge, a placa virtual da VM fica ligada à placa física do PC, e a VM aparece no switch do laboratório como mais um computador. É isso que permite que VMs em PCs diferentes conversem.

| PC | Placa física usada no Bridge |
|:--|:--|
| PC1 | Realtek PCIe GbE Family Controller |
| PC2 | Realtek PCIe GbE Family Controller |
| PC3 | Realtek PCIe GbE Family Controller |
| PC4 | Realtek PCIe GbE Family Controller |

As 8 VMs abaixo estão com o Adaptador 1 em **Placa em modo Bridge**, ligado à placa cabeada Realtek, com MAC próprio:

![G3-PC1-VM1 em Bridge](imagens/pc1_virtualbox_bridge_vm1.jpg)

![G3-PC1-VM2 em Bridge](imagens/pc1_virtualbox_bridge_vm2.jpg)

![G3-PC2-VM1 em Bridge](imagens/pc2_virtualbox_bridge_vm1.jpg)

![G3-PC2-VM2 em Bridge](imagens/pc2_virtualbox_bridge_vm2.jpg)

![G3-PC3-VM1 em Bridge](imagens/pc3_virtualbox_bridge_vm1.jpg)

![G3-PC3-VM2 em Bridge](imagens/pc3_virtualbox_bridge_vm2.jpg)

![G3-PC4-VM1 em Bridge](imagens/pc4_virtualbox_bridge_vm1.jpg)

![G3-PC4-VM2 em Bridge](imagens/pc4_virtualbox_bridge_vm2.jpg)

## 2. Arquivo Netplan

Arquivo: `/etc/netplan/00-installer-config.yaml`. Modelo da VM1 (`g3-pc1-vm1`):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.49/28
```

- `dhcp4: false`: endereço fixo, sem DHCP.
- `addresses`: IP e máscara em notação CIDR.
- Sem `routes` e sem `nameservers`: a rede do grupo não tem gateway nem DNS. Sem rota padrão, a VM só alcança a própria sub-rede.
- Indentação com 2 espaços por nível, sem Tab.

Em cada VM muda só o endereço. Os 8 arquivos estão em [configs/netplan/](configs/netplan/).

| VM | Endereço no Netplan |
|:--|:--|
| g3-pc1-vm1 | 192.168.26.49/28 |
| g3-pc1-vm2 | 192.168.26.50/28 |
| g3-pc2-vm1 | 192.168.26.51/28 |
| g3-pc2-vm2 | 192.168.26.52/28 |
| g3-pc3-vm1 | 192.168.26.53/28 |
| g3-pc3-vm2 | 192.168.26.54/28 |
| g3-pc4-vm1 | 192.168.26.55/28 |
| g3-pc4-vm2 | 192.168.26.56/28 |

Arquivo editado na VM base (`g3-pc4-vm1`, IP .55):

![Netplan da g3-pc4-vm1](imagens/g3-pc4-vm1_netplan.jpg)

Nas VMs clonadas, o endereço foi trocado a partir do da base (`.55`), por exemplo na `g3-pc1-vm1`:

```bash
sudo sed -i 's/192.168.26.55/192.168.26.49/' /etc/netplan/00-installer-config.yaml
```

## 3. Aplicação e conferência

```bash
sudo netplan generate        # confere a sintaxe
sudo netplan apply
ip -4 addr show enp0s3
ip route
```

Saída esperada na `g3-pc1-vm1` (obtida na VM):

```
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.26.49/28 brd 192.168.26.63 scope global enp0s3
       valid_lft forever preferred_lft forever
```

O `brd 192.168.26.63` confirma o broadcast da sub-rede /28 do grupo.

Tabela de rotas (exemplo da `g3-pc1-vm2`):

```
administrador@g3-pc1-vm2:~$ ip route
192.168.26.48/28 dev enp0s3 proto kernel scope link src 192.168.26.50
```

Existe só a rota da própria sub-rede, criada automaticamente pelo kernel a partir do IP e da máscara. Não há linha `default`: sem gateway, a VM alcança apenas os endereços de 192.168.26.48 a .63.

![ip route na g3-pc1-vm2](imagens/g3-pc1-vm2_ip_route.jpg)

![IP e /etc/hosts da g3-pc1-vm1](imagens/g3-pc1-vm1_ip_addr.jpg)

![IP da g3-pc2-vm2 (192.168.26.52)](imagens/g3-pc2-vm2_ip_addr.jpg)

![IP da g3-pc3-vm1 (192.168.26.53)](imagens/g3-pc3-vm1_ip_addr.jpg)
