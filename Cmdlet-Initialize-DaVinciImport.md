# Initialize-DaVinciImport

Generiert eine neue JSON-Konfigurationsdatei als Vorlage für einen Import nach DAVINCI.

```
Initialize-DaVinciImport
    -Source <ImportSource>
    -ConfigFile <String>
```

## Beschreibung

Das Cmdlet `Initialize-DaVinciImport` erstellt eine JSON-Datei, die eine Konfigurationsvorlage für den Import von Daten aus einer Fachanwendung bzw. einem Quellformat nach DAVINCI enthält. Diese JSON-Datei kann anschließend in einem beliebigen Texteditor bearbeitet werden, um Pfade, Urls und andere Parameter an die eigenen Bedürfnisse anzupassen. 

Die folgenden Importquellen werden unterstützt:

+ Reine ECF-Dateien

Eine solche JSON-Konfigurationsdatei ist Voraussetzung für das Cmdlet `Start-DaVinciImport`.

## Beispiele

### Beispiel 1

Erstellt eine neue Konfigurationsvorlage für einen Export ins ECF-Format im JSON-Format.

```
Initialize-DaVinciImport -Source ecf -ConfigFile c:\davinci\config.json
```

### Beispiel 2

Die Kurzform von Beispiel 1

```
Initialize-DaVinciImport ecf c:\davinci\config.json
```
	
## Parameter

+ ``-Source``
	
    Ein Wert aus dem Mengentyp `ImportSource`. Mögliche Werte in dieser Liste sind: 
	
	+ `ecf`

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.