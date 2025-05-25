# Stopify und Spotify

Das sah bis jetzt doch komplizierter aus, als es tatächlich wahr, oder? Nun kann Stopify getestet werden. Dafür sollte Spotify mit dem Computer verbunden und der **serielle Monitor** geöffnet bleiben, da Stopify pflichtbewusst schreibt, wenn ein Ereignis ausgelöst wurde. Mit der App oder über den Browser einen Track, Hörbuch oder was auch immer starten. 
  
Stopify reagiert auf Lärm, nicht auf Lautstärke. Es hilft also nur wenig, die Lautstärke zu erhöhen oder laut zu reden. Was aber hilft, ist ein Staubsauger, eine Säge oder ein Akkuschrauber. Einfacher wäre aber zunächst ein Test mit einer App, wie z.B. [Frequenzgenerator](https://play.google.com/store/apps/details?id=com.boedec.hoel.frequencygenerator&hl=de) (Android) oder [Frequency Sound Generator App](https://apps.apple.com/de/app/frequency-sound-generator-app/id1238160553) (IOS).  
  
Stopify misst zwischen 3000 und 4000 Hz, also 3500 Hz einstellen und grässlich pfeifen lassen. Spotify sollte nun nach einiger Zeit pausieren. Warum dauert das so lange? Zum einen werden mehrere Samples analysiert, damit nicht breits ein kleiner Impuls zum Pausieren führt, zum anderen ist die Spotify-API schrecklich langsam. Das kann mitunter 3 Sekunden dauern. Nach einer Weile nervt der Ton doch erheblich und soll wieder abgestellt werden. Kurz darauf sollte Spotify wieder spielen, und dabei drei Sekungen vorher wieder einsetzten, damit auch nichts verpasst wird. Der serielle Monitor sollte diese beiden Ereignisse, Pause und Weiterspielen, ausgeben.

Wer mag, kann nun das Werkezeug hervorholen und zum Leid der Nachbarn, die solch ein edles Tool nicht haben, Stopify ausgiebig testen. Um einen anderen Standort zu wählen, kann Stopify mit einer **Powerbank** versorgt werden, Hauptsache in Reichweite des WLANs.  

### Eigene Anpassungen
Auch Stopify kann konfiguriert werden. Im Sektch befinden sich einige Konstanten, mit denen Stopify an die individuellen Bedürfnisse angepasst werden kann. Das zu analysierende Band wird in Zeile 29 bei **LOW_FREQ** und Zeile 30 bei **HIGH_FREQ** definiert. Wenn höhere Frequenzen betrachtet werden sollen, muss in Zeile 27 **SAMPLING_FREQ** angepasst werden. Dabei muss jedoch beachtet werden, dass der Wert doppelt so hoch wie **HIGH_FREQ** sein muss (Nyquist-Theorem)! Die Empfindlichkeit kann in Zeile 28 mit **THRESHOLD** eingestellt werden.  
  
Es gibt noch etliche weitere Konstanten. Z.B. kann die FFT mit einem anderen Fenster (statt Hann) versehen, die Anzahl der Samples pro Sekunde oder die Anzahl der nötigen Spitzenwerte zum Auslösen der Pause verändert werden. Das würde jedoch hier den Rahmen sprengen.

## Wie geht's weiter?
  
Das zeigt das nächste Kapitel [Mitmachen!](Mitmachen).

  

