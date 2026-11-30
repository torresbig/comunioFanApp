# Comunio Fan App

**Comunio Fan App** ist der datenorientierte Teil des Comunio-Projekts. Das Repository enthält die zentralen JSON- und Textdaten, die von der NAS-Anwendung regelmäßig aktualisiert und anschließend unter anderem von der Comunio Website verwendet werden.

## 🔗 Die drei Projektteile

| Repository | Aufgabe |
| --- | --- |
| [Comunio NAS App](https://github.com/torresbig/comunioNasApp) | Eigenständige Java-/Maven-Anwendung für Datenabfragen, Verarbeitung und Aktualisierung auf der NAS |
| **Comunio Fan App** (dieses Repository) | Zentrale Datenablage im Verzeichnis `data/` |
| [Comunio Website](https://github.com/torresbig/comunioWebsite) | Weboberfläche zur Darstellung und Auswertung der gespeicherten Daten |

### Datenfluss

```text
Comunio NAS App (Java / Maven)
          │
          │ aktualisiert regelmäßig
          ▼
Comunio Fan App Repository
          │
          └── data/
                │
                ▼
          Comunio Website
```

**Wichtig:** Die NAS-Anwendung liegt inzwischen in einem eigenen Repository. Das Verzeichnis `data/` bleibt bewusst hier an seinem bisherigen Ort. Die Website verwendet weiterhin die bestehenden Daten-URLs aus diesem Repository; an diesen Pfaden wurde nichts geändert.

## Funktionen der Datenbasis

Die Daten werden von der [Comunio NAS App](https://github.com/torresbig/comunioNasApp) gesammelt und aufbereitet. Dazu gehören unter anderem:

- Spieler- und Vereinsdaten
- Benutzer- und Community-Daten
- Marktwerte und Transfermarktinformationen
- Spieltagsinformationen und Punkte
- Verletzungen und Sperren
- News und voraussichtliche Aufstellungen
- Zuordnungen zu externen Datenquellen

Die tatsächliche Verfügbarkeit einzelner Daten hängt von den jeweiligen Quellen und dem letzten erfolgreichen Aktualisierungslauf ab.

## Datenquellen

Die NAS-Anwendung enthält Integrationen beziehungsweise Parser für mehrere Quellen, darunter:

- [Comunio](https://www.comunio.de/)
- [Comstats](https://stats.comunio.de/)
- [LigaInsider](https://www.ligainsider.de/)
- [ESPN](https://www.espn.com/)
- [FotMob](https://www.fotmob.com/)
- [Transfermarkt](https://www.transfermarkt.de/)
- fussballdaten.de

Nicht jede Quelle liefert zwangsläufig alle Datentypen. Aufbau und Verfügbarkeit externer Webseiten und Schnittstellen können sich ändern.

## Projektstruktur

```text
comunioFanApp/
├── data/
│   ├── EspnClubMapping.json
│   ├── LastUpdatesList.json
│   ├── MarketValueArchive.json
│   ├── MatchdayDataList.json
│   ├── TransfermarktListe.json
│   └── ...
├── README.md
└── AGENTS.md
```

Die Java-Anwendung befindet sich nicht mehr in diesem Repository. Sie wird separat unter [torresbig/comunioNasApp](https://github.com/torresbig/comunioNasApp) entwickelt und gebaut.

## NAS-Anwendung bauen

Das Java-Projekt liegt im Repository [comunioNasApp](https://github.com/torresbig/comunioNasApp). Dort befindet sich auch die Maven-Konfiguration.

Der Build erfolgt im Stammverzeichnis dieses Repositories mit:

```bash
mvn clean package
```

Das ausführbare JAR inklusive Abhängigkeiten wird unter `target/comunioNas.jar` erzeugt.

## Datenablage

Das Verzeichnis `data/` enthält JSON- und Textdateien, beispielsweise:

- `EspnClubMapping.json` – Zuordnung von ESPN-Vereinen zu Comunio-Vereinen
- `LastUpdatesList.json` – Zeitpunkte beziehungsweise Kennzeichen letzter Aktualisierungen
- `MatchdayDataList.json` – gespeicherte Spieltagsinformationen
- `TransfermarktListe.json` – gespeicherte Transfermarkt-/Marktdaten
- weitere Dateien mit Spieler-, Vereins-, Benutzer- und Zuordnungsdaten

Eine detailliertere Übersicht befindet sich in [data/DATENSTRUKTUR.md](data/DATENSTRUKTUR.md), sofern diese Datei im aktuellen Datenbestand vorhanden ist.

Ein Teil der Daten ist communitybezogen. Prüfe deshalb vor einer öffentlichen Veröffentlichung, ob enthaltene Benutzerkennungen, Aufstellungen oder andere personenbezogene beziehungsweise zugangssensitive Informationen entfernt werden sollten.

## Wichtige Hinweise

- Das Projekt ist ein privates Fan- und Analyseprojekt und steht in keiner offiziellen Verbindung zu Comunio.
- Die Website liest die Daten weiterhin aus dem Verzeichnis `data/` dieses Repositories.
- Die NAS-Anwendung läuft automatisiert auf der NAS und aktualisiert die Daten regelmäßig.
- Zugangsdaten, API-Tokens und andere Geheimnisse gehören nicht in die Versionsverwaltung.
- Die Berechnungen und Auswertungen basieren auf den jeweiligen Comunio-Regeln und können bei abweichenden Community-Einstellungen andere Ergebnisse liefern.

## Hinweise zu Datenquellen und Nutzungsrechten

Dieses Projekt ist ein unabhängiges Community-/Privatprojekt. Es ist nicht als offizielles Produkt von Comunio, ESPN, LigaInsider, FotMob oder Transfermarkt ausgewiesen.

Bitte beachte die Nutzungsbedingungen, Urheberrechte, API-Vorgaben und gegebenenfalls geltende Einschränkungen der jeweiligen Anbieter. Die Nutzung und Weiterveröffentlichung abgerufener Daten liegt in der Verantwortung des Betreibers.

## Lizenz

Eine Lizenz ist in den Projektdateien nicht eindeutig ersichtlich. Bis eine Lizenzdatei ergänzt wurde, sollte nicht davon ausgegangen werden, dass der Code oder die Daten frei kopiert, verändert oder weiterveröffentlicht werden dürfen.
