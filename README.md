## Bellum für Windows

Rundenstrategie auf Sechseckfeldern in den Einigungskriegen 1864 · 1866 · 1870/71: acht Schlachten von den
Düppeler Schanzen bis Sedan auf einem 3D-Gefechtsfeld im echten Höhenrelief der Gegend.
Windows 10/11 (64 Bit), Grafikkarte mit Vulkan (ersatzweise OpenGL), keine Administratorrechte.

### Installieren

In **PowerShell** (Startmenü → „PowerShell“) eingeben:

```powershell
irm https://github.com/timelesstalesclassics/bellum-windows/releases/latest/download/installieren.ps1 | iex
```

Das Skript lädt die neueste Fassung (rund 260 MB), prüft die Prüfsummen gegen das Manifest des Releases und
legt sie nach `%LOCALAPPDATA%\Programs\Bellum` – mit Eintrag im Startmenü und unter *Einstellungen → Apps*
(dort auch entfernen; nach dem Spielstand wird vorher gefragt).

### Updates

Bellum sucht beim Start höchstens einmal am Tag hier nach einer neuen Fassung (abschaltbar). Geladen und
eingespielt wird nur nach einem Klick unter „Updates“ im Hauptmenü und nur mit gültiger Signatur des
Herausgebers. „Zurück auf …“ schaltet auf die vorige Fassung. Der Spielstand bleibt erhalten.

Die `bellum.exe` lässt sich auch einzeln laden und starten; Windows SmartScreen warnt dann, weil sie kein
Windows-Zertifikat trägt, und sie aktualisiert sich nicht selbst.

Bedienung: `LIESMICH.txt` im Programmordner und „Über das Spiel“ im Hauptmenü.
Spielstand und Einstellungen: `%APPDATA%\Godot\app_userdata\Bellum`.

Lizenz: Freeware, siehe `LIZENZ.txt`; Bestandteile anderer Urheber: `DRITTANBIETER.txt`.
