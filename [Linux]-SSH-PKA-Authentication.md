**Tomado de:** http://nepezingo.blogspot.com/2013/06/linux-autenticacion-con-ssh-pka-sin.html

"En condiciones de seguridad confirmada, es decir, que tenemos certeza y control de los equipos y del usuario que utilizamos para ingresar por medio de SSH, es posible modificar el método de autenticación con el demonio SSH. En algunos escenarios es útil basar la autenticación por medio de intercambio de llaves públicas, en inglés PKA (Public Key Authentication). Por ejemplo, para la ejecución de scripts automatizados y remotos es muy útil basar la autenticación por medio de la llave pública, de este modo se disminuye el tiempo de respuesta y la complejidad del script para interactuar con los elementos remotos."  Luis G.


***
**Primer Paso**
Generar la llave en el equipo local y esto se puede lograr con el siguiente comando:

![Key Generation](Documentacion/Images/sshkeygen.png)


