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
  title: Dieser Text wird beim Mouse-Over gezeigt und blinden Menschen vorgelesen (also bitte NICHT nur den Dateiname)
  licence: Wird in einer Zeile unter dem Bild angezeigt, kann Markdown enthalten
tags: 
- Sinnvoller Tag für den Inhalt 1
- Sinnvoller Tag für den Inhalt 2
title: "Hier steht der Titel des Posts (bitte nicht mehr als 80 Zeichen)"
layout: post
type: post
---
```