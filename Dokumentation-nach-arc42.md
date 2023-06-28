# Einführung und Ziele

Das vorliegende Dokument beschreibt den Kontext und die Architektur der "Fruchtsuchmaschine" gemäß dem arc42-Template. 

## Aufgabenstellung

Es soll ein Beispiel Rest Service entwickelt werden. Folgendes soll das Projekt behinhalten.
* Ein Client
* Eine Datenbankverbindung
* Ein Aufruf von einer externen Rest-API und das verwenden der Daten in der Datenbank
* Damit Verbundene Tests und Dokumentation

Ein Fokus wird hierbei auf die Tests und Dokumentation im Rahmen der SQS Veranstaltung gelegt!

## Qualitätsziele

| Ziel           |    Beschreibung    |
|----------------|-------------------|
| *Security* | *Das System soll gegen die gängigsten Angriffe geschützt sein (OWASP)* |
| *Performance*  | *Das System soll einfach zu warten sein* |
| *Functional suitability*  | *Das Projekkt soll 90% Test Coverage besitzen* |


## Stakeholder

Das Demoprojekt hat keine Stakeholder.

# Randbedingungen

| Randbedingung| Beschreibung|
|--------------|----------------|
| *Zeit* | *Das Projekt soll bis zum Abgabetermin TBD fertig sein* |
| *Umfang* | *Eine Datenbank, Rest API, Schnittstelle zu einer online Rest API,  Frontend müssen vorhanden sein* | 
| *Automatisierung* | *Die meisten Abläufe sollen automatisiert sein* | 

# Kontextabgrenzung

## Fachlicher Kontext

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/fabc38c6-0d46-4a1f-8f50-226ffdba05da" alt="Kontext" width="450px" />

### Benutzer
Benutzer gibt die zu suchende Frucht in das Fruchtsuchmaschienen System ein

### Fruchtsuchmaschiene
Frucht-Suchmaschine gibt den Benutzer eine entsprechende Ausgabe

### Fruityvice
REST API für Informationen von Früchten

## Technischer Kontext

| Systembaustein| Beschreibung|
|--------------|----------------|
| *Frontend* | *React* |
| *Backend* | *Springboot* | 
| *Datenbank* | *MYSQL* | 
| *Externe Rest API* | *Fruityvice* | 

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/4799c968-9607-4b60-8af7-b219e80c8f99" alt="Kontext" width="450px" />



Das Frontend wird mit React entwickelt und ist verantwortlich für die Benutzeroberfläche und die Interaktionen mit dem Benutzer. Das Backend wird mit Spring Boot entwickelt und enthält die Geschäftslogik und die APIs zur Verarbeitung von Anfragen. Die Datenbank wird mit MySQL verwendet, um Daten dauerhaft zu speichern und abzurufen. Zusätzlich kommuniziert die Applikation mit der externen REST API Fruityvice, um Informationen von dort zu beziehen. Zusammen bilden diese Komponenten das Grundgerüst der klassischen Spring Boot-Applikation.

# Lösungsstrategie
Im Folgenden ist eine Tabelle zu sehen, welche die Qualitätsziele aus Abschnitt ## Qualitätsziele auflistetet und die damit verbundene Lösungsstrategie. 
In der Details Spalte der Tabelle wird im Detail auf die jeweilige Umsetzung im System eingegangen

| Ziel           |    Beshreibung    |    Details        |
|----------------|-------------------|-------------------|
| *Security* | *Das System wird durchgängig mittels OWASP Security Modul getestet*, *Dependencys werden auch mittels Dependabot geupdated* |
| *Performance*  | *K6-Last wird ausgeführt um die Perfomance zu messen* |
| *Functional suitability*  | *Die Test Coverage wird mittels Sonarcloud gemessen* |


# Bausteinsicht
Dieser Abschnitt beschreibt die Zerlegung der Applikation in Module.

## Whitebox Gesamtsystem

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/20a9f53f-dc79-4c20-b9d1-85baa9cf86b1" alt="Kontext" width="1000px" />

Das vorgestellte System basiert auf einer Java-Anwendung mit den Komponenten Spring Boot, MySQL-Datenbank, einem Maven-basierten Build-System, einem React-Frontend und einer Third-Party-API. Hier ist eine kurze Begründung für jedes Element:

### Spring Boot
Spring Boot ist ein Framework für die Entwicklung von Java-Anwendungen, das eine vereinfachte Konfiguration und Integration verschiedener Komponenten bietet. Es erleichtert die Implementierung von Web-Controllern, die Verarbeitung von Anfragen, den Zugriff auf Datenbanken und die Behandlung von Fehlern.

### MySQL-Datenbank 
Die MySQL-Datenbank stellt die persistente Speicherlösung für die Anwendung dar. Sie ermöglicht das Speichern, Abrufen und Verwalten von Daten in einer strukturierten Art und Weise. 

### Maven Build-System 
Maven ist ein Build-Management-Tool für Java-Projekte. Es automatisiert den Build-Prozess, die Abhängigkeitsverwaltung und das Erzeugen von Paketen. Maven ermöglicht es Entwicklern, ihre Projekte einfach zu erstellen, zu konfigurieren und externe Bibliotheken und Ressourcen zu verwalten.

### React-Frontend 
React ist eine JavaScript-Bibliothek zur Entwicklung von Benutzeroberflächen. Das React-Frontend ist verantwortlich für die Darstellung und Interaktion mit der Benutzeroberfläche der Anwendung.

### Third-Party-API
Die Third-Party-API repräsentiert eine externe API, die von der Anwendung genutzt wird, um Daten zu beziehen. Diese API könnte genutzt werden, um zusätzliche Informationen zu erhalten.


## Wichtige Schnittstellen  

| Schnitstelle |    Beshreibung    |    Eigentliche Schnittstelle|
|----------------|-------------------|-------------------|
| *Thrid Party API Fruityvice.com* | *REST GET Schnittstelle Für Fruchtinfos*|*https://fruityvice.com/api/fruit/FRUCHTNAME* |
| *Springboot*  | *Backend Schnittstelle* | |
| *React*  | *Frontend Schnittstelle* | |
| *Datenbankschnittstelle*  | ** | |


## *\<Bezeichnung Laufzeitszenario 1>*

-   \<hier Laufzeitdiagramm oder Ablaufbeschreibung einfügen>

-   \<hier Besonderheiten bei dem Zusammenspiel der Bausteine in diesem
    Szenario erläutern>

## *\<Bezeichnung Laufzeitszenario 2>*

…

## *\<Bezeichnung Laufzeitszenario n>*

…

# Verteilungssicht

## Infrastruktur Ebene 1

***\<Übersichtsdiagramm>***

Begründung  
*\<Erläuternder Text>*

Qualitäts- und/oder Leistungsmerkmale  
*\<Erläuternder Text>*

Zuordnung von Bausteinen zu Infrastruktur  
*\<Beschreibung der Zuordnung>*

## Infrastruktur Ebene 2

### *\<Infrastrukturelement 1>*

*\<Diagramm + Erläuterungen>*

### *\<Infrastrukturelement 2>*

*\<Diagramm + Erläuterungen>*

…

### *\<Infrastrukturelement n>*

*\<Diagramm + Erläuterungen>*

# Querschnittliche Konzepte

## *\<Konzept 1>*

*\<Erklärung>*

## *\<Konzept 2>*

*\<Erklärung>*

…

## *\<Konzept n>*

*\<Erklärung>*

# Architekturentscheidungen

# Qualitätsanforderungen

<div class="formalpara-title">

**Weiterführende Informationen**

</div>

Siehe [Qualitätsanforderungen](https://docs.arc42.org/section-10/) in
der online-Dokumentation (auf Englisch!).

## Qualitätsbaum

## Qualitätsszenarien

# Risiken und technische Schulden

# Glossar

| Begriff        | Definition        |
|----------------|-------------------|
| *\<Begriff-1>* | *\<Definition-1>* |
| *\<Begriff-2*  | *\<Definition-2>* |
