# VEGAHASH – Google-Play-Vorbereitung

## Festgelegte Android-App-ID

`com.vegahash.game`

Diese ID ist dauerhaft und darf nach der Veröffentlichung nicht mehr geändert werden.

## Web-App

- Start-URL: https://etzo00190-crypto.github.io/Vegahash/
- Origin/Host: etzo00190-crypto.github.io
- Web-App-Pfad und TWA-Scope: /Vegahash/
- Sprache: Deutsch
- Ausrichtung: Hochformat
- Darstellung: Standalone
- Datenschutz: https://etzo00190-crypto.github.io/Vegahash/privacy.html
- Impressum/Kontakt: https://etzo00190-crypto.github.io/Vegahash/impressum.html

## Bereits vorhanden

- PWA-Webmanifest
- Service Worker
- HTTPS-Hosting über GitHub Pages
- Datenschutzseite und Impressum/Kontaktseite
- Festgelegte Android-App-ID

## Noch erforderlich, bevor ein Store-Upload möglich ist

1. Hochauflösende PNG-App-Icons (mindestens 512 × 512) und Store-Grafiken erstellen.
2. Android-TWA-Projekt mit Bubblewrap oder PWABuilder erzeugen.
3. Android-Signaturschlüssel erzeugen und sicher aufbewahren.
4. SHA-256-Fingerabdruck des tatsächlich verwendeten Signaturschlüssels ermitteln.
5. Mit diesem Fingerabdruck `.well-known/assetlinks.json` auf der Website veröffentlichen. Ohne korrekte Digital Asset Links läuft die TWA nicht vollständig verifiziert.
6. Release-AAB bauen und auf einem Android-Gerät testen.
7. Play-Console-Eintrag, Store-Texte, Screenshots, Inhaltsbewertung und Datensicherheitsangaben ausfüllen.

## Wichtige Hinweise

- Noch wurde kein APK oder AAB erstellt.
- Noch wurde kein Signaturschlüssel erstellt.
- `assetlinks.json` darf erst mit dem echten SHA-256-Fingerabdruck des Release-Schlüssels erstellt werden. Keine Platzhalter veröffentlichen.
- Den privaten Keystore und dessen Passwort niemals in das öffentliche GitHub-Repository hochladen.
- VEGAHASH ist ein virtuelles Spiel. Store-Texte müssen klar sagen, dass keine echten Bitcoins geschürft oder ausgezahlt werden.
- Die Veröffentlichung setzt ein aktives Google-Play-Entwicklerkonto und die jeweils geltenden Google-Play-Anforderungen voraus.

## Nächster technischer Schritt

Icon-Dateien und Store-Grafiken vorbereiten. Danach das TWA-Projekt erzeugen und den Release-Schlüssel lokal bzw. in geschützten GitHub-Secrets einrichten.
