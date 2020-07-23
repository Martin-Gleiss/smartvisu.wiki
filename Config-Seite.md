In den Köpfen der einzelnen Services und io-Treiber befinden sich Metadaten für die benötigten Einstellungsfelder in der Konfiguration. Dort werden auch die Defaultwerte definiert. 

Das Select-widget in widgets/forms.html liest die Verzeichnisse lib/service und lib/driver, legt für jede dort vorhandene php- bzw. io.*.*-Datei einen Eintrag an und lädt die Metadaten über die Funktion „configmeta“ in der functions_twig.php. Aus Über den Metadaten steuert und befüllt das select-Widget Die zugehörigen input-Felder und flip switches. 

Weitere defaults werden mit dem twig-Befehl ‘‘‘{% values = read_config(source) %} ‘‘‘ aus der default.ini und der config. ini geladen. Dies geschieht über die Funktion twig_read_config in functions_twig.php. Es gibt drei Parametersätze „global“, „pages“ und „device“, repräsentiert durch den Parameter „source“. 

Die globalen Einstellungen werden in der config.ini im SV-Ordner gespeichert. Die seitenspezifischen Einstellungen  landen in einer config.ini im jeweiligen Verzeichnis der Seiten und die gerätespezifischen Einstellungen in einem Cookie auf dem jeweiligen Gerät. 

Die Flip switches bringen noch eine Besonderheit mit: man kann ihnen html- oder js-Code mitgeben, der von der twig-Engine der jeweiligen Funktion zugeordnet und später ausgeführt wird. 
