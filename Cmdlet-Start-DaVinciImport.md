# Start-DaVinciImport

Importiert Daten aus einer externen Fachanwendung nach DAVINCI.

```
Start-DaVinciImport
    -Source <ImportSource>
    -ConfigFile <String>
```

## Beschreibung

Das Cmdlet `Start-DaVinciExport` orchestriert den Import aus einer gewünschte Fachanwendung nach DAVINCI. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Cmdlet `Initialize-DaVinciImport` kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. 

Die folgenden Importquellen werden unterstützt:

+ Reine ECF-Dateien

## Beispiele

### Beispiel 1

Import ECF-Dateien nach DAVINCI. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
Start-DaVinciImport -Source ecf -ConfigFile c:\davinci\config.json
```

### Beispiel 2

Die Kurzform von Beispiel 1

```
Start-DaVinciImport ecf c:\davinci\config.json
```
	
## Parameter

+ ``-Source``
	
    Ein Wert aus dem Mengentyp `ImportSource`. Mögliche Werte in dieser Liste sind: 
	
	+ `ecf`

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.
