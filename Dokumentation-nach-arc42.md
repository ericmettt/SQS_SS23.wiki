# 

**Über arc42**

arc42, das Template zur Dokumentation von Software- und
Systemarchitekturen.

Template Version 8.2 DE. (basiert auf AsciiDoc Version), Januar 2023

Created, maintained and © by Dr. Peter Hruschka, Dr. Gernot Starke and
contributors. Siehe <https://arc42.org>.

# Einführung und Ziele

## Aufgabenstellung

Es soll ein Beispiel Rest Service entwickelt werden. Folgendes soll das Projekt behinhalten.
* Ein Client
* Eine Datenbankverbindung
* Ein Aufruf von einer externen Rest-API und das verwenden der Daten in der Datenbank
* Damit Verbundene Tests und Dokumentation

Ein Fokus wird hierbei auf die Tests und Dokumentation im Rahmen der SQS Veranstaltung gelegt!

## Qualitätsziele

| Ziel           |    Beshreibung    |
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

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/251cb897-f3d0-4114-9ec7-9f6c9d262c73" alt="Kontext" width="450px" />

### Benutzer
Benutzer gibt die zu suchende Frucht in das Fruchtsuchmaschienen System ein

### Fruchtsuchmaschiene
Fruchtsuchmaschienen gibt den Benutzer eine entsprechende Ausgabe

### Fruityvice
REST API für Informationen von Früchten

## Technischer Kontext

| Systembaustein| Beschreibung|
|--------------|----------------|
| *Frontend* | *React* |
| *Backend* | *Springboot* | 
| *Datenbank* | *MYSQL* | 
| *Externe Rest API* | *Fruityvice* | 

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/719bdb1f-68a3-4407-a3f4-64e491158ab4" alt="Kontext" width="450px" />


Das Frontend wird mit React entwickelt und ist verantwortlich für die Benutzeroberfläche und die Interaktionen mit dem Benutzer. Das Backend wird mit Spring Boot entwickelt und enthält die Geschäftslogik und die APIs zur Verarbeitung von Anfragen. Die Datenbank wird mit MySQL verwendet, um Daten dauerhaft zu speichern und abzurufen. Zusätzlich kommuniziert die Applikation mit der externen REST API Fruityvice, um Informationen von dort zu beziehen. Zusammen bilden diese Komponenten das Grundgerüst der klassischen Spring Boot-Applikation.
**\<Diagramm oder Tabelle>**

**\<optional: Erläuterung der externen technischen Schnittstellen>**

**\<Mapping fachliche auf technische Schnittstellen>**

# Lösungsstrategie

# Bausteinsicht

## Whitebox Gesamtsystem

***\<Übersichtsdiagramm>***

Begründung  
*\<Erläuternder Text>*

Enthaltene Bausteine  
*\<Beschreibung der enthaltenen Bausteine (Blackboxen)>*

Wichtige Schnittstellen  
*\<Beschreibung wichtiger Schnittstellen>*

### \<Name Blackbox 1>

*\<Zweck/Verantwortung>*

*\<Schnittstelle(n)>*

*\<(Optional) Qualitäts-/Leistungsmerkmale>*

*\<(Optional) Ablageort/Datei(en)>*

*\<(Optional) Erfüllte Anforderungen>*

*\<(optional) Offene Punkte/Probleme/Risiken>*

### \<Name Blackbox 2>

*\<Blackbox-Template>*

### \<Name Blackbox n>

*\<Blackbox-Template>*

### \<Name Schnittstelle 1>

…

### \<Name Schnittstelle m>

## Ebene 2

### Whitebox *\<Baustein 1>*

*\<Whitebox-Template>*

### Whitebox *\<Baustein 2>*

*\<Whitebox-Template>*

…

### Whitebox *\<Baustein m>*

*\<Whitebox-Template>*

## Ebene 3

### Whitebox \<\_Baustein x.1\_\>

*\<Whitebox-Template>*

### Whitebox \<\_Baustein x.2\_\>

*\<Whitebox-Template>*

### Whitebox \<\_Baustein y.1\_\>

*\<Whitebox-Template>*

# Laufzeitsicht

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
