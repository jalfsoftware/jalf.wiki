### Abgabetermin: 14.1.

Basisimplementierung (Branch: base):
- ~~Screens~~
  - ~~MenuScreen~~
  - ~~OptionsScreen~~
  - ~~GameScreen~~
- ~~Eine Map~~
- ~~Abbilden der Map im Spiel~~
- ~~Spieler + Bewegung des Spielers~~

***

Flaiker - **Map- und Spielerlogik**:
- ~~Kollisionsabfrage~~
- ~~Variables Laden von Leveln + Levelauswahlscreen~~
- ~~Logik für UI-Elemente~~
  - ~~Spielzeit~~
  - ~~Leben~~
  - ~~Lebenspunkte~~
- ~~Beziehung zwischen Maptiles und Spielphysik~~
  - ~~Eis verlangsamt Beschleunigung des Spielers~~
  - ~~Leitern ermöglichen Klettern~~
- ~~Debugkonsole~~

***

haenschenklein - **UI-Gestaltung und Grafikdesign**
- Ingame-UI
  - Parameter
    - ~~Zeit~~
    - ~~Leben~~
    - aktuelle Ability-
    - Score (Was zählen wir?)
- Menü-UI
    - Game-Over-Screen
- Assets(+Animationen) für:
  - Spieler
    - Der JALF
  - ~~Gegner~~
  - ~~Maptilesets~~
    - ~~Eis~~
    - ~~Schlamm~~
    - ~~Gras~~
    - ~~Spikes/Lava/Feuer~~
    - ~~Wasser~~
  - ~~Items~~
    - ~~Münzen~~
    - ~~Fähigkeiten Items~~
  - ~~Fähigkeiten~~

***

Aloewen - **Gegner und KI**
- ~~Gegner~~
- ~~Bewegung der Gegner~~ und Nutzen von Fähigkeiten durch KI
  - ~~Bei Wand -> Richtung wechseln~~
- Interaktion zwischen Gegner und Spieler
  - Schaden bei Zusammenstoß

***

oOAbaddonOo - **Fähigkeiten und Items**
- Fähigkeiten für Spieler und Gegner
  - ~~Feuerball~~
    - Poolable
  - Unverwundbarkeit
  - ~~Geschwindigkeitserhöhung~~
  - ~~Sprunghöhe / Doppelsprung~~
- ~~Fähigkeiten werden durch das Aufheben von Items freigeschaltet~~
- ~~Items ohne Fähigkeiten~~
  - ~~Leben++~~
  - ~~HP++~~
- Itemtiles zu Objekten