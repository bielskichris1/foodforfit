# Food for Fit – PWA

Kalorien- und Makro-Tracker mit Foto-Scan (Gemini). Läuft komplett im Browser, Daten bleiben lokal auf dem Gerät.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die App |
| `manifest.json` | PWA-Beschreibung (Name, Farben, Icons) |
| `sw.js` | Service Worker (Offline-Start) |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icons |

Alle Dateien müssen im **gleichen Ordner** liegen (oberste Ebene des Repositorys).

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen (z. B. `food-for-fit`). Es darf öffentlich sein – die App enthält keine persönlichen Daten.
2. Alle Dateien aus diesem Ordner hochladen (**Add file → Upload files**), dann **Commit changes**.
3. **Settings → Pages**: unter *Build and deployment* bei *Source* **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ca. 1 Minute ist die App erreichbar unter `https://DEIN-NAME.github.io/food-for-fit/`.

## Auf dem Android-Handy installieren

1. Die Adresse in **Chrome** öffnen.
2. Menü (drei Punkte) → **App installieren** (oder *Zum Startbildschirm hinzufügen*).
3. Die App liegt jetzt mit Icon auf dem Startbildschirm und startet im Vollbild, auch offline.

## Bestehende Daten übernehmen

Die lokalen Daten hängen an der Adresse der Seite. Auf der neuen Adresse startet die App deshalb leer.

1. In der **alten Version**: *Zahnrad oben rechts → JSON-Datei herunterladen*.
2. In der **neuen App**: *Zahnrad oben rechts → JSON-Datei importieren* und bestätigen.

## Foto-Scan einrichten

Unter *Zahnrad oben rechts → Gemini Vision API-Key* den eigenen Key (kostenlos in Google AI Studio) eintragen und mit *Verbindung testen* prüfen. Der Key liegt nur in diesem Browser und ist im JSON-Backup enthalten – Backups deshalb nicht weitergeben. Der Scan braucht Internet, alles andere funktioniert offline.

Standardmodell ist `gemini-3.5-flash-lite` (klein, schnell, meist großzügigstes Gratis-Kontingent). Meldet Google „Modell nicht gefunden“ (HTTP 404), probiert die App automatisch aktuelle Alternativen durch und merkt sich das funktionierende Modell. Bei Bedarf lässt sich der Modellname im gleichen Bereich von Hand ändern.

## Lebensmittel ohne Etikett (Gemüse, Eier, Fleisch)

Unter *Hinzufügen & Scan → Ohne Etikett: KI-Schätzung* die Mahlzeit mit Mengen beschreiben, z. B. „3 Eier (Gr. M), 200 g Brokkoli gedünstet, 1 TL Olivenöl“. Gemini schätzt jede Zutat einzeln, die Summe landet als 1 Portion im Rechner und lässt sich dort noch anpassen. Es sind Schätzwerte – bei genauem Tracking lieber wiegen und mit Datenbankwerten rechnen.

## Portionsgröße

Beim Etiketten-Scan wird eine angegebene Portionsgröße (z. B. „Portion = 200 g“) erkannt und im Feld *Portionsgröße* eingetragen. Beim Wechsel zwischen „Pro 100 g“ und „Pro Portion“ werden die Werte dann automatisch umgerechnet. Das Feld lässt sich auch von Hand ausfüllen. Unter dem Feld zeigt eine Hinweiszeile die Werte der jeweils anderen Ansicht. Ändert man die Portionsgröße in der Ansicht „Pro Portion“, rechnen die Werte (kcal, Fett usw.) proportional mit. Wird in der Ansicht „Pro 100 g“ ein Favorit gespeichert und ist eine Portionsgröße eingetragen, gilt diese Grammzahl als Menge (z. B. „Pudding (200 g)“).

## Übersicht mit frei wählbarer Tageszahl

Unten im Tagesplan zeigt die Übersicht standardmäßig 7 Tage. Mit den Buttons 7 / 14 / 30 oder mit − / + bzw. direkter Eingabe (1–90) stellst du die Anzahl ein; sie wird auf dem Gerät gemerkt. Die letzte Zeile „Σ“ rechnet alle angezeigten Tage zusammen (kcal, Eiweiß, KH, Fett). Der Balken vergleicht die Summe mit den Tageszielen der erfassten Tage, darunter steht die Abweichung zum Ziel.

## Einstellungen und Google-Drive-Sicherung (Zahnrad)

Das runde Zahnrad oben rechts neben dem Hell/Dunkel-Schalter öffnet die Einstellungen: Google-Drive-Sicherung, Gemini-API-Key und JSON-Backup (Export, Import, Zurücksetzen). Der Tab *Ziele* enthält nur noch Tagesziele und Morgenroutine.

**Drive-Sicherung einrichten (einmalig):** Die Anleitung steht in den Einstellungen unter „Einrichtung der Client-ID“. Kurz: in der Google Cloud Console ein Projekt anlegen, die Google Drive API aktivieren, einen OAuth-Client vom Typ *Webanwendung* mit der Adresse deiner GitHub-Pages-Seite als autorisierte JavaScript-Quelle erstellen, dich als Testnutzer eintragen und die Client-ID in die App einfügen. Danach genügt ein Tipp auf *In Google Drive sichern* bzw. *Aus Google Drive wiederherstellen*. Die Datei `food-for-fit-backup.json` liegt sichtbar in deinem Drive, die App sieht nur diese eigene Datei.

## Updates einspielen

Geänderte Dateien einfach im Repository ersetzen. Die App holt die neue Version beim nächsten Start im Hintergrund und zeigt dann den Hinweis „Neue Version verfügbar“ mit einem Button zum Aktualisieren. Ein Hochzählen der Version in `sw.js` ist nicht nötig.

## Wichtig: regelmäßig sichern

Android kann App-Daten bei Speichermangel löschen. Die App fragt dafür dauerhaften Speicher an und erinnert nach 7 Tagen ohne Backup. Trotzdem gilt: gelegentlich ein JSON-Backup herunterladen.
