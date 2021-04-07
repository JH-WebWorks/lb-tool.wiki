Das Tool soll den gesamten Workflow für Lehrbeauftragte an der Goethe-Universität abbilden.
Alle Beteiligten arbeiten auf einer Oberfläche und können nur mit den Daten interagieren, die ihrer Funktion entsprechen.

## Rollen
Es gibt drei User-Rollen 

* FB-User (erteilt und verwaltet Lehraufträge)
* Lehrbeauftragte (geben ihre Stammdaten ein)
* Personalstelle (kontrolliert den Prozess und übergibt die Daten an SAP)

Und eine implizite Admin-Rolle
* Admin (kontrolliert die Anwendung, vergibt Rollen)

## Authentifizierung
Die Authentifizierung erfolgt für FB-User und Personalstelle mit dem HRZ-Account über den Authentifizierungsserver des Hochschulrechenzentrums. Die Lehrbeauftragten haben im Allgemeinen keinen HRZ-Account und authentifizieren sich gegen den Anwendungsserver.
Die Adminrolle ist ein separater lokaler Account.
