# Schafkopf Kasse (Schafkopfpunkte) — Releases & Feedback

Die native Android-App für deine Schafkopf-Runde: Gewinne, Verluste, optionales globales Startkapital, feste Gruppen (4–7 Spieler), Live-Nullsummen-Prüfung und lokaler Peer-to-Peer-Sync über **WLAN (NSD + TCP)** und **Bluetooth (RFCOMM)** — komplett offline-fähig ohne Cloud-Zwang oder Konto.

Dieses öffentliche Repository enthält **ausschließlich offizielle Releases, Downloads (`update.json`, SHA-256 Checksummen), Datenschutzerklärung und den öffentlichen Issue-Tracker**.

---

## Vorschau (Light & Dark Mode)

| Übersicht & Spielerstand (Light) | Spielabend & Nullsummen-Prüfung | Lokaler WLAN- & Bluetooth-Sync (Dark) |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-uebersicht-light.png" alt="Übersicht und aktueller Spielerstand" width="240" /> | <img src="docs/screenshots/02-spielabend-editor.png" alt="Spielabend erfassen mit Nullsummen-Prüfung" width="240" /> | <img src="docs/screenshots/03-sync-dark.png" alt="Lokaler WLAN- und Bluetooth-Sync im Dark Mode" width="240" /> |

---

## Funktionen im Überblick
- **Aktueller Stand pro Person:** Übersichtliche Rangliste inkl. optionalem globalem Startkapital (jederzeit nachträglich änderbar).
- **Spielerpool & feste Gruppen (4–7 Spieler):** Stammrunden einmal anlegen oder spontan frei aus dem Spielerpool zusammenstellen.
- **Spielabend-Erfassung:** Datumsfeld (aktuelles Datum vorbelegt, frei änderbar), Cent-genaue Eingabe, Live-Nullsummen-Prüfung mit Auto-Ausgleich und nachvollziehbarem Änderungsverlauf.
- **Lokaler Peer-to-Peer-Sync:** Direkter Abgleich am Tisch über **WLAN (NSD + TCP, inkl. IP-Fallback)** oder **Bluetooth (RFCOMM)** — unterstützt sowohl *Einer für alle* als auch *Nur mein Gewinn* mit konfliktfreiem Merge.
- **Barrierefrei & Modern:** Material 3 (Wirtshaus Modern Light & Baize Dark, WCAG-2.1-AA-Kontrast geprüft), Android-16/17-Edge-to-Edge-Layout und integrierter In-App-Updater.

---

## Download & In-App-Update
- Lade die aktuelle APK unter **[Releases](https://github.com/Tollator/schafkopfpunkte-releases/releases/latest)** herunter.
- **Integrierter In-App-Updater:** Die App prüft automatisch (mit 6-Stunden-Cooldown) sowie manuell unter *Einstellungen (⚙) → Nach Updates suchen* gegen `update.json` und verifiziert Downloads per **SHA-256**.
- **Obtainium-kompatibel:** Dieses Repository kann direkt als GitHub-Quelle in *Obtainium* eingebunden werden.
- **Systemvoraussetzung:** Android 8.0 (API 26) oder neuer.

---

## Fehler melden oder Feature vorschlagen
- **Direkt in der App (Android Feedback-Trio):**
  - Screenshot machen (Snackbar-Hinweis *„Feedback senden?“*)
  - Gerät kräftig schütteln (in den Einstellungen jederzeit abschaltbar)
  - App-Icon lange drücken (*Bug / Idee*) oder über *Einstellungen (⚙) → Bug oder Idee melden*
- **Oder direkt hier auf GitHub:** [Neues Issue erstellen](https://github.com/Tollator/schafkopfpunkte-releases/issues/new/choose)

---

## Datenschutz
Alle Daten bleiben lokal auf deinem Gerät — keine Konten, keine Werbung, kein Tracking. Details findest du in der [Datenschutzerklärung](PRIVACY_POLICY.md).
