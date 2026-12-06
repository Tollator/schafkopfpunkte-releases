# Datenschutzerklärung (Privacy Policy) — Schafkopf Kasse (Schafkopfpunkte)

**Stand:** 2026-12-06
**App:** `Schafkopf Kasse` (`schafkopfpunkte`)
**Android Package-ID:** `com.schafkopf.kasse`

---

## 1. Verantwortlicher
- **Projekt-Maintainer:** Tollator (GitHub: `https://github.com/Tollator/schafkopfpunkte-releases`)
- **Kontakt / Support:** Öffentlicher Issue-Tracker unter `https://github.com/Tollator/schafkopfpunkte-releases/issues`

---

## 2. Grundsatz (Privacy by Default & Offline-First)
**Schafkopf Kasse** arbeitet vollständig offline-fähig und speichert alle Spielerdaten, Gruppen, Spielabende, Startkapital-Angaben und Änderungsverläufe **ausschließlich lokal auf deinem Gerät** (Room/SQLite & SharedPreferences). Es gibt:
- **Keine Benutzerkonten und keine Registrierung**
- **Keine Werbung, kein Tracking, keine Analyse-SDKs**
- **Keine Cloud-Synchronisation auf Drittanbieter-Server**

---

## 3. Lokaler Peer-to-Peer-Sync (WLAN & Bluetooth)
Wenn du aktiv den **lokalen Sync** im Tab *Sync* startest:
- Werden deine lokal gespeicherten Kassen-Daten direkt zwischen den beteiligten Geräten am Tisch ausgetauscht — entweder im lokalen WLAN (mDNS/NSD + TCP) oder direkt über Bluetooth (RFCOMM).
- Die App verwendet `NEARBY_WIFI_DEVICES` sowie `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` / `BLUETOOTH_ADVERTISE` mit `neverForLocation` ausschließlich zur lokalen Geräteerkennung und Übertragung, niemals zur Standortbestimmung.

---

## 4. In-App-Update (GitHub Releases)
Bei aktivem Update-Check (automatisch mit 6-Stunden-Cooldown oder manuell über *Einstellungen → Nach Updates suchen*):
- Lädt die App die statische Manifest-Datei `update.json` von `https://github.com/Tollator/schafkopfpunkte-releases/releases/latest/download/update.json` über HTTPS.
- Es werden dabei keine personenbezogenen Daten oder Nutzerkennungen übermittelt. APK-Downloads werden lokal per SHA-256 verifiziert.

---

## 5. Freiwilliges In-App-Feedback & Diagnose-Logs
Wenn du aktiv die Feedback-Funktion der App nutzt (*Screenshot-Hinweis*, *Schütteln*, *App-Icon-Shortcut* oder *Einstellungen → Bug oder Idee melden*):
- Werden deine eingegebene Beschreibung sowie (optional, abschaltbar) technische Diagnose-Informationen (App-Version, Android-Version, gekürzte PII-bereinigte Log-Auszüge ohne E-Mails oder Tokens) in ein vorausgefülltes GitHub-Issue im öffentlichen Tracker (`https://github.com/Tollator/schafkopfpunkte-releases`) übernommen.
- Du prüfst und bestätigst den Inhalt vor dem Absenden selbst.

---

## 6. Löschung deiner Daten & Rechte nach DSGVO
Da alle Spiel- und Kassendaten ausschließlich lokal auf deinem Gerät liegen, kannst du sie jederzeit direkt in der App (Archivieren/Löschen) oder vollständig über *Android-Einstellungen → Apps → Schafkopf Kasse → Speicher löschen* bzw. durch Deinstallation entfernen.
Du hast das Recht auf Auskunft (Art. 15), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20), Widerspruch (Art. 21) sowie Beschwerde bei einer Datenschutz-Aufsichtsbehörde (Art. 77 DSGVO).
