# ¿Qué es?
Es un sensor electrónico microelectromecánico (MEMS) que mide la fuerza lineal y la rotación de un objeto.

Básicamente, le permite a un sistema electrónico saber exactamente cómo se está moviendo y cuál es su orientación en el espacio tridimensional.

![alt](https://naylampmechatronics.com/img/cms/Blog/Tutorial%20MPU6050/Ejes%20MPU6050.jpg)

Estos componentes se integran en una sola placa y suelen conectarse a microcontroladores (como un ESP32) o computadoras de placa reducida (como una Raspberry Pi) utilizando protocolos de comunicación en serie, siendo I2C el más común.

# ¿Qué hace el acelerómetro?
## ¿Qué mide?
Aceleración lineal (ejes X, Y, Z) y la fuerza de gravedad estática.
## Aplicación práctica
Detectar si el objeto avanza, frena, vibara o calcular su inclinación respecto al suelo leyendo hacia dónde "tira" la gravedad.
# ¿Qué hace el giroscopio?
## ¿Qué mide?
Velocidad angular (rotación sobre los ejes X, Y, Z).
## Aplicación Práctica
Medir qué tan rápido está girando o rotando el objeto sobre su propio centro, independientemente de la gravedad.
# Función en el proyecto
Se va a utilizar para hacer una aplicación en la que el usuario pueda manipular objetos dentro de la pantalla en diferentes actividades como acomodar figuras dependiendo la forma, rotar o trasladar dichas figuras, etc.