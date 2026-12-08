# Validação

O script `validacao-pf.sh` do professor foi executado nas 8 VMs com a rede completa (2 VMs em cada um dos 4 PCs). Resultado em todas: **Passou: 64, Falhou: 0, Avisos: 0 (100%)**.

Comando usado em cada VM:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

A tabela com o resultado de cada VM e as capturas do resumo estão em [06-testes.md](../06-testes.md#resultado-final-8-vms-ligadas-nos-4-pcs). As capturas ficam em `imagens/validacao_final_pc1_pc2.png` e `imagens/validacao_final_pc3_pc4.png`.

Os 8 arquivos `validacao-g3-pcX-vmY.txt` gerados pelo `tee` estão nesta pasta: [pc1-vm1](validacao-g3-pc1-vm1.txt), [pc1-vm2](validacao-g3-pc1-vm2.txt), [pc2-vm1](validacao-g3-pc2-vm1.txt), [pc2-vm2](validacao-g3-pc2-vm2.txt), [pc3-vm1](validacao-g3-pc3-vm1.txt), [pc3-vm2](validacao-g3-pc3-vm2.txt), [pc4-vm1](validacao-g3-pc4-vm1.txt), [pc4-vm2](validacao-g3-pc4-vm2.txt). Eles foram reunidos na `g3-pc1-vm1` com `scp` pela rede do grupo e copiados para o Windows por uma segunda placa NAT temporária, com redirecionamento da porta 5222 para a 22 (Roteiro 04):

```bash
# na g3-pc1-vm1, para cada VM do grupo
scp administrador@g3-pc2-vm1:validacao-g3-pc2-vm1.txt .
```

```powershell
# no PowerShell do PC1
scp -P 5222 administrador@127.0.0.1:validacao-g3-*.txt .
```
