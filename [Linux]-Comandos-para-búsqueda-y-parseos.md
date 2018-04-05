## Búsquedas de archivos en Linux

Los siguientes son comandos que pueden ser usados como referencia para hacer búsquedas de archivos y demás utilizando find, awk, y otros.

**Buscar archivos mayores a cierto tamaño**

find . -type f -size +50M -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'
<p></p>
-- Incluir más detalle
<p></p>
find . -type f -size +50M -exec ls -lh {} \; | awk '{ print "FECHA MODIFICACION: "$6" "$7" "$8 " ARCHIVO: " $9 ": " $5 }'
