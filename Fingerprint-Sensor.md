## Allgemeine Informationen:
Versorgungsspannung: 5V

Fingerprint imaging time: 1,0s

Baudraten: 9600, 19200, 28800, 38400, 57600 (default)

Kommunikationsschnittstelle: UART

## Anschluss des Sensors
Es werden 4 Male-Female-Leitungen benötigt, um den Sensor mit dem Raspberry Pi zu verbinden. Die schwarze Leitung (GROUND) wird mit einem der Ground-Pins des Raspberry Pis (z.B. Pin 06) und die rote (VCC) mit einem der 5V-Pins (z.B. Pin 04) verbunden. Die weiße Leitung (RX = Receive) wird mit dem TX-Pin (TX = Transmit, Pin 08) und die gelbe Leitung (TX) mit dem RX-Pin (Pin 10) auf dem Raspberry Pi verbunden.

Wird der Sensor an die Stromversorgung angeschlossen, sollte er einmal kurz blinken.

## Verwendung
Der Raspberry Pi schickt über die UART-Schnittstelle Befehle an den Sensor. Der Sensor antwortet bei Erhalt des Befehls mit einem Acknowledgement und führt den Befehl aus.

Das Script **SerialTest.py** soll Befehle an den Sensor schicken. Leider werden keine Acknowledgements erhalten, weshalb davon ausgegangen werden muss, dass das Script nicht korrekt funktioniert.

Weitere Informationen zur Kommunikation und konkreten Befehlen sind in dem Datenblatt des Fingerprint Sensors beschrieben:
[FingerprintSensor_Datasheet](https://github.com/HWRmeetsTierpark/HWRTP-documents/blob/master/Hardware/FingerprintSensor_Datasheet.pdf "FingerprintSensor_Datasheet")