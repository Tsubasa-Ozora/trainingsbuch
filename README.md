# Trainingsbuch

Krafttraining planen, festhalten und nachvollziehen: ohne Konto, ohne Werbung, ohne Internet. Nach Körpergewicht und Kalorien fragt die App nicht, und verpasste Trainings hält sie dir nicht vor.

![Vier Ansichten der App: Training des Tages, laufendes Training mit Satzpause, Jahreskalender und Fortschritt einer Übung als Graph](ansichten.png)

## Loslegen

| Gerät | So bekommst du die App |
| --- | --- |
| iPhone und iPad | [Web-Version][web] in Safari öffnen und den Schritten zum Home-Bildschirm folgen |
| Windows, Linux und Mac | [Web-Version][web] öffnen, in Chrome und Edge lässt sie sich installieren |
| Android ab 8.0 | `Trainingsbuch.apk` aus den [Releases](../../releases/latest) laden und öffnen |

Nach dem ersten Öffnen läuft auch die Web-Version ohne Internet.

**Wichtig auf dem iPhone:** Leg die App wirklich auf den Home-Bildschirm. Im normalen Safari-Tab löscht das iPhone deine Einträge, wenn du die Seite sieben Tage lang nicht öffnest.

## Das kann die App

- **Planen:** Lass dir einen Plan passend zu Ziel, Erfahrung und Zeit vorschlagen oder stell ihn selbst zusammen. Änderungen am Plan lassen vergangene Trainings unberührt.
- **Trainieren:** 50 Übungen mit gezeichneten Anleitungen und Alternativen, eigene Übungen, Timer für Pausen und Haltezeiten.
- **Nachvollziehen:** Jahreskalender, Fortschritt pro Übung als Graph, durchsuchbarer Verlauf mit Notizen.
- **Anpassen:** Trainingstage, Erinnerungen, Einheiten, Schriftgröße, helle und dunkle Darstellung.

## Deine Daten

- Alles, was du einträgst, bleibt auf deinem Gerät. Die App schickt es an niemanden, auch nicht an die Person, von der du den Link hast.
- Die Android-App kann nicht auf das Internet zugreifen. Die Web-Version wird von GitHub geladen und schickt nichts zurück. GitHub speichert beim Aufruf deine IP-Adresse, erfährt aber nichts über deine Trainings.
- Geräte gleichen sich nicht von selbst ab. Erstell deshalb ab und zu eine Sicherung, am besten bevor du das Handy wechselst.
- Sicherungen sind mit deinem Passwort verschlüsselt. Android-App und Web-Version öffnen gegenseitig ihre Dateien. Ohne das Passwort lässt sich eine Sicherung nicht mehr öffnen.

## Gut zu wissen

- In der Web-Version meldet sich der Timer nur, solange die App offen ist. An Trainingstage erinnert dich dort dein eigener Kalender, die App erstellt den Termin dafür.
- Das iPhone vibriert am Ende einer Pause nicht, es spielt nur einen Ton.
- Die Übungsanleitungen sind noch nicht von Fachleuten geprüft. Sie ersetzen keine ärztliche oder sporttherapeutische Beratung.

## Für die Betreuung dieser Seite

Hier liegt die fertig gebaute Web-Version, nicht der Quellcode.

- **Adresse nicht ändern:** Der Name des Repositorys und der GitHub-Name bleiben, wie sie sind, und unter „Settings“, „Pages“ bleibt „Custom domain“ leer. Browser speichern die Trainings je Adresse. Unter einer neuen Adresse wäre die App bei allen leer.
- **Neue Web-Version:** Die Dateien der App durch die neuen ersetzen. Wer die App benutzt, bekommt das Update beim nächsten Öffnen angeboten.
- **Neue Android-Version:** Ein neues Release mit der neuen `Trainingsbuch.apk` anlegen.

## Verwendete Bausteine

[Preact](https://preactjs.com) (MIT), [htm](https://github.com/developit/htm) (Apache 2.0), [fflate](https://github.com/101arrowz/fflate) (MIT) und die Schrift Atkinson Hyperlegible Next vom Braille Institute (SIL Open Font License 1.1, hier mit einer Null ohne Schrägstrich). Die Lizenztexte stehen in der App unter „Über die App“.

[web]: LINK_EINSETZEN
