### Projekt herunterladen
Mit eingerichtetem SSH: `git clone git@github.com:jalfsoftware/jalf.git`  
Ohne SSH über HTTPS: `git clone https://github.com/jalfsoftware/jalf.git`

### Bibliotheken herunterladen und IDE-Projektdateien generieren
Eclipse:  
`./gradlew eclipse` in Bash, `gradlew.bat eclipse` in Windows  
File -> Import -> Existing project into workspace -> .project-Datei auswählen

IntelliJ:  
`./gradlew idea` in Bash, `gradlew.bat idea` in Windows  
File-> Open -> Ordner auswählen

Gradle-IDE-Integration nicht aktivieren. https://github.com/libgdx/libgdx/wiki/Improving-workflow-with-Gradle