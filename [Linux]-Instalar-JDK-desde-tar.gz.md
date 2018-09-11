## ¿Como instalar JDK a partir del tar.gz?
<br>
Se debe descargar la versión de JDK que se desea instalar 
<br>
JDK 8: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

<br>
Una vez descargada se debe mover al servidor donde se instalará por FTP (por lo general con acceso SSH se hace a través de SFTP)
<br>
<br>

### Pasos de Instalación

**Crear el directorio de Java** 
<br>
_En este caso es /usr/java/ (se sugiere ahi, pero puede ser en otro lado)_
<br>
mkdir /usr/java/
<br>
<br>
**Moverse al directorio y copiar el archivo tar.gz**
<br>
cd /usr/java/
<br>
cp jdk-8u181-linux-x64.tar.gz /usr/java/
<br>
<br>
**Descomprimir el archivo tar.gz**
<br>
tar zxvf jdk-8u181-linux-x64.tar.gz
<br>
<br>
**Configurar las alternatives (establecer los comandos default)**
<br>
update-alternatives --install /usr/bin/java java /usr/java/jdk1.8.0_181/bin/java 100
<br>
update-alternatives --install /usr/bin/javac javac /usr/java/jdk1.8.0_181/bin/javac 100
<br>
<br>
**Verificar la instalación y el comando java (con la versión)**
<br>
[root@lab-fms01 ~]# update-alternatives --display java<br>
java - status is auto.<br>
 link currently points to /usr/java/jdk1.8.0_181/bin/java<br>
/usr/java/jdk1.8.0_181/bin/java - priority 100<br>
Current `best' version is /usr/java/jdk1.8.0_181/bin/java.<br>
[root@lab-fms01 ~]# java -version<br>
java version "1.8.0_181"<br>
Java(TM) SE Runtime Environment (build 1.8.0_181-b13)<br>
Java HotSpot(TM) 64-Bit Server VM (build 25.181-b13, mixed mode)<br>
[root@lab-fms01 ~]# 
<br>
<br>
<br>
**En caso de tener varias versiones de Java se debe configurar cual se desea dejar como default utilizando el comando siguiente:**
<br>
update-alternatives --config java
<br>
<br>
[root@lab-fms01 ~]# update-alternatives --config java<br>
<br>
There is 1 program that provides 'java'.<br>
<br>
  Selection    Command<br>
-----------------------------------------------<br>
*+ 1           /usr/java/jdk1.8.0_181/bin/java<br>
<br>
Enter to keep the current selection[+], or type selection number:<br>
<br> 
<br>
<hr>

