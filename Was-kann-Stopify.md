# Was macht Stopify genau?
  
Stop Spotify = Stopify. Was für ein unfassbar lustiges Wortspiel, nicht wahr? Stopify logged sich beim eigenen **Premium**-Account ein und kann so zur Zeit abspielende Geräte pausieren. Das soll es immer dann, wenn Lärm erkannt wird.

### Wie wird Lärm festgestellt?
Eine einfache Schalldruckmessung (in db) würde nicht viel Sinn machen, da die Störgeräusche oft nicht viel lauter als das laufende Hörbuch, Podcast oder Lied. Die meisten dieser Geräusche machen aber, im Gegensatz zu den normalen Tracks oder der menschlichen Stimme, viel Krach im Bereich 3000 bis 4000 Hz. Stopify analysiert daher anhand einer Fast Fourier Transformation (FFT) die Umgebungsgeräusche und schaltet auf Pause, wenn genau dort besonders viel Energie gemessen wird.

### Können eigene Frequenzbereiche festgelegt werden?
Ja, das geht. Die Voreinstellungen wurden für Säge, Staubsauger und Akkuschrauber festgelegt.

### Auf einem Steckbrett? 
ja, Stopify ist kein fertiges Produkt, wie Schimpfolino, sondern eher eine Experimentierplattform. Wer mag, kann sich gerne beteiligen und zu Hard- und Software beitragen. Aber es funktioniert gut genug, um es zu veröffentlichen.

## Weiter geht's
  
Und zwar mit der [Bauanleitung](Bauanleitung).
