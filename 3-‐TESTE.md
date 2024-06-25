## Observação
* Os testes foram realizados em um computador com conexão cabeada (Cat5).

* Foram transferidos 3 arquivos de diferentes tamanhos: 10 MB, 100 MB e 1000 MB.

# Criação dos arquivos
* No computador servidor, acessamos a pasta intranetcom o comandocd /intranet/ 

* Usaremos o seguinte comando para a criação dos arquivos:sudo dd if=/dev/urandom of="/intranet/arquivo1000MB" bs=1000000 count=1000

* Repita esse comando fazendo as alterações possíveis para a criação dos outros arquivos.

_arquivo1000MB = nome do arquivo._

_count=1000 = tamanho do arquivo._
![teste servidor](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/55dcb544-ffec-49c1-a7d6-2e830eda9b6d)
#Testes

*  OBS: neste momento, usaremos o computador CLIENTE.

#  Arquivo de transferência de 1000 MB

*  Usaremos o seguinte comando para transferir arquivos:time rsync -avh --info=progress2 --stats /media/intranet/arquivo1000MB /home/cliente/teste
![teste cliente](https://github.com/toniellima/SERVIDOR.NFS/assets/117127841/ef80daca-891c-461d-b640-c5dddc5e31ba)




