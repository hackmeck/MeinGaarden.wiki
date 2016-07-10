Das AppWidget scheint mit Android 6.0 Probleme zu bereiten. In Android 4.4.2 scheint es noch zu laufen. Nach der Installation auf der Arbeitsfläche dauert es allerdings bis zur ersten Synchronisation, bis ein Bild und weitere Infos angezeigt werden. Ein Bugfix ist in Arbeit. Ursache ist eine fehlerhafte Layout-Datei.

## Dateiliste
* .../MeinGaardenAppWidget.java
* .../MeinGaardenAppWidgetConfigureActivity.java
* xml/meingaarden_app_widget_info.xml - Enthält Basis-Informationen zum Widget
* xml/new_app_widget.xml - Enthält das eigentliche UI-Layout

## HOWTO
Wie ändere ich die Startgröße des Widgets?

In der Datei meingaarden_app_widget_info.xml ca. Zeile 20+21 "android:minHeight" und "android:minWidth" ändern.

Wie ändere ich die Hintergrundfarbe?
In der Datei new_app_widget.xml ca. Zeile 5 "android:background" ändern.

## TODO
* Dateiliste erstellen
* Voransicht für Widget erstellen
* Detailierte Funktionsbeschreibung