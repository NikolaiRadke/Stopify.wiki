# Spotify einrichten

Damit Stopify Zugang zum eignen Spotify-Account hat, muss eine **Spotify-App** erstellt werden, auf die Stopify Zugriff hat. Das ist nicht weiter kompliziert und wird über die *Spotify for Developers*-Seite gemacht. Diese App, nämlich Stopify, kommuniziert über **OAuth 2 mit PKCE** mit dem eigenen Spotify-Account. **OAuth 2** ist ein Standard-Protokoll zur Autorisierung. Das heißt, eine App kann im Namen eines Nutzers auf bestimmte Daten zugreifen, ohne das Passwort des Nutzers zu kennen. Bei Spotify wäre das z.B. der Zugriff auf die Playlists oder den "Currently Playing"-Track. **PKCE** (gesprochen *Pixie*) bedeutet *Proof Key for Code Exchange* und macht Clients sicherer, deren Code einsehbar ist. Keine Sorge, all das muss nur ein einziges Mal gemacht werden.  

Verkürzt formuliert braucht es für die Kommunikation zwei Codes, die im Stopify-Sketch eingetragen werden müssen: **Client ID** und **Refresh-Token**. Der erste Code, die Client-ID, wird kurz nach Einrichtung der App angezeigt, für den zweiten Code, den Refresh-Token, ist ein Tool nötig.

Und noch einmal der Hinweis: Das Ganze funktioniert nur mit einem **Premium-Account**.  
  
### Einrichten der Spotify-App
1. *Spotify for Developers*-Seite unter [https://developer.spotify.com](https://developer.spotify.com) aufrufen.
2. Oben rechts bei ``` Log in ``` mit den eigenen Benutzerdaten eingeloggen. 
3. Mit einem Klick, wieder oben rechts, auf den Benutzernamen und anschließend auf ``` Dashboard ``` selbiges aufrufen.
4. Bei ``` Create app ``` zur Erstellungsmaske gelangen.
5. Der App bei ``` App name ```einen Namen geben. Vielleicht ganz originell *Stopify* nennen?
6. Eine Beschreibung bei ``` App description ``` hinzufügen. Pflichtfeld.
7. In das Feld ``` Redirect URL ``` **`http://127.0.0.1:8888/callback`** eintragen und ``` Add ``` drücken.  
8. Einen Haken setzten und den Spotify's Developer Terms of Service zustimmen.  
9. ``` Save ``` klicken.

Die App ist nun eingerichtet. Die nächste Seite *Basic Information* erscheint. Es wird die **Client ID** angezeigt. Seite geöffnet lassen.  
  
### Refresh-Token erhalten
1.  **Windows**: Das Programm **spotify_token_tool.exe** im Verzeichnis ``` token_tool/Windows ``` starten.  
   **Linux**: Das Programm **spotify_token_tool** im Verzeichnus ``` token_tool/Linux ``` starten.
2. Ein Browser-Fenster (oder Tab) öffnet sich. Dort die ``` Client-ID ``` vom Dashboard eintragen und auf ``` Login mit Spotify ``` klicken. 
3. Sofern noch nicht eingeloggt wurde, jetzt in den persönlichen Account einloggen.
4. Der Verknüpfung der App mit dem Account mit einem Klick auf ``` Ich stimme zu ``` zustimmen.
5. Der **Refresh-Token** wird nun angezeigt und kann in den **Sketch** eingetragen werden. 

### Unsicheres Gefühl?
Wer Bedenken hat, ein ausführbares Programm von jemanden, der Monster baut, zu starten, hat damit natürlich grundsätzlich damit recht. Um die Bedenken auszuräumen, bitte die Datei [securtiy.txt](https://github.com/NikolaiRadke/Stopify/blob/main/token_tool/security.txt) lesen, um die Bedenken hoffentlich auszuräumen.  
  
## Und weiter
Wie der **Client ID** und **Refresh-Token** in den Sketch kommen, wird [hier](Stopify-einrichten) erklärt.

