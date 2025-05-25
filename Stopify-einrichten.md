# Stopify einrichten

Diese Anleitung ist für die **Arduino-IDE** ausgelegt. Wer etwas anderes verwendet, sollte sich aber schnell zurecht finden und kennt sich in der Regel ohnehin bereits aus.

### Arduino IDE vorbereiten
Zunächst muss die **Unterstützung für den ESP32** installiert werden:
  
1. ``` Datei > Einstellungen ``` öffnen.  
2. Auf das Symbol hinter ``` Zusätzliche Bordverwalter-URLs ``` klicken.  
3. Folgende URL eintragen: ``` https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json ```.  
4. Auf ``` OK ``` klicken.  
5. Nun ``` Werkeuge > Board > Board-Verwaltung ``` öffnen.  
6. In der Liste ``` esp32 by Espressif Systems ``` auswählen und auf ``` Installieren ``` klicken.

Anschließend müssen noch die benötigten **Bibliotheken** installiert werden:  
  
1. ``` Werkzeuge > Bibliotheken verwalten ``` öffnen.
2. In der Bibliotheksverwaltung nach **base64** suchen und ``` Installieren ``` drücken.
3. Danach in der Bibliotheksverwaltung nach **arduinoFFT** suchen und ebenfalls ``` Installieren ``` drücken.
  
Jetzt ist die IDE vorbereitet, um den Stopify-Sketch auf ESP32 laden zu können.

### Den Stopify-Sketch vorbereiten
Dazu werden die folgenden Zugangsdaten benötigt (siehe vorheriges Kapitel):
* Client ID
* Client Secret
* Refresh Token
  
Der Sketch **Stopify.ino** befindet sich im Verzeichnis  ``` src/Stopify ``` und muss an folgenden Stellen angepasst werden:  
  
1. Zeile 40: bei ``` ssid = ""; ``` die **SSID** des eigenen 2,4 GHz WLANs.
2. Zeile 41: bei ``` password = ""; ``` das **Passwort**.
3. Zeile 44: bei ``` clientId[] = ""; ``` die **Client-ID** aus dem Dashboad.
4. Zeile 45: bei ``` clientSecret[] = ""; ``` das **Client Secret** aus dem Dashboard.
5. Zeile 46: bei ``` refreshToken[] = ""; ``` den **Refresh Token** aus dem vom Tool geöffneten Browserfenster.

Fertig. Damit ist die Software vorbereitet.

### Den Sketch hochladen
Hierzu sind nur wenige Schritte nötig:  
  
1. Unter ``` Werkzeuge > Board > esp32 ```  **ESP32 Dev Module** auswählen. Andere Boards müssen hier natürlich entsprechen ausgewählt werden.  
2. Den ESP32 via USB mit dem Computer verbinden, sofern noch nicht getan und bei ``` Werkzeuge > Port ``` den entsprechenen Port auswählen.
3. Mit einem beherzten Klick auf den Upload-Button den Sketch auf den ESP32 laden.

Die IDE sollte nun eifrig arbeiten und Bescheid geben, wenn alles erfolgreich war, wovon selbstverständlich ausgegangen wird...

### Nachprüfung
Im **seriellen Monitor**, der Button in der IDE oben rechts, sollte nun angezeigt werden, ob die Verbindung mit dem WLAN erfolgreich war. Wenn nichts zu sehen ist, hilft ein Reset.

## Ausprobieren
Jetzt kann Stopify getestet werden. Wie das geht, beschreibt das folgende Kapitel [Stopify und Spotify](Stopify-und-Spotify).  
  



