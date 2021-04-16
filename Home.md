# Einführung

PSDaVinci ist ein [PowerShell-Modul](https://www.powershellgallery.com/packages/PsDaVInci) für die Orchestrierung von Datenimporten nach DAVINCI bzw. Datenexporten aus DAVINCI.

## Die PowerShell-Befehle

PsDaVinci stellt die folgenden PowerShell-Befehle bereit:

+ [[Initialize-DaVinciImport|Cmdlet-Initialize-DaVinciImport]]: Legt eine Konfigurationsdatei für den Import nach DAVINCI an. Diese Konfigurationsdatei musst Du anschließend editieren, um Deine Dateipfade, URLs, Authentifizierung etc. festzulegen.

+ [[Start-DaVinciImport|Cmdlet-Start-DaVinciImport]]: Startet einen gewünschten Import nach DAVINCI (z.B. von ECF-Dateien). Grundlage ist die zuvor erstellte Konfigurationsdatei.

+ [[Initialize-DaVinciExport|Cmdlet-Initialize-DaVinciExport]]: Legt eine Konfigurationsdatei für den Export aus DAVINCI an. Diese Konfigurationsdatei musst Du anschließend editieren, um Deine Dateipfade, URLs, Authentifizierung etc. festzulegen.

+ [[Start-DaVinciExport|Cmdlet-Start-DaVinciExport]]: Startet einen gewünschten Export aus DAVINCI (z.B. nach Sdui). Grundlage ist die zuvor erstellte Konfigurationsdatei.

Konfigurationsdateien sind JSON-Dateien, die in einem beliebigen Texteditor bearbeitet werden können. Die PowerShell-Befehle können beliebig automatisiert werden, z.B. im Rahmen der Windows-Aufgabenplanung.



