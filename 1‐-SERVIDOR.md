## Instalação
**Abra o terminal e execute a seguinte linha de comando:`sudo apt install nfs-kernel-server`**
**Quando solicitado, tecle `y` e confirme.**
![instalação kernel](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/f7383519-2de2-4752-82ab-2a7d69841e14)

## Configuração
# Criar pasta para compartilhar
* Iremos adicionar a pasta `intranet` no final do arquivo atribuindo a ela algumas permissões.
* Dessa forma, a pasta terá leitura, escrita e atualização automática.
* Usar o comando `sudo nano /etc/exports`
![intran](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/f6bcbe82-a064-4f63-9905-a26afd441501)

# Editar /etc/exportações
Iremos adicionar a pasta `intranet` no final do arquivo atribuindo a ela algumas permissões.

Dessa forma, a pasta terá leitura, escrita e atualização automática.

Usar o comando `sudo nano /etc/exports`
![exports](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/f9955c2a-1d1e-4489-bf7e-b099e830fd3c)

* Insira, no final do arquivo, a linha `/intranet *(rw,sync,no_subtree_check,no_root_squash`)
![squash](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/fb19e430-4437-4e5d-afe6-aea0a2fb3da7)

> _Salve o arquivo utilizando `Ctrl + O` e tecle `enter`._


# Editar /etc/hosts.deny
Iremos, agora, configurar as permissões. Dessa forma, recomendamos editar o arquivo `hosts.deny`

Para isso, abra o arquivo com o comando `sudo nano /etc/hosts.deny`

* No final do arquivo, insira a seguinte linha: ALL: `portmap, lockd, mountd, rquotad`
![hosts](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/956a52c9-fcb3-4d1f-9eba-f75df0585650)

>_ Salve o arquivo utilizando `Ctrl + O` e tecle `enter`._

## Editar /etc/hosts.allow
* Agora, liberaremos o acesso a `hosts` específicos.
* Para isso, use o comando `sudo nano /etc/hosts.allow` onde faremos as alterações.

**`sudo nano /etc/hosts.allow`**

Insira as seguintes linhas no final do arquivo.
OBS: o IP que aparece nos prints, indica o endereço da rede do CLIENTE.
![IP cliente](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/fe91c2fc-19bf-4a54-972c-682ea3e8db6b)

## Reiniciar o serviço NFS

* para finalizar esta parte, iremos reiniciar o serviço NFS.
* Para isso, use o comando `sudo /etc/init.d/nfs-kernel-server restart`
![restart kernel](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/123f12bb-b490-41e7-bcfb-f1bbbd858f4e)







