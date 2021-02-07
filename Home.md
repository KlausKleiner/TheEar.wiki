## App Erstellung an sich (IOS, Android, ?)

- mindestens auf windows-laptops
- im Idealfall: eine browser-app, die mit hilfe von cookies den fortschritt speichert
- eine app für handys, die jene browser app aufruft und so aussieht wie eine "echte" app

## User Interface Design

mindestens:
- einfarbiger bildschirm
- anzeige punktzahl (motivation)
- mit beginn der app spielt bereits der erste ton

## User Interface Programmierung

- Html, Css, Flash (Kommentar Marcel: [Flash ist nicht mehr aktuell](https://www.adobe.com/products/flashplayer/end-of-life.html))

## Tonerkennung (ich dachte der User soll Intervalle erkennen?)

- KI (lukas)
- (bzw später vielleicht fourrier-transformation => muss nur halbton-genauigkeit haben)

## Tonausgabe

- etwa 3 Oktaven von Tönen, die als mp3 Dateien hinterlegt sind.
- (um die aufnahme dieser töne kann sich stephan kümmern)

## Spiellogik

Grundsätzlich: eine Reihe von 7 Tönen wird abgefragt. einer dieser sieben soll schwierig sin. Die app soll innerhalb dieser 7 töne die schwierigkeit so berechnen, dass möglichst nur ein fehler auftritt.

1. Konzept intervallisch: Eine Tonika (ausgangston) hat bestimmte wahrscheinlichkeiten, andere Töne abzufragen. die App merkt sich mindestens zwei vorige töne. diese drei töne bilden eine konstellation, die wiederum bestimmte wahrscheinlichkeiten hat, andere töne abzufragen. so ist eine relativ diatonische vorgehensweise am anfang wahrscheinlich. (denn sind die töne beispielsweise C, D, E, wird der Ton F wahrscheinlicher sien als F#)
1. Konzept Diatonisch.  zunächst fragt die App sekunden ab und "stichelt" mit terzen. je besser man wird, fügt sie irgendwann quarten hinzu, dann quinten usw. schwierigkeit ist hier: wie kommt man an außer-diatonische töne? vielleicht nur indem man in aufgaben denkt. dh. sobald der spieler C-dur kann, wird ein Ton entlang des Quintenzirkels (Be oder Fis) hinzugenommen.
1. Konzept zur Anpassung der Schwierigkeit der Aufgaben an den Benutzer: 
    1. Damit sich die App auf den Benutzer einstellen kann, muss sie lernen welche Aufgaben ihm schwer oder leicht fallen. Dafür werden die Aufgaben mit einem Schwierigkeitsgrad vorbelegt. Dieser wird jedes mal nachjustiert (erhöht oder erniedrigt) wenn der Nutzer die Aufgabe richtig oder falsch gelöst hat. So kann die App den individuellen Schwierigkeitsgrad der Aufgabe für diesen Benutzer lernen.
    1. Damit der Nutzer pro Runde eine bestimmte Anzahl von richtigen und falschen Antworten gibt, müssen Aufgaben mit dem passenden Schwierigkeitsgrad gestellt werden. Dafür hat die App eine Art UserSkillLevel den sie ständig anpasst um dem Nutzer nicht zu schwere aber auch nicht zu leichte Aufgaben zu stellen.
