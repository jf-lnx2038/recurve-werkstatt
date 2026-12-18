# Recurve-Werkstatt

Offline-fähige Web-App (PWA) mit Rechnern für Spinewert, Auszugslänge, Bogenlänge, Zuggewicht auf den Fingern, Pfeilgewicht/GPP und FOC sowie einer abhakbaren Schritt-für-Schritt-Anleitung für das Recurve-Setup.

## Veröffentlichen mit GitHub Pages

1. Auf github.com ein neues Repository anlegen, z. B. `recurve-werkstatt`, Sichtbarkeit **Public** (GitHub Pages ist im kostenlosen Tarif nur für öffentliche Repositories verfügbar).
2. Im Repository **Add file > Upload files** wählen und den gesamten Inhalt dieses Ordners hochladen, einschließlich des Ordners `fonts`. Dann **Commit changes**.
3. **Settings > Pages**: Unter *Build and deployment* als Quelle **Deploy from a branch** wählen, Branch **main**, Ordner **/ (root)**, speichern.
4. Nach ein bis zwei Minuten ist die App erreichbar unter `https://<Benutzername>.github.io/recurve-werkstatt/` (aktuell: https://jf-lnx2038.github.io/recurve-werkstatt/).

## Auf dem Handy installieren

- **Android (Chrome):** Adresse öffnen, Menü (⋮) > **App installieren** bzw. **Zum Startbildschirm hinzufügen**.
- **iPhone (Safari):** Adresse öffnen, Teilen-Symbol > **Zum Home-Bildschirm**.

Die App einmal mit Netz öffnen. Danach läuft sie auch ohne Internet.

## Updates

Nach Änderungen an den Dateien in `sw.js` den Wert `VERSION` erhöhen (z. B. `v2`) und alles erneut hochladen. Die App lädt die neue Fassung beim nächsten Öffnen mit Netz.

## Daten

Alle Eingaben werden nur lokal auf dem jeweiligen Gerät gespeichert. Mit **Sichern** und **Laden** lässt sich das Setup als Datei (z. B. in Google Drive) ablegen und auf ein anderes Gerät übertragen.

Schriften: Barlow und Barlow Condensed (SIL Open Font License, siehe `fonts/OFL.txt`).
