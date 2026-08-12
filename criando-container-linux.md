## Criando container no Linux

É possível criar um container em uma distribuição Linux sem uso do Docker, por exemplo. Temos que instalar uma distribuição e depois isolar do host.

Temos que instalar um pacote **debootstrap** para instalar uma distribuição do Debian.

```bash
sudo apt install debootstrap
```

Após a instalação, executamos o comando para que a distribuição seja instalada em um local especificado.

```bash
sudo debootstrap stable /debian https://deb.debian.org/debian  
```

Depois da instalação podemos isolar a distribuição.

```bash
unshare --mount --uts --ipc --net --map-root-user --user --pid --fork chroot /debian bash
```

Talvez seja preciso montar algumas coisas dentro do container.

```bash
mount -t proc none /proc
mount -t sysfs none /sys
mount -t tmpfs none /tmp  
```


## Namespaces

São recursos do Kernel do Linux que permite isolar processos do ambiente quando estamos usando o Docker. São os responsáveis por fazer o container ter seu próprio ambiente, ou seja, processos, pontos de montagens, etc, fazendo com que um container não interfira no outro em tempo de execução.
