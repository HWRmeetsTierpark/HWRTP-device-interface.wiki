Zur Simulation des Eintritts und Austritts wurde ein physischer Knopf benutzt. Das Script **EntryLed.py**, schaltet bei Knopfdruck eine LED an bzw. aus. Ist die LED an (HIGH), wird der Eintritt simuliert. Ist die LED aus (LOW), wird der Austritt simuliert.
Das Script muss parallel zum **Python_Client.py** Script laufen, also in einem weiteren Shellfenster gestartet werden.

### Aufbau

<img src="https://github.com/HWRmeetsTierpark/HWRTP-device-interface/blob/master/Images/RasperryPi_LED_BUTTON_Steckplatine.png" width="48">
![Schaltplan](https://github.com/HWRmeetsTierpark/HWRTP-device-interface/blob/master/Images/RasperryPi_LED_BUTTON_Steckplatine.png)

Pin 04 - 5V
Pin 06 - Ground
Pin 40 - Input für den Button (EntryLed.py)
Pin 38 - Output für die LED (EntryLed.py)
Pin 36 - Input: Damit das Python_Client.py Script den Status der LED abfragen kann, wird die LED mit einer weiteren Leitung an den Pin 36 angeschlossen.