# Stopify einrichten

Diese Anleitung ist für die **Arduino-IDE** ausgelegt. Wer etwas anderes verwendet, sollte sich aber schnell zurecht finden und kennt sich in der Regel ohnehin bereits aus.

### Arduino IDE vorbereiten
Zunächst muss die **Unterstützung für den ESP32** installiert werden:
  
1. ``` Datei > Einstellungen ``` öffnen.  
2. Auf das Symbol hinter ``` Zusätzliche Bordverwalter-URLs ``` klicken.  
3. Folgende URL eintragen: ``` https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json ```.  
4. Auf ``` OK ``` klicken.  
5. Nun ``` Werkzeuge > Board > Board-Verwaltung ``` öffnen.  
6. In der Liste ``` esp32 by Espressif Systems ``` auswählen und auf ``` Installieren ``` klicken.

Anschließend müssen noch die benötigten **Bibliotheken** installiert werden:  
  
1. ``` Werkzeuge > Bibliotheken verwalten ``` öffnen.
2. In der Bibliotheksverwaltung nach **base64** suchen und ``` Installieren ``` drücken.
3. Danach in der Bibliotheksverwaltung nach **arduinoFFT** suchen und ebenfalls ``` Installieren ``` drücken.
  
Jetzt ist die IDE vorbereitet, um den Stopify-Sketch auf ESP32 laden zu können.

### Den Stopify-Sketch vorbereiten
Dazu werden die folgenden Zugangsdaten benötigt (siehe vorheriges Kapitel):
* **Client ID**
* **Client Secret**
* **Refresh Token**
  
Der Sketch **Stopify.ino** befindet sich im Verzeichnis  ``` src/Stopify ``` und muss an folgenden Stellen angepasst werden:  
  
1. Zeile 40: bei ``` ssid = ""; ``` die **SSID** des eigenen 2,4 GHz WLANs.
2. Zeile 41: bei ``` password = ""; ``` das **Passwort**.
3. Zeile 44: bei ``` clientId[] = ""; ``` die **Client-ID** aus dem Dashboad.
4. Zeile 45: bei ``` clientSecret[] = ""; ``` das **Client Secret** aus dem Dashboard.
5. Zeile 46: bei ``` refreshToken[] = ""; ``` den **Refresh Token** aus dem vom Tool geöffneten Browserfenster.

Fertig. Damit ist die Software vorbereitet.

### Den Sketch hochladen
Nur noch ein paar letzte Schritte:
  
1. Unter ``` Werkzeuge > Board > esp32 ```  **ESP32 Dev Module** auswählen. Andere Boards müssen hier natürlich entsprechend ausgewählt werden.  
2. Den ESP32 per USB mit dem Computer verbinden, sofern noch nicht getan-
3. Unter ``` Werkzeuge > Port ``` den richtigen **COM-** bzw. USB-Port** auswählen.
3. Mit einem beherzten Klick auf den Upload-Button (Pfeil nach rechts) den Sketch auf den ESP32 laden.

Die IDE sollte nun fleißig kompilieren und den Sketch hochladen. Wenn alles geklappt hat, erscheint eine Erfolgsmeldung – was wir natürlich einfach mal erwarten. 😉

### Nachprüfung
Öffne den **seriellen Monitor** (oben rechts in der Arduino-IDE), um zu prüfen, ob die Verbindung mit dem WLAN erfolgreich war.
Wenn nichts angezeigt wird: **Reset-Button auf dem ESP32** drücken.

## Ausprobieren
Jetzt kann Stopify getestet werden! Wie genau das geht, steht im nächsten Kapitel [Stopify und Spotify](Stopify-und-Spotify).  
  



