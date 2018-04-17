NFS (Network File System) es un protocolo que se utiliza para que tengamos un sistema de archivos distribuidos en una red de computadoras. Con esto es posible que varias computadoras se conecten en un tipo cliente-servidor para compartir información.

El siguiente ejemplo es basado en un servidor **CentOS 7**

## Servidor NFS

**Paso 1 - Instalar el servidor** <br><br>
[root@server ~]# yum install nfs-utils
<br><br>
**Paso 2 - Creación de directorios:** Estos coresponden a los repositorios donde se va a compartir la información. Los permisos se pueden ver después (por lo general es 755 o 777) <br><br>
[root@server ~]# mkdir /data<br>
[root@server ~]# chmod 777 /data
<br><br>
**Paso 3 (Exclusivo de SELinux) - Setear banderas:** Ya que Centos 7 viene con SElinux, este no permite que NFS comparta archivos, por lo que se deben activar algunas banderas para así poder compartir <br><br>
[root@server ~]# setsebool -P nfs_export_all_ro=1 nfs_export_all_rw=1
<br><br>
_nfs_export_all_ro_ Opción con la que ya podemos empezar a compartir el servicio<br>
_nfs_export_all_rw_ Opción para que todos puedan leer y escribir
<br>
Para verificar que haya sido aplicado (las banderas)
<br>
[root@server ~]# getsebool -a | grep nfs_export<br>
nfs_export_all_ro --> on<br>
nfs_export_all_rw --> on
<br><br>
**Paso 4 - Configuración en Firewall** <br><br>
[root@server ~]# firewall-cmd --permanent --add-service nfs<br>
[root@server ~]# firewall-cmd --reload
<br><br>
En caso de que se tenga deshabilitado el firewall se debe obviar ese paso 4, verificar por medio de firewall-cmd --state 
<br><br>
**Paso 5 - Habilitación de servicios** <br><br>
[root@server ~]# systemctl enable rpcbind <br>
[root@server ~]# systemctl enable nfs-server <br>
[root@server ~]# systemctl start rpcbind <br>
[root@server ~]# systemctl start nfs <br>
<br><br>
**Paso 6 - Permisos** <br><br>
Se debe modificar el archivo _/etc/exports_, ya que es ahí donde deben estar todos los directorios que queremos que estén disponibles para NFS. Se puede poner desde uno hasta los necesarios, este archivo es importante ya que aquí definimos algunos permisos y protocolos que podemos usar.
<br><br>
[root@server ~]# vi /etc/exports<br>
se debe agregar la siguiente línea:<br>
/data xxx.xxx.xx.xx/24(rw,sync,no_root_squash)
<br><br>
Explicación:<br>
-> **/data** -> Es el directorio a compartir<br>
-> **xxx.xxx.xx.xx/24** -> Es la ip de la maquina con la mascara de subred<br>
-> **rw** -> Son permisos de escritura<br>
-> **sync** -> Todos los cambios en el sistema de archivos correspondiente se vacían inmediatamente al disco; Se esperan las respectivas operaciones de escritura<br>
-> **no_root_squash** -> De forma predeterminada, cualquier solicitud de archivo realizada por el usuario root en la máquina cliente es tratada como por el usuario nobody en el servidor. Si se selecciona no_root_squash, el root en la máquina cliente tendrá el mismo nivel de acceso a los archivos del sistema como root en el servidor.
<br>
**Exportar los cambios y reiniciar los servicios**
<br>
[root@server ~]# exportfs -avr<br>
[root@server ~]# systemctl restart rpcbind<br>
[root@server ~]# systemctl restart nfs<br>


## Cliente NFS

En el lado cliente se deben instalar las utilidades NFS al igual que en el Servidor<br><br>
**Instalar utilidades**<br>
[root@client ~]# yum install nfs-utils

**Activar los servicios**<br>
[root@client ~]# systemctl enable rpcbind<br>
[root@client ~]# systemctl start rpcbind

**Crear el directorio a montar**<br>
Este directorio es el que se va a montar en nuestro Servidor<br>
[root@client ~]# mkdir /mnt/data

**Montar el directorio**<br>
[root@client ~]# mount -t nfs -o rw < IP o Servidor NFS >:/data /mnt/data<br>

**Verificación**<br>
[root@client ~]# df -h
< IP o Servidor NFS >:/data                   500G  1.7G  499G   1% /mnt/data
<br><br>
El siguiente es un ejemplo real de verificación (en este caso el cliente es Ubuntu, y el Servidor es 10.129.67.23)<br>
![nfs image](https://github.com/jpablochaves/Documentacion/blob/master/images/nfs.jpeg)


**¿Cómo Dejar persistentes los cambios?**<br>
En caso de querer que se monte el NFS cada vez que se reinicia el servidor, se debe de modificar el _fstab_ para que se automonte.<br><br>
[root@client ~]# vi /etc/fstab<br>
< IP o Servidor NFS >:/data/  /mnt/data nfs rw,sync,hard,intr 0 0<br>


### Ejemplo en donde el cliente es Ubuntu 
Cuando Ubuntu es el cliente se debe de tomar en cuenta lo siguiente:<br>

**Instalar nfs-common**<br>
sudo apt install nfs-common<br><br>
nfs-common es necesario para el comando de mount -t (especificar el tipo de filesystem)<br>
**Montar el directorio**<br>
sudo mount -t nfs 10.129.67.23:/data /mnt/data/ <br><br>
**Ejemplo real (Ubuntu Client - CentOS 7 Server)**<br>
sudo mount -t 10.129.67.23:/mnt/pcrf_logs/ /mnt/pcrf_logs/<br>
![nfs image](https://github.com/jpablochaves/Documentacion/blob/master/images/nfs.jpeg)

***

