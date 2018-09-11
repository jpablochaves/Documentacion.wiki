## ¿Como instalar JDK a partir del tar.gz?
<br>
Se debe descargar la versión de JDK que se desea instalar 
<br>
[http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

<br>
Una vez descargada se debe mover al servidor donde se instalará por FTP (por lo general con acceso SSH se hace a través de SFTP)
<br><br>
### Pasos
<br>
Crear directorio de java en /usr/java/ (se sugiere ahi, pero puede ser en otro lado)
<br>
mkdir /usr/java/
<br><br>
Moverse al directorio y copiar el archivo tar.gz
<br>
cd /usr/java/
<br>
cp jdk-8u181-linux-x64.tar.gz /usr/java/
<br><br>
Descomprimir el archivo tar.gz
<br>
tar zxvf jdk-8u181-linux-x64.tar.gz




