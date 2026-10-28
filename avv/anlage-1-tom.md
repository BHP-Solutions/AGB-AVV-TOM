# Anlage 1 zum AVV – Technische und organisatorische Maßnahmen (TOM)

Stand: [TT.MM.JJJJ]

## Geltungsbereich

Diese Anlage beschreibt die technischen und organisatorischen Maßnahmen (TOM) nach Art. 32 DSGVO, mit denen die BHP Solutions UG (haftungsbeschränkt) die Daten des Verantwortlichen in der Software [Name der Software] schützt. Sie ist Bestandteil des Auftragsverarbeitungsvertrags (AVV), Abschnitt 6.

Die Abschnitte 1 bis 4 gelten für alle von BHP Solutions betriebenen Anwendungen. Abschnitt 5 beschreibt die Maßnahmen, die nur für diese Software gelten.

- **Gilt für:** die Webanwendung [Name der Software] ([Domain]) [einschließlich API]
- **Hosting:** [ALL-INKL.COM – Neue Medien Münnich (Friedersdorf, Deutschland) / Laravel Cloud auf Amazon Web Services, Region Frankfurt (Deutschland)]. Die physische Sicherheit des Rechenzentrums liegt beim Hoster; hierfür gelten dessen TOM aus dem mit ihm geschlossenen AVV (siehe Anlage 2).
- **Aktualisierung:** Die TOM werden bei wesentlichen Änderungen, mindestens jährlich, überprüft. Eine Änderung darf das Schutzniveau nicht senken; die jeweils aktuelle Fassung wird dem Verantwortlichen auf Anfrage bereitgestellt.

## 1. Vertraulichkeit (Art. 32 Abs. 1 lit. b DSGVO)

Nur berechtigte Personen erhalten Zugriff, und jeder Verantwortliche sieht ausschließlich seine eigenen Daten.

### 1.1 Zutrittskontrolle

| Maßnahme | Umsetzung |
| --- | --- |
| Rechenzentrum | Betrieb ausschließlich in Rechenzentren des in Anlage 2 genannten Hosters in Deutschland; Zutrittsschutz gemäß dessen TOM |
| Büroräume | Keine Server in eigenen Räumen; Büro abgeschlossen, Zutritt nur für Mitarbeitende |

### 1.2 Zugangskontrolle

| Maßnahme | Umsetzung |
| --- | --- |
| Anmeldung | Persönliches Konto mit bestätigter E-Mail-Adresse |
| Passwortrichtlinie | Mindestens 8 Zeichen, Groß- und Kleinbuchstaben sowie Sonderzeichen |
| Passwortspeicherung | Ausschließlich als bcrypt-Hash (12 Runden), nie im Klartext |
| Zwei-Faktor-Authentifizierung | Für alle Konten verfügbar (TOTP-App mit Wiederherstellungscodes); Mitarbeitende von BHP Solutions greifen ausschließlich mit aktivierter 2FA zu; Änderungen daran erfordern eine erneute Passworteingabe |
| Schutz vor Brute-Force | Sperre nach 5 Fehlversuchen bei der Anmeldung; 2FA-Codes auf 5 Versuche pro Minute begrenzt |
| Sitzungen | Serverseitig gespeichert, Ablauf nach 120 Minuten Inaktivität; Schutz gegen CSRF |
| Administrative Zugänge | Admin-Bereich der Software sowie Hosting-, Datenbank- und Serverzugänge ausschließlich mit 2FA; beschränkt auf die Mitarbeitenden von BHP Solutions, jeweils mit persönlichem Zugang; SSH nur per Schlüssel |
| Endgeräte | Ausschließlich Apple-Geräte mit aktivierter Festplattenverschlüsselung (FileVault); automatische Bildschirmsperre und aktuelle Updates |
| Ausscheiden von Mitarbeitenden | Alle Zugänge (Software, Hosting, Datenbank, GitHub, Passwort-Manager) werden am letzten Arbeitstag gesperrt, gemeinsam genutzte Zugangsdaten geändert und Geräte zurückgegeben |

### 1.3 Zugriffskontrolle

| Maßnahme | Umsetzung |
| --- | --- |
| Rollen | Trennung von Benutzer- und Administratorrolle; Admin-Bereiche sind durch eine eigene Zugriffsprüfung geschützt |
| Berechtigungsprüfung | Jeder Zugriff auf Datensätze prüft serverseitig die Berechtigung des angemeldeten Kontos |
| Dateien | Speicherung hochgeladener und erzeugter Dateien außerhalb des öffentlichen Webverzeichnisses; Download ausschließlich nach Anmeldung und Berechtigungsprüfung |
| Administratorzugriff auf Kundendaten | Zugriff auf Daten des Verantwortlichen nur nach dessen vorheriger Zustimmung (z. B. per E-Mail oder Support-Ticket) und nur zur Unterstützung oder Fehlerbehebung; jeder Zugriff wird mit Name und Zeitpunkt dokumentiert |

### 1.4 Trennungskontrolle

- Die Daten des Verantwortlichen werden getrennt von den Daten anderer Kunden verarbeitet (eigene Anwendung oder Mandantentrennung auf Anwendungsebene).
- Entwicklungs-, Staging- und Produktivsystem sind getrennt; Tests laufen mit Testdaten, nicht mit Kundendaten.
- Der Quellcode wird bei GitHub verwaltet; dort liegen keine Kundendaten.

### 1.5 Verschlüsselung und Pseudonymisierung

- **Übertragung:** alle Verbindungen ausschließlich per TLS (HTTPS).
- **Gespeicherte Zugangsdaten:** Zugangstoken und Zugangsdaten zu angebundenen Drittsystemen werden verschlüsselt gespeichert (AES-256).
- **Server-Logs:** IP-Adressen werden um die letzten beiden Bytes gekürzt gespeichert.
- **Besonders schutzwürdige Felder:** siehe Abschnitt 5.

## 2. Integrität (Art. 32 Abs. 1 lit. b DSGVO)

Daten werden nur verschlüsselt übertragen, und Änderungen sind nachvollziehbar.

### 2.1 Weitergabekontrolle

- Daten und Dateien werden nur an angemeldete, berechtigte Benutzer ausgeliefert, nie über öffentliche Links.
- Der Datenaustausch mit angebundenen Drittsystemen erfolgt ausschließlich verschlüsselt über deren offizielle Schnittstellen.
- Eine Weitergabe an Dritte erfolgt nur an die in Anlage 2 genannten Unterauftragsverarbeiter.
- Keine Speicherung von Kundendaten auf mobilen Datenträgern.
- System-E-Mails (z. B. Bestätigungen, Passwort-Zurücksetzen) werden über TLS-verschlüsselte Verbindungen über den in Anlage 2 genannten Dienst versendet.

### 2.2 Eingabekontrolle

- Alle Datensätze tragen Zeitstempel für Erstellung und letzte Änderung.
- Sicherheitsrelevante Ereignisse werden protokolliert; der Zeitpunkt der letzten Anmeldung wird gespeichert.
- Eingaben werden serverseitig validiert; fehlerhafte Daten führen zu einer Fehlermeldung.

## 3. Verfügbarkeit und Belastbarkeit (Art. 32 Abs. 1 lit. b und c DSGVO)

Daten sind durch regelmäßige Sicherungen geschützt und lassen sich nach einem Ausfall wiederherstellen.

| Maßnahme | Umsetzung |
| --- | --- |
| Datensicherung | [ALL-INKL: Automatische Sicherung von Datenbank und Dateien durch ALL-INKL: täglich für die letzten 7 Tage, zusätzlich Stände von vor 10, 17 und 24 Tagen] [Laravel Cloud: Automatische Sicherung der Datenbank durch Laravel Cloud: …] |
| Löschung von Sicherungen | Sicherungen werden nach spätestens [24] Tagen automatisch überschrieben; gelöschte Daten sind damit spätestens 30 Tage nach Vertragsende auch aus allen Sicherungen entfernt (AVV Abschnitt 8) |
| Wiederherstellung | Wiederherstellung aus der Sicherung innerhalb von 2 bis 4 Stunden; die Wiederherstellung wird mindestens jährlich getestet und dokumentiert |
| Infrastruktur | Redundante Stromversorgung, Klimatisierung und Brandschutz im Rechenzentrum gemäß den TOM des Hosters |
| Schutz vor Überlast | Begrenzung und Drosselung von Anfragen, insbesondere bei Anmelde- und Bestätigungsversuchen |
| Updates | Framework und Abhängigkeiten werden regelmäßig aktualisiert, Sicherheitsupdates zeitnah eingespielt; zusätzlich prüft ein automatischer KI-gestützter Check auf GitHub die Abhängigkeiten auf fehlerhafte oder kompromittierte Pakete |
| Freigabe von Änderungen | Änderungen laufen zuerst auf einem Staging-System, dann in Produktion; bei jeder Auslieferung in Produktion läuft die automatische Testsuite |
| Server-Logs | Aufbewahrung höchstens 90 Tage zur Erkennung und Aufklärung von Angriffen, danach automatische Löschung |
| Anwendungs-Logs | Protokolle der Anwendung und ihrer Schnittstellen werden täglich rotiert und nach 31 Tagen automatisch gelöscht |

## 4. Regelmäßige Überprüfung (Art. 32 Abs. 1 lit. d, Art. 25 DSGVO)

Die Maßnahmen werden mindestens jährlich geprüft; Datenschutzvorfälle meldet BHP Solutions dem Verantwortlichen unverzüglich.

### 4.1 Datenschutz-Management

- Ansprechpartner für Datenschutz: Michael Homeister, info@bhp-solutions.de. Ein Datenschutzbeauftragter ist derzeit nicht verpflichtend (Art. 37 DSGVO).
- Alle Mitarbeitenden sind schriftlich auf Vertraulichkeit und auf die Wahrung von Berufsgeheimnissen (§ 203 StGB) verpflichtet und bestätigen die Sicherheitsvorgaben für Endgeräte und Zugänge.
- Ein Verzeichnis der Verarbeitungstätigkeiten wird geführt.
- Die TOM werden jährlich und bei wesentlichen Änderungen der Anwendung oder des Hostings überprüft.

### 4.2 Umgang mit Datenschutzvorfällen

1. Verdachtsfälle werden sofort geprüft und die Ursache eingegrenzt.
2. Der Verantwortliche wird unverzüglich informiert, spätestens innerhalb von 24 Stunden nach Kenntnis, damit er die 72-Stunden-Frist nach Art. 33 DSGVO einhalten kann.
3. Ursache, Auswirkungen und ergriffene Maßnahmen werden dokumentiert.

### 4.3 Datenschutzfreundliche Voreinstellungen

- Es werden nur die Daten verarbeitet, die für den Zweck der Software nötig sind.
- Alle Daten werden nach Vertragsende gemäß AVV Abschnitt 8 vollständig exportiert und anschließend gelöscht.

### 4.4 Auftragskontrolle

- Unterauftragsverarbeiter werden nur mit eigenem AVV nach Art. 28 DSGVO eingesetzt und sind in Anlage 2 aufgeführt.
- Anbieter mit Sitz in der EU werden bevorzugt; bei einer Übermittlung in Drittländer werden Standardvertragsklauseln oder das EU-US Data Privacy Framework genutzt.
- Weisungen des Verantwortlichen werden dokumentiert (z. B. per E-Mail oder Support-Ticket).

## 5. Software-spezifische Maßnahmen

| Maßnahme | Umsetzung |
| --- | --- |
| Rollen und Rechte | [z. B. Rollen „Administrator“, „Mitarbeiter“, „Nur Lesen“ beim Verantwortlichen] |
| Verschlüsselte Felder | [z. B. IBAN, Steuer-ID: verschlüsselt in der Datenbank gespeichert (AES-256) / keine] |
| API-Zugriff | [z. B. Token-basiert mit Ablauf nach 30 Tagen und eingeschränkten Berechtigungen / keine API] |
| Angebundene Drittsysteme | [z. B. Buchhaltungssoftware, E-Mail-Postfach / keine] |
| Löschfristen innerhalb der Software | [z. B. erledigte Vorgänge werden nach 12 Monaten gelöscht / keine automatische Löschung] |
| Protokollierung | [z. B. Änderungshistorie für Datensätze / Standard gemäß Abschnitt 2.2] |
