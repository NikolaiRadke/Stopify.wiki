# Stopify einrichten

Diese Anleitung ist für die Arduino-IDE ausgelegt. Wer etwas anderes verwendet, sollte sich aber schnell einfinden und in der REgel ohnehin auskennen.

### Arduino IDE vorbereiten
Zunächst muss die Unterstützung für den ESP32 installiert werden:
  
1. ``` Datei > Einstellungen ``` öffnen.  
2. Auf das Symbol hinter ``` Zusätzliche Bordverwalter-URLs ``` klicken.  
3. ``` https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json ``` eintragen.  
4. Auf ``` OK ``` klicken.  
5. Nun ``` Werkeuge > Board > Board-Verwaltung ``` öffnen.  
6. Die Boardunterstützung ``` esp32 by Espressif Systems ``` auswählen und ``` Installieren ``` drücken.

Nun müssen noch die benötigten Bibliotheken installiert werden:  
  
1. ``` Werkzeuge > Bibliotheken verwalten ``` öffnen.
2. In der Bibliotheksverwaltung nach **base64** suchen und ``` Installieren ``` drücken.
3. Nochmal in der Bibliotheksverwaltung nach **arduinoFFT** suchen und ``` Installieren ``` drücken.

Damit ist die IDE vorbereitet, um den Stopify-Sketch auf ESP32 laden zu können.

### Den Stopify-Sketch vorbereiten
Dazu werden Client ID, Client Secret und der Refresh-Token benötigt, die im vorherigen Kapitel erzeugt wurden. Der Sketch **Stopify.ino** befindet sich im Verzeichnis  ``` src/Stopify ``` und muss ebenfalls angepasst werden:  
  
1.


