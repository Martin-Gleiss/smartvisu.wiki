in Arbeit - Sammlung von Infos aus dem Pull request

Calendar List & Müll widget:
in der Datei "lang/de.ini"
kann unter "[calendar_event_format]"
für jedes Keyword/Event, Geburtstag, Rote -/Blaue Tonne, Weihnachtsbaum, Sperrmüll o.ä. ein Eintrag angelegt werden in dem auch die Farbe+Symbol definiert werden kann

Blaue Tonne[icon] = message_garbage
Blaue Tonne[color] = #0000FF

default_img_waste[icon] = message_achtung
default_img_waste[color] = "rgb(32, 178, 170)"

default_img_list[icon] = message_achtung
default_img_list[color] = "rgb(32, 178, 170)" 

Calender List:
hab den Issue #223 eingebaut. Jetzt kann ein default img definiert werden, falls keins in der lang/de.ini definiert.
Wurde kein default icon definiert, dann wird automatisch das alte trans.png genutzt.

Calender Waste:
Issue #219 ergänzt, und so eingebaut, dass die Bilder genauso wie oben genutzt werden können d.h. einheitliches Format für beide Widgets.
Sollte kein Keyword defniert sein, zeigt es hier auch das default img an. Hab noch die Bilderhöhe auf "em" Einheit angepasst, sodas andere Bilder nicht das Design sprengen.