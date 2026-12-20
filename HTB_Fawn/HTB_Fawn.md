# Hack The Box - Fawn

## Objetivo

En este laboratorio vamos a revisar un servicio FTP, conectarnos usando un usuario anónimo y descargar un archivo del servidor. La idea es ir haciendo los pasos y entender para qué sirve cada comando.

> **Importante:** la dirección IP de la máquina cambia. En los comandos hay que reemplazar `IP_OBJETIVO` por la dirección que aparece en Hack The Box cuando iniciamos la máquina.

## 1. Entender qué es FTP

Primero tenemos que saber qué significa FTP. Es la sigla de **File Transfer Protocol**, que es un protocolo que permite transferir archivos entre equipos.

![Primera pregunta sobre FTP](imagenes/01_inicio_tarea_ftp.png)

La respuesta de esta pregunta es:

```text
File Transfer Protocol
```

## 2. Identificar el puerto de FTP

FTP normalmente utiliza el puerto **21** para establecer la conexión. Este dato nos sirve para saber qué puerto tenemos que buscar cuando hagamos el escaneo.

![Pregunta sobre el puerto](imagenes/02_respuesta_ftp.png)

La respuesta es:

```text
21
```

## 3. Protocolo seguro parecido a FTP

FTP transmite los datos sin cifrar, por lo que otra persona podría llegar a ver la información que se envía. Existe otro protocolo que permite hacer algo parecido, pero de forma segura y usando SSH. Se llama **SFTP**.

![Pregunta sobre el protocolo seguro](imagenes/03_pregunta_sftp.png)

La respuesta es:

```text
SFTP
```

## 4. Comprobar que la máquina responde

Antes de empezar a investigar los servicios, podemos comprobar si la máquina está conectada usando `ping`. Este comando envía paquetes ICMP para comprobar si recibimos una respuesta.

```bash
ping IP_OBJETIVO
```

En este caso, la respuesta de la pregunta es:

```text
ping
```

## 5. Encontrar la dirección IP objetivo

En la página de la máquina de HTB aparece la dirección IP que tenemos que analizar. En la captura se puede ver la IP utilizada durante este laboratorio.

![Dirección IP de la máquina](imagenes/04_ip_objetivo.png)

Hay que copiar la dirección que nos aparece a nosotros, porque puede ser distinta.

## 6. Escanear los puertos y servicios

Ahora usamos Nmap para revisar los puertos más comunes y obtener información de los servicios que están funcionando.

```bash
nmap -sC IP_OBJETIVO
```

La opción `-sC` ejecuta scripts básicos de Nmap para conseguir más información sobre los servicios encontrados.

![Resultado del escaneo de Nmap](imagenes/05_escaneo_servicio_ftp.png)

En el resultado vemos que el puerto **21/tcp** está abierto y que corresponde al servicio FTP. También aparece que el inicio de sesión anónimo está permitido y que hay un archivo llamado `flag.txt`.

## 7. Averiguar el sistema operativo

Para intentar identificar el sistema operativo usamos la opción `-O` de Nmap. Como este análisis necesita permisos especiales, lo ejecutamos con `sudo`.

```bash
sudo nmap -O IP_OBJETIVO
```

![Detección del sistema operativo](imagenes/06_deteccion_sistema_operativo.png)

En el resultado se muestra información relacionada con Linux y MikroTik RouterOS. Para la pregunta del laboratorio, el sistema operativo identificado por el servicio se responde como:

```text
Unix
```

## 8. Identificar la versión de FTP

También podemos usar Nmap para detectar la versión del servicio que está abierto.

```bash
sudo nmap -sV IP_OBJETIVO
```

La opción `-sV` intenta averiguar qué versión del servicio está funcionando en el puerto encontrado.

![Versión del servicio FTP](imagenes/07_version_ftp.png)

En este caso aparece **vsftpd 3.0.3**. Esa es la respuesta que tenemos que ingresar en HTB.

## 9. Comprobar si permite el acceso anónimo

En el resultado del primer escaneo también aparece el mensaje `Anonymous FTP login allowed`. Esto significa que el servidor permite iniciar sesión sin tener una cuenta personal.

![Nmap indica que el acceso anónimo está permitido](imagenes/08_acceso_anonimo_detectado.png)

El nombre de usuario que se utiliza para este tipo de acceso es:

```text
anonymous
```

## 10. Conectarse al servidor FTP

Para conectarnos usamos el comando `ftp` seguido de la dirección IP de la máquina.

```bash
ftp IP_OBJETIVO
```

Cuando pide el nombre de usuario escribimos `anonymous`. Después solicita una contraseña. En este tipo de acceso normalmente se puede dejar vacía y presionar Enter.

![Conexión al servidor FTP](imagenes/09_conexion_ftp_anonimo.png)

Si el inicio de sesión funciona, el servidor muestra el mensaje `Login successful`.

![Inicio de sesión exitoso y código de respuesta](imagenes/10_login_correcto_codigo_230.png)

El código que acompaña ese mensaje es:

```text
230
```

## 11. Ver los comandos disponibles

Una vez dentro del cliente FTP podemos consultar los comandos disponibles escribiendo `?`.

```text
?
```

Esto muestra una lista de las opciones que podemos utilizar dentro de FTP. En la pregunta del laboratorio, el comando que se pide es:

```text
?
```

## 12. Listar los archivos del servidor

Para ver qué archivos hay en el directorio actual usamos `ls`.

```text
ls
```

![Listado de archivos del servidor](imagenes/11_listado_archivos_ftp.png)

En el resultado aparece el archivo `flag.txt`. Ese es el archivo que tenemos que descargar para terminar el ejercicio.

La respuesta de esta pregunta es:

```text
ls
```

## 13. Descargar el archivo

Para descargar un archivo desde FTP se utiliza el comando `get`, seguido del nombre del archivo.

```text
get flag.txt
```

La respuesta que pide HTB sobre el comando de descarga es:

```text
get
```

Después de descargarlo, salimos del cliente FTP escribiendo `bye` o `exit`. El archivo queda guardado en el directorio local desde el que iniciamos el cliente.

## 14. Leer la flag

Ya fuera del cliente FTP, podemos mostrar el contenido del archivo descargado con `cat`.

```bash
cat flag.txt
```

El texto que aparece es la flag que tenemos que copiar y enviar en la sección **Submit Single Flag** de Hack The Box.

![Laboratorio completado](imagenes/13_tarea_completada.png)