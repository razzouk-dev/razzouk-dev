# SAP Basis Ops Toolkit

[![CI](https://github.com/<DEIN-USER>/sap-basis-ops-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/<DEIN-USER>/sap-basis-ops-toolkit/actions)
![Python](https://img.shields.io/badge/python-3.9%20%7C%203.12-blue)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

Werkzeuge und Runbooks für den **technischen Betrieb von SAP-NetWeaver- und SAP-ABAP-Platform-Systemen** auf **Linux und Windows**, **On-Premise und in der Cloud**.

Das Projekt bildet die tägliche Arbeit einer SAP-Basis-Administration im **2nd- und 3rd-Level-Support** ab: Server für eine Installation vorbereiten, laufende Systeme überwachen, Störungen analysieren, Wartung und Upgrades planen und wiederkehrende Aufgaben automatisieren.

> **Hinweis:** Dieses Projekt ist ein Lern- und Portfolio-Projekt. Getestet wird es gegen ein echtes SAP-System, die kostenlose **SAP ABAP Cloud Developer Trial** (AS ABAP auf SAP HANA, SID `A4H`) in Docker. Die Runbooks fassen Herstellerdokumentation und SAP Notes zusammen. Grenzwerte und Note-Nummern spiegeln den Stand bei der Erstellung wider und müssen vor einem Kundeneinsatz mit der aktuellen Note-Version abgeglichen werden.

---

## Inhaltsverzeichnis

1. [Funktionen im Überblick](#1-funktionen-im-überblick)
2. [Architektur](#2-architektur)
3. [Voraussetzungen](#3-voraussetzungen)
4. [Installation](#4-installation)
5. [Schnellstart in 2 Minuten](#5-schnellstart-in-2-minuten)
6. [Befehle im Detail](#6-befehle-im-detail)
   - [6.1 `preflight`: Linux vor der SAP-Installation prüfen](#61-preflight-linux-vor-der-sap-installation-prüfen)
   - [6.2 `health`: laufende SAP-Instanz prüfen](#62-health-laufende-sap-instanz-prüfen)
   - [6.3 `triage`: Fehlerprotokolle analysieren](#63-triage-fehlerprotokolle-analysieren)
   - [6.4 `capture`: echte SOAP-Antworten mitschneiden](#64-capture-echte-soap-antworten-mitschneiden)
   - [6.5 `exporter`: Prometheus-Metriken](#65-exporter-prometheus-metriken)
7. [Windows-Werkzeuge (PowerShell)](#7-windows-werkzeuge-powershell)
8. [Automatisierung mit Ansible](#8-automatisierung-mit-ansible)
9. [Monitoring mit Prometheus und Grafana](#9-monitoring-mit-prometheus-und-grafana)
10. [Lab: echtes SAP-System in Docker](#10-lab-echtes-sap-system-in-docker)
11. [Runbooks](#11-runbooks)
12. [Konfiguration](#12-konfiguration)
13. [Tests und CI](#13-tests-und-ci)
14. [Projektstruktur](#14-projektstruktur)
15. [Datenherkunft](#15-datenherkunft)
16. [Sicherheit](#16-sicherheit)
17. [Fehlerbehebung](#17-fehlerbehebung)
18. [Roadmap](#18-roadmap)
19. [Verwandte Projekte und Quellen](#19-verwandte-projekte-und-quellen)
20. [Lizenz](#20-lizenz)

---

## 1. Funktionen im Überblick

| Bereich | Werkzeug | Was es macht |
|---|---|---|
| **Installation vorbereiten (Linux)** | `sapbasis preflight` | Prüft Betriebssystem, CPU, RAM, Swap, Kernel-Parameter, Open-File-Limits, `uuidd`, Hostname, Namensauflösung, freien Plattenplatz, freie SAP-Ports und Zeitsynchronisation. Jede Prüfung nennt die zugrunde liegende SAP Note. |
| **Installation vorbereiten (Windows)** | `windows/Test-SapPreflight.ps1` | Prüft Windows-Server-Version, RAM, Auslagerungsdatei, Energieplan, Hostname, DNS, Laufwerk, Ports, Firewall-Regeln und Zeitdienst. |
| **Systemzustand prüfen** | `sapbasis health` | Fragt über die SAPControl-Schnittstelle (sapstartsrv, Port `5<NN>13`) die Prozesse, alle Instanzen des Systems, die ABAP-Workprozesse (wie SM50) und die Dispatcher-Warteschlangen ab und bewertet sie. |
| **Störungen analysieren** | `sapbasis triage` | Durchsucht das Work-Verzeichnis einer Instanz (`dev_w*`, `dev_disp`, `dev_icm`, `dev_ms`, `sapstart.log` …) nach bekannten Fehlermustern, sortiert sie nach Priorität und gibt konkrete nächste Schritte aus. Berechnet die Verfügbarkeit aus `available.log`. |
| **Nachweise sammeln** | `sapbasis capture` | Speichert die rohen XML-Antworten eines echten Systems, als Testdaten oder Nachweis im Ticket. |
| **Dauerhaftes Monitoring** | `sapbasis exporter` | Stellt Metriken im Prometheus-Format bereit; Alarmregeln für ausgefallene Prozesse, ausgelastete Workprozesse, Warteschlangen und Langläufer liegen bei. |
| **Instanzstatus unter Windows** | `windows/Get-SapInstanceStatus.ps1` | PowerShell-Gegenstück zu `sapcontrol -function GetProcessList` für mehrere Server gleichzeitig. |
| **Automatisierung** | `ansible/playbooks/*` | Linux für SAP vorbereiten, Gesamtsystem kontrolliert starten und stoppen, Checks auf vielen Hosts ausführen und Reports einsammeln. |
| **Wissen** | `docs/runbooks/*` | Kernel-Update, Systemkopie, Upgrade mit SUM, Migration mit DMO, Incident-Analyse, Betrieb in Azure/AWS/GCP. |

**Gemeinsame Eigenschaften aller Python-Befehle**

- Ausgabe als `text`, `json`, `md` (direkt ins Ticket) oder `html` (für Kundenberichte)
- Exit-Codes nach Nagios/Icinga-Konvention: `0` OK, `1` WARNING, `2` CRITICAL, `3` UNKNOWN. Damit lässt sich jeder Befehl als Monitoring-Check, als Ansible-Bedingung oder als CI-Gate verwenden.
- Nur zwei Abhängigkeiten (`requests`, `PyYAML`), damit es auch auf abgesicherten Jump-Hosts läuft
- Kein Root-Zugriff nötig für die meisten Prüfungen

---

## 2. Architektur

```mermaid
flowchart LR
    subgraph Admin["Admin-Workstation / Jump-Host"]
        CLI["sapbasis CLI<br/>preflight · health · triage · capture"]
        EXP["sapbasis exporter<br/>:9680/metrics"]
        PS["PowerShell<br/>Test-SapPreflight · Get-SapInstanceStatus"]
        ANS["Ansible<br/>prepare · start/stop · checks"]
    end
    subgraph SAP["SAP-System (z. B. A4H)"]
        SS["sapstartsrv<br/>SOAP :5NN13 / :5NN14"]
        DW["disp+work · gwrd · icman"]
        WD[("/usr/sap/SID/DNN/work<br/>dev_* · available.log")]
        OS["Linux / Windows Host"]
    end
    CLI -- SOAP --> SS
    EXP -- SOAP --> SS
    PS -- SOAP --> SS
    SS --- DW
    CLI -- liest --> WD
    CLI -- prüft --> OS
    ANS -- SSH --> OS
    EXP --> PROM["Prometheus + Alerts"] --> GRAF["Grafana"]
```

**Warum SAPControl?** Der Dienst `sapstartsrv` läuft auf jeder SAP-Instanz, auch wenn die Instanz selbst gestoppt ist. Er ist dieselbe Schnittstelle, die `sapcontrol`, die SAP MMC und der Software Update Manager (SUM) verwenden. So funktioniert das Toolkit ohne SAP GUI, ohne RFC-Bibliotheken und ohne Benutzer im SAP-Mandanten.

**Aufbau des Python-Pakets**

```
sapcontrol.py  ──►  healthcheck.py ──┐
(SOAP-Client)       (Bewertung)      │
                                     ├──► findings.py ──► report.py ──► text/json/md/html
preflight_linux.py ──────────────────┤    (Ergebnis-     (Ausgabe)
triage.py ───────────────────────────┘     modell)
exporter.py  ──►  Prometheus-Format
```

Die Bewertungsfunktionen sind reine Funktionen (Daten rein, Ergebnisse raus). Dadurch sind sie ohne laufendes SAP-System testbar.

---

## 3. Voraussetzungen

| Komponente | Version | Wofür |
|---|---|---|
| Python | 3.9 oder neuer | alle `sapbasis`-Befehle |
| PowerShell | 5.1 oder 7.x | Windows-Skripte |
| Ansible | 2.14 oder neuer (mit `ansible.posix`) | Playbooks |
| Docker / Docker Compose | aktuell | Lab-System, Monitoring-Stack |
| Netzwerk | TCP `5<NN>13` (HTTP) bzw. `5<NN>14` (HTTPS) zum SAP-Host | `health`, `capture`, `exporter` |

**Für das Lab-System (SAP ABAP Trial):** 4 CPU-Kerne, mindestens 16 GB RAM (32 GB empfohlen), ca. 150 GB freier Plattenplatz.

---

## 4. Installation

### Linux / macOS

```bash
git clone https://github.com/<DEIN-USER>/sap-basis-ops-toolkit.git
cd sap-basis-ops-toolkit
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
sapbasis --version
```

### Windows

```powershell
git clone https://github.com/<DEIN-USER>/sap-basis-ops-toolkit.git
cd sap-basis-ops-toolkit
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
sapbasis --version
```

### Ohne Installation (z. B. auf einem Kundensystem)

```bash
pip install --user requests PyYAML
python3 -m sapbasis preflight
```

---

## 5. Schnellstart in 2 Minuten

```bash
# 1. Tests ausführen (25 Unit- und Integrationstests)
pytest

# 2. Den eigenen Linux-Rechner als SAP-Host prüfen (echte Daten)
sapbasis preflight

# 3. Ein Beispiel-Incident analysieren
sapbasis triage examples/workdir_incident

# 4. Health-Check gegen einen simulierten sapstartsrv
python tests/mock_sapstartsrv.py --port 50013 --scenario busy &
sapbasis health --host 127.0.0.1 --nr 00 -f html -o reports/health.html
```

---

## 6. Befehle im Detail

### 6.1 `preflight`: Linux vor der SAP-Installation prüfen

```bash
sapbasis preflight [--nr NN] [-c eigene_werte.yaml] [-f text|json|md|html] [-o datei]
```

| Prüfung | Grundlage | Ergebnis bei Abweichung |
|---|---|---|
| Distribution (SLES, SLES for SAP, RHEL) | SAP Note 2369910 | WARNING |
| CPU-Kerne, RAM | Konfiguration | WARNING |
| Swap-Größe abhängig vom RAM | SAP Note 1597355 | WARNING |
| `vm.max_map_count`, `kernel.sem`, `kernel.shm*` | SAP Notes 2578899 / 2772999 / 3108316 | WARNING |
| `nofile`-Limit für Gruppe `sapsys` | SAP Notes 2772999 / 3108316 | WARNING |
| `uuidd` läuft | SAP Note 1391070 | CRITICAL |
| Hostname max. 13 Zeichen, erlaubte Zeichen | SAP Note 611361 | CRITICAL |
| Hostname zeigt nicht auf `127.x` | SAP Note 611361 | WARNING |
| Freier Platz in `/usr/sap`, `/sapmnt`, `/tmp` | Konfiguration | WARNING |
| Ports `32NN`, `33NN`, `36NN`, `5NN13`, `5NN14`, `80NN`, `443NN` frei | SAP-Portbelegung | CRITICAL |
| NTP-Synchronisation | Betriebsanforderung | WARNING |

**Echte Ausgabe** auf einem Ubuntu-24.04-Rechner (gekürzt). Das Ergebnis ist korrekt: Ubuntu ist für produktive SAP-Systeme nicht freigegeben, und der Rechner ist nicht vorbereitet.

```
== SAP Linux Preflight ==  overall: CRITICAL
[CRIT] uuidd                  uuidd is not running - SAP GUID generation would be unsafe
       -> Install package 'uuidd' and run 'systemctl enable --now uuidd.socket'.
       ref: SAP Note 1391070
[WARN] os                     Ubuntu 24.04.5 LTS (ID=ubuntu) is not SLES/SLES for SAP/RHEL - not supported for productive SAP
[WARN] swap                   Swap 0.0 GB, recommended 15.7 GB for 7.8 GB RAM
       ref: SAP Note 1597355
[WARN] sysctl                 vm.max_map_count = 65530 (minimum 2147483647)
[WARN] limits                 No 'nofile' limit for @sapsys configured
[OK  ] sysctl                 kernel.sem = 32000 1024000000 500 32000 (minimum 1250 256000 100 8192)
[OK  ] hostname               Short hostname 'vm' (2 chars, max 13, ...)
[OK  ] ports                  All SAP ports for instance 00 are free: [3200, 3300, 3600, 50013, 50014, 8000, 44300]
```

Vollständige Reports: [`docs/sample-reports/preflight_real_ubuntu_sandbox.md`](docs/sample-reports/preflight_real_ubuntu_sandbox.md)

Die fehlenden Einstellungen setzt das Playbook [`linux_prepare_sap.yml`](ansible/playbooks/linux_prepare_sap.yml) mit denselben Werten.

---

### 6.2 `health`: laufende SAP-Instanz prüfen

```bash
sapbasis health --host <host> --nr <NN> [--user <sid>adm] [--ask-password] [--https] [--insecure] [--timeout 15]
```

Das Passwort kommt aus der Umgebungsvariable `SAPCONTROL_PASSWORD` oder interaktiv über `--ask-password`. Es steht nie in der Kommandozeile.

| Abfrage (SAPControl) | Entspricht im SAP-System | Bewertung |
|---|---|---|
| `GetProcessList` | `sapcontrol -function GetProcessList` | Jeder Prozess nicht GREEN → WARNING (gelb) oder CRITICAL (rot/grau) |
| `GetSystemInstanceList` | SM51 | Jede Instanz nicht GREEN |
| `ABAPGetWPTable` | SM50 | Auslastung der Dialog-Workprozesse (70 % WARN / 90 % CRIT), Langläufer (10 min / 60 min), Status HOLD mit Grund, abgestürzte WPs, fehlende WP-Typen |
| `GetQueueStatistic` | `dpmon` | Wartende Anfragen in der Dispatcher-Queue (10 WARN / 50 CRIT) |

**Beispielausgabe** (Szenario „busy“ des Mock-Servers):

```
== SAP Health Check 127.0.0.1 / instance 00 ==  overall: CRITICAL
[CRIT] processes              Process icman (ICM) is Stopped
       -> Check work directory trace dev_icm and sapstart.log; restart only after root cause is known.
[CRIT] workprocesses          4/4 dialog work processes busy (100%)
       -> Analyse SM50/SM66 for long runners and locks (SM12), check users in SM04; ...
[CRIT] long_runner            WP 0 (DIA) runs 4210s: program ZFI_OPEN_ITEMS_REPORT, user JSMITH, client 100, action Sequential Read BSEG
       -> Check SM50 details / ST05 trace; coordinate with job owner before cancelling ...
[WARN] wp_hold                WP 2 (DIA) on HOLD, reason 'RFC'
       -> Reason RFC/CPIC -> check SM58/SMGW; PRIV -> memory (ST02); SLEEP/LOCK -> SM12.
[WARN] dispatcher_queue       Dispatcher queue ABAP/DIA: 23 requests waiting (high 41, max 14000)
[OK  ] instances              All 2 instances of the system are GREEN
```

Exit-Code: `2` (CRITICAL).

> `ABAPGetWPTable` ist standardmäßig eine geschützte Methode (Profilparameter `service/protectedwebmethods`). Ohne `<sid>adm`-Zugangsdaten meldet das Toolkit dafür UNKNOWN und prüft den Rest weiter.

---

### 6.3 `triage`: Fehlerprotokolle analysieren

```bash
sapbasis triage /usr/sap/<SID>/D<NN>/work [-f md]
```

Durchsuchte Dateien: `dev_w*`, `dev_disp*`, `dev_icm*`, `dev_ms*`, `dev_rd*`, `dev_enq*`, `sapstart.log`, `sapstartsrv.log`, `available.log`.

**Erkannte Fehlermuster** (Reihenfolge = Priorität):

| Regel | Beispiele für Treffer | Empfohlene nächste Schritte |
|---|---|---|
| `db_connect` | `SQL error -10709`, `ThHdlReconnect`, `ORA-12541` | DB-Status, `hdbuserstore LIST`, Netzwerk zur DB |
| `sigsegv` | `SIGSEGV`, `core dumped` | C-Stack sichern, Kernel-Patch-Level, SAP Notes |
| `dead_wp` | `DpHdlDeadWp` | `dev_w<N>` des abgestürzten WP lesen |
| `memory` | `TSV_TNEW_PAGE_ALLOC_FAILED`, `heaplimit`, `PRIV mode` | ST02, ST22, verursachendes Programm |
| `shm_sem` | `ShmCreate` fehlgeschlagen, `SemRq` | `sappfpar check`, Kernel-Parameter, `cleanipc` |
| `network` | `NiPConnect2`, `NIECONN_REFUSED` | Namensauflösung, Firewall, `niping` |
| `gateway` | `CPIC-CALL`, `reginfo`, `secinfo` | SMGW, ACL-Dateien, SM59 |
| `timeout` | `TIME_OUT`, `rdisp/max_wprun_time` | ST22, Trace, Hintergrundverarbeitung |
| `license` | abgelaufene oder ungültige Lizenz | SLICENSE, `saplikey -show` |
| `ssl` | abgelaufenes Zertifikat, PSE fehlt | STRUST, PSE-Dateien |
| `generic_error` | `*** ERROR =>` | Kontext lesen, Zeitstempel abgleichen |

Zusätzlich berechnet `triage` aus `available.log` die **Verfügbarkeit in Prozent** und listet jeden Ausfall mit Dauer.

**Beispielausgabe:**

```
== SAP Incident Triage examples/workdir_incident ==  overall: CRITICAL
[CRIT] triage:db_connect      Database connection lost / refused: 3 hit(s) in dev_w0
       | dev_w0:10: C  *** ERROR => SQL error -10709: Connection failed (... Connection refused {vhcala4hci:30213})
[CRIT] triage:sigsegv         Work process crashed (signal / core): 2 hit(s) in dev_w6
[WARN] triage:dead_wp         Work process died and was restarted by the dispatcher: 1 hit(s) in dev_disp
[WARN] triage:memory          Memory exhaustion (extended/heap/roll memory): 2 hit(s) in dev_w0
[WARN] triage:network         Network / name resolution error between SAP components: 1 hit(s) in dev_disp
[WARN] triage:ssl             SSL / PSE problem (ICM or SNC): 1 hit(s) in dev_icm
[OK  ] availability           Instance availability 99.821% (2 outage(s), 32.2 min down) according to available.log
```

**Neue Regel hinzufügen:** In [`sapbasis/triage.py`](sapbasis/triage.py) einen Eintrag in `RULES` ergänzen (ID, regulärer Ausdruck, Schweregrad, Titel, Empfehlung) und einen Test schreiben. So wird Wissen aus gelösten Tickets direkt wiederverwendbar.

---

### 6.4 `capture`: echte SOAP-Antworten mitschneiden

```bash
sapbasis capture --host <host> --nr <NN> --user <sid>adm --out data/captures
```

Speichert die rohen XML-Antworten von `GetProcessList`, `GetSystemInstanceList`, `ABAPGetWPTable`, `GetQueueStatistic`, `GetVersionInfo` und `GetInstanceProperties`. Verwendung:

- echte Testdaten für `tests/fixtures/`
- Nachweis des Systemzustands im Ticket oder Change
- Vergleich vorher/nachher bei Kernel-Updates

---

### 6.5 `exporter`: Prometheus-Metriken

```bash
cp monitoring/targets.example.yml monitoring/targets.yml
export A4H_ADM_PW='...'
sapbasis exporter -c monitoring/targets.yml --port 9680
curl http://localhost:9680/metrics
```

| Metrik | Bedeutung |
|---|---|
| `sap_up` | 1, wenn sapstartsrv antwortet |
| `sap_process_state{process}` | 0 GREEN, 1 YELLOW, 2 RED, 3 GRAY |
| `sap_workprocesses{type,status}` | Anzahl Workprozesse je Typ (DIA, BTC, UPD, SPO, UP2) und Status |
| `sap_wp_runtime_seconds{wp,type}` | Laufzeit der aktuellen Anfrage pro Workprozess |
| `sap_dispatcher_queue_now{queue}` / `_high` | aktuelle bzw. maximale Länge der Warteschlange |
| `sap_scrape_duration_seconds` | Dauer der Abfrage |

---

## 7. Windows-Werkzeuge (PowerShell)

### `Test-SapPreflight.ps1`

```powershell
.\windows\Test-SapPreflight.ps1 -InstanceNumber 00 -SapDrive D -MinRamGB 16 -JsonPath .\preflight.json
```

| Prüfung | Grundlage |
|---|---|
| Windows-Server-Version (ab 2019), kein Client-Betriebssystem | PAM |
| CPU, RAM | Sizing |
| Auslagerungsdatei: feste Größe, mindestens RAM-Größe | SAP Note 1518419 |
| Energieplan „Höchstleistung“ | Performance |
| Hostname max. 13 Zeichen, DNS-Auflösung | SAP Note 611361 |
| Freier Platz und Dateisystem (NTFS/ReFS) auf dem SAP-Laufwerk | Installation Guide |
| SAP-Ports frei und Firewall-Regeln vorhanden | SAP-Portbelegung |
| Zeitdienst nicht auf lokaler Uhr | Betrieb |

Am besten als Administrator ausführen. Exit-Code `0/1/2` wie bei den Python-Befehlen.

### `Get-SapInstanceStatus.ps1`

```powershell
# Prozessliste mehrerer Server
.\windows\Get-SapInstanceStatus.ps1 -ComputerName sapapp01,sapapp02 -InstanceNumber 00

# zusätzlich Workprozesse (geschützte Methode, braucht <sid>adm)
$cred = Get-Credential a4hadm
.\windows\Get-SapInstanceStatus.ps1 -ComputerName vhcala4hci -InstanceNumber 00 -Credential $cred -WorkProcesses
```

Verwendet `Invoke-WebRequest` statt `New-WebServiceProxy`, damit es auch unter PowerShell 7 läuft.

---

## 8. Automatisierung mit Ansible

```bash
cp ansible/inventory.example.ini ansible/inventory.ini   # Hosts eintragen
cd ansible
```

| Playbook | Zweck | Beispiel |
|---|---|---|
| `linux_prepare_sap.yml` | OS-Prüfung, `uuidd`, Kernel-Parameter, Limits, Gruppe `sapsys`, `/etc/hosts`, Verzeichnisse, optional Swap-Datei, `chronyd` | `ansible-playbook -i inventory.ini playbooks/linux_prepare_sap.yml --check --diff` |
| `sap_start_stop.yml` | Gesamtsystem stoppen/starten mit `StopSystem ALL` / `StartSystem ALL` und Warten, bis alle Instanzen GRAY bzw. GREEN sind | `ansible-playbook -i inventory.ini playbooks/sap_start_stop.yml -e sap_action=restart -l sapapp01*` |
| `run_toolkit_checks.yml` | Toolkit auf alle Hosts kopieren, Preflight und Triage ausführen, HTML-Reports nach `reports/<host>/` holen | `ansible-playbook -i inventory.ini playbooks/run_toolkit_checks.yml` |

Mit `--check --diff` zeigt `linux_prepare_sap.yml` zuerst nur an, was es ändern würde. Für produktive Umgebungen sind die offiziellen Werkzeuge vorzuziehen: `saptune` (SLES) bzw. die RHEL System Roles `sap_general_preconfigure` / `sap_netweaver_preconfigure`.

---

## 9. Monitoring mit Prometheus und Grafana

```bash
# 1. Exporter auf dem Host starten
sapbasis exporter -c monitoring/targets.yml

# 2. Prometheus + Grafana starten
cd monitoring && docker compose up -d
```

- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000> (Prometheus als Datenquelle `http://prometheus:9090` hinzufügen)

**Mitgelieferte Alarmregeln** ([`monitoring/alerts.yml`](monitoring/alerts.yml)):

| Alarm | Bedingung | Schwere |
|---|---|---|
| `SapStartsrvDown` | sapstartsrv 2 Minuten nicht erreichbar | critical |
| `SapProcessNotGreen` | ein Prozess 5 Minuten nicht GREEN | critical |
| `SapDialogWorkProcessesExhausted` | mehr als 90 % der Dialog-WPs belegt, 5 Minuten lang | warning |
| `SapDispatcherQueueBacklog` | mehr als 10 Anfragen in der DIA-Queue, 3 Minuten lang | warning |
| `SapLongRunningWorkProcess` | Dialog-WP läuft länger als 10 Minuten | warning |

---

## 10. Lab: echtes SAP-System in Docker

Das Lab nutzt die kostenlose **SAP ABAP Cloud Developer Trial** (SID `A4H`, Instanz `00`, Hostname `vhcala4hci`). Dokumentation: [SAP-docs/abap-platform-trial-image](https://github.com/SAP-docs/abap-platform-trial-image).

**Schritt 1: Tag wählen**

```bash
cd lab
cp .env.example .env
# A4H_TAG auf einen aktuellen Tag von https://hub.docker.com/r/sapse/abap-cloud-developer-trial/tags setzen
```

**Schritt 2: starten** (Lizenzbedingungen der SAP-Testversion beachten)

```bash
docker compose up        # erster Start: 10–30 Minuten
```

Das System ist bereit, wenn die Konsole meldet, dass alle Dienste gestartet sind. Zusätzlich zu den offiziellen Ports gibt die Compose-Datei `50013/50014` (sapstartsrv) frei, damit das Toolkit zugreifen kann.

**Schritt 3: Passwort für `a4hadm` setzen** (nur im Lab)

```bash
docker exec -it a4h passwd a4hadm
```

**Schritt 4: echte Daten sammeln**

```bash
A4H_ADM_PW='dein-passwort' ./lab/collect_live_data.sh
```

Ergebnis in `data/live/<Zeitstempel>/`:

| Datei | Inhalt |
|---|---|
| `sapcontrol_*.txt` | Ausgabe von `sapcontrol` direkt im Container (Referenz) |
| `soap/*.xml` | rohe SOAP-Antworten über Port 50013 |
| `health.html`, `health.json` | Health-Report |
| `work/` | Kopie des Work-Verzeichnisses |
| `triage.html` | Analyse der echten Traces |
| `os_facts.txt` | OS-Version, Speicher, Dateisysteme, Kernel-Parameter des Containers |

**Schritt 5: sauber stoppen**

```bash
docker compose stop      # SAP und HANA brauchen Zeit, stop_grace_period ist 2 h
```

**Ideen zum Üben am Lab**

- Instanz mit `sapcontrol -nr 00 -function Stop` stoppen und `sapbasis health` beobachten
- Workprozesse mit einem Langläufer-Report (SE38) belegen und die Alarme in Prometheus verfolgen
- Kernel-Version vorher/nachher mit `capture` dokumentieren
- Den Lab-Container auf einer Cloud-VM betreiben (siehe Runbook 04)

---

## 11. Runbooks

| Runbook | Inhalt |
|---|---|
| [01 – Kernel-Update](docs/runbooks/01-kernel-update.md) | Vorbereitung, Stopp, Backup, `SAPCAR`, `saproot.sh`, Start, Tests, Rollback |
| [02 – Systemkopie, Upgrade, Migration](docs/runbooks/02-system-copy-upgrade-migration.md) | Homogene/heterogene Kopie mit SWPM, Nacharbeiten (BDLS, SM37, SM59, STMS …), Upgrade mit SUM, Migration mit DMO |
| [03 – Incident-Analyse](docs/runbooks/03-incident-triage.md) | Erstaufnahme, automatische Diagnose, Entscheidungsbaum, Eskalation an SAP, Ticket-Vorlage |
| [04 – Cloud-Betrieb](docs/runbooks/04-cloud-operations.md) | Support-Notes für Azure/AWS/GCP, On-Premise vs. Cloud, Hochverfügbarkeit, Kosten, Sicherheit |

---

## 12. Konfiguration

### Linux-Preflight: [`config/linux_preflight.yaml`](config/linux_preflight.yaml)

```yaml
supported_os_ids: [sles, sles_sap, rhel]
min_cpu: 2
min_ram_gb: 16
sysctl:
  vm.max_map_count: {min: 2147483647}
  kernel.sem:       {min: [1250, 256000, 100, 8192]}
limits:
  group: sapsys
  nofile_min: 65536
hostname_max_len: 13
filesystems:
  /usr/sap: {min_free_gb: 20}
instance_nr: "00"
```

Eigene Werte pro Kunde oder Systemtyp: Datei kopieren und mit `sapbasis preflight -c kunde_x.yaml` verwenden.

### Health-Grenzwerte: `DEFAULT_THRESHOLDS` in [`sapbasis/healthcheck.py`](sapbasis/healthcheck.py)

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `dia_busy_warn_pct` / `dia_busy_crit_pct` | 70 / 90 | Auslastung Dialog-WPs in % |
| `wp_runtime_warn_s` / `wp_runtime_crit_s` | 600 / 3600 | Laufzeit eines WP in Sekunden |
| `queue_now_warn` / `queue_now_crit` | 10 / 50 | wartende Anfragen |

### Umgebungsvariablen

| Variable | Verwendung |
|---|---|
| `SAPCONTROL_PASSWORD` | Passwort für `--user` bei `health` / `capture` |
| `A4H_ADM_PW` | Passwort im Lab-Skript und in `targets.yml` (`password_env`) |
| `A4H_TAG` | Docker-Tag der SAP-Testversion (`lab/.env`) |

---

## 13. Tests und CI

```bash
pytest -v        # alle Tests
ruff check .     # Codestil
```

| Testdatei | Was getestet wird |
|---|---|
| `test_sapcontrol.py` | Portberechnung, SOAP-Parsing, Fehlerbehandlung (SOAP Fault, HTTP 401), Aufruf mit Zugangsdaten |
| `test_healthcheck.py` | Bewertung von Prozessen, Instanzen, Workprozessen, Queues, eigene Grenzwerte |
| `test_preflight_triage.py` | Swap-Tabelle, Kernel-Parameter, Hostname-Regeln, Port-Konflikte, Limits, Triage-Regeln, Verfügbarkeit, alle Ausgabeformate |
| `test_integration.py` | Ende-zu-Ende über echtes HTTP gegen `tests/mock_sapstartsrv.py`: CLI-Exit-Codes, nicht erreichbarer Host, Exporter-Metriken |

**GitHub Actions** ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) bei jedem Push:

| Job | Inhalt |
|---|---|
| Linux (Python 3.9 und 3.12) | `ruff`, `pytest`, echter Preflight auf dem GitHub-Runner (Report in der Job-Zusammenfassung und als Artefakt) |
| Ansible | Syntax-Check aller Playbooks |
| Windows | `pytest`, PSScriptAnalyzer, echter `Test-SapPreflight.ps1` auf dem Windows-Runner, `Get-SapInstanceStatus.ps1` gegen den Mock-Server (erwartet Exit-Code 2) |

---

## 14. Projektstruktur

```
sap-basis-ops-toolkit/
├── sapbasis/                     Python-Paket
│   ├── cli.py                    Befehlszeile (preflight, health, triage, capture, exporter)
│   ├── sapcontrol.py             SOAP-Client für sapstartsrv
│   ├── healthcheck.py            Bewertung der Instanzdaten
│   ├── preflight_linux.py        Linux-Prüfungen
│   ├── triage.py                 Fehlermuster und Verfügbarkeit
│   ├── exporter.py               Prometheus-Exporter
│   ├── findings.py               Ergebnismodell und Schweregrade
│   └── report.py                 Ausgabe als text / json / md / html
├── windows/
│   ├── Test-SapPreflight.ps1
│   └── Get-SapInstanceStatus.ps1
├── ansible/
│   ├── inventory.example.ini
│   └── playbooks/                linux_prepare_sap · sap_start_stop · run_toolkit_checks
├── lab/
│   ├── docker-compose.yml        SAP ABAP Trial (A4H)
│   ├── .env.example
│   └── collect_live_data.sh      sammelt echte Daten aus dem Lab
├── monitoring/                   Prometheus, Alarmregeln, Grafana, Beispiel-Targets
├── config/linux_preflight.yaml   Sollwerte mit SAP-Note-Verweisen
├── docs/
│   ├── runbooks/                 01–04
│   └── sample-reports/           echte und Beispiel-Reports
├── examples/workdir_incident/    nachgebautes Incident-Szenario
├── tests/                        Tests, Fixtures, Mock-sapstartsrv
├── .github/workflows/ci.yml
├── pyproject.toml
└── requirements.txt
```

---

## 15. Datenherkunft

| Daten | Herkunft |
|---|---|
| `docs/sample-reports/preflight_real_ubuntu_sandbox.*` | **echt**, live von einem Ubuntu-Host ausgelesen (`/proc`, `/etc`, Netzwerk-Stack) |
| CI-Artefakte (Linux und Windows) | **echt**, bei jedem Push auf GitHub-Runnern erzeugt |
| `data/live/` (nach `collect_live_data.sh`) | **echt**, aus dem laufenden SAP-System A4H |
| `tests/fixtures/*.xml` | im Antwortformat von sapstartsrv nachgebaut; mit `sapbasis capture` durch echte Mitschnitte ersetzbar |
| `examples/workdir_incident/` | nachgebautes Incident-Szenario im Format echter SAP-Traces |
| `docs/sample-reports/health_mock_busy_scenario.html` | Health-Check gegen den Mock-Server |

---

## 16. Sicherheit

- **Keine Passwörter in Dateien oder in der Kommandozeile.** Zugangsdaten nur über Umgebungsvariablen oder interaktive Eingabe.
- **HTTPS bevorzugen:** `--https` nutzt Port `5<NN>14`; `--insecure` nur im Lab.
- **Geschützte Methoden:** `service/protectedwebmethods` nicht abschwächen, sondern mit `<sid>adm` oder einem technischen Benutzer der Gruppe `sapsys` arbeiten.
- **Ports nicht öffentlich freigeben:** sapstartsrv, Dispatcher und Gateway nur im internen Netz bzw. über VPN/SSH-Tunnel.
- **Vor dem Commit prüfen:** Traces und Mitschnitte können Hostnamen, IP-Adressen und Benutzernamen enthalten. `data/live/` und `data/captures/` stehen deshalb in `.gitignore`.
- Das Toolkit liest nur Daten. Änderungen am System macht ausschließlich das Ansible-Playbook `linux_prepare_sap.yml`, und das auf Wunsch zuerst im Prüfmodus.

---

## 17. Fehlerbehebung

| Meldung | Ursache | Lösung |
|---|---|---|
| `cannot reach http://host:50013/SAPControl` | sapstartsrv läuft nicht, falsche Instanznummer oder Firewall | `sapcontrol -nr NN -function GetProcessList` auf dem Host, Port `5NN13` prüfen |
| `HTTP 401 - method is protected` | geschützte Web-Methode | `--user <sid>adm` und `SAPCONTROL_PASSWORD` setzen |
| `SOAP fault: Invalid Credentials` | falsches Passwort | Passwort prüfen; im Lab `docker exec -it a4h passwd a4hadm` |
| `No work process data` | Instanz ohne ABAP-Stack (z. B. ASCS) | Health-Check gegen die Dialog-Instanz richten |
| `sysctl: not readable` | Container ohne Zugriff auf `/proc/sys` | Preflight auf dem Host statt im Container ausführen |
| Lab startet nicht, Hostname-Fehler | Container-Hostname ist nicht `vhcala4hci` | `hostname: vhcala4hci` in der Compose-Datei beibehalten |
| Lab bricht wegen Speicher ab | zu wenig RAM für Docker | Docker mindestens 16 GB zuweisen (WSL2: `.wslconfig` mit `memory=24GB`) |

---

## 18. Roadmap

- [ ] Grafana-Dashboard als JSON mitliefern
- [ ] SAP-HANA-Prüfungen (Speicher, Backups, Log-Volumes) über `hdbsql`
- [ ] Zertifikatsablauf der PSE-Dateien direkt prüfen (`sapgenpse`)
- [ ] Terraform-Beispiel für eine SAP-Lab-VM in Azure
- [ ] Windows-Preflight zusätzlich als Python-Modul
- [ ] Echte Fixtures aus dem A4H-Lab statt nachgebauter Antworten

---

## 19. Verwandte Projekte und Quellen

- [SUSE/sap_host_exporter](https://github.com/SUSE/sap_host_exporter): produktionsreifer Prometheus-Exporter in Go für dieselbe SAPControl-Schnittstelle
- [SAP-docs/abap-platform-trial-image](https://github.com/SAP-docs/abap-platform-trial-image): Dokumentation zum Lab-System
- SAP Notes (Zugang über SAP for Me): 2369910, 2578899, 2772999, 3108316, 1597355, 1391070, 611361, 1518419, 1928533, 1656099, 2456432

---

## 20. Lizenz

[MIT](LICENSE)

SAP, SAP NetWeaver, SAP HANA und ABAP sind Marken der SAP SE. Dieses Projekt steht in keiner Verbindung zur SAP SE und wird nicht von ihr unterstützt.

---

**Autor:** <Dein Name> · [LinkedIn](https://www.linkedin.com/in/<dein-profil>) · [E-Mail](mailto:<deine-mail>)
