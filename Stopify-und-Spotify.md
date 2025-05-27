# Stopify und Spotify

Das sah bisher komplizierter aus, als es tatsächlich war, oder? Nun kann Stopify getestet werden. Dafür sollte Spotify mit dem Computer verbunden und der **serielle Monitor** geöffnet bleiben, da Stopify pflichtbewusst schreibt, wenn ein Ereignis ausgelöst wurde. Mit der App oder über den Browser einen Track, Hörbuch oder was auch immer starten. 
  
Stopify reagiert auf Lärm, nicht auf Lautstärke! Lauter zu sprechen oder die Musik aufzudrehen hilft also wenig. Was aber hilft, ist ein Staubsauger, eine Säge oder ein Akkuschrauber. Oder einfacher: Ein Test mit einer App, wie z.B. [Frequenzgenerator](https://play.google.com/store/apps/details?id=com.boedec.hoel.frequencygenerator&hl=de) (Android) oder [Frequency Sound Generator App](https://apps.apple.com/de/app/frequency-sound-generator-app/id1238160553) (IOS).  
  
Stopify misst zwischen 3000 und 4000 Hz, also 3500 Hz einstellen und grässlich pfeifen lassen. Spotify sollte nach kurzer Zeit pausieren. Warum dauert das so lange? Zum einen werden mehrere Samples analysiert, um Fehlalarme zu vermeiden, zum anderen ist die Spotify-API schrecklich träge. Reaktionszeiten von bis zu 3 Sekunden sind normal. Nach einer Weile nervt der Ton doch erheblich und soll wieder abgestellt werden. Kurz darauf sollte Spotify wieder spielen, und dabei drei Sekunden vorher wieder einsetzten, damit auch nichts verpasst wird. Der serielle Monitor sollte diese beiden Ereignisse, Pause und Weiterspielen, ausgeben.

### Jetzt wird's laut!
Wer mag, kann nun das Werkezeug hervorholen und zum Leid der Nachbarn, die nicht über solch ein edles Tool verfügen, Stopify ausgiebig testen. Um einen anderen Standort zu wählen, kann Stopify mit einer **Powerbank** versorgt werden, Hauptsache in Reichweite des WLANs.  

### Eigene Anpassungen
Stopify ist flexibel und kann auf eigene Bedürfnisse angepasst werden. Das zu analysierende Band wird in Zeile 30 bei **LOW_FREQ** und Zeile 31 bei **HIGH_FREQ** definiert. Wenn höhere Frequenzen betrachtet werden sollen, muss in Zeile 28 **SAMPLING_FREQ** angepasst werden. Dabei muss jedoch beachtet werden, dass der Wert doppelt so hoch wie **HIGH_FREQ** sein muss (Nyquist-Theorem)! Die Empfindlichkeit kann in Zeile 29 mit **THRESHOLD** eingestellt werden.  
  
Es gibt noch etliche weitere Konstanten. Z.B. kann die FFT mit einem anderen Fenster (statt Hann) versehen, die Anzahl der Samples pro Sekunde oder die Anzahl der nötigen Spitzenwerte zum Auslösen der Pause verändert werden. Diese Feinjustierungen gehen tiefer ins Thema DSP (Digitale Signalverarbeitung) und würden an dieser Stelle zu weit führen – wer Lust hat, darf aber gern eintauchen!
  
## Wie geht's weiter?
  
Das zeigt das nächste Kapitel: [Mitmachen!](Mitmachen).

  

