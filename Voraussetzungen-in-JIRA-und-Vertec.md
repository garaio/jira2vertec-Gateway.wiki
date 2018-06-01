## Unterstützte Versionen

JIRA: 5.2.11 - 7.8.2 (Es wurden keine Tests mit anderen Versionen von Jira durchgeführt)

Vertec: 5.6.x - 6.2.x (Es wurden keine Tests mit anderen Versionen von Jira durchgeführt)

## Generelle Voraussetzungen

Benutzernamen müssen sowohl in JIRA als auch in Vertec gleich sein, damit das Matching funktioniert. Sinnvollerweise verwendet man Active Directory Benutzer für JIRA und importiert diese in Vertec.

## Voraussetzungen in Vertec

### Projektstruktur in Vertec

Um eine möglichst einfache und stabile Verknüpfung zwischen JIRA und Vertec zu erreichen, wurde das Plug-in ausschliesslich für die Verwendung EINER Phasenstufe in Vertec konzipiert. Subphasen einer Projektphase werden nicht unterstützt. Dies bedingt, dass für ein Projekt eine flache Phasenhierarchie ohne weitere Subphasen gewählt wird. Selbstverständlich können aber beliebig viele Phasen erfasst werden.

### Feld Referenz auf Leistungen

Zudem wird das Feld "Referenz" auf der Klasse Leistung von Vertec verwendet, um die ID des JIRA Worklogs zu speichern. Dieses Feld darf deshalb nicht für andere Zwecke verwendet werden.

### Freigaben auf Bearbeiter

Ab Vertec Version 5.6.4.18 existiert eine neue Klasse "Freigabe". Diese Klasse implementiert ein Feature welches es dem einzelnen Bearbeiter erlaubt, die eigenen Leistungen und Spesen für eine definierte Periode freizugeben. Durch den Vorgesetzten kann dann eine Gegenfreigabe erfolgen. Sobald der Bearbeiter Leistungen und Spesen freigegeben hat, können diese durch ihn nicht mehr bearbeitet werden. Die Nutzung dieses Features ist keine Voraussetzung für den Einsatz des Jira To Vertec Gateways und damit optional.

Wenn auf einem Bearbeiter eine Freigabe für eine bestimmte Periode erfasst wurde, dann wird diese bei der Berechnung des Sperrdatums berücksichtigt, sofern das Bis-Datum nach dem globalen Sperrdatum liegt und "freigabeSelbst" auf der Freigabe gesetzt ist. Dies passiert unabhängig davon, ob in den Systemeinstellungen unter "Projekt" "Sperren durch Benutzer-Freigaben" auf "Ja" gesetzt ist. Falls Benutzer-Freigaben verwendet werden empfiehlt es sich aber, diesen Wert auf "Ja" zu setzen.

### Service User erforderlich

Damit Leistungen von JIRA ins Vertec übertragen werden können, muss ein dedizierter "Service User" angelegt werden. Dieser benötigt eine dedizierte Vertec-Benutzerlizenz.

## Voraussetzungen in JIRA

Das Plug-in muss kompiliert und in JIRA installiert werden. Zudem muss ein Custom Field für die Auswahl von Projekt/Phase eingefügt werden, welches dann auf den Funktionsblöcken und Vorgängen zur Verfügung steht und so die Auswahl der Projekte und basierend auf dem gewählten Projekt auch die Auswahl der Phasen aus Vertec zulässt.

Über eine Konfigurationsdatei wird die Verbindung zu Vertec hergestellt. Selbstverständlich muss dazu der Vertec Server im Firmennetz erreichbar sein.