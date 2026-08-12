# Configurações

### PID namespace

Permite que o container tenha seu próprio identificador de processos. Mas, quando procurado na máquina host ele será encontrado com outro identificador.

### Net namespace

Permite que cada container tenha sua própria interface de rede e portas. Para que dois ou mais container possam se comunicar precisar criar duas interfaces. Uma para o container que normalmente é eth* e uma para o host que normalmente é veth* e as duas ficam em modo bridge na interface Docker0 do host.

### Mnt namespace

A evolução do chroot. Ele permite que um sistema de arquivo seja dono dos pontos de montagem e sistema de arquivos raiz. Ele garante que processos de sistema de arquivo não seja visto por outro sistema com outro Mnt namespace.

### IPC namespace

Disponibiliza um SystemV IPC e uma fila de mensagens POSIX.

### UTS namespace

Isola o hostname, versão do OS, nome do domínio, etc.

### User namespace

Responsável por manter um mapa de usuários em cada container.

## Cgroups

Gerencia a restrição e auditoria de grupos de processos do Kernel do Linux.

Podemos instalar o pacote cgroup-tools no Ubuntu para disponibilizar alguns recursos do Cgroups.

Precisamos instalar o pacote

```bash
sudo apt install cgroup-tools
```

O comando cgcreate permite criar grupos de controle para o container. O comando abaixo informa os nomes dos grupos e, no final, o nome que é tux.

```bash
cgcreate -g cpu,memory,blkio,devices,freezer:tux
```
