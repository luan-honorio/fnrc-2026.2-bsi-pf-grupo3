# Projeto Final — FNRC BSI 2026.02 — Grupo 3

Rede virtualizada com 8 VMs Ubuntu Server distribuídas em 4 PCs do laboratório, em modo Placa em Ponte (Bridge), com endereçamento estático na sub-rede **192.168.26.48/28**, nomes no domínio **grupo3.bsi-26-2.maceio.lab** e os mesmos usuários em todas as máquinas.

Disciplina: Fundamentos de Redes de Computadores — IFAL Campus Maceió.
Enunciado: [alaelson/fnrc_bsi_2026.2 — projeto-final](https://github.com/alaelson/fnrc_bsi_2026.2/tree/main/projeto-final)

## Integrantes

| Integrante | Usuário nas VMs | GitHub |
|:--|:--|:--|
| Luan Honorio | `luan.honorio` | [luan-honorio](https://github.com/luan-honorio) |
| Lucas Honorio | `lucas.honorio` | [lucashon](https://github.com/lucashon) |
| Amanda Cauponi | `amanda.cauponi` | [AmandaCauponi1](https://github.com/AmandaCauponi1) |
| Antônio Victor | `antonio.victor` | [antoniovictor2k](https://github.com/antoniovictor2k) |

## Resumo da rede

| Item | Valor |
|:--|:--|
| Rede / máscara | 192.168.26.48/28 (255.255.255.240) |
| Endereços das VMs | 192.168.26.49 a 192.168.26.56 |
| Endereços livres | 192.168.26.57 a 192.168.26.62 |
| Broadcast | 192.168.26.63 |
| Gateway | nenhum (a rede do grupo não tem saída) |
| Domínio | grupo3.bsi-26-2.maceio.lab |

## Documentação

| Arquivo | Conteúdo |
|:--|:--|
| [01-planejamento.md](01-planejamento.md) | Endereçamento, nomes, usuários e topologia |
| [02-criacao-das-vms.md](02-criacao-das-vms.md) | Hardware das VMs, VM base e clonagem |
| [03-usuarios.md](03-usuarios.md) | Criação dos usuários dos integrantes |
| [04-rede-netplan.md](04-rede-netplan.md) | Placa em Ponte e IP estático de cada VM |
| [05-hostname-e-hosts.md](05-hostname-e-hosts.md) | Hostname (FQDN) e `/etc/hosts` |
| [06-testes.md](06-testes.md) | Testes de ping, ssh, resolução de nomes e script de validação |

## Arquivos de configuração e evidências

- [configs/hosts](configs/hosts): bloco do `/etc/hosts` usado nas 8 VMs
- [configs/netplan/](configs/netplan/): arquivo Netplan de cada VM
- [validacao/](validacao/): saída do `validacao-pf.sh` em cada VM
- [imagens/](imagens/): capturas de tela de evidência
