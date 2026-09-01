# ESP32

Es una placa de desarrollo de alto rendimiento equipada con un microprocesador de doble núcleo, múltiples puertos de comunicación (UART, I2C), memoria no volátil y conectividad Wi-Fi/Bluetooth nativa.

Función en el proyecto: Actúa como el cerebro del sistema:

Control de Voz y Analítica: Escanea los botones arcade para disparar los audios en el módulo MP3, y mantiene un registro interno (conteo) de las palabras o frases más utilizadas. Esta estadística es vital para que los terapeutas o familiares analicen la evolución comunicativa del usuario.

Sistema de Aprendizaje Motriz/Cognitivo: Lee e interpreta los datos de inclinación mediante el protocolo I2C conectados al giroscopio/acelerómetro, traduciendo los movimientos físicos del usuario en instrucciones para rotar correctamente la figura en la actividad de aprendizaje.

Seguridad y Localización: Procesa constantemente las tramas de datos enviadas por el módulo GPS (mediante comunicación Serial/UART) para obtener las coordenadas exactas del usuario, brindando una capa extra de seguridad para los cuidadores.
![alt](https://circuitstate.com/wp-content/uploads/2022/12/ESP32-DevKit-V1-Pinout-Diagram-r0.1-CIRCUITSTATE-Electronics-2.png)
Imagen obtenida [da clic aqui](https://www.circuitstate.com/pinouts/doit-esp32-devkit-v1-wifi-development-board-pinout-diagram-and-reference/)
