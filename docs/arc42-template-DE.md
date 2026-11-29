---
date: Oktober 2026
title: "Lasertracker-NC-Messsystem"
---

# Lasertracker-NC-Messsystem

**Über arc42**

arc42, das Template zur Dokumentation von Software- und
Systemarchitekturen.

Template Version 9.2-DE. (basiert auf der AsciiDoc Version), Oktober
2026

Created, maintained and © by Dr. Peter Hruschka, Dr. Gernot Starke and
contributors. Siehe <https://arc42.org>.

# Einführung und Ziele {#section-introduction-and-goals}

## Aufgabenstellung {#_aufgabenstellung}

Das System verbindet einen Lasertracker mit einer Siemens-NC-Steuerung, koordiniert manuelle und programmgestützte Messungen und stellt Status, Messdaten, Protokolle, Konfigurationen und Exporte über eine Weboberfläche bereit. Bei NC-gesteuerten Abläufen werden Anforderungen aus dem NC-Programm über einen Handshake in Trackermessungen umgesetzt.

Zusätzlich können OPC-UA-Knoten der NC read-only durchsucht und als optionale Messwerte konfiguriert werden. Die Messwerte erscheinen je nach Konfiguration in den Messdetails und/oder in den Exportdateien.

Der konkrete fachliche Auftraggeber und verbindliche Abnahmekriterien sind im Architekturdiagramm nicht angegeben.

## Qualitätsziele {#_qualitätsziele}

Die folgenden Ziele sind aus den dargestellten Architekturmechanismen abgeleitet; messbare Zielwerte sind nicht dokumentiert.

1. **Korrekte Messabläufe:** Geräteverbindungen, Bereitschaft, NC-Handshake und Messungen werden koordiniert; unerwartete parallele Befehle werden zurückgewiesen.
2. **Nachvollziehbarkeit:** Programm-, Geräte- und Messereignisse werden protokolliert; Messungen enthalten Zeitstempel und Kontextdaten.
3. **Konfigurationssicherheit:** Konfigurationen werden validiert; konkurrierende Änderungen werden über Versionsprüfung erkannt.
4. **Begrenzter Gerätezugriff:** Der OPC-UA-Browser liest nur freigegebene Metadaten und Werte und führt weder Schreibzugriffe noch Servermethoden aus.
5. **Austauschbarkeit und Testbarkeit:** Adapter und Gerätefabriken kapseln die Hardwarebibliotheken und können durch Test-Doubles ersetzt werden.

## Stakeholder {#_stakeholder}

| Rolle | Kontakt | Erwartungshaltung |
|---|---|---|
| Bedienpersonal | Im Diagramm nicht benannt | Geräte verbinden, Messungen und Programme starten/stoppen, Status und Messwerte prüfen |
| Instandhaltung / Messtechnik | Im Diagramm nicht benannt | Tracker- und NC-Verbindung konfigurieren, Messwerte exportieren, Fehler nachvollziehen |
| Systemadministration / Integration | Im Diagramm nicht benannt | Anwendung mit Hardware, Bibliotheken und vorhandenen Startumgebungen betreiben |
| Entwicklung / Architektur | Im Diagramm nicht benannt | Komponenten und Geräteadapter warten und erweitern |

# Randbedingungen {#section-architecture-constraints}

- Die Oberfläche ist als Angular-Anwendung dargestellt und läuft laut Diagramm auf Port 4200.
- Das Backend ist eine Python-Anwendung mit FastAPI/ASGI und Uvicorn auf Port 8000.
- Der Lasertracker wird über das Leica LMF SDK für .NET angebunden; das SDK wird im Backend-Prozess über pythonnet/CoreCLR geladen.
- Die NC-Kommunikation erfolgt über OPC UA mit dem Python-Paket `opcua-manager` und dessen `OpcUaClient`.
- Gerätezugriff setzt erreichbare reale Hardware sowie gültige Konfigurationen und Berechtigungen voraus.
- Die API akzeptiert laut Diagramm lokale Hosts (`localhost` und `127.0.0.1`), prüft bei schreibenden Requests Origin/Fetch-Site und besitzt keine Benutzeranmeldung.
- Die Datenbank-Persistenz ist als geplant markiert und wird im dargestellten API-Ablauf nicht instanziiert. Jobs und Ereignisse liegen dort nur in RAM-Strukturen; Einstellungen sind Platzhalter.
- Details zu Betriebssystemversionen, Netzwerktopologie, Verfügbarkeit, Backup und konkreten Sicherheitsvorgaben sind nicht festgelegt.

# Kontextabgrenzung {#section-context-and-scope}

## Fachlicher Kontext {#_fachlicher_kontext}

| Externer Akteur / System | Austausch mit dem System |
|---|---|
| Bedienpersonal | Bedient Messabläufe, Verbindungen und Konfiguration über die Web-GUI. |
| Siemens-NC | Liefert über OPC UA Status, Achs-/TCP-Werte und Messanforderungen; erhält Handshake-Quittierungen. |
| Lasertracker | Wird positioniert und ausgelöst; liefert Status, Temperatur und Messpunkte. |
| Dateisystem | Nimmt Konfigurationsdateien sowie exportierte Messdateien auf. |

Der fachliche Kern ist die Erfassung eines Messpunkts im Zusammenspiel von NC-Programm und Lasertracker. Zusatzwerte aus konfigurierten OPC-UA-Knoten können einer NC-Messanforderung zugeordnet werden. Die Diagramme benennen keine weiteren fachlichen Umsysteme.

## Technischer Kontext {#_technischer_kontext}

| Technischer Nachbar | Schnittstelle / Protokoll |
|---|---|
| Angular-GUI | HTTP/JSON zur Python-API; GUI-Port 4200 |
| Python-API | FastAPI/ASGI, Uvicorn; Port 8000; REST-Endpunkte unter `/api` |
| Siemens-NC / OPC-UA-Server | OPC UA über `OpcUaManagerAdapter` und `OpcUaClient` |
| Lasertracker | Leica LMF SDK (.NET), eingebunden über pythonnet/CoreCLR |
| Konfigurations- und Ausgabedateien | JSON-Konfigurationen sowie CSV, XLSX, Parquet und JSON für Exporte |

Die API umfasst unter anderem Status/Übersicht, Tracker- und NC-Verbindungen, Messungen, Programmsteuerung, Dateien, Konfigurationen sowie OPC-UA-Browse und Metadatenabfrage. Schreibende Requests werden auf lokale Herkunft geprüft. Es gibt keine Benutzeranmeldung.

| Fachliche Funktion | Technische Realisierung |
|---|---|
| Messung anzeigen und steuern | Angular-GUI → HTTP/JSON → FastAPI → `TrackerSession` |
| NC-Anforderung in Trackermessung umsetzen | OPC-UA-Subscription → Handshake-Controller → EventBus → `TrackerSession` / `MeasurementManager` → Trackeradapter |
| NC-Zusatzwerte erfassen | OPC-UA-Browse/Read über vorhandene NC-Verbindung; Konfiguration in `config/opc_nodes.json` |
| Messdaten bereitstellen | `MeasurementManager` / `ExportService` → `output_data`; Details über Overview-API |

# Lösungsstrategie {#section-solution-strategy}

- Trennung in GUI-, API-, Workflow- und Gerätezugriffsschicht; die Abhängigkeiten sind im Ist-Zustand nicht strikt linear, da die API auch direkt Geräteadapter verwendet.
- `TrackerSession` bündelt den gemeinsamen Zustand und serialisiert Gerätebefehle über genau einen Worker. Ein laufender API-Befehl führt bei konkurrierendem Befehl zu HTTP 409.
- Der Workflow kommuniziert ereignisorientiert über einen `EventBus`; der NC-Handshake wird im API-Betrieb durch einen Worker-Dispatch ergänzt, damit Callback-Threads keine Messabläufe direkt ausführen.
- Gerätezugriff ist hinter Adaptern gekapselt. Externe SDKs/Pakete werden im Backend-Prozess verwendet, nicht als separate Server.
- Konfigurationen werden zentral geladen und validiert. Der OPC-UA-Browser verändert zunächst nur einen GUI-Entwurf; Speichern erfolgt explizit und bei getrennten Geräten.
- Messungen werden in konfigurierbare Formate exportiert. Eine dauerhafte Datenbankablage ist nicht Teil des dargestellten Ist-Ablaufs.

# Bausteinsicht {#section-building-block-view}

## Whitebox Gesamtsystem {#_whitebox_gesamtsystem}

**Architekturübersicht:** siehe `architecture.drawio`, Seite „Page-1“.

Das Übersichtsdiagramm ist `architecture.drawio` (Seite „Page-1“); die zweite Seite dokumentiert OPC-UA-Browser und Custom Nodes im Detail.

Begründung

:   Die Anwendung ist in eine Angular-Oberfläche, eine Python-Web-API, eine Workflow Engine und einen Device Layer gegliedert. Eine `TrackerSession` bildet im API-Betrieb die zentrale Zustands- und Befehlsgrenze.

Enthaltene Bausteine

:   GUI Layer, API Layer (`web_api_layer`), Workflow Engine Layer und Device Layer. Ergänzend gibt es externe Bibliotheken für Leica LMF (.NET) und OPC UA. Jobs, Ereignisse und Einstellungen besitzen zwar einen Persistence-Service, dieser wird im dargestellten API-Ablauf nicht instanziiert.

Wichtige Schnittstellen

:   HTTP/JSON-Endpunkte unter `/api`; `TrackerSession`-Befehle; Ereignisse und Payloads des `EventBus`; `LaserTrackerAdapter` und `NCCommunicationsAdapter`; OPC-UA-Client; Datei- und Exportformate CSV, Excel, Parquet und JSON.

### GUI Layer {#_gui_layer}

Angular-Oberfläche für Messübersicht, Konfiguration, Daten/Dateien, Graphen, Verbindungsaufbau und Diagnose/Logging.

Die `TrackerApiService`- und `ConfigurationApiService`-Dienste kapseln HTTP-Aufrufe und API-Datenverträge. Der OPC-UA-Browser bietet eine read-only Baumansicht mit Metadaten; die Auswahl bleibt zunächst ein lokaler Konfigurationsentwurf.

Wichtige Komponenten sind `MeasurementOverviewComponent`, `ConfigurationsComponent`, `DataComponent` und `GraphComponent`. Ungespeicherte Konfigurationsänderungen werden beim Navigieren geschützt.

Der Browser begrenzt die geladene Tiefe auf 24 Ebenen und ungefähr 2.000 Knoten. Browse-/Inspect-Aufrufe haben in der GUI ein Timeout von 10 Sekunden.

### API Layer / `web_api_layer` {#_api_layer}

FastAPI-Anwendung mit ASGI-Einstiegspunkt `web_api.py` und Factory `create_app()`. Sie stellt REST-Endpunkte bereit, validiert Requests über Pydantic-Modelle und übersetzt erwartete Session-/Konfigurationsfehler in JSON-Fehlerantworten.

Die `TrackerSession` verwaltet Geräte, Messungen und Programmzustand. `OverviewLogHandler` hält höchstens 300 INFO+-Logeinträge im RAM und maskiert erkannte Geheimnisse. Gerätefabriken erzeugen die konkreten Adapter erst bei Bedarf.

### Workflow Engine Layer {#_workflow_engine_layer}

Enthält `MeasurementManager`, `JobManager`, `EventBus`, `NCHandshakeController`, `LoggerService`, `CoordinateTransformationService`, `ExportService` und `PersistenceService`. Im API-Ablauf werden Messmanager, EventBus und Handshake-Controller verwendet. Job-/Logger-/Persistence-Bausteine sind laut Diagramm vorhanden, aber dort nicht instanziiert.

`MeasurementManager` koordiniert Positionierung, Messung und Pufferung. Der Handshake verarbeitet NC-Anforderungen und quittiert Messungen. `ExportService` schreibt CSV, Excel, Parquet oder JSON.

### Device Layer {#_device_layer}

`LaserTrackerAdapter` stellt die gemeinsame Trackerschnittstelle dar; `LeicaSDKWrapper` bindet das Leica LMF SDK an. `NCCommunicationsAdapter` vereinheitlicht OPC-UA-Zugriffe; `OpcUaManagerAdapter` übersetzt diese in `opcua-manager`-Operationen. Modelle beschreiben unter anderem Messpunkte, Achswerte und Messanforderungen.

`ConfigurationService` lädt Tracker-, OPC-UA-, Mess-, Export- und Transformationskonfigurationen. `ConfigurationEditor` validiert, liest und speichert Konfigurationsdokumente.

### Schnittstellen und Datenverträge {#_schnittstellen_und_datenvertraege}

- **HTTP API:** unter anderem `GET /api/status`, `GET /api/overview`, Tracker-/NC-Verbindungen, `GET/POST/DELETE /api/measurements`, Programmstart/-stopp, Dateioperationen und Konfigurationszugriff.
- **OPC-UA-Browser:** `POST /api/nc/browse` und `POST /api/nc/node`; nur bei verbundener NC, manuellem Programmzustand und freiem Befehls-Worker. Kein Schreiben von Node-Werten und keine Servermethoden.
- **Messdaten:** `TrackerStatus`, `MeasurementResult`, `LogEntry`, `ProgramRequest` und Konfigurations-Requests als API-Verträge.
- **Custom Nodes:** bis zu 64 Einträge in `config/opc_nodes.json`; Namen sind eindeutig ohne Beachtung der Groß-/Kleinschreibung. Messwerte erscheinen unter `custom_<name>` in Details und je nach Exportfreigabe als Spalten.
- **Konfiguration:** Konfigurationsdateien werden strikt validiert; unbekannte Felder sind verboten. Versionshash (SHA-256) und atomarer Dateiersatz erkennen bzw. vermeiden konkurrierende/partielle Schreibvorgänge.

## Ebene 2 {#_ebene_2}

### Whitebox API und Sitzungssteuerung {#_whitebox_api_und_sitzungssteuerung}

`app_factory.py` nimmt HTTP-Aufrufe an und delegiert Befehle über `TrackerSession.run()`. Ein ThreadPoolExecutor mit genau einem Worker und ein Command-Lock verhindern parallele Gerätebefehle; ein State-Lock schützt gemeinsame Zustandsdaten. Die `TrackerSession` erzeugt Adapter, startet manuelle/programmgestützte Messungen, verwaltet Dateien und schließt Verbindungen.

### Whitebox NC-Handshake und Messung {#_whitebox_nc_handshake_und_messung}

Der `WorkerHandshakeController` leitet NC-Callbacks an den gemeinsamen Worker weiter. Der Handshake veröffentlicht `MEASUREMENT_REQUESTED`; die Session führt `_measure_nc()` aus und delegiert die Erfassung an den `MeasurementManager`. Zusatzwerte werden pro NC-Anforderung vor der Trackermessung gelesen, nicht kontinuierlich abonniert. Optionale Zusatzwertfehler brechen die Pflichtmessung nicht ab.

### Whitebox OPC-UA-Browser und Custom Nodes {#_whitebox_opcua_browser_und_custom_nodes}

Der Browser nutzt die bestehende NC-Verbindung. Browse-Ergebnisse werden seitenweise über Continuation Points geladen; ausgewählte Nodes werden erst nach explizitem Speichern Bestandteil der Konfiguration. Gespeicherte Custom Nodes werden beim Aufbau des Messprogramms geladen und im Handshake verarbeitet.

## Ebene 3 {#_ebene_3}

### Whitebox Geräteadapter {#_whitebox_geraeteadapter}

Der Trackeradapter delegiert über `LeicaSDKWrapper` an das Leica SDK. Der OPC-UA-Adapter delegiert an `OpcUaClient`; Browse liefert Metadaten wie DisplayName, BrowseName, NodeClass, Datentyp und ValueRank. Übernehmbar sind nur geeignete skalare, lesbare Variablen.

### Whitebox Konfiguration und Export {#_whitebox_konfiguration_und_export}

Der `ConfigurationService` lädt JSON-Dateien; der `ConfigurationEditor` validiert und speichert Änderungen. Der `ExportService` erzeugt konfigurierte Messdateien. Der OPC-UA-Browser schreibt keine Konfiguration beim Browsen und liest im Browser nicht das Value-Attribut.


# Laufzeitsicht {#section-runtime-view}

## Manuelle Trackermessung {#_manuelle_trackermessung}

1. Die GUI verbindet den Tracker über einen API-Aufruf. `TrackerSession` erzeugt den Adapter, initialisiert den Tracker und aktualisiert den Status.
2. Das Bedienpersonal fordert eine manuelle Messung an. Die Session prüft Bereitschaft und Programmzustand und delegiert an den `MeasurementManager`.
3. Der Trackeradapter führt die Messung über das Leica SDK aus. Die Session versieht das Ergebnis mit ID, Zeitstempel, Koordinaten und Metadaten.
4. Die GUI liest aktualisierte Messungen über die API. Exportdateien werden über den bestehenden Export-Service erzeugt.

Manuelle Messungen lesen keine Custom OPC-UA-Werte. Befehle laufen über den einzelnen Session-Worker; ein weiterer gleichzeitiger Befehl wird als Konflikt zurückgewiesen.

## NC-Programm mit Messanforderung {#_nc_programm_mit_messanforderung}

1. Die Session startet `point_nc` oder `pose_nc`, wenn Tracker und NC bereit sind. Für `pose_nc` wird die konfigurierte Koordinatentransformation aktiviert.
2. Die NC signalisiert über OPC UA eine Messanforderung. Der `WorkerHandshakeController` dispatcht das Signal an den gemeinsamen Worker.
3. Der `NCHandshakeController` liest die erforderlichen NC-Werte und gegebenenfalls aktivierte Custom Nodes. Der `EventBus` verteilt `MEASUREMENT_REQUESTED` samt Zusatzwerten.
4. Die Session ruft `_measure_nc()` auf; der `MeasurementManager` positioniert und misst mit dem Tracker. Messdetails und freigegebene Exportspalten werden ergänzt.
5. Der Handshake signalisiert das Ergebnis an die NC zurück. Fehler beim Lesen optionaler Zusatzwerte werden protokolliert und brechen die Pflichtmessung nicht ab.

Beim Stoppen werden Handshake und NC-Programm beendet und die Transformation zurückgesetzt. Schlägt das Zurücksetzen fehl, ist ein erneuter Verbindungsaufbau erforderlich.

## OPC-UA-Knoten auswählen {#_opcua_knoten_auswaehlen}

1. Bei verbundener NC, manuellem Programmzustand und freiem Worker öffnet die GUI den Browser.
2. Browse- und Metadatenrequests gehen über `POST /api/nc/browse` bzw. `POST /api/nc/node` zur Session und über die bereits bestehende NC-Verbindung zum Server.
3. Der Browser zeigt den paginierten Knotenbaum und Metadaten. Nur geeignete lesbare skalare Variablen können ausgewählt werden; Werte werden im Browser nicht gelesen.
4. Die Auswahl wird zunächst als Entwurf in der GUI gehalten. Nach Schließen des Browsers und vollständigem Trennen der Geräte kann sie explizit gespeichert werden.
5. Beim nächsten Programmaufbau werden die Custom Nodes geladen und je NC-Messanforderung gelesen. Sie erscheinen in Details und, wenn freigegeben, im Export.

Der Browser führt keine Node-Schreibvorgänge oder Servermethoden aus und erzeugt keine zweite NC-Verbindung.

# Verteilungssicht {#section-deployment-view}

## Infrastruktur Ebene 1 {#_infrastruktur_ebene_1}

Die logische Verteilung ist in `architecture.drawio` dargestellt. Konkrete Hostnamen, Containerisierung und Netzwerktopologie sind nicht spezifiziert.

Begründung

:   GUI und Python-API sind getrennte Laufzeitbereiche. Das Backend bindet die Workflow-Komponenten und Geräteadapter ein; die externe Leica-Bibliothek und das OPC-UA-Paket laufen im selben Backend-Prozess, nicht als separate Server.

Qualitäts- und/oder Leistungsmerkmale

:   GUI-Port 4200 und API-Port 8000 sind im Diagramm angegeben. Die API begrenzt lokale Requests und serialisiert Gerätebefehle. Verfügbarkeits- und Latenz-SLAs sowie Hardware-Redundanz sind nicht festgelegt.

Zuordnung von Bausteinen zu Infrastruktur

:   Angular-GUI → HTTP/JSON → Python/FastAPI-Backend → Workflow Engine und Device Layer → Lasertracker bzw. Siemens-NC. JSON-Konfigurationen und Messdateien liegen im Dateisystem. Eine Datenbank ist lediglich geplant.

## Infrastruktur Ebene 2 {#_infrastruktur_ebene_2}

### Angular-GUI {#_angular_gui}

Läuft laut Diagramm auf Port 4200 und wird über FMS-Tools ausgeführt. Die Verbindung zum Backend erfolgt über HTTP/JSON. Details zur Bereitstellung als statische Dateien oder Entwicklungsserver sind nicht beschrieben.

### Python-Backend {#_python_backend}

FastAPI-ASGI-Anwendung, gestartet über Uvicorn auf Port 8000 und laut Diagramm über das FKC-Repository ausführbar. `TrackerSession`, Workflow Engine, Adapter und externe Bibliotheken befinden sich im Backend-Prozess.

### Geräte und externe Bibliotheken {#_geraete_und_externe_bibliotheken}

Der Lasertracker wird über Leica LMF SDK (.NET) via pythonnet/CoreCLR angebunden; die Siemens-NC über OPC UA und `opcua-manager`. Beide Geräte sind externe Systeme. Erreichbarkeit, Firewall-Regeln und physische Netzverbindungen sind nicht dokumentiert.

# Querschnittliche Konzepte {#section-concepts}

## Sitzungszustand und Befehlsserialisierung {#_sitzungszustand_und_befehlsserialisierung}

`TrackerSession` ist die zentrale Zustandsgrenze für Tracker, NC, Messmanager, Programm und Ergebnisse. Ein einzelner Worker führt Befehle geordnet aus; ein Command-Lock weist konkurrierende API-Befehle mit HTTP 409 ab. Ein State-Lock schützt gemeinsam genutzten Zustand.

## Ereignisverarbeitung und Handshake {#_ereignisverarbeitung_und_handshake}

Der `EventBus` entkoppelt Workflow-Komponenten. Der NC-Handshake verarbeitet Messanforderungen und Quittierungen. In der API-Ausführung werden Callback-Signale über den Session-Worker dispatcht; laufende Operationen werden bei Request-Abbruch durch `asyncio.shield()` geschützt.

## Konfiguration und OPC-UA-Custom-Nodes {#_konfiguration_und_opcua_custom_nodes}

Konfigurationsmodelle werden strikt validiert. Custom Nodes werden in `config/opc_nodes.json` verwaltet; Namen sind eindeutig und Werte werden nur für aktivierte Nodes erfasst. `export=false` lässt Werte in Messdetails, aber nicht in Exportspalten erscheinen. Der Browser ist read-only und speichert erst nach expliziter Bestätigung.

## Fehlerbehandlung, Logging und Export {#_fehlerbehandlung_logging_und_export}

Erwartete Sessionfehler enthalten Statuscode und Detail; Konfigurationsfehler werden ebenfalls in strukturierte JSON-Antworten überführt. Unerwartete Befehlsfehler werden protokolliert und ergeben HTTP 500. Der API-Loghandler hält maximal 300 Einträge im RAM und maskiert erkannte Passwort-, Token-, Secret- und API-Key-Umgebungsvariablen. Exporte unterstützen CSV, Excel, Parquet und JSON.

# Architekturentscheidungen {#section-design-decisions}

Die folgenden Entscheidungen sind aus dem Architekturdiagramm abgeleitet; eine separate ADR-Zuordnung ist dort nicht angegeben.

| Entscheidung | Begründung / Konsequenz |
|---|---|
| Gerätezugriff über Adapter | Kapselt Leica SDK und OPC-UA-Client; ermöglicht austauschbare Adapter und Hardware-Mocks. |
| Gemeinsame `TrackerSession` mit einem Worker | Serialisiert gerätebezogene Befehle und schützt gemeinsamen Zustand; parallele Befehle werden zurückgewiesen. |
| Ereignisbasierter Workflow mit Handshake | Entkoppelt Messmanager, NC-Steuerung und Protokollierung; bewahrt die bestehende Handshake-Zustandsmaschine. |
| OPC-UA-Browser ausschließlich read-only | Verhindert Änderungen am NC-Server; Wiederverwendung der bestehenden Verbindung und Nutzung nur im manuellen, inaktiven Zustand. |
| Konfiguration explizit speichern und versionieren | Entwurf wird nicht beim Browsen persistiert; SHA-256-Version und atomarer Dateiersatz unterstützen Konflikterkennung und konsistente Dateien. |
| Datenbank-Persistenz zurückgestellt | Der Persistence-Service wird im dargestellten API-Ablauf nicht instanziiert; Datenbank ist als geplant/Entwurf gekennzeichnet. |

# Qualitätsanforderungen {#section-quality-scenarios}

## Übersicht der Qualitätsanforderungen {#_übersicht_der_qualitätsanforderungen}

| Qualitätsmerkmal | Architekturmechanismus | Zielwert |
|---|---|---|
| Korrektheit der Geräteabläufe | Bereitschaftsprüfungen, Session-Zustand, serialisierte Befehle und NC-Handshake | Nicht spezifiziert |
| Integrität der Konfiguration | Validierung, Versionshash und atomarer Dateiersatz | Nicht spezifiziert |
| Schutz der NC | Read-only-Browser, lokale API-Prüfung und kein Zugang ohne bestehende Verbindung | Nicht spezifiziert |
| Nachvollziehbarkeit | Ereignisprotokoll, Mess-IDs, Zeitstempel und Fehlerlogs | Nicht spezifiziert |
| Erweiterbarkeit | Adapter, Gerätefabriken und klar benannte Datenmodelle | Nicht spezifiziert |

## Qualitätsszenarien {#_qualitätsszenarien}

- **Gleichzeitige Befehle:** Trifft während eines laufenden Gerätebefehls ein zweiter API-Befehl ein, wird er mit HTTP 409 zurückgewiesen; der erste Ablauf wird nicht parallelisiert.
- **Fehler eines optionalen OPC-UA-Werts:** Ist ein Custom Node nicht lesbar oder liefert einen ungeeigneten Wert, wird der Fehler protokolliert und der Wert als `None` behandelt; NC-Handshake und Pflichtmessung laufen weiter.
- **Konkurrierende Konfigurationsänderung:** Stimmt die beim Speichern übermittelte Version nicht mit der aktuellen Konfiguration überein, wird ein Konflikt gemeldet, statt die andere Änderung still zu überschreiben.
- **Ungültiger oder nicht erreichbarer OPC-UA-Browse:** Request-Validierung bzw. Backendfehler werden mit strukturierten HTTP-Fehlern beantwortet; Browse setzt eine verbundene NC und einen freien Worker voraus.
- **Transformation kann nicht zurückgesetzt werden:** Die Session markiert einen erneuten Verbindungsaufbau als erforderlich und meldet das System nicht als bereit.

Numerische Antwortzeit-, Durchsatz- und Verfügbarkeitsziele sind im Diagramm nicht festgelegt.

# Risiken und technische Schulden {#section-technical-risks}

- **Keine Benutzeranmeldung:** Die API besitzt laut Diagramm keine Authentifizierung. Localhost- und Origin-Prüfungen begrenzen Zugriffe, ersetzen aber keine Benutzer- oder Rollenverwaltung, falls der Einsatzbereich über einen vertrauenswürdigen lokalen Arbeitsplatz hinausgeht.
- **Noch keine dauerhafte Datenbank:** Jobs, Ereignisse und Einstellungen sind nicht persistent; RAM-Daten gehen beim Prozessende verloren. Der Persistence-Service ist im dargestellten API-Ablauf nicht aktiv.
- **Hardware- und Laufzeitabhängigkeit:** Leica LMF SDK/.NET, pythonnet/CoreCLR, OPC-UA-Server und reale Geräte müssen kompatibel und verfügbar sein. Fehlende Details zu Betriebssystem und Versionen erschweren reproduzierbare Deployments.
- **Gemeinsamer Worker als Engpass:** Gerätebefehle werden absichtlich serialisiert. Lange Operationen blockieren weitere Befehle; Durchsatz- und Timeout-Ziele sind nicht dokumentiert.
- **Callback- und Threadgrenzen:** Der Worker-Dispatch reduziert Threading-Risiken, dennoch bleiben Fehlerbehandlung und Wiederanlauf über Geräte-/Callback-Grenzen kritisch.
- **Konfigurations- und Exportdateien:** Betrieb, Berechtigungen, Aufbewahrung, Backup und Datenschutz der Dateien unter `config` und `output_data` sind nicht beschrieben.
- **Fehler beim Transformationsreset:** Nach einem Reset-Fehler ist ein erneuter Verbindungsaufbau nötig und der Ablauf kann nicht unmittelbar fortgesetzt werden.
- **Nicht spezifizierte Qualitätsziele:** Es fehlen messbare Anforderungen für Antwortzeiten, Messgenauigkeit, Verfügbarkeit, Wiederherstellung und maximale Datenmengen.

# Glossar {#section-glossary}

| Begriff | Definition |
|---|---|
| Lasertracker | Gerät zur räumlichen Erfassung von Messpunkten; angebunden über das Leica LMF SDK. |
| NC | Numerische Steuerung der Maschine; kommuniziert über OPC UA. |
| OPC UA | Kommunikationsprotokoll für den Zugriff auf NC-Knoten, Werte und Metadaten. |
| TrackerSession | Backend-Komponente für gemeinsamen Geräte-/Programmzustand und geordnete Befehle. |
| EventBus | In-Prozess-Verteiler von Ereignissen zwischen Workflow-Komponenten. |
| NC-Handshake | Austausch von Messanforderungen und Ergebnis-/Fehlerquittierungen zwischen Anwendung und NC. |
| Custom Node | Konfigurierter OPC-UA-Knoten, dessen Wert einer NC-Messung zugeordnet werden kann. |
| Continuation Point | OPC-UA-Marke zum seitenweisen Fortsetzen eines Browse-Vorgangs. |
| `point_nc` / `pose_nc` | Programm-Modi für punktbasierte bzw. pose-/transformationsgestützte NC-Messabläufe. |
| `output_data` | Verzeichnis für erzeugte Mess- und Fehlerdateien. |
