**Tomado de:** http://nepezingo.blogspot.com/2013/06/linux-autenticacion-con-ssh-pka-sin.html

"En condiciones de seguridad confirmada, es decir, que tenemos certeza y control de los equipos y del usuario que utilizamos para ingresar por medio de SSH, es posible modificar el método de autenticación con el demonio SSH. En algunos escenarios es útil basar la autenticación por medio de intercambio de llaves públicas, en inglés PKA (Public Key Authentication). Por ejemplo, para la ejecución de scripts automatizados y remotos es muy útil basar la autenticación por medio de la llave pública, de este modo se disminuye el tiempo de respuesta y la complejidad del script para interactuar con los elementos remotos."  Luis G.


***
**Primer Paso**

Generar la llave en el equipo local y esto se puede lograr con el siguiente comando:
![ssh image](https://github.com/jpablochaves/Documentacion/blob/master/images/sshkeygen.jpeg)

**Segundo Paso**

Seguidamente debemos copiar esta llave al equipo remoto puede hacerse, sobreescribiendo el archivo de authorized_keys2 con el siguiente comando:<p>&nbsp;</p>
scp -P $puerto_equipo remoto ~/.ssh/id_rsa.pub jonathan@$ip_equipo_remoto:.ssh/authorized_keys2

Ahora debería de poderse conectar mediante ssh sin necesidad de digitar la contraseña:

Si por alguna razón nos da un error con el siguiente texto:<p>&nbsp;</p>
"Agent admitted failure to sign using the key." entonces, ejecutamos el siguiente comando:<p>&nbsp;</p>
ssh-add

***
**Recordar**

En la computadora Linux local se encuentra el id_rsa en _/home/usuario/.ssh_ Mientras que en la remota (que deseamos accesar sin autenticación) se tiene que incluir el id_rsa en _/home/usuario/.ssh/authorized_keys_ <p>&nbsp;</p>
Si no se encuentra el archivo authorized_keys se puede crear


Los permisos que debe de tener este directorio son 700 y el archivo de 600 mínimo (chmod 600 authorized_keys)

***
