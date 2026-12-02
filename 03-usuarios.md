# 03 — Usuários

Cada VM tem o usuário `administrador` e um usuário para cada integrante, no formato `nome.sobrenome`, em minúsculas e sem acentos. Os usuários foram criados na VM base, então todas as 8 VMs têm o mesmo conjunto.

## 1. Criação

```bash
sudo useradd -m -s /bin/bash luan.honorio
sudo passwd luan.honorio

sudo useradd -m -s /bin/bash lucas.honorio
sudo passwd lucas.honorio

sudo useradd -m -s /bin/bash amanda.cauponi
sudo passwd amanda.cauponi

sudo useradd -m -s /bin/bash antonio.victor
sudo passwd antonio.victor
```

- `-m`: cria o diretório `/home/<usuário>`.
- `-s /bin/bash`: define o shell de login.
- `passwd`: define a senha (pedida duas vezes, sem aparecer na tela).

Forma equivalente com laço `for` (Roteiro 03):

```bash
for u in luan.honorio lucas.honorio amanda.cauponi antonio.victor; do
  sudo useradd -m -s /bin/bash "$u"
  sudo passwd "$u"
done
```

## 2. Verificação

```bash
getent passwd luan.honorio lucas.honorio amanda.cauponi antonio.victor
ls -l /home
```

Saída na `g3-pc1-vm2`:

```
administrador@g3-pc1-vm2:~$ getent passwd luan.honorio lucas.honorio amanda.cauponi antonio.victor
luan.honorio:x:1006:1006::/home/luan.honorio:/bin/bash
lucas.honorio:x:1007:1007::/home/lucas.honorio:/bin/bash
amanda.cauponi:x:1008:1008::/home/amanda.cauponi:/bin/bash
antonio.victor:x:1009:1009::/home/antonio.victor:/bin/bash
```

Cada linha mostra usuário, UID, GID, diretório pessoal e shell: os 4 têm `/home/<usuário>` e `/bin/bash`, como pede o enunciado. Como as VMs nasceram da mesma base, os UIDs são iguais em todas.

![getent passwd na g3-pc1-vm2](imagens/g3-pc1-vm2_getent_passwd.jpg)

Saída de `ls /home`:

```
administrador  amanda.cauponi  antonio.victor  luan.honorio  lucas.honorio
```

![Usuários criados na VM base](imagens/g3-pc4-vm1_usuarios.jpg)

O script de validação também confere, em cada VM, se cada usuário existe, se tem diretório em `/home` e se o shell é `/bin/bash` (seção 4 da saída).
