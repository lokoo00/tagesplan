# Tagesband

24/7 Zeittracking als Webapp. Statisch, kein Backend, kein Build-Schritt.
Die Daten liegen im localStorage des Browsers, in dem du die App benutzt.

## Dateien

```
index.html              die komplette App
manifest.webmanifest    macht sie installierbar
sw.js                   Service Worker, App läuft offline
icons/                  Homescreen-Icons
```

## Auf Vercel hosten

### Variante A, ohne Git (schnellster Weg)

1. Ordner als ZIP behalten oder entpacken
2. vercel.com/new öffnen, eingeloggt sein
3. Den Ordner ins Feld ziehen
4. Framework Preset: **Other**, Root Directory: der Ordner, Build Command: leer lassen
5. Deploy

### Variante B, mit Git

```bash
cd tagestracker
git init && git add . && git commit -m "Tagesband"
# Repo auf GitHub anlegen, dann:
git remote add origin <deine-repo-url>
git push -u origin main
```

Auf vercel.com/new das Repo importieren. Framework Preset: **Other**.
Kein Build Command, kein Output Directory. Vercel liefert die Dateien direkt aus.

### Variante C, CLI

```bash
npm i -g vercel
cd tagestracker
vercel        # Vorschau
vercel --prod # live
```

## Auf dem Handy installieren

**iPhone:** URL in Safari öffnen, Teilen-Symbol, "Zum Home-Bildschirm".
Chrome auf iOS geht nicht, iOS erlaubt die Installation nur über Safari.

**Android:** URL in Chrome öffnen, Menü, "App installieren".

Danach startet sie ohne Browserleiste und funktioniert offline.

## Wichtig zu den Daten

Alles liegt nur lokal in dem einen Browser. Es gibt keine Cloud und keine Synchronisation
zwischen Handy und Laptop. Wenn du Websitedaten löschst, das Gerät wechselst oder auf
iOS die App wochenlang nicht öffnest, können die Daten verschwinden.

Deshalb: **Setup, Daten exportieren.** Die JSON-Datei ist deine Sicherung, der Import
stellt alles wieder her. Einmal im Monat reicht.

## Bedienung

* Unten eine Kategorie wählen, dann im Tagesband über die Stunden streichen
* "Jetzt" füllt die laufende Stunde, egal welcher Tag gerade offen ist
* "Löschen" als Pinsel wählen, um Stunden wieder zu leeren
* In der Wochenansicht kannst du genauso malen, über alle sieben Tage
* Bilanz zeigt Ist gegen Ziel und die letzten zwölf Wochen
* Kategorien, Farben und Wochenziele änderst du im Setup

Die Zielwerte in der Standardkonfiguration sind Startwerte, keine Empfehlung.

## Eigene Kategorien und freier Text

Die neun mitgelieferten Kategorien sind nur ein Startpunkt.

* **Neu anlegen:** Chip "Neu" in der Pinselleiste, oder Setup, "Kategorie hinzufügen".
  Name, Farbe und Wochenziel eintragen, fertig. Die Kategorie steht danach dauerhaft
  in der Leiste und ist jederzeit auswählbar.
* **Ändern:** im Setup direkt in die Felder tippen. Am Rechner geht auch Rechtsklick
  auf einen Chip.
* **Entfernen:** × im Setup. Wenn zu der Kategorie schon Stunden erfasst sind, sagt die
  Rückfrage wie viele, und leert sie mit.
* Du kannst **alle** Vorschläge wegwerfen und bei null anfangen. "Meine Vorschläge
  zurückholen" im Setup bringt die Standardliste wieder, ohne deine eigenen anzufassen.
* **Notiz:** Pinsel "Notiz" wählen, dann auf eine Stunde tippen. Freier Text, unabhängig
  von der Kategorie. Er steht im Tagesband neben dem Block, im Wochenrack als kleiner Punkt,
  und gesammelt in der Bilanz unter "Notizen dieser Woche".
