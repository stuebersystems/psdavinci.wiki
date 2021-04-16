# Initialize-DaVinciExport

Generiert eine neue JSON-Konfigurationsdatei als Vorlage für einen Export aus DAVINCI.

```
Initialize-DaVinciExport
    -Target <ImportTarget>
    -ConfigFile <String>
```

## Beschreibung

Das Cmdlet `Initialize-DaVinciExport` erstellt eine JSON-Datei, die eine Konfigurationsvorlage für den Export von Daten aus DAVINCI in eine Fachanwendung bzw. ein Zielformat enthält. Diese JSON-Datei kann anschließend in einem beliebigen Texteditor bearbeitet werden, um Pfade, Urls und andere Parameter an die eigenen Bedürfnisse anzupassen. 

Die folgenden Exportziele werden unterstützt:

+ Sdui
+ IServ
+ Reine ECF-Dateien
Eine solche JSON-Konfigurationsdatei ist Voraussetzung für das Cmdlet `Start-DaVinciExport`.

## Beispiele

### Beispiel 1

Erstellt eine neue Konfigurationsvorlage für einen Datenabgleich mit Sdui im JSON-Format.

```
Initialize-DaVinciExport -Target sdui -ConfigFile c:\davinci\config.json
```

### Beispiel 2

Die Kurzform von Beispiel 1

```
Initialize-DaVinciExport sdui c:\davinci\config.json
```
	
## Parameter

+ ``-Target``
	
    Ein Wert aus dem Mengentyp `ExportTarget`. Mögliche Werte in dieser Liste sind: 
	
	+ `sdui`
	+ `iserv`
	+ `ecf`

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.