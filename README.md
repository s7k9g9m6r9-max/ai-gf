# AI GF – Web-App-Prototyp 0.1

## Lokal starten
1. ZIP entpacken.
2. Im Ordner einen lokalen Webserver starten, z. B.:
   `python3 -m http.server 8000`
3. Im Browser `http://localhost:8000` öffnen.

Alternativ die Dateien auf einen HTTPS-Host laden (z. B. GitHub Pages oder Netlify), damit die PWA-Installation und der Service Worker funktionieren.

## Enthalten
- Responsive Oberfläche für iPhone und Android
- Charakterprofil (lokal gespeichert)
- Bis zu 5 Referenzbilder, Vorschau und Entfernen
- Prompt-Vorbereitung für Bild- und Videoaufträge
- Lokale Chat-Demo und optionaler Gesprächsverlauf
- PWA-Grundgerüst

## Noch nicht enthalten
- Echte KI-Chat-API
- Echte Bild-/Video-Generierung
- Audioaufnahme und Sprachausgabe
- Benutzerkonten, Cloud-Speicher und Synchronisierung
- Zahlungsabwicklung

## Nächster technischer Schritt
Backend mit Authentifizierung, Datenbank und privaten Datei-Uploads aufsetzen. API-Schlüssel ausschließlich serverseitig speichern. Für Bild-/Videogenerierung einen Anbieter auswählen, der Referenzbilder und Character Consistency unterstützt. Vor Produktivbetrieb Datenschutz, Altersprüfung, Einwilligungen, Löschkonzept, Moderation und Anbieterbedingungen prüfen.

**Datenschutzhinweis:** Dieser Prototyp speichert Charakterdaten, Referenzbilder und Chatverlauf in `localStorage` des verwendeten Browsers. Es gibt keine Übertragung an einen Server. Löschen der Browserdaten entfernt diese lokalen Inhalte. Nicht für sensible oder fremde Fotos verwenden.
AI GF Deployment