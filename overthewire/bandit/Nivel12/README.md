# Bandit Level 12 -> 13

## 1. Informacion del reto

- **Plataforma:** OverTheWire
- **Reto** Bandit Level 12 -> 13
- **Categoria** Linux / Analisis de Documentos
- **Dificultad** Facil

## 2. Objetivo

Encontrar la contrasena hacia el siguiente nivel.

El documento a investigar en el reto es un volcado hexadecimal ilegible el cual se ha comprimido varias veces.

## 3. Analisis inicial

Para empezar, he inspeccionado los documentos disponible mediante 'ls' y luego 'file data.txt'.

El comando 'file' identifico el documento como un texto ASCII, indicando que no es directamente un archivo comprimido.
Pero despues de inspeccionar su contenido mediante 'cat', he identificado que se trata de una representacion hexadecimal.

## 4. Metodologia y solucion

### Paso 1: Crear un directorio temporal para trabajar

- Por seguridad, no tenemos permiso para trabajar en el directorio actual. Por eso necesitamos crear un directorio temporal.
'mktemp -d'
'cd [directorio temporal]'
- Una vez dentro del directorio temporal copiamos y trasladamos el archivo "data.txt" a donde estamos.
'cp ~/data.txt .'

### Paso 2: Reconstruir el archivo binario

'xxd -r data.txt > data'

- El comando 'xxd -r' revierte el volcado hexadecimal y reconstruye el archivo binario original.

### Paso 3: Identificar el formato del archivo

'file data'

- La salida revelara el formato de compresion.

### Paso 4: Descomprimir el archivo

Repetir las identificaciones y descomprimir en base a ello.

Herramientas utiles:

-gzip
-bzip2
-tar

- Cuando son archivos gzip o bzip2, descomprimir mediante 'gzip -d' o 'bzip -d'. 
- Recomendable cambiar el nombre del archivo generado al formato correspondiente: ejem. 'mv archivo mv archivo.gz && gzip -d archivo.gz'
- Los tar es un archivador(contenedor), no un compresor. Por eso al hacer 'tar -xf archivo', el archivo original se mantiene y obtenemos un archivo nuevo.

### Paso 5: Obtener la contrasena

Una vez extraido todo usar el comando 'cat' para isnpeccionar.

La salida sera la contrasena para el nivel 13.

## 5. Conceptos clave

- Volcados hexadecimales y reconstruccion binaria.
- Identificacion de formato de archivos.
- Herramientas de linea de comandos de linux.
- Extraccion y compresion de archivos.
- Trabajando con directorios temporales.

## 6. Aprendido

Las extensiones de los archivos no siempre son fiables para identificar el formato de archivo.

El comando 'file' es util para identificar archivos desconocidos antes de intentar procesarlos.

## 7. Referencias

- https://en.wikipedia.org/wiki/Hex_dump
- https://overthewire.org/wargames/bandit/bandit13.html
