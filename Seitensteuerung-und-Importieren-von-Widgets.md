Wird eine Visu-Seite im Browser aufgerufen, dann muss diese durch die Twig Template Engine (Twig) erst zusammengebaut werden, bevor der Server sie an den Browser ausliefern kann. Twig sucht dazu in festgelegten Ordnern (Loader Path, siehe unten) und ggfls. weiteren Namespaces die benötigten Vorlagen und Macros zusammen, setzt die vom Anwender in den Widget-Aufrufen definierten items und Optionen in die Widget-Macros ein und erstellt daraus das auszuliefernde html-Dokument. Darin sind dann alle statischen Inhalte der Seite enthalten. 

Die Twig Template Engine unterstützt in v1.x noch das zentrale Importieren von Makros in den "Elternvorlagen", die z.B. mit dem `{% extends %}` tag in die Visu-Seite eingebunden werden. Twig v1.x wird allerdings seit November 2021 nicht mehr weiter gepflegt. Aktuell (Februar 2025) mussten zwecks Kompatibilität mit php 8.4 bereits kleinere Änderungen gemacht werden, aber es besteht noch keine Notwendigkeit eines Wechsels. 

Der User braucht sich in der Regel nicht darum zu kümmern, wo Widgets gespeichert sind, weil smartVISU diese selbständig sucht:

1. in der index.php wird der Twig-FileSystemLoader definiert, in dem die üblichen Pfade angelelegt werden, in denen die Template Engine Dateien für extends, include oder import sucht. Aktuell sind das die Verzeichnisse
   - ./pages/&lt;konigurierte Seiten&gt;
   - ./pages/smarthome (sofern dieses existiert)
   - ./pages/base
   - ./apps
   - ./dropins

> Ab smartVISU v3.3 wurde dies auf namespaces umgestellt. Alle Widget-Ordner werden nun  über einen namespace "@widgets" adressiert:
   - ./pages/&lt;konigurierte Seiten&gt;/widgets
   - ./widgets
   - ./dropins/widgets
   - ./dropins/shwidgets (für Plugin-spezifische Widgets von smarthomeNG)

Dies war in v3.3 noch zusätzlich zum bisherigen Pfad implementiert. Ab v3.5 wurden die Widget-Ordner vom bisherigen Pfad getrennt, so dass sie ausschließlich über den namespace adressiert werden können.

2. In den regulären Visu-Seiten wird i.d.R. die base.html eingebunden, die die Seitenaufteilung für Seitenmenü und Visuseite macht (alternativ die full.html, die eine Visuseite ohne Seitenmenü aufbaut). Beide erweitern die root.html, in der die wesentlichen Vorbereitungen für den Seitenaufbau vorgenommen werden:
   - es werden alle html-Dateien importiert, die in ./dropins/widgets, ./dropins/shwidgets und ./pages/&lt;konfigurierte Seiten&gt;/widgets gefunden werden.
   - es werden alle css.Dateien importiert, die in  ./dropins, ./dropins/widgets, ./dropins/shwidgets, ./pages/&lt;konfigurierte Seiten&gt;/widgets, ./pages/&lt; konfigurierte Seiten&gt;/widgets und ./pages/&lt;konfigurierte Seiten&gt;/css gefunden werden
   - es werden alle js-Dateien importiert, die in ./dropins, ./dropins/widgets, ./dropins/shwidgets, ./pages/&lt;konfigurierte Seiten&gt;/widgets und ./pages/&lt;konfigurierte Seiten&gt;/js gefunden werden
   - zusätzlich werden alle fest zu smartVISU gehörenden Bibliotheken und Widgets (html, css und js) importiert
   - danach werden Initialisierungen vorgenommen und der io-Treiber gestartet.

3. Während für die regulären Visu-Seiten alle benötigten Module automatisch importiert werden, muss man in eigenen Widgets die verwendeten smartVISU-Widgets selbst importieren. Das geht i.d.R. ohne Pfadangaben (s. Punkt 1). Zudem kann man mit der Twig-Funktion asset_exists() prüfen, ob eine Datei vorhanden ist:

    `{% if asset_exists('mywidget.html' %}
       {% import 'mywidget.html' as mywidget %}
    {% endif %}`

   Bzw. ab v3.3:

    `{% if asset_exists('mywidget.html' %}
       {% import '@widgets/mywidget.html' as mywidget %}
    {% endif %}` 

   Die Funktion sucht in ./widgets, ./dropins, ./dropins/widgets, ./dropins/shwidgets und ./pages/&lt;konfigurierte Seiten&gt;/widgets. Sinnvoll ist dies, wenn man Widgets   verwendet, die auch ohne die importierten Widgets auskommen (Beispiel: quad.html kann stateengine.html optional importieren).