# Saídas do script de validação

Colocar aqui os 8 arquivos gerados em cada VM com:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

Arquivos esperados: `validacao-g3-pc1-vm1.txt`, `validacao-g3-pc1-vm2.txt`, `validacao-g3-pc2-vm1.txt`, `validacao-g3-pc2-vm2.txt`, `validacao-g3-pc3-vm1.txt`, `validacao-g3-pc3-vm2.txt`, `validacao-g3-pc4-vm1.txt`, `validacao-g3-pc4-vm2.txt`.

Para tirar o arquivo da VM, use `scp` a partir de outra máquina do grupo ou fotografe o resumo final e digite o resultado em `06-testes.md`.
