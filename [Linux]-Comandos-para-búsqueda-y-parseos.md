## Búsquedas de archivos en Linux

Los siguientes son comandos que pueden ser usados como referencia para hacer búsquedas de archivos y demás utilizando find, awk, y otros.

**Buscar archivos mayores a cierto tamaño**

find . -type f -size +50M -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'
<br>
-- Incluir más detalle
<br>
find . -type f -size +50M -exec ls -lh {} \; | awk '{ print "FECHA MODIFICACION: "$6" "$7" "$8 " ARCHIVO: " $9 ": " $5 }'

**Sumatorias de datos en logs**

Primero se deben buscar los IN BEGIN 
<br>
tail 20150525stats.log | grep "IN BEGIN" | awk '{print $7}' | tr -d "[],"
<br>
_Es ideal que se guarde en un archivo y después hacer la sumatoria por AWK_
<br>
awk '{sum += $7} END {print sum}' 20150525stats.log
<br>
-- Buscar en un log con el formato: 2012-03-06 11:34:48,657 blah blah blah..., en donde la hora sea entre 8 y 22
<br>
awk -F'[: ]' '$2 >= 8 && $2 <= 22 { print }'
<br>
-- Por minuto (si el campo de minuto es 35)
<br>
cat log.log | awk -F'[: ]' '{ if($3 == 35) print $0 }'
<br>
cat log.log | awk -F'[: ]' '{ if($3 == 35) print $0 }' | grep "IN BEGIN" | awk '{print $7}' | tr -d "[],"
<br>
cat log.log | grep "IN BEGIN" | awk -F'[: ]' '{ if($3 == 35) print $9 }' | tr -d "[]," | awk '{sum += $1} END {print sum}'

**Filtrar archivos (tipo CDR) con separadores**

En este caso el separador es "|" y se debe validar donde la columna 7 ($7) sea "3", y además la columna 8 ($8) sea mayor a 7
<br>
cat tr-transactions.log.**062014**.tmp | awk -F'|' '{if ($7 == 3) {if ($8 > 7) print $0}}'

**Borrar archivos por medio del comando FIND**

Por la fecha de modificación
<br>
find . -name "ssp-transactions.log.*" -mtime +25 -exec rm -rf {} \;
<br>

**Cambios Masivos (En listas de archivos)**

Cambiar la extensión de una lista de archivos. Por ejemplo: de .tmp a .new
<br>
for f in *.tmp; do mv $f `basename $f .tmp`.new; done;
<br>

Cambiar el prefijo de una lista de archivos
<br>
for name in TRD*; do newname=TDR"$(echo "$name" | cut -c4-)"; mv "$name" "$newname"; done;
<br>
-- Otra manera de realizarlo
<br>
for f in TRD*; do mv "$f" "TDR${f#TRR}"; done

**Abrir un archivo (log) en donde la fecha es dinámica**

Ejemplo de log de ACS donde la fecha cambia
<br>
cat  acs.log-`date +'%Y%m%d'` | grep "SN:\[" | awk -F 'SN:' '{print$2}' | awk -F ' HardwareVersion:' '{print$1}' | sort | uniq -c | awk '{if($1 > 1){print$0}}' | sort -n




