# HTB Starting Point – Meow

## Objetivo
En este laboratorio vamos a entrar a la máquina **Meow** de Hack The Box. La idea es reconocer qué servicio está abierto, conectarnos y encontrar la flag para completar el ejercicio.

> Todo esto se realiza dentro del entorno de práctica de Hack The Box.

## Paso 1. Iniciar la máquina
Entramos a Hack The Box, buscamos la máquina **Meow** y presionamos para iniciar la máquina. Cuando queda activa, la plataforma muestra la dirección IP que tenemos que usar.

![Captura 1](imagenes/captura_01.png)

## Paso 2. Abrir el entorno de trabajo
Abrimos Pwnbox, que es el entorno que nos da HTB para trabajar. Desde ahí podemos usar una terminal y ejecutar los comandos necesarios.

![Captura 2](imagenes/captura_02.png)

## Paso 3. Identificar la IP del objetivo
Antes de empezar, copiamos la IP que aparece en la página de la máquina. En este caso, la dirección que se ve en las capturas es `10.129.198.152`.

![Captura 3](imagenes/captura_03.png)

## Paso 4. Abrir una terminal
Dentro de Pwnbox abrimos la terminal. Desde ahí vamos a hacer el reconocimiento de la máquina.

![Captura 4](imagenes/captura_04.png)

## Paso 5. Escanear los puertos
Usamos Nmap para revisar qué puertos están abiertos en la máquina:

```bash
nmap -sC -sV 10.129.198.152
```

Con `-sC` ejecutamos scripts básicos de reconocimiento y con `-sV` intentamos identificar las versiones de los servicios.

![Captura 5](imagenes/captura_05.png)

## Paso 6. Revisar los resultados
En el resultado del escaneo aparece abierto el puerto `23/tcp`, que corresponde al servicio **Telnet**. Este dato es importante porque nos indica por dónde podemos intentar conectarnos.

![Captura 6](imagenes/captura_06.png)

## Paso 7. Conectarse por Telnet
Como encontramos Telnet abierto, intentamos conectarnos usando la IP de la máquina:

```bash
telnet 10.129.198.152
```

![Captura 7](imagenes/captura_07.png)

## Paso 8. Probar el usuario indicado por el laboratorio
Cuando aparece el pedido de inicio de sesión, probamos con el usuario `root`. En este laboratorio se permite entrar sin escribir contraseña, así que dejamos ese campo vacío y presionamos Enter.

![Captura 8](imagenes/captura_08.png)

## Paso 9. Confirmar que estamos dentro
Si la conexión funciona, aparece la consola de la máquina remota. Eso significa que logramos acceder al sistema mediante Telnet.

![Captura 9](imagenes/captura_09.png)

## Paso 10. Buscar la flag
Una vez dentro, listamos los archivos para ubicar la flag y luego mostramos su contenido:

```bash
ls
cat flag.txt
```

La flag es el texto que pide la plataforma para validar que completamos el laboratorio.

![Captura 10](imagenes/captura_10.png)

## Paso 11. Enviar las respuestas de las preguntas
Volvemos a la página de Meow y completamos las preguntas que aparecen en las tareas. Según lo que fuimos viendo durante el ejercicio, las respuestas principales son:

| Pregunta | Respuesta |
|---|---|
| ¿Qué significa VM? | Virtual Machine |
| ¿Qué herramienta usamos para escribir comandos? | Terminal |
| ¿Qué servicio se usa para conectarse a la VPN de HTB? | OpenVPN |
| ¿Cómo se llama la herramienta de escaneo de red? | Nmap |
| ¿Qué servicio está abierto en el puerto 23? | Telnet |
| ¿Qué usuario permite entrar sin contraseña? | root |

![Captura 11](imagenes/captura_11.png)

## Paso 12. Completar el laboratorio
Pegamos la flag obtenida en el campo de la última tarea y enviamos la respuesta. Si todo está correcto, HTB marca el ejercicio como completado.

![Captura 12](imagenes/captura_12.png)

## Otras capturas del procedimiento

En estas imágenes también se ven las pruebas realizadas en la terminal, la conexión y las respuestas que se fueron completando en la plataforma.

![Captura 13](imagenes/captura_13.png)

![Captura 14](imagenes/captura_14.png)

![Captura 15](imagenes/captura_15.png)

![Captura 16](imagenes/captura_16.png)

![Captura 17](imagenes/captura_17.png)

![Captura 18](imagenes/captura_18.png)

![Captura 19](imagenes/captura_19.png)

![Captura 20](imagenes/captura_20.png)

![Captura 21](imagenes/captura_21.png)

## Resultado
Pudimos entrar a la máquina Meow aprovechando que Telnet estaba abierto y que el usuario `root` no necesitaba contraseña en este laboratorio. Después encontramos la flag y completamos las tareas.

## Comandos utilizados

```bash
nmap -sC -sV 10.129.198.152
telnet 10.129.198.152
ls
cat flag.txt
```
