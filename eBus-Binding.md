## Einleitung
Das eBus Binding kann durch einen eBus-Adapter Daten aus einer Heizungsanlage lesen und schreiben. Die Hersteller Wolf, Kromschröder, Vaillant usw. verwenden eBus als Kommunikationsprotokoll zwischen den Komponenten der Heizung.

## Vorraussetung
- openHAB 1.5 (Ältere Versionen sollten aber laufen)
- Oracle Java 1.7 oder höher (JavaScript Engine wird verwendet! [Link](http://www.oracle.com/technetwork/articles/java/jf14-nashorn-2126515.html))
- eBus Adapter ([Beispiele](http://ebus.webhop.org/twiki/bin/view.pl/EBus/EBusKonverter) - Seite langsam!)

## Binding Konfiguration in openhab.cfg
Das Binding wird in der globalen ``${openhab_home}/configurations/openhab.cfg`` Konfiguration eingerichtet. Hier können Sie alle möglichen Einstellungen sehen.
```
# Serial port of eBus interface
# Valid values are e.g. COM1 for Windows and /dev/ttyS0 or /dev/ttyUSB0 for Linux
ebus:serialPort=COM2

# TCP Hostname and Port
# Warning: Only use ebus.hostname or ebus.serialPort
#ebus:hostname=myhostname
#ebus:port=22

# Custom parser configuration file
# This example tries to load a configuration ${openhab_home}/configurations/ebus-config.json
#ebus:parserUrl=platform:/base/../configurations/ebus-config.json
```

## Items Konfigurieren
Das eBus Protokoll wird direkt durch das Binding ausgelesen und ausgewertet, so das die gelesenen Werte direkt per ID zur Verfügung stehen. Die IDs können Sie immer aktuell in der Datei [ebus-configuration.json](https://github.com/csowada/openhab-bindings/blob/master/org.openhab.binding.ebus/src/META-INF/ebus-configuration.json) finden.

### Werte per ID lesen
```
ebus="id:temp_ww"
```
Hier ein Auszug der wichtigsten IDs.
ID               | Beschreibung
---              | --- 
temp_outdoor     | Temperatur - Aussen
temp_boiler      | Temperatur - Speicher
temp_return      | Temperatur - Rücklauf
temp_vessel      | Temperatur - Kessel
solar_current    | Ertrag- Solar aktuell
temp_collector   | Temperatur - Kollektor (Solar)
temp_reservoir_1 | Temperatur - Speicher1(Solar)
system_pressure  | Anlagendruck
no_of_firing     | Anzahl der Zündungen

### Werte RAW lesen
Aktuell noch nicht implementiert!
```
ebus="filter: XX XX 50 05 XX, type:data2c, pos:6, bit:0"
```

### Schreiben RAW

```
ebus="data:50 05 CC FA"
```