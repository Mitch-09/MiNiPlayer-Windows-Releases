# MiNi Player für Windows – Releases

Dieses öffentliche Repository dient ausschließlich der Verteilung freigegebener **Windows-Installationsdateien (`.exe`, x64)**, des Update-Manifests (`windows-update.json`) und der zugehörigen Prüfsummen (`SHA256SUMS`). Der Quellcode bleibt strikt privat.

**Aktuelle Version:** [Neuestes Release herunterladen](https://github.com/Mitch-09/MiNiPlayer-Windows-Releases/releases/latest). Alle bisherigen Versionen stehen unter [Releases](https://github.com/Mitch-09/MiNiPlayer-Windows-Releases/releases).

## Installation unter Windows 10 / 11 (x64)

- Ausschließlich die Datei `MiNiPlayer-Setup-<version>-x64.exe` aus einem veröffentlichten Release verwenden.
- Installer, `windows-update.json` und `SHA256SUMS` gehören zum selben Release. Die SHA-256-Prüfsumme vor der Erstinstallation prüfen.
- Hinweis zu **Windows SmartScreen**: Solange kein kostenpflichtiges Code-Signing-Zertifikat hinterlegt ist, kann Windows SmartScreen beim ersten Start warnen („Weitere Informationen“ → „Trotzdem ausführen“), sofern die Prüfsumme übereinstimmt.
- Die Installation erfolgt standardmäßig pro Benutzer in `%LOCALAPPDATA%\Programs\MiNiPlayer` (kein Java erforderlich, Laufzeitumgebung ist gebündelt).
- Lokale App-Daten, Cache und verschlüsselte Zugangsdaten liegen getrennt in `%LOCALAPPDATA%\MiNiPlayer` und bleiben bei Updates erhalten.
- Spätere Updates: **Einstellungen → Über MiNi Player → Nach Updates suchen**. Downloads werden lokal per SHA-256 geprüft und erst nach ausdrücklicher Bestätigung gestartet.

Die App liefert keine Sender, Filme, Serien oder IPTV-Zugangsdaten mit. Dieses Repository enthält keinen Quellcode, keine privaten Schlüssel, keine Tokens und keine Nutzerkonfigurationen.
