## Queries útiles para obtener datos de Desempeño de la BD (Sesiones y otros)

### Parámetros configurados en la BD

SELECT name, value
FROM v$parameter

### Obtener datos de SGA y PGA

System Global Area (SGA) is a group of shared memory areas that are dedicated to an Oracle “instance” 
(an instance is your database programs and RAM).

select * from v$sga;
<br>
select * from V$SGASTAT

A PGA is a memory region that contains data and control information for a server process. 
It is nonshared memory created by Oracle Database when a server process is started. 
Access to the PGA is exclusive to the server process. There is one PGA for each server process. 
Background processes also allocate their own PGAs. The total memory used by all individual PGAs is known as the total instance PGA memory, 
and the collection of individual PGAs is referred to as the total instance PGA, or just instance PGA. 

select * from v$process;
<br>
select sum(pga_used_mem) from v$process;

_Nota:_
<br>
-- PGA_USED_MEM is the memory which has been used by oracle
<br>
-- PGA_ALLOC_MEM is the actual memory which has been allocated to use (this is memory that has not been released to OS)

### Procesos

**Procesos en background**
<br>
select count(*) from v$process where BACKGROUND=1;
<br>
-- Cantidad total de procesos
<br>
select count(*) from v$process; 

### Sesiones

**Número de sesiones activas**
<br>
SELECT COUNT(*)
FROM v$session;

**Contabilizar las sesiones por usuario**

compute sum label 'Total Sessions' of sessions on 1
select username,machine,program,count(*) sessions
from v$session
group by username,machine,program
order by username,sessions desc;


**Sesiones que se encuentran activas**

SELECT sess.process, sess.status, sess.username, sess.schemaname, sql.sql_text
FROM v$session sess, v$sql sql WHERE sql.sql_id(+) = sess.sql_id AND sess.type = 'USER';

### Matar sesiones

_Importante:_ Killing sessions can be very destructive if you kill the wrong session, so be very careful when identifying the session to be killed. If you kill a session belonging to a background process you will cause an instance crash.
<br><br>
**Ubicar la sesión**
<br>
SELECT s.inst_id,
       s.sid,
       s.serial#,
       p.spid,
       s.username,
       s.program
FROM   gv$session s
       JOIN gv$process p ON p.addr = s.paddr AND p.inst_id = s.inst_id
WHERE  s.type != 'BACKGROUND';
<br>
**¿Como matarla?**
<br>
ALTER SYSTEM KILL SESSION 'sid.serial#';
<br>
ALTER SYSTEM KILL SESSION 'sid.serial#' IMMEDIATE;

Nota: El dato de serial# se obtiene del Query, el primer ALTER le solicita a la sesión morir. El segundo la termina de inmediato.

### Deadlocks

**¿Como Encontrar los objetos que se encuentran bloqueados?**
<br>
select 
   c.owner, 
   c.object_name, 
   c.object_type, 
   b.sid, 
   b.serial#, 
   b.status, 
   b.osuser, 
   b.machine 
from 
   v$locked_object a , 
   v$session b, 
   dba_objects c 
where 
   b.sid = a.session_id 
and 
   a.object_id = c.object_id;

**¿Cuales son las sesiones conflictivas?** 
<br>
select l1.sid, 'IS BLOCKING', l2.sid 
from v$lock l1, v$lock l2 
where l1.block =1 and l2.request > 0 
and l1.id1=l2.id1 
and l1.id2=l2.id2;   

Con esto se obtiene el SID de la sesión con problemas, solo se necesita el serial # para matarla.


**Obtener el serial #**
<br>
SELECT serial# FROM v$session WHERE sid=123456789

**Matar la sesión**
<br>
ALTER SYSTEM KILL SESSION '<sid>,<session#>'

**Seleccionar tablas con bloqueos**

Error presentado: _enq: TX - Row Lock Contention Error_
<br>
select a.session_id,a.oracle_username, a.os_user_name, b.owner "OBJECT OWNER", b.object_name,b.object_type,a.locked_mode from
(select object_id, SESSION_ID, ORACLE_USERNAME, OS_USER_NAME, LOCKED_MODE from v$locked_object) a,
(select object_id, owner, object_name,object_type from dba_objects) b
where a.object_id=b.object_id;
<br>

***
