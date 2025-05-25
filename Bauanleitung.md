# Bauanleitung

Gebaut ist Stopify in wenigen Minuten, da das Gadget aus nur zwei Komponenten besteht: Dem Mikrocontroller-Board und dem Mikrofon.

### ESP32
![ESP32](https://www.nikolairadke.de/stopify/esp32_2.jpg)  
Der ESP32 ist Stopifys Grundlage. Es gibt unzählige Varianten. Eine Übersicht liefert [Make 2/25](https://www.heise.de/select/make/2025/2/2503416181226110607). Da Stopify günstig und leicht zu bauen sein soll, ist es hier das absolute Standadmodell **ESP32 Dev Kit**, genauer gesagt das Board mit WROOM-Modul mit XTensa LX6 Hauptprozessor. Das ist genau das, was als erstes erscheint, wenn nach *esp32* gegoogelt wird.  
  
Das Dev Kit ist das günstigste und verbreitetste Board. Es hat zwei Kerne, was wichtig ist, da die Audioanalyse mit FFT rechenintensiv ist und daher einen eigenen Kern für sich beansprucht. Naütlich gibt es auch **kleinere, modernere Boards**, um Stopify kompakter zu machen. Diese sollten dann auf dem **ESP32-S3** basieren und der Pin für das Mikrofon muss im Sketch entsprechend angepasst werden.  
  
### MAX9814
![MAX9814](https://www.nikolairadke.de/stopify/max9814_2.jpg)  
Das MAX9814 ist gar kein Mikrofon, sondern ein **Verstärker-Chip**, der die Signale des **Elektret-Kondensator-Mikrofons** verstärkt. Das tut es ganz automatisch, abhängig von der Lautstärke des Eingangsignales. So bleibt das (analoge) Ausgangssignal relativ konstant und kann gut vom ESP32 analysiert werden. Anhand des GAIN-Pins kann die Verstärkung festgelegt werden.
  
## Aufbau
![Steckbrett](https://www.nikolairadke.de/stopify/stopify_steckbrett.png)  