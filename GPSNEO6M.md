El módulo GPS NEO-6M es un dispositivo de posicionamiento global económico y preciso que se conecta fácilmente a tarjetas como Arduino o ESP32 para obtener ubicación, velocidad y hora.

![Modulo GPS](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTqUbxsu4nFKN9JRjGtI0o9uX0aU4lq8DP69a8jCihvuEN9W_9cpg5jGCtF&s=10)

# Características principales

* Chip: u-blox NEO-6M.
* Voltaje de alimentación: 3.3V a 5V (cuenta con regulador interno).
* Comunicación: Serial UART (puerto TX y RX) a una velocidad predeterminada de 9600 bps.
* Antena: Incluye antena cerámica integrada o externa para captar señal de los satélites.
* Uso: Ideal para proyectos al aire libre con Arduino, Raspberry Pi o drones. No funciona bajo techo. 


# Conexión básica con ESP32
* VCC: Conectar o 3.3V de la tarjeta.
* GND: Conectar a Tierra (GND).
* TX: Conectar al pin RX de la ESP32.
* RX: Conectar al pin TX de la ESP32.

# Función en el proyecto
Este sensor se va a usar para saber la ubicación en tiempo real del usuario monitoreado por los responsables, por cuestiones de seguridad