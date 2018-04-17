NFS (Network File System) es un protocolo que se utiliza para que tengamos un sistema de archivos distribuidos en una red de computadoras. Con esto es posible que varias computadoras se conecten en un tipo cliente-servidor para compartir información.

El siguiente ejemplo es basado en un servidor **CentOS 7**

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