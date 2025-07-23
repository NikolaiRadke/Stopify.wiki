# ![Stopify](http://www.nikolairadke.de/stopify/stopify_back_3.jpg)
Das ist das Wiki zu **Stopify**, dem automatischen Abspielpausierer bei störendem Lärm. Hier befinden sich alle Informationen zu Bau, Installation und Konfiguration. Das ist alles kein Hexenwerk und für jeden zu schaffen.  
  
* **23.07.2025** Ein umfangreicher Artikel über Stopify erscheint heute in Make 4/2025.  
-- Mehr [Neuigkeiten](Neues-im-Wiki)  
 
# Was zum...! Jetzt sägen die schon wieder!
 
Ah! Endlich Zeit für sich mit einem Hörbuch und zack - nebenan bei Paschulkes wird wieder gesägt. Und gebohrt und gesaugt. War ja klar. Da heißt es wieder Handy raus, auf Pause stellen, warten bis die Nachbarn fertig sind, mühsam die alte Position suchen und weiter hören. Bis wieder gelärmt wird. Lästig. Kann das nicht automatisiert werden? 

Stopify misst ständig die Umgebungsgeräusche auf **bestimmte Frequenzen**, die genau solche Geräte erzeugen, und schaltet Spotify auf **Pause**. Wenn wieder Ruhe einkehrt, wird an die alte Position zurück gespult und die Ausgabe fortgesetzt. 
  
![Stopify](http://www.nikolairadke.de/stopify/stopify_3.jpg)

### Voraussetzungen
Um Spotify mit eigenen Apps und Geräten steuern zu können, ist ein Zugriff auf die hauseigene Programmierschnittstelle, die API, notwendig. Das funktioniert allerdings nur mit einem **Premium-Account** - die freie Variante erlaubt das leider nicht. Stopify wird auf einem Steckbrett zusammengesetzt und ist schnell mit Software beschrieben. Die Materialkosten sind gering. ESP32 und Mikrofon sind zusammen ab ca. **10 €** verfügbar.  

### Über dieses Wiki
In diesem Wiki soll Schritt für Schritt erklärt werden, wie Stopify jeden Hörgenuss vor Lärm schützen kann. Struktur und Texte ähneln dem Nokolino-/Schimpfolino-Wiki, zur Wiedererkennung, aus Gründen der Bewährtheit und natürlich aus Tippfaulheit. Genau wie diese Zeilen. Hehehe.
  
### Benötigte Software
* Linux oder Windows (Mac kann mangels Mac nicht getestet werden)    
* Arduino IDE 1.6.6 oder neuer
* esp32 core von Espressif
* base64- und arduinoFFT-Bibliothek
* Optional: Spectroid (Android) or SpectrumView (IOS) zur Audioanalyse

### Benötigtes Werkzeug
* Sofern keine Pins am Mikrofon angelötet sind: Lötkolben und Lötzinn
* Steckbrett
* Dupond-Stecker
* USB-Kabel für den ESP32

### Ebenfalls notwendig
* Spotify **Premium**-Account
* 2,4 GHz WLAN
* Lärm zum Testen
  
Und hier gehts [los](Was-kann-Stopify).  

## Inhalt
  
[Home](Home)  
[Was kann Stopify?](Was-kann-Stopify)  
[Bauanleitung](Bauanleitung)  
[Spotify einrichten](Spotify-einrichten)   
[Stopify einrichten](Stopify-einrichten)  
[Stopify und Spotify](Stopify-und-Spotify)  
[Mitmachen!](Mitmachen)  
[Danke](Danke)  
[FAQ](FAQ)  
[Stopify in der Make](Make)  
  