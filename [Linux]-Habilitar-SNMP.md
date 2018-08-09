# Habilitar el protocolo de la capa de Aplicación SNMP

Verificar que exista el agente en el servidor. El agente es **snmpd**

pruebas-10g:~ # cd /etc/snmp/
<br>
pruebas-10g:/etc/snmp # ls
<br>
snmpd.conf
<br>
pruebas-10g:/etc/snmp # ls -ltrh
<br>
total 4.0K
<br>
-rw------- 1 root root 811 2008-04-23 20:24 snmpd.conf
<br>


Una vez que se tiene verificado se debe configurar:
<br>
<br>
### 1er paso. Respaldar el archivo de configuración actual
<br>

pruebas-10g:/etc/snmp # mv snmpd.conf snmpd.conf.backup
<br>
pruebas-10g:/etc/snmp # ls
<br>
snmpd.conf.backup
<br>

### 2do paso. Crear una configuración nueva
<br>

Se debe enviar el comando: **snmpconf -g basic_setup** 















