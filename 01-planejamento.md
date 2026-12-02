# 01 — Planejamento

## 1. Sub-rede do grupo

A turma **bsi-26-2** usa a rede `192.168.26.0/24`, dividida em sub-redes /28. O Grupo X usa a sub-rede que começa em `16 × X`. Para o **Grupo 3**: 16 × 3 = **48**.

| Item | Valor | Cálculo |
|:--|:--|:--|
| Endereço de rede | 192.168.26.48 | 16 × 3 |
| Máscara | 255.255.255.240 (/28) | 32 − 28 = 4 bits de host; 256 − 2⁴ = 240 |
| Total de endereços | 16 | 2⁴ |
| Endereços úteis | 14 (.49 a .62) | 16 − rede − broadcast |
| VMs do grupo | .49 a .56 | 8 primeiros úteis |
| Livres | .57 a .62 | 6 endereços |
| Broadcast | 192.168.26.63 | 48 + 15 |
| Gateway | nenhum | a rede do grupo não tem saída para outras redes |

## 2. Endereçamento, nomes e FQDN

Formato do hostname: `gX-pcY-vmZ`. Domínio: `grupo3.bsi-26-2.maceio.lab`.

| VM | PC | Hostname | Interface / modo | IP / máscara | FQDN |
|:--:|:--:|:--|:--|:--|:--|
| VM1 | PC1 | g3-pc1-vm1 | enp0s3 · Bridge | 192.168.26.49/28 | g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab |
| VM2 | PC1 | g3-pc1-vm2 | enp0s3 · Bridge | 192.168.26.50/28 | g3-pc1-vm2.grupo3.bsi-26-2.maceio.lab |
| VM3 | PC2 | g3-pc2-vm1 | enp0s3 · Bridge | 192.168.26.51/28 | g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab |
| VM4 | PC2 | g3-pc2-vm2 | enp0s3 · Bridge | 192.168.26.52/28 | g3-pc2-vm2.grupo3.bsi-26-2.maceio.lab |
| VM5 | PC3 | g3-pc3-vm1 | enp0s3 · Bridge | 192.168.26.53/28 | g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab |
| VM6 | PC3 | g3-pc3-vm2 | enp0s3 · Bridge | 192.168.26.54/28 | g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab |
| VM7 | PC4 | g3-pc4-vm1 | enp0s3 · Bridge | 192.168.26.55/28 | g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab |
| VM8 | PC4 | g3-pc4-vm2 | enp0s3 · Bridge | 192.168.26.56/28 | g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab |

## 3. Bloco do /etc/hosts

Igual nas 8 VMs (arquivo: [configs/hosts](configs/hosts)):

```
# Grupo 3 - bsi-26-2 - grupo3.bsi-26-2.maceio.lab
192.168.26.49    g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab    g3-pc1-vm1
192.168.26.50    g3-pc1-vm2.grupo3.bsi-26-2.maceio.lab    g3-pc1-vm2
192.168.26.51    g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab    g3-pc2-vm1
192.168.26.52    g3-pc2-vm2.grupo3.bsi-26-2.maceio.lab    g3-pc2-vm2
192.168.26.53    g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab    g3-pc3-vm1
192.168.26.54    g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab    g3-pc3-vm2
192.168.26.55    g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab    g3-pc4-vm1
192.168.26.56    g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab    g3-pc4-vm2
```

## 4. Usuários

Os mesmos em todas as VMs, com diretório em `/home/<usuário>` e shell `/bin/bash`:

| Usuário | Função |
|:--|:--|
| `administrador` | administrador da VM (sudo) |
| `luan.honorio` | integrante |
| `lucas.honorio` | integrante |
| `amanda.cauponi` | integrante |
| `antonio.victor` | integrante |

## 5. Topologia

![Topologia do Grupo 3](imagens/topologia-grupo3.png)

Os 4 PCs do laboratório ficam ligados ao switch da rede `172.20.20.0/22`. Cada PC roda 2 VMs com a placa em **Placa em Ponte**, então as 8 VMs aparecem no switch como computadores comuns. A sub-rede `192.168.26.48/28` é um segmento lógico que trafega pelo mesmo switch físico; como não tem gateway, as VMs só falam entre si.
