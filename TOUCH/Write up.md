## Touch
https://app.hackthebox.com/machines/Touch

# Objetivo:
En la máquina de «Layover», descubriste un nombre y un código de confirmación de reserva. ¿Quizás te resulten útiles aquí? Jenny Crawford / KS7X2M

# Paso a paso
1) Primero inciamos la máquina del ejercicio y verificamos los puertos y servicios disponibles (Capt 1)
2) Luego verificamos 

cat touch_scan.txt
# Nmap 7.993 scan initiated Sun Dec 20 16:30:05 2026 as: /usr/lib/nmap/nmap --privileged -sC -sV -Pn -p- -oN touch_scan.txt 10.129.243.39
Nmap scan report for 10.129.243.39
Host is up (0.15s latency).
Not shown: 65531 filtered tcp ports (no-response)
PORT     STATE SERVICE       VERSION
--------135/tcp  open  msrpc         Microsoft Windows RPC
--------3389/tcp open  ms-wbt-server Microsoft Terminal Service
--------5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
--------8443/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Did not follow redirect to /login
|_http-cors: GET POST PUT OPTIONS
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

4) Luego ingresamos a http:ip/8443, con el protocolo http y tcp, que es donde aparece la api.
5) Se nos abre el portal (Capt 2) Probando y revisando, nos damos cuenta que el "Forgot password no es un botón, tiene un "?"" con un mensaje: LA contraseña es la serie del dispositivvo, ubicado en tu DeviceHub packaging, y para encontrar eso vamos a api/status, el otro archivo que encontramos (Capt 3.png)
6) Nos dirije a una especie de dashboard de aeropuerto (Capt 4)
7) A partir de ahí, nos dirigimos al check in, con el usuario y la contraseña que nos da ese portal.
Capt 6
8) Al escanear pasaporte nos sale error Capt 7
9) Probamos apagar el scanner, qeu es lo que nos daba error, y aparece (Capt 8)
10) Y dentro del portal tambien encontre esta session dentro del dashboard  (Capt 9)
Para la segunda flag, luego de varias horas, entendimos que podría ser la que figura en los logs pero no terminó de funcionar.