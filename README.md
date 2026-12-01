# Vorlesungskalender

Privater, passwortgeschützter Vorlesungskalender für das Studium (Bachelor Soziale Arbeit) – als einzelne, selbstständige HTML-Seite, gehostet über GitHub Pages. Unterstützt mehrere Semester über eine Auswahl im Header; neue Termine werden weiterhin von Hand im Quellcode gepflegt (siehe `ANLEITUNG_Pruefungen-Abgaben.md`).

🔗 **Live:** http://kalender.xn--peppermita-lnb.de/ (eigene Domain) – weiterhin auch erreichbar über https://peppermieta.github.io/Kalender/

## Funktionen

- **Monatsansicht** mit Navigation über Pfeile, Tastatur (←/→), Wisch­geste auf Touch-Geräten oder direktem Sprung zum aktuellen Monat über den "Heute"-Button
- **Wochenansicht** – dritter Ansichtsmodus (Umschalter Monat/Woche/Tag oben im Kalender) mit echtem Zeit-Raster, dynamisch je Woche auf den tatsächlichen Terminbereich zugeschnitten; zeigt Belastung (B_w) und geschätztes Selbststudium (S_w) pro Woche, Notiz-Hinweise, springt per Klick auf einen Tag zur Tagesansicht und per Klick auf eine leere Zelle direkt ins Formular für eigene Termine (vorausgefüllte Uhrzeit); teilbar über einen eigenen Link (`#YYYY-Www`) oder als eigens gerendertes Bild (📤-Button, Web-Share-API bzw. Download)
- **Mehrere Semester** – Auswahl im Header (bleibt beim Scrollen sichtbar); beim Laden automatisch das zum heutigen Datum passende Semester vorausgewählt, manuelles Umschalten (auch auf noch nicht laufende Semester) jederzeit möglich. Suche und "Nächste Veranstaltung" laufen dabei semesterübergreifend. Während des laufenden Semesters zeigt ein kleiner Fortschrittsbalken darunter die eigene Position im Verlauf ("Woche 7 von 22"), basierend auf den tatsächlich vorlesungstragenden Monaten; blendet sich außerhalb dieses Zeitraums automatisch aus.
- **Farbcodierung nach Modul** – jede Veranstaltung ist ihrem Modul farblich zugeordnet, Legende oben auf der Seite (sortiert M02 → M10, Zusatzangebot am Ende)
- **Mobile Ansicht** (unter 700 px Breite): Startansicht ist eine Terminliste mit Wochenstreifen. Die Liste zeigt nur Tage mit Terminen oder Tagesnotiz, KW-Marken zur Orientierung und die Ferien als eine Zeile. Der Streifen läuft beim Scrollen mit, seitliches Wischen blättert wochenweise, Ziehen nach unten oder ein Tipp auf den Monatsnamen klappt den Monat auf. Tipp auf eine Tageszeile öffnet die Tagesansicht, Tipp auf einen Termin das Detail. Ein Icon im Kopf wechselt zum 3-Tage-Zeitraster. Semesterwahl, Fortschritt und Link zum Modulverzeichnis stehen dort im Verwalten-Menü
- **Termin-Details per Klick/Tap** – Datum, Uhrzeit, Raum (Kurzform in Monats-/Tagesansicht, volle Bezeichnung im Detail), Modul, Dozierende, LV-Nummer und Parallelgruppe
- **Termin-Status** – pro Einzeltermin wählbar im Termin-Detail: *Entfällt* (durchgestrichen), *Nur E-Learning/Online* (ausgegraut) oder *Änderung* (gestrichelt markiert, z. B. spontaner Praxisbesuch, mit eigenem Beschreibungsfeld für die Änderung); rein optisch, lokal gespeichert und per Gist-Sync auf andere Geräte übertragen
- **"Was hab ich verpasst?"** – war man mindestens 2 Tage nicht im Kalender und lagen in der Zwischenzeit echte Termine, erscheint beim nächsten Öffnen ein wegklickbarer Hinweis mit einer kompakten Liste dieser Termine; Klick auf einen Eintrag springt direkt zur Detailansicht
- **Private Notizen** – pro Termin, rein lokal im Browser gespeichert, z. B. "Buch mitbringen"; optional automatischer Sync zwischen Geräten über einen GitHub Gist (Einbahnstraßen-Modell: ein Gerät schreibt, alle anderen lesen mit); ein kleines Symbol in der Tagesansicht zeigt an, ob zu einem Termin eine Notiz existiert. Auf Lesegeräten (ohne Token) sind Notizen, Tagesnotizen, Status und Aufwand reine Anzeige: Eingabefelder, "+ Eigenen Termin hinzufügen" und das Löschen eigener Termine gibt es dort nicht, leere Bereiche erscheinen gar nicht
- **Eigene Freitext-Termine** – persönliche Termine (z. B. Arzttermine) direkt in der Tagesansicht anlegen, rein lokal gespeichert, farblich und mit gestricheltem Rahmen klar von echten Veranstaltungen abgesetzt; nicht im ICS-Feed oder Ausdruck enthalten
- **Installierbare App (PWA)** – auf Android als App installierbar (eigenes Icon, kein Browser-Rahmen), funktioniert dank Service Worker auch ohne Internetverbindung
- **Suche** – Freitextsuche nach Veranstaltung, Modulname oder Lehrperson sowie in den eigenen Notizen zu Terminen und den Tagesnotizen, direkt im Header. Gibt es Notiztreffer, erscheinen sie als eigene Gruppe "Notizen" vor den "Terminen", mit Textausschnitt und hervorgehobenem Suchbegriff; je Gruppe zunächst fünf Treffer, "+ n weitere" klappt den Rest auf. Klick auf einen Termin springt zum passenden Monat und öffnet die Detailansicht, Klick auf eine Tagesnotiz öffnet die Tagesansicht
- **Kalender-Abo (ICS)** – Termine lassen sich per Klick zu Google Kalender hinzufügen oder als Link für andere Kalender-Apps kopieren, inkl. automatischer Aktualisierung bei Änderungen und über alle Semester hinweg (siehe Abschnitt "Kalender-Abo" unten)
- **Druckansicht** – eigenes Stylesheet für den Ausdruck (Strg/Cmd+P oder eigener "Drucken"-Button im Footer, nützlich als installierte App ohne Browser-Menü): saubere Monatsübersicht mit Farblegende, ohne Bedienelemente/Overlays; zeigt auf Papier immer alle Termine eines Tages, auch wenn auf dem Bildschirm wegen Platzmangel nur "+N weitere" steht
- **Modulverzeichnis** – seit Version 2.1.0 ein eigenständiges, öffentlich mit anderen Studierenden geteiltes Projekt: [module.xn--peppermita-lnb.de](https://module.xn--peppermita-lnb.de/) (eigenes Repo: [peppermieta/Modulverzeichnis](https://github.com/peppermieta/Modulverzeichnis)), verlinkt aus dem Kalender-Header. Alle 28 Module, Semesterauswahl, Farben nach Studienbereich, Modulverantwortliche, Workload-Aufteilung, Verwendbarkeit in anderen Studiengängen. Frei zugänglich, ohne Passwortschutz.
- **Passwortschutz** – rein clientseitig (SHA-256-Hash im Quellcode), reicht aus, um die Seite vor Suchmaschinen/Zufallsbesucher:innen zu verbergen, ist aber **kein** echter Sicherheitsmechanismus; auf dem Schreibgerät (Gist-Token hinterlegt) entfällt die Abfrage
- **Anonymisiert** – keine Angaben zu Name, Matrikelnummer oder Hochschule im Code

## Raumnummern pflegen

Räume werden zentral über die `ROOMS`-Zuordnung im `<script>`-Teil der `index.html` gepflegt (Suche nach `const ROOMS`). Eintrag pro **LV-Nummer**, gilt dann automatisch für alle Termine dieser Veranstaltung:

```javascript
const ROOMS = {
  "1-1-0021-1-12357-206206620209731": "Raum 2.14",
};
```

Einzelne Termine lassen sich bei Bedarf mit einem eigenen `raum:`-Feld direkt im jeweiligen Termin-Eintrag in `EVENTS_BY_SEMESTER` überschreiben (z. B. bei einem Raumwechsel für einen einzelnen Termin). Wechselt der Raum bei einem Kurs regelmäßig zwischen Terminen, wird stattdessen eine Datum→Raum-Zuordnung direkt beim jeweiligen Kurs verwendet (Beispiel siehe Kommentar bei "Grundsicherungsrecht" in `index.html`).

Solange kein Raum hinterlegt ist, zeigt die Detailansicht "wird noch bekannt gegeben" an. In Monatsraster und Tagesansicht wird dabei automatisch nur eine Kurzform des Raums angezeigt (z. B. "C2" statt "Hörsaal C2"), die volle Bezeichnung steht im Termin-Detail.

## Aktualisieren

Die Seite besteht aus einer einzigen Datei (`index.html`), die bei Änderungen ersetzt und auf den `main`-Branch gepusht wird. GitHub Pages baut die Seite danach automatisch neu (meist innerhalb von 1–2 Minuten).

## Kalender-Abo (ICS)

Über den Button "📅 Zu Google Kalender hinzufügen" (bzw. den kopierbaren Link daneben für andere Kalender-Apps) lässt sich der Kalender in Google/Apple/Outlook Kalender **abonnieren** statt einmalig zu importieren – neue oder geänderte Termine (z. B. Raumnummern) erscheinen dann automatisch, ohne erneuten manuellen Export. Der Feed enthält die Termine aller Semester.

**Wichtiger Sicherheitshinweis:** Die ICS-Datei liegt technisch bedingt **außerhalb des Passwortschutzes** – Kalender-Apps rufen die Datei automatisch im Hintergrund ab und können dabei kein Passwort eingeben. Einziger Schutz ist der **zufällige, nicht erratbare Dateiname** (`feed-<zufälliger-hex-code>.ics`). Diesen Link daher nicht öffentlich teilen.

**Aktualisieren:** Bei Änderungen an den Terminen (z. B. neue Raumnummern) die ICS-Datei neu generieren:

```
node scripts/generate-ics.js
```

Das Skript liest die Termine direkt aus `index.html` aus – es gibt also nur eine einzige Datenquelle. Der Dateiname bleibt dabei automatisch gleich (fest im Skript hinterlegt), damit bestehende Abos nicht brechen.

## Modulverzeichnis ausgelagert

Das Modulverzeichnis lebt seit Version 2.1.0 nicht mehr in diesem Repo, sondern als eigenständiges,
öffentlich geteiltes Projekt unter [module.xn--peppermita-lnb.de](https://module.xn--peppermita-lnb.de/)
([Repo](https://github.com/peppermieta/Modulverzeichnis)). Die alte `module.html` in diesem Repo
leitet automatisch dorthin weiter. Details zur Migration siehe
[PLANUNG_Modulverzeichnis-v2.md](PLANUNG_Modulverzeichnis-v2.md).

## App-Installation (PWA)

Der Kalender lässt sich auf Android als App installieren:

1. Seite in **Chrome** öffnen: http://kalender.xn--peppermita-lnb.de/
2. Menü (⋮) → **"App installieren"** bzw. **"Zum Startbildschirm hinzufügen"**

Danach startet der Kalender wie eine normale App (eigenes Icon, kein Browser-Rahmen) und funktioniert dank Service Worker auch **ohne Internetverbindung** – zuletzt geladene Termine, Suche, Modulverzeichnis etc. bleiben offline nutzbar.

**Wichtig bei Code-Änderungen:** Der Service Worker (`sw.js`) lädt HTML-Seiten "network-first" (bei bestehender Verbindung immer die neueste Version), damit Updates nicht durch veraltete Caches verzögert werden. Trotzdem bei jeder inhaltlichen Änderung `CACHE_VERSION` in `sw.js` erhöhen – das räumt alte Caches sauber auf.

## Versionshistorie

Alle Änderungen werden in [CHANGELOG.md](CHANGELOG.md) dokumentiert (aktuelle Version: **3.42.0**).

## Farbpalette

![Website-Farbpalette](docs/website-palette.svg)

Vollständige Werte (Hex, RGB, CMYK, HSB, HSL, Lab) in [PALETTE.md](PALETTE.md).

**Seit v3.40.0 gilt für den Kalender ein eigenes Designsystem** (Design-System-Artifact „Vorlesungskalender“ auf claude.ai, nur für den Kalender, das Modulverzeichnis bleibt unverändert): Akzent Gunmetal `#403F4C` (dunkel `#DCDAE3`) statt Lila, weil Lila identisch mit der Modulfarbe von M07 war; gedämpfter Text `#6E6C65` statt `#7A7870` (Kontrast 4,5:1); sechs Schriftstufen (11, 12, 13, 15, 17, 22 px), drei Gewichte (400, 500, 700), vier Radien (`--radius-sm/md/lg/full`) und ein 4er-Raster für Abstände (`--space-*`). Palette-Grafik und PALETTE.md zeigen noch den Stand davor.

Seit v3.41.0 gibt es vier Buttonstile (`btn-primary`, `btn-secondary`, `btn-ghost`, `btn-danger`, dazu `btn-icon`) und Linien-Icons statt Emoji. Die Icons stammen aus [Tabler Icons](https://tabler.io/icons) 3.19.0 (MIT-Lizenz, © Paweł Kuna) und sind als Inline-SVG eingebettet (`ICON_PATHS` / `iconSvg()` im Skript).

## Tech-Stack

Reines HTML/CSS/JavaScript, keine Frameworks oder Build-Schritte. Schriftart: [Inter](https://fonts.google.com/specimen/Inter) & [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) über Google Fonts.
