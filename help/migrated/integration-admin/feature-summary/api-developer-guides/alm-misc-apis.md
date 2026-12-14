---
title: Verschiedene Adobe Learning Manager-APIs - Entwicklerhandbuch
description: Verknüpfen Sie Suchfunktionen, Ankündigungen, Datenfilter, Berichte zu Arbeitshilfen und Massenimport mit Ihren Anwendungen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# Verschiedene Adobe Learning Manager-APIs - Entwicklerhandbuch

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Bindet mit Adobe Learning Manager-APIs für verschiedene Zwecke Lernressourcen und nützliche Workflow-Tools in eure Anwendungen ein. Helfen Sie Teilnehmern dabei, mit Suchen und Vorschlägen die richtigen Inhalte zu finden, zeitnahe Ankündigungen anzuzeigen, Filtermenüs zu erstellen, Downloads von Arbeitshilfen aufzuzeichnen und unterstützte Massenimportaufgaben auszuführen.

In diesem Handbuch werden die 18 verschiedenen API-Vorgänge erläutert, einschließlich Teilnehmer- und Administratorzugriff, Anforderungsbeispiele, Paging, Includes, Einrichtungsanforderungen und Fehlerbehebung. Verwenden Sie die Rollenmatrix im Abschnitt [Schnellverweis und Rollenmatrix](#quick-reference-and-role-matrix), um den Zugriff auszuwählen, den jede Aufgabe benötigt.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung und erhalten Sie ein Zugriffstoken mit den Geltungsbereichen, die für jeden Vorgang aufgeführt sind. Die Aktualisierungen des Testabschlusses, Berichte zum Herunterladen von Arbeitshilfen und zum Massenimport werden in einem Testkonto ausgeführt, bevor Sie sie mit Live-Teilnehmer- oder Kontodaten verwenden.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen und Schreibsicherheit](#authentication-regions-and-write-safety)
5. [Konventionen, Seitenumbrüche, Sortierung und Grenzen](#conventions-pagination-sorting-and-limits)
6. [Ressourcenfeld und Beziehungsreferenz](#resource-field-and-relationship-reference)
7. [Endpunkt 1: GET /account](#endpoint-1)
8. [Endpunkt 2: GET /go](#endpoint-2)
9. [Endpunkt 3: POST /jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [Endpunkt 4: POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [Endpunkt 5: GET /Ankündigungen](#endpoint-5)
12. [Endpunkt 6: GET /annoements/{id}](#endpoint-6)
13. [Endpunkt 7: GET /data](#endpoint-7)
14. [Endpunkt 8: GET /data/filters](#endpoint-8)
15. [Endpunkt 9: GET /search](#endpoint-9)
16. [Endpunkt 10: POST /search/query](#endpoint-10)
17. [Endpunkt 11 GET /search/suggestions](#endpoint-11)
18. [Endpunkt 12: GET /social/search](#endpoint-12)
19. [Endpunkt 13: GET /uploadInfo](#endpoint-13)
20. [Endpunkt 14: GET /uploadSignature](#endpoint-14)
21. [Endpunkt 15: GET /elthor/check](#endpoint-15)
22. [Endpunkt 16: GET /bulkimport/cansync](#endpoint-16)
23. [Endpunkt 17: GET /bulkimport/runStatus](#endpoint-17)
24. [Endpunkt 18: POST /bulkimport/startrun](#endpoint-18)
25. [Fehlerbehebung](#troubleshoot-errors)
26. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
27. [Häufige Workflows erstellen](#build-common-workflows)
28. [Beheben von Problemen und Vorbereiten des Starts](#resolve-issues-and-prepare-for-launch)
29. [Häufig gestellte Fragen](#faq)
30. [Weitere Informationsquellen](#additional-resources)

Informationen zu Paging, Einschließen und Antwortstrukturdetails finden Sie unter [Konventionen, Paginierung, Sortierung und Grenzwerte](#conventions-pagination-sorting-and-limits).

## Umfang und Ressourcen-Map

Das **misc**-Tag gruppiert Vorgänge, die nicht zu einer Ressourcenfamilie gehören. Sie umfassen den Kontokontext, einen Link-Helfer, der keine Anmeldung benötigt, die Teilnehmersuche, Ankündigungen, Filterlisten, Berichte zu Arbeitshilfen, Helfer zum Hochladen von Inhalten, eine Überprüfung der Desktop-App und Massenimportaufgaben durch Administratoren. Die Vorgänge haben keine gemeinsame Autorisierungsgrenze, überprüfen Sie also die Rollenmatrix für jede Aufgabe.

| Bereich | Betrieb | Hauptanliegen |
| --- | --- | --- |
| Konto und Links | `GET /account`; `GET /go` | Kontokontext für Ihr Token einen Link zu ALM-Seiten, für die keine Anmeldung erforderlich ist |
| Lernaktivität | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | Zeichnet den Download einer Arbeitshilfe auf oder aktualisiert den Abschlussstatus eines Teilnehmers |
| Ankündigungen | `GET /announcements`; `GET /announcements/{id}` | Dem Teilnehmer zugewiesene Ankündigungen |
| Listen filtern | `GET /data`; `GET /data/filters` | Werte für das Erstellen von Pflückern und Filtermenüs |
| Suchen | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | Teilnehmersuche in Lerninhalten, Social-Media-Boards und -Posts |
| Helfer zum Hochladen von Inhalten | `GET /uploadInfo`; `GET /uploadSignature` | Informationen zur Inhaltsaktualisierung und eine Signatur für ein Upload-Tool |
| Desktop-Applikation | `GET /elthor/check` | Überprüfung der Versionsunterstützung für die Desktop-Applikation |
| Massenimport | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | Administrator überprüft, startet und führt den Status aus |

### Wichtige Terminologie

- **Öffentliche ID**: einer vordefinierten Identifizierung wie course:77341 oder jobAid:12345. Verwenden Sie den genauen Wert, den ALM zurückgibt, und fügen Sie keine Präfixe hinzu oder entfernen Sie sie nicht.
- **Lernobjekt (LO)**: einem Kurs, einem learningProgram (Lernprogramm, auch Learning Path genannt), einer Zertifizierung oder jobAid.
- **Instanz**: eine bestimmte Bereitstellung eines Lernobjekts. Instanz-IDs aus der Dokumentation der Inhalts-APIs abrufen
- **Ankündigung**: eine Mastertitel-Nachricht, die ein Administrator Teilnehmern zuweist.
- **Filter**: einen Wert, der eine Suche oder eine Datenliste einschränkt. Teilnehmer sehen nur die Werte, die ihre Kontoeinstellungen zulassen.
- **Suchergebnis**: einem Lernobjekt, einer Qualifikation, einem Abzeichen, einem Katalog, einem Board, einem Beitrag oder einem Benutzer, das bzw. der einer Suche entspricht. Ihre Beziehungen verweisen auf die zugehörige Ressource.
- **Migrationsprojekt und Ausführung**: das für Ihr Konto konfigurierte Massenimportprojekt und einen Importvorgang innerhalb dieses Projekts.

## Kurzreferenz und Rollenmatrix

Alle Pfade sind relativ zum regionalen Host, gefolgt von **/primeapi/v2**. Bei Pfaden und Parameternamen wird zwischen Groß- und Kleinschreibung unterschieden. &quot;Nicht unterstützt&quot; bedeutet, dass der Vorgang nicht in der API-Referenz für diese Rolle aufgeführt ist. Die Preise sind die Werte für Anfragen pro Minute, die in der API-Referenz angezeigt werden.

| # | Vorgang | Teilnehmerkontext | Admin-Kontext | Hauptbeschränkung |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | Teilnehmer:read (15 pro Minute) | admin:read | Gibt das mit dem Token verknüpfte Konto zurück |
| 2 | `GET /go` | Keine Anmeldung aufgeführt (15 pro Minute) | Keine Anmeldung aufgeführt | Öffnet eine ALM-Seite; die Antwort ist eine Umleitung |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | Teilnehmer:read (15 pro Minute) | admin:read | Zeichnet einen Download auf, obwohl der Umfang ein Lesebereich ist |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | Teilnehmer:write (10 pro Minute) | Nicht unterstützt | Die eigene Registrierung des Teilnehmers für einen Kurs oder eine Lernprogramminstanz |
| 5 | `GET /announcements` | Teilnehmer:read (15 pro Minute) | Nicht unterstützt | Dem Teilnehmer zugewiesene Ankündigungen |
| 6 | `GET /announcements/{id}` | Teilnehmer:read (15 pro Minute) | Nicht unterstützt | Dieselbe Zuweisungsregel wie die Liste |
| 7 | `GET /data` | Teilnehmer:read (12 pro Minute) | Nicht unterstützt | Ein Filterparameter pro Anforderung |
| 8 | `GET /data/filters` | Teilnehmer:read (15 pro Minute) | Nicht unterstützt | Typ erforderlich ist; Ergebnisse hängen von den Kontoeinstellungen ab. |
| 9 | `GET /search` | Teilnehmer:read (10 pro Minute) | Nicht unterstützt | Abfrageparameter; Cursor-Paging |
| 10 | `POST /search/query` | Teilnehmer:read (20 pro Minute) | Nicht unterstützt | Filter im JSON-Textkörper Paging und Sortieren in der URL |
| 11 | `GET /search/suggestions` | Teilnehmer:read (20 pro Minute) | Nicht unterstützt | learnerHistory oder accountHistory |
| 12 | `GET /social/search` | Teilnehmer:read (15 pro Minute) | Nicht unterstützt | Ein Social-Media-Typ pro Anforderung |
| 13 | `GET /uploadInfo` | Teilnehmer:read (15 pro Minute) | Nicht unterstützt | Informationen zur Inhaltsaktualisierung |
| 14 | `GET /uploadSignature` | Teilnehmer:read (15 pro Minute) | Nicht unterstützt | Erfordert to_sign und datetime |
| 15 | `GET /elthor/check` | Nicht unterstützt | admin:read | Die Version muss vier durch Punkte getrennte Zahlen enthalten. |
| 16 | `GET /bulkimport/cansync` | Nicht unterstützt | admin:write | Vor dem Kopieren von Dateien für die Synchronisierung überprüfen |
| 17 | `GET /bulkimport/runStatus` | Nicht unterstützt | admin:write | Es sind drei Ganzzahl-IDs erforderlich. |
| 18 | `POST /bulkimport/startrun` | Nicht unterstützt | admin:write | Nur Abfrageparameter; keine Anfragestelle |

### Nicht offensichtliche Autorisierungsregeln

- Für die Massenimport-Prüfung und die Statusvorgänge (`GET /bulkimport/cansync` und `GET /bulkimport/runStatus`) ist admin:write erforderlich, nicht admin:read. Geben Sie sie nur an Anwendungen weiter, die bereits Importe ausführen.
- Der Bericht zum Herunterladen der Arbeitshilfe ist eine POST, die Lesebereiche verwendet (Teilnehmer :read oder Administrator :read). Rufen Sie es nur auf, wenn ein Download tatsächlich stattfindet.
- Für den Abschluss der Aktualisierung ist Teilnehmer :write erforderlich. Ein Token, das nur Teilnehmer:read enthält, kann es nicht aufrufen.
- Für Suchabfragen wird die POST verwendet, es werden jedoch nur Daten gelesen. `POST /search/query` erfordert daher Teilnehmer:read, keinen Schreibbereich.
- Suche, Ankündigungen, Daten und soziale Suche werden nur für den Teilnehmerkontext aufgelistet. Ein Admin-Token wandelt sie nicht in Administratorlisten um.
- `GET /account` gibt nur das Konto zurück, zu dem Ihr Token gehört. Es akzeptiert keine Konto-ID.

## Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen

### Checkliste einrichten

1. Registrieren Sie die Integration nur mit den Geltungsbereichen, die für jeden Vorgang aufgeführt sind. Administratortoken auf einem vertrauenswürdigen Backend aufbewahren.
2. Bestätigen Sie, welches regionale Konto Ihre App anruft (USA, EU oder APAC), und verwenden Sie diesen regionalen Host für jede Anforderung.
3. Bitten Sie einen Administrator, die Kontoeinstellungen im Abschnitt [Abhängigkeitszuordnung von Konfiguration zu API](#configuration-to-api-dependency-map) zu bestätigen, die sich auf die in Ihrer App angezeigten Funktionen auswirken.
4. Bitten Sie einen Autor, die Lerninhalte zu veröffentlichen, die die Teilnehmer finden sollen. Nicht veröffentlichte oder ausgeblendete Inhalte werden in den Teilnehmerergebnissen nicht angezeigt.
5. Testen Sie Teilnehmer- und Admin-Token separat mit einem Teilnehmer-Testkonto und einem Admin-Testkonto.

### Abhängigkeitszuordnung von Konfiguration zu API

| Eigentümer und Einstellung | API-Auswirkungen | Integrationsregel |
| --- | --- | --- |
| Administrator: Ankündigungszuweisung und Live-Termine | Teilnehmer sehen nur zugewiesene Ankündigungen, die live sind | Eine leere Ankündigungsliste ist ein gültiges Ergebnis. |
| Administrator: Sichtbarkeit der Katalogbeschriftung für Teilnehmer | catalogLabel-Ergebnisse in `GET /data/filters` | Wenn die Teilnehmer keine Katalogbeschriftungen sehen können, ist die Filterliste leer |
| Administrator: Einstellung für strukturierte Positionen | structuredLocations führt zu `GET /data/filters` und Standortfiltern in der Suche | Ohne diese Einstellung gibt die Anforderung einen 400-Fehler zurück. |
| Administrator: Empfehlungsfunktionen | recommendationCriteria-Ergebnisse in `GET /data` | Für Produkt-, Rollen- und Ebenenkriterien muss die entsprechende Funktion aktiviert sein. |
| Administrator: Soziales Lernen und Mitgliedschaft im Board | Ergebnisse von `GET /social/search` | Teilnehmer sehen nur die Boards und Beiträge, auf die sie zugreifen können |
| Administrator: Teilnehmersichtbarkeit und Benutzergruppen | Ergebnisse der Suche, Vorschläge und Ankündigungen | Die Ergebnisse folgen den Sichtbarkeitsregeln, sodass die Suche kein Exportwerkzeug ist |
| Autor: Veröffentlichungs- und Instanzeinstellungen für Inhalte | Suchergebnisse, Downloads von Arbeitshilfen und Aktualisierung des Abschlusses | Der Inhalt muss veröffentlicht werden und die Instanz muss für den Teilnehmer aktiv sein. |
| Administrator: Einschreib- und Abschlussrichtlinie | Aktualisierungsergebnisse abschließen | Der Teilnehmer muss registriert sein und das Element muss den Abschlussregeln entsprechen. |
| Administrator: Migrationsprojekte | Massenimportvorgänge | Das Projekt muss existieren und bereit sein. Geben Sie migrationProjectId an, wenn Ihr Konto mehrere Projekte umfasst. |
| Eigentümer der Desktop-Applikation | `GET /elthor/check` | Verwenden Sie die Versionszeichenfolge der vom Teilnehmer installierten Version. |

### Voraussetzungen für Inhalt, Registrierung und Import

- Überprüfen Sie vor der Aktualisierung des Abschlusses, ob der Teilnehmer für die Instanz registriert ist, ob die Instanz aktuell ist und ob der Autor den Kurs oder das Lernprogramm veröffentlicht hat.
- Bevor Sie einen Download der Arbeitshilfe melden, bestätigen Sie, dass die Arbeitshilfe veröffentlicht ist und für den Teilnehmer verfügbar ist.
- Bevor Sie einen Massenimport starten, bestätigen Sie das Migrationsprojekt und einen beliebigen Zielkatalog mit Ihrem Administrator. Führen Sie zuerst den Überprüfungsvorgang aus.

### UI- und API-Grenzen

Die Benutzeroberfläche des Administrators und des Autors verwalten Ankündigungen, Kontoeinstellungen, Veröffentlichung von Inhalten, Registrierungsrichtlinien und Migrationsprojekte. Die anderen APIs lesen Daten oder lösen die unterstützten Workflows in diesem Handbuch aus. Es werden keine Ankündigungen erstellt, keine Kontoeinstellungen geändert, keine Inhalte veröffentlicht oder Migrationsprojekte erstellt.

## Authentifizierung, Regionen und Schreibsicherheit

Die meisten Vorgänge verwenden OAuth-Bearer-Tokens mit Teilnehmer:read, Teilnehmer:write, Administrator:read oder Administrator:write, wie für jeden Endpunkt angezeigt. `GET /go` erfordert kein Token. Die Rollenauswahl in der API-Referenz ändert, welche Vorgänge angezeigt werden. Die Berechtigungen des Tokens werden dadurch nicht geändert.

### Testen in der Swagger-API-Referenz

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger API-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [API-Verweis für EU-Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [API-Verweis für APAC-Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [API-Referenz für France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Verwenden Sie die Referenz für die Region, in der Ihr Konto gehostet wird, und verwenden Sie für Autorisierungs- und API-Anfragen denselben regionalen Host. Wenn Sie sich nicht sicher sind, welche Region Ihr Konto verwendet, fragen Sie Ihren Administrator.

1. Wählen Sie in **Rolle auswählen** **Teilnehmer** oder **Administrator** für den Vorgang aus, den Sie testen möchten. Wählen Sie **Autorisieren** aus und melden Sie sich mit dem entsprechenden Testkonto an.
2. Erweitern Sie die Gruppe **misc**, und öffnen Sie den Vorgang. Geben Sie den erforderlichen Pfad und die Abfragewerte ein. Fügen Sie für `POST /search/query` den Beispieltext aus [Endpunkt 10](#endpoint-10) ein, nachdem Sie die Beispielwerte ersetzt haben.
3. Wählen Sie **Testen!** , um die Anforderung zu senden. Überprüfen Sie auf derselben Seite die **Anforderungs-URL**, den **Curl**-Wert sowie den Antwortstatus und den Text. Vergewissern Sie sich, dass die Anforderungs-URL den regionalen Host Ihres Kontos verwendet.
4. Entfernen Sie Zugriffstoken und personenbezogene Daten aus der Anforderungs-URL, dem Curl-Wert und der Antwort, bevor Sie sie freigeben.

**Wichtig:** Verwenden Sie ein Testkonto für Massenimportläufe, Abschlussaktualisierungen und Berichte zu Arbeitshilfen. **Testen!** sendet eine echte Anforderung.

### Kopfzeilen

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Senden Sie für `POST /search/query` auch Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST bedeutet nicht immer eine Anfragestelle. `POST /jobAid/{jobAidId}/jobAidDownloaded`, `POST refreshCompletion` und `POST /bulkimport/startrun` verwenden nur den Pfad oder die Abfragewerte.

### Datenschutz und minimale Rechte

- Rufen Sie die Teilnehmervorgänge mit dem eigenen Token jedes Teilnehmers auf. Geben Sie kein Teilnehmertoken für viele Teilnehmer frei.
- Erzwingen Sie die Autorisierung in Ihrem Backend, bevor Sie eine Anforderung weiterleiten. Akzeptieren Sie keine Benutzer-ID vom Browser und senden Sie sie mit einem Admin-Token.
- Suchtext und Suchergebnisse können persönliche oder vertrauliche Informationen enthalten. Begrenzen Sie die Protokollierung von Abfragetext und Ergebnisinhalt.
- Der Massenimportstatus kann Verknüpfungen zu Fehlerdateien enthalten. Behandeln Sie diese Links als vertraulich und posten Sie sie nicht in freigegebenen Kanälen.
- Veröffentlichen Sie keine Zugriffstoken, Clientgeheimnisse oder vollständigen Antwortstellen für Administratoren.

### Sichere Behandlung von Veränderungen

- Abschließungsaktualisierungen, Berichte zum Herunterladen von Arbeitshilfen und Massenimport beginnt mit Änderungsdatensätzen oder beginnt mit der Verarbeitung. Protokollieren Sie die Anforderungszeit, die gesendeten IDs und das Ergebnis in Ihrer Anwendung.
- Die API-Referenz beschreibt keinen Schlüssel zum Verhindern von Duplikaten für diese Vorgänge. Überprüfen Sie nach einer Zeitüberschreitung das Ergebnis in ALM, bevor Sie die Anforderung erneut senden.
- Ein Massenimportstart beginnt eine Ausführung. Überprüfen Sie `GET /bulkimport/cansync` und `GET /bulkimport/runStatus`, bevor Sie einen weiteren Run starten.
- Eine HTTP 400-Antwort bedeutet, dass die Anforderung einer Korrektur bedarf. Korrigieren Sie die Anforderung, bevor Sie sie erneut senden.

## Konventionen, Seitenumbrüche, Sortierung und Grenzen

### Identifizierungen und Reaktionsstruktur

- Verwenden Sie IDs genau wie zurückgegeben. Öffentliche IDs haben ein Präfix, z. B. course:, learningProgram:, certification: oder jobAid:.
- Codieren von Pfad- und Abfragewerten. Klammern in Namen wie page[limit] können als %5B und %5D gesendet werden.
- In den Beispielen wird der US-Host learningmanager.adobe.com verwendet. Ersetzen Sie es bei jeder Anforderung durch den regionalen Host Ihres Kontos.
- Die meisten Antworten verwenden das JSON:API-Format mit einem Datenobjekt oder einem Datenarray. Jede Ressource hat eine ID und einen Typ. Attribute und Beziehungen werden dort angezeigt, wo die Ressource sie enthält. Einige Vorgänge geben andere Formate zurück, wie in den einzelnen Abschnitten beschrieben.
- Zugehörige Ressourcen werden in einem enthaltenen Array nur angezeigt, wenn Sie sie mit dem Parameter include anfordern.

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

Die obigen Werte sind Beispiele. Die IDs und Namen in Ihrem Testkonto weichen ab.

- Attribute beschreiben die Ressource selbst, z. B. einen Namen oder ein Datum. Beziehungen werden nach Typ und ID mit einer anderen Ressource verknüpft.
- Eine fehlende Beziehung beweist nicht, dass das verwandte Objekt nicht existiert. Das kann bedeuten, dass die Beziehung für Ihre Rolle nicht sichtbar ist oder nicht angefordert wurde.

### Paginierung

| Vorgang | Paging-Stil | Parameter | Die nächste Seite |
| --- | --- | --- | --- |
| `GET /announcements` | Versatz | page[offset] (default 0); page[limit] (Standard 10) | Seite [limit] zu Seite [offset] hinzufügen. Beispiel: 0, 10, 20. |
| `GET /search`, `POST /search/query`, `GET /social/search` | Cursor | page[cursor]; page[limit] (Standard 10) | Senden Sie den Wert page[cursor] vom nächsten Link in der Antwort. |
| `GET /search/suggestions` | Nur Grenzwert | limit (default 10) | nicht ausgelagert; stattdessen das Limit ändern |
| Sonstige Vorgänge | Nicht ausgelagert | Ohne | Nicht zutreffend |

Cursor bewegen Sie durch eine Ergebnismenge. Speichern Sie einen Cursor nicht als langfristigen Prüfpunkt für die Synchronisierung. Die Ergebnisse können sich zwischen Anrufen ändern, und Cursors sind nicht garantiert dauerhaft.

Das Verknüpfungsobjekt jeder Antwort enthält &quot;self&quot; und, wenn eine andere Seite vorhanden sein kann, &quot;next&quot;. Eine ganze Seite kann einen nächsten Link zurückgeben, auch wenn keine Ergebnisse übrig bleiben. Beenden Sie diesen Vorgang, wenn die Antwort keinen nächsten Link hat oder die Datenliste leer ist.

### Seitenbeschränkungen

- Die Standardseitengröße ist 10.
- Die API-Referenz gibt maximal 10 für Ankündigungen, Suche und soziale Suche an.
- In der API-Referenz werden maximal 10 für Vorschläge für den Kontoverlauf und 200 für Vorschläge für den Verlauf des Teilnehmers angegeben.
- Halten Sie für diese Vorgänge die Seite [limit] in der Anwendung bei 10 oder weniger.

### Includes

- Unterstützt: `GET /search`, `POST /search/query` und `GET /social/search`.
- Nicht unterstützt: alle anderen Misc-Vorgänge, für die in der API-Referenz kein Include-Parameter enthalten ist.
- Starten Sie jeden Anruf ohne Include. Fügen Sie dann jeweils ein Include hinzu und überprüfen Sie jeden Zusatz.
- Trennen Sie mehrere Include-Werte durch Kommas.

### Paginierung

- Ankündigungen: `liveDate` (aufsteigend) oder `-liveDate` (absteigend, der Standardwert). In der API-Referenz werden nur diese beiden Werte aufgelistet.
- Suche (GET und POST): Relevanz (Standard), Name, -name, -date, Bewertung, -rating, Effektivität, dateCreated und -dateCreated.
- Soziale Suche: Nur Relevanz.

### Höchstsätze

- In jedem Abschnitt zu Vorgängen wird der Wert für Anforderungen pro Minute aus der API-Referenz angezeigt. Diese Werte sind informative Labels und nicht die erzwungenen Grenzwerte, die sich nach Konto, Anwendung oder Benutzer unterscheiden können (siehe Hinweis zu Anforderungsgrenzen oben in diesem Handbuch).
- Wenn Sie den erzwungenen Grenzwert überschreiten, gibt der Dienst HTTP 429 mit dem `{"message":"429 Too many requests"}`-Textkörper und den `Retry-After`-, `x-rate-limit`- und `x-burst`-Kopfzeilen zurück. Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer.

## Ressourcenfeld und Beziehungsreferenz

### Suchergebnis (Typ searchResult)

| Name | Typ | Hinweise |
| --- | --- | --- |
| id | Ressourcen-Identifizierung | Öffentliche ID der zugeordneten Ressource. Rückgegebenen Wert verwenden |
| attributes.modelType | Attribut | Typ der zugeordneten Ressource. Für Kurse, Lernprogramme, Zertifizierungen und Arbeitshilfen ist der Wert learningObject. Andere Ergebnisse verwenden ihren eigenen Typ, z. B. Katalog, Kenntnisse, Abzeichen, Board, Beitrag oder Benutzer |
| attributes.modelSubType | Attribut | Für ein Lernobjekt der spezifische Typ: course, learningProgram, certification oder jobAid. Bei anderen Ergebnistypen hat er denselben Wert wie modelType. |
| attributes.name | Attribut | Anzeigename |
| attributes.description | Attribut | Beschreibungstext, falls angegeben |
| attributes.state | Attribut | Statuswert, der von ALM für die Ressource bereitgestellt wird |
| attributes.skillType | Attribut | Kenntnistyp des Suchergebnisses |
| attributes.completeDeadline | Attribut | Ausfülltermin für die Registrierung des Teilnehmers, falls vorhanden |
| attributes.progressPercent | Attribut | Prozentsatz des Fortschritts bei der Registrierung des Teilnehmers, falls vorhanden |
| attributes.imageUrl | Attribut | Miniatur-URL für das Suchmodell, falls vorhanden |
| attributes.actionUrl | Attribut | Aktionslink für das Suchmodell, falls vorhanden |
| attributes.effectivenessIndex | Attribut | Effektivitätsindex eines Lernobjekts, sofern verfügbar |
| attributes.retireOn | Attribut | Datum, an dem das Lernobjekt im ISO 8601-Format eingestellt wurde |
| attributes.snippets | Eingebettetes Attribut | Übereinstimmende Textfragmente, wenn die Hervorhebung aktiviert ist |
| attributes.email | Attribut | E-Mail-Adresse des Benutzers. In der API-Referenz wird nicht angegeben, welche Kontexte sie zurückgeben |
| relations.model | Beziehung | Verknüpfte Ressource. Sein Typ folgt modelType, z. B. learningObject für einen Kurs. Dies ist die einzige Beziehung eines Suchergebnisses, und jeder Include-Pfad muss mit dem Modell beginnen. |

Wenn der Dienst Zählungen zurückgibt, enthält das Metaobjekt der obersten Ebene formalCount und informellCount.

### Daten (Typdaten)

- **id**: eine Identifizierung für diese Datenantwort. Die API-Referenz beschreibt nicht, wie sie erstellt wurde. Verwenden Sie sie daher als zurückgegeben.
- **attribute.names**: eine Liste von Textwerten für diesen Datensatz. Die API-Referenz beschreibt die Reihenfolge nicht. Verlassen Sie sich daher nicht auf die Reihenfolge der Kenntnisse oder Tag-Listen.

### Datenfilter (Typ dataFilter)

- **id**: eine Identifizierung für diese Filterantwort.
- **attribute.filters**: eine Liste von Filterobjekten an. Jeder Filter hat eine ID und einen Namen. Katalogbeschriftungsfilter geben einen einzelnen Textwert als Wert zurück. Strukturierte Positionsfilter geben eine wertvolle Liste von Positionsobjekten zurück.
- Der Filter für strukturierte Positionen verwendet die ID locationId. Senden Sie sie bei der Suche als filter.lo.locationId mit einem Standortpfad in der Form &quot;country&quot;, &quot;country|state&quot; oder &quot;country|state|city&quot;. Kodieren Sie in der URL die Datei | Zeichen als %7C.

### Andere Antworttypen

- **Announcements** verwenden den Namen des Typs adminAnnouncement in der API-Referenz. In der Referenz werden die Namen der Ankündigungsattribute nicht in dieser Ansicht aufgeführt. Ordnen Sie die Felder daher einer Antwort in Ihrem Testkonto zu.
- **Konto** verwendet den Kontotyp. Die Daten-ID ist Ihre Konto-ID. In der Referenz werden die Kontenattributnamen nicht in dieser Ansicht aufgelistet.
- **Suchvorschläge** verwenden den searchSuggestion-Typ. Die Verweise listen ihre Attributnamen nicht in dieser Ansicht auf.
- **Upload-Informationen** Antworten können ein leeres Objekt oder Upload-Details sein. Die Referenz definiert die Felder nicht, also programmieren Sie sie nicht fest.
- **Signatur hochladen**-Antworten enthalten ein Signaturfeld der obersten Ebene, das den Signaturwert enthält.

### Enthaltene Ressourcen

- Eingeschlossene Ressourcen werden nur angezeigt, wenn Sie sie mit &quot;Einschließen&quot; anfordern. Jedes enthaltene Element hat einen Typ und eine ID.
- Ordnen Sie ein eingeschlossenes Element einer Beziehung nach Typ und ID zu. Keine Übereinstimmung nach Position im Array.

## Endpunkt 1

**GET /account**

**Zweck.** Gibt das mit Ihrem Zugriffstoken verknüpfte Konto zurück, einschließlich der Kontoressource und der zugehörigen ID. Mit dieser Option können Sie bestätigen, zu welchem Konto und welcher Region Ihr Token gehört, bevor Sie andere Vorgänge aufrufen.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: admin:read.

**Rate.** Teilnehmerkontext: 15 Anfragen pro Minute. Admin-Kontext: keine aufgeführt.

**Einschließen.** Nicht unterstützt.

**Parameter.** Keine Abfrageparameter.

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ersetzen Sie den Host durch den regionalen Host Ihres Kontos.

**Antwort.**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

In der API-Referenz werden die Kontenattributnamen nicht in dieser Ansicht aufgelistet. Lesen Sie die Felder Ihrer Testantwort.

**Beheben Sie diesen Vorgang.**

1. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): bestätigen, dass das Token aktuell ist und für denselben regionalen Host ausgestellt wurde, für den Ihre Anforderung gilt. Bestätigen Sie, dass die Anwendung Teilnehmer:read für Teilnehmeranrufe oder Administrator:read für Administratoranrufe hat. Bitten Sie den Integrationsadministrator, die der Anwendung gewährten Berechtigungen zu überprüfen. Ein Autor kann diese Berechtigungen nicht überschreiben.
2. **400 Ungültige Anforderung** (Eigentümer: Entwickler): Entfernen Sie alle Abfrageparameter, die in der API-Referenz für diesen Vorgang nicht aufgeführt sind.
3. **Falsches Konto zurückgegeben** (Eigentümer: Entwickler): bestätigen Sie die Region und das Konto des Tokens und verwenden Sie den regionalen Host, der mit Ihrem Konto übereinstimmt.

## Endpunkt 2

**GET /go**

**Zweck.** Öffnet eine ALM-Seite über einen Link. Verwenden Sie sie in E-Mails, Benachrichtigungen oder Schaltflächen in Ihrer App, um Teilnehmer an einen Kurs, ein Lernprogramm, eine Zertifizierung, eine Arbeitshilfe oder eine Teilnehmerseite zu senden. Die Antwort ist eine Umleitung zur angeforderten Seite, nicht JSON.

**Zugriff.** Dieser Vorgang wird in einem Browser von einem angemeldeten Teilnehmer geöffnet. Es verwendet die ALM-Browsersitzung des Teilnehmers, kein OAuth-Zugriffstoken und es werden keine API-Bereiche verwendet. Die API-Referenz listet keine Anmeldung für Teilnehmer oder den Administratorkontext auf.

**Rate.** Die API-Referenz zeigt 15 Anfragen pro Minute an. Behandeln Sie dies als Informationsbeschriftung.

**Einschließen.** Nicht zutreffend.

**Parameter.**

| Name | Erforderlich | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| objectType | Nein | Zeichenfolge | Kurs | Objekttyp, z. B. Kurs, Zertifizierung, jobAid oder learningProgram |
| objectId | Nein | Zeichenfolge | Ohne | ID des nach objectType benannten Objekts. Verwenden Sie die ID ALM gibt für dieses Objekt zurück. |
| deepLink | Nein | boolesch | Ohne | Das Angebot gilt nur für Zertifizierungen. Wenn dieser Wert wahr ist, wird die Zertifizierungsversion geöffnet, die für den Teilnehmer gilt. Die API-Referenz beschreibt andere Werte nicht vollständig |
| resumeContent | Nein | boolesch | falsch | Setzt das Lernobjekt fort. Erfordert objectType und objectId |
| showEnrollmentPage | Nein | boolesch | Ohne | Zeigt die Registrierungsseite für das Objekt an. Erfordert objectType. objectId ist optional. |
| showLearnerCatalog | Nein | boolesch | Ohne | Zeigt den Teilnehmerkatalog an. objectType ist optional. |
| showLearnerBadges | Nein | boolesch | Ohne | Zeigt die Seite mit den Abzeichen des Teilnehmers an |
| showLearnerGamification | Nein | boolesch | Ohne | Zeigt die Gamification-Seite des Teilnehmers an |
| showLearnerSkills | Nein | boolesch | Ohne | Zeigt die Kenntnisseite des Teilnehmers an |
| showLearnerNotifications | Nein | boolesch | Ohne | Zeigt die Benachrichtigungsseite des Teilnehmers an |
| showLearnerPage | Nein | boolesch | Ohne | Zeigt die Teilnehmerseite an |

**Anforderungsbeispiele.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**Antwort.** Der Vorgang reagiert mit einer HTTP 302-Umleitung zur angeforderten Seite. JSON wird nicht zurückgegeben. Eine Anforderung mit Parametern, die nicht kombiniert werden können, gibt HTTP 400 zurück. Öffnen Sie die Anforderung in einem Browser, der über eine angemeldete Teilnehmersitzung verfügt, um sie mit einem Testteilnehmerkonto zu testen.

**Beheben Sie diesen Vorgang.**

1. **Die Seite fordert zur Anmeldung auf** (Eigentümer: Teilnehmer): Der Teilnehmer meldet sich beim ALM-Konto für diese Region an. Wenn der Link auf einem anderen regionalen Host geöffnet wird, verwenden Sie den Host für das Konto des Teilnehmers (Eigentümer: Entwickler).
2. **Das falsche Objekt wird geöffnet** (Eigentümer: Entwickler): überprüft objectType und objectId und verwendet die ID, die ALM für dieses Objekt zurückgibt.
3. **Eine Zertifizierung öffnet eine unerwartete Version** (Eigentümer: Autor): Bestätigen Sie die Zertifizierungsversionen in Ihrem Testkonto und testen Sie dann deepLink mit einem Testteilnehmer.
4. **400 Ungültige Anforderung** (Eigentümer: Entwickler): widersprüchliche Parameter, wie resumeContent ohne objectId, werden entfernt.
5. **401 wird angezeigt**, obwohl keine Anmeldung aufgeführt ist (Eigentümer: Entwickler): Entfernen Sie einen unerwarteten Autorisierungs-Header und versuchen Sie es erneut. Wenn der Fehler weiterhin auftritt, wenden Sie sich an Ihr ALM-Supportteam.

## Endpunkt 3

**POST /jobAid/{jobAidId}/jobAidDownloaded**

**Zweck.** Zeichnet einen Downloadbericht für eine Arbeitshilfe auf. Rufen Sie sie auf, wenn ein Teilnehmer oder Administrator die Arbeitshilfe herunterlädt, sodass der Download im Bericht zur Arbeitshilfe angezeigt wird.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: admin:read. Dieser Vorgang zeichnet Aktivitäten auf, verwendet jedoch einen Lesebereich in der API-Referenz.

**Rate.** Teilnehmerkontext: 15 Anfragen pro Minute. Admin-Kontext: keine aufgeführt.

**Einschließen.** Nicht zutreffend.

**Parameter.**

| Name | In | Erforderlich | Typ | Beschreibung |
| --- | --- | --- | --- | --- |
| jobAidId | Pfad | Ja | Zeichenfolge | Öffentliche ID der Arbeitshilfe, einschließlich des Präfixes jobAid, wie jobAid:12345 |

**Anforderungstext.** Keine. Dieser Vorgang verwendet nur den Pfad.

**Anforderungsbeispiel.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Die API-Referenz beschreibt eine erfolgreiche Antwort mit einem leeren Objekt. HTTP 200 als Erfolg behandeln.

**Bestätigen Sie das Ergebnis.** Bitten Sie Ihren Administrator, den Bericht zur Arbeitshilfe in Ihrem Testkonto zu überprüfen. Der neue Download sollte nach dem Aufruf angezeigt werden.

**Beheben Sie diesen Vorgang.**

1. **400 Ungültige Anforderung, oder die ID wurde abgelehnt** (Eigentümer: Entwickler): die öffentliche ID mit dem Präfix jobAid senden. Ein Wert ohne Präfix kann fehlschlagen.
2. **Der Teilnehmer kann nicht auf die Arbeitshilfe zugreifen** (Eigentümer: Autor, dann Admin): bestätigen, dass die Arbeitshilfe veröffentlicht und der Zielgruppe des Teilnehmers zugewiesen wurde.
3. **Der Bericht zeigt den Download nicht an** (Eigentümer: Administrator): bestätigen, dass der Anruf erfolgreich zurückgegeben wurde und dass der Testdownload nach dem Anruf erfolgt ist.
4. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).

## Endpunkt 4

**POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**Zweck.** Setzt den Abschluss des angemeldeten Teilnehmers für einen adaptiven Kurs oder eine adaptive Lernprogramminstanz zurück. Dadurch werden der Abschluss und das Ergebnis zum Bestehen dieser Instanz gelöscht, was eine Änderung des Teilnehmerdatensatzes darstellt und keine schreibgeschützte Aktualisierung. Für einen Kurs werden auch die inaktiven Modulregistrierungen des Teilnehmers auf einen aktiven oder wartenden Status zurückgesetzt, es wird eine Fortschrittsbenachrichtigung gesendet und der Rollback für jeden alternativen Abschluss ausgelöst, der davon abhängt. Verwenden Sie sie nur, wenn Ihre Anwendung beabsichtigt, den Abschluss zurückzusetzen.

**Zugriff.** Teilnehmerkontext: Teilnehmer:write. Admin-Kontext: Nicht unterstützt.

**Rate.** 10 Anfragen pro Minute.

**Einschließen.** Nicht zutreffend.

**Parameter.**

| Name | In | Erforderlich | Typ | Beschreibung |
| --- | --- | --- | --- | --- |
| loID | Pfad | Ja | Zeichenfolge | Öffentliche ID des Kurses oder Lernprogramms, z. B. course:77341 oder learningProgram:9102 |
| loInstanceId | Pfad | Ja | Zeichenfolge | Öffentliche ID einer Instanz dieses Kurses oder Lernprogramms. Holen Sie sie aus der Dokumentation der Content-APIs |

**Regeln.** loId und loInstanceId müssen denselben Typ aufweisen. Es werden nur adaptive Kurse und adaptive Lernprogramme unterstützt. Ein Kurs oder Lernprogramm, der bzw. das nicht adaptiv ist, wird mit HTTP 400 und dem Titel `An internal error occurred` abgelehnt.

**Anforderungstext.** Keine. Dieser Vorgang verwendet nur den Pfad.

**Anforderungsbeispiel.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Die API-Referenz beschreibt eine 200 OK-Antwort mit einem leeren Textkörper bei Erfolg.

**In der API-Referenz aufgeführte Fehler.** Alle Rückgabewerte 400: ERROR_NOT_ENROLLED, ERROR_NOT_COMPLETED, ERROR_NOT_ELIGIBLE_FOR_ROLLBACK, ERROR_NOT_FOUND und ERROR_BAD_REQUEST. Diese Namen stammen aus der API-Referenz. In der Antwort kann eine abgelehnte Anforderung mit dem Titel &quot;`An internal error occurred`&quot; angezeigt werden. Entsprechen Sie daher dem HTTP-Status und den `title` und `source.info`, die Sie erhalten, nicht dem Namen in Großbuchstaben.

**Bestätigen Sie das Ergebnis.** Überprüfen Sie nach dem Anruf den Abschlussstatus des Teilnehmers für den Kurs oder das Lernprogramm in Ihrem Testkonto.

**Beheben Sie diesen Vorgang.**

1. **ERROR_NOT_ENROLLED** (Eigentümer: Administrator): bestätigen, dass der Teilnehmer für diese Instanz registriert ist. Bei diesem Vorgang wird der Teilnehmer nicht registriert.
2. **ERROR_NOT_COMPLETED** (Eigentümer: Autor): Bestätigen Sie die Abschlussanforderungen für den Kurs oder das Lernprogramm und stellen Sie sicher, dass der Teilnehmer sie erfüllt hat, bevor Sie erneut anrufen.
3. **ERROR_NOT_ELIGIBLE_FOR_ROLLBACK** (Eigentümer: Administrator oder Autor): die Instanzrichtlinie lässt diese Aktualisierung nicht zu. Versuch nicht, es zu erzwingen. Bitten Sie den Eigentümer, die Richtlinie zu bestätigen.
4. **ERROR_NOT_FOUND** (Eigentümer: Entwickler, dann Autor): beide IDs überprüfen, bestätigen Sie, dass die Instanz zum Kurs oder Lernprogramm gehört, und bestätigen Sie, dass die Instanz aktiv ist.
5. **ERROR_BAD_REQUEST** (Eigentümer: Entwickler): Überprüfen Sie, ob loId und loInstanceId vom gleichen Typ sind und ob es sich bei dem Objekt um einen adaptiven Kurs oder ein adaptives Lernprogramm handelt.
6. **401 Nicht autorisiert mit einem Teilnehmertoken** (Eigentümer: Integrationsadministrator): bestätigen, dass die Anwendung Teilnehmer hat:write. Ein Token, das nur Teilnehmer:read enthält, kann diesen Vorgang nicht aufrufen.
7. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): warten, bevor Sie es erneut versuchen. Das Limit beträgt 10 Anfragen pro Minute.

## Endpunkt 5

**GET /Ankündigungen**

**Zweck.** Listet die Mastertitel-Ankündigungen auf, die dem Teilnehmer zugewiesen sind, sodass Ihre App aktuelle Nachrichten anzeigen kann.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 15 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Standard | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- | --- |
| page[offset] | Nein | Ganzzahl | 0 | Ganze Zahl, 0 oder größer | Position des ersten zurückzugebenden Datensatzes |
| page[limit] | Nein | Ganzzahl | 10 | Bis zu 10 | Anzahl der Datensätze pro Seite |
| sort | Nein | Zeichenfolge | -liveDate | liveDate, -liveDate | Sortieren nach Live-Datum. liveDate ist aufsteigend und -liveDate ist absteigend |

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Das Datenarray enthält Ankündigungsressourcen. In der API-Referenz werden die Namen der Ankündigungsattribute nicht in dieser Ansicht aufgeführt. Ordnen Sie daher die Felder Ihrer Testantwort zu.

**Paging.** Navigieren Sie durch die Ergebnisse, indem Sie die Seitenbegrenzung zum Versatz hinzufügen. Beispiel: Anforderungsoffset 0 mit Limit 10, dann Offset 10 mit Limit 10.

**Beheben Sie diesen Vorgang.**

1. **Die Liste ist leer** (Eigentümer: Administrator): bestätigen Sie, dass die Ankündigung einer Gruppe zugewiesen ist, zu der der Teilnehmer gehört, und dass das Datum der Veröffentlichung verstrichen ist.
2. **400 Ungültige Anforderung für Seite[limit]** (Eigentümer: Entwickler): Verwenden Sie 10 oder weniger.
3. **400 Ungültige Anforderung für Sortierung** (Eigentümer: Entwickler): Verwenden Sie nur liveDate oder -liveDate, die Werte, die in den API-Referenzlisten aufgeführt sind.
4. **Ankündigungen werden auf allen Seiten wiederholt** (Eigentümer: Entwickler): stellen Sie sicher, dass der Versatz jedes Mal um das Seitenlimit zunimmt.

## Endpunkt 6

**GET /Ankündigungen/{id}**

**Zweck.** Gibt eine Ankündigung zurück, die dem Teilnehmer zugewiesen wurde. Verwenden Sie es für eine Detailansicht, nachdem der Teilnehmer ein Element aus der Liste ausgewählt hat.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 15 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | In | Erforderlich | Typ | Beschreibung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID der Ankündigung aus der Listenantwort. Die Ankündigung muss dem Teilnehmer zugewiesen werden. |

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Das Datenobjekt enthält eine Ankündigungsressource. Die API-Referenz führt die Ankündigungsattributnamen nicht in dieser Ansicht auf.

**Beheben Sie diesen Vorgang.**

1. **400 Fehlerhafte Anforderung mit dem Code OBJECT_DOESNT_EXIST** (Eigentümer: Entwickler, dann Administrator): bestätigen, dass die ID aus der Liste für denselben Teilnehmer und dieselbe Region stammt. Bitten Sie den Administrator, zu bestätigen, dass die Ankündigung vorhanden ist und der Gruppe des Teilnehmers zugewiesen ist.
2. **400 Fehlerhafte Anforderung ohne Code** (Eigentümer: Entwickler): überprüfen Sie den Pfad. Fügen Sie keine Abfrageparameter hinzu, die in der API-Referenz nicht aufgeführt sind.
3. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).

## Endpunkt 7

**GET /data**

**Zweck.** Gibt eine Liste mit Werten für einen Filter oder eine Auswahl zurück, z. B. Namen von Kenntnissen, Tag-Namen, Städtenamen oder Empfehlungskriterien. Jede Anforderung gibt eine Liste zurück.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 12 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Standard | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | Nein | boolesch | Ohne | true oder false | Gibt Qualifikationsnamen zurück. Die API-Referenz beschränkt diese Liste auf 100 Kenntnisnamen |
| filter.enrolled.skillName | Nein | boolesch | Ohne | true oder false | Gibt die Namen der Kenntnisse zurück, für die sich der Teilnehmer registriert hat. Die API-Referenz beschränkt diese Liste auf 100 Kenntnisnamen |
| filter.tagName | Nein | boolesch | Ohne | true oder false | Gibt Tag-Namen zurück |
| filter.cityName | Nein | boolesch | Ohne | true oder false | Gibt Städtenamen zurück |
| filter.recommendationCriteria | Nein | Zeichenfolge | Ohne | Produkt, Rolle, Ebene | Gibt die Namen der Empfehlungskriterien für den ausgewählten Typ zurück. |
| filter.showAllRecommendationsCriteria | Nein | boolesch | falsch | true oder false | Zeigt alle Empfehlungskriterien an, unabhängig von der Sichtbarkeit der Teilnehmer. Verwenden Sie es nur mit filter.recommendationCriteria |

**Regeln.**

- Senden Sie genau einen Selektor pro Anforderung. Setzen Sie ihn für einen Boolesche Wert-Selektor auf &quot;`true`&quot;, und lassen Sie die anderen Selektorparameter weg, anstatt sie auf &quot;`false`&quot; festzulegen. `filter.showAllRecommendationCriteria` ist eine Option für `filter.recommendationCriteria`, kein zweiter Selektor.
- Ein ausgewählter Boolesche Wert-Filter kann in Kombination mit einem anderen Selektor HTTP 400 &quot;Incorrect filter&quot; zurückgeben, einschließlich eines zweiten Boolesche Wert-Selektors, der auf `false` festgelegt ist. Gehen Sie nicht davon aus, dass jedes Parameterpaar abgelehnt wird: `filter.tagName=false&filter.cityName=false` kann HTTP 200 mit einer leeren `names`-Liste zurückgeben.
- Verwenden Sie für einen einzelnen Boolesche Wert-Selektor &quot;`true`&quot;, um die Liste abzurufen. `false` kann eine leere Liste zurückgeben. Eine Anforderung ohne Abfragezeichenfolge kann HTTP 400 mit &quot;Generischer Fehler&quot; zurückgeben. Überprüfen Sie Ihre Eingaben.&quot; Eine nicht zugehörige, nicht leere Abfrage kann stattdessen HTTP 200 mit einer leeren Liste zurückgeben. Weder eine leere Antwort noch HTTP 200 stellt daher fest, dass ein unterstützter Selektor verwendet wurde.
- filter.showAllRecommendationsCriteria hat keine Auswirkungen, wenn Sie andere Filter senden.

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**Beheben Sie diesen Vorgang.**

1. **400 Ungültige Anforderung mit &quot;Falscher Filter&quot;** (Eigentümer: Entwickler): Entfernen Sie alle anderen Selektorparameter, einschließlich der Boolesche Wert-Selektoren, die auf `false` festgelegt sind. Senden Sie einen unterstützten Selektor, z. B. `filter.tagName=true`, und überprüfen Sie die exakte Anforderungs-URL, bevor Sie es erneut versuchen.
2. **400 mit &quot;Allgemeiner Fehler. Überprüfe deine Eingaben.&quot; für eine abfragefreie Anforderung** (Eigentümer: Entwickler): Überprüfen Sie, ob die Anforderungs-URL keine Abfragezeichenfolge aufweist. Fügen Sie einen unterstützten Selektor hinzu und senden Sie ihn alleine. Verallgemeinern Sie diesen Fehler nicht auf alle nicht erkannten, nicht leeren Abfragen. können stattdessen eine leere HTTP 200-Antwort zurückgeben. Keine Änderung der Administrator- oder Autor-Konfiguration ist eine Korrektur für einen fehlenden Selektor.
3. **400 Ungültige Anforderung für Empfehlungskriterien** (Eigentümer: Administrator): bestätigen, dass Empfehlungsfunktionen für das Konto aktiviert sind und dass der angeforderte Kriterientyp aktiviert ist.
4. **400 Fehlerhafte Anforderung für Stufe** (Eigentümer: Administrator): bestätigen, dass Stufenkriterien für das Konto aktiviert sind.
5. **Leere Namen** (Eigentümer: Entwickler, dann Administrator): bestätigen, dass ein unterstützter Selektor vorhanden ist und dass sein Boolesche Wert-Wert `true` ist, sofern zutreffend. Bitten Sie dann den Administrator, zu bestätigen, dass das Konto über Daten für diesen Selektor verfügt, z. B. veröffentlichte Kenntnisse oder Tags.
6. **Es fehlen erwartete Qualifikationsnamen** (Eigentümer: Autor): bestätigen, dass die Kenntnisse mit veröffentlichten Lerninhalten verknüpft sind, die der Teilnehmer sehen kann.

## Endpunkt 8

**GET /data/filters**

**Zweck.** Gibt Filterwerte für Katalogbeschriftungen oder strukturierte Positionen zurück. Verwenden Sie die Werte, um Filtermenüs für die Suche zu erstellen.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 15 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- |
| type | Ja | Zeichenfolge | catalogLabel, structuredLocations | Der zurückzugebende Filtertyp |
| Gebietsschema | Nein | Zeichenfolge | Ein Gebietsschemacode, der von Ihrem Konto unterstützt wird | Sprache für strukturierte Ortsnamen. Wenn Sie es weglassen, wird das Standardgebietsschema verwendet. Die Ergebnisse der Katalogbeschriftung werden nicht geändert. |

**Regeln.**

- catalogLabel gibt die Beschriftungen zurück, die die Teilnehmer sehen können. Wenn das Konto den Teilnehmern keine Katalogbeschriftungen anzeigt, ist die Filterliste leer.
- structuredLocations erfordert die Einstellung &quot;Strukturierte Positionen&quot; für das Konto. Andernfalls gibt die Anforderung einen 400-Fehler zurück.

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

Katalogbeschriftungsfilter geben einen einzelnen Textwert als Wert zurück. Strukturierte Positionsfilter geben eine wertvolle Liste von Positionsobjekten zurück. Bei strukturierten Speicherorten lautet die Filter-ID locationId. Verwenden Sie ihn in der Suche als filter.lo.locationId. Die Felder countryId, countryStateId und countryStateCityId bleiben in jedem Gebietsschema gleich. Die Felder für Land, Bundesland und Stadt verwenden das von Ihnen angeforderte Gebietsschema bzw. das Standardgebietsschema, wenn Sie das Gebietsschema nicht angeben.

**Beheben Sie diesen Vorgang.**

1. **400 Ungültige Anforderung für Typ** (Eigentümer: Entwickler): catalogLabel oder structuredLocations genau wie geschrieben verwenden.
2. **400 Ungültige Anforderung für structuredLocations** (Eigentümer: Administrator): bitten Sie einen Administrator, zu bestätigen, dass strukturierte Speicherorte für das Konto aktiviert sind. Durch die Vorgänge in diesem Handbuch werden die Kontoeinstellungen nicht geändert.
3. **Leere Filter für catalogLabel** (Eigentümer: Administrator): bestätigen, dass Katalogbeschriftungen vorhanden sind und für Teilnehmer in den Kontoeinstellungen sichtbar sind.
4. **Standortnamen entsprechen nicht der erwarteten Sprache** (Eigentümer: Entwickler, dann Administrator): einen anderen Gebietsschemacode testen. Vergewissern Sie sich, dass die Standortnamen in dieser Sprache für das Konto verfügbar sind.

## Endpunkt 9

**GET /search**

**Zweck.** Durchsucht Lerninhalte, Kenntnisse, Abzeichen, Kataloge und Tags für den angemeldeten Teilnehmer unter Verwendung von Abfrageparametern. Verwenden Sie es für einfache Suchseiten. Verwenden Sie für große Filtersätze [Endpunkt 10](#endpoint-10).

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** Die API-Referenz zeigt 10 Anfragen pro Minute an. Behandeln Sie dies als Informationsbeschriftung.

**Einschließen.** Unterstützt. Die einzige Beziehung eines Suchergebnisses ist `model`. Daher muss jeder Include-Pfad mit `model` beginnen. Trennen Sie mehrere Pfade durch Kommas.

**Parameter.** Trennen Sie bei Arrayparametern mehrere Werte durch Kommas.

| Name | Erforderlich | Typ | Standard | Zulässige Werte oder Formate | Beschreibung |
| --- | --- | --- | --- | --- | --- |
| mitrechnen | Nein | Zeichenfolge | Ohne | `model` oder ein Pfad, der mit `model` beginnt | Fügt dem enthaltenen Array die zugeordnete Ressource hinzu. Ein Wert, der nicht mit `model` beginnt, z. B. `course`, gibt HTTP 400 mit dem Titel `Model path doesn't exist` zurück. |
| page[cursor] | Nein | Zeichenfolge | Ohne | Cursor eines vorherigen nächsten Links | Ruft die nächste Ergebnisseite ab |
| page[limit] | Nein | Ganzzahl | 10 | Bis zu 10 | Datensätze pro Seite |
| Abfrage | Nein | Zeichenfolge | Ohne | Beliebiger Suchtext | Text suchen |
| filter.loTypes | Nein | Feld | Kurs | Kurs, learningProgram, jobAid, Zertifizierung, Abzeichen, Kenntnisse, Katalog, Tag | Typen der zurückzugebenden Ergebnisse |
| filter.catalogIds | Nein | Feld | Ohne | Katalogkennungen | Beschränkt die Ergebnisse auf die aufgelisteten Kataloge |
| filter.learnerState | Nein | Feld | Ohne | Registriert, abgeschlossen, gestartet, nicht registriert | Teilnehmerstatus für die Rückkehr |
| filter.snippetTypes | Nein | Feld | Ohne | Mindestens eines der folgenden Elemente: catalogName, catalogDescription, courseName, courseDescription, courseOverview, courseTag, badgeName, skillName, skillName, skillDescription, moduleName, moduleTag, lpName, lpDescription, lpOverview, jobAidName, jobAidDescription, jobAidTag, certificationName, certificationDescription, certificationOverview, note, discussion, embedLpTag, embedLpDesc, embedLpName, embedLpName, embedLpTag Übersicht, certificationTag, lpTag, recProductName, recRoleName, loMetadata | Zu suchende Felder |
| sort | Nein | Zeichenfolge | Relevanz | Relevanz, Name, -Name, -date, Bewertung, -rating, Effektivität, dateCreated, -dateCreated | Sortierreihenfolge |
| filter.skillName | Nein | Feld | Ohne | Genaue Namen der Kenntnisse | Beschränkt die Ergebnisse auf die aufgelisteten Kenntnisse |
| filter.skill.level | Nein | Feld | Ohne | Genaue Namen der Kenntnisstufen | Beschränkt die Ergebnisse auf die aufgelisteten Kenntnisstufen |
| filter.tagName | Nein | Feld | Ohne | Exakte Tag-Namen | Beschränkt die Ergebnisse auf die aufgelisteten Tags |
| Sprache | Nein | Feld | Ohne | Sprachcodes wie en, fr oder ja | Einzuschließende Sprachen |
| filter.skill.type | Nein | Zeichenfolge | Ohne | Kenntnistyp | Beschränkt die Qualifikationsergebnisse auf einen Qualifikationstyp |
| filter.skill.external.all | Nein | boolesch | Ohne | true oder false | Wenn dieser Wert wahr ist, werden alle externen Kenntnisse einbezogen |
| filter.duration.range | Nein | Feld | Ohne | Bereiche wie 0-200,300-1200 | Einzuschließende Dauerbereiche |
| filter.loFormat | Nein | Feld | Ohne | Aktivität, Gemischt, Klassenzimmer, Selbststudium, virtuelles Klassenzimmer | Bereitstellungsformate |
| filter.ignoreHigherOrderLOEnrollment | Nein | boolesch | falsch | true oder false | Wenn dieser Wert wahr ist, werden Kurse aufgelistet, die zu einem Lernobjekt höherer Ordnung gehören, wenn der Teilnehmer bei ihnen registriert ist. |
| filter.ignoreEnhancedLP | Nein | boolesch | korrekt | true oder false | Wenn &quot;false&quot;, umfasst erweiterte Lernprogramme |
| filter.priceRange | Nein | Feld | Ohne | Bereiche wie 0-200,300-1200 | Einzuschließende Preisbereiche |
| filter.cityName | Nein | Feld | Ohne | Genaue Städtenamen | Begrenzt die Ergebnisse auf die aufgelisteten Städte |
| filter.lo.locationId | Nein | Feld | Ohne | Ein Positionspfad mit einer, zwei oder drei Ebenen: Land, Land und Staat oder Land, Staat und Stadt | Filtert Lernobjekte nach Standort. Rufen Sie die IDs von GET /data/filters mit dem Typ structuredLocations ab. Trennen Sie die Ebenen durch ein vertikales Balkenzeichen. Codieren Sie die vertikale Leiste in der URL als %7C. |
| filter.announcementGroups | Nein | Feld | Ohne | Ankündigungsgruppen-IDs | Beschränkt die Ergebnisse auf die aufgelisteten Gruppen |
| filter.price | Nein | Zeichenfolge | Ohne | kostenlos oder kostenpflichtig | Kostenlose oder kostenpflichtige Lernobjekte |
| matchType | Nein | Zeichenfolge | Ausdruck | phrase_and_match, phrase, match, bool | Übereinstimmung der Abfragewörter. Wenn der Modus advancedSearch ist, wird nur phrase_and_match akzeptiert. |
| Betriebsart | Nein | Zeichenfolge | classicSearch | advancedSearch, classicSearch | Suchmodus. advancedSearch benötigt matchType=phrase_and_match. Mit dem standardmäßigen matchType (phrase) gibt die Anfrage HTTP 400 zurück und die Meldung &quot;Erweiterte Suche unterstützt den Ausdrucksübereinstimmungstyp nicht&quot; wird angezeigt. Ein anderer Wert gibt HTTP 400 mit dem Titel `Field Type incorrect` zurück. |
| autoCompleteMode | Nein | boolesch | korrekt | true oder false | Schalter für Auto-Vervollständigung. Im Suchmodus setzt der Dienst ihn immer auf true |
| persistSearchHistory | Nein | boolesch | korrekt | true oder false | Speichert die Abfrage, um Suchvorschläge einzugeben |
| stielig | Nein | boolesch | falsch | true oder false | Verwendet Wortabstammung beim Abgleichen |
| highlightResults | Nein | boolesch | korrekt | true oder false | Markiert übereinstimmenden Text in Snippets |
| sortLanguage | Nein | Feld | Ohne | Bis zu 4 Sprachcodes | Sprachreihenfolge für Namenssortierungen |
| filter.creationDate.range | Nein | Feld | Ohne | Ein Bereich mit Anfang und Ende im ISO 8601 Format | Erstellungsdatumsbereich |
| filter.excludeAdaptiveLps | Nein | boolesch | Ohne | true oder false | Wenn dieser Wert wahr ist, werden adaptive Lernprogramme ausgeschlossen. |
| filter.alternateCompleteLo.mode | Nein | Zeichenfolge | Ohne | Union, Schnittmenge | enthält Elemente mit alternativer Vervollständigung mit normalen Ergebnissen. gibt nur die alternativen Vervollständigungselemente zurück. |
| filter.alternateCompleteLo.exclude | Nein | Zeichenfolge | Ohne | completed | Teilnehmerstatus zum Ausschließen von Ergebnissen mit alternativem Abschluss |

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

Das Metaobjekt enthält formalCount und informellCount, wenn der Dienst sie zurückgibt. Das Verknüpfungsobjekt enthält &quot;self&quot; und, wenn eine andere Seite vorhanden sein kann, &quot;next&quot;. Verwenden Sie den Wert page[cursor] im nächsten Link, um die nächste Seite zu laden. Eine ganze Seite kann einen nächsten Link zurückgeben, auch wenn keine Ergebnisse übrig bleiben. Beenden Sie diesen Vorgang, wenn eine Seite eine leere Datenliste zurückgibt oder keinen nächsten Link hat.

**Beheben Sie diesen Vorgang.**

1. **Wenige oder keine Ergebnisse** (Eigentümer: Autor): bestätigen, dass der Inhalt veröffentlicht und für die Teilnehmer sichtbar ist. (Eigentümer: Administrator): bestätigen Sie den Katalog und die Einstellungen für die Teilnehmersichtbarkeit. (Eigentümer: Entwickler): Entfernen Sie jeweils einen Filter, um den Filter zu finden, der die Ergebnisse zu stark einengt.
2. **400 Fehlerhafte Anforderung für einen Wert** (Eigentümer: Entwickler): die zulässigen Werte genau wie geschrieben verwenden, einschließlich Groß-/Kleinschreibung, z. B. nicht registriert.
3. **Die nächste Seite wird frühzeitig wiederholt oder beendet** (Eigentümer: Entwickler): Verwenden Sie den neuesten nächsten Link. Verwenden Sie einen alten Cursor nicht mit einer anderen Abfrage wieder.
4. **Einschließen fügt nichts hinzu** (Eigentümer: Entwickler, dann Administrator): ohne &quot;Einschließen&quot; beginnen und jeweils einen &quot;Einschließen&quot; hinzufügen. Bitten Sie den Administrator, zu bestätigen, dass die zugehörige Ressource für den Teilnehmer sichtbar ist.
5. **400 mit dem Titelmodellpfad ist nicht vorhanden** (Eigentümer: Entwickler): Der Include-Pfad muss mit `model` beginnen. Verwenden Sie `include=model`, keinen Typnamen wie `course`.
6. **400, wenn der Modus advancedSearch** ist (Eigentümer: Entwickler): `matchType=phrase_and_match` mit `mode=advanceSearch` senden. Der Standardübereinstimmungstyp wird in diesem Modus abgelehnt.
7. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): auf den `Retry-After`-Wert warten, bevor Sie es erneut versuchen. Die in der API-Referenz angezeigte Rate beträgt 10 Anfragen pro Minute, und das erzwungene Limit kann abweichen.

## Endpunkt 10

**POST /search/query**

**Zweck.** Führt die gleiche Suche wie [Endpunkt 9](#endpoint-9) aus, mit dem Suchtext und den Filtern in einem JSON-Textkörper. Verwenden Sie diese Option, wenn Sie über viele Filterwerte verfügen oder strukturierte Filterlisten senden möchten.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 20 Anfragen pro Minute.

**Einschließen.** Unterstützt. Legen Sie &quot;include&quot; in der URL fest.

**Wohin geht jede Einstellung?** Legen Sie &quot;include&quot;, &quot;page[cursor]&quot;, &quot;page[limit]&quot; fest und sortieren Sie diese nur in der URL. Der Dienst ersetzt alle Werte für diese vier Einstellungen im Textkörper durch die URL-Werte (oder die Standardwerte), sodass Textkörper-Werte keine Auswirkungen haben. Legen Sie den Suchtext und Filter im Textkörper fest.

**URL-Parameter.**

| Name | Erforderlich | Typ | Standard | Beschreibung |
| --- | --- | --- | --- | --- |
| mitrechnen | Nein | Zeichenfolge | Ohne | Kommagetrennte verwandte Modelle |
| page[cursor] | Nein | Zeichenfolge | Ohne | Cursor eines vorherigen nächsten Links |
| page[limit] | Nein | Ganzzahl | 10 | Datensätze pro Seite. Bis zu 10 |
| sort | Nein | Zeichenfolge | Relevanz | Zulässige Werte wie bei der GET-Suche |

**Anforderungstext (einsatzbereit).** Der Textkörper ist optional. Es ist ein flaches JSON-Objekt. Ersetzen Sie die Beispielwerte, bevor Sie die Anforderung senden.

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**Textfelder.** Der Textkörper enthält den Suchtext und Filter. Setze jedes Feld auf die oberste Ebene des JSON-Objekts, wie im Beispiel gezeigt. Gliedern Sie die Felder nicht in ein Daten- oder Attributobjekt ein, obwohl das searchQuery-Modell in der API-Referenz diese Struktur anzeigt. Die Feldnamen stimmen mit den Parameternamen in [Endpunkt 9](#endpoint-9) überein, mit Ausnahme der vier oben genannten Nur-URL-Einstellungen. Die API-Referenz listet Empfehlung-, Verfügbarkeits- und Sitzungsfilter im Textkörpermodell ohne Beschreibungen auf, sodass sie in diesem Handbuch nicht dokumentiert werden. Testen Sie jedes Feld, das Sie in Ihrem Testkonto verwenden, bevor Sie sich in der Produktion darauf verlassen.

- Text suchen: Abfrage
- Typen und Kataloge: filter.loTypes, filter.catalogIds
- Teilnehmerstatus: filter.learnerState
- Zu suchende Felder: filter.snippetTypes
- Kenntnisse und Tags: filter.skillName, filter.skill.level, filter.skill.type, filter.skill.external.all, filter.tagName
- Sprachen: Sprache, sortLanguage
- Laufzeit und Preis: filter.duration.range, filter.priceRange, filter.price
- Bereitstellung und Registrierung: filter.loFormat, filter.ignoreHigherOrderLOEnrollment, filter.ignoreEnhancedLP, filter.excludeAdaptiveLps
- Standort und Gruppen: filter.cityName, filter.lo.loactionId, filter.annoandedGroups
- Erstellungsdatum: filter.creationDate.range
- Alternativer Abschluss: filter.alternativeCompleteLo.mode, filter.alternativeCompleteLo.exclude
- Zuordnen und Anzeigen: matchType, stemmed, highlightResults, persistSearchHistory

**Anforderungsbeispiel (URL).**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Senden Sie dann den oben gezeigten einsatzbereiten Text.

**Antwort.** Die Antwort entspricht [Endpunkt 9](#endpoint-9): ein Datenarray mit Suchergebnissen mit Metazahlen und einem nächsten Link, wenn mehr Ergebnisse vorhanden sind.

**Bestätigen Sie das Ergebnis.** Überprüfen Sie, ob die Ergebnisse mit der Abfrage und den von Ihnen gesendeten Filtern übereinstimmen. Vergleichen Sie in Ihrem Testkonto ein Ergebnis mit derselben Suche in der Teilnehmererfahrung.

**Beheben Sie diesen Vorgang.**

1. **400 Fehlerhafte Anforderung für einen Textkörperwert** (Eigentümer: Entwickler): Überprüfen Sie die zulässigen Werte für filter.loTypes, filter.learnerState, filter.loFormat und matchType. Korrigieren Sie den Wert, bevor Sie die Anforderung erneut senden.
2. **Das Seitenformat oder die Sortierung im Textkörper gilt nicht** (Eigentümer: Entwickler): verschieben Sie die Seite[limit], die Seite[cursor], schließen Sie die URL ein und sortieren Sie sie.
3. **Die Ergebnisse spiegeln Ihre Filter nicht wider** (Eigentümer: Entwickler): bestätigen, dass der Textkörper eine gültige JSON-Datei ist, dass die Feldnamen mit der obigen Liste übereinstimmen und dass Arrays die JSON-Arraysyntax verwenden.
4. **Leere Ergebnisse** (Eigentümer: Autor, dann Admin): folgen denselben Prüfungen wie [Endpunkt 9](#endpoint-9).
5. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): warten, bevor Sie es erneut versuchen. Das Limit beträgt 20 Anfragen pro Minute.

## Endpunkt 11

**GET /search/suggestions**

**Zweck.** Gibt Suchvorschläge für ein Suchfeld zurück. Verwenden Sie learnerHistory für Vorschläge, die auf den eigenen Suchen des Teilnehmers basieren, und accountHistory für beliebte Suchen im gesamten Konto.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 20 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Standard | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- | --- |
| begrenzen | Nein | Ganzzahl | 10 | Bis zu 10 für accountHistory. Die API-Referenz listet bis zu 200 für learnerHistory auf | Anzahl der zurückzugebenden Vorschläge |
| suggestionType | Nein | Zeichenfolge | learnerHistory | learnerHistory, accountHistory | Quelle der Vorschläge |
| Abfrage | Nein | Zeichenfolge | Ohne | Beliebiger Suchtext | Zuzuordnender Text. In der API-Referenz steht, dass dies nur mit accountHistory funktioniert |
| Sprache | Nein | Feld | Ohne | Sprachcodes wie en, fr oder ja. Trennen Sie mehrere Werte durch Kommas | Zu berücksichtigende Sprachen |

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Das Datenarray enthält searchSuggestion-Ressourcen. In der API-Referenz werden die Attributnamen nicht aufgeführt. Bestätigen Sie daher die Felder in Ihrer Testantwort.

**Beheben Sie diesen Vorgang.**

1. **learnerHistory gibt keine Vorschläge zurück** (Eigentümer: Entwickler): Überprüfen Sie, ob Ihre Suchaufrufe die Abfrage speichern. Verwenden Sie persistSearchHistory=true, der Standardwert, in [Endpunkt 9](#endpoint-9) oder [Endpunkt 10](#endpoint-10). Testen Sie es dann mit einem Teilnehmer, der Suchvorgänge ausgeführt hat.
2. **accountHistory gibt keine Vorschläge zurück** (Eigentümer: Administrator): accountHistory verwendet beliebte Suchvorgänge im gesamten Konto. Bestätigen Sie, dass das Konto über Suchaktivität verfügt, und versuchen Sie es mit einer kürzeren Abfrage.
3. **400 Ungültige Anforderung für Limit** (Eigentümer: Entwickler): Verwenden Sie 10 oder weniger für accountHistory. Verwenden Sie 200 oder weniger für learnerHistory.
4. **Abfragetext hat keine Auswirkungen** (Eigentümer: Entwickler): send suggestionType=accountHistory mit Abfrage. Die API-Referenz besagt, dass die Abfrage nur mit &quot;accountHistory&quot; funktioniert.
5. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).
6. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): warten, bevor Sie es erneut versuchen. Das Limit beträgt 20 Anfragen pro Minute. Reduzieren Sie die Eingabe, damit jeder Tastaturbefehl keine Anforderung sendet.

## Endpunkt 12

**GET /social/search**

**Zweck.** Durchsucht Social-Learning-Boards und Beiträge für den angemeldeten Teilnehmer. Verwenden Sie es für eine Community-Suchseite.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 15 Anfragen pro Minute.

**Einschließen.** Unterstützt. Trennen Sie mehrere Werte durch Kommas.

**Parameter.**

| Name | Erforderlich | Typ | Standard | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- | --- |
| mitrechnen | Nein | Zeichenfolge | Ohne | Durch Kommas getrennte Modellnamen | Fügt dem enthaltenen Array verwandte Ressourcen hinzu. |
| page[cursor] | Nein | Zeichenfolge | Ohne | Cursor eines vorherigen nächsten Links | Ruft die nächste Ergebnisseite ab |
| page[limit] | Nein | Ganzzahl | 10 | Bis zu 10 | Datensätze pro Seite |
| Abfrage | Nein | Zeichenfolge | Ohne | Beliebiger Suchtext | Text suchen |
| filter.socialTypes | Nein | Feld | Steckplatte | Vorstand, Beitrag | Art des sozialen Ergebnisses. Senden eines Werts pro Anforderung |
| filter.snippetTypes | Nein | Feld | Ohne | Die API-Referenz listet die zulässigen Werte für diesen Vorgang nicht auf | Zu suchende Felder |
| sort | Nein | Zeichenfolge | Relevanz | Relevanz | Nur die Relevanzsortierung ist verfügbar. |
| Sprache | Nein | Feld | Ohne | Sprachcodes, wie z. B. en | Zu berücksichtigende Sprachen |
| restrictedScopeWrite | Nein | boolesch | falsch | true oder false | Wendet die Suche auf Boards an, für die der Teilnehmer die Schreibberechtigung hat, wie in der API-Referenz beschrieben |
| boardId | Nein | Zeichenfolge | Ohne | Board-ID | Beschränkt die Suche auf ein Board. Funktioniert nur, wenn filter.socialTypes veröffentlicht wird |

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Die Ergebnisse verwenden den searchResult-Typ wie in [Endpunkt 9](#endpoint-9). In der API-Referenz wird nicht angegeben, welche Attribute zu sozialen Ergebnissen gehören. Überprüfen Sie daher die Felder in Ihrer Testantwort.

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

Die obigen Werte sind Beispiele.

**Beheben Sie diesen Vorgang.**

1. **Beiträge werden nicht angezeigt** (Eigentümer: Entwickler): bestätigen, dass filter.socialTypes post ist. Senden Sie einen filter.socialTypes-Wert pro Anforderung.
2. **boardId wird ignoriert** (Eigentümer: Entwickler): boardId funktioniert nur, wenn filter.socialTypes veröffentlicht wird. Entfernen Sie es für Board-Suchen.
3. **Ein Board oder Beitrag fehlt** (Eigentümer: Administrator): Überprüfen Sie, ob der Teilnehmer in Ihren Admin-Einstellungen Zugriff auf das Board hat. In der API-Referenz werden die Zugriffsregeln für Boards nicht beschrieben.
4. **Unerwartete Ergebnisse mit restrictedScopeWrite** (Eigentümer: Administrator): Überprüfen Sie, für welche Boards der Teilnehmer Schreibberechtigungen hat. Dann mit und ohne Parameter testen.
5. **Leere Ergebnisse für eine gültige Abfrage** (Eigentümer: Entwickler, dann Administrator): entfernen Sie den Sprach- und Snippet-Filter und fügen Sie sie nacheinander wieder hinzu. Vergewissern Sie sich, dass der Inhalt des Boards oder Beitrags veröffentlicht und für den Teilnehmer sichtbar ist.
6. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).
7. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): warten, bevor Sie es erneut versuchen. Das Limit beträgt 15 Anfragen pro Minute.

## Endpunkt 13

**GET /uploadInfo**

**Zweck.** Gibt Informationen zur Inhaltsaktualisierung zurück. Die API-Referenz definiert die Antwortfelder nicht. Bestätigen Sie sie daher in Ihrem Testkonto, bevor Sie darauf aufbauen.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 15 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.** Keine Abfrageparameter.

**Anforderungsbeispiel.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Die Antwort ist entweder ein leeres Objekt oder eine Gruppe von Upload-Details. Die API-Referenz definiert die Upload-Detailfelder nicht, daher sollten Sie sie nicht hartcodieren.

**Beheben Sie diesen Vorgang.**

1. **Ein leeres Objekt wurde zurückgegeben** (Eigentümer: Entwickler): Ein leeres Objekt ist eine gültige Antwort in der API-Referenz. Behandeln Sie es nicht allein als Fehler. Bestätigen Sie das erwartete Verhalten in Ihrem Testkonto, bevor Sie sich darauf verlassen.
2. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).
3. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): warten, bevor Sie es erneut versuchen. Das Limit beträgt 15 Anfragen pro Minute.

## Endpunkt 14

**GET /uploadSignature**

**Zweck.** Gibt eine Signatur für den zu_signierenden Wert zurück, den Sie senden. Verwenden Sie sie, wenn Ihr Fluss für das Hochladen von Inhalten einen signierten Wert erfordert.

**Zugriff.** Teilnehmerkontext: Teilnehmer:read. Admin-Kontext: Nicht unterstützt.

**Rate.** 15 Anfragen pro Minute.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- |
| to_sign | Ja | Zeichenfolge | Beliebige Zeichenfolge | Der to_sign-Wert, der signiert werden soll. Die API-Referenz beschreibt ihr Format nicht |
| DatumZeit | Ja | Zeichenfolge | Beliebige Zeichenfolge | Datum und Uhrzeit der Anforderung. Die API-Referenz beschreibt ihr Format nicht |

**Anforderungsbeispiel.** Beide Werte mit URL kodieren.

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Das Feld Signatur befindet sich auf der obersten Ebene der Antwort. Die Antwort ist nicht in ein Datenobjekt eingeschlossen.

```json
{
  "Signature": "<signature-value>"
}
```

**Beheben Sie diesen Vorgang.**

1. **400 Ungültige Anforderung** (Eigentümer: Entwickler): Sowohl to_sign als auch datetime sind erforderlich. Überprüfen Sie die Parameternamen, und codieren Sie beide Werte mit einer URL.
2. **Signatur in der Antwort fehlt** (Eigentümer: Entwickler): vergewissern Sie sich, dass die Antwort das Signature-Objekt oben ist und dass Sie den uploadSignature-Pfad anstelle von uploadInfo aufrufen.
3. **Der Upload wird abgelehnt, nachdem Sie die Signatur verwendet haben** (Eigentümer: Entwickler): Die API-Referenz beschreibt nicht, wie lange eine Signatur gültig bleibt oder wie das Upload-Ziel sie überprüft. Fordern Sie für jeden Upload-Versuch eine neue Signatur an, anstatt eine alte Signatur erneut zu verwenden.
4. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).
5. **429 Zu viele Anforderungen** (Eigentümer: Entwickler): warten, bevor Sie es erneut versuchen. Das Limit beträgt 15 Anfragen pro Minute.

## Endpunkt 15

**GET /elthor/check**

**Zweck.** Überprüft, ob eine Version der Desktop-Applikation (elthor) unterstützt wird. Die Antwort gibt einen OK-Wert von &quot;true&quot; oder &quot;false&quot; zurück.

**Zugriff.** Teilnehmerkontext: Nicht unterstützt. Admin-Kontext: admin:read.

**Rate.** In der API-Referenz wird kein Ratenlimit für diesen Vorgang aufgeführt.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- |
| Version | Ja | Zeichenfolge | Vier ganze Zahlen, getrennt durch Punkte, wie 1.0.1.325 | Die zu überprüfende Version der Desktop-Applikation |

**Anforderungsbeispiel.** Dieser Vorgang hat keinen Anforderungstext.

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Die Antwort ist ein flaches Objekt. Es ist nicht in ein Datenobjekt eingeschlossen.

```json
{
  "ok": true
}
```

**Was das Ergebnis bedeutet.** Die API-Referenz definiert nicht die Regel hinter dem OK-Wert. Verwenden Sie dieses Ergebnis nicht als Ihre einzige Versionskontrolle. Bestätigen Sie das erwartete Verhalten mit Ihrem ALM-Kontakt, bevor Sie sich darauf verlassen.

**Beheben Sie diesen Vorgang.**

1. **400 Ungültige Anforderung** (Eigentümer: Entwickler): Die Version muss genau vier ganze Zahlen enthalten, die durch Punkte getrennt sind, z. B. 1.0.1.325. Entfernen Sie Buchstaben, Leerzeichen und Präfixe wie z. B. v.
2. **ok ist falsch für eine Version, die übergeben werden soll** (Eigentümer: Entwickler): bestätigen, dass die Versionszeichenfolge mit der Version übereinstimmt, die die Desktop-App meldet. Bestätigen Sie dann das erwartete Verhalten mit Ihrem ALM-Kontakt, wie oben beschrieben.
3. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Für diesen Vorgang ist ein Admin-Kontext-Token mit admin:read erforderlich. Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1). Ein Autor kann diesen Bereich nicht gewähren.

## Endpunkt 16

**GET /bulkimport/cansync**

**Zweck.** Überprüft, ob der Massenimport jetzt Inhalte oder Metadatendateien akzeptieren kann. Rufen Sie diesen Vorgang auf, bevor Sie Dateien in den FTP-Ordner kopieren. In der API-Referenz wird angegeben, dass diese Dateien erst nach dem Erfolg kopiert werden sollen.

**Zugriff.** Teilnehmerkontext: Nicht unterstützt. Admin-Kontext: admin:write. Dieser Vorgang verwendet eine GET-Anforderung, erfordert jedoch den Bereich admin:write.

**Rate.** In der API-Referenz wird kein Ratenlimit für diesen Vorgang aufgeführt.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- |
| migrationProjectId | Nein | Ganzzahl | ID Ihres Migrationsprojekts | Erforderlich, wenn mehr als ein API-Migrationsprojekt im Konto aktiviert ist oder wenn Sie ein bestimmtes Projekt als Ziel angeben möchten |

**Anforderungsbeispiel.** Dieser Vorgang hat keinen Anforderungstext.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Das Ergebnis enthält einen Ergebniscode, und beide Ergebnisse verwenden das in [Fehlerbehebung](#troubleshoot-errors) beschriebene Fehlerformat.

- **Erfolg:** HTTP 200 mit dem Code BULKIMPORT_CAN_SYNC_NOW. Kopieren Sie die Dateien erst, wenn Sie dieses Ergebnis erzielt haben.
- **Nicht bereit:** Ein Fehler mit dem Code BULKIMPORT_ERROR_CANNOT_SYNC und eine Detailmeldung, in der der Grund erläutert wird.

Lesen Sie den Code, nicht nur den HTTP-Status. Die API-Referenz listet die Erfolgsantwort als leeres Objekt auf. Daher sollten Sie den Code verwenden, um die Ergebnisse voneinander zu unterscheiden.

**Beheben Sie diesen Vorgang.**

1. **BULKIMPORT_ERROR_CANNOT_SYNC wird zurückgegeben** (Eigentümer: Entwickler): Lesen Sie die Detailmeldung für den Grund. Bitten Sie dann einen Administrator, zu bestätigen, dass die Massenimport-Einrichtung für das Konto korrekt ist (Eigentümer: Administrator). Versuchen Sie es erneut, nachdem der Administrator es bestätigt hat.
2. **Mehrere API-Migrationsprojekte sind aktiviert** (Eigentümer: Entwickler): Fügen Sie der Anforderung migrationProjectId hinzu.
3. **Dateien wurden vor dem Erfolgsergebnis kopiert** (Eigentümer: Entwickler): Entfernen Sie die kopierten Dateien aus dem FTP-Ordner, rufen Sie diesen Vorgang erneut auf, und kopieren Sie die Dateien erst nach BULKIMPORT_CAN_SYNC_NOW.
4. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Das Token benötigt den Bereich &quot;admin:write&quot;. Ein Teilnehmertoken funktioniert bei diesem Vorgang nicht. Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).

## Endpunkt 17

**GET /bulkimport/runStatus**

**Zweck.** Gibt den Status eines Massenimportlaufs zurück. Wenn ein Auftrag eine Fehlerdatei enthält, enthält die Antwort einen temporären Download-Link dafür.

**Zugriff.** Teilnehmerkontext: Nicht unterstützt. Admin-Kontext: admin:write.

**Rate.** In der API-Referenz wird kein Ratenlimit für diesen Vorgang aufgeführt.

**Einschließen.** Nicht unterstützt.

**Parameter.**

| Name | Erforderlich | Typ | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- |
| migrationProjectId | Ja | Ganzzahl | ID Ihres Migrationsprojekts | Das API-Migrationsprojekt, dem die Ausführung gehört |
| sprintId | Ja | Ganzzahl | Die Sprint-ID für das Migrationsprojekt | Der Sprint, der die Ausführung enthält |
| sprintRunId | Ja | Ganzzahl | Die Sprint-Lauf-ID für diesen Sprint | Der zu überprüfende Run |

**Anforderungsbeispiel.** Dieser Vorgang hat keinen Anforderungstext.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Eine erfolgreiche Antwort hat den Titel MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY und ein migrationStatusResponse-Objekt. Die API-Referenz definiert nicht die Felder innerhalb von migrationStatusResponse.

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**Links herunterladen.** Die Werte errorCsvLink und errorLogLink sind temporäre Verknüpfungen. Sie verfallen 7 Tage nach der Generierung der Antwort. Wenn ein Verknüpfungsfeld für einen Auftrag fehlt oder leer ist, verfügt die Antwort über keinen Download-Link für diesen Auftrag.

**Beheben Sie diesen Vorgang.**

1. **400 Ungültige Anforderung** (Eigentümer: Entwickler): Alle drei IDs sind erforderlich. Verwenden Sie die IDs des Migrationsprojekts, der Sprint- und der Sprint-Ausführung, die zu derselben Ausführung gehören.
2. **Ein Download-Link ist abgelaufen oder der Zugriff wurde verweigert** (Eigentümer: Entwickler): Rufen Sie diesen Vorgang erneut auf, um einen neuen Link zu erhalten. Laden Sie die Datei umgehend herunter, da die Links nach 7 Tagen ablaufen.
3. **Kein Download-Link für einen Auftrag** (Eigentümer: Entwickler): Überprüfen Sie den jobList -Eintrag für den erwarteten Job. Ein fehlendes oder leeres Verknüpfungsfeld bedeutet, dass die Antwort keine Verknüpfung für diesen Auftrag hat.
4. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Das Token benötigt den Bereich &quot;admin:write&quot;. Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).

## Endpunkt 18

**POST /bulkimport/startrun**

**Zweck.** Startet einen Massenimport. Eine typische Reihenfolge besteht darin, die Dateien mit [Endpunkt 16](#endpoint-16) zu überprüfen, die Dateien in den FTP-Ordner zu kopieren, die Ausführung hier zu starten und dann den Fortschritt mit [Endpunkt 17](#endpoint-17) zu überprüfen.

**Zugriff.** Teilnehmerkontext: Nicht unterstützt. Admin-Kontext: admin:write.

**Rate.** In der API-Referenz wird kein Ratenlimit für diesen Vorgang aufgeführt.

**Einschließen.** Nicht unterstützt.

**Parameter.** Alle Parameter sind Abfrageparameter. Dieser Vorgang hat keinen Anforderungstext.

| Name | Erforderlich | Typ | Standard | Zulässige Werte | Beschreibung |
| --- | --- | --- | --- | --- | --- |
| Konto sperren | Nein | boolesch | falsch | true oder false | Setzen Sie den Wert auf &quot;true&quot;, um das Konto zu sperren, wenn die Ausführung gestartet wird. Der Standardwert false sperrt das Konto nicht. |
| Katalogide | Nein | Ganzzahl | -1 | Katalog-ID | Der Zielkatalog für diesen Lauf. Der Standardwert -1 ist in der API-Referenz aufgeführt |
| migrationProjectId | Nein | Ganzzahl | Ohne | ID Ihres Migrationsprojekts | Erforderlich, wenn mehr als ein API-Migrationsprojekt im Konto aktiviert ist oder wenn Sie ein bestimmtes Projekt starten möchten |

**Anforderungsbeispiel.** Dieser Vorgang hat keinen Anforderungstext.

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Antwort.** Eine erfolgreiche Antwort hat den Titel BULKIMPORT_RUN_INITIATED_SUCCESSFULLY und ein Quellobjekt. Das migrationInfo -Objekt enthält Ausführungsdetails. Die API-Referenz definiert ihre Felder nicht.

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**Testkonto verwenden.** Beim Starten einer Ausführung wird der Inhalt geändert. Wenn Sie lockaccount auf true festlegen, wird das Konto auch beim Start des Vorgangs gesperrt. Testen Sie zuerst beide Einstellungen in einem Testkonto.

**Beheben Sie diesen Vorgang.**

1. **Die Ausführung wird nicht gestartet** (Eigentümer: Entwickler): Lesen Sie die Detailmeldung in der Fehlermeldung. Rufen Sie dann [Endpunkt 16](#endpoint-16) auf, um zu bestätigen, dass die Dateien synchronisiert werden können, und versuchen Sie es erneut.
2. **Mehrere API-Migrationsprojekte sind aktiviert** (Eigentümer: Entwickler): Fügen Sie der Anforderung migrationProjectId hinzu.
3. **Das Konto ist nach dem Start der Ausführung gesperrt** (Eigentümer: Administrator): lockaccount=true sperrt das Konto beim Start des Vorgangs. Verwenden Sie &quot;false&quot;, es sei denn, Sie benötigen das Schloss. Bitten Sie einen Administrator, den Sperrstatus des Kontos in der Admin-Benutzeroberfläche zu bestätigen, bevor Sie ihn ändern.
4. **Sie können den Fortschritt der Ausführung nicht sehen** (Eigentümer: Entwickler): Aufruf [Endpunkt 17](#endpoint-17) mit den Sprint- und Sprint-Ausführen-IDs für den Run. In der API-Referenz steht nicht, wo diese IDs gefunden werden sollen. Bestätigen Sie sie daher mit Ihrem Administrator (Eigentümer: Administrator).
5. **401 Nicht autorisiert** (Eigentümer: Entwickler, dann Integrations-Admin): Das Token benötigt den Bereich &quot;admin:write&quot;. Befolgen Sie die Token- und Berechtigungsschritte in [Endpunkt 1](#endpoint-1).

## Fehlerbehebung

Jede Fehlerantwort enthält einen HTTP-Statuscode. Der Textkörper kann auch einen Fehlernamen, einen Titel oder eine Detailmeldung enthalten. Das Textkörperformat kann je nach Vorgang variieren. Lies also zuerst den gesamten Textkörper durch, bevor du die Anfrage änderst.

Einige Erfolgsantworten geben außerdem einen Ergebniscode zurück, z. B. die Ergebnisse des Massenimports in [Endpunkt 16](#endpoint-16), [Endpunkt 17](#endpoint-17) und [Endpunkt 18](#endpoint-18). Lesen Sie den Code zusammen mit dem Status.

### HTTP-Statuscodes

| Status | Bedeutung | Erste Schritte | Eigentümer |
| --- | --- | --- | --- |
| 200 OK | Die Anforderung war erfolgreich. Einige Vorgänge geben auch einen Ergebnistitel oder Code im Textkörper zurück. | Lies den Text für den Titel oder Code. | Entwickler |
| 400 Ungültige Anforderung | Ein Parameter, Pfadwert oder Textkörperwert fehlt, ist ungültig oder nicht zulässig. Einige Vorgänge geben auch einen benannten Fehler zurück. | Führen Sie die Schritte für 400 Fehler im Abschnitt [Schritte für alle 400 fehlerhaften Anforderungen](#steps-for-any-400-bad-request) aus. | Entwickler, dann Autor oder Administrator, wenn der Fehler eine Datenbedingung benennt |
| 401 Nicht autorisiert | Das Token fehlt, ist abgelaufen oder entspricht nicht der Rolle oder dem Umfang, die bzw. den der Vorgang benötigt. | Führen Sie die Schritte für 401 Fehler im Abschnitt [Schritte für alle 401 nicht autorisierten &#x200B;](#steps-for-any-401-unauthorized) aus. | Entwickler, dann Integrations-Admin oder -Admin |
| 429 Zu viele Anforderungen | Die Anforderungen für den Vorgang liegen über dem Grenzwert in der API-Referenz. | Warten Sie, und versuchen Sie es dann mit einer langsameren Geschwindigkeit erneut. | Entwickler |
| 500 und höher | ALM konnte die Anforderung nicht abschließen. | Versuchen Sie es später erneut. Wenn der Fehler weiterhin auftritt, wenden Sie sich an den ALM-Support mit der Uhrzeit und dem Endpunkt. | Entwickler, dann ALM-Unterstützung |

### Benannte Fehler

Suchen Sie nach dem Namen im Antworttext. Die Eigentümer für jeden Namen werden in den Schritten zur Fehlerbehebung des Vorgangs aufgeführt.

| Name | Status | Wo es erscheint |
| --- | --- | --- |
| INCORRECT_FILTER | 400 | [Endpunkt 7](#endpoint-7) |
| OBJECT_DOESNT_EXIST | 400 | [Endpunkt 6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [Endpunkt 4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [Endpunkt 4](#endpoint-4) |
| ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | 400 | [Endpunkt 4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [Endpunkt 4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [Endpunkt 4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | Fehlerantwort | [Endpunkt 16](#endpoint-16) |

Erfolgsergebnisse verwenden auch Ergebniscodes. Behandeln Sie diese Codes als erfolgreich, nicht als Fehler.

| Code | Wo es erscheint | Bedeutung |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [Endpunkt 16](#endpoint-16) | Die Prüfung war bestanden, und die Synchronisation kann jetzt gestartet werden. Wird mit HTTP 200 zurückgegeben. |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY | [Endpunkt 17](#endpoint-17) | Der Ausführungsstatus wurde zurückgegeben. |
| BULKIMPORT_RUN_INITIATED_SUCCESSFULLY | [Endpunkt 18](#endpoint-18) | Der Run hat begonnen. |

### Schritte für alle 400 fehlerhaften Anforderungen

1. Lesen Sie den Fehlernamen oder die Detailmeldung im Antworttext. (Eigentümer: Entwickler)
2. Vergleichen Sie die Anforderung mit der Parametertabelle für den Vorgang. Überprüfen Sie die Rechtschreibung jedes Namens, die erforderlichen Werte, die zulässigen Werte und den Typ jedes Werts. (Eigentümer: Entwickler)
3. Überprüfen Sie die Pfadwerte und IDs. Vergewissern Sie sich, dass jede ID der richtige Typ ist, dass das Objekt vorhanden ist und dass sie zu dem Konto gehört, bei dem Sie angemeldet sind. Bestätigen Sie, dass Sie den regionalen Host des Kontos anrufen. (Eigentümer: Entwickler)
4. Entfernen Sie die optionalen Parameter, und rufen Sie den Vorgang erneut auf. Fügen Sie sie dann einzeln wieder hinzu, um das Problem zu ermitteln, das den Fehler verursacht hat. (Eigentümer: Entwickler)
5. Wenn der Fehler eine Datenbedingung benennt, z. B. Registrierung, Abschluss oder eine Einstellung, überprüfen Sie diese Bedingung in der Administrator- oder Autoren-Benutzeroberfläche. Verwenden Sie den Eigentümer, der in den Schritten des Vorgangs aufgeführt ist. Ein Format- oder Typfehler hat keine Korrektur der Benutzeroberfläche, also korrigieren Sie stattdessen die Anforderung. (Eigentümer: Administrator oder Autor)
6. Wenn die Anforderung gültig ist und der Fehler weiterhin auftritt, wenden Sie sich an den ALM-Support. Geben Sie die Zeit, den Endpunkt, die Parameternamen und den Fehlernamen oder die Detailmeldung an. Lassen Sie Tokens und persönliche Daten außen vor. (Eigentümer: Entwickler)

### Schritte für alle 401 nicht autorisierten

1. Vergewissern Sie sich, dass die Anforderung einen Autorisierungsheader mit einem Bearer-Token enthält und dass das Token nicht abgelaufen ist. Fügen Sie niemals Tokens in Tickets, Dokumente oder Protokolle ein. (Eigentümer: Entwickler)
2. Bestätigen Sie den regionalen Veranstalter. Verwenden Sie den regionalen Host des Kontos für Autorisieren und für jede Anforderung. (Eigentümer: Entwickler)
3. Bestätigen Sie den Rollenkontext. Verwenden Sie ein Teilnehmer-Token für Teilnehmervorgänge und ein Administrator-Token für Administratorvorgänge, wie in der Zeile &quot;Zugriff&quot; in jedem Abschnitt dargestellt. (Eigentümer: Entwickler)
4. Bestätigen Sie die Geltungsbereiche. Das Token muss den Umfang enthalten, den der Vorgang benötigt: Teilnehmer:read, Teilnehmer:write, Administrator:read oder Administrator:write. Geltungsbereiche sind OAuth-Grants, keine Kontorollen, also kann ein Autor sie nicht hinzufügen. Bitten Sie einen Integrationsadministrator, die Finanzhilfe zu bestätigen. Siehe [Abhängigkeiten für die Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies). (Eigentümer: Integrationsadministrator)
5. Bestätigen Sie die Rolle des Benutzers. Für Admin-Vorgänge ist ein Benutzer mit der Administratorrolle erforderlich. Ein Autor kann Berechtigungen nicht überschreiben. Bitten Sie einen Administrator, die Rolle in der Admin-Benutzeroberfläche zu bestätigen. (Eigentümer: Administrator)
6. Autorisieren Sie erneut mit der richtigen Rolle und den richtigen Geltungsbereichen, entweder über &quot;Rolle auswählen&quot; und &quot;Autorisieren&quot; in der Swagger-API-Referenz oder über Ihren OAuth-Flow. Rufen Sie dann den Vorgang erneut auf. (Eigentümer: Entwickler)
7. Wenn der Fehler weiterhin auftritt, wenden Sie sich an den ALM-Support mit der Zeit, dem Endpunkt und dem Antworttext. Lassen Sie Tokens weg. (Eigentümer: Entwickler, dann ALM-Unterstützung)

## Wichtige Hinweise zur Verwendung

- **Testen Sie, bevor Sie Daten ändern.** Verwenden Sie ein Testkonto für Vorgänge, die Daten- oder Datensatzaktivitäten ändern, z. B. `refreshCompletion`, `jobAidDownloaded`, `startrun` und alle Administratoränderungen.
- **Ergebniscode lesen.** Massenimportvorgänge können einen Erfolg oder einen Fehler im Haupttext zurückgeben. Lesen Sie den Code zusammen mit dem HTTP-Status. Siehe [Fehlerbehebung](#troubleshoot-errors).
- **Überprüfen Sie den Umfang für GET-Vorgänge.** Für einige GET-Vorgänge sind Schreibbereiche erforderlich. `GET /bulkimport/cansync` und `GET /bulkimport/runStatus` verwenden admin:write. Überprüfen Sie die Access-Zeile in jedem Abschnitt.
- **Mehrere Werte als durch Kommas getrennte Liste senden.** Beispiel: course,learningProgram Die API-Referenz zeigt kein Format mit wiederholten Parametern an. Testen Sie daher jeden Array-Filter in Ihrem Testkonto.
- **Verwenden Sie den Cursor aus dem Verknüpfungsobjekt.** Cursor bewegen Sie durch eine Ergebnismenge. Speichern Sie sie nicht als Prüfpunkte für die Synchronisierung. Siehe [Konventionen, Seitenumbruch, Sortierung und Grenzwerte](#conventions-pagination-sorting-and-limits).
- **Es wird erwartet, dass Download-Links ablaufen.** Von `GET /bulkimport/runStatus` zurückgegebene Download-Links laufen 7 Tage nach der Generierung der Antwort ab.
- **Token privat halten.** Senden von Token nur in der Kopfzeile Autorisierung . Speichern Sie sie außerhalb von URLs, Protokollen, Screenshots und Support-Tickets.
- **Respektieren Sie die Ratenwerte.** In jedem Vorgangsabschnitt werden die Anforderungen pro Minute aufgelistet. In der API-Referenz wird die Funktionsweise der Erzwingung nicht detailliert beschrieben. Fügen Sie Ihrer App daher Verzögerungen und Wiederholungsversuche hinzu.
- **Erwarten Sie verschiedene Antwortformen.** Die meisten Antworten verwenden das JSON:API-Format. Die Überprüfung der Desktop-App, die Upload-Signatur und die Massenimportvorgänge geben einfachere Objekte zurück, und `GET /go` gibt eine Umleitung zurück. In jedem Abschnitt werden die Felder angezeigt.
- **Verwenden Sie ISO 8601 für Datumsangaben.** Datumsfilter und Datumsfelder verwenden das in den einzelnen Abschnitten gezeigte ISO 8601-Format.
- **Protect-Teilnehmerdaten.** Einige Ergebnisse umfassen personenbezogene Daten wie E-Mail-Adressen. Speichern Sie nur, was Ihre App benötigt.

## Häufige Workflows erstellen

Die folgenden Workflows zeigen, wie die Vorgänge zusammenpassen. Testen Sie jedes Konto zuerst in einem Testkonto.

### Teilnehmersuchseite

1. Rufen Sie `GET /search` mit der Abfrage, den Filtern, dem Seitenlimit und der Sortierreihenfolge auf, die Ihre Seite benötigt. Verwenden Sie `POST /search/query`, wenn Sie die gleiche Suche wie ein JSON-Text senden möchten.
2. Während der Teilnehmer tippt, rufen Sie `GET /search/suggestions` mit dem eingegebenen Text an. Verwenden Sie den Parameter limit , um die Anzahl der Vorschläge zu steuern.
3. Zeigen Sie die erste Seite an. Senden Sie für die nächste Seite den Wert page[cursor] vom Objekt links. Beenden Sie diesen Vorgang, wenn kein nächster Link zurückgegeben wird oder die Datenliste leer ist.
4. Wenn der Teilnehmer die Abfrage oder einen Filter ändert, starten Sie erneut ohne Cursor.
5. Um die letzte Suche des Teilnehmers wiederherzustellen, speichern Sie die Abfrage- und Filterwerte in Ihrer App. Verwenden Sie keinen Cursor als Wiederherstellungspunkt.

### Ankündigungsbanner

1. Rufen Sie `GET /announcements` mit Seite[Limit] bei 10 oder weniger an und sortieren Sie auf `-liveDate`, um zuerst die neuesten Ankündigungen anzuzeigen.
2. Zeigen Sie die Liste in Ihrem Banner oder Fenster an. Um mehr zu laden, erhöhen Sie die Seite[offset] jedes Mal um das Seitenlimit.
3. Wenn der Teilnehmer ein Element auswählt, rufen Sie &quot;`GET /announcements/{id}`&quot; mit der ID aus der Listenantwort auf.

### Vollständige Aktualisierung

1. Registrieren Sie den Teilnehmer zuerst für den Kurs oder die Lernprogramminstanz. Bei diesem Vorgang wird der Teilnehmer nicht registriert.
2. Rufen Sie `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` mit einem Teilnehmertoken an, das den Bereich &quot;Teilnehmer:write&quot; aufweist.
3. Eine Erfolgsantwort hat einen leeren Körper. Wenn die Antwort einen Fehler benennt, befolgen Sie die Schritte in [Endpunkt 4](#endpoint-4).
4. Überprüfen Sie den Abschlussstatus des Teilnehmers in Ihrem Testkonto.

### Downloads von Arbeitshilfen

1. Wenn der Teilnehmer tatsächlich eine Arbeitshilfe herunterlädt, rufen Sie `POST /jobAid/{jobAidId}/jobAidDownloaded` einmal für diesen Download an. Rufen Sie es nicht für Klicks auf, die keinen Download starten.
2. Verwenden Sie die Arbeitshilfe-ID, da ALM sie einschließlich des Präfixes jobAid zurückgibt.
3. Testen Sie den Anruf in einem Testkonto, bevor Sie die Änderung freigeben.

### Stapelimport (Admin)

1. Rufen Sie &quot;`GET /bulkimport/cansync`&quot; mit einem Benutzer mit der Administratorrolle und einem Token mit dem Bereich &quot;admin:write&quot; an. Fahren Sie nur fort, wenn der Ergebniscode BULKIMPORT_CAN_SYNC_NOW lautet.
2. Bereiten Sie Ihre Migrationsdateien gemäß der Beschreibung im Importprozess vor und kopieren Sie sie, bevor Sie mit der Ausführung beginnen.
3. Rufen Sie `POST /bulkimport/startrun` an. Der Ergebniscode BULKIMPORT_RUN_INITIATED_SUCCESSFULLY bedeutet, dass die Ausführung gestartet wurde.
4. Rufen Sie `GET /bulkimport/runStatus` an, um den Fortschritt zu überprüfen. Lesen Sie den Status in jeder Antwort und überprüfen Sie ihn nach einer Verzögerung erneut.
5. Wenn die Antwort Links zu Fehlerdateien enthält, laden Sie diese innerhalb von 7 Tagen herunter.

### Versionsprüfung für Desktop-Applikationen

1. Rufen Sie `GET /elthor/check` mit der Version an, die Ihre App meldet, und zwar in dem Format, das [Endpunkt 15](#endpoint-15) beschreibt.
2. Lesen Sie das Ergebnis in Ordnung. Die API-Referenz beschreibt die Entscheidungsregel nicht. Bestätigen Sie die Regel daher mit ALM-Unterstützung, bevor Sie das Ergebnis verwenden, um Teilnehmer zu blockieren oder Eingabeaufforderungen anzuzeigen.

## Beheben von Problemen und Vorbereiten des Starts

Nutze diese Checkliste, bevor du live startest. Jedes Element ist mit dem Abschnitt verknüpft, der es erläutert.

- [ ] Vergewissern Sie sich, dass Ihre App den regionalen Host des Kontos für die Autorisierung und für jede Anforderung verwendet. Siehe [Authentifizierung, Bereiche und Schreibsicherheit](#authentication-regions-and-write-safety).
- [ ] Autorisieren Sie jede Rolle mit den von ihr benötigten Bereichen. Siehe [Abhängigkeiten für die Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies).
- [ ] Testen Sie jeden Vorgang, den Sie in einem Testkonto verwenden, einschließlich der Fälle 400 und 401 in [Fehlerbehebung](#troubleshoot-errors).
- [ ] Testen Sie Suchfilter, Sortieroptionen und Paging mit einem Testteilnehmerkonto. Vergewissern Sie sich, dass die Cursorschleife anhält, wenn kein nächster Link zurückgegeben wird.
- [ ] Testen Sie die Ankündigungsliste und die Detailaufrufe. Bestätigen Sie, dass das Seitenlimit 10 oder weniger beträgt.
- [ ] Registrieren Sie einen Testteilnehmer, rufen Sie `refreshCompletion` an, und bestätigen Sie den Abschlussstatus.
- [ ] Führen Sie zuerst die Massenimportüberprüfungen &quot;`GET /bulkimport/cansync`&quot; und &quot;`GET /bulkimport/runStatus`&quot; in einem Testkonto aus. Verwenden Sie lockaccount=true in der Produktion nur mit Genehmigung eines Administrators.
- [ ] Speichert Token sicher und bewahrt sie aus Protokollen, URLs und Tickets heraus.
- [ ] Behandeln Sie HTTP 429 mit einer Verzögerung und einem Wiederholungsversuch. Halten Sie jeden Anruf innerhalb des Anforderungswerts pro Minute in seinem Abschnitt.
- [ ] Vergewissern Sie sich, dass die von Ihnen verwendeten Swagger-Verknüpfungen auf die Region verweisen, die Ihr Konto verwendet.

## Häufig gestellte Fragen

**Warum gilt das Seitenlimit in meinem Anforderungstext nicht?**
URL-Werte ersetzen die Werte page[limit], page[cursor], include und sort im body-Bereich. Wenn die URL sie nicht enthält, gelten die Standardeinstellungen: 10 für das Seitenlimit und die Relevanz für die Sortierung. Senden Sie die Werte in der URL.

**Ist refreshCompletion für einen Teilnehmer registriert?**
Anzahl Registrieren Sie den Teilnehmer zuerst. Der Vorgang gibt ERROR_NOT_ENROLLED zurück, wenn der Teilnehmer nicht registriert ist.

**Warum gibt die Überprüfung der Synchronisierung &quot;Abbrechen&quot; HTTP 200 für den Erfolg zurück?**
Success verwendet HTTP 200 mit dem Code BULKIMPORT_CAN_SYNC_NOW. Lesen Sie den Code, um Erfolg von Fehler zu unterscheiden.

**Warum zeigt der API-Verweis ein leeres Objekt für den Massenimport an?**
Der Verweis listet die Erfolgsantwort als leeres Objekt auf. Der Ergebniscode im Textkörper zeigt das Ergebnis weiterhin an.

**Warum funktionieren meine runStatus-Downloadlinks nicht mehr?**
Download-Links laufen 7 Tage nach der Generierung der Antwort ab. Rufen Sie `GET /bulkimport/runStatus` erneut an, um neue Links zu erhalten.

**Kann ein Autor die Administratorvorgänge aufrufen?**
Anzahl Für Administratorvorgänge ist ein Benutzer mit der Administratorrolle und ein Token mit Administratorbereichen erforderlich. Ein Autor kann Berechtigungen nicht überschreiben.

**Warum gibt meine Suche einen nächsten Link auf einer Seite ohne weitere Ergebnisse zurück?**
Eine ganze Seite kann einen nächsten Link enthalten, auch wenn keine Ergebnisse übrig bleiben. Beenden Sie diesen Vorgang, wenn die Antwort keinen nächsten Link hat oder die Datenliste leer ist.

**Warum wird der Teilnehmer im /go-Link aufgefordert, sich anzumelden?**
Der Teilnehmer meldet sich beim ALM-Konto für die Region an, in der der Link geöffnet wird. Wenn der Link auf einem anderen regionalen Host geöffnet wird, verwenden Sie den Host für das Konto des Teilnehmers.

**Warum stimmt die Überprüfung der Desktop-Anwendung nicht mit meinen Erwartungen überein?**
Die API-Referenz beschreibt die Entscheidungsregel nicht. Bestätigen Sie die Regel mit ALM-Unterstützung, bevor Sie sich darauf verlassen.

## Weitere Informationsquellen

- Swagger-API-Referenz, USA: [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Swagger API-Referenz, EU: [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Swagger-API-Referenz, APAC: [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Swagger API-Referenz, Frankreich: [LearningManagerFr.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Entwicklerhandbuch für Learning Manager](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual)
- Verwandte Handbücher: ALM-Abzeichen-APIs - Entwicklerhandbuch, ALM-Katalog-APIs - Entwicklerhandbuch und ALM-Benutzer-APIs - Entwicklerhandbuch.
