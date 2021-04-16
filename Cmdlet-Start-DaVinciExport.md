# Start-DaVinciExport

Exportiert Daten aus DAVINCI in eine externe Fachanwendung.

```
Start-DaVinciExport
    -Target <ImportTarget>
    -ConfigFile <String>
```

## Beschreibung

Das Cmdlet `Start-DaVinciExport` orchestriert den Export aus DAVINCI in die gewünschte Fachanwendung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Cmdlet `Initialize-DaVinciExport` kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Die folgenden Exportziele werden unterstützt:

+ Sdui
+ IServ
+ Reine ECF-Dateien

## Beispiele

### Beispiel 1

Publiziert die DAVINCI-Stundenplandaten in eine Sdui-Instanz. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
Start-DaVinciExport -Target sdui -ConfigFile c:\davinci\config.json
```

### Beispiel 2

Die Kurzform von Beispiel 1

```
Start-DaVinciExport sdui c:\davinci\config.json
```
	
## Parameter

+ ``-Target``
	
    Ein Wert aus dem Mengentyp `ExportTarget`. Mögliche Werte in dieser Liste sind: 
	
	+ `sdui`
	+ `iserv`
	+ `ecf`

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.
