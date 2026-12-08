# Leitfaden: Dokumentation des Masterprojekts „Lasertracker-NC-Interface“

Dieser Leitfaden zeigt, wie du das Projekt für dein Masterprojekt dokumentierst. Er bezieht sich
konkret auf den aktuellen Stand des Repositorys (Version 0.1.3, November 2026). Er ist keine
fertige Arbeit, sondern Gliederung, Inhaltsliste und Arbeitsplan für den Bericht.

> **Annahme:** Die formalen Vorgaben deiner Hochschule (Umfang, Zitierstil, Vorlage, Sprache,
> eidesstattliche Erklärung, Angaben zur KI-Nutzung) kenne ich nicht. Kläre sie zuerst mit
> deiner Betreuerin oder deinem Betreuer und passe die Seitenzahlen unten daran an.

---

## 1. Grundidee: Projektbericht ist nicht gleich Projektdokumentation

Im Repository gibt es schon viel Dokumentation:

| Vorhanden | Zielgruppe | Zweck |
| --- | --- | --- |
| `README.md` (ca. 700 Zeilen) | Entwickler und Inbetriebnehmer | Installation, Konfiguration, Handshake, Datenformate |
| `workflow.md` | Bediener an der Maschine | Schritt-für-Schritt-Anleitung, in der GUI eingebettet |
| `CHANGELOG.md`, `unreleased-changelogs/` | Team | Änderungen je Version und Issue |
| `docs/*.drawio` | Entwickler | Architektur, App-Architektur, NC-Messsequenz |
| `tests/` (ca. 145 Testfälle) | Entwickler, CI | Automatische Überprüfung |
| Git-Historie, GitLab-Issues und MRs | Team | Verlauf und Entscheidungen |

Diese Dokumente beschreiben, **was** die Software tut und **wie** man sie benutzt. Der Bericht
für das Masterprojekt muss etwas anderes zeigen:

1. **Welches Problem** gelöst wurde und warum es relevant ist.
2. **Welche Anforderungen** daraus folgen.
3. **Welche Entscheidungen** du getroffen hast, welche Alternativen es gab und warum du dich so
   entschieden hast.
4. **Wie** du die Lösung umgesetzt hast, auf der Ebene der Konzepte, nicht Zeile für Zeile.
5. **Wie** du nachweist, dass die Lösung funktioniert (Tests, Messungen, Erprobung).
6. **Was** du daraus gelernt hast und was offen bleibt.

Leitsatz: **Die README erklärt das System, der Bericht erklärt deine Arbeit.** Kopiere die
README also nicht in den Bericht. Verweise auf sie und hänge sie bei Bedarf an.

---

## 2. Strategie für ein großes Projekt

Das Projekt ist umfangreich: rund 4 000 Zeilen Python in vier Schichten, eine Angular-GUI mit
FastAPI-Backend, sechs Konfigurationsdateien, CI-Pipeline, Paketierung und über 140 Tests. Auf
etwa 10 Seiten kannst du das nicht vollständig beschreiben, und das sollst du auch nicht.

### 2.1 Drei Ebenen der Detailtiefe

Ordne jedes Thema einer von drei Ebenen zu:

| Ebene | Behandlung im Bericht | Beispiele aus dem Projekt |
| --- | --- | --- |
| **Kern** | Ausführlich, mit Diagramm, Begründung und Bewertung | NC-Handshake und Zustandsautomat, Schichtenarchitektur, Anbindung des Leica-SDK über `pythonnet`, Nebenläufigkeit (asyncio-Loop, Callback-Threads, Worker der `TrackerSession`) |
| **Wichtig** | Ein Absatz bis eine halbe Seite | Koordinatentransformation, Messmodi (Punkt, Pose, Accuracy Check), Fehlerbehandlung mit Wiederholungen und fehlgeschlagenen Posen, Export-Formate, Web-GUI |
| **Randthema** | Ein Satz oder nur im Anhang | Changelog-Workflow, Git-Hooks, Startskripte, Zertifikatserzeugung, Ruff/Pyrefly-Konfiguration |

Faustregel: **Zwei bis drei Kernthemen** reichen. Sie zeigen, dass du ein technisch
anspruchsvolles Problem gelöst hast. Die anderen Themen zeigen nur den Rahmen.

### 2.2 Eigenleistung klar abgrenzen

Prüfer wollen wissen, was **du** gemacht hast. Trenne deshalb sauber:

- **Fremdkomponenten:** Leica LMF .NET SDK, Siemens-NC mit OPC-UA-Server, Bibliotheken wie
  `asyncua`, `pandas`, FastAPI, Angular.
- **Firmeninterne Komponenten:** das Paket `opcua-manager` (`OpcUaClient` mit Subscription,
  Heartbeat und Reconnect) aus der internen Paketquelle. Wenn du es nicht selbst entwickelt
  hast, kennzeichne es so. Wenn du es entwickelt hast, ist es ein eigener Beitrag und gehört in
  den Kern.
- **Vorgaben der Firma:** zum Beispiel NC-Datenpunkte, Handshake-Protokoll mit
  `ncuFunHsReq`/`ncuFunHsResp`, Firmenrichtlinien für Issues, Branches und Changelogs.
- **Eigene Arbeit:** Architektur, Implementierung, Tests, GUI, Dokumentation.

Ein kurzer Abschnitt „Abgrenzung und Eigenleistung“ (eine halbe Seite) verhindert Rückfragen.

### 2.3 Den Projektverlauf aus Git rekonstruieren

Die Git-Historie ist eine gute Quelle für das Kapitel zum Vorgehen. Sie zeigt zum Beispiel:

| Zeitraum | Meilenstein (Issue) |
| --- | --- |
| Ende Juli 2026 | Projektstart, erste Architekturdokumentation (#1) |
| September 2026 | Import des Prototyps, OPC-UA-Nodes, Koordinatentransformation, Handshake (#2, #3) |
| Oktober 2026 | Temperaturerfassung (#2), `opcua-manager` als Paket (#10), Zeitstempel im Export (#3), Fehlerstatus (#4), Pipeline (#16) |
| Mitte November 2026 | Web-GUI mit FastAPI-Backend (#13), Version 0.1.0 |
| Ab November 2026 | Messmodi und Exportformat (#39), Accuracy Check (#22), externe Achsen (#17), `targets_per_pose` (#25) |

Befehl für eine Übersicht:

```bash
git log --format='%ad %s' --date=short --reverse
```

Daraus kannst du eine Zeitleiste (Abbildung) und das Vorgehensmodell ableiten (iterativ, mit
Issues und Merge Requests, Integrationsbranches für größere Module).

---

## 3. Empfohlene Gliederung (ca. 10 Seiten)

Die Seitenzahlen sind Richtwerte für etwa 10 Seiten Fließtext ohne Deckblatt, Verzeichnisse und
Anhang.

| Nr. | Kapitel | Seiten |
| --- | --- | --- |
| 1 | Einleitung und Motivation | 0,75 |
| 2 | Ausgangslage, Ziele und Anforderungen | 1,25 |
| 3 | Grundlagen und Systemumfeld | 1 |
| 4 | Systementwurf und Architektur | 2 |
| 5 | Umsetzung ausgewählter Kernkomponenten | 2,25 |
| 6 | Qualitätssicherung und Validierung | 1,5 |
| 7 | Projektverlauf und Vorgehen | 0,5 |
| 8 | Fazit und Ausblick | 0,75 |
| | **Summe** | **ca. 10** |
| A | Anhang: Konfigurationsbeispiele, Bedienanleitung, Datenpunkte, Testübersicht | beliebig |

Die folgenden Abschnitte beschreiben, was in jedes Kapitel gehört.

---

## 4. Inhalte je Kapitel

### Kapitel 1 – Einleitung und Motivation (ca. 0,75 Seiten)

**Inhalt:**

- Ausgangsproblem: Die Genauigkeit einer NC-gesteuerten Maschine (zum Beispiel eines Roboters
  oder einer Werkzeugmaschine) soll mit einem Leica Laser Tracker vermessen werden. Bisher gab
  es dafür keine automatische Kopplung zwischen NC und Tracker, oder sie war manuell und
  fehleranfällig. (Beschreibe hier die tatsächliche Ausgangslage bei Fill.)
- Nutzen: automatisierte Messreihen, reproduzierbare Daten, Synchronisation von Maschinenzustand
  (TCP, Achswerte, Drehmomente, Temperatur) und Trackermesswert.
- Ziel der Arbeit in einem Satz.
- Aufbau des Berichts in zwei bis drei Sätzen.

**Tipp:** Ein Foto oder eine Skizze des Aufbaus (Maschine, Tracker, Reflektor, PC) hilft dem
Leser sehr. Prüfe vorher, ob die Firma das Foto freigibt.

---

### Kapitel 2 – Ausgangslage, Ziele und Anforderungen (ca. 1,25 Seiten)

**Inhalt:**

1. **Ausgangslage:** Was gab es vorher? Laut Git-Historie wurde im September ein bestehendes
   Projekt importiert (`main.py`, `main_lt.py`, `lasertracker_test.py`). Beschreibe kurz, was
   dieser Prototyp konnte und was ihm fehlte.
2. **Stakeholder:** Messtechniker, Inbetriebnehmer, Entwickler, gegebenenfalls Kunde.
3. **Funktionale Anforderungen**, nummeriert, zum Beispiel:
   - FA-01: Die NC löst eine Messung über einen OPC-UA-Handshake aus.
   - FA-02: Im Posenmodus positioniert der Tracker auf den TCP der NC und misst stationär.
   - FA-03: Je Messung werden TCP, Soll- und Istwerte beider Messsysteme, Antriebsmoment,
     externe Achsen, Zusatz-Nodes und Trackertemperatur erfasst (jeweils konfigurierbar).
   - FA-04: Fehlgeschlagene Messungen werden wiederholt; nach drei Fehlversuchen wird die Pose
     protokolliert und übersprungen.
   - FA-05: Export als CSV, Excel, Parquet oder JSON.
   - FA-06: Bedienung und Konfiguration über eine Weboberfläche.
   - FA-07: Betrieb mit dem Tracker-Simulator ohne Hardware.
4. **Nichtfunktionale Anforderungen**, zum Beispiel:
   - Robustheit gegen Verbindungsabbrüche (Reconnect, Timeouts, Fehlerzustand)
   - Konfigurierbarkeit ohne Codeänderung (JSON-Konfiguration)
   - Wartbarkeit und Testbarkeit (Schichten, Adapter, automatische Tests)
   - Sicherheit (OPC-UA mit Zertifikat, Zugangsdaten in `.env`, nicht im Code)
   - Bedienbarkeit für Nicht-Entwickler
5. **Abgrenzung:** Was gehört nicht zum Projekt? Zum Beispiel die Auswertung der Messdaten
   (Kalibrierung, Kompensation), das NC-Programm selbst oder die Mehrbenutzerfähigkeit.

**Tipp:** Eine Anforderungstabelle mit ID, Beschreibung und Priorität ist kompakt. In
Kapitel 6 kannst du dann je Anforderung zeigen, wie sie überprüft wurde. Das wirkt sehr
professionell.

---

### Kapitel 3 – Grundlagen und Systemumfeld (ca. 1 Seite)

Erkläre nur das, was ein Informatiker oder Ingenieur ohne Spezialwissen braucht, um den Rest
zu verstehen. Zitiere hier Quellen (Normen, Herstellerdokumentation, Fachliteratur).

- **Lasertracker:** Messprinzip (Interferometer oder Absolutdistanzmesser plus Winkel),
  stationäre Messung, Messprofile, Genauigkeit. Quelle: Leica-Dokumentation zu AT960 und LMF.
- **OPC UA:** Client-Server-Modell, Adressraum mit NodeIds, Subscriptions statt Polling,
  Security Policies und Zertifikate. Quelle: IEC 62541, OPC Foundation.
- **Siemens SINUMERIK / NC:** Kanal, geometrische Achsen und Maschinenachsen, Messsysteme 1
  und 2, Systemvariablen wie `aaIm`, `vaIm`, `aaTorque`. Quelle: Siemens-Handbücher.
- **Handshake-Protokolle** in der Automatisierung (Request/Acknowledge).
- **Koordinatentransformation:** Basistransformation zwischen Maschinen- und Trackerkoordinaten.
- Optional: **pythonnet** als Brücke zwischen Python und .NET.

**Nicht hineinschreiben:** allgemeine Einführungen in Python, Git, Angular oder REST. Das wird
vorausgesetzt.

---

### Kapitel 4 – Systementwurf und Architektur (ca. 2 Seiten)

Das ist eines der wichtigsten Kapitel. Hier zeigst du, dass du strukturiert entworfen hast.

**4.1 Kontext und Gesamtsystem**

Ein Kontextdiagramm: Siemens-NC (OPC-UA-Server), PC mit Anwendung, Leica Tracker (oder
Simulator), Bediener am Browser, Dateisystem mit Exportdaten.

**4.2 Schichtenarchitektur**

Die Anwendung ist in vier Schichten unter `src/leica_laser_tracker/` aufgeteilt:

| Schicht | Wichtige Bausteine | Verantwortung |
| --- | --- | --- |
| `gui_layer` | Angular-GUI (Messübersicht, Konfigurationen, Daten, Graph, Workflow-Info) | Bedienung im Browser |
| `web_api_layer` | `app_factory`, `TrackerSession`, `WorkerHandshakeController`, `device_factories` | REST-API (FastAPI), Sitzungs- und Gerätezustand, Worker-Thread |
| `workflow_engine_layer` | `NCHandshakeController`, `MeasurementManager`, `EventBus`, `ExportService`, `CoordinateTransformationService` | Ablauflogik der Messung |
| `device_layer` | `LeicaSDKWrapper`, `OpcUaManagerAdapter`, `ConfigurationService`, `ConfigurationEditor` | Anbindung an Hardware, OPC UA und Konfiguration |

Dazu gehört eine Abbildung. Du kannst sie aus `docs/architecture.drawio` oder
`docs/new_app_architecture.drawio` exportieren.

**4.3 Wichtige Entwurfsentscheidungen**

Beschreibe drei bis fünf Entscheidungen jeweils mit **Problem, Alternativen, Entscheidung,
Begründung und Konsequenz**. Kandidaten aus dem Projekt:

1. **Subscription statt Polling** für den Request-Node: geringere Latenz und Netzlast; dafür
   Callbacks im asyncio-Kontext, die man nicht blockieren darf.
2. **EventBus (Publish/Subscribe)** zwischen Handshake-Controller und Messmanager: lose
   Kopplung, einfach testbar; synchron, um die Reihenfolge zu garantieren.
3. **Adapter für Geräte** (`TrackerAdapter`, `OpcUaManagerAdapter`, `NcCommunicationsAdapter`):
   austauschbar gegen Simulator oder Mock, Grundlage für die Unit-Tests.
4. **Ein Worker-Thread je `TrackerSession`** in der Web-API: Das .NET-SDK und die NC-Zugriffe
   laufen seriell auf einem Thread. Das vermeidet Race Conditions zwischen GUI-Anfragen und
   NC-Callbacks.
5. **Web-GUI (Angular und FastAPI, lokal)** statt Desktop-GUI oder reiner Konsole: keine
   Installation auf Clients, moderne Bedienung; dafür Node.js als zusätzliche Abhängigkeit.
6. **JSON-Konfiguration mit Validierung und Versionskonflikterkennung** statt fester Werte im
   Code.
7. **`opcua-manager` als eigenes Paket** (Issue #10): Wiederverwendung in anderen Projekten.

**Tipp:** Diese Entscheidungen sind für Prüfer oft wertvoller als jede Codebeschreibung. Sie
zeigen Ingenieurdenken.

---

### Kapitel 5 – Umsetzung ausgewählter Kernkomponenten (ca. 2,25 Seiten)

Hier beschreibst du **nur die Kernthemen** ausführlich (siehe Abschnitt 2.1). Für jedes
Kernthema eignet sich dieser Aufbau: Aufgabe, Ablauf (Diagramm), Besonderheiten und
Schwierigkeiten, Lösung.

**5.1 NC-Handshake und Zustandsautomat** (ca. 1 Seite)

- Signalfolge `ncuFunHsReq` und `ncuFunHsResp` als Tabelle (aus der README übernehmen und
  kürzen).
- Sequenzdiagramm (README oder `docs/sequence_nc_measurement.drawio`).
- Zustandsautomat `IDLE → REQUEST_RECEIVED → PROCESSING → RESULT_READY → WAIT_FOR_ACK →
  COMPLETED` mit Fehlerzustand `ERROR` und Timeout nach 5 Sekunden.
- Zählung von `pose_id` und `target_id` mit `targets_per_pose`.
- Fehlerstrategie: drei Versuche im Abstand von 0,5 Sekunden, Protokoll fehlgeschlagener Posen
  in `failed_poses.csv`, sofortige Quittierung der restlichen Targets der Pose.
- Problemfall: Steht `ncuFunHsReq` nach einem Abbruch noch auf `1`, gibt es keine Wertänderung
  und damit keinen Handshake. Beschreibe, wie du damit umgehst.

**5.2 Anbindung des Leica-SDK über pythonnet** (ca. 0,5 Seiten)

- Warum .NET-SDK aus Python: Python für Datenverarbeitung (`pandas`, Export), SDK nur für .NET
  verfügbar.
- `LeicaSDKWrapper` (`sdk_wrapper.py`): Laden der Assemblies aus `LMF/`, Verbinden,
  Messprofile, `PositionTo`, `MeasureStationary`, Temperatur.
- Schwierigkeiten: Threading und .NET-Objekte, Fehler aus .NET in Python abfangen, Simulator
  versus echte Hardware, x86 oder x64.

**5.3 Nebenläufigkeit** (ca. 0,5 Seiten)

- asyncio-Event-Loop des OPC-UA-Clients, Subscription-Callbacks, separate Threads für
  synchrone NC-Lesezugriffe.
- In der Konsolenanwendung: ein Thread je Callback. In der Web-API: Umleitung auf den Worker
  der `TrackerSession` durch den `WorkerHandshakeController`.
- Ein kleines Diagramm mit Threads als Spalten macht das sehr anschaulich.

**5.4 Weitere Bausteine in Kurzform** (ca. 0,25 Seiten)

Je ein bis zwei Sätze: Messmodi (Punktmessung manuell oder durch NC, Posenmessung, Accuracy
Check), Koordinatentransformation, Exportdienst (Formate, Spalten, Zeitzone), Web-GUI (Seiten
und Funktionen, ein Screenshot der Messübersicht), Konfigurationseditor.

**Codebeispiele:** höchstens zwei bis drei kurze Ausschnitte (10–20 Zeilen), nur wenn sie etwas
Wichtiges zeigen, etwa die Zustandsübergänge oder die Umleitung auf den Worker-Thread.
Pseudocode ist oft besser als echter Code.

---

### Kapitel 6 – Qualitätssicherung und Validierung (ca. 1,5 Seiten)

Hier zeigst du, **dass** die Lösung funktioniert. Das ist für die Bewertung sehr wichtig.

**6.1 Entwicklungsprozess und Werkzeuge**

- Statische Prüfungen: Ruff (Linting und Formatierung), Pyrefly (Typprüfung).
- GitLab-CI mit den Stufen `lint`, `test`, `build_package` und `publish_package`.
- Arbeitsweise: Issues, Feature-Branches, Merge Requests mit Review, Changelog-Fragmente je
  Branch, Git-Hooks.

**6.2 Automatische Tests**

Aktueller Stand (Anzahl der Testfunktionen):

| Testdatei | Tests | Geprüfter Bereich |
| --- | --- | --- |
| `test_web_api.py` | 59 | REST-API, Sitzung, Dateien, Konfiguration |
| `test_configuration_editor.py` | 23 | Validierung und Versionierung der Konfiguration |
| `test_measurement_manager.py` | 19 | Messablauf, Wiederholungen, Export |
| `test_nc_handshake_controller.py` | 15 | Zustandsautomat, Fehler-Posen, Timeout |
| `test_opc_certificate_setup.py` | 11 | Zertifikatserzeugung |
| `test_sdk_wrapper.py` | 7 | SDK-Wrapper mit Mocks |
| `test_opcua_manager_adapter.py` | 6 | OPC-UA-Adapter |
| `test_coordinate_transformation_service.py` | 3 | Transformation |
| `test_workflow_endpoint.py` | 3 | Workflow-Endpunkt |

Ergänze die **Testabdeckung** (Coverage) mit:

```bash
poetry run pytest --cov=leica_laser_tracker --cov-report=term
```

Erkläre die Teststrategie: Geräte werden über Adapter durch Mocks ersetzt, deshalb laufen die
Tests ohne Hardware in der CI.

**6.3 Integrations- und Systemtests**

- Test mit dem Tracker-Simulator (AT960Simulator) und einem simulierten OPC-UA-Server.
- Test an der realen Maschine mit realem Tracker: Datum, Aufbau, Anzahl Posen und Targets,
  Ergebnis.

**6.4 Messergebnisse und Kennzahlen**

Sammle, falls möglich, einige **messbare Ergebnisse**. Sie werten den Bericht stark auf:

- Dauer eines Handshakes (Request bis Response) und einer gesamten Messreihe.
- Anzahl Messungen, Anteil fehlgeschlagener Messungen, Wirkung der Wiederholungen.
- Vergleich vorher und nachher: Zeitaufwand manuell gegenüber automatisch.
- Ein Diagramm aus einer echten Messreihe (zum Beispiel Abweichung TCP zu Trackermesspunkt im
  Accuracy Check). Prüfe die Freigabe durch die Firma.

**6.5 Abgleich mit den Anforderungen**

Tabelle: Anforderung, Umsetzung, Nachweis (Test, Systemtest, Demonstration), Status (erfüllt,
teilweise, offen).

---

### Kapitel 7 – Projektverlauf und Vorgehen (ca. 0,5 Seiten)

- Zeitleiste der Meilensteine (siehe Abschnitt 2.3).
- Vorgehensmodell (iterativ, issue-basiert).
- Wichtige Änderungen der Planung, zum Beispiel die Entscheidung für die Web-GUI oder die
  Auslagerung von `opcua-manager`.
- Optional: Aufwand je Arbeitspaket, falls du Zeiten erfasst hast.

---

### Kapitel 8 – Fazit und Ausblick (ca. 0,75 Seiten)

- Zusammenfassung: Welche Ziele wurden erreicht?
- Kritische Reflexion: Was würdest du heute anders machen? Beispiele: frühere Trennung in
  Schichten, früheres Testen an der Hardware, technische Schulden wie die Datei
  `old_coordinate_tranformation_service.py` oder die zwei Einstiege `main.py` und Web-API.
- Grenzen: zum Beispiel ein Tracker, eine NC, lokaler Betrieb, kein Mehrbenutzerbetrieb.
- Ausblick: automatische Auswertung oder Kompensation, weitere Tracker oder Steuerungen,
  Containerisierung, Datenbank statt Dateien, weitere Messmodi.

---

## 5. Was du nicht hineinschreiben solltest

- **Installationsanleitungen**, Node.js-Setup, Startskripte: Verweis auf README und Anhang.
- **Jede Klasse und jede Methode**: Das ist API-Dokumentation, kein Bericht.
- **Vollständige Konfigurationsdateien** im Fließtext: höchstens ein kurzer Ausschnitt, der Rest
  in den Anhang.
- **Bildschirmfotos aller GUI-Seiten**: ein bis zwei aussagekräftige reichen.
- **Changelog-Listen** und Commit-Nachrichten im Detail.
- **Vertrauliche Daten**: IP-Adressen, Zugangsdaten, Zertifikate, interne URLs, Kundendaten,
  Maschinentypen, wenn nicht freigegeben. Kläre mit der Firma, ob ein Sperrvermerk nötig ist.

---

## 6. Abbildungen und Tabellen

Plane etwa **6–8 Abbildungen** für 10 Seiten. Die meisten existieren schon:

| Nr. | Abbildung | Quelle im Repository |
| --- | --- | --- |
| 1 | Versuchsaufbau (Foto oder Skizze) | neu erstellen |
| 2 | Kontextdiagramm | neu, einfach in draw.io |
| 3 | Schichtenarchitektur | `docs/architecture.drawio`, `docs/new_app_architecture.drawio` |
| 4 | Sequenzdiagramm Handshake | README (Mermaid) oder `docs/sequence_nc_measurement.drawio` |
| 5 | Zustandsautomat | README (Mermaid) |
| 6 | Thread-Modell | neu |
| 7 | Screenshot Messübersicht | laufende GUI |
| 8 | Ergebnisdiagramm einer Messreihe | aus `output_data`, zum Beispiel mit `matplotlib` |

Hinweise:

- Exportiere draw.io-Diagramme als **PDF oder SVG** (Vektorgrafik), nicht als niedrig
  aufgelöstes PNG.
- Mermaid-Diagramme aus der README kannst du mit dem Mermaid Live Editor oder `mmdc` als SVG
  exportieren.
- Jede Abbildung braucht eine Beschriftung und muss im Text erwähnt werden („siehe
  Abbildung 3“).
- Halte Begriffe in Abbildungen und Text gleich (zum Beispiel immer „Pose“ und „Target“).

---

## 7. Sprache, Stil und Form

- **Sprache:** Die README ist deutsch, `workflow.md` und Changelogs englisch. Entscheide dich
  für den Bericht für eine Sprache und lege fest, welche Fachbegriffe du englisch lässt (zum
  Beispiel „Handshake“, „Target“, „Subscription“). Erkläre sie beim ersten Auftreten.
- **Stil:** sachlich, aktiv, präzise. Begründungen statt Behauptungen („Polling wurde
  verworfen, weil …“).
- **Bezeichner** im Text in Monospace-Schrift (`NCHandshakeController`).
- **Glossar oder Abkürzungsverzeichnis:** NC, TCP, OPC UA, SDK, LMF, CI, MR, API.
- **Quellen:** Herstellerdokumentation, Normen und Bibliotheksdokumentation korrekt zitieren.
- **Werkzeug:** LaTeX (zum Beispiel mit Overleaf) oder die Word-Vorlage der Hochschule. Markdown
  mit Pandoc geht auch, wenn die Hochschule keine Vorlage vorschreibt.

### KI-Werkzeuge transparent angeben

Im Repository gibt es eine `AGENTS.md`, also wurden bei der Entwicklung KI-Assistenten
verwendet. Viele Hochschulen verlangen dazu eine Angabe. Beschreibe kurz und ehrlich, wofür du
KI-Werkzeuge eingesetzt hast (zum Beispiel Codegenerierung, Review, Dokumentation) und wie du
die Ergebnisse geprüft hast (Tests, Review, CI). Kläre die genauen Regeln mit deiner
Betreuung.

---

## 8. Anhang

Der Anhang zählt meist nicht zum Seitenumfang. Er eignet sich für alles, was vollständig, aber
nicht lesenswert im Fließtext ist:

- A: Tabelle der OPC-UA-Datenpunkte (aus der README)
- B: Beispiel einer Konfiguration (`measurement.json`, `opc_nodes.json`) ohne vertrauliche Werte
- C: Spaltenaufbau der Exportdateien je Messmodus
- D: Bedienanleitung (`workflow.md`)
- E: Testübersicht und Coverage-Bericht
- F: Übersicht der REST-Endpunkte (aus der FastAPI-Dokumentation unter `/docs`)
- G: Verweis auf das Repository (wenn freigegeben) mit Commit-Hash des Abgabestands

**Tipp:** Lege für die Abgabe einen Git-Tag an, zum Beispiel `masterprojekt-abgabe`, und nenne
den Commit-Hash im Bericht. So ist eindeutig, welcher Stand bewertet wird.

---

## 9. Arbeitsplan zum Schreiben

| Schritt | Aufgabe | Ergebnis |
| --- | --- | --- |
| 1 | Formale Vorgaben mit der Betreuung klären (Umfang, Vorlage, Sperrvermerk, KI-Regeln) | Rahmen |
| 2 | Kernthemen festlegen (zwei bis drei) | Fokus |
| 3 | Gliederung mit Stichpunkten je Kapitel schreiben | Gerüst |
| 4 | Abbildungen exportieren oder erstellen | Abbildungsliste |
| 5 | Kennzahlen sammeln: Coverage, Testanzahl, Messdauer, Messreihe | Daten für Kapitel 6 |
| 6 | Kapitel 4 und 5 zuerst schreiben (Hauptteil) | Kern |
| 7 | Kapitel 2, 3, 6 und 7 schreiben | Rahmen |
| 8 | Einleitung und Fazit zuletzt schreiben | Klammer |
| 9 | Kürzen auf den Seitenumfang, Begriffe vereinheitlichen | Feinschliff |
| 10 | Gegenlesen lassen (fachlich und sprachlich), Abgabestand taggen | Abgabe |

Zeitbedarf grob: zwei bis drei Wochen bei Teilzeit, wenn die Messdaten schon vorliegen.

---

## 10. Checkliste vor der Abgabe

- [ ] Problem, Ziel und Nutzen sind auf der ersten Seite klar.
- [ ] Anforderungen sind nummeriert und werden in Kapitel 6 überprüft.
- [ ] Eigenleistung ist von Fremd- und Firmenkomponenten abgegrenzt.
- [ ] Mindestens drei Entwurfsentscheidungen sind mit Alternativen begründet.
- [ ] Handshake und Zustandsautomat sind mit Diagramm erklärt.
- [ ] Tests, Coverage und mindestens ein Systemtest an Hardware oder Simulator sind belegt.
- [ ] Es gibt messbare Ergebnisse oder eine nachvollziehbare Demonstration.
- [ ] Grenzen und offene Punkte sind ehrlich benannt.
- [ ] Alle Abbildungen sind beschriftet, im Text referenziert und lesbar.
- [ ] Keine vertraulichen Daten (IPs, Zugangsdaten, interne URLs) ohne Freigabe.
- [ ] Quellen sind vollständig und einheitlich zitiert.
- [ ] KI-Nutzung ist gemäß den Vorgaben der Hochschule angegeben.
- [ ] Der Abgabestand des Codes ist getaggt und im Bericht genannt.
