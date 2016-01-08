# Blog

## Neuen Post anlegen

Erstelle eine Text-Datei im Ordner 

**blog/[Jahr]/** 

mit dem Namensformat

**[Jahr]-[zweistelliger Monat]-[zweistelligere Tag]-[Datei-Titel].markdown**

Der Datei-Titel darf keine Umlaute, Emojis oder ähnliches enthalten, aus Kleinbuchstaben bestehen und anstelle von Leerzeichen muss das Minus "-" verwendet werden.

Beispiel: **blog/2015/2015-12-01-mein-neuer-blogpost.markdown**

Am Anfang in der Datei muss ein Textblock mit den Metainformationen, dann folgt der Inhalt.


## Blogpost-Metainformationen

Die Metainformation müssen am Anfang der Datei stehen und von zwei Zeilen mit "---" umschlossen werden.
```
---
author: Petra Musterfrau
date: 2015-12-01 10:42:49
image:
  src: /files/blog/2015/12/dateiname.png
  title: Eine kurze Bildbeschreibung
  license: Wird in einer Zeile unter dem Bild angezeigt, kann Markdown enthalten
tags: 
- Sinnvoller Tag für den Inhalt 1
- Sinnvoller Tag für den Inhalt 2
title: "Hier steht der Titel des Posts (bitte nicht mehr als 80 Zeichen)"
layout: post
type: post
---
```

### author
Wenn du deinen Namen exakt so (Vorname und Nachname) schreibst wie im [[Team]], wird beim Blogpost automatisch dein Foto mit angezeigt.

`Petra Musterfrau`

### date
Das Datum des Blogposts
**[vierstelliges Jahr]**-**[zweistelliger Monat]**-**[zweistelliger Tag]** **[zweistellige Stunde]**:**[zweistellige Uhrzeit]**:**[zweistellige Sekunde]**

z.B. `2015-12-01 13:37:00`

### image src
Die (relative) Pfad des Bildes

z.B. `/files/blog/2015/12/dateiname.png`

Bitte _nicht_ die volle Adresse angeben (http:/okfn.de/files/blog/2015/12/dateiname.png), da sonst bei https://okfn.de die Datei eben nicht über https übertragen wird.

### image title
Dieser Text wird beim Mouse-Over gezeigt und blinden Menschen vorgelesen.

Bitte _nicht_ nur den Dateinamen z.B. "OERcamp-Logo-300px.jpeg" eintragen, sondern eine kurze Beschreibung was auf dem Bild zu sehen ist z.B. `"OERCamp Logo"`.

### image license
Wird in einer Zeile unter dem Bild angezeigt, kann Markdown enthalten.

z.B.
`"[CC BY-NC 2.0](https://creativecommons.org/licenses/by-nc/2.0/), Leif Hinrichsen via [flickr](https://www.flickr.com/photos/leifhinrichsen/15084392262/)"`

oder z.B.
`"CC BY 2.0 Awesome Image by fotografiona"`

### tags
Einzelne Tags werden je in eine neue Zeile geschrieben, jeweils eingeleitet mit "- "


