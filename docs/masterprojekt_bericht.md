# Automatisierte Kopplung eines Leica Laser Trackers mit einer Siemens-NC über OPC UA

**Masterprojekt** · Peter Grininger · [OFFEN: Hochschule, Studiengang, Betreuung, Semester]
**Durchgeführt bei:** FILL Gesellschaft m.b.H. · **Abgabestand:** [OFFEN: Git-Tag und Commit-Hash]

> Hinweise zum Ausfüllen: Stellen mit **[OFFEN: …]** brauchen Angaben, die nicht aus dem Code
> hervorgehen (Ausgangslage, Messergebnisse, Hochschulvorgaben). Alle technischen Angaben stammen
> aus dem Repository mit Stand Version 0.1.3 plus offene Changelog-Fragmente (November 2026).

---

## Kurzfassung

Dieses Projekt verbindet einen Leica Laser Tracker mit der Steuerung (NC) einer Siemens-gesteuerten
Maschine. Die NC fordert über einen OPC-UA-Handshake eine Messung an. Die Software liest dann
Werkzeugmittelpunkt (TCP), Achs-Soll- und -Istwerte, Antriebsmomente und frei wählbare Zusatzwerte
aus der NC, richtet den Tracker auf die erwartete Position aus, misst stationär und speichert alle
Werte als gemeinsamen Datensatz. Die Lösung ist eine Python-Anwendung mit vier Schichten. Sie bindet
das .NET-SDK des Trackers über `pythonnet` an und bietet eine lokale Weboberfläche (Angular,
FastAPI). Drei NC-gesteuerte Messprogramme (Punktmessung, Posenmessung, Accuracy Check) und eine
manuelle Messung sind umgesetzt. Die Qualität sichern rund 145 automatische Tests, statische Prüfungen und eine
GitLab-CI-Pipeline. [OFFEN: ein Satz zum Ergebnis an der realen Maschine.]

---

## 1. Einleitung und Motivation

Um die Bahngenauigkeit oder Positioniergenauigkeit einer NC-gesteuerten Maschine zu ermitteln,
vergleicht man die Position, die die Steuerung anfährt, mit einer unabhängigen, genauen Messung.
Laser Tracker eignen sich dafür, weil sie Punkte im Raum über große Entfernungen mit
Mikrometer-Genauigkeit messen.

[OFFEN: Ausgangslage bei FILL beschreiben, zum Beispiel: Welche Maschine wird vermessen? Wie
wurde bisher gemessen (manuell ausgelöste Messungen, getrennte Dateien für NC- und Trackerdaten,
manuelle Zuordnung)? Welcher Aufwand und welche Fehlerquellen entstanden dadurch?]

Ohne Kopplung fehlt die sichere Zuordnung zwischen dem Zustand der Maschine und dem Messwert des
Trackers. Für eine Auswertung braucht man aber je Messpunkt beides zusammen: die Position laut
NC, die Werte der Achsmesssysteme, die Antriebsmomente und die gemessene Position. Erst dann lassen
sich Abweichungen den Achsen, Lasten oder Temperaturen zuordnen.

**Ziel des Projekts** war eine Software, die eine Messreihe vollständig über das NC-Programm steuert:
Die NC fährt eine Pose an und fordert eine Messung an. Die Software misst, speichert alle Daten
gemeinsam und gibt die NC wieder frei. Bedienung und Konfiguration sollen auch ohne
Programmierkenntnisse möglich sein.

**Aufbau des Berichts:** Kapitel 2 beschreibt die Anforderungen, Kapitel 3 die technischen
Grundlagen. Kapitel 4 stellt die Architektur und die wichtigsten Entwurfsentscheidungen vor,
Kapitel 5 die Umsetzung der Kernkomponenten. Kapitel 6 zeigt die Qualitätssicherung und
Validierung, Kapitel 7 den Projektverlauf. Kapitel 8 fasst zusammen und gibt einen Ausblick.

---

## 2. Ausgangslage, Ziele und Anforderungen

### 2.1 Ausgangslage

Zu Projektbeginn gab es einen Prototyp, der im September 2026 in das Repository übernommen wurde
(Issue #2). Er bestand aus Konsolenskripten (`main.py`, `main_lt.py`, `lasertracker_test.py`), die
den Tracker ansprechen und erste OPC-UA-Zugriffe auf die NC zeigten.
[OFFEN: Was konnte der Prototyp, was fehlte? Zum Beispiel keine Fehlerbehandlung, keine
Konfiguration, keine Tests, keine Oberfläche.]

### 2.2 Stakeholder

| Rolle | Interesse |
| --- | --- |
| Messtechniker | Messreihen zuverlässig und ohne Eingriff durchführen, vollständige Daten |
| Inbetriebnehmer an der Maschine | Einfache Einrichtung von Verbindung, Datenpunkten und Transformation |
| Entwickler | Wartbarer, getesteter Code, Erweiterbarkeit für weitere Messmodi |
| [OFFEN: Abteilung oder Kunde] | [OFFEN] |

### 2.3 Funktionale Anforderungen

| ID | Anforderung |
| --- | --- |
| FA-01 | Die NC löst jede Messung über einen OPC-UA-Handshake (Request und Response) aus. |
| FA-02 | Im Posenmodus richtet sich der Tracker auf den TCP der NC aus und misst danach stationär. |
| FA-03 | Je Messung werden TCP, Soll- und Istwerte beider Messsysteme, Antriebsmomente, externe Achsen, Zusatz-Nodes und die Trackertemperatur erfasst; jede Gruppe ist abschaltbar. |
| FA-04 | Eine Pose besteht aus einer konfigurierbaren Anzahl Targets (`targets_per_pose`). |
| FA-05 | Fehlgeschlagene Messungen werden wiederholt; nach dem letzten Fehlversuch wird die Pose protokolliert und übersprungen, ohne die NC zu blockieren. |
| FA-06 | Export als CSV, Excel, Parquet oder JSON, wählbar und nach jeder Messung aktuell. |
| FA-07 | Messprogramme: Punktmessung (manuell oder durch die NC), Posenmessung, Accuracy Check. |
| FA-08 | Bedienung, Konfiguration, Datenverwaltung und Statusanzeige über eine Weboberfläche. |
| FA-09 | Betrieb ohne Hardware mit dem Tracker-Simulator und einer simulierten NC. |

### 2.4 Nichtfunktionale Anforderungen

| ID | Anforderung |
| --- | --- |
| NFA-01 | **Robustheit:** Verbindungsabbrüche, Timeouts und Lesefehler dürfen nicht zu falschen Daten oder einem hängenden Handshake führen. |
| NFA-02 | **Konfigurierbarkeit:** Datenpunkte, Erfassungsumfang, Exportformate und Transformation ohne Codeänderung anpassbar. |
| NFA-03 | **Sicherheit:** verschlüsselte OPC-UA-Verbindung, keine Zugangsdaten im Code, Weboberfläche nur lokal erreichbar. |
| NFA-04 | **Wartbarkeit und Testbarkeit:** klare Schichten, austauschbare Geräteanbindung, automatische Tests ohne Hardware. |
| NFA-05 | **Bedienbarkeit:** Bedienung ohne Programmierkenntnisse, verständliche Fehlermeldungen. |

### 2.5 Abgrenzung

Nicht Teil des Projekts sind die Auswertung der Messdaten (zum Beispiel Kalibrierung oder
Kompensation der Maschine), das NC-Programm und die Berechnung der Koordinatentransformation. Die
Transformation wird extern bestimmt und nur eingelesen. Die Anwendung läuft lokal auf einem PC und
ist nicht für mehrere gleichzeitige Benutzer ausgelegt.

### 2.6 Eigenleistung und Fremdkomponenten

| Komponente | Herkunft |
| --- | --- |
| Leica LMF .NET SDK (Ordner `LMF/`) | Hersteller Leica |
| Siemens-NC mit OPC-UA-Server, Handshake-Variablen `ncuFunHsReq` und `ncuFunHsResp` | Vorgabe der Steuerung bei FILL |
| Paket `opcua-manager` (`OpcUaClient` mit Subscription, Heartbeat, Reconnect) | [OFFEN: eigene Entwicklung oder firmeninterne Komponente?] |
| Bibliotheken: `asyncua`, `pythonnet`, `pandas`, FastAPI, Pydantic, Angular | Open Source |
| Architektur, alle Module unter `src/leica_laser_tracker/`, Tests, Weboberfläche, CI, Dokumentation | eigene Arbeit [OFFEN: Unterstützung durch Kollegen oder KI-Werkzeuge angeben] |

---

## 3. Grundlagen und Systemumfeld

**Laser Tracker.** Ein Laser Tracker bestimmt die Position eines Reflektors (meist ein
Kugelreflektor) aus zwei Winkeln und einer Distanz. Die Distanz misst er mit einem
Absolutdistanzmesser oder Interferometer. Der Tracker folgt dem Reflektor, solange der Strahl
nicht unterbrochen wird. Geht der Strahl verloren, muss der Tracker den Reflektor wieder finden.
Bei einer stationären Messung mittelt der Tracker über eine kurze Zeit, während der Reflektor
stillsteht. Das ergibt eine höhere Genauigkeit. Eingesetzt wird ein Leica AT960, angesprochen über
das Leica Measurement Foundation SDK (LMF). [OFFEN: Quelle Leica-Dokumentation.]

**OPC UA.** OPC Unified Architecture (IEC 62541) ist ein herstellerunabhängiger Standard für den
Datenaustausch in der Automatisierung. Ein Server stellt seine Daten als Knoten (Nodes) in einem
Adressraum bereit. Jeder Knoten hat eine eindeutige NodeId, zum Beispiel
`ns=2;s=/Channel/GeometricAxis/actToolEdgeCenterPos[u1,1]`. Clients können Knoten lesen, schreiben
und abonnieren. Bei einem Abonnement (Subscription) meldet der Server Wertänderungen selbst; der
Client muss nicht wiederholt nachfragen (Polling). OPC UA sichert die Verbindung mit Zertifikaten
und Security Policies. Hier wird `Basic256Sha256` im Modus `SignAndEncrypt` mit Benutzername und
Passwort verwendet.

**Siemens-NC-Daten.** Die NC organisiert Achsen in Kanälen. Für die Messung sind relevant: die
Position des Werkzeugmittelpunkts (TCP, sechs Werte X, Y, Z, A, B, C), die Sollwerte und Istwerte
der Maschinenachsen für die Messsysteme 1 und 2 (`aaIm1/2`, `vaIm1/2`) und das Antriebsmoment
(`aaTorque`). Externe Achsen, zum Beispiel Linearachsen, haben eigene Achsnummern.
[OFFEN: Quelle Siemens-Handbuch Systemvariablen.]

**Handshake.** In der Automatisierung stimmen zwei Teilnehmer einen Ablauf oft über zwei
Signale ab: Der eine setzt eine Anforderung (Request), der andere antwortet (Response), danach
werden beide in umgekehrter Reihenfolge zurückgesetzt. So weiß jede Seite zu jeder Zeit, in
welchem Schritt die andere ist.

**Koordinatentransformation.** NC und Tracker haben verschiedene Koordinatensysteme. Damit der
Tracker eine von der NC gemeldete Position anfahren kann, braucht man eine Starrkörper-Transformation
aus Rotation $R$ und Translation $t$: $p_{NC} = t + R \cdot p_{Tracker}$.

**pythonnet.** Die Bibliothek `pythonnet` lädt die .NET-Laufzeit (CoreCLR) in einen
Python-Prozess. Python-Code kann dann .NET-Klassen direkt verwenden und auf .NET-Ereignisse
reagieren.

---

## 4. Systementwurf und Architektur

### 4.1 Systemkontext

```mermaid
flowchart LR
    U[Bediener im Browser] -->|HTTP, nur localhost| APP
    subgraph PC
      APP[Lasertracker-NC-Interface<br/>FastAPI und Angular]
      FS[(output_data<br/>Exportdateien)]
      CFG[(config/*.json<br/>.env, certs)]
    end
    APP -->|OPC UA, verschlüsselt| NC[Siemens NC<br/>OPC-UA-Server]
    APP -->|LMF SDK über pythonnet, Ethernet| LT[Leica AT960<br/>oder Simulator]
    APP --> FS
    APP --> CFG
```

*Abbildung 1: Systemkontext.* Die Anwendung läuft auf einem PC, der per Netzwerk mit der NC und
dem Tracker verbunden ist. Der Bediener arbeitet im Browser auf demselben PC.

### 4.2 Schichtenarchitektur

Der Code unter `src/leica_laser_tracker/` ist in vier Schichten aufgeteilt. Jede Schicht darf nur
die darunterliegenden verwenden.

| Schicht | Wichtige Bausteine | Aufgabe |
| --- | --- | --- |
| `gui_layer` | Angular-Seiten: Messübersicht, Konfigurationen, Daten, Graph, Workflow-Info | Bedienung im Browser |
| `web_api_layer` | `app_factory`, `TrackerSession`, `WorkerHandshakeController`, `device_factories` | REST-Schnittstelle, Sitzungs- und Gerätezustand, Ausführung auf einem Worker-Thread |
| `workflow_engine_layer` | `NCHandshakeController`, `MeasurementManager`, `EventBus`, `ExportService`, `CoordinateTransformationService` | Ablauflogik der Messungen |
| `device_layer` | `LeicaSDKWrapper`, `OpcUaManagerAdapter`, `ConfigurationService`, `ConfigurationEditor` | Anbindung von Tracker, NC und Konfiguration |

[Abbildung 2: Architekturdiagramm aus `docs/new_app_architecture.drawio` als PDF oder SVG
einfügen.]

Die Geräte sind über abstrakte Schnittstellen angebunden: `LaserTrackerAdapter` für den Tracker
und `NCCommunicationsAdapter` für die NC. Die Workflow-Schicht kennt nur diese Schnittstellen. Die
konkreten Klassen `LeicaSDKWrapper` und `OpcUaManagerAdapter` werden in `device_factories` erzeugt.
In den Tests werden sie durch einfache Ersatzobjekte ersetzt.

Neben der Weboberfläche gibt es weiterhin den Konsoleneinstieg `main.py`. Beide verwenden dieselben
Bausteine der Workflow- und Geräteschicht.

### 4.3 Entwurfsentscheidungen

**E1 – Subscription statt Polling für den Request.**
*Problem:* Die Software muss schnell erkennen, dass die NC eine Messung anfordert.
*Alternativen:* den Request-Node zyklisch lesen (Polling) oder ihn abonnieren.
*Entscheidung:* Abonnement mit einem Publishing-Intervall von 250 ms.
*Begründung:* geringere Netzlast, keine eigene Polling-Schleife, Reaktion nur bei Änderung.
*Konsequenz:* Der Callback läuft im asyncio-Event-Loop des OPC-UA-Clients. Er darf nicht
blockieren, auch nicht durch weitere NC-Lesezugriffe. Daraus folgt E4.

**E2 – EventBus zwischen Handshake und Messung.**
*Problem:* Der Handshake-Controller soll nicht wissen, wie gemessen wird, und der Messmanager
nicht, wie die NC angebunden ist.
*Entscheidung:* ein einfacher, synchroner Publish/Subscribe-Bus mit festen Ereignissen
(`MeasurementRequested`, `MeasurementFinished`, `MeasurementFailed`, `NCConnected` und weitere).
*Begründung:* lose Kopplung, einfache Tests mit einzelnen Komponenten. Synchron, damit die
Reihenfolge fest ist: Die NC bekommt die Antwort erst, wenn die Messung gespeichert ist. Fehler in
einem Abonnenten werden protokolliert und stören die anderen nicht.

**E3 – Adapter für Geräte.**
*Problem:* Tracker und NC sind im Entwicklungsalltag oft nicht verfügbar.
*Entscheidung:* abstrakte Adapter-Schnittstellen (Adapter-Muster) und Fabrikfunktionen.
*Begründung:* Die Logik ist ohne Hardware testbar; der Leica-Simulator und eine simulierte NC
lassen sich über die Konfiguration wählen (FA-09, NFA-04).

**E4 – Ein einziger Worker-Thread je Sitzung.**
*Problem:* In der Web-API kommen Befehle aus dem Browser und Anforderungen der NC gleichzeitig an.
Das Tracker-SDK ist nicht für parallele Aufrufe ausgelegt; parallele Zugriffe auf den
Sitzungszustand könnten zu Race Conditions führen.
*Entscheidung:* Die `TrackerSession` führt alle Geräteoperationen auf einem
`ThreadPoolExecutor` mit genau einem Worker aus. Auch NC-Anforderungen werden dorthin umgeleitet
(Kapitel 5.3).
*Konsequenz:* Alle Geräteaufrufe laufen nacheinander. Ein zweiter Befehl während eines laufenden
Befehls wird mit HTTP 409 abgelehnt statt still eingereiht.

**E5 – Lokale Weboberfläche statt Desktop-GUI.**
*Alternativen:* Konsole (wie der Prototyp), Desktop-GUI (zum Beispiel Qt), Weboberfläche.
*Entscheidung:* Angular-Oberfläche mit einem FastAPI-Backend, beide nur auf `localhost`.
*Begründung:* moderne, gut bedienbare Oberfläche, klare Trennung von Oberfläche und Logik über eine
REST-Schnittstelle. Nachteil: Node.js ist zusätzlich nötig. Ein Startskript (`start_app.cmd`)
startet beides mit einem Doppelklick.

**E6 – Validierte JSON-Konfiguration.**
Alle Einstellungen liegen in sechs JSON-Dateien unter `config/`: Tracker, OPC-UA-Verbindung,
Datenpunkte, Erfassung, Export, Transformation. Zugangsdaten stehen in `.env`. Die Weboberfläche
bearbeitet diese Dateien über den `ConfigurationEditor`. Er prüft jede Datei mit einem
Pydantic-Modell und erkennt gleichzeitige Änderungen (Kapitel 5.5).

**E7 – OPC-UA-Client als eigenes Paket.** Der allgemeine OPC-UA-Teil (Verbindung, Abonnements,
Heartbeat, automatischer Reconnect) wurde in Issue #10 in das Paket `opcua-manager` ausgelagert.
Dadurch kann er in anderen Projekten wiederverwendet werden. Das Projekt enthält nur noch den
Adapter, der die fachlichen Datenpunkte auf das Paket abbildet.

---

## 5. Umsetzung der Kernkomponenten

### 5.1 NC-Handshake und Zustandsautomat

Der `NCHandshakeController` setzt das Handshake-Protokoll um. Eine Anforderung der NC entspricht
genau einem Target. Nach `targets_per_pose` Targets (Standard 3) beginnt die nächste Pose.

| Schritt | `ncuFunHsReq` (NC → PC) | `ncuFunHsResp` (PC → NC) |
| --- | --- | --- |
| Ruhezustand | 0 | 0 |
| NC fordert Messung an | **1** | 0 |
| PC hat gemessen | 1 | **1** |
| NC bestätigt | **0** | 1 |
| PC schließt ab | 0 | **0** |

*Tabelle: Signalfolge eines Handshakes.*

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> REQUEST_RECEIVED: Request = 1
    PROGRAM_RUNNING --> REQUEST_RECEIVED: Request = 1
    REQUEST_RECEIVED --> PROCESSING: NC-Daten gelesen
    REQUEST_RECEIVED --> RESULT_READY: Target einer Fehler-Pose
    PROCESSING --> RESULT_READY: Messung fertig oder Pose protokolliert
    PROCESSING --> ERROR: Protokoll nicht schreibbar
    RESULT_READY --> WAIT_FOR_ACK: Response = 1
    WAIT_FOR_ACK --> COMPLETED: Request = 0 / Response = 0
    COMPLETED --> PROGRAM_RUNNING
    WAIT_FOR_ACK --> ERROR: Timeout 5 s
```

*Abbildung 3: Zustandsautomat des Handshake-Controllers.*

Ablauf bei `ncuFunHsReq = 1`:

1. Der Controller akzeptiert die Anforderung nur in den Zuständen `IDLE` oder `PROGRAM_RUNNING`.
   Doppelte oder verspätete Signale in anderen Zuständen werden ignoriert.
2. Er zählt `target_id` weiter und wechselt nach dem letzten Target zur nächsten `pose_id`.
3. Gehört das Target zu einer Pose, die schon als fehlgeschlagen protokolliert ist, antwortet er
   sofort mit `ncuFunHsResp = 1`. Die NC kann so ohne Unterbrechung weiterfahren.
4. Sonst liest er den TCP und, je nach Konfiguration, Achswerte, Momente, externe Achsen und
   Zusatz-Nodes. Fehler beim Lesen optionaler Werte führen zu leeren Werten und einer Warnung, nicht
   zum Abbruch der Messung. Danach veröffentlicht er `MeasurementRequested`.
5. Nach `MeasurementFinished` oder nach dem Protokollieren einer Fehler-Pose schreibt er
   `ncuFunHsResp = 1` als OPC-UA-Byte und startet einen Timer von 5 Sekunden.
6. Setzt die NC `ncuFunHsReq = 0`, schreibt er `ncuFunHsResp = 0`. Der Handshake ist abgeschlossen.
   Läuft der Timer vorher ab, wechselt er in den Zustand `ERROR` und nimmt keine Anforderungen mehr an.

**Fehlerstrategie.** Der `MeasurementManager` versucht jede Messung bis zu drei Mal im Abstand von
0,5 Sekunden. Erst wenn alle Versuche fehlschlagen, wird die Pose in `output_data/failed_poses.csv`
eingetragen. Die restlichen Targets der Pose werden ohne Messung quittiert. Diese Strategie hält
zwei Ziele zusammen: Die NC wird nie blockiert, und es entstehen keine unvollständigen Posen in den
Daten.

**Bekannte Einschränkung.** Steht `ncuFunHsReq` nach einem abgebrochenen Lauf noch auf `1`, entsteht
bei der nächsten Anforderung keine Wertänderung und damit keine Meldung durch das Abonnement. Vor
dem Start müssen deshalb beide Signale auf `0` stehen. Das ist in der Bedienanleitung beschrieben.

### 5.2 Messablauf und Koordinatentransformation

```mermaid
sequenceDiagram
    participant NC as Siemens NC
    participant H as NCHandshakeController
    participant B as EventBus
    participant M as MeasurementManager
    participant LT as Leica Tracker
    NC->>H: ncuFunHsReq = 1 (Subscription)
    H->>NC: TCP, Achsdaten, Zusatz-Nodes lesen
    H->>B: MeasurementRequested
    B->>M: retry_measurement (max. 3 Versuche)
    M->>LT: PositionTo(TCP) (nur Pose und Accuracy Check)
    M->>LT: MeasureStationary()
    LT-->>M: Messpunkt
    M->>M: Datensatz bilden, Export schreiben
    M-->>B: MeasurementFinished
    B-->>H: Ergebnis fertig
    H->>NC: ncuFunHsResp = 1
    NC->>H: ncuFunHsReq = 0
    H->>NC: ncuFunHsResp = 0
```

*Abbildung 4: Normaler Ablauf einer NC-gesteuerten Messung.*

**Messprogramme.** Die Weboberfläche bietet drei NC-gesteuerte Programme und eine manuelle Messung:

| Programm | Transformation und `PositionTo` | Targets je Pose | Exportinhalt |
| --- | --- | --- | --- |
| Punktmessung (`point_nc`) | nein | 1 | gemessene Koordinaten, Zeitstempel, Sollwert der Linearachse, Zusatz-Nodes |
| Posenmessung (`pose_nc`) | ja | `targets_per_pose` | alle erfassten NC- und Trackerdaten |
| Accuracy Check (`accuracy_nc`) | ja | 1 | `pose_id`, `target_id`, Zeitstempel, gemessene Koordinaten, TCP X/Y/Z |
| Manuell | nein | – | gemessener Punkt |

**Koordinatentransformation.** Für `PositionTo` muss der Tracker die NC-Koordinaten verstehen. Die
Transformation ($R$, $t$) wird extern bestimmt und in `config/coordinate_transformation.json`
abgelegt. Das Leica-SDK bietet keine Funktion, um $R$ und $t$ direkt zu setzen; es berechnet
Transformationen aus Punktpaaren. Die Lösung nutzt das aus: Der
`CoordinateTransformationService` erzeugt vier synthetische Punktpaare (Ursprung und je ein Punkt
auf den drei Achsen, in Metern), jeweils als NC-Sollpunkt und berechneten Tracker-Istpunkt. Der
`LeicaSDKWrapper` übergibt diese Paare mit Maßstab 1 an
`TrackerAlignment.CalculateTransformation` und aktiviert das Ergebnis. Danach misst und
positioniert der Tracker direkt im NC-Koordinatensystem. Beim Beenden des Programms setzt die
Anwendung eine Einheitstransformation, damit nachfolgende manuelle Messungen wieder im
Trackersystem stattfinden.

**Datensatz und Export.** Jede Messung ergibt einen Datensatz im Puffer der Sitzung. Nach jeder
erfolgreichen Messung schreibt der `ExportService` den ganzen Puffer in die aktivierten Formate
(CSV, Excel, Parquet, JSON). `pose_id` und `target_id` stehen vorne, der Zeitstempel wird in die
Zeitzone `Europe/Vienna` mit Millisekunden umgerechnet. Jede Sitzung schreibt in eine eigene Datei
mit Zeitstempel im Namen. Bricht die Anwendung ab, sind die Daten bis zur letzten Messung
gespeichert.

### 5.3 Nebenläufigkeit

Drei Ausführungskontexte treffen aufeinander:

1. der **asyncio-Event-Loop des OPC-UA-Clients**, in dem die Abonnement-Callbacks ankommen,
2. der **Event-Loop von FastAPI**, der Anfragen aus dem Browser beantwortet,
3. die **.NET-Aufrufe des Tracker-SDK**, die blockieren, bis der Tracker fertig ist.

Ein Handshake-Schritt liest synchron mehrere NC-Werte. Würde er direkt im Callback laufen, würde
er auf Antworten warten, die derselbe blockierte Event-Loop liefern müsste: ein Deadlock. Deshalb
verlässt die Verarbeitung immer sofort den Callback:

- In der Konsolenanwendung startet `NCHandshakeController._on_request_changed` für jedes Signal
  einen eigenen Thread.
- In der Web-API überschreibt der `WorkerHandshakeController` genau diese Methode und übergibt das
  Signal an die `TrackerSession`. Diese reiht es in ihren einzigen Worker-Thread ein. Gleiche
  Signale, die schon in der Warteschlange stehen, werden verworfen. Signale eines alten Controllers
  nach einem Programmwechsel werden ignoriert.

```python
# web_api_layer/tracker_session.py (gekürzt)
def _dispatch_nc_signal(self, controller, signal):
    pending_key = (controller, int(signal))
    with self._state_lock:
        if controller is not self._controller or pending_key in self._pending_signals:
            return                      # veraltet oder schon eingereiht
        self._pending_signals.add(pending_key)
    self._executor.submit(process)      # ein Worker: seriell mit allen Gerätebefehlen
```

Browser-Befehle laufen über `TrackerSession.run`. Die Methode nimmt eine Sperre ohne zu warten und
gibt den Befehl an denselben Worker. Ist die Sperre belegt, antwortet die API mit HTTP 409. Damit
laufen Messung, Positionierung, NC-Lesezugriffe und Konfigurationsänderungen nie gleichzeitig.

### 5.4 Anbindung des Leica-SDK

Das LMF-SDK ist eine .NET-Bibliothek. Der `LeicaSDKWrapper` lädt beim Start die CoreCLR-Laufzeit
mit der Laufzeitkonfiguration des SDK. Leica liefert zwei Builds aus; der Wrapper bevorzugt den
.NET-8-Build, weil der .NET-6-Build unter neueren Laufzeiten an fehlenden Typen scheitert. Abhängige
Assemblies löst ein eigener `AssemblyResolve`-Handler aus dem `LMF`-Ordner auf. Ereignisse des
Trackers (Statusänderung, neue Messung) werden auf Python-Callbacks umgeleitet. Daraus pflegt der
Wrapper einen eigenen Zustand (`TrackerState`), zum Beispiel `READY` oder `TARGET_LOST`. Bei
`TARGET_LOST` kann eine Posenmessung den Reflektor mit `PositionTo` wieder einfangen. Alle
.NET-Ausnahmen werden im Wrapper abgefangen, protokolliert und als Rückgabewert `False` oder `None`
an die Workflow-Schicht gegeben.

### 5.5 Weboberfläche und Konfiguration

Die Angular-Oberfläche hat fünf Seiten: Messübersicht (Verbindungen, Programmwahl, Messungen und
Protokoll), Konfigurationen, Daten (Vorschau, Download, Löschen der Exportdateien), Graph (Status
des Systems) und Workflow-Info (eingebettete Bedienanleitung). Buttons, die gerade nicht verfügbar
sind, zeigen den Grund darunter an. Schlägt eine Verbindung fehl, verweist die Meldung auf die
passende Konfigurationsseite.

[Abbildung 5: Screenshot der Messübersicht einfügen.]

Auf der Konfigurationsseite lassen sich alle sechs Konfigurationen bearbeiten, der Adressraum der NC
durchsuchen, eigene Datenpunkte hinzufügen, das OPC-UA-Client-Zertifikat erzeugen und die
Zugangsdaten in `.env` speichern. Der `ConfigurationEditor` speichert sicher:

- Jede Datei wird mit einem Pydantic-Modell geprüft (zum Beispiel: Rotationsmatrix orthonormal,
  Achsnamen eindeutig).
- Die Oberfläche schickt den SHA-256-Hash der Version mit, die sie geladen hat. Hat sich die Datei
  inzwischen geändert, wird das Speichern mit HTTP 409 abgelehnt (optimistisches Sperren).
- Die neue Datei wird erst in eine temporäre Datei geschrieben und dann atomar ersetzt. Ein Absturz
  beim Schreiben hinterlässt also keine halbe Datei.

**Sicherheit der lokalen API.** Das Backend nimmt nur Anfragen an `localhost` und `127.0.0.1` an.
Ändernde Anfragen von fremden Ursprüngen (Cross-Site) lehnt eine Middleware mit HTTP 403 ab. Das
schützt vor Webseiten, die im selben Browser versuchen, Befehle an die Maschine zu schicken.

---

## 6. Qualitätssicherung und Validierung

### 6.1 Entwicklungsprozess und Werkzeuge

Jede Änderung beginnt mit einem GitLab-Issue. Sie wird auf einem eigenen Branch umgesetzt
(`<Issue-Nr>_<Name>`) und über einen Merge Request mit Review in `master` übernommen. Größere
Module, etwa die Messmodi (#39), laufen über einen Integrationsbranch. Jeder Branch bringt ein
Changelog-Fragment unter `unreleased-changelogs/` mit; ein Skript führt sie beim Release zusammen.
So entstehen keine Merge-Konflikte im Changelog.

Die GitLab-CI-Pipeline hat die Stufen `lint` (Ruff), `test` (Pytest), `build_package` und
`publish_package`. Lokal stehen dieselben Prüfungen zur Verfügung, ergänzt um die Typprüfung mit
Pyrefly. Abhängigkeiten verwaltet Poetry mit einer Lock-Datei, sodass alle Umgebungen dieselben
Versionen nutzen.

### 6.2 Automatische Tests

| Testdatei | Tests | Geprüfter Bereich |
| --- | --- | --- |
| `test_web_api.py` | 59 | REST-Schnittstelle, Sitzung, Programme, Dateien, Konfiguration, Zugriffsschutz |
| `test_configuration_editor.py` | 23 | Validierung, Versionskonflikte, atomares Speichern |
| `test_measurement_manager.py` | 19 | Messablauf, Wiederholungen, Datensätze, Export |
| `test_nc_handshake_controller.py` | 15 | Zustandsautomat, Fehler-Posen, Timeout, Targets je Pose |
| `test_opc_certificate_setup.py` | 11 | Erzeugung von Zertifikat und Zugangsdaten |
| `test_sdk_wrapper.py` | 7 | SDK-Wrapper mit nachgebildeten .NET-Objekten |
| `test_opcua_manager_adapter.py` | 6 | Abbildung der Datenpunkte, Byte-Schreiben |
| `test_coordinate_transformation_service.py` | 3 | Einlesen und Anwenden der Transformation |
| `test_workflow_endpoint.py` | 3 | Ausgabe der Bedienanleitung |
| **Summe** | **146** | |

**Teststrategie.** Dank der Adapter (E3) ersetzen die Tests Tracker und NC durch Ersatzobjekte. So
lassen sich auch Fehlerfälle gezielt herstellen, die mit echter Hardware kaum reproduzierbar sind:
Messung schlägt dreimal fehl, NC quittiert nicht, Datenpunkt nicht lesbar, Konfiguration wurde
parallel geändert. Alle Tests laufen ohne Hardware und damit auch in der CI.

**Ergebnis und Testabdeckung.** Alle 146 Tests laufen erfolgreich (Stand 18.11.2026, rund
12 Sekunden). Die Anweisungsabdeckung im Paket `leica_laser_tracker` beträgt **74 %** (2 067
Anweisungen, davon 538 nicht ausgeführt; `poetry run pytest --cov=leica_laser_tracker`).

| Bereich | Abdeckung |
| --- | --- |
| Web-API: `app_factory`, `tracker_session`, `worker_handshake_controller` | 99 %, 90 %, 100 % |
| `configuration_editor` | 95 % |
| `measurement_manager` | 87 % |
| `nc_handshake_controller` | 73 % |
| `opcua_manager_adapter` | 58 % |
| `export_service` | 21 % |
| `sdk_wrapper` | 0 % gemessen |

Die Messung des `sdk_wrapper` mit 0 % ist ein Messartefakt: Die Tests in `test_sdk_wrapper.py`
laufen, laden das Modul aber über einen anderen Importpfad (`src.leica_laser_tracker…`), den die
Coverage-Messung nicht dem Paket zuordnet. Der Wrapper hängt zudem stark an der .NET-Laufzeit; er
wird vor allem durch Systemtests mit Simulator und Hardware geprüft. Der `ExportService` wird nur
indirekt über den `MeasurementManager` getestet. Beides sind Ansatzpunkte für weitere Tests.

### 6.3 Systemtests

- **Simulator:** Mit dem Leica AT960Simulator und einer OPC-UA-Host-Simulation wurde der gesamte
  Ablauf (Verbinden, Programmstart, Handshake, Export) ohne Hardware getestet.
  [OFFEN: Umfang, zum Beispiel Anzahl Posen und Läufe.]
- **Reale Maschine:** [OFFEN: Datum, Maschine, Tracker, Anzahl Posen und Targets, Dauer,
  Auffälligkeiten.]

### 6.4 Ergebnisse und Kennzahlen

[OFFEN: Messwerte aus einem echten Lauf eintragen, zum Beispiel:]

| Kennzahl | Wert |
| --- | --- |
| Dauer eines Handshakes (Request bis Response) | [OFFEN] s |
| Dauer einer Messreihe mit [N] Posen | [OFFEN] min |
| Anteil Messungen mit Wiederholung, Anteil Fehler-Posen | [OFFEN] % |
| Aufwand vorher (manuell) gegenüber nachher | [OFFEN] |

[Abbildung 6: Diagramm aus einem Accuracy Check, zum Beispiel Abstand zwischen TCP und gemessenem
Punkt je Pose. Daten aus `output_data/accuracy_check_*.csv`.]

### 6.5 Abgleich mit den Anforderungen

| Anforderung | Umsetzung | Nachweis | Status |
| --- | --- | --- | --- |
| FA-01 Handshake | `NCHandshakeController` | Unit-Tests, Systemtest | erfüllt [OFFEN: bestätigen] |
| FA-02 Posenmessung | `PositionTo` mit Transformation | Unit-Tests, Systemtest | erfüllt [OFFEN] |
| FA-03 Datenerfassung | konfigurierbare Gruppen, externe Achsen, Zusatz-Nodes | Unit-Tests | erfüllt |
| FA-04 Targets je Pose | `targets_per_pose` | Unit-Tests | erfüllt |
| FA-05 Fehlerbehandlung | 3 Versuche, `failed_poses.csv` | Unit-Tests | erfüllt |
| FA-06 Export | `ExportService`, 4 Formate | Unit-Tests | erfüllt |
| FA-07 Messprogramme | Punkt, Pose, Accuracy Check, manuell | API-Tests | erfüllt |
| FA-08 Weboberfläche | Angular und FastAPI | API-Tests, manuelle Prüfung | erfüllt |
| FA-09 Simulation | Simulator, OPC-UA-Host-Simulation | Systemtest | erfüllt |
| NFA-01 Robustheit | Timeouts, Reconnect, Fehlerzustand | Unit-Tests | teilweise (Signal steht nach Abbruch auf 1, siehe 5.1) |
| NFA-03 Sicherheit | `SignAndEncrypt`, `.env`, nur lokal | API-Tests | erfüllt |
| NFA-04 Testbarkeit | Adapter, 146 Tests, CI | CI-Pipeline | erfüllt |

---

## 7. Projektverlauf

| Zeitraum | Meilenstein |
| --- | --- |
| Ende Juli 2026 | Projektstart, erste Architekturdokumentation (#1) |
| September 2026 | Übernahme des Prototyps (#2); OPC-UA-Datenpunkte, Koordinatentransformation, Handshake (#3); Changelog-Prozess, Git-Hooks, Pipeline (#1) |
| Oktober 2026 | Temperaturerfassung (#2), `opcua-manager` als Paket (#10), Zeitstempel in Dateinamen (#3), Fehlerstatus bleibt erhalten (#4), Pipeline repariert (#16) |
| 16. November 2026 | Weboberfläche mit FastAPI-Backend (#13), Verbindungsvorlagen (#7); Version 0.1.0 |
| 17. November 2026 | Fehlerbehebung Messprofil (#38), Node.js-Anleitung (#19); Version 0.1.3 |
| ab 18. November 2026 | Messmodi und Exportformat (#39): Accuracy Check (#22), Punktmessung mit einem Target (#21), externe Achsen (#17), `targets_per_pose` (#25), bessere Fehlermeldungen (#40) |

Das Projekt wurde iterativ entwickelt. Zuerst entstand ein funktionsfähiger Kern in der Konsole
(Handshake, Messung, Export). Er wurde an der Steuerung erprobt und schrittweise robuster gemacht.
Die Weboberfläche kam dazu, als der Kern stabil war. Die wichtigste Planänderung war der Wechsel
von der Konsole zur Weboberfläche: Er machte die Einführung der `TrackerSession` mit einem
Worker-Thread nötig (E4). [OFFEN: weitere Planänderungen und Gründe, Aufwand je Arbeitspaket.]

---

## 8. Fazit und Ausblick

**Ergebnis.** Die Anwendung koppelt einen Leica Laser Tracker mit einer Siemens-NC. Eine Messreihe
läuft vollständig über das NC-Programm. Jede Messung ergibt einen Datensatz, der den Messpunkt des
Trackers mit TCP, Achswerten, Momenten, Temperatur und Zusatzwerten der NC verbindet. Fehler bei
einzelnen Messungen halten die Maschine nicht an und verfälschen die Daten nicht. Die Bedienung und
die gesamte Konfiguration laufen über eine Weboberfläche.
[OFFEN: Ergebnis an der realen Maschine in ein bis zwei Sätzen.]

**Reflexion.** Die Trennung in Schichten und die Adapter haben sich bewährt. Ohne sie wäre der
spätere Wechsel zur Weboberfläche deutlich aufwendiger gewesen, und die meisten Fehlerfälle wären
nicht testbar. Das Nebenläufigkeitsmodell war die größte technische Hürde. Im Rückblick wäre es
sinnvoll gewesen, das Thread-Modell von Anfang an festzulegen statt es mit der Web-API nachzuziehen.
Es gibt technische Schulden: Mit `main.py` und der Web-API gibt es zwei Einstiege mit teilweise
doppelter Ablaufsteuerung, und `old_coordinate_tranformation_service.py` ist ein Rest eines
früheren Ansatzes. [OFFEN: eigene Erfahrungen ergänzen.]

**Grenzen.** Die Anwendung unterstützt einen Tracker und eine NC, läuft nur lokal und hat keinen
Mehrbenutzerbetrieb. `pose_id` und `target_id` werden in der Anwendung gezählt; sendet das
NC-Programm pro Pose eine andere Zahl an Anforderungen als konfiguriert, verschieben sich die IDs.
Nach einem Timeout im Handshake muss die Sitzung neu gestartet werden.

**Ausblick.**

- `pose_id` und `target_id` direkt aus NC-Variablen lesen statt zählen (im Code bereits vorgesehen).
- Ergebnisse direkt an die NC zurückschreiben (offenes Vorhaben im `ExportService`).
- Automatischer Rücksprung aus dem Fehlerzustand und Prüfung der Handshake-Signale vor dem Start.
- Automatische Auswertung der Messreihen bis hin zur Kompensation der Maschine.
- Zusammenführen der beiden Einstiege und Entfernen veralteter Module.

---

## Anhang (Vorschlag)

- **A** Tabelle der OPC-UA-Datenpunkte (README, Abschnitt „NC-Handshake und OPC-UA-Datenpunkte“)
- **B** Beispielkonfigurationen `measurement.json`, `export.json`, `opc_nodes.json` (ohne Zugangsdaten)
- **C** Spaltenaufbau der Exportdateien je Messprogramm
- **D** Bedienanleitung (`workflow.md`)
- **E** Coverage-Bericht
- **F** Übersicht der REST-Endpunkte (FastAPI-Dokumentation unter `/docs`)

## Literatur (zu ergänzen)

- IEC 62541: OPC Unified Architecture. [OFFEN: Teil und Ausgabe]
- Leica Geosystems: LMF – Leica Measurement Foundation, SDK-Dokumentation. [OFFEN]
- Siemens: SINUMERIK, Listenhandbuch Systemvariablen. [OFFEN]
- [OFFEN: Literatur zu Laser-Tracker-Messtechnik und Maschinengenauigkeit, z. B. ISO 230-2 oder ISO 9283]

## Erklärung zur Nutzung von KI-Werkzeugen

[OFFEN: nach Vorgabe der Hochschule. Im Projekt gibt es eine `AGENTS.md`; KI-Assistenten wurden also
bei der Entwicklung verwendet. Angeben, wofür und wie die Ergebnisse geprüft wurden (Review, Tests,
CI).]
