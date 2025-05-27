# Bauanleitung

Stopify ist in wenigen Minuten zusammengebaut, da das Gadget nur aus zwei Komponenten besteht: dem Mikrocontroller-Board und dem Mikrofon.

### ESP32
![ESP32](https://www.nikolairadke.de/stopify/esp32_2.jpg)  
Der ESP32 ist die Grundlage von Stopify. Es gibt unzählige Varianten - eine Übersicht liefert z.B. [Make 2/25](https://www.heise.de/select/make/2025/2/2503416181226110607). Da Stopify günstig und einfach aufgebaut sein soll, kommt hier das absolute Standardmodell zum Einsatz: **ESP32 Dev Kit**, genauer gesagt das Board mit **WROOM-Modul** und **XTensa LX6** Hauptprozessor. Das ist genau das Board, das als erstes erscheint, wenn nach *ESP32* gegoogelt wird.  
  
Das Dev Kit ist das günstigste und am weitesten verbreitete ESP32-Board. Es verfügt über **zwei Kerne**, was wichtig ist, da die Audioanalyse mittels FFT rechenintensiv ist und daher einen eigenen Kern benötigt. Natütrlich gibt es auch kleinere und modernere Boards, um Stopify kompakter zu machen. Diese sollten dann auf dem **ESP32-S3** basieren. Wichtig: Der Pin für das Mikrofon muss im Sketch entsprechend angepasst werden.  
  
### MAX9814
![MAX9814](https://www.nikolairadke.de/stopify/max9814_2.jpg)  
Das MAX9814 ist eigentlich gar kein Mikrofon, sondern ein **Verstärker-Chip**, der die Signale des **Elektret-Kondensator-Mikrofons** verstärkt, und zwar automatisch, abhängig von der Lautstärke des Eingangsignales. So bleibt das analoge Ausgangssignal relativ konstant und kann vom ESP32 zuverlässig ausgewertet werden. Über den Gain-Pin kann die Verstärkung eingestellt werden. Bei manchen Bezugsquellen müssen die Pins selbst angelötet werden, was aber durchaus zu bewältigen ist.
  
Es wäre es auch gut möglich, mit dem ESP32 ein **I2S-Mikrofon** zu verwenden. Diese liefern genauere Daten, sind aber deutlich komplizierter in der Programmierung. Für Stopify reicht das MAX9814 völlig aus.
  
## Aufbau
Der Aufbau ist denkbar einfach. Es müssen nur die Pins des Mikrofonboards mit dem ESP32 verbunden werden:  
  
![Steckbrett](https://www.nikolairadke.de/stopify/stopify_steckbrett.png)  
  
MAX9814 | ESP32
--------|------ 
GND     |GND
Vdd     |3V3
Gain    |GND
Out     |34
AR      |frei
  
Wichtig: Auf einen ausreichenden **Abstand** zwischen dem **MAX9814** und der **WLAN-Antenne** des Boards achten. Der ESP32 nutzt **2,4 GHz WLAN**, was energieintensive HF-Signale erzeugt. Diese können sich als hochfrequentes „Pfeifen“ oder „Zirpen“ bemerkbar machen, besonders beim Senden. Auf dem Foto der Startseite wurden längere Kabel verwendet, aber auch der Abstand auf dem Board reicht aus, sofern der ESP32 mit der Antenne nach außen (wie auf dem Schema gezeigt), eingesteckt wird.  

## Nächster Schritt
  
Der Aufbau ist erledigt. Es geht weiter mit der Einrichtung einer [Spotify-App](Spotify-einrichten). 
