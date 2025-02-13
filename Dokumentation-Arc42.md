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
| *Performance*  | *Das System performant bei mehreren Usern sein* |
| *Functional suitability*  | *Das Projekt soll 60% Test Coverage besitzen* |


## Stakeholder

Das Demoprojekt hat keine Stakeholder.

# Randbedingungen

| Randbedingung| Beschreibung|
|--------------|----------------|
| *Zeit* | *Das Projekt soll bis zum Abgabetermin 3.Juli 2023 fertig sein* |
| *Umfang* | *Eine Datenbank, Rest API, Schnittstelle zu einer online Rest API,  Frontend und Dokumentation nach Arc24 müssen vorhanden sein* | 
| *Automatisierung* | *Die meisten Test-Abläufe sollen automatisiert sein* | 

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

Die gegebenen Schnittstellen gehen vor einer lokalen Installation aus mit den üblichen verwendeten Ports für Frontend und Backend

| Schnitstelle |    Beshreibung    |    Eigentliche Schnittstelle|
|----------------|-------------------|-------------------|
| *Thrid Party API Fruityvice.com* | *REST GET Schnittstelle Für Fruchtinfos*|*https://fruityvice.com/api/fruit/FRUCHTNAME* |
| *Springboot*  | *REST GET Schnittstelle für Fruchtinfos* | http://localhost:8080/getFruit |
| *Springboot*  | *REST POST Schnittstelle für Fruchtinfos* | http://localhost:8080/addFruit |
| *Springboot*  | *indexpage* | http://localhost:8080/ |
| *Datenbankschnittstelle*  | Mysql Port| jdbc:mysql://localhost:3306/ |


## Normales Laufzeitszenario 

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/4ed61920-54b9-4cdc-9b27-96cf6f35a413" alt="Kontext" width="1000px" />
<br>
Der Ablauf, wie er im vorherigen PlantUML-Diagramm dargestellt ist, lässt sich wie folgt beschreiben:

1. Der Benutzer (Actor) initiiert eine Suche, indem er in der Benutzeroberfläche (React) eine entsprechende Aktion ausführt.

2. React sendet eine Anfrage an die Spring Boot-Anwendung, um die gewünschten Informationen zu erhalten.

3. Spring Boot wiederum kommuniziert mit der Third-Party-API (Fruityvice) und fordert die erforderlichen Daten an.

4. Die Third-Party-API (Fruityvice) empfängt die Anfrage und sendet die entsprechenden Daten an Spring Boot zurück.

5. Spring Boot speichert die erhaltenen Daten in der MySQL-Datenbank, um sie langfristig zu speichern und zu verwalten.

6. Nachdem die Daten erfolgreich in der Datenbank gespeichert wurden, sendet Spring Boot die Fruchtinformationen als Antwort zurück an React.

Dieser Ablauf verdeutlicht, wie die Komponenten interagieren, um die Benutzersuche durchzuführen, die Daten von der Third-Party-API zu beziehen, sie in der Datenbank zu speichern und schließlich die Ergebnisse an React zurückzugeben.

# Verteilungssicht

In dieser Doku ist keine Verteilungssicht implementiert, da um ein einfaches Beispiel handelt, die keine komplexen Verteilungsszenarien erfordert.

# Querschnittliche Konzepte

## Klassendiagramm

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/61bf2b33-5526-4b78-84b8-db9cbc72c4c6" alt="Kontext" width="500px" />

Das vorliegende Diagramm zeigt einen typischen Aufbau einer Spring Boot-Anwendung. Hier ist eine kurze Beschreibung des Diagramms:

Das Diagramm besteht aus verschiedenen Klassen, die typischerweise in einer Spring Boot-Anwendung vorkommen:
### Fruit
Die Klasse "Fruit" repräsentiert das Domain-Konzept einer Frucht mit Attributen wie "id", "genus", "name" und "family".
### FruitRepository
Die "FruitRepository"-Klasse stellt das Repository dar, das für den Datenzugriff auf die Frucht-Entität verantwortlich ist. Es enthält Methoden wie "findById" und "findFruitByName" zum Abfragen von Fruchtinformationen sowie "save" zum Speichern von Fruchtinformationen.
### FruitService
Die "FruitService"-Klasse bietet die Geschäftslogik für die Verarbeitung von Fruchtinformationen. Sie verwendet das "FruitRepository" für den Datenzugriff und verfügt über Methoden wie "getFruitInformation" zum Abrufen von Fruchtinformationen und "saveDetails" zum Speichern von Fruchtinformationen.
### FruitController
Die "FruitController"-Klasse stellt den REST-Controller dar, der HTTP-Anfragen für die Frucht-Entität behandelt. Sie verwendet den "FruitService", um die entsprechenden Operationen durchzuführen. Es gibt Methoden wie "getFruitInfo" zum Abrufen von Fruchtinformationen, "Home" für den Wurzel-URL-Aufruf und "postDetails" zum Hinzufügen von Fruchtinformationen.
### FruitnewApplication
Die "FruitnewApplication"-Klasse ist die Hauptklasse der Spring Boot-Anwendung. Sie enthält die "main"-Methode als Einstiegspunkt für das Ausführen der Anwendung.

Das Diagramm verdeutlicht die Abhängigkeiten zwischen den Komponenten einer typischen Spring Boot-Anwendung. Es zeigt, wie der "FruitController" den "FruitService" verwendet, der wiederum das "FruitRepository" nutzt, um auf die Frucht-Daten zuzugreifen. Die "FruitnewApplication"-Klasse bildet den Einstiegspunkt für die Anwendung.

## User Experience (UX) Konzept

<img src="https://github.com/ericmettt/SQS_SS23/assets/108525804/ba55d5b3-2f16-4f00-92e4-e5db2475d68e" alt="Kontext" width="1000px" />
<br>
Für die Benutzerschnittstelle ist ein einfaches Eingabefeld mit einem dazugehörigen "Submit" Knopf geplant. <br>
Die Antwort für die Benutzeranfrage wird unter das Suchfeld ausgegeben 

# Architekturentscheidungen
Im Projekt wurden verschiedene Technologien eingesetzt, die im Folgenden erläutert werden, sowie die Gründe für ihre Auswahl:

### Frontend - React:
React wurde gewählt, da es eine leistungsstarke und flexible JavaScript-Bibliothek ist, die eine effiziente Entwicklung von benutzerfreundlichen und interaktiven Benutzeroberflächen ermöglicht. Es besteht somit die Möglichkeit das Frontend in der Zukunft trivial auszubauen.

### Backend - Spring Boot:
Spring Boot wurde gewählt, da es ein robustes und produktivitätssteigerndes Framework für die Entwicklung von Java-basierten Microservices und Webanwendungen ist. Und es wurde schon Erfahrung mit dem Framework in früheren REST-Projekten gesammelt wurde.

### Datenbank - MySQL:
MySQL wurde gewählt, da es eine weit verbreitete relationale Datenbank mit guter Skalierbarkeit, Performance und Zuverlässigkeit ist. Eigene Erfahrung wurde mit diesen Datenbanksystem schon in Vorgängerprojekten gesammelt. Zusätzlich zu beachten ist, dass dies eine lokale Datenbank ist, welche installiert werden muss.

### Externe REST-API - Fruityvice:
Die Fruityvice REST-API wurde gewählt, um externe Informationen über Früchte abzurufen. Sie bietet eine einfache und dokumentierte Schnittstelle für den Zugriff auf umfangreiche Daten zu Früchten, die in die Anwendung integriert werden können. Außerdem benötigt diese keinen Key für den Zugriff und ist kostenlos.

# Qualitätsanforderungen

Es wird Fokus auf die vorhin definierten [Qualitätsziele](#Qualitätsziele) gelegt und, wie diese eingehalten wurden. Aber auch andere vorhin aufgelistetete Qualitätsziele werden durch durchgeführte Tests gegeben. Diese sind auch in diesem Kapitel zu finden.

</div>


## Security

### OWASP-ZAP

OWASP-ZAP wird verwendet, um das System auf potenzielle Sicherheitslücken und Schwachstellen zu testen und zu überprüfen. Dadurch wird die Sicherheit des Systems verbessert und mögliche Angriffspunkte können identifiziert werden. Da Docker-Expertise fehlte, um diesen Workflow in ein Github-Action zu integrieren wurde OWASP-ZAP lokal ausgeführt.

[OWASP-Zap Report](https://github.com/ericmettt/SQS_SS23/blob/main/Documents/2023-06-29-ZAP-Report-.html)

Im Folgenden werden auf die einzelnen Alerts eingeganen und wie sie behoben wurden sind:
 
#### Benutzerschnittstelle
REACT FRONTEND
CSP nachträglich gesetzt:   <meta
    http-equiv="Content-Security-Policy"
    content={`
      default-src 'self' http://localhost:*;
      script-src 'self';
      style-src 'self' 'unsafe-inline';
      img-src 'self' ;
      media-src 'self' ;
      frame-ancestors 'none';
    `}
  />
frame-ancestors 'none'; ist hierbei auch der "Anti-clickjacking Header"

Crossorigin ist erlaubt, da die Anwendung lokal ausgeführt wird.

#### Server Leaks Information via "X-Powered-By" HTTP Response Header Field(s)
Im Server mit folgenden behoben:

@Bean
	public WebServerFactoryCustomizer<ConfigurableServletWebServerFactory> webServerFactoryCustomizer() {
		return serverFactory -> serverFactory.setServerHeader("");
	}

#### X-Content-Type-Options Header Missing

@Bean
	public WebServerFactoryCustomizer<ConfigurableServletWebServerFactory> contentTypeOptionsCustomizer() {
		return serverFactory -> serverFactory.addInitializers(servletContext -> {
			servletContext.setInitParameter("X-Content-Type-Options", "nosniff");
		});

#### Restschnittstellen

#### X-Content-Type-Options Header Missing

[Siehe](https://github.com/ericmettt/SQS_SS23/wiki/Dokumentation-Arc24/_edit#x-content-type-options-header-missing)

### Dependabot

Der Dependabot-Workflow sichert die Aktualisierung von Abhängigkeiten in diesem GitHub-Repository. Wenn der Dependabot-Workflow veraltete oder unsichere Abhängigkeiten findet, erstellt er automatisch einen [PullRequest](https://github.com/ericmettt/SQS_SS23/pulls?q=is%3Apr+is%3Aclosed), um die Abhängigkeiten zu aktualisieren. Aktuell ist dieser Vorgang wöchentlich kann aber beliebig geändert werden.

### Github eingebautes secret Scanning

Das Project verwendet ein integriertes [Secret Scanning](https://docs.github.com/en/enterprise-cloud@latest/code-security/secret-scanning/about-secret-scanning#about-secret-scanning-for-partner-patterns), das automatisch nach sensiblen Informationen sucht, und blockiert Commits, die solche Secrets enthalten.

## Performance 

Durch den Einsatz von k6 für Lasttests können Performance-Qualitätsziele ermittelt und bewertet werden, um sicherzustellen, dass Anwendungen unter erwarteten Lastbedingungen effizient und zuverlässig funktionieren. <br>

In dem Fall dieser Anwendung wird ein k6-Workflow bei jeden push aktiviert, der die REST-API https://fruityvice.com/ bei 3 verschieden GET Anfragen testet. Das Ergebnis wird als Artefakt im Github hochgeladen. Da dies eine kostenlose API ist, ist diese nicht sehr performant und wird mit "nur" 5 VUs getestet

[K6-Workflow-Artefakt](https://github.com/ericmettt/SQS_SS23/actions/workflows/k6load-test.yml)

## Functional suitability

### Automatisierte TestCoverage + Static Code Analyse

SonarCloud ist eine Plattform zur automatisierten statischen Codeanalyse, die Entwicklern detaillierte Berichte über Codequalität, Fehler und Schwachstellen liefert. Die Testabdeckung und andere Felder wie "Code Smells" werden hierbei auch gemessen.

[Sonarcloud](https://sonarcloud.io/project/overview?id=ericmettt_SQS_SS23) 

### Frontend Tests

Ein Simpler [React-Test](https://github.com/ericmettt/SQS_SS23/blob/main/frontend/sqs-fruit-frontend/src/tests/Fruit.test.js) mit testing-library/react wird durchgeführt, welcher die Render der einzelnen Komponenten bestätigt

### Manuelle Tests

Hier sind Tests zu finden, welche zu umständlich zu implementieren wären und deshalb manuell ausgeführt worden sind

#### Integrationstest

[Integrationstests](https://github.com/ericmettt/SQS_SS23/blob/main/src/test/java/fruitnew/integrationstest/IntegrationsTest.java), welche die echte Datenbank oder Rest Endpunkte brauchen können momentan nicht automatisiert werden. Die Tests werden mithilfe von RestAssured durchgeführt.

#### End-to-EndTest mit Selenium

Um die End-to-End-Tests lokal durchzuführen, wird Selenium kombiniert mit Junit verwendet. Es ist erforderlich, den Webdriver für die entsprechende Browser-Version zu installieren.

### Commit-Abstimmung

Um einen Commit auf den main branch zu ermöglichen, ist die Zustimmung von der Mehrheit erforderlich.


## Qualitätsszenarien

### Responsetime

Die Responsezeit soll 1 Sekekunde oder geringer betragen. Die Antwortzeit derFruchtsuchmaschine kann mit dem K6-Tool gemessen werden, 

### Leicht bedienbar

Die Benutzer-Oberfläche der Suchmachiene soll den Standard entsprechen und intuitiv sein

### Zuverlässig

Das System soll eine hohe Uptime haben(sowei es die Thrid-Party-API zulässt)

# Risiken und technische Schulden

## Containerization

Die Containerisierung ermöglicht es, die Entwicklungsumgebung, einschließlich aller Abhängigkeiten und Konfigurationen, in einem einzigen Paket zu kapseln. Dadurch können Entwickler die Anwendung problemlos auf verschiedenen Systemen und Plattformen ausführen, ohne sich um Kompatibilitätsprobleme kümmern zu müssen. GitHub Actions kann dann genutzt werden, um die nocht nicht automatisierten Tests auf diesen containerisierten Umgebungen auszuführen.


## Deployment

Deployment in eine online Umgebung momentan schwer, da eine lokale Datenbank verwendet wird.
Um das Deployment zu erleichtern, könnte eine mögliche Lösung darin bestehen, die lokale Datenbank durch eine cloudbasierte Datenbank zu ersetzen. Dies ermöglicht eine einfachere Skalierbarkeit und Zugänglichkeit der Daten von überall aus. Es ist jedoch wichtig, eine sorgfältige Migration und Anpassung des Codes durchzuführen, um einen reibungslosen Übergang zu gewährleisten.

## CORS

Das Projekt ist für die lokale Entwicklung konfiguriert und verwendet die Annotation @CrossOrigin mit der Einstellung origins = {"*"}. Diese Konfiguration ermöglicht den Zugriff auf die RESTful-API von allen Ursprüngen (d.h. von beliebigen Domains oder IPs) während der lokalen Entwicklung. In einer produktiven Umgebung sollten die erlaubten Ursprünge von CORS auf spezifische Domains beschränkt werden, um potenzielle Sicherheitsrisiken zu vermeiden.