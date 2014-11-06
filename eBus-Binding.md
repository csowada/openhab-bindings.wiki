## Einleitung
Das eBus Binding kann durch einen eBus-Adapter Daten aus einer Heizungsanlage lesen und schreiben. Die Hersteller Wolf, Kromschröder, Vaillant usw. verwenden eBus als Kommunikationsprotokoll zwischen den Komponenten der Heizung.

## Vorraussetzung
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
#ebus:port=5000

# Custom parser configuration file
# This example tries to load a configuration ${openhab_home}/configurations/ebus-config.json
#ebus:parserUrl=platform:/base/../configurations/ebus-config.json

# Load different parser, currently supported
# >> common - All telegrams defined by eBus interest group
# >> wolf - All telegrams specified by Wolf/Kromschröder
# >> vaillant - All telegrams specified by Vaillant
# >> testing -  All unknown or test telegrams
# >> custom - Use configuration defined by ebus:parserUrl
# default uses common and all vendor specified telegrams
#ebus:parser=common,wolf,testing,custom

# Set the sender id of this binding, default is "FF"
#ebus:senderId=FF

```

## Items konfigurieren
Das eBus Protokoll wird direkt durch das Binding ausgelesen und ausgewertet, so das die gelesenen Werte direkt per ID zur Verfügung stehen. Die IDs und Klassem können Sie immer aktuell in den [Dateien](https://github.com/csowada/openhab-bindings/tree/master/org.openhab.binding.ebus/src/META-INF) finden.

### Werte per ID lesen
```
ebus="id:temp_ww, class:common"
```
Der Paramter "class" wir verwendet um mehrfach vorhandene Werte auf dem eBus zu unterscheiden. Auch können so verschiedene Hersteller unterschieden werden. Zusammen mit der ID sollen die Werte eindeutig abgefragt werden können. Hier ein Auszug der wichtigsten IDs.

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

### Werte lesen (direkt, ohne Parser)
_Aktuell noch nicht implementiert!_
```
ebus="filter: XX XX 50 05 XX, type:data2c, pos:6, bit:0"
```

### Werte schreiben (RAW)
Das letzte Byte wird durch den CRC Wert ersetzt, wenn es sich nicht um ``0xFF`` SYN Byte handelt. Daher kann das letzte Byte in diesem Fall jeder beliebige Wert sein.
```
ebus="data:30 08 50 22 03 CC 0E 00 8D"
```

#### Werte nach Status schreiben
Schreibt ein Telegramm nach Status des Items, daher kann für ein Schalter ein Telegramm für ``OFF`` und ein Telegramm für ``ON`` usw. festgelegt werden. Das letzte Byte wird durch den CRC Wert ersetzt, wenn es sich nicht um ``0xFF`` SYN Byte handelt. Daher kann das letzte Byte in diesem Fall jeder beliebige Wert sein.
```
ebus="data-ON:30 08 50 22 03 CC 0E 00 8D, data-OFF:30 08 50 22 03 CC 0E 01 8E"
```

#### Werte schreiben -ALT- (Polling)
Schreibt das Telegramm alle nn Sekunden auf den eBus. Der optionale ``id`` Parameter kann gesetzt werden um gleichzeitig auf das Telegramm mit Wert zu warten. Das letzte Byte wird durch den CRC Wert ersetzt, wenn es sich nicht um ``0xFF`` SYN Byte handelt. Daher kann das letzte Byte in diesem Fall jeder beliebige Wert sein. 

```
ebus="id:temp_vessel, class:heating_kw, data:30 08 50 22 03 CC 0E 00 8D, refresh:60"
```

#### Werte schreiben -NEU- (Polling)
--- Beschreibung folgt ---
```
ebus="id:temp_vessel, class:heating_kw, cmd:temp_vessel, dst:F1, src:FF, refresh:60"
ebus="id:temp_vessel, class:heating_kw, cmd:temp_vessel, dst:F1, refresh:60"
```


### Beispiele
Hier ein Beispiel um wichtige Heizungsdaten anzuzeigen.
```
Group HeatingUnit	(All)
Group Solar_Chart													(HeatingUnit)

Number Temperature_Warm_Wather		"Warmwasser [%.1f °C]"	<temperature> 		(HeatingUnit) 	{ ebus="id:id:ww_temp, data:FF 08 50 22 03 CC 0E 00 00, refresh:60"}
Number Temperature_T_Warm_Wather	"Warmwasser (Soll)[%.1f °C]"	<temperature> 		(HeatingUnit) 	{ ebus="id:soll_ww"}
Number Temperature_Heat_Vessel		"Kesseltemperatur [%.1f °C]"	<temperature> 		(HeatingUnit) 	{ ebus="id:temp_vessel"}
Number Temperature_Heat_Return		"Hz. Rücklauf [%.1f °C]"	<temperature> 	(HeatingUnit) 	{ ebus="id:temp_return"}

Number Temperature_Heat_Exhaust		"Abgastempertatur [%.1f °C]"	<temperature> 		(HeatingUnit) 	{ ebus="id:id:temp_exhaust, data:FF 08 50 22 03 CC 1D 27 00, refresh:60"}
Number Pressure_Heating_System		"Anlagendruck [%.2f bar]"	<temperature> 		(HeatingUnit) 	{ ebus="id:system_pressure, data:FF 08 50 22 03 CC 1A 27 00, refresh:60"}
Number Temperature_Outdoor			"Aussentemp. [%.1f °C]"	<temperature> 		(HeatingUnit) 	{ ebus="id:temp_outside"}

Switch Status_Heating_Alarm			"Alarm"	<siren> 		(HeatingUnit) 	{ ebus="id:state_alarm"}
Switch Status_Heating_Fire			"Hz. Flamme"	<fire> 		(HeatingUnit) 	{ ebus="id:state_flame"}
Number Status_Heating				"Hz. Status [%s]"	<settings>	(HeatingUnit) 	{ ebus="id:status_auto_stroker"}

Switch Solar_Pump					"Solar Pumpe"	<switch> 		(HeatingUnit,Solar_Chart) 	{ ebus="id:solar_pump"}
Number Temperature_Solar_Collector	"Sol. Kollektor Temp. [%.1f °C]"	<temperature> 		(HeatingUnit,Solar_Chart) 	{ ebus="id:temp_collector"}
Number Temperature_Solar_Return		"Sol. Rücklauf Temp. [%.1f °C]"	<temperature> 		(HeatingUnit,Solar_Chart) 	{ ebus="id:e1"}
Number Temperature_Solar_Reservoir	"Sol. Speicher Temp. [%.1f °C]"	<temperature> 		(HeatingUnit,Solar_Chart) 	{ ebus="id:temp_reservoir_1"}

Number Yield_Solar_Yield_Sum		"Sol. Gesamtertrag [%.1f kW/h]"	<chart> 		(HeatingUnit) 	{ ebus="id:yield_sum"}
Number Yield_Solar_Yield_Day		"Sol. Tagesertrag [%.2f kW/h]"	<chart> 		(HeatingUnit) 	{ ebus="id:yield_day"}
Number Yield_Solar_Current			"Aktueller Ertrag[%.2f kW]"	<chart> 		(HeatingUnit,Solar_Chart) 	{ ebus="id:solar_current"}

Switch Send_Command					"Befehl senden"	<wind> 		(HeatingUnit,Solar_Chart) 	{ ebus="data:30 08 50 22 03 CC 0E 00 8D"}

Switch Send_Command_ByState			"Befehl Status senden"	<wind> 		(HeatingUnit,Solar_Chart) 	{ ebus="data-ON:30 08 50 22 03 CC 0E 00 8D, data-OFF:30 08 50 22 03 CC 0E 01 8E"}
```
## Logging
Da es bei dem eBus Binding noch viel zu erforschen gibt, wurde eine mehrstufiges Logging implementiert um die Menge an Daten auswerten zu können. Hierzu gibt es speziell beim Parser mehrere Logger.
```
org.openhab.binding.ebus.parser.EBusTelegramParser 

org.openhab.binding.ebus.parser.Analyses
INFO  - Gibt empfangene/gültige Telegramme als Hex-String aus
DEBUG - Zeigt alle Konfigurationseintrage mit dem Kommentar an
TRACE - Zeigt jeden einzelne ID mit Wert an

org.openhab.binding.ebus.parser.BruteForce
TRACE  - Schaltet die Brutforce Ausgabe für unbekannte Telegramme ein
```

## Parser anpassen
Der Parser kann durch das setzen der Konfiguration ``ebus:parserUrl`` in der ``openhab.cfg`` Datei eine andere Parser-Konfiguration verwenden. Dies ist geeignet um unbekannte Telegramme des eBus Protokolls zu implementieren. Der Aufbau der Datei kann in der Datei [ebus-configuration.json](https://github.com/csowada/openhab-bindings/blob/master/org.openhab.binding.ebus/src/META-INF/ebus-configuration.json) nachgesehen werden. Eine Beschreibung des Formats finden Sie unter [[eBus Parser Konfiguration| eBus-Parser-Config]].

Resultate nehme ich gerne direkt in das Binding auf.