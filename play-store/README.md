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
6. Release-AAB mit dem zum Veröffentlichungszeitpunkt erforderlichen Ziel-API-Level bauen. Für Einreichungen ab 31. August 2026 ist Android 16 (API 36) oder höher erforderlich.
7. Release-AAB auf einem Android-Gerät testen.
8. Play-Console-Eintrag, Store-Texte, Screenshots, Inhaltsbewertung und Datensicherheitsangaben ausfüllen.
9. Bei einem neuen persönlichen Play-Console-Konto: geschlossenen Test mit mindestens 12 Testern durchführen, die 14 Tage ununterbrochen angemeldet bleiben, und danach Produktionszugang beantragen.

## Wichtige Hinweise

- Noch wurde kein APK oder AAB erstellt.
- Noch wurde kein Signaturschlüssel erstellt.
- `assetlinks.json` darf erst mit dem echten SHA-256-Fingerabdruck des Release-Schlüssels erstellt werden. Keine Platzhalter veröffentlichen.
- Den privaten Keystore und dessen Passwort niemals in das öffentliche GitHub-Repository hochladen.
- VEGAHASH ist ein virtuelles Spiel. Store-Texte müssen klar sagen, dass keine echten Bitcoins geschürft oder ausgezahlt werden.
- Die Veröffentlichung setzt ein aktives Google-Play-Entwicklerkonto und die jeweils geltenden Google-Play-Anforderungen voraus.

## Nächster technischer Schritt

Icon-Dateien und Store-Grafiken vorbereiten. Danach das TWA-Projekt erzeugen und den Release-Schlüssel lokal bzw. in geschützten GitHub-Secrets einrichten.

## Google-Play-Anforderungen (Stand 26. Dezember 2026)

- Neue Apps und Updates müssen ab 31. August 2026 Android 16 / API 36 oder höher als Ziel verwenden.
- Neue persönliche Entwicklerkonten, die nach dem 13. November 2023 erstellt wurden, müssen vor dem Produktionszugang einen geschlossenen Test mit mindestens 12 Testern über 14 zusammenhängende Tage absolvieren.
- Die Play-Console-Registrierung kostet einmalig 25 US-Dollar.

Offizielle Informationen:
- [Ziel-API-Level](https://support.google.com/googleplay/android-developer/answer/11926878?hl=de)
- [Testanforderungen für neue persönliche Konten](https://support.google.com/googleplay/android-developer/answer/14151465)
- [Play-Console-Registrierung](https://support.google.com/googleplay/android-developer/answer/6112435)

## Hosting-Hinweis für Digital Asset Links

Die aktuelle GitHub-Pages-Adresse ist eine Projektseite unter `https://etzo00190-crypto.github.io/Vegahash/`. Digital Asset Links müssen jedoch unter dem Origin-Pfad `https://etzo00190-crypto.github.io/.well-known/assetlinks.json` erreichbar sein. Eine Datei im Projektordner `Vegahash/.well-known/` wäre nur unter `/Vegahash/.well-known/` erreichbar und reicht für die Origin-Verifizierung nicht aus.

Vor dem TWA-Release muss deshalb eine Lösung gewählt werden: eine eigene Domain bzw. ein Hosting, das den Root-Pfad `/.well-known/` bereitstellen kann, oder eine GitHub-Pages-Root-Site unter dem Account-Origin. Erst danach wird die endgültige TWA-Konfiguration erstellt.
