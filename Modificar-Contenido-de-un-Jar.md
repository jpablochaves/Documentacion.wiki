## Modificar un archivo de properties de un archivo tipo Jar

-- Desempaquetar el archivo a modificar del "Jar"
unzip APLICACION.jar Archivo.properties

-- Ubicar el archivo con "vim" y modificar su contenido, posteriormente incluirlo nuevamente en el archivo
zip -f APLICACION.jar Archivo.properties

