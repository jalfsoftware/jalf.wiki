### Hauptverzeichnis

Ordner/Datei | Beschreibung
--- | ---
core/ | Platformunabhängiger Programmcode
desktop/ | Code speziell für Ausführung auf Desktops (Windows, Mac, Linux, allgemein Systeme mit JRE)
gradle/ | Gepackte gradle-wrapper-Datei und zugehörige Einstellungen zur Verwendung von Gradle
.gitignore | Datei zur Definition der nicht zu versionierenden Dateien (temp-Ordner, IDE-Einstellungen, ...)
README.md | Die Datei welche Unterhalb der Verzeichnisstruktur in GitHub angezeigt wird
build.gradle | Gradle-Build-Config für das gesamte Projekt
gradle.properties |
gradlew	| Gradle-Kommandozeilen-Einstieg für Unix-basierende Systeme / ->Bash
gradlew.bat | gradlew für Windows
settings.gradle |

### core
- __assets__ Verzeichnis für "Medien"-Dateien (Bilder, Bilddefinitionen, Spiellevel)
  - __defaultmaps__ Enthält die spielbaren Level/Maps
  - __konzepte__ Designkonzepte, nicht im Spiel eingebunden
  - __skin__  Schriftarten, Bilder, Definitionen für den von Scene2d.UI verwendeten Skin zur Darstellung des GUI
- __src/com/jalfsoftware/jalf__
  - __entities__ Paket enthält Spieler- und Gegnerklassen
  - __helper__ Paket für sonst nicht weiter kategorisierbare Klassen (z. B. Map-Halterklasse)
  - __screens__ Screens
  - __services__ Paket für Services wie Benutzereinstellungen, Sound- und Spielfortschrittmanager
  - _Jalf.java_ Klasse für Spielinstanz / Gamestatemanager
- _build.gradle_ Gradle-Konfiguration für Core-Modul-Abhängigkeiten

### desktop ###
- __src/com/jalfsoftware/desktop__
 - _DesktopLauncher.java_ Enthält main-Methode und ist der Einstieg in das Programm für Ausführung auf dem Desktop
- _build.gradle_ Gradle-Konfiguration für Desktop-Modul-Abhängigkeiten