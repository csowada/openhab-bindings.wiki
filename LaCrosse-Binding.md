# DRAFT
Diese Anleitung ist nur schnell getippert worden und ist noch nicht fertig!

## LaCrosse Binding
Ein Binding um günstige Temperatur Sensoren auszulesen. 

## openhab.cfg
openHAB Konfiguration anpassen und folgendes je nach Schnittstelle eintragen. Unter Windows so etwas wie ``COM2``.

    lacrosse:port=/dev/ttyUSB0

## ID's ermitteln
Die IDs der Sensoren werden auf der openHAB Console angezeigt und sollte wie folgt aussehen.

    Received sensor data from a NEW unknown sensor: 05

## Items anpassen

    lacrosse="id:46, type:temperature"

``id`` legt die aktuell bekannte ID fest``.

``type`` kann ``temperature``, ``humidity``, ``batteryNew``, ``batteryLow`` sein.

    Number Temperature_GF_Kitchen 	"Temperatur [%.1f °C]"					<temperature>		(Temperature, GF_Kitchen)	{ lacrosse="id:46, type:temperature"}
    Number Humidity_GF_Kitchen		"Rel. Luftfeuchte [%.1f %%]"			<humidity>		(Humidity, GF_Kitchen)		{ lacrosse="id:46, type:humidity"}
    Switch Battery_GF_Kitchen		"Küche Battrie Leer"					<battery>	(LowBat,Battery, GF_Kitchen){ lacrosse="id:46, type:batteryLow"}