Dieses Dokument bietet eine kurze Übersicht über die verschiedenen Displays des sMirrors und erläutert, wie und wo Inhalte abgeändert oder ergänzt werden können.

## Displays
Der sMirror unterstützt verschiedenen Displays, dynamische Anzeigen von Inhalten, die auf den unterschiedlichen Boxen ausgespielt werden können.

Sofern vorhanden sind Parameter die zur Konfiguration der Darstellung mit angegeben. Die Parameter sind, sofern nicht anders angegeben, zwingend notwendig. Parameter werden über die URI übergeben. In der Regel sind die URL-Parameter case-sensitive. Beispiel:

```
http://smirrormaster.local/displays/sprueche?kategorie=Musk
```

* ### calendar
  Zeigt die nächsten Kalendereinträge an.

* ### countdown
  Zeigt eine Uhr und die verbleibende Zeit bis zum nächsten Termin an, sofern ein zukünftiger Termin am selben Tag existiert.

* ### gutenMorgen
  Zeigt ein putziges Kätzchen und eine freundliche Begrüßung an. Die Begrüßungstexte können unter `slave/displays/assets/src/js/gutenMorgen/greetings.js` bearbeitet werden.
  
  #### Parameter
  * `name`: Name für personalisierte Ansprache

* ### maus
  Zeigt täglich einen neuen Clip aus der Sendung mit der Maus an.

* ### news
  Zeigt die fünf neuesten Spiegel-Online-Schlagzeilen an.

* ### sprueche
  Zeigt wunderbar motivierende, inspirierende Zitate von schlauen (?) Menschen an.
  
  #### Parameter
  * `kategorie`: Kategorie-ID
  
  #### Inhalte
  Die Inhalte sind als CSV-Datei unter `slave/displays/sprueche/smirror-sprueche.csv` hinterlegt. Zu beachten:
  
  * Keine Kopfzeile
  * Trennzeichen ist ein Komma: `,`
  * Sofern der Text einer Spalte das Trennzeichen enthält, muss er zwingend mit Anführungszeichen (`"`) umschlossen werden.
  *  1. Spalte: Kategorie-ID, 2. Spalte: Name des Zitat-Urhebers, 3. Spalte: Zitat

* ### stocks
  Zeigt abwechselnd den Kursverlauf von DAX, Microsoft-Aktie sowie den Wechselkurs Bitcoin-Euro an.
  
  #### Inhalte
  Die angezeigten Kurse können theoretisch unter `slave/displays/assets/src/js/stocks.js` angepasst werden. Aber lieber die Hände davon lassen! ;)

* ### tagesschau100sek
  Zeigt die letzte verfügbare Folge der Tagesschau in 100 Sekunden an.

* ### transit
  Zeigt die nächsten Nahverkehrsverbindungen für einen gegeben Start- sowie Zielort an.
  
  #### Inhalte
  Start und Ziel können unter `slave/displays/assets/src/js/transit.js` über die Konstanten `ORIGIN` und `DESTINATION` angepasst werden.

* ### twitter
  Zeigt die neuesten Tweets in der eigenen Timeline an.
  
  #### Inhalte
  Der verwendete Account kann theoretisch angepasst werden, aber lieber die Hände davon lassen.

* ### video
  Spielt ein Video ab.
  
  #### Parameter
  * `kategorie`: Kategorie-ID.

  #### Inhalte
  * **Wichtig**: Die Videodateien selbst sind nicht Bestandteil dieses Repositories, sie müssen manuell in das Verzeichnis `slave/displays/video/videos` kopiert werden. Die Zuordnung Videodateien-Kategorien kann unter `slave/displays/assets/src/js/video/videos.js` angepasst werden. Werden mehrere Videodateien für eine Kategorie hinterlegt, wird täglich ein anderes ausgespielt.

* ### weather
  Zeigt aktuelle Wetterinformationen sowie einen Niederschlagsradar an.

  #### Inhalte
  Der Ort, für den die Wetterinformationen abgerufen werden, kann theoretisch angepasst werden. Allerdings erkennt zum einen die Wetter-API nicht immer zuverlässig den Ort, zum anderen muss die URL des Radar-GIFs manuell angepasst werden.
  