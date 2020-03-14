von @smai im [Forum](https://knx-user-forum.de/forum/supportforen/smartvisu/1148881-last-call-f%C3%BCr-flug-sv-2-9?p=1190663#post1190663) beschrieben:

1. Beim allerersten Aufruf wird in /pages/base/root.html auf Zeile 156 der Backend-Treiber als io initialisiert (also z.B. /driver/io_smarthome.py.js).

2. Beim erstmaligen Aufruf jeder Seite werden die JavaScript-Objekte der Widgets erzeugt. Für die aktuell integrierten Widgets sind dies jQuery Mobile Widgets, welche in /widgets/*.js definiert sind und durch jQuery Mobile automatisch initialisiert werden. Früher oder bei selbst eingebauten wurden in /widgets/widget.js bei onpagebeforeshow Events an die DOM-Objekte gebunden (mehr Details zum Unterschied unter Punkt 6).

3. Bei jedem Wechsel zwischen Seiten (also erstmalig oder späteres zurückkehren) wird io.run() aufgerufen (/pages/base/root.html Zeile 177).

4. In io.run() von /driver/io_smarthome.py.js Zeilen 78 - 84 geschehen zwei Aufrufe:
   *  widget.refresh() von /lib/base/base.js 1212 bis 1229, welches die Widgets auf der Seite mit bereits früher erhaltenen Werten aus dem Backend befüllt (wie das genau geschieht steht in Schritt 6).
   * io.monitor() von /driver/io_smarthome.py.js 238-269, welches in SmartHomeNG alle Items abonniert, welche auf der aktuellen Seite vorkommen (auch bereits vorhandene - dass diese nicht doppelt abonniert werden, muss das Backend sicherstellen). Die Plots werden hier separat behandelt, weil diese anders abonniert werden müssen.
5. SmartHomeNG sendet dann asynchron die abonnierten Daten, welche in io.socket.onmessage von /driver/io_smarthome.py.js 143-212 empfangen werden und an widget.update() in /lib/base/base.js 1150-1192 übergeben werden.
6. widget.update() unterscheidet zwischen den aktuellen Widgets (welche ich u.A. aus Performancegründen umgebaut hatte) und veralteten aus externen Quellen:
   * Für aktuelle Widgets wird die update-Methode des Basis-Widgets aufgerufen, welche in /base/base.js 1686-1692 implementiert ist. Diese ruft dann wiederum die Implementation _update() jedes einzelnen Widgets mit den für dieses Widget benötigten Item-Werten auf.
   * Ältere Widgets müssen für jedes Item einzeln im DOM gesucht werden und dann das per jQuery angebundene update-Event mit den benötigten Item-Werten aufgerufen werden.

Bei den Plots kommt noch etwas hinzu: Beim ersten Datenempfang wird bei diesen erst Highcharts initialisiert und mit den vollständig beladen. Bei späteren Updates kommen werden nur einzelne Datenpunkte angefügt. Für veraltete Widgets geschieht diese Unterscheidung in /lib/base/base.js 1164, für die aktuellen in /lib/base/base.js 1633-1636.