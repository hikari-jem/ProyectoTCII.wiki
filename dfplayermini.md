# DFPLAYER MINI

Es un módulo decodificador de hardware diseñado para leer archivos de audio (MP3/WAV). Cuenta con una ranura para memoria Micro SD y un pequeño amplificador de audio de 3W integrado.

Función en el proyecto: Recibe comandos del ESP32 vía comunicación Serial (UART) indicando qué pista reproducir. Al tener hardware dedicado, realiza todo el procesamiento de decodificación de audio, evitando que el ESP32 se sature o se congele, y envía la señal de audio a la bocina.

![MP3](https://newbiely.com/images/tutorial/mini-mp3-player-pinout.jpg)

Imagen obtenida [da clic aqui](https://newbiely.com/tutorials/raspberry-pico/raspberry-pi-pico-mini-mp3-player-module)