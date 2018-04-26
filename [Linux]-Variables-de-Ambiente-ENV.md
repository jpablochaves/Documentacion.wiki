## ¿Como poner un mensaje personalizado al iniciar sesión?

En el home se deben de tener los archivos .bashrc y .bash_profile (ocultos) con permisos 644 y que pertenezcan al usuario, después de esto dentro de cada archivo debe ir lo siguiente:

PS1="[glassfish@\h$ ~]"
export PS1

Donde h es el hostname del servidor<br> 
[glassfish@ftp-vta$ ~]whoami <br>
glassfish
