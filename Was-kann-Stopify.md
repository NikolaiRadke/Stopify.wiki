# Was macht Stopify genau?
  
Stop Spotify = Stopify. Was für ein unfassbar lustiges Wortspiel, nicht wahr? Stopify loggt sich beim eigenen **Premium**-Account bei Spotify ein und kann so aktuell abspielende Geräte pausieren. Das soll immer geschehen, wenn Lärm erkannt wird.

### Wie wird Lärm festgestellt?
Eine einfache Schalldruckmessung (in dB) würde nicht viel Sinn ergeben, da die Störgeräusche oft nicht viel lauter sind als das laufende Hörbuch, Podcast oder Lied. Die meisten dieser Geräusche machen aber - im Gegensatz zu Musik oder der menschlichen Stimme - besonders viel Krach im Bereich **3000 bis 4000 Hz**. Stopify analysiert daher mithilfe einer **Fast Fourier Transformation (FFT)** die Umgebungsgeräusche und schaltet auf Pause, wenn genau in diesem Frequenzbereich besonders viel Energie gemessen wird.

### Können eigene Frequenzbereiche festgelegt werden?
Ja, das geht. Die Voreinstellungen wurden für Säge, Staubsauger und Akkuschrauber optimiert.

### Auf einem Steckbrett? 
Ja! Stopify ist kein fertiges Produkt wie Schimpfolino, sondern eher eine Experimentierplattform. Wer mag, kann sich gerne beteiligen und zu Hard- und Software beitragen. Aber: Es funktioniert gut genug, um es zu veröffentlichen.

## Weiter geht's
  
Und zwar mit der [Bauanleitung](Bauanleitung).
