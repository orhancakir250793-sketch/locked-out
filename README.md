🇩🇪 **Deutsch** | [🇬🇧 English](README.en.md) | [🇫🇷 Français](README.fr.md)

# Locked Out

## Wie man ein organisationsverwaltetes Notebook souverän zurückgewinnt

### Ein vollständiger technischer Leitfaden zu BIOS-Sperren, Self-Encrypting Drives und Betriebssystem-Neuinstallation

---

*Hardware Lösung & Phreaking 101 – Band 1*

*Eine praxisorientierte Referenz für IT-Beratung, Endpoint-Security und Gerätewiederherstellung*

---

## Impressum und Lizenz

Dieses Werk dokumentiert reale technische Verfahren zur Wiederherstellung der vollen Verfügungsgewalt über ein rechtmäßig erworbenes Computersystem. Es richtet sich an IT-Fachleute, Sicherheitsforscher, Systemadministratoren und technisch versierte Endanwender.

**Lizenz für die Quellfassung (GitHub):** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) — siehe [LICENSE](LICENSE)

**Buchausgabe:** Alle Rechte der gedruckten und digitalen Buchfassung vorbehalten. Die zugrundeliegenden technischen Verfahren sind gemeinfrei; die konkrete Darstellung, Strukturierung und Formulierung dieses Werks unterliegen dem Urheberrecht.

**Haftungsausschluss:** Die in diesem Buch beschriebenen Verfahren führen zu vollständigem und unwiderruflichem Datenverlust auf dem behandelten Gerät. Der Autor übernimmt keine Haftung für Schäden, Datenverluste oder rechtliche Konsequenzen, die aus der Anwendung der beschriebenen Methoden entstehen. Die Verfahren dürfen ausschließlich auf Geräten angewendet werden, an denen der Anwender vollständige und nachweisbare Eigentumsrechte besitzt.

---

## Vorwort

Jedes Jahr wechseln Hunderttausende von Notebooks aus Unternehmen, Behörden und Bildungseinrichtungen den Besitzer. Sie werden ausgemustert, verkauft, gespendet oder an Mitarbeiter und Kursteilnehmer übergeben. Viele dieser Geräte sind erstklassige Hardware – und dennoch landen sie nicht selten im Elektroschrott, weil ihr neuer, rechtmäßiger Eigentümer sie nicht in Betrieb nehmen kann.

Der Grund ist selten ein Hardwaredefekt. Der Grund ist eine Kette von Sicherheitsmechanismen, die für den Unternehmenseinsatz vorgesehen sind und die nach der Übergabe niemand entfernt hat: gesperrte BIOS-Einstellungen, im Firmware verankerte Management-Agenten, virtualisierte Speichercontroller und hardwareverschlüsselte Festplatten.

Für jemanden ohne tiefes technisches Wissen wirkt ein solches Gerät schlicht defekt. Es lässt sich nicht zurücksetzen, es lässt sich kein neues Betriebssystem installieren, und jede Einstellung trägt den entmutigenden Hinweis "wird von Ihrer Organisation verwaltet".

Dieser Leitfaden zeigt am durchgehenden Beispiel eines realen Geräts – eines Acer TravelMate P216-51-TCO aus einer Weiterbildungseinrichtung – wie man diese Kette systematisch und legal auflöst. Es ist kein theoretisches Werk. Jeder Schritt wurde an echter Hardware durchgeführt, jeder Fehler, der dabei auftrat, ist dokumentiert, und jede Sackgasse wird benannt, damit der Leser sie vermeiden kann.

Der Anspruch ist doppelt: Der Leitfaden soll dem Praktiker eine konkrete, nachvollziehbare Schritt-für-Schritt-Anleitung an die Hand geben. Gleichzeitig soll es die zugrundeliegenden Technologien so erklären, dass der Leser das Wissen auf andere Geräte und andere Hersteller übertragen kann. Wer die Konzepte hinter Intel VMD, TCG OPAL und Absolute Persistence verstanden hat, ist nicht mehr auf eine einzelne Anleitung angewiesen, sondern kann jede vergleichbare Sperrung selbständig analysieren.

Souveränität über die eigene Hardware ist keine Selbstverständlichkeit mehr. Dieser Leitfaden ist ein Beitrag dazu, sie zurückzugewinnen.

---

## Inhaltsverzeichnis

**Teil I – Grundlagen**
1. Einleitung und Zielsetzung
2. Rechtlicher Rahmen
3. Die vier Sperrebenen im Überblick
4. Hardwarespezifikation des Beispielgeräts
5. Werkzeuge, Software und Vorbereitung

**Teil II – Die Wiederherstellung Schritt für Schritt**
6. Phase 1 – BIOS-Zugang und Supervisor-Passwort
7. Phase 2 – Absolute Persistence Module deaktivieren
8. Phase 3 – Secure Boot und Boot-Konfiguration
9. Phase 4 – Installationsmedium korrekt erstellen
10. Phase 5 – Intel VMD Controller
11. Phase 6 – OPAL Self-Encrypting Drive entsperren
12. Phase 7 – Windows-Installation und OOBE-Bypass
13. Phase 8 – Treiberinstallation und Finalisierung

**Teil III – Referenz**
14. Troubleshooting-Matrix
15. Technische Hintergründe im Detail
16. Lessons Learned
17. Glossar
18. Befehlsreferenz
19. Weiterführende Quellen

---

# Teil I – Grundlagen

## 1. Einleitung und Zielsetzung

### 1.1 Für wen dieser Leitfaden gedacht ist

Dieser Leitfaden wendet sich an drei Lesergruppen. Erstens an IT-Dienstleister und Berater, die regelmäßig mit der Aufbereitung gebrauchter Unternehmenshardware konfrontiert sind. Zweitens an Sicherheitsforscher und Systemadministratoren, die die Mechanismen moderner Endpoint-Sicherheit aus der Perspektive der Wiederherstellung verstehen möchten. Drittens an technisch versierte Endanwender, die ein rechtmäßig erworbenes, aber gesperrtes Gerät in Betrieb nehmen wollen.

### 1.2 Was dieser Leitfaden leistet

Der Leitfaden führt anhand eines durchgehenden, realen Fallbeispiels durch den vollständigen Prozess der Wiederherstellung. Es behandelt nicht nur den Erfolgspfad, sondern dokumentiert bewusst auch die Fehlversuche, da das Verständnis einer Sackgasse oft lehrreicher ist als die bloße Kenntnis der Lösung.

### 1.3 Was dieser Leitfaden nicht leistet

Dieser Leitfaden ist keine Anleitung zur Umgehung von Sicherheitsmechanismen an fremden Geräten. Es behandelt keine Verfahren, die ein gültiges BIOS-Supervisor-Passwort erraten, brechen oder durch Hardware-Manipulation des BIOS-Chips umgehen. Wo solche Verfahren existieren, werden sie der Vollständigkeit halber erwähnt, aber nicht ausgeführt, da sie auf einem eigenen Gerät schlicht nicht erforderlich sind.

---

## 2. Rechtlicher Rahmen

Die rechtliche Bewertung der hier beschriebenen Verfahren hängt vollständig vom Eigentumsverhältnis am Gerät ab.

Ist der Anwender rechtmäßiger und unbeschränkter Eigentümer des Geräts, so umfasst dieses Eigentum auch das Recht, die installierte Software zu entfernen, das Betriebssystem zu wechseln und Firmware-Einstellungen zu modifizieren. Management-Software und Verschlüsselung, die von einer früheren Organisation eingerichtet wurden, stehen diesem Recht nicht entgegen.

Anders verhält es sich bei geleasten, gemieteten oder lediglich überlassenen Geräten, bei denen das Eigentum bei der Organisation verbleibt. Hier können die beschriebenen Eingriffe vertragswidrig oder strafbar sein.

Im Zweifelsfall ist vor der Durchführung eine schriftliche Bestätigung der übergebenden Organisation einzuholen, dass das Gerät zur freien privaten Nutzung freigegeben ist. Das Beispielgerät dieses Leitfadens wurde nach Abschluss eines Kurses ausdrücklich in das Eigentum des Teilnehmers übergeben.

---

## 3. Die vier Sperrebenen im Überblick

Ein professionell provisioniertes Unternehmensnotebook ist nicht durch einen einzelnen Schutzmechanismus gesichert, sondern durch mehrere unabhängige Schichten. Diese müssen in der richtigen Reihenfolge entfernt werden, da sie aufeinander aufbauen.

**Ebene 1 – BIOS Supervisor Password.** Verhindert die Modifikation aller sicherheitsrelevanten Firmware-Einstellungen. Ohne Zugang zu dieser Ebene sind alle weiteren Eingriffe blockiert.

**Ebene 2 – Absolute Persistence Module.** Ein im BIOS verankerter Management-Agent, der eine Neuinstallation des Betriebssystems überlebt und sich selbst reaktiviert.

**Ebene 3 – Intel Volume Management Device.** Eine Speicher-Virtualisierungsschicht, die die NVMe-SSD vor dem Betriebssystem-Installer verbirgt.

**Ebene 4 – OPAL Self-Encrypting Drive.** Eine Hardware-Verschlüsselung auf dem SSD-Controller, die das Laufwerk vollständig unzugänglich macht.

Die Reihenfolge ist nicht beliebig. Ohne BIOS-Zugang (Ebene 1) lässt sich weder Absolute Persistence noch VMD ändern. Ohne entfernte OPAL-Sperre (Ebene 4) bleibt die SSD auch nach Lösung des VMD-Problems unsichtbar.

---

## 4. Hardwarespezifikation des Beispielgeräts

| Komponente | Spezifikation |
|---|---|
| Modell | Acer TravelMate P216-51-TCO |
| BIOS-Version | Insyde Corp. V1.20 |
| Prozessor | Intel Core i5-1335U, 13. Generation (Raptor Lake-U) |
| Arbeitsspeicher | 16 GB |
| Speicher | WD PC SN740 NVMe SED, 512 GB, M.2 2280 |
| Architektur | x86_64, 64-Bit |
| TPM | TPM 2.0, vorhanden und aktiviert |
| Sicherheitstechnologien | Intel VMD, TCG OPAL 2.0, Absolute Persistence, Secure Boot, UEFI |

Diese Konfiguration ist repräsentativ für die Generation von Unternehmensnotebooks, die seit etwa 2022 ausgeliefert wird. Die behandelten Technologien finden sich in vergleichbarer Form bei Lenovo ThinkPad, Dell Latitude und HP EliteBook.

---

## 5. Werkzeuge, Software und Vorbereitung

### 5.1 Benötigte Hardware

Das zu entsperrende Notebook bildet den Mittelpunkt. Daneben wird ein zweites, voll funktionsfähiges Windows-Gerät benötigt, um Installationsmedien zu erstellen und Treiber herunterzuladen. Mindestens drei USB-Sticks mit jeweils 8 GB oder mehr sind erforderlich: einer für das Windows-Installationsmedium, einer für Treiberpakete und einer für ein Linux-Live-System. Ein Kreuzschlitzschraubendreher wird benötigt, um das Boden-Cover zu öffnen und die SSD zur Identifikation des PSID auszulesen. Ein Smartphone zur fotografischen Dokumentation ist dringend zu empfehlen, da sich BIOS-Bildschirme nicht per Screenshot festhalten lassen.

### 5.2 Benötigte Software

Auf dem Zweitgerät werden folgende Programme installiert beziehungsweise heruntergeladen: Rufus zur Erstellung bootfähiger USB-Medien, das Microsoft Media Creation Tool als zuverlässige Quelle für eine Windows-ISO, eine Ubuntu-22.04-LTS-Desktop-ISO für das Live-System sowie optional 7-Zip zum Entpacken von Treiberarchiven.

### 5.3 Wissensvoraussetzungen

Der Leser sollte mit der Navigation im BIOS vertraut sein, grundlegende Erfahrung mit der Linux-Kommandozeile mitbringen und die Konzepte von Partitionierung und Dateisystemen verstehen. Wo spezifisches Wissen erforderlich ist, wird es im Glossar (Kapitel 17) erläutert.

---

# Teil II – Die Wiederherstellung Schritt für Schritt

## 6. Phase 1 – BIOS-Zugang und Supervisor-Passwort

### 6.1 Erste BIOS-Inspektion

Das Notebook wird ausgeschaltet und anschließend eingeschaltet. Während des Power-On-Self-Test wird wiederholt die Taste F2 gedrückt, bis das BIOS-Setup erscheint. Das BIOS dieser Acer-Modellreihe gliedert sich in die Tabs Information, Main, Advanced, Security, Boot und Exit.

### 6.2 Diagnose der Sperrung

Der Security-Tab offenbart den Kern des Problems:

```
Set Supervisor Password:    [aktiviert]
Change Supervisor Password: [N/A]
Set HDD0(OPAL) Password:    [aktiviert]
```

Da ein Supervisor-Passwort gesetzt ist, sind alle abhängigen Optionen gesperrt. Secure Boot, Absolute Persistence und weitere Einstellungen lassen sich nicht ändern.

### 6.3 Lösung – Eigenes Supervisor-Passwort setzen

Der entscheidende und zugleich überraschend einfache Schritt: Viele BIOS-Implementierungen erlauben es, das bestehende Supervisor-Passwort durch das Setzen eines eigenen Passworts zu überschreiben, sofern man physischen Zugang zum Gerät hat. Dies ist kein Sicherheitsbruch, sondern ein vom Hersteller vorgesehenes Verhalten für den rechtmäßigen Besitzer.

Im Security-Tab wird der Eintrag "Set Supervisor Password" angewählt, ein neues eigenes Passwort vergeben und bestätigt. Nach dem Speichern mit F10 und einem erneuten BIOS-Aufruf mit dem neuen Passwort sind sämtliche zuvor gesperrten Optionen freigeschaltet.

### 6.4 Verifikation

Nach erfolgreichem Setzen erscheinen die zuvor gesperrten Einträge als editierbar. Das Gerät hat damit die erste Sperrebene verloren.

> **Praxishinweis:** Falls die Option "Absolute Persistence Module" auch nach dem Setzen des Passworts ausgegraut bleibt, wurde das BIOS-Passwort nicht korrekt überschrieben. In diesem Fall den Vorgang wiederholen und sicherstellen, dass das neue Passwort tatsächlich aktiv ist.

---

## 7. Phase 2 – Absolute Persistence Module deaktivieren

### 7.1 Hintergrund

Das Absolute Persistence Module, historisch unter dem Namen Computrace bekannt, ist eine im BIOS-Firmware verankerte Anti-Theft- und Management-Technologie. Ihr Agent ist so tief im System verankert, dass er eine vollständige Neuinstallation des Betriebssystems übersteht und sich beim nächsten Start automatisch wieder einnistet.

Solange dieses Modul aktiv ist, kann das Gerät nicht vollständig von der ursprünglichen Organisation entkoppelt werden.

### 7.2 Deaktivierung

Im Security-Tab wird der Eintrag "Absolute Persistence Module" gesucht. Der Standardwert auf einem provisionierten Gerät lautet typischerweise "Enabled".

```
Absolute Persistence Module:   Enabled  →  Disabled
```

Die Einstellung wird auf "Disabled" gesetzt und mit F10 gespeichert. Dieser Schritt ist permanent.

> **Praxishinweis:** Die Deaktivierung sollte vor allen weiteren Schritten erfolgen. Wird Absolute Persistence erst nach der Betriebssystem-Installation deaktiviert, kann der Agent in der Zwischenzeit bereits Konfigurationen vorgenommen haben.

---

## 8. Phase 3 – Secure Boot und Boot-Konfiguration

### 8.1 Secure Boot Status

Im Boot-Tab wird der Status von Secure Boot geprüft. Auf provisionierten Geräten ist dieser typischerweise aktiviert, was das Booten von nicht signierten USB-Medien verhindert.

### 8.2 Konfiguration

Für die Neuinstallation von einem benutzerdefinierten Medium wird Secure Boot temporär deaktiviert. Im Boot-Tab wird der entsprechende Toggle ausgeschaltet. Bei Bedarf kann im Security-Tab zusätzlich "Erase all Secure Boot Settings" ausgeführt werden. Der Boot Mode verbleibt auf UEFI. Das F12-Boot-Menü wird im Main-Tab aktiviert, um ad hoc von USB booten zu können.

### 8.3 Warnung vor einem typischen Fehler

Wird Secure Boot deaktiviert, während noch das ursprüngliche, organisationsverwaltete Windows installiert ist, kann beim nächsten Start ein Bluescreen mit dem Stillstandcode "INACCESSIBLE BOOT DEVICE" erscheinen. Ursache ist, dass die bestehende Installation auf eine bestimmte Boot-Konfiguration angewiesen ist. Da das ursprüngliche Betriebssystem ohnehin entfernt werden soll, ist dies kein Problem; man bootet einfach direkt vom USB-Installationsmedium weiter.

---

## 9. Phase 4 – Installationsmedium korrekt erstellen

### 9.1 Ein häufiger und folgenreicher Fehler

Der naheliegende, aber falsche Ansatz besteht darin, eine ISO-Datei einfach auf einen USB-Stick zu kopieren. Das resultierende Medium ist nicht bootfähig. Beim Boot-Versuch erscheint eine Fehlermeldung der Art:

```
[FAIL] Load failure: [26] Security Violation
```

Eine ISO ist ein Disk-Image und muss korrekt auf den Stick geschrieben werden, sodass eine bootfähige Partitionsstruktur entsteht.

### 9.2 Korrekte Erstellung mit Rufus

Auf dem Zweitgerät wird Rufus gestartet. Der USB-Stick wird ausgewählt, die ISO über die Schaltfläche AUSWAHL geladen und folgende Einstellungen verwendet:

```
Image-Eigenschaft:    Standard-Windows-Installation
Partitionsschema:     GPT
Zielsystem:           UEFI (ohne CSM)
Dateisystem:          NTFS
```

Nach Klick auf START wird das Medium erstellt.

### 9.3 Die Wahl der ISO-Quelle

Dies ist ein subtiler, aber folgenreicher Punkt. Bestimmte sehr aktuelle Windows-Builds – beobachtet wurde dies bei Windows 10 Build 19045.6937 sowie bei Windows 11 24H2 – erzwingen während der Ersteinrichtung eine Internetverbindung und ein Microsoft-Konto. In Kombination mit den Treiberproblemen dieser Hardware führt das zu einer schwer durchbrechbaren Endlosschleife.

Die zuverlässigste Quelle ist das offizielle Microsoft Media Creation Tool. Es lädt eine kompatible, stabile Version, die sich ohne erzwungene Online-Anmeldung einrichten lässt. Diese Empfehlung ergibt sich unmittelbar aus den im Verlauf dieses Projekts gemachten Erfahrungen.

---

## 10. Phase 5 – Intel VMD Controller

### 10.1 Das Symptom

Beim Erreichen des Installer-Bildschirms "Wo möchten Sie Windows installieren?" zeigt sich eine leere Laufwerksliste. Eine Eingabeaufforderung, geöffnet mit Shift + F10, und die Befehlssequenz `diskpart` gefolgt von `list disk`, bestätigt: Nur die angeschlossenen USB-Sticks werden erkannt, die interne NVMe-SSD fehlt vollständig.

### 10.2 Die Ursache

Intel-Prozessoren ab der 11. Generation nutzen die Volume-Management-Device-Technologie. Sie routet NVMe-Zugriffe durch einen vom Chipsatz verwalteten Controller. Ohne den passenden Intel-Rapid-Storage-Technology-Treiber bleibt die SSD für den Installer unsichtbar.

### 10.3 Lösungsweg A – VMD-Treiber laden

Der Intel-RST-VMD-Treiber wird von der Intel-Support-Seite heruntergeladen (Paket "F6flpy-x64 Intel VMD"). Liegt das Paket als ausführbare Datei vor, wird es mit 7-Zip entpackt, bis die INF-Dateien sichtbar sind. Diese werden auf einen separaten USB-Stick kopiert.

Während der Windows-Installation wird "Treiber laden" gewählt und exakt in den Unterordner navigiert, der die INF-Dateien enthält. Ein zentraler Stolperstein: Windows durchsucht Unterordner nicht rekursiv. Es muss der innerste Ordner direkt ausgewählt werden. Nach erfolgreicher Erkennung erscheint der Treiber unter einer Bezeichnung wie "Intel RST VMD Managed Controller 09AB".

### 10.4 Lösungsweg B – VMD im BIOS deaktivieren

Der robustere Weg führt über das BIOS. Die Option "VMD Controller" findet sich – und dies ist eine wesentliche Erkenntnis dieses Projekts – nicht im Advanced-Tab, wo man sie zunächst vermutet, sondern im Main-Tab. Bei manchen BIOS-Versionen wird sie erst nach Drücken von Strg + S sichtbar.

```
VMD Controller:   Enabled  →  Disabled
```

Nach der Deaktivierung erscheint die SSD direkt im Installer, ohne dass ein Treiber geladen werden muss.

> **Wichtige Nebenwirkung:** Wird Windows mit aktivem VMD und geladenem Treiber installiert, bootet es ohne VMD nicht mehr. Die Entscheidung zwischen Treiberweg und Deaktivierung muss daher vor der Installation getroffen werden.

### 10.5 Erfahrung aus diesem Projekt

Im konkreten Fall führte selbst der erfolgreich geladene VMD-Treiber nicht zur Anzeige der SSD. Dies war das entscheidende Indiz dafür, dass eine weitere, tieferliegende Sperre existierte: die OPAL-Verschlüsselung.

---

## 11. Phase 6 – OPAL Self-Encrypting Drive entsperren

### 11.1 Diagnose

Bleibt die SSD auch nach Lösung des VMD-Problems in `diskpart` unsichtbar, liegt mit hoher Wahrscheinlichkeit eine aktive OPAL-Hardwareverschlüsselung vor. Die SSD ist dann auf Controller-Ebene gesperrt und für jedes Betriebssystem unzugänglich.

### 11.2 Verifikation

Im BIOS bestätigt der Security-Tab den Verdacht:

```
Set HDD0(OPAL) Password:    [aktiviert]
Revert HDD0(OPAL) Device:   [Enter]
```

Das Vorhandensein einer Revert-Option für ein OPAL-Gerät belegt eine OPAL-fähige, verschlüsselte SSD.

### 11.3 Das Konzept des PSID Revert

Jede dem TCG-OPAL-2.0-Standard entsprechende SSD trägt einen Physical Security ID, einen 32-stelligen alphanumerischen Code, der physisch auf dem SSD-Aufkleber aufgedruckt ist. Mit diesem Code lässt sich die SSD auf Werkszustand zurücksetzen, ohne das Verschlüsselungspasswort zu kennen. Der Vorgang generiert einen neuen kryptografischen Schlüssel und macht damit alle bisherigen Daten unwiederbringlich unzugänglich – eine Form der sicheren Sofortlöschung, die als Cryptographic Erase bezeichnet wird.

### 11.4 PSID identifizieren

Das Notebook wird ausgeschaltet und vom Strom getrennt. Nach Abschrauben des Boden-Covers wird die NVMe-SSD im M.2-Slot freigelegt. Der Aufkleber wird hochauflösend fotografiert und der PSID notiert.

Beispiel:

```
SSD:  WD PC SN740 NVMe SSD SED 512GB
PSID: 04366292729678593939797930064536
```

> **Kritischer Hinweis:** Der Code muss exakt abgelesen werden. Verwechslungen zwischen 0 und O, 6 und B, 5 und S oder 1 und I führen unweigerlich zu einem `NOT_AUTHORIZED`-Fehler. Im dokumentierten Projekt wurde der Revert beim ersten Versuch genau deshalb abgewiesen – der letzte Block war als 556 statt korrekt als 536 abgelesen worden.

Nach dem Ablesen wird die SSD wieder eingesetzt und das Gerät verschlossen.

### 11.5 Ubuntu Live USB vorbereiten

Da Windows die SSD nicht ansprechen kann, wird ein Linux-Live-System zur Ausführung des PSID-Reverts verwendet. Auf dem Zweitgerät wird eine Ubuntu-22.04-LTS-Desktop-ISO heruntergeladen und mit Rufus (GPT, UEFI) auf einen USB-Stick geschrieben.

### 11.6 Ubuntu Live booten

Der Ubuntu-Stick wird am Acer eingesteckt. Nach dem Einschalten und Drücken von F12 wird der Stick ausgewählt und im Boot-Menü "Try Ubuntu" gewählt, nicht "Install".

### 11.7 SSD-Erkennung prüfen

Im Terminal wird geprüft, ob Linux die SSD sieht:

```bash
sudo fdisk -l
```

Erscheint ein Eintrag der Form `/dev/nvme0n1` mit dem Modellnamen der SSD, ist das Laufwerk trotz aktiver OPAL-Verschlüsselung erreichbar – die Voraussetzung für den Revert.

### 11.8 sedutil beschaffen

Das Live-Ubuntu verfügt nicht über ein vollständiges Paket-Repository. sedutil wird daher als vorkompilierte Binary geladen:

```bash
wget https://github.com/Drive-Trust-Alliance/exec/raw/master/sedutil_LINUX.tgz
```

### 11.9 sedutil entpacken

```bash
tar -xzf sedutil_LINUX.tgz
cd sedutil/Release_x86_64
ls
```

Im Zielordner findet sich die Binary `sedutil-cli`.

### 11.10 Status abfragen

```bash
sudo ./sedutil-cli --query /dev/nvme0n1
```

Die Ausgabe bestätigt die OPAL-2.0-Fähigkeit und den Sperrzustand.

### 11.11 PSID Revert ausführen

```bash
sudo ./sedutil-cli --PSIDrevert 04366292729678593939797930064536 /dev/nvme0n1
```

### 11.12 Erfolgsbestätigung

Bei Erfolg lautet die Ausgabe:

```
revertTper completed successfully
```

Erscheint stattdessen `NOT_AUTHORIZED` in Verbindung mit `Session start failed rc = 1`, wurde der PSID falsch abgelesen. Der Aufkleber ist erneut hochauflösend zu prüfen.

### 11.13 Resultat

Nach erfolgreichem Revert ist die SSD vollständig entschlüsselt, auf Werkszustand zurückgesetzt, frei von OPAL-Sperren und bereit für eine reguläre Betriebssystem-Installation. Sämtliche zuvor vorhandenen Daten sind unwiederbringlich gelöscht.

---

## 12. Phase 7 – Windows-Installation und OOBE-Bypass

### 12.1 Installation starten

Der Ubuntu-Stick wird entfernt, der Windows-Installations-Stick eingesteckt. Nach Neustart und F12 wird das Windows-Medium gewählt.

### 12.2 Ablauf

Bei deaktiviertem VMD erscheint die SSD nun direkt. Die Installation folgt dem Standardpfad: Sprachauswahl, "Jetzt installieren", "Ich habe keinen Produktschlüssel", Auswahl der Edition (Windows 10 Pro), benutzerdefinierte Installation, Löschen aller vorhandenen Partitionen auf der internen SSD und Installation auf den freigewordenen Speicher. Es folgen mehrere automatische Neustarts.

### 12.3 Die OOBE-Schleife

Nach Abschluss der eigentlichen Installation beginnt die Out-of-Box Experience. Hier kann eine Endlosschleife auftreten:

```
"Warum wurde mein PC neu gestartet?"
```

Jeder Klick auf "Weiter" führt zu einem erneuten Neustart mit identischer Meldung. Ursache ist der Versuch, während der Einrichtung Updates oder eine Online-Anmeldung zu erzwingen.

### 12.4 Bypass-Strategien

Mehrere Ansätze stehen zur Verfügung, in der Praxis in dieser Reihenfolge zu probieren.

**Netzwerk physisch trennen.** Das LAN-Kabel wird abgezogen, der Rechner neu gestartet. Ohne Internet kann die Update-Schleife oft nicht greifen.

**Netzwerkschnittstelle per Befehl deaktivieren.** Mit Shift + F10 wird die Eingabeaufforderung geöffnet:

```cmd
netsh interface set interface name="Ethernet" admin=disable
```

**Registry-Bypass.** Ebenfalls über die Eingabeaufforderung:

```cmd
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
shutdown /r /t 0
```

**Microsoft-Konto-Trick.** Wird dennoch ein Konto verlangt, kann ein bewusst ungültiges Konto (etwa eine offensichtlich falsche E-Mail-Adresse mit beliebigem Passwort) die Anmeldung scheitern lassen, woraufhin Windows das Anlegen eines lokalen Kontos anbietet.

**Wechsel des Installationsmediums.** Greift keiner der Bypässe, ist der Wechsel zur offiziellen Media-Creation-Tool-ISO die zuverlässigste Lösung. Im dokumentierten Projekt war genau dies der entscheidende Schritt: Die ursprünglich verwendete ISO ließ keinen Bypass zu, die Media-Creation-Tool-Version installierte sich anschließend ohne erzwungene Online-Anmeldung.

### 12.5 Lokales Konto einrichten

Nach erfolgreichem Bypass wird ein lokales Konto mit einem Benutzernamen ohne Sonderzeichen angelegt. Die Datenschutz-Einstellungen werden nach Wunsch konfiguriert.

---

## 13. Phase 8 – Treiberinstallation und Finalisierung

### 13.1 Erste Bestandsaufnahme

Nach dem ersten Login wird der Geräte-Manager geöffnet (Windows + X, Geräte-Manager). Typischerweise zeigen sich mehrere Einträge unter "Andere Geräte" mit gelbem Ausrufezeichen, darunter ein "Netzwerkcontroller" – der noch nicht installierte WLAN-Adapter. Der kabelgebundene Netzwerkadapter (Realtek PCIe GbE) funktioniert in der Regel bereits.

### 13.2 Treiber über Windows Update

Mit angeschlossenem LAN-Kabel wird unter Einstellungen, Update und Sicherheit, Windows Update nach Updates gesucht. Unter "Optionale Updates anzeigen" finden sich Treiberupdates. Das Intel-Corporation-Driver-Update enthält in der Regel den WLAN-Treiber und sollte installiert werden. DTS-Audiokomponenten sind optional, ein angebotenes Firmware-Update wird zunächst zurückgestellt.

### 13.3 WLAN aktivieren

Nach Treiberinstallation und Neustart erscheint der WLAN-Adapter (Intel Wi-Fi 6E AX211) im Geräte-Manager unter Netzwerkadapter und kann bei Bedarf per Rechtsklick aktiviert werden. Im dokumentierten Projekt genügte bereits das erste Treiberupdate, um die WLAN-Funktion herzustellen.

### 13.4 Vollständige Treiberausstattung

Für volle Funktionalität – Fingerprint-Sensor, Kamera, erweiterte Touchpad-Funktionen – wird das komplette Treiberpaket von der Acer-Support-Seite unter Angabe der Modellnummer heruntergeladen.

### 13.5 Aktivierung

Die im UEFI verankerte OEM-Lizenz aktiviert sich nach Internetverbindung in der Regel automatisch.

### 13.6 Hinweis zum Support-Ende

Windows 10 hat seinen Mainstream-Support verloren. Auf dem Update-Bildschirm erscheint ein entsprechender Warnhinweis. Die Funktionalität ist nicht eingeschränkt, das System erhält jedoch keine Sicherheitsupdates mehr. Für längerfristigen Einsatz empfiehlt sich ein kostenloses Upgrade auf Windows 11, für das die Hardware dieses Geräts die Voraussetzungen erfüllt.

---

# Teil III – Referenz

## 14. Troubleshooting-Matrix

| Symptom | Wahrscheinliche Ursache | Lösung |
|---|---|---|
| BIOS lässt keine Änderungen zu | Supervisor-Passwort aktiv | Eigenes Supervisor-Passwort setzen (Kap. 6) |
| USB-Stick nicht bootfähig | ISO direkt kopiert | Mit Rufus neu erstellen (Kap. 9) |
| Security Violation beim Boot | Secure Boot aktiv | Secure Boot deaktivieren (Kap. 8) |
| INACCESSIBLE BOOT DEVICE | Boot-Konfiguration inkonsistent | Direkt von USB booten oder Secure Boot zurücksetzen |
| SSD im Installer unsichtbar | VMD aktiv ohne Treiber | VMD-Treiber laden oder VMD deaktivieren (Kap. 10) |
| SSD trotz VMD-Lösung unsichtbar | OPAL-Verschlüsselung aktiv | PSID Revert (Kap. 11) |
| NOT_AUTHORIZED beim Revert | PSID falsch abgelesen | Aufkleber erneut hochauflösend prüfen |
| OOBE-Endlosschleife | Erzwungene Online-Anmeldung | Netzwerk trennen, Bypass, anderes ISO (Kap. 12) |
| "Einen Moment bitte" über 30 Min | Erfolglose Updateversuche | Hard Reset, Internet während OOBE trennen |
| WLAN-Adapter fehlt | Treiber nicht installiert | Optionale Updates oder Acer-Treiber (Kap. 13) |

---

## 15. Technische Hintergründe im Detail

### 15.1 Intel Volume Management Device

VMD wurde mit der 11. Intel-Generation eingeführt und bündelt NVMe-Geräte unter einem virtuellen Controller. Die Technologie ermöglicht optimierte Stromverwaltung, RAID ohne dedizierte Hardware und Hot-Swap-Fähigkeit. Der Preis dieser Vorteile ist die Abhängigkeit vom IRST-Treiber: Ohne ihn bleibt der dahinterliegende Speicher dem Betriebssystem verborgen. Für eine reine Einzel-SSD ohne RAID-Bedarf ist die Deaktivierung von VMD die einfachste Lösung und mit keinerlei praktischen Nachteilen verbunden.

### 15.2 TCG OPAL 2.0 und Self-Encrypting Drives

Der OPAL-2.0-Standard der Trusted Computing Group definiert Hardware-Verschlüsselung direkt auf dem SSD-Controller. Alle Daten werden mit AES-256 verschlüsselt geschrieben; der Schlüssel verbleibt im Controller. Bemerkenswert ist, dass die Verschlüsselung stets aktiv ist, auch ohne gesetztes Passwort. Ein Passwort schützt lediglich den Zugriff auf den Schlüssel. Der PSID-Revert generiert einen neuen Schlüssel und macht damit alle bisherigen Daten in Sekunden kryptografisch unzugänglich. Dieses Verfahren ist zugleich die schnellste und sicherste Methode der Datenvernichtung, die moderne SSDs bieten.

### 15.3 Absolute Persistence und Computrace

Absolute Software bietet eine Endpoint-Management- und Anti-Theft-Lösung, deren Agent im BIOS verankert ist. Beim Start eines Betriebssystems wird der Agent über einen Persistence-Mechanismus selbsttätig wieder eingespielt, selbst nach vollständiger Neuinstallation. Die Deaktivierung im BIOS ist daher der einzige zuverlässige Weg, das Gerät von dieser Verwaltung zu lösen.

### 15.4 Microsoft Deployment Toolkit und der MININT-Hostname

Der Hostname nach dem Schema MININT-xxxxxx ist ein charakteristisches Artefakt einer Bereitstellung über das Microsoft Deployment Toolkit. Microsoft vergibt diesen Standardnamen während der Provisionierung; er wird normalerweise nach Abschluss durch den endgültigen Namen ersetzt. Verbleibt er, deutet dies auf eine spezifische Deployment-Konfiguration hin.

### 15.5 Windows OOBE und die Internet-Pflicht

Seit Windows 11 22H2 und neueren Windows-10-Builds erzwingen bestimmte Editionen während der Ersteinrichtung eine Internetverbindung und ein Microsoft-Konto. Diese Anforderung lässt sich nur über die in Kapitel 12 dokumentierten Verfahren umgehen. Offizielle Media-Creation-Tool-Abbilder verhalten sich hier nachsichtiger und erlauben in der Regel lokale Konten ohne Zusatzaufwand.

---

## 16. Lessons Learned

Die wichtigste Erkenntnis dieses Projekts ist die Bedeutung der Reihenfolge. Die vier Sperrebenen bauen aufeinander auf; wer sie in falscher Reihenfolge angeht, scheitert an unsichtbaren Abhängigkeiten. Erst BIOS-Zugang, dann Firmware-Management, dann Speichercontroller, dann SSD-Verschlüsselung.

Eine zweite Erkenntnis betrifft die Unverzichtbarkeit physischer Werkzeuge. Der PSID kann ausschließlich durch Öffnen des Geräts und Ablesen vom SSD-Aufkleber gewonnen werden. Kein Software-Tool kann ihn auslesen. Wer das Gerät nicht öffnen kann oder will, stößt an dieser Stelle an eine harte Grenze.

Drittens hat sich gezeigt, dass die Wahl des Installationsmediums kein Detail ist. Inoffizielle oder sehr aktuelle ISO-Abbilder verursachen OOBE-Probleme, die bei offiziellen Media-Creation-Tool-Versionen nicht auftreten. Dieser scheinbar nebensächliche Unterschied kann den Unterschied zwischen einer halben Stunde und einem ganzen Abend ausmachen.

Viertens erweist sich Linux Live als universelles Diagnose- und Eingriffswerkzeug. Wenn Windows ein Gerät nicht erkennt, lohnt sich stets der Versuch mit einem Live-Linux, das eigene Treiber mitbringt und oft Hardware ansprechen kann, die Windows verbirgt.

Fünftens ist die fotografische Dokumentation jedes Schritts von erheblichem Wert – für die spätere Fehlersuche, für Rückfragen und nicht zuletzt für die Erstellung einer Anleitung wie dieser. BIOS-Bildschirme lassen sich nicht per Screenshot festhalten; das Smartphone ist hier das wichtigste Werkzeug.

Schließlich gehört Geduld zur Methode. Einzelne Schritte dauern länger als erwartet. Vorschnelles Abbrechen führt zu Datenkorruption oder erneuter Schleife. Eine realistische Zeitplanung von mehreren Stunden ist keine Übertreibung, sondern Voraussetzung für ein sauberes Ergebnis.

---

## 17. Glossar

**AES-256.** Advanced Encryption Standard mit 256 Bit Schlüssellänge. Symmetrisches Verschlüsselungsverfahren, das bei OPAL-SSDs zur Hardware-Verschlüsselung der Nutzdaten eingesetzt wird.

**AHCI.** Advanced Host Controller Interface. Ein Standard zur Ansteuerung von SATA-Speichergeräten. Historische Alternative zum RAID/VMD-Modus, bei modernen NVMe-Geräten weitgehend abgelöst.

**Absolute Persistence.** Eine im BIOS verankerte Management- und Anti-Theft-Technologie von Absolute Software, vormals Computrace. Übersteht Betriebssystem-Neuinstallationen.

**BIOS.** Basic Input/Output System. Im weiteren Sinne die Firmware, die nach dem Einschalten die Hardware initialisiert und den Bootvorgang startet. Bei modernen Geräten technisch ein UEFI.

**Boot Mode.** Die Betriebsart, in der die Firmware das Betriebssystem startet. Moderne Geräte nutzen UEFI; der ältere Legacy- oder CSM-Modus emuliert ein klassisches BIOS.

**Bootfähiges Medium.** Ein Datenträger mit einer Partitionsstruktur, von der die Firmware ein Betriebssystem oder einen Installer starten kann. Entsteht nicht durch einfaches Kopieren einer ISO, sondern durch korrektes Schreiben mit einem Werkzeug wie Rufus.

**Computrace.** Historischer Name der heute als Absolute Persistence bezeichneten Technologie.

**Cryptographic Erase.** Sichere Sofortlöschung durch Vernichtung des Verschlüsselungsschlüssels. Macht hardwareverschlüsselte Daten in Sekunden unzugänglich, ohne sie physisch überschreiben zu müssen.

**CSM.** Compatibility Support Module. Eine UEFI-Funktion, die das Booten im klassischen BIOS-Modus ermöglicht. Für moderne UEFI-Installationen deaktiviert.

**DISM.** Deployment Image Servicing and Management. Ein Windows-Kommandozeilenwerkzeug, mit dem unter anderem Treiber in ein Windows-Abbild eingebettet werden können.

**diskpart.** Ein Windows-Kommandozeilenwerkzeug zur Verwaltung von Datenträgern und Partitionen. Im Installer über Shift + F10 erreichbar.

**DXA.** Eine Maßeinheit in der Office-Dokumentenformatierung, 1440 DXA entsprechen einem Zoll. Für den Endanwender dieses Leitfadens nicht relevant, hier nur der Vollständigkeit halber.

**F6flpy.** Historische Bezeichnung für ein Treiberpaket, das während der Windows-Installation manuell geladen wird. Der Name stammt von der Taste F6 älterer Windows-Installer.

**Firmware.** Software, die fest in einem Hardwarebaustein gespeichert ist und dessen grundlegende Funktion steuert. BIOS und SSD-Controller-Software sind Beispiele.

**GPT.** GUID Partition Table. Moderne Partitionierungsstruktur, Voraussetzung für UEFI-Boot. Löst die ältere MBR-Struktur ab.

**Hostname.** Der Netzwerkname eines Computers. Ein MININT-Hostname deutet auf eine MDT-Provisionierung hin.

**IRST.** Intel Rapid Storage Technology. Der Treiber, der die Ansteuerung von Speichergeräten hinter dem VMD-Controller ermöglicht.

**ISO.** Ein Disk-Image-Dateiformat, das den vollständigen Inhalt eines optischen Datenträgers oder Installationsmediums enthält. Muss korrekt auf ein bootfähiges Medium geschrieben werden.

**Live-System.** Ein Betriebssystem, das vollständig von einem USB-Stick läuft, ohne installiert zu werden. Ubuntu Live wird in diesem Leitfaden für den PSID-Revert genutzt.

**M.2.** Ein Formfaktor und Steckplatzstandard für SSDs. Die Bezeichnung 2280 gibt die Maße in Millimetern an (22 mm breit, 80 mm lang).

**MBR.** Master Boot Record. Ältere Partitionierungsstruktur, durch GPT abgelöst.

**MDT.** Microsoft Deployment Toolkit. Ein Werkzeug zur automatisierten Bereitstellung von Windows-Installationen in Organisationen.

**NVMe.** Non-Volatile Memory Express. Ein Hochgeschwindigkeits-Protokoll für SSDs, die direkt über PCIe angebunden sind.

**OEM-Lizenz.** Eine an die Hardware gebundene Betriebssystem-Lizenz, im UEFI hinterlegt. Aktiviert sich nach Neuinstallation automatisch.

**OOBE.** Out-of-Box Experience. Die Ersteinrichtungsphase von Windows nach Abschluss der eigentlichen Installation.

**OPAL.** Ein Standard der Trusted Computing Group für Self-Encrypting Drives. Definiert die hardwareseitige Verschlüsselung auf dem SSD-Controller.

**PCIe.** Peripheral Component Interconnect Express. Ein Hochgeschwindigkeits-Bus, über den unter anderem NVMe-SSDs angebunden sind.

**POST.** Power-On Self-Test. Der Selbsttest der Hardware unmittelbar nach dem Einschalten, während dessen das BIOS aufgerufen werden kann.

**PSID.** Physical Security ID. Ein 32-stelliger Code auf dem SSD-Aufkleber, mit dem eine OPAL-SSD ohne Passwort auf Werkszustand zurückgesetzt werden kann.

**RAID.** Redundant Array of Independent Disks. Ein Verfahren zur Bündelung mehrerer Laufwerke. VMD ermöglicht RAID ohne dedizierte Hardware.

**Revert.** Im OPAL-Kontext das Zurücksetzen einer SSD auf den unverschlüsselten Werkszustand, ausgelöst durch den PSID.

**Rufus.** Ein Werkzeug zur Erstellung bootfähiger USB-Medien aus ISO-Dateien.

**SATA.** Serial ATA. Eine ältere Schnittstelle für Speichergeräte, langsamer als NVMe.

**sedutil.** Ein Open-Source-Kommandozeilenwerkzeug zur Verwaltung von OPAL-SSDs, einschließlich des PSID-Reverts.

**Secure Boot.** Eine UEFI-Funktion, die nur signierte Boot-Medien zulässt. Muss für die Installation von benutzerdefinierten Medien temporär deaktiviert werden.

**SED.** Self-Encrypting Drive. Eine SSD mit hardwareseitiger Verschlüsselung, typischerweise nach OPAL-Standard.

**Supervisor Password.** Das höchste BIOS-Passwort, das alle Einstellungen schützt. Für den rechtmäßigen Besitzer durch ein eigenes Passwort überschreibbar.

**TCG.** Trusted Computing Group. Das Gremium, das unter anderem den OPAL-Standard definiert.

**TPM.** Trusted Platform Module. Ein Sicherheits-Chip zur Speicherung kryptografischer Schlüssel. Voraussetzung für Windows 11 und für BitLocker.

**UEFI.** Unified Extensible Firmware Interface. Der moderne Nachfolger des klassischen BIOS.

**VMD.** Volume Management Device. Eine Intel-Technologie zur Virtualisierung des Speichercontrollers, die NVMe-SSDs ohne passenden Treiber vor dem Betriebssystem verbirgt.

---

## 18. Befehlsreferenz

### Linux (Ubuntu Live)

```bash
# Speichermedien auflisten
sudo fdisk -l

# sedutil herunterladen
wget https://github.com/Drive-Trust-Alliance/exec/raw/master/sedutil_LINUX.tgz

# Entpacken und in das Binärverzeichnis wechseln
tar -xzf sedutil_LINUX.tgz
cd sedutil/Release_x86_64

# OPAL-Status der SSD abfragen
sudo ./sedutil-cli --query /dev/nvme0n1

# PSID Revert ausführen (PSID durch eigenen Code ersetzen)
sudo ./sedutil-cli --PSIDrevert <PSID> /dev/nvme0n1
```

### Windows OOBE (erreichbar über Shift + F10)

```cmd
:: Netzwerkschnittstelle deaktivieren
netsh interface set interface name="Ethernet" admin=disable

:: OOBE-Netzwerkflow beenden
taskkill /F /IM oobenetworkconnectionflow.exe

:: Registry-Bypass für die Internet-Pflicht
reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f

:: Sofortiger Neustart
shutdown /r /t 0

:: SSD-Erkennung prüfen
diskpart
list disk
exit
```

### Acer BIOS – Tastenkürzel

| Taste | Funktion |
|---|---|
| F2 | BIOS-Setup aufrufen |
| F12 | Boot-Menü |
| F10 | Speichern und Beenden |
| F9 | Setup Defaults laden |
| Strg + S | Versteckte BIOS-Optionen (modellabhängig) |

---

## 19. Weiterführende Quellen

### Offizielle Dokumentation

- Intel Rapid Storage Technology: https://www.intel.com/content/www/us/en/support/articles/000058724/
- Microsoft Media Creation Tool: https://www.microsoft.com/de-de/software-download/windows10
- Acer Support: https://www.acer.com/de-de/support
- Ubuntu Desktop: https://ubuntu.com/download/desktop

### Werkzeuge

- Rufus: https://rufus.ie
- sedutil: https://github.com/Drive-Trust-Alliance/sedutil
- 7-Zip: https://www.7-zip.org

### Standards und Spezifikationen

- TCG OPAL 2.0 Specification: https://trustedcomputinggroup.org
- Microsoft OOBE Customization: https://learn.microsoft.com/de-de/windows-hardware/customize/desktop/oobe

### Community-Ressourcen

- Win-Raid Forum (Storage Drivers): https://winraid.level1techs.com
- Acer Community Forum: https://community.acer.com

---

## Über dieses Werk

Dieser Leitfaden entstand aus der vollständigen Dokumentation eines realen Wiederherstellungsprojekts. Jeder beschriebene Schritt, jeder Fehler und jede Lösung wurde an physischer Hardware durchgeführt und festgehalten. Die didaktische Aufbereitung folgt dem Anspruch, dem Leser nicht nur eine Anleitung, sondern übertragbares Verständnis zu vermitteln.

Eine gedruckte und digitale Buchausgabe mit identischem Inhalt ist als [Release](../../releases) verfügbar (siehe Impressum oben zur separaten Lizenz der Buchfassung).

Korrekturen, Ergänzungen weiterer Hardware-Modelle und zusätzliche Verfahren sind willkommen und können über das zugehörige Repository eingereicht werden.

---

*Ende des Werks*
