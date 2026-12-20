## Touch
https://app.hackthebox.com/machines/Dancing

# Objetivo:
Dancing is a very easy Windows machine which introduces the Server Message Block (SMB) protocol, its enumeration and its exploitation when misconfigured to allow access without a password.
Bloques de mensajes del servidor

# Paso a paso
1) ¿Qué significa el acrónimo SMB de 3 letras?
- Server Message Block
2) ¿Qué puerto utiliza SMB para operar?
- Puerto 445 (Capt 1)
3) Cuál es el nombre del servicio del puerto 445 que apareció en nuestro escaneo de Nmap?
- microsoft-ds (Capt 2 y Capt 3)
4) ¿Cuál es la 'bandera' o 'switch' que podemos usar con la utilidad smbclient para 'listar' las comparticiones SMB disponibles en Dancing?
- -L (Capt 4)
5) ¿Cuántos recursos compartidos hay en Dancing?
- Hay 4 recursos (Capt 5)
6) ¿Cuál es el nombre del recurso compartido al que finalmente podemos acceder con una contraseña en blanco?
- Workshares (Capt 6)
7) ¿Cuál es el comando que podemos usar dentro del shell SMB para descargar los archivos que encontramos?
- get



