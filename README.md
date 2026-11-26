# Miniwald Explorer
Digitale Erfassung von Biodiversitätsbeobachtungen in sieben Miniwäldern im indeland

## Über das Projekt

Miniwald Explorer ist ein Projekt der Entwicklungsgesellschaft indeland GmbH und Teil von "indelands Regionalem Nachhaltigkeitsmanagement" (inReNa 2030 II). Ziel ist es, die biologische Vielfalt in sieben Miniwäldern im indeland gemeinsam mit Kinder, Jugendlichen und weiteren Interessierten zu erforschen und langfristig zu dokumentieren.

Die Anwendung ermöglicht die digitale Erfassung von Beobachtungen zu Tieren, Pflanzen und Umweltbedingungen in den Miniwäldern. Damit verbindet Miniwald Explorer wissenschaftliches Monitoring mit Citizen Science, Umweltbildung und Naturerleben.

## Die sieben Miniwald-Standorte

Die Beobachtungen werden an folgenden Standorten gesammelt:
- Aldenhoven
- Eschweiler
- Inden
- Jülich
- Langerwehe
- Linnich
- Niederzier

## Funktionen

Die Webanwendung ermöglicht unter anderem:
- Biodiversitätsbeobachtungen: Digitale Erfassung von Pflanzen- und Tierarten sowie weiteren Naturbeobachtungen.
- Umweltmonitoring: Dokumentation von Umweltbedingungen und Standortfaktoren.
- Fotodokumentation: Ergänzung der Beobachtungen durch Fotos und Kommentare.
- Standortzuordnung: Verortung der Beobachtungen an den sieben Miniwald-Standorten.
- Datenverwaltung: Strukturierte Speicherung der erfassten Beobachtungen.
- Datenexport: Export der erhobenen Daten für die weitere wissenschaftliche Auswertung.

## Projektträger

Entwicklungsgesellschaft indeland GmbH

Das Projekt inReNa 2030 II wird im Rahmen des Förderprogramms KoMoNa durch das Bundesministerium für Umwelt, Klimaschutz, Naturschutz und nukleare Sicherheit (BMUKN) gefördert.

## Weitere Informationen
https://indeland.de/projekt/miniwald-explorer

## Systemanforderungen

- Installierte Shopware-Instanz der Version 6.7 mit aktivem Storefront-Verkaufskanal.
- PHP ab Version 8.3 gemäß den Systemanforderungen der eingesetzten Shopware-Version.
- Git und Lesezugriff auf dieses Repository.
- Node.js und npm in der Build-Umgebung für die Shopware-Administration und die Storefront.
- Für E-Mail-Benachrichtigungen ein funktionierender Mailversand in Shopware.

## Installation

1. Das Repository aus dem Shopware-Hauptverzeichnis in den Plugin-Ordner klonen.

   ```sh
   git clone https://github.com/indeland-GmbH/miniwald-explorer.git custom/plugins/MiniwaldExplorer
   ```

2. Das Plugin registrieren, installieren und aktivieren.

   ```sh
   bin/console plugin:refresh
   bin/console plugin:install --activate MiniwaldExplorer
   ```

3. Die Administration und die Storefront bauen und den Shopware-Cache leeren.

   ```sh
   bin/build-administration.sh
   bin/build-storefront.sh
   bin/console cache:clear
   ```

4. Die öffentliche Sammlung im Browser unter dem Pfad `/collection` der Storefront aufrufen.

## Optionale Konfiguration

- **E-Mail-Benachrichtigungen.** In der Pluginkonfiguration unter **Admin-E-Mail für neue Beobachtungen** die Empfängeradresse eintragen. Ein leeres Feld deaktiviert die Benachrichtigungen.
- **Eigene Artdaten.** Falls eigene Artdaten verwendet werden sollen, die Datei `src/Resources/data/species-data.csv` vor der ersten Plugininstallation im Pluginverzeichnis hinterlegen.
- **Kartenansicht.** Für die optionale Karte `maplibre-gl.js` und `maplibre-gl.css` aus MapLibre GL JS 5.23.0 im Plugin unter `src/Resources/public/assets/map/` ablegen. Anschließend im Shopware-Hauptverzeichnis `bin/console assets:install` ausführen und in der Pluginkonfiguration die URL zum MapLibre-Kartenstil eintragen. Die Lizenz- und Attributionshinweise von MapLibre beachten.

## Lizenz

Der Anwendungscode steht unter der MIT-Lizenz. Die Lizenzbedingungen stehen in der Datei `LICENSE`.
