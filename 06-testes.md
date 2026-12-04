# 06 — Testes

Os testes foram feitos em duas fases:

1. **Teste no PC4**, com as 8 VMs ligadas no mesmo computador, em Placa em Ponte. Esta fase conferiu nomes, IPs, usuários e SSH antes da distribuição.
2. **Teste final entre PCs**, com 2 VMs em cada um dos 4 PCs do laboratório, como pede o enunciado.

## 1. Ping (IP, apelido e FQDN)

### Fase 1 — pelo apelido, da g3-pc1-vm1 para a g3-pc4-vm2

```
administrador@g3-pc1-vm1:~$ ping -c 2 g3-pc4-vm2
PING g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab (192.168.26.56) 56(84) bytes of data.
64 bytes from g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab (192.168.26.56): icmp_seq=1 ttl=64 time=1.93 ms
64 bytes from g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab (192.168.26.56): icmp_seq=2 ttl=64 time=0.816 ms

--- g3-pc4-vm2.grupo3.bsi-26-2.maceio.lab ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.816/1.372/1.928/0.556 ms
```

O apelido `g3-pc4-vm2` foi resolvido pelo `/etc/hosts` para o FQDN e para o IP `192.168.26.56`, sem perda de pacotes.

![Ping e SSH a partir da g3-pc1-vm1](imagens/g3-pc1-vm1_ping_ssh.jpg)

### Fase 2 — entre PCs diferentes (IP, apelido e FQDN)

Da `g3-pc1-vm1` (PC1) para a `g3-pc3-vm1` (outro computador):

```
administrador@g3-pc1-vm1:~$ ping -c 3 192.168.26.53
PING 192.168.26.53 (192.168.26.53) 56(84) bytes of data.
64 bytes from 192.168.26.53: icmp_seq=1 ttl=64 time=1.83 ms
64 bytes from 192.168.26.53: icmp_seq=2 ttl=64 time=1.26 ms
64 bytes from 192.168.26.53: icmp_seq=3 ttl=64 time=1.89 ms

--- 192.168.26.53 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
rtt min/avg/max/mdev = 1.261/1.660/1.887/0.283 ms

administrador@g3-pc1-vm1:~$ ping -c 3 g3-pc3-vm1
PING g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53) 56(84) bytes of data.
64 bytes from g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53): icmp_seq=1 ttl=64 time=2.05 ms
64 bytes from g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53): icmp_seq=2 ttl=64 time=1.27 ms
64 bytes from g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53): icmp_seq=3 ttl=64 time=0.986 ms

--- g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2005ms
rtt min/avg/max/mdev = 0.986/1.437/2.052/0.450 ms

administrador@g3-pc1-vm1:~$ ping -c 3 g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab
PING g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53) 56(84) bytes of data.
64 bytes from g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53): icmp_seq=1 ttl=64 time=1.78 ms
64 bytes from g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53): icmp_seq=2 ttl=64 time=0.922 ms
64 bytes from g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.53): icmp_seq=3 ttl=64 time=1.42 ms

--- g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 0.922/1.375/1.783/0.353 ms
```

Os três testes (IP, apelido e FQDN) chegaram ao mesmo destino, `192.168.26.53`, com 0% de perda. O tempo de 1 a 2 ms é compatível com uma rede local passando pelo switch do laboratório, e o `ttl=64` mostra que não houve roteador no caminho (mesma sub-rede, sem gateway).

![Ping por IP, apelido e FQDN entre PCs](imagens/g3-pc1-vm1_ping_entre_pcs.jpg)

### Fase 2 — do PC4 para o PC2

```
administrador@g3-pc4-vm2:~$ ping -c 3 g3-pc2-vm1
PING g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51) 56(84) bytes of data.
64 bytes from g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51): icmp_seq=1 ttl=64 time=3.63 ms
64 bytes from g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51): icmp_seq=2 ttl=64 time=2.30 ms
64 bytes from g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51): icmp_seq=3 ttl=64 time=2.29 ms

--- g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
```

![Ping do PC4 para o PC2](imagens/g3-pc4-vm2_ping_pc2.jpg)

### Fase 2 — ping por IP entre os PCs

Pings feitos com os usuários dos integrantes, a partir das 8 VMs (PC1, PC2, PC3 e PC4), para as VMs dos outros PCs. O `ping` rodou sem `-c` e foi encerrado com Ctrl+C; a estatística final mostra quantos pacotes foram enviados e recebidos.

| Origem | Destino | Enviados / recebidos | Perda |
|:--|:--|:--:|:--:|
| g3-pc1-vm1 (.49) | g3-pc1-vm2 (.50) | 485 / 485 | 0% |
| g3-pc1-vm1 (.49) | g3-pc3-vm1 (.53) | 18 / 18 | 0% |
| g3-pc1-vm1 (.49) | g3-pc3-vm2 (.54) | 102 / 102 | 0% |
| g3-pc1-vm1 (.49) | g3-pc2-vm1 (.51) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc1-vm2 (.50) | g3-pc1-vm1 (.49) | 1247 / 1247 | 0% |
| g3-pc1-vm2 (.50) | g3-pc3-vm1 (.53) | 51 / 51 | 0% |
| g3-pc1-vm2 (.50) | g3-pc3-vm2 (.54) | 96 / 96 | 0% |
| g3-pc1-vm2 (.50) | g3-pc2-vm1 (.51) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc2-vm1 (.51) | g3-pc3-vm1 (.53) | 3 / 3 | 0% |
| g3-pc2-vm1 (.51) | g3-pc3-vm2 (.54) | 7 / 7 | 0% |
| g3-pc2-vm1 (.51) | g3-pc1-vm1 (.49) | 11 / 11 | 0% |
| g3-pc2-vm1 (.51) | g3-pc1-vm2 (.50) | 8 / 8 | 0% |
| g3-pc2-vm1 (.51) | g3-pc4-vm1 (.55) | 8 / 8 | 0% |
| g3-pc2-vm1 (.51) | g3-pc4-vm2 (.56) | 10 / 10 | 0% |
| g3-pc2-vm1 (.51) | g3-pc2-vm2 (.52) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc2-vm2 (.52) | g3-pc2-vm1 (.51) | 11 / 11 | 0% |
| g3-pc2-vm2 (.52) | g3-pc3-vm1 (.53) | 8 / 8 | 0% |
| g3-pc2-vm2 (.52) | g3-pc3-vm2 (.54) | 12 / 12 | 0% |
| g3-pc2-vm2 (.52) | g3-pc4-vm1 (.55) | 7 / 7 | 0% |
| g3-pc2-vm2 (.52) | g3-pc4-vm2 (.56) | 9 / 9 | 0% |
| g3-pc2-vm2 (.52) | g3-pc1-vm1 (.49) | 7 / 7 | 0% |
| g3-pc2-vm2 (.52) | g3-pc1-vm2 (.50) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc3-vm1 (.53) | g3-pc3-vm2 (.54) | 10 / 10 | 0% |
| g3-pc3-vm1 (.53) | g3-pc2-vm1 (.51) | 9 / 9 | 0% |
| g3-pc3-vm1 (.53) | g3-pc2-vm2 (.52) | 10 / 10 | 0% |
| g3-pc3-vm1 (.53) | g3-pc4-vm1 (.55) | 9 / 9 | 0% |
| g3-pc3-vm1 (.53) | g3-pc4-vm2 (.56) | 15 / 9 | 40% (ver nota) |
| g3-pc3-vm1 (.53) | g3-pc1-vm1 (.49) | 9 / 9 | 0% |
| g3-pc3-vm1 (.53) | g3-pc1-vm2 (.50) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc3-vm2 (.54) | g3-pc2-vm1 (.51) | 26 / 20 | 23% (ver nota) |
| g3-pc3-vm2 (.54) | g3-pc2-vm2 (.52) | 12 / 12 | 0% |
| g3-pc3-vm2 (.54) | g3-pc4-vm1 (.55) | 7 / 7 | 0% |
| g3-pc3-vm2 (.54) | g3-pc4-vm2 (.56) | 6 / 6 | 0% |
| g3-pc3-vm2 (.54) | g3-pc1-vm1 (.49) | 8 / 8 | 0% |
| g3-pc3-vm2 (.54) | g3-pc1-vm2 (.50) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc4-vm1 (.55) | g3-pc1-vm2 (.50) | 34 / 34 | 0% |
| g3-pc4-vm1 (.55) | g3-pc1-vm1 (.49) | 15 / 15 | 0% |
| g3-pc4-vm1 (.55) | g3-pc3-vm2 (.54) | 28 / 28 | 0% |
| g3-pc4-vm1 (.55) | g3-pc3-vm1 (.53) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc4-vm1 (.55) | g3-pc2-vm2 (.52) | 18 / 18 | 0% |
| g3-pc4-vm1 (.55) | g3-pc2-vm1 (.51) | respondendo (captura antes do Ctrl+C) | — |
| g3-pc4-vm2 (.56) | g3-pc1-vm2 (.50) | 22 / 22 | 0% |
| g3-pc4-vm2 (.56) | g3-pc1-vm1 (.49) | 10 / 10 | 0% |
| g3-pc4-vm2 (.56) | g3-pc3-vm2 (.54) | 9 / 9 | 0% |
| g3-pc4-vm2 (.56) | g3-pc3-vm1 (.53) | 8 / 8 | 0% |
| g3-pc4-vm2 (.56) | g3-pc2-vm2 (.52) | 11 / 11 | 0% |
| g3-pc4-vm2 (.56) | g3-pc2-vm1 (.51) | respondendo (captura antes do Ctrl+C) | — |

**Nota sobre as perdas de 23% e 40%:** em dois pares (`g3-pc3-vm2` → `g3-pc2-vm1` e `g3-pc3-vm1` → `g3-pc4-vm2`) as respostas só começam no `icmp_seq=7`: os 6 primeiros pacotes se perderam no início e todos os seguintes voltaram (20 de 20 e 9 de 9). A perda ficou concentrada no começo do teste, enquanto a VM de destino ainda respondia ao ARP ou terminava de subir a interface, e não se repetiu ao longo dele. Nos demais pares não houve perda, e o script de validação, rodado depois com todas as VMs estáveis, registrou o ping das 8 VMs para as outras 7 sem falhas.

Nas capturas, o `ip a` e o prompt mostram a VM e o usuário de origem confirma o IP da VM e todas as respostas têm `ttl=64` (mesma sub-rede, sem roteador). A conectividade completa de cada VM com as outras 7 também é verificada pelo script de validação (seção 4), com ping e porta 22, nas 8 VMs.

![Pings por IP a partir da g3-pc1-vm1 (1)](imagens/g3-pc1-vm1_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc1-vm1 (2)](imagens/g3-pc1-vm1_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc1-vm1 (3)](imagens/g3-pc1-vm1_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc1-vm1 (4)](imagens/g3-pc1-vm1_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc1-vm2 (1)](imagens/g3-pc1-vm2_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc1-vm2 (2)](imagens/g3-pc1-vm2_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc1-vm2 (3)](imagens/g3-pc1-vm2_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc1-vm2 (4)](imagens/g3-pc1-vm2_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc4-vm1 (1)](imagens/g3-pc4-vm1_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc4-vm1 (2)](imagens/g3-pc4-vm1_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc4-vm1 (3)](imagens/g3-pc4-vm1_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc4-vm1 (4)](imagens/g3-pc4-vm1_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc4-vm1 (5)](imagens/g3-pc4-vm1_ping_ip_5.jpg)

![Pings por IP a partir da g3-pc4-vm2 (1)](imagens/g3-pc4-vm2_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc4-vm2 (2)](imagens/g3-pc4-vm2_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc4-vm2 (3)](imagens/g3-pc4-vm2_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc4-vm2 (4)](imagens/g3-pc4-vm2_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc4-vm2 (5)](imagens/g3-pc4-vm2_ping_ip_5.jpg)

![Pings por IP a partir da g3-pc2-vm1 (1)](imagens/g3-pc2-vm1_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc2-vm1 (2)](imagens/g3-pc2-vm1_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc2-vm1 (3)](imagens/g3-pc2-vm1_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc2-vm1 (4)](imagens/g3-pc2-vm1_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc2-vm2 (1)](imagens/g3-pc2-vm2_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc2-vm2 (2)](imagens/g3-pc2-vm2_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc2-vm2 (3)](imagens/g3-pc2-vm2_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc2-vm2 (4)](imagens/g3-pc2-vm2_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc3-vm1 (1)](imagens/g3-pc3-vm1_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc3-vm1 (2)](imagens/g3-pc3-vm1_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc3-vm1 (3)](imagens/g3-pc3-vm1_ping_ip_3.jpg)

![Pings por IP a partir da g3-pc3-vm1 (4)](imagens/g3-pc3-vm1_ping_ip_4.jpg)

![Pings por IP a partir da g3-pc3-vm1 (5)](imagens/g3-pc3-vm1_ping_ip_5.jpg)

![Pings por IP a partir da g3-pc3-vm1 (6)](imagens/g3-pc3-vm1_ping_ip_6.jpg)

![Pings por IP a partir da g3-pc3-vm1 (7)](imagens/g3-pc3-vm1_ping_ip_7.jpg)

![Pings por IP a partir da g3-pc3-vm2 (1)](imagens/g3-pc3-vm2_ping_ip_1.jpg)

![Pings por IP a partir da g3-pc3-vm2 (2)](imagens/g3-pc3-vm2_ping_ip_2.jpg)

![Pings por IP a partir da g3-pc3-vm2 (3)](imagens/g3-pc3-vm2_ping_ip_3.jpg)

### Fase 2 — ping por apelido e por FQDN entre os PCs

Da `g3-pc3-vm1` (PC3), com o usuário `luan.honorio`, para as VMs do PC1 e do PC2, usando `ping -c 3`:

| Destino | Apelido | FQDN | IP resolvido |
|:--|:--:|:--:|:--|
| g3-pc1-vm1 | 3 / 3, 0% | 3 / 3, 0% | 192.168.26.49 |
| g3-pc1-vm2 | 3 / 3, 0% | 3 / 3, 0% | 192.168.26.50 |
| g3-pc2-vm1 | 3 / 3, 0% | 3 / 3, 0% | 192.168.26.51 |
| g3-pc2-vm2 | 3 / 3, 0% | 3 / 3, 0% | 192.168.26.52 |

```
luan.honorio@g3-pc3-vm1:~$ ping -c 3 g3-pc1-vm1
PING g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.49) 56(84) bytes of data.
64 bytes from g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.49): icmp_seq=1 ttl=64 time=1.07 ms
64 bytes from g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.49): icmp_seq=2 ttl=64 time=1.18 ms
64 bytes from g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.49): icmp_seq=3 ttl=64 time=1.77 ms

--- g3-pc1-vm1.grupo3.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms

luan.honorio@g3-pc3-vm1:~$ ping -c 3 g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab
PING g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51) 56(84) bytes of data.
64 bytes from g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51): icmp_seq=1 ttl=64
64 bytes from g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51): icmp_seq=2 ttl=64
64 bytes from g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.51): icmp_seq=3 ttl=64

--- g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

Com o apelido, o `ping` mostra o FQDN e o IP: o `/etc/hosts` traduz o nome curto para a linha completa `IP FQDN apelido`.

![Ping por apelido a partir da g3-pc3-vm1](imagens/g3-pc3-vm1_ping_apelido.jpg)

![Ping por FQDN a partir da g3-pc3-vm1](imagens/g3-pc3-vm1_ping_fqdn.jpg)

## 2. SSH com o usuário de cada integrante

### Fase 1 — Luan (g3-pc1-vm1 → g3-pc3-vm1)

```
administrador@g3-pc1-vm1:~$ ssh luan.honorio@g3-pc3-vm1
The authenticity of host 'g3-pc3-vm1 (192.168.26.53)' can't be established.
ED25519 key fingerprint is: SHA256:UieD/VQD/fj8D6uusQtGxu/jkhiUCAhYPJROXLMMKqU
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'g3-pc3-vm1' (ED25519) to the list of known hosts.
luan.honorio@g3-pc3-vm1's password:
Welcome to Ubuntu 26.04 LTS (GNU/Linux 7.0.0-14-generic x86_64)
...
luan.honorio@g3-pc3-vm1:~$ hostname
g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab
luan.honorio@g3-pc3-vm1:~$ w
 04:49:23 up 8 min,  2 users,  load average: 0.02, 0.27, 0.20
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU  WHAT
luan.hon pts/0    192.168.26.49    04:48    2.00s  0.04s  0.01s w
administ tty1     -                04:44    4:58   0.03s  0.03s -bash
luan.honorio@g3-pc3-vm1:~$ exit
logout
Connection to g3-pc3-vm1 closed.
```

- `hostname` confirma que a sessão está na VM remota (`g3-pc3-vm1`).
- No `w`, a linha `pts/0` é a sessão SSH, vinda de `192.168.26.49` (`g3-pc1-vm1`). A linha `tty1` é o login local no console da VM.
- A pergunta `yes/no` aparece só no primeiro acesso: o cliente guarda a chave do servidor em `~/.ssh/known_hosts`.

![hostname e w na sessão SSH](imagens/g3-pc1-vm1_ssh_w.jpg)

### Fase 1 — Antônio (g3-pc1-vm1 → g3-pc2-vm2)

```
administrador@g3-pc1-vm1:~$ ssh antonio.victor@g3-pc2-vm2
The authenticity of host 'g3-pc2-vm2 (192.168.26.52)' can't be established.
ED25519 key fingerprint is: SHA256:yxOWxTjxMP7RJOnK51e5A09euhTHXNC6Hrqn0tAAAIo
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'g3-pc2-vm2' (ED25519) to the list of known hosts.
antonio.victor@g3-pc2-vm2's password:
Welcome to Ubuntu 26.04 LTS (GNU/Linux 7.0.0-14-generic x86_64)
...
antonio.victor@g3-pc2-vm2:~$
```

![SSH do antonio.victor para a g3-pc2-vm2](imagens/g3-pc1-vm1_ssh_antonio.jpg)

### Fase 2 — entre PCs diferentes

Os acessos de Luan, Lucas e Amanda partiram da `g3-pc1-vm1` (192.168.26.49, PC1); o de Antônio partiu da `g3-pc4-vm2` (192.168.26.56, PC4). Todos foram para VMs em outro computador. Em cada sessão foram rodados `hostname` e `w`.

| Integrante | Destino | `hostname` remoto | `w` (sessão SSH) |
|:--|:--|:--|:--|
| Luan | g3-pc2-vm1 (192.168.26.51) | g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab | `luan.hon pts/0 192.168.26.49` |
| Lucas | g3-pc2-vm2 (192.168.26.52) | g3-pc2-vm2.grupo3.bsi-26-2.maceio.lab | `lucas.ho pts/0 192.168.26.49` |
| Amanda | g3-pc3-vm1 (192.168.26.53) | g3-pc3-vm1.grupo3.bsi-26-2.maceio.lab | `amanda.c pts/0 192.168.26.49` |
| Antônio | g3-pc2-vm2 (192.168.26.52), a partir da g3-pc4-vm2 | g3-pc2-vm2.grupo3.bsi-26-2.maceio.lab | `antonio. pts/0 192.168.26.56` |

Exemplo (Luan):

```
administrador@g3-pc1-vm1:~$ ssh luan.honorio@g3-pc2-vm1
luan.honorio@g3-pc2-vm1's password:
Welcome to Ubuntu 26.04 LTS (GNU/Linux 7.0.0-14-generic x86_64)
...
luan.honorio@g3-pc2-vm1:~$ hostname
g3-pc2-vm1.grupo3.bsi-26-2.maceio.lab
luan.honorio@g3-pc2-vm1:~$ w
 22:50:50 up 20 min,  2 users,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU  WHAT
luan.hon pts/0    192.168.26.49    22:50    2.00s  0.01s  ?     w
administ tty1     -                22:42    42.00s 0.05s  0.05s -bash
luan.honorio@g3-pc2-vm1:~$ exit
```

Durante este teste, o hostname da `g3-pc2-vm1` estava com erro de digitação (`bsi-26-02`). Ele foi corrigido com `hostnamectl`, usando o nome da linha `127.0.1.1` do `/etc/hosts`, e o acesso foi refeito.

![SSH do luan.honorio](imagens/g3-pc1-vm1_ssh_luan.jpg)

![SSH do lucas.honorio](imagens/g3-pc1-vm1_ssh_lucas.jpg)

![SSH da amanda.cauponi](imagens/g3-pc1-vm1_ssh_amanda.jpg)

![SSH do antonio.victor, do PC4 para o PC2](imagens/g3-pc4-vm2_ssh_antonio.jpg)

## 3. Resolução de nomes

Na `g3-pc1-vm1`, consultando a `g3-pc3-vm2` pelo apelido e pelo FQDN:

```
administrador@g3-pc1-vm1:~$ getent hosts g3-pc3-vm2
192.168.26.54   g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab g3-pc3-vm2
administrador@g3-pc1-vm1:~$ getent hosts g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab
192.168.26.54   g3-pc3-vm2.grupo3.bsi-26-2.maceio.lab g3-pc3-vm2
```

Os dois nomes resolvem para `192.168.26.54` sem servidor DNS: o `getent` consulta o `/etc/hosts` local, na mesma ordem de busca usada pelo `ping` e pelo `ssh`. O script de validação repete essa verificação para os 8 apelidos e os 8 FQDN em cada VM.

![getent hosts na g3-pc1-vm1](imagens/g3-pc1-vm1_getent.jpg)

## 4. Script de validação

Seção de configuração do script, igual nas 8 VMs:

```bash
GRUPO=3
TURMA="bsi-26-2"
USUARIOS=( "luan.honorio" "lucas.honorio" "amanda.cauponi" "antonio.victor" )
ADMIN="administrador"
IFACE="enp0s3"
```

![Configuração do validacao-pf.sh](imagens/g3-pc4-vm1_validacao_config.jpg)

Execução em cada VM:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

### Pré-teste na VM base

Antes da clonagem, o script rodou na `g3-pc4-vm1` sozinha:

```
RESUMO - g3-pc4-vm1.grupo3.bsi-26-2.maceio.lab (192.168.26.55)
  Passou: 50   Falhou: 14   Avisos: 0
  Aproveitamento: 78%
```

As 14 falhas foram todas da seção 6 (ping e porta 22 para as outras 7 VMs, que ainda não existiam). Rede, hostname, `/etc/hosts`, usuários e SSH passaram.

![Pré-teste da VM base](imagens/g3-pc4-vm1_preteste.jpg)

### Teste parcial (6 VMs, sem o PC4)

Com as VMs dos PC1, PC2 e PC3 ligadas e o PC4 ausente. As 4 falhas de cada VM são o ping e a porta 22 da `g3-pc4-vm1` e da `g3-pc4-vm2`, que estavam desligadas. Todas as outras verificações (rede, Netplan, hostname, `/etc/hosts`, resolução de nomes, usuários, SSH e conectividade com as VMs ligadas) passaram.

| VM | Passou | Falhou | Avisos | Observação |
|:--|:--:|:--:|:--:|:--|
| g3-pc1-vm1 | 60 | 4 | 0 | falhas só do PC4 |
| g3-pc1-vm2 | 60 | 4 | 0 | falhas só do PC4 |
| g3-pc2-vm1 | 60 | 4 | 0 | falhas só do PC4 |
| g3-pc2-vm2 | 60 | 4 | 0 | falhas só do PC4 |
| g3-pc3-vm1 | 60 | 4 | 0 | falhas só do PC4 |
| g3-pc3-vm2 | 60 | 4 | 0 | falhas só do PC4 (hostname corrigido antes desta execução) |

![Validação parcial g3-pc1-vm1](imagens/g3-pc1-vm1_validacao_parcial.jpg)

![Validação parcial g3-pc1-vm2](imagens/g3-pc1-vm2_validacao_parcial.jpg)

![Validação parcial g3-pc2-vm1](imagens/g3-pc2-vm1_validacao_parcial.jpg)

![Validação parcial g3-pc2-vm2](imagens/g3-pc2-vm2_validacao_parcial.jpg)

![Validação parcial g3-pc3-vm1](imagens/g3-pc3-vm1_validacao_parcial.jpg)

![Validação parcial g3-pc3-vm2](imagens/g3-pc3-vm2_validacao_parcial.jpg)

### Resultado final (8 VMs ligadas nos 4 PCs)

Com as 8 VMs ligadas, 2 em cada PC, todas em Placa em Ponte na placa cabeada, o script passou em todas as verificações de todas as VMs: **Falhou: 0** e **Avisos: 0**. Cada VM confirmou o próprio IP e máscara, o Netplan, o hostname (FQDN), as 8 linhas do `/etc/hosts`, a resolução dos 16 nomes, os 5 usuários, o serviço SSH, e o ping e a porta 22 das outras 7 VMs.

| VM | IP | Passou | Falhou | Avisos | Aproveitamento |
|:--|:--|:--:|:--:|:--:|:--:|
| g3-pc1-vm1 | 192.168.26.49 | 64 | 0 | 0 | 100% |
| g3-pc1-vm2 | 192.168.26.50 | 64 | 0 | 0 | 100% |
| g3-pc2-vm1 | 192.168.26.51 | 64 | 0 | 0 | 100% |
| g3-pc2-vm2 | 192.168.26.52 | 64 | 0 | 0 | 100% |
| g3-pc3-vm1 | 192.168.26.53 | 64 | 0 | 0 | 100% |
| g3-pc3-vm2 | 192.168.26.54 | 64 | 0 | 0 | 100% |
| g3-pc4-vm1 | 192.168.26.55 | 64 | 0 | 0 | 100% |
| g3-pc4-vm2 | 192.168.26.56 | 64 | 0 | 0 | 100% |

Resultado em todas: **"VM configurada corretamente"**.

![Validação final g3-pc1-vm1](imagens/g3-pc1-vm1_validacao_final.jpg)

![Validação final g3-pc1-vm2](imagens/g3-pc1-vm2_validacao_final.jpg)

![Validação final g3-pc2-vm1](imagens/g3-pc2-vm1_validacao_final.jpg)

![Validação final g3-pc2-vm2](imagens/g3-pc2-vm2_validacao_final.jpg)

![Validação final g3-pc3-vm1](imagens/g3-pc3-vm1_validacao_final.jpg)

![Validação final g3-pc3-vm2](imagens/g3-pc3-vm2_validacao_final.jpg)

![Validação final g3-pc4-vm1](imagens/g3-pc4-vm1_validacao_final.jpg)

![Validação final g3-pc4-vm2](imagens/g3-pc4-vm2_validacao_final.jpg)
