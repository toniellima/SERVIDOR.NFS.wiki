## Instalação
**Na máquina cliente, execute o comando `sudo apt install nfs-common`**

**Quando solicitado, tecle se confirme.**
![common](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/b30f3fce-e40a-4019-8517-ff235ae5ae8a)

## Configuração
# Macarrão para acesso

* **Iremos criar uma pasta para acesso no cliente.**
* **Para isso, usaremos o comando `sudo mkdir /media/intranet`**
![intranet](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/6a9e709f-9819-498d-bfb9-bb179ef741a9)

# Editar /etc/fstab
* Iremos adicionar nosso link do servidor.
* Para isso, acesse o arquivo` /etc/fstab` com o comando `sudo nano /etc/fstab`
* Iremos adicionar, no final do arquivo, a seguinte linha:`**192.168.2.116:/intranet /media/intranet nfs rw 0 0**`

_OBS: 192.168.2.116 é equivalente ao IP do servidor. Adicione o do seu servidor._

![fstab](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/495fbf15-e2ff-4f96-96a5-2122aa2154de)

_Salve o arquivo com `Ctrl + O` e tecle `enter`._

# Montar o diretório
* Agora, vamos montar o diretório com IP do servidor.
* Usaremos o comando `sudo mount 192.168.2.116:/intranet /media/intranet`
![sudo mount IP](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/02b5345c-00ac-432b-b94b-7998b18094da)
1. **Usaremos o comando `df -h` para verificar se foi montado corretamente.**

![verificar montagem](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/3544d474-1c27-47ce-939c-a87cd30714ec)
