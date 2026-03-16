# Práctica 3A – Servidor Web con ESP32

## Descripción

En esta práctica se implementa un **servidor web básico utilizando un ESP32**. El microcontrolador se conecta a una red WiFi en **modo estación (STA)** y crea un **servidor HTTP en el puerto 80**.

Cuando un usuario accede a la dirección IP del ESP32 desde un navegador, el dispositivo responde enviando una **página web HTML generada desde el propio código**.

## Objetivos

* Comprender el funcionamiento básico de **WiFi en el ESP32**.
* Crear un **servidor web simple** usando la librería `WebServer`.
* Acceder a la página web del ESP32 desde un navegador dentro de la misma red.

## Funcionamiento

1. El ESP32 se conecta a una red WiFi mediante **SSID y contraseña**.
2. Una vez conectado, obtiene una **dirección IP** dentro de la red.
3. Se inicia un **servidor HTTP en el puerto 80**.
4. Cuando un navegador accede a la IP del ESP32, el servidor envía una **página HTML simple**.

## Requisitos

* ESP32
* Arduino IDE
* Librerías:

  * `WiFi.h`
  * `WebServer.h`
* Conexión a una red WiFi

## Uso

1. Configurar el **SSID y contraseña** de la red WiFi en el código.
2. Subir el programa al ESP32.
3. Abrir el **monitor serie** para obtener la dirección IP asignada.
4. Introducir la IP en un navegador para visualizar la página web generada por el ESP32.

## Resultado esperado

Al acceder a la dirección IP del ESP32 desde un navegador, se mostrará una **página web simple generada por el microcontrolador**.
