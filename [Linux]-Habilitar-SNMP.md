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
### Paso 1. Respaldar el archivo de configuración actual
<br>

pruebas-10g:/etc/snmp # mv snmpd.conf snmpd.conf.backup
<br>
pruebas-10g:/etc/snmp # ls
<br>
snmpd.conf.backup
<br>

### Paso 2. Crear una configuración nueva
<br>

Se debe enviar el comando: **snmpconf -g basic_setup** 
<br>
<br>
La configuración que se realiza a continuación es básica, pero se puede restringir a 1 host, y parametrizar más.
<br>
![nfs image](https://github.com/jpablochaves/Documentacion/blob/master/images/snmpdconf.jpeg)


<br>
Tal y como se nota al final, se menciona que este archivo recién creado debe de copiarse en la ruta **/usr/share/snmp** para que sea usado por todos en el sistema.

<br>

### Paso 3. Verificar y copiar la configuración reciente en /usr/share/snmp
<br>

pruebas-10g:/etc/snmp # ls
<br>
snmpd.conf  snmpd.conf.backup
<br>
pruebas-10g:/etc/snmp # cp snmpd.conf /usr/share/snmp/
<br>
pruebas-10g:/etc/snmp # ls -ltrh /usr/share/snmp/ | grep snmpd
<br>
-rw-r--r-- 1 root root  507 2018-08-08 13:55 snmpd.conf
<br>
pruebas-10g:/etc/snmp # 
<br>


### Paso 4. Reiniciar el proceso de **snmpd** (Paso Final)
<br>

pruebas-10g:/etc/snmp # /etc/init.d/snmpd stop
<br>
Shutting down snmpd:                                                  **done**
<br>
pruebas-10g:/etc/snmp # /etc/init.d/snmpd start
<br>
Starting snmpd                                                        **done**



***


## Probar el agente desde un equipo remoto


Para hacer las pruebas se puede hacer lo siguiente:


**Por medio de _snmpwalk_, herramienta que permite leer información de snmp**
<br>

nagios@opsview:/usr/local/nagios/libexec$ snmpwalk -c public -v 2c 10.149.115.162
<br>
SNMPv2-MIB::sysDescr.0 = STRING: Linux pruebas-10g 2.6.16.60-0.21-smp #1 SMP Tue May 6 12:41:02 UTC 2008 x86_64
<br>
SNMPv2-MIB::sysObjectID.0 = OID: NET-SNMP-MIB::netSnmpAgentOIDs.10
<br>
DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (7167403) 19:54:34.03
<br>
SNMPv2-MIB::sysContact.0 = STRING: root@localhost
<br>
SNMPv2-MIB::sysName.0 = STRING: pruebas-10g
<br>
SNMPv2-MIB::sysLocation.0 = STRING: unknown
<br>


**Revisar por medio de nmap (en este caso el puerto es UDP y no TCP)**

**nmap -sU -p puerto IP**
<br>
pablo@lapjpca-P50:~$ sudo nmap -sU -p 161 10.149.115.162
<br>
Starting Nmap 7.01 ( https://nmap.org ) at 2018-08-09 09:59 CST
<br>
Nmap scan report for 10.149.115.162
<br>
Host is up (0.0017s latency).
<br>
PORT    STATE SERVICE
<br>
161/udp open  snmp
<br>
<br>
Nmap done: 1 IP address (1 host up) scanned in 0.71 seconds
<br>


***









