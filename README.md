# MiNi Player für Windows – Releases

Dieses öffentliche Repository dient ausschließlich der Verteilung freigegebener **Windows-Installationsdateien (`.exe`, x64)**, des Update-Manifests (`windows-update.json`) und der zugehörigen Prüfsummen (`SHA256SUMS`). Der Quellcode bleibt strikt privat.

**Aktuelle Version:** [Neuestes Release herunterladen](https://github.com/Mitch-09/MiNiPlayer-Windows-Releases/releases/latest). Alle bisherigen Versionen stehen unter [Releases](https://github.com/Mitch-09/MiNiPlayer-Windows-Releases/releases).

## Funktionen

MiNi Player ist ein Player für deine eigene IPTV-Quelle (Xtream-Zugang mit Server-URL, Benutzername und Passwort).

- **Live-TV:** Senderliste, Favoriten und Programmübersicht (EPG), auf Wunsch mit eigener XMLTV-URL
- **Filme und Serien:** Kataloge mit Beschreibung, Laufzeit und Trailern, soweit deine Quelle sie liefert
- **Weiterschauen:** angefangene Titel fortsetzen oder von vorn starten
- **Startseite:** Empfehlungen, Lieblingssender und zuletzt Gesehenes auf einen Blick
- **Updates:** direkt in der App

Was sich in den einzelnen Versionen geändert hat, steht unter [Releases](https://github.com/Mitch-09/MiNiPlayer-Windows-Releases/releases).

## Installation unter Windows 10 / 11 (x64)

- Ausschließlich die Datei `MiNiPlayer-Setup-<version>-x64.exe` aus einem veröffentlichten Release verwenden.
- Installer, `windows-update.json` und `SHA256SUMS` gehören zum selben Release. Die SHA-256-Prüfsumme vor der Erstinstallation prüfen ([Anleitung](#prüfsumme-kontrollieren)).
- Hinweis zu **Windows SmartScreen**: Solange kein kostenpflichtiges Code-Signing-Zertifikat hinterlegt ist, kann Windows SmartScreen beim ersten Start warnen („Weitere Informationen“ → „Trotzdem ausführen“), sofern die Prüfsumme übereinstimmt.
- Die Installation erfolgt standardmäßig pro Benutzer in `%LOCALAPPDATA%\Programs\MiNiPlayer` (kein Java erforderlich, Laufzeitumgebung ist gebündelt).
- Lokale App-Daten, Cache und verschlüsselte Zugangsdaten liegen getrennt in `%LOCALAPPDATA%\MiNiPlayer` und bleiben bei Updates erhalten.
- Spätere Updates: **Einstellungen → Über MiNi Player → Nach Updates suchen**. Downloads werden lokal per SHA-256 geprüft und erst nach ausdrücklicher Bestätigung gestartet.

## Prüfsumme kontrollieren

1. Installer und `SHA256SUMS` aus **demselben** Release in den Ordner „Downloads“ herunterladen.
2. PowerShell öffnen (Startmenü → „PowerShell“) und diese Befehle ausführen:

   ```powershell
   cd "$HOME\Downloads"
   Get-FileHash .\MiNiPlayer-Setup-*-x64.exe -Algorithm SHA256 | Format-List Path, Hash
   Get-Content .\SHA256SUMS
   ```

3. Den Wert hinter `Hash` mit der Zeile vergleichen, die in `SHA256SUMS` vor dem Namen des Installers steht. Groß- und Kleinschreibung spielt keine Rolle.

Stimmen die Werte nicht überein, den Installer **nicht starten**, sondern löschen und beide Dateien erneut herunterladen. Eine passende Prüfsumme zeigt, dass die Datei vollständig und unverändert heruntergeladen wurde. Sie ersetzt keine digitale Signatur.

## Deinstallation

1. MiNi Player beenden.
2. **Windows-Einstellungen → Apps → Installierte Apps** öffnen (Windows 10: **Apps & Features**), MiNi Player auswählen und **Deinstallieren** klicken.
3. Sollen auch Einstellungen, Cache und gespeicherte Zugangsdaten weg, den Ordner `%LOCALAPPDATA%\MiNiPlayer` löschen, falls er noch vorhanden ist. Das lässt sich nicht rückgängig machen.

## Fehler melden

Fehler bitte über das [Fehlerformular](https://github.com/Mitch-09/MiNiPlayer-Windows-Releases/issues/new?template=fehler.yml) melden (GitHub-Konto erforderlich).

**Achtung:** Meldungen sind öffentlich. Keine Server-URLs, Benutzernamen, Passwörter oder Stream-Links posten und sie auch in Screenshots unkenntlich machen.

Die App liefert keine Sender, Filme, Serien oder IPTV-Zugangsdaten mit. Dieses Repository enthält keinen Quellcode, keine privaten Schlüssel, keine Tokens und keine Nutzerkonfigurationen.
