---
title: Externe Adobe Learning Manager-Lern-APIs - Entwicklerhandbuch
description: Erfassen Sie abgeschlossene Lernergebnisse außerhalb von Adobe Learning Manager und helfen Sie Teilnehmern, ihre Einreichungen zu verwalten.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# Externe Adobe Learning Manager-Lern-APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Bringen Sie abgeschlossene Lernergebnisse außerhalb von Adobe Learning Manager in den Sendeverlauf des externen Lernverlaufs eines Teilnehmers ein. Verwenden Sie diese APIs, um die Übermittlungsfelder des Kontos zu lesen, ein externes Lernerlebnis zu erfassen und dem Teilnehmer seinen Übermittlungs- und Überprüfungsstatus anzuzeigen.

Dieser Leitfaden behandelt fünf externe Lern-API-Vorgänge. Alle fünf verwenden den Teilnehmerzugriff und arbeiten im Konto des angemeldeten Teilnehmers. Admin-APIs für die Einrichtung von Administratoren und die Überprüfung von Endpunkten werden aus diesen Verantwortlichkeiten nicht erstellt.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung und rufen Sie die erforderlichen Teilnehmerberechtigungen ab. Verwenden Sie ein Testkonto zum Erstellen oder Aktualisieren von Einreichungen. Beispiel-IDs, UUIDs, Namen, Zeitstempel und URLs sind anschaulich. durch Werte aus dem Konto ersetzen. Beispiele bieten keine Gewähr für den Erfolg mit Beispielwerten oder einer anderen Feldkonfiguration.

[Wählen Sie Ihre regionale Swagger-API-Referenz aus](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren und Integrationen](#admin-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen, Datenschutz und Schreibsicherheit](#authentication-regions-privacy-and-write-safety)
5. [Konventionen, Seitenumbrüche und Support](#conventions-pagination-and-include-support)
6. [Ressourcenfelder und zulässige Werte](#resource-fields-and-allowed-values)
7. [Endpunkt 1: GET /externalLearningSettings](#endpoint-1)
8. [Endpunkt 2: GET /externalLearnings](#endpoint-2)
9. [Endpunkt 3: POST /externalLearnings](#endpoint-3)
10. [Endpunkt 4: GET /externalLearnings/{id}](#endpoint-4)
11. [Endpunkt 5: PUT /externalLearnings/{id}](#endpoint-5)
12. [Fehlerbehebung](#troubleshoot-errors)
13. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
14. [Häufige Workflows erstellen](#build-common-workflows)
15. [Vorbereitung für den Start](#prepare-for-launch)
16. [Häufig gestellte Fragen](#faq)
17. [Weitere Informationsquellen](#17-additional-resources)

## Umfang und Ressourcen-Map

Die **API-Familie für externes Lernen** unterstützt die eigenen Einreichungen eines Teilnehmers. Sie ist von der Registrierung externer Benutzer und von Anmelde- oder Fortschrittsvorgängen für Schulungen, die über Adobe Learning Manager bereitgestellt werden, getrennt.

| Ressource oder Aufgabe | Was sie repräsentiert | Hier unterstützt |
| --- | --- | --- |
| Externe Lerneinstellungen | Der aktivierte Status des Kontos und die Definitionen für die zentralen und benutzerdefinierten Übermittlungsfelder | Lesen |
| Externe Lernaktivitäten | Senden von Feldern eines Teilnehmers, optionale Anlage-URL und Überprüfungsinformationen | Auflisten, erstellen, lesen, aktualisieren, während das Programm aussteht |
| Felddefinition | ID, Beschriftung, Typ, aktivierter Status, erforderlicher Status eines Felds und Dropdownoptionen | In Einstellungen lesen |
| Feldantwort | Antwort mit einer ID, optionalem Typ und Wert | Senden innerhalb einer Einreichung |
| Prüfer | Der Benutzer, der eine Einreichung überprüft hat, wenn der Link verfügbar ist. | Leseverknüpfung Nachschlagen separat autorisierter Benutzer |
| Änderungen an Genehmigung, Ablehnung oder Einstellungen | Kontoverwaltungs- und Überprüfungsaufgaben | Kein Schreibvorgang in dieser öffentlichen API-Familie |

### Wichtige Terminologie

- **Externes Lernen** bedeutet ein Lernerlebnis, das über diese Familie übermittelt wird. Dies bedeutet nicht, dass es sich um einen externen Benutzer oder ein externes Registrierungsprofil handelt.
- **Übermittlung** ist die primäre Ressource mit dem JSON-Typ `externalLearning`. Eine neu erstellte Übermittlung steht zur Überprüfung aus und wird nicht automatisch genehmigt.
- **Einstellungen** verwenden den JSON-Typ `externalLearningSettings`. Die Ressourcen-ID für die Einstellungen identifiziert das Konto. Es handelt sich nicht um eine Einreichungs-ID.
- **Kernfeld** ist ein plattformdefiniertes Übermittlungsfeld. **Benutzerdefiniertes Feld** ist ein kontodefiniertes Feld. Verwenden Sie die für das Konto zurückgegebenen Definitionen, anstatt davon auszugehen, dass jedes Feld aktiviert ist.
- **Feldtyp** beschreibt den Wert einer Antwort, z. B. `TEXT` oder `DROPDOWN`. Es handelt sich nicht um einen JSON:API-Typ für verwandte Ressourcen.
- **Teilnehmerkontext** bedeutet einen authentifizierten, registrierten Teilnehmer, der seinen eigenen Zugriff verwendet. Eine Person, die auch eine Admin- oder Manager-Rolle hat, benötigt für diese Aufrufe immer noch ein Teilnehmer-Kontext-Token.

### Bezugsquellen für Identifizierungen

| Verwendete oder angezeigte Identifizierung | Abrufen aus | Wo Sie es lesen können | Anleitung zur Verwendung |
| --- | --- | --- | --- |
| Übermittlungs-ID | `POST /externalLearnings` oder `GET /externalLearnings` | Erstellen von `data.id` oder Liste `data[].id` | Unveränderte Verwendung in `GET` oder `PUT /externalLearnings/{id}` |
| Einstellungen/Konto-ID | `GET /externalLearningSettings` | `data.id` | Identifizieren der zurückgegebenen Einstellungen bei diesen fünf Vorgängen ist kein Konto-ID-Parameter vorhanden. |
| Kern- oder benutzerdefinierte Feld-ID | `GET /externalLearningSettings` | `data.attributes.coreFields[].id` oder `data.attributes.customFields[].id` | Als Antwort senden: `id`; keine neue UUID generieren |
| ID der Dropdown-Option | `GET /externalLearningSettings` | `options[].option_id` der ausgewählten Definition | Senden als `value` der Dropdown-Antwort, nicht als Bezeichnung |
| Benutzer-ID des aktuellen Teilnehmers | `GET /user`, mit `learner:read` | `data.id` | Bestätigung des Teilnehmerkontexts des Tokens es ist kein Zielparameter für diese Einreichungen |
| Benutzer-ID des Reviewers | `GET /externalLearnings/{id}` | `data.relationships.reviewerUserId.data.id`, wenn zurückgegeben | Verwendung in einem separat autorisierten `GET /users/{id}`; Benutzersichtbarkeit bleibt bestehen |

Behandeln Sie alle IDs als Zeichenfolgen und bewahren Sie sie genau auf. Die UUIDs und numerischen IDs in Beispielen sind Dummy-Werte, keine IDs, die in einer Produktionsanforderung verwendet werden sollen.

## Kurzreferenz und Rollenmatrix

Alle Pfade sind relativ zum regionalen Host des Kontos, gefolgt von **/primeapi/v2**. Bei Pfad- und Feldnamen wird zwischen Groß- und Kleinschreibung unterschieden.

| # | Vorgang | Zweck | Teilnehmerberechtigung | Admin-Kontext | Erfolgreiche Antwort |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | Einreichungskonfiguration für das Konto lesen | `learner:read` | Nicht unterstützt | 200, eine Einstellungsressource |
| 2 | `GET /externalLearnings` | Listen Sie die Einreichungen des angemeldeten Teilnehmers auf. | `learner:read` | Nicht unterstützt | 200, Ressourcen-Array |
| 3 | `POST /externalLearnings` | Erstellen einer Einreichung für den angemeldeten Teilnehmer | `learner:write` | Nicht unterstützt | **201 erstellt**, eine Übermittlung |
| 4 | `GET /externalLearnings/{id}` | Eigene Einreichung des Teilnehmers lesen | `learner:read` | Nicht unterstützt | 200, eine Einreichung |
| 5 | `PUT /externalLearnings/{id}` | Eigene ausstehende Einreichung des Teilnehmers aktualisieren | `learner:write` | Nicht unterstützt | 200, eine Einreichung |

Der API-Verweis listet **15 Anforderungen pro Minute** für jeden unterstützten Vorgang auf. Dieser Wert ist eine Informationsbeschriftung, nicht der erzwungene Grenzwert (siehe Hinweis zu Anforderungsgrenzwerten oben in diesem Handbuch). Speichern Sie den Lese- und Schreibdatenverkehr gut in diesem, berücksichtigen Sie HTTP 429 und `Retry-After`, und behandeln Sie die vom Dienst zurückgegebene tatsächliche Antwort.

**Der Administrator ist keine Obermenge des Teilnehmerzugriffs.** Wenn Sie &quot;Admin&quot; in der API-Referenz auswählen oder ein Admin-Kontext-Token verwenden, wird diese Familie nicht autorisiert. Es gibt keinen öffentlichen Genehmigungs-, Ablehnungs-, Löschungs-, Administratorlisten- oder Einstellungs-Aktualisierungsvorgang unter diesem Tag.

## Abhängigkeiten bei der Einrichtung von Administratoren und Integrationen

### Bewerbung und Konto vorbereiten

1. **Integrationsadministrator:** Öffnen Sie **Anwendungen**, registrieren Sie die Anwendung und wählen Sie die Teilnehmerberechtigungen aus, die der Arbeitsablauf benötigt. Das Lesen von Einstellungen und das Überprüfen von Übermittlungen erfordert `learner:read`. Für die Erstellung oder Aktualisierung ist `learner:write` erforderlich. Für einen Workflow, der beide Stipendien benötigt.
2. **Administrator:** Bestätigen Sie, dass für das Konto externes Lernen verfügbar ist, und überprüfen Sie die Einstellungen für externes Lernen des Kontos. Legen Sie fest, welche Felder aktiviert und obligatorisch sind, einschließlich der Optionen für das Anhangsfeld und die Dropdown-Liste.
3. **Entwickler:** Lesen Sie `GET /externalLearningSettings` mit dem Teilnehmer-Token. Erstellen Sie das Übermittlungsformular aus `coreFields` und `customFields`, einschließlich des zurückgegebenen Felds und der Option-IDs.
4. **Teilnehmer:** Senden Sie Ihr eigenes Lernerlebnis unter ihrem eigenen registrierten Teilnehmerkontext. Verwenden Sie kein freigegebenes Teilnehmertoken für mehrere Personen.
5. **Manager oder designierter Überprüfer:** Überprüfen Sie Einreichungen über den Überprüfungsworkflow des Kontos. Diese fünf öffentlichen Vorgänge führen diese Überprüfung nicht durch.
6. **Entwickler:** Lesen Sie die Übermittlung anschließend, um den aktuellen Status und die verfügbaren Review-Informationen anzuzeigen.

### Abhängigkeitszuordnung von Konfiguration zu API

| Eigentümer oder Einstellung | API-Auswirkungen | Zu prüfende Inhalte |
| --- | --- | --- |
| Integrationsadministrator: Antragszuschüsse und Teilnehmerautorisierung | Zugriff auf die unterstützten Lese- und Schreibvorgänge | Die Lese-/Schreibberechtigungen der Teilnehmer der Anwendung und der effektive Teilnehmerkontext des Tokens |
| Administrator: Zustand &quot;aktiviert&quot; für externes Lernen | Für neue Einreichungen muss die Funktion aktiviert sein. | `GET /externalLearningSettings` und die externen Lerneinstellungen des Kontos |
| Administrator: aktivierte und obligatorische Felder | Akzeptierte Feld-IDs, erforderliche Antworten und Vollständigkeit des Aktualisierungs-Arrays | Aktuelle `coreFields`- und `customFields`-Definitionen |
| Administrator: Dropdownoptionen | Akzeptierte Werte für Dropdown-Antworten | Aktuelles `options[].option_id`; Beschriftungen sind Anzeigetext |
| Administrator: Anschlussfeld | Ob eine neue URL akzeptiert wird und ob für die Erstellung eine erforderlich ist | Die `enabled`- und `mandatory`-Werte der `attachments`-Definition |
| Teilnehmer und Prüfer: Übermittlungsstatus | Ausstehende Einreichungen können bearbeitet werden; genehmigte und abgelehnte Anträge können nicht | Die `attributes.status`-Datei der Übermittlung |
| Autor | Keine Voraussetzung für das Erstellen von Kursen oder Berechtigungsüberschreibungen für diese Familie | Ändern Sie die Kurspublikation, Module oder Stufen nicht, um eine externe Lernanforderung zu korrigieren. |

### Verantwortlichkeiten für UI und API

Die Kontoverwaltung bestimmt die Feldkonfiguration, während die Teilnehmer-APIs diese Konfiguration lesen und die Übertragungen der Teilnehmer verwalten. Konfigurieren Sie Einstellungen über den unterstützten Verwaltungsarbeitsablauf, nicht über einen erfundenen `PUT /externalLearningSettings`-Aufruf.

Ein API-Token gewährt keine Review-Berechtigung, nur weil sein Eigentümer ein Manager in der Benutzeroberfläche ist. Ebenso wenig kann ein Autor die Beschränkungen hinsichtlich des Übermittlungseigentums oder des Überprüfungsstatus außer Kraft setzen. Überprüfen Sie vor dem Schreiben den tatsächlichen Teilnehmerkontext und die aktuelle Einreichung.

## Authentifizierung, Regionen, Datenschutz und Schreibsicherheit

OAuth-Geltungsbereiche sind Finanzhilfen für eine Anwendung. sie sind nicht einfach die Rollen, die im Profil einer Person aufgeführt sind. Verwenden Sie den zugewiesenen regionalen Host des Kontos für Autorisierungs- und API-Anfragen. Administratoranmeldeinformationen dürfen nicht in einer Anwendung mit Teilnehmerkontakt gelegt werden.

### Testen in der Swagger-API-Referenz

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

1. Öffnen Sie die Referenz für die Region des Kontos. Wählen Sie in **Rolle auswählen** **Teilnehmer** für diese Familie aus. Die Rollenauswahl ändert die angezeigte Referenz. es gewährt keine Berechtigungen und ändert kein vorhandenes Token.
2. Wählen Sie **Autorisieren** und autorisieren Sie den Zugriff für das entsprechende Konto und den Teilnehmerkontext. Bitten Sie den Integrationsadministrator, die Finanzhilfen der Anwendung zu bestätigen, wenn die Autorisierung nicht ausreicht.
3. Erweitern Sie **externes Lernen**, und öffnen Sie einen Vorgang. Lesen Sie die Anforderungen für Berechtigungen und Parameter. Beginnen Sie mit den gelesenen Einstellungen, bevor Sie eine Einreichung erstellen.
4. Geben Sie die tatsächlichen Pfad-/Abfragewerte ein. Fügen Sie für die POST oder den PUT einen vollständigen JSON-Anfragetext ein, nachdem Sie die Beispielfeld-IDs und -Werte ersetzt haben und die Voraussetzungen des Kontos erfüllt sind.
5. Wählen Sie **Testen!**. Es sendet eine echte Bitte. Inspect **Anforderungs-URL**, der generierte **Curl**-Wert, der Antwortstatus und der Text. Vergewissern Sie sich, dass die Anforderungs-URL den zugewiesenen Host des Kontos verwendet.
6. Entfernen Sie Zugriffstoken, Signaturinformationen, personenbezogene Daten und URLs für vertrauliche Anhänge aus der Anforderungs-URL, der URL und den Antworten, bevor Sie sie freigeben.

Verwenden Sie ein Testkonto für Schreibzugriffe. Senden Sie keine Produktionsänderung, nur um zu überprüfen, ob ein Beispiel analysiert wird.

Der Integrationsadministrator kann **Entwicklerressourcen > Zugriffstoken für Tests und Entwicklung** für den Entwicklungszugriff verwenden. Halten Sie die Testtoken privat und verwenden Sie den unterstützten OAuth-Flow für den bereitgestellten Arbeitsablauf der Anwendung.

### Anforderungsheader

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Für POST und PUT JSON-Körper senden Sie außerdem Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

GET-Anforderungen haben **keinen Body**. Beide Mutationen in dieser Familie verwenden JSON-Körper; Es gibt keine reine Abfrage-Mutation, die sie ersetzen könnte.

### Datenschutz und sichere Änderungen

- Verwenden Sie diese APIs nur für authentifizierte, registrierte Teilnehmer-Workflows. Es wird kein Teilnehmertoken als anonymer oder gemeinsam genutzter Einreichungs-Feed gelegt.
- Einreichungen, Anhänge, Reviewkommentare und Reviewerverknüpfungen können persönliche Informationen enthalten. Beschränken Sie den Zugriff, die Protokollierung und die Aufbewahrung auf den gewünschten Workflow.
- Eine Reviewer-ID ist nicht berechtigt, jedes Feld des Benutzerprofils dieser Person anzuzeigen. Wenden Sie die Sichtbarkeitsregeln der separat autorisierten Benutzer-API an.
- Notieren Sie die beabsichtigte Übermittlung und die Felder vor einem Schreiben. Diese Vorgänge stellen keinen dokumentierten Schlüssel zum Verhindern von Duplikaten oder einen bedingten Aktualisierungsparameter bereit.
- Überprüfen Sie nach einem Timeout oder einem nicht eindeutigen Fehler die Einreichungen des Teilnehmers, bevor Sie die POST wiederholen. Beim Zurückgeben einer Ressource kann ein Fehler auftreten, nachdem bereits eine Änderung vorgenommen wurde.
- PUT kann `modifiedAt` auch dann vorrücken, wenn sich kein wesentlicher Wert ändert. Vermeiden Sie regelmäßige Schreibvorgänge ohne Änderungen.

## Konventionen, Seitenumbrüche und Support

### JSON-Ressourcennavigation

| Informationen | Einzelne Ressource | Liste |
| --- | --- | --- |
| Primäre Ressource | `data` | Jedes Mitglied von `data[]` |
| Ressourcentyp und -kennung | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| Normale Werte | `data.attributes` | `data[index].attributes` |
| Feldantworten | `data.attributes.fields[]` | `attributes.fields[]` für jede Ressource |
| Links für Reviewer | `data.relationships.reviewerUserId.data`, wenn vorhanden | Entsprechende Beziehung jeder Ressource, sofern vorhanden |
| Verwandte Ressourcen erweitert durch Einschließen von | Nicht von dieser Familie unterstützt | Nicht von dieser Familie unterstützt |
| Paginierung | Gilt nicht für Details/Einstellungen. | `links.self` und `links.next` auf oberster Ebene in der Übermittlungsliste |

Eine Feldantwort hat `id`, optional `type` und `value`. Die ID muss mit der Definition des entsprechenden Kontofelds übereinstimmen. Behandeln Sie diese Antworteneinträge nicht als Ressourcen in einem `included`-Array.

Null-Attribute oder Verknüpfungen mit Reviewern können weggelassen werden. Ein abwesender Überprüfer stellt nicht selbst fest, dass keine Überprüfung stattgefunden hat: z. B. kann eine Änderung des Benutzerlebenszyklus identifizierende Prüferinformationen entfernen. Verwenden Sie den verfügbaren Status und den Zeitstempel für die Überprüfung.

### Seitenumbruch, Sortierung und Begrenzungen

Nur `GET /externalLearnings` ist paginiert.

| Parameter oder Steuerung | Verhalten |
| --- | --- |
| `page[offset]` | Default 0; nichtnegative ganze Zahl unter 5000 |
| `page[limit]` | Default 10; höchstens 100 ohne Einschluss; einen positiven Wert verwenden |
| Größeres Limit | Mit einem Seitenbegrenzungsfehler abgelehnt, nicht unbeaufsichtigt reduziert |
| Grenzwert 0 | Akzeptiert als numerischer Wert, kann aber eine nicht vorwärtsgehende nächste Verknüpfung erzeugen. sie nicht für Scans verwenden |
| Feste Reihenfolge | zuletzt geänderte erste Änderung; sind nicht von einer sekundären Reihenfolge für gleiche Zeitstempel abhängig |
| `sort`, `filter`, `ids`, `page[cursor]` | Von dieser Liste nicht unterstützt |
| Stapellimit für IDs | Nicht zutreffend: Es gibt keine unterstützte Stapelabfrage für IDs. |
| Tiefe einschließen | Nicht zutreffend: include wird nicht unterstützt |

1. Beginnen Sie mit `page[offset]=0&page[limit]=10` und ohne nicht unterstützte Abfrageparameter.
2. Lesen Sie alle Einträge in `data`, nicht nur den ersten Eintrag. Lassen Sie die gewünschte positive Seitengröße unverändert.
3. `links.next` folgen, wenn verfügbar, nachdem überprüft wurde, dass es auf dem genehmigten regionalen Ursprung und unterhalb der Offset-Obergrenze vorankommt und verbleibt.
4. Bei leerem Ergebnis oder ohne Fortsetzung anhalten. Eine vollständige letzte Seite kann immer noch einen nächsten Link bereitstellen, der ein leeres Ergebnis zurückgibt.
5. Stoppen Sie, bevor Sie einen Offset von 5000 oder mehr anfordern, auch wenn ein nächster Link darauf verweist. Ersetzen Sie den Versatz nicht durch einen erfundenen Cursor oder einen ID-Stapel.
6. Starten Sie für einen späteren Scan eine neue Sequenz, und vergleichen Sie die Datensätze nach Ressourcentyp und ID. Einreichungen können in der Liste verschoben werden, wenn sie geändert oder geprüft werden. Daher ist das Offset-Paging kein stabiler Snapshot und kein dauerhafter Synchronisations-Checkpoint.

Gehen Sie nicht davon aus, dass mit diesen Parametern der gesamte Verlauf jedes Benutzers über die Offset-Obergrenze hinaus abgerufen werden kann. Nicht unterstützte Abfrageschlüssel vermeiden: include ändert die Validierung der Seitenbegrenzung, und eine ID-Abfrage kann die Generierung der nächsten Verknüpfung unterdrücken, ohne ein unterstützter Filter zu werden.

### Antwortfelder auswählen

Eine gemeinsame Auswahl von Antwortfeldern kann die zurückgegebenen Attribute reduzieren. Es ändert keine Berechtigungen, es wird kein anderer Teilnehmer ausgewählt, und es wird auch nicht geändert, welche Schreibfelder akzeptiert werden.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

Verwenden Sie `fields[externalLearningSettings]` für die Einstellungsressource und `fields[externalLearning]` für Übermittlungsantworten. Trennen Sie die Namen durch Kommas, und verwenden Sie die exakten Ressourcen- und Feldnamen. Fügen Sie `reviewerUserId` in die ausgewählten Namen ein, wenn die verfügbare Verknüpfung benötigt wird. Ungültige Ressourcenschlüssel oder Feldnamen können einen 400-Fehler bei der Feldauswahl zurückgeben.

### Unterstützung nach Vorgang und Rolle einbeziehen

| Vorgang | Teilnehmer einschließen | Admin Include | Einfache Anrufe und unterstützte Alternativen |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | Nicht unterstützt | Vorgang nicht unterstützt | Lesen Sie die Einstellungen ohne Einschließen; sind Attribute |
| `GET /externalLearnings` | Nicht unterstützt | Vorgang nicht unterstützt | Lesen Sie die paginierte Liste ohne &quot;Einschließen&quot;. jede Ressource prüfen |
| `POST /externalLearnings` | Nicht unterstützt | Vorgang nicht unterstützt | Erstellen mit JSON; Verwenden Sie die zurückgegebene Einreichungs-ID in der Detailangabe |
| `GET /externalLearnings/{id}` | Nicht unterstützt | Vorgang nicht unterstützt | Details lesen; Reviewerinformationen mithilfe einer Suche nach einem autorisierten Benutzer suchen |
| `PUT /externalLearnings/{id}` | Nicht unterstützt | Vorgang nicht unterstützt | Mit JSON aktualisieren; Überprüfen Sie die zurückgegebene Ressource und lesen Sie sie bei Bedarf zurück |

Es gibt keine unterstützten Include-Pfade der ersten Ebene oder verschachtelten Einfügepfade für diese Vorgänge. Eine Reviewer-Beziehung im Ressourcenmodell fügt keinen Include-Parameter hinzu. Durch das Hinzufügen von `include=reviewerUserId` wird der Reviewer nicht erweitert. In der Liste wird durch eine nicht leere Include-Abfrage auch das Seitenlimit auf 10 reduziert. weglassen.

### Beginnen Sie mit der Reinigung und rufen Sie dann die zusätzlichen Informationen ab, die Sie benötigen

Holen Sie sich die Einreichungs-ID von der Erstellung oder die Teilnehmerliste vor der folgenden Detailanforderung. Bei den folgenden numerischen IDs handelt es sich um Dummy-Werte.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

Ein abgekürztes Beispiel für die Einreichung von überprüften Dokumenten:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. Lesen Sie die Übermittlung von `data`. Bestätigen Sie `type=externalLearning` und die zurückgegebene Übermittlungs-ID.
2. Lesen Sie die angezeigten Werte unter &quot;`data.attributes`&quot;. Suchen Sie nicht nach einer generischen `model`-Beziehung.
3. Wenn eine Überprüferverknüpfung vorhanden ist, lesen Sie `data.relationships.reviewerUserId.data`. Die `type=user` und `id=48201` identifizieren einen Benutzer, keine andere Übermittlung.
4. Senden Sie unten den separat autorisierten Anruf, um die zulässigen Benutzerdetails abzurufen. Benutzerlesevorgänge im Teilnehmerkontext erfordern `learner:read`; Für eine genehmigte administrative Suche ist `admin:read` erforderlich. Keiner der beiden Stipendien stellt administrative externe Lektüren zur Verfügung.

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. Die Benutzerantwort muss dem Typ &quot;**&quot; und der ID &quot;**&quot; entsprechen. Lesen Sie dann die zurückgegebenen Attribute. Gehen Sie nicht davon aus, dass E-Mails oder andere private Felder für einen Teilnehmer sichtbar sind.
6. Wenn kein Link vorhanden ist oder die Suche des Benutzers nicht verfügbar ist, behalten Sie den Status &quot;Verfügbar&quot; der Einreichung und den Kommentar bei, ohne die Details des Überprüfers zu erfinden. Stattdessen gibt es keinen umfassenderen Include-Pfad für externes Lernen, der stattdessen verwendet werden kann.

Die `value` in einer Feldantwort ist auch in der Form variabel: Dabei kann es sich um einen Textwert, eine Zahl, einen booleschen Wert, eine Dropdown-Option-ID oder ein strukturiertes Objekt handeln. Wählen Sie die Interpretation aus der Felddefinition und für die Systemfelder unten die Feld-ID aus. Dies ist Wertenavigation, keine Erweiterung der zugehörigen Ressourcen.

## Ressourcenfelder und zulässige Werte

### Externe Lernaktivitäten

| JSON-Speicherort | Wert | Lese-/Schreibverhalten |
| --- | --- | --- |
| `data.id` | Zeichenfolge für Übermittlungs-ID | Wird bei Erstellung/Liste/Detail zurückgegeben; PUT ist als Ziel die Pfad-ID, nicht die Body ID. |
| `data.type` | `externalLearning` | Verwenden Sie genau diesen Typ in Anforderungstexten. |
| `attributes.title` | Titel der Einreichung | Schreibgeschützte Projektion der Antwort mit der ID `title`; die Antwort in `fields` schreiben |
| `attributes.submissionUrl` | Anlage-URL, sofern verfügbar | Bedingtes Schreiben URL-Regeln erstellen/aktualisieren unterscheiden sich |
| `attributes.fields` | Array von Antwortobjekten | Erforderlich beim Erstellen; fakultativ bei der Aktualisierung; ein bereitgestelltes Array ersetzt gespeicherte Antworten |
| `attributes.creationSource` | Erstellungsquelle | Erstellungssätze `LEARNER`; hier nicht beschreibbar |
| `attributes.status` | `PENDING`, `APPROVED` oder `REJECTED` | Erstellung setzt ausstehende; Hier kann der Überprüfungsstatus nicht geschrieben werden |
| `attributes.createdAt` | Erstellungszeitstempel | Schreibgeschützt, vom Server zugewiesen |
| `attributes.modifiedAt` | Änderungszeitstempel | Server-gepflegt, schreibgeschützt |
| `attributes.reviewedAt` | Überprüfen des Zeitstempels, sofern verfügbar | Schreibgeschützt entfällt |
| `attributes.reviewerComment` | Kommentar des Reviewers, sofern verfügbar | Schreibgeschützt entfällt |
| `relationships.reviewerUserId.data` | Benutzertyp-/ID-Verknüpfung, sofern verfügbar | Schreibgeschützt keine Include-Erweiterung |

### Einstellungen und Felddefinitionen

| Einstellungsattribut | Bedeutung |
| --- | --- |
| `enabled` | Ob neue Einreichungen für externes Lernen für das Konto aktiviert sind |
| `coreFields` | Kernfelddefinitionen mit Kontokonfiguration |
| `customFields` | Kontodefinierte Felddefinitionen |
| `updatedAt` | Einstellungen Zeitstempel aktualisieren, wenn verfügbar |

| Schlüssel für Felddefinition | Bedeutung für die Integration |
| --- | --- |
| `id` | Stable-Feld-ID für eine Übermittlungsantwort |
| `label`, `description` | Für ein Kernfeld eine Lokalisierungsschlüsselzeichenfolge wie `text.externallearning.title` und `text.externallearning.title.desc`; Dies ist keine Gebietsschemakarte. Bei einem benutzerdefinierten Feld eine Zuordnung zwischen Gebietsschema und Text zur Darstellung des Felds |
| `type` | Werttyp; verwenden, um die entsprechende Eingabe und den JSON-Wert auszuwählen |
| `enabled` | Nur aktivierte Definitionen akzeptieren übermittelte Antworten. |
| `mandatory` | Ein aktiviertes Pflichtfeld muss vorhanden sein, wenn ein Feld-Array angegeben wird. Anlagen werden getrennt behandelt |
| `editable` | Ob die Definition durch Administration konfiguriert werden kann; Keine Berechtigung für einen Teilnehmer zum Ändern von Einstellungen |
| `default` | Gibt eine Kern-/Standarddefinition anstelle eines vom Konto erstellten Felds an. |
| `order` | Feldpräsentationsreihenfolge |
| `options` | Dropdown-Einträge mit `option_id` und Beschriftungsinformationen |

Die Arrays enthalten Objekte, keine einfachen Zeichenfolgen. Wenn die API-Referenz diese Arrays als Zeichenfolgenlisten darstellt, verwenden Sie die hier gezeigten Objektformen und exakten Schlüssel.

### Zulässige Feldwerte

| Typ | Zu sendender Wert | Wichtige Regel |
| --- | --- | --- |
| `TEXT` | Nicht leere Zeichenfolge | Auf POST und PUT wird eine `TEXT`-Antwort (einschließlich der `title`- und `description_notes`-Kernfelder) mit HTTP 400 und &quot;Field&quot; abgelehnt.<fieldId>&#39; hat einen ungültigen Wert&quot;, wenn er eine dieser Sequenzen enthält, ohne Berücksichtigung der Groß-/Kleinschreibung verglichen: `<script`, `javascript:`, `--`, `/*`, `*/`, `; drop ` oder ein einfaches oder doppeltes Anführungszeichen gefolgt von einem Leerzeichen, `or` und einem Leerzeichen. Dies ist eine feste Liste von abgelehnten Sequenzen, kein generelles Desinfektionsmittel. Einfache, präzise Lerninformationen senden |
| `NUMBER` | Wert, der mit der Ganzzahl kompatibel ist | innerhalb des Ganzzahlen-Bereichs bleiben; dieser skalare Typ unterscheidet sich vom strukturierten Punktfeld |
| `CHECKBOX` | JSON `true` oder `false` | Normalisierte true/false-Zeichenfolgen werden ebenfalls akzeptiert. ja/nein und 1/0 sind keine Äquivalente |
| `DROPDOWN` | Ausgewählte `option_id`-Zeichenfolge | Verwenden Sie die von den Einstellungen zurückgegebene Option &quot;ID&quot;, nicht die Beschriftung. |
| `TIMESTAMP` | ISO 8601 Zeitstempel für eine skalare Definition | UTC-Wert mit Z verwenden Das Feld &quot;Systemdatum&quot; verwendet stattdessen ein Objekt. |
| `FILE_UPLOAD` | Attachment-URL in `attributes.submissionUrl` | Geben Sie keine Datei-Upload-Antwort in `fields` ein. |
| `JSON_OBJECT` | Strukturierter Systemwert | Wird für Punktzahl, Datum und Dauer verwendet; keine willkürliche Antwort auf ein benutzerdefiniertes Objekt |

Die Antwort &#39;`type`&#39; kann ausgelassen werden. Wenn es für ein normales Feld angegeben wird, muss es mit der Definition übereinstimmen. Die strukturierten Systemfelder &quot;`score`&quot;, &quot;`date`&quot; und &quot;`duration`&quot; akzeptieren ebenfalls ihre älteren gültigen Typbeschriftungen, aber ihre Werte verwenden weiterhin die unten stehenden Objektstrukturen. Bevorzugen Sie den aktuellen Typ, der von den Einstellungen zurückgegeben wird.

### Strukturierte Systemfelder

Die folgenden **individuellen Antworteneinträge** sind nicht vollständig für die POST oder den PUT. Beziehen Sie jede Feld-ID von `GET /externalLearningSettings`, bestätigen Sie, dass sie aktiviert ist, und fügen Sie weitere obligatorische Antworten in eine vollständige Übermittlung ein.

**Die Dauer** verwendet `timeSpan` und `period`:

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan` muss eine positive Ganzzahl sein. Zulässige Periodenwerte sind **MINUTES, HOURS, DAYS, WEEKS, MONTHS, YEARS**, genau in Großbuchstaben.

**Datum** verwendet `start_date` und `end_date`:

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

Geben Sie mindestens einen Zeitstempel an, wenn die Datumsantwort erforderlich oder ausgefüllt ist. Ein Startdatum darf nicht vor **1900-01-01T00:00:00Z** liegen. Wenn beide Datumsangaben angegeben sind, muss der Start vor oder gleich dem Ende sein. Zukünftige Startdaten werden von dieser Datumsregel nicht abgelehnt. Wenden Sie daher die Genauigkeitsprüfungen des Lern-Workflows an. Null-Werte für das innere Datum werden entfernt, anstatt als Zeitstempel beibehalten zu werden.

**Die**-Bewertung verwendet `max_score` und `achieved_score`:

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

Beide Punktzahlen müssen Ganzzahlen sein, wenn sie ausgefüllt sind. Die maximale Punktzahl kann nicht negativ sein und die erreichte Punktzahl darf sie nicht überschreiten. Legen Sie für das erreichte Ergebnis einen nicht negativen Wert in Ihrer Integration fest. ein negativer erreichter Wert nicht explizit von derselben Negativ-Maximal-Prüfung abgelehnt wird.

In eine ausgelassene Antwort werden keine Standardpunktzahl, kein Lerndatum oder keine Dauer eingegeben. Eine optionale strukturierte Antwort kann leer sein, es empfiehlt sich jedoch, eine optionale Antwort auszulassen, wenn kein Wert zum Aufzeichnen vorhanden ist. Die erforderlichen Definitionen und Wertregeln gelten weiterhin.

### Anforderungsfelder sind schmaler als Antwortfelder

Nur `submissionUrl` und `fields` werden als Übermittlungsschreibattribute akzeptiert. Kopieren Sie eine GET-Antwort nicht direkt in einen Write. Senden Sie insbesondere nicht `attributes.title`, Status, Erstellungsquelle, Zeitstempel, Prüfkommentare oder Reviewerbeziehungen als Änderungen.

Bekannte, nicht beschreibbare Werte können **Feld unerwartet** zurückgeben, während unbekannte Attribute ignoriert werden können. Ignorierte Attribute sind kein Beweis für ein unterstütztes Update. `data.id` in beiden Schreibbeispielen auslassen: Beim Erstellen wird eine ID zugewiesen und beim PUT wird die Pfad-ID verwendet.

Auf dem PUT bleiben vorhandene Antworten bei NULL oder ausgelassenem `fields` unverändert. Ein bereitgestelltes Array ersetzt sie. Ein NULL, ausgelassen oder leer `submissionUrl` löscht die vorhandene Anlage nicht. In dieser Familie gibt es keinen öffentlichen Vorgang zum Löschen von Anhängen.

## Endpunkt 1

**GET /externalLearningSettings**

### Zweck und Zugriff

Lesen Sie die Konfiguration für externes Lernen des Kontos, bevor Sie ein Formular präsentieren oder ein Schreiben vorbereiten. Die Antwort enthält die tatsächlichen Feld-IDs, aktivierten/obligatorischen Werte, Werttypen und IDs der Dropdown-Optionen, die für die anderen Vorgänge erforderlich sind.

| Teilnehmer | Administration | Berechtigung | Rate | Erfolgreich |
| --- | --- | --- | --- | --- |
| Im Konto des Teilnehmers unterstützt | Nicht unterstützt | `learner:read` | 15 Anfragen/Minute | 200; `externalLearningSettings`-Ressource |

Die Möglichkeit eines Administrators, das Konto zu konfigurieren, autorisiert diese GET nicht mit einem Admin-Kontext-Token.

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Standard oder Bedeutung |
| --- | --- | --- | --- |
| Keine für Kontoauswahl | Pfad/Abfrage | Nicht zutreffend | Das Konto stammt aus dem authentifizierten Teilnehmerkontext |
| `fields[externalLearningSettings]` | Abfrage | Nein | Optionale Auswahl der zurückgegebenen Felder ansonsten verfügbare Felder, die nicht NULL sind |

**Kein Text.** Die saubere Anforderung lautet:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Reaktion und Felderkennung

Das Konto verfügt über sechs Standard-Kernfelder: `title`, `description_notes`, `date`, `score`, `duration` und `attachments` Nur `title` ist standardmäßig obligatorisch und `title` kann nicht bearbeitet werden. Ein Administrator kann die aktivierten und obligatorischen Einstellungen der anderen Kernfelder ändern. Lesen Sie daher die aktuellen Definitionen, bevor Sie eine Übermittlung erstellen. Die folgende abgekürzte **Beispielkontenkonfiguration** zeigt `title` als erforderlich, die anderen aufgeführten Kernfelder als optional und ein optionales benutzerdefiniertes Dropdown-Menü. Das Kernfeld &quot;`description_notes`&quot; wird weggelassen. Diese Beispiel-Flags und UUIDs sind keine universellen Standardwerte.

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

Lesen Sie `data.id` als die Identifizierung &quot;settings/account&quot;. Kopieren Sie für jedes gesendete Feld die `id` aus `coreFields` oder `customFields`. Kopieren Sie für das Beispiel-Dropdown eine zurückgegebene `options[].option_id` in die Antwort `value`. Bei einem benutzerdefinierten Feld oder einer Dropdown-Option lösen Sie die Beschriftung aus der Gebietsschemakarte zur Anzeige auf. Für ein Kernfeld sind `label` und `description` Lokalisierungsschlüssel wie `text.externallearning.title`, kein Anzeigetext und keine Gebietsschemazuordnungen. nicht als Maps analysieren und Ihren eigenen Text für Kernfelder anzeigen. Ersetzen Sie niemals eine Beschriftung für die `id` des Felds.

Wenn kein Kontoeinstellungsdatensatz konfiguriert ist, kann weiterhin eine Einstellungsressource mit `enabled=false`, Standardkerndefinitionen und `customFields=[]` zurückgegeben werden. `updatedAt` darf nicht vorhanden sein. Ein Standardschema ist kein Beweis dafür, dass die Erstellung aktiviert ist.

### Seitenumbruch, Sortierung und Einschließen

Es gibt nur eine Einstellungsressource ohne Paginierungs- oder Sortiersteuerelemente. &quot;Einschließen&quot; wird für Teilnehmeranrufe nicht unterstützt; Admin-Aufrufe werden nicht vollständig unterstützt. Kern- und benutzerdefinierte Definitionen sind Attribute, keine Ressourcen.

### Fehler und Prüfungen

| Bedingung | Antwort auf die Prüfung | Nächste Prüfung |
| --- | --- | --- |
| Falsch wirksame Rolle | 401; `Unauthorized Access` | Der Integrationsadministrator prüft die Anwendungszuschüsse. Entwickler verwendet den Teilnehmerkontext |
| Ungültiger Schlüssel oder Wert für Sparse-Feld | 400; `Incorrect field key` oder `Incorrect field value` | Der Entwickler korrigiert die Abfrage. Dies ist keine Änderung der Konfiguration des Kontofelds. |
| Interner Anforderungsfehler | Fehlertitel/Details, die einen internen 400-Fehler-Titel enthalten können | Führen Sie die [internen Fehlerschritte aus](#troubleshoot-errors) |

Eine `enabled=false`-Antwort sind Konfigurationsdaten, keine fehlgeschlagene GET. Bitten Sie den Administrator, die Verfügbarkeit und die Feldeinstellungen vor einer neuen Übermittlung zu überprüfen.

## Endpunkt 2

**GET /externalLearnings**

### Zweck und Zugriff

Zeigt den Übermittlungsverlauf und den aktuellen Überprüfungsstatus des angemeldeten Teilnehmers an. Die Liste kann nicht für einen anderen Benutzer bestimmt oder in einen Administratorkontoexport umgewandelt werden.

| Teilnehmer | Administration | Berechtigung | Rate | Erfolgreich |
| --- | --- | --- | --- | --- |
| Eigene Eingaben auf dem Konto des Tokens | Nicht unterstützt | `learner:read` | 15 Anfragen/Minute | 200; `data`-Array |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Zulässige Verwendung |
| --- | --- | --- | --- | --- |
| `page[offset]` | Abfrage | Nein | 0 | Nicht-negative ganze Zahl unter 5000 |
| `page[limit]` | Abfrage | Nein | 10 | Maximal 100 ohne Einschluss; einen positiven Grenzwert verwenden |
| `fields[externalLearning]` | Abfrage | Nein | Verfügbare Felder, die nicht NULL sind | Durch Kommas getrennte Antwortfeldnamen |

Es gibt keine unterstützten Parameter für Benutzer-ID, Statusfilter, IDs, Stapel, Sortierung oder Cursor. Include nicht hinzufügen: Die Ergebnisse werden nicht erweitert, und die Validierung der Seitenbegrenzung wird auf 10 reduziert.

### Beispiel für Löschanforderung und Seitenumbruch

**Kein Text.** Ohne Abfragezusätze starten:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

So demonstrieren Sie eine kleine Seite:

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

Eine abgekürzte Seite mit zwei Datensätzen, die nur den US-Host als Beispiel verwendet:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Die Datensätze werden nach Änderungszeit und nicht nach Titel oder Erstellungsdatum sortiert. Lesen Sie jeden Array-Member, und bewahren Sie jeden `data[].id` für Detailaufrufe oder Aktualisierungsaufrufe auf. Verwenden Sie nach der Fortsetzung den eigenen regionalen Host des Kontos.

Ein leeres Ergebnis ist eine erfolgreiche Antwort, zum Beispiel:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### Seitenumbruch, Sortierung und Einschließen

Befolgen Sie die [Seitenumbruchsicherungen](#conventions-pagination-and-include-support), einschließlich positiver Grenzwerte, Prüfungen auf wiederholten Verknüpfungen und der Offset-Obergrenze. Ein nächster Link garantiert keinen weiteren Datensatz. Offset-Scans sind keine dauerhaften inkrementellen Prüfpunkte.

Die Sortierung wurde auf die zuletzt geänderte erste festgelegt. &quot;Einschließen&quot; wird für Teilnehmer nicht unterstützt; Administratorvorgänge werden nicht unterstützt. Durch das Vorhandensein einer Reviewerverknüpfung wird ein Benutzerprofil nicht erweitert.

### Fehler und Prüfungen

| Bedingung | HTTP/title | Nächste Prüfung |
| --- | --- | --- |
| Negativer Versatz oder Grenzwert | 400; Titel auf unzulässige Anforderung | Der Entwickler korrigiert die numerische Abfrage. |
| Grenzwert über dem Maximum | 400; `Page limit exceeded` | Der Entwickler verwendet 100 oder weniger ohne Include. Nicht unterstützte Includes entfernen |
| Versatz 5000 oder höher | 400; `Page limit exceeded` | Der Entwickler hält an der abgestützten Decke. kein Cursorersatz vorhanden ist |
| Abfragewert ohne Ganzzahl | 400; Eingabefehlertitel | Entwickler liefert ganze Zahlen |
| Falsche Rolle oder falscher Tokenzugriff | 401; Berechtigungsfehler | Integrationsadministrator prüft Zuschüsse; Entwickler verwendet den Teilnehmerkontext |
| Interner Anforderungsfehler | Fehlertitel/Details | [Fehlerbehebung](#troubleshoot-errors) befolgen |

Keine Übereinstimmungen geben `data=[]` zurück, kein nicht gefundener Fehler. Ein Administrator kann die Einreichungen eines anderen Teilnehmers nicht sichtbar machen, indem er diesem Endpunkt eine Benutzer-ID-Abfrage hinzufügt.

## Endpunkt 3

**POST /externalLearnings**

### Zweck und Zugriff

Erstellen Sie eine neue Einreichung für den authentifizierten Teilnehmer. Mit jeder erfolgreichen POST wird ein neuer Datensatz erstellt. Der neue Datensatz beginnt im Status &quot;`PENDING`&quot; mit &quot;`creationSource=LEARNER`&quot;.

| Teilnehmer | Administration | Berechtigung | Rate | Erfolgreich |
| --- | --- | --- | --- | --- |
| Eigene Einreichung erstellen | Nicht unterstützt | `learner:write` | 15 Anfragen/Minute | **201 erstellt**; eine `externalLearning`-Ressource |

Verwenden Sie `learner:read` auch, wenn der Workflow Einstellungen liest, Upload-Informationen vorbereitet oder das Ergebnis bestätigt. In dieser Familie gibt es keinen Pfad-/Abfrageparameter für die Benutzer-ID und keinen administrativen &quot;on-behalf&quot;-Erstellungsparameter.

### Parameter und Nutzlast

| Parameter oder JSON-Taste | Standort | Erforderlich | Bedeutung |
| --- | --- | --- | --- |
| `data.type` | JSON-Körper | Ja | Genauer Wert `externalLearning` |
| `data.attributes.fields` | JSON-Körper | Ja | Antwort-Array alle aktivierten obligatorischen Felder ohne Anhang einschließen |
| `data.attributes.submissionUrl` | JSON-Körper | Bedingt | Unterstützte S3-Upload-URL erforderlich beim Erstellen, wenn Anhänge aktiviert und obligatorisch sind |
| `fields[externalLearning]` | Abfrage | Nein | Optionale Auswahl der Antwortfelder; keine Änderung der Nutzlastvalidierung |

Senden Sie keine `data.id`, keine Teilnehmerbeziehung, keinen Status, keine Zeitstempel, keine Titeländerung auf oberster Ebene oder keine Informationen für Reviewer. Geben Sie die Titelantwort in `fields` ein.

### Zu ersetzende Voraussetzungen und Werte

1. **Integrationsadministrator:** Bestätigen Sie `learner:write` und den Teilnehmerkontext. &quot;`learner:read`&quot; für den Lese-/Bestätigungsarbeitsablauf gewähren.
2. **Administrator und Entwickler:** Lesen Sie die aktuellen Einstellungen und bestätigen Sie `enabled=true`. Bestätigen Sie die aktivierten/obligatorischen Felder und die Anlagendefinition.
3. **Entwickler:** Rufen Sie alle Feld-IDs und Dropdown-Option-IDs von `GET /externalLearningSettings` ab. Ersetzen Sie die Dummy-UUIDs und die Lernwerte im ausgewählten Beispiel.
4. **Teilnehmer:** Vergewissern Sie sich, dass das übermittelte Erlebnis, die Daten, die Dauer, die Punktzahl und der Beweis ihr eigenes Lernen beschreiben.
5. **Entwickler:** Wenn Sie eine Anlage hinzufügen, schließen Sie den unterstützten Upload ab und ersetzen Sie die Dummy-S3-URL durch die URL der hochgeladenen Datei, bevor Sie die POST senden.

Wählen Sie eines der folgenden Beispiele aus: Sie sind Alternativen, keine Zwei-Anforderungen-Sequenz. Beim Senden beider werden zwei Einreichungen erstellt.

### Beispiel A: Nur-Titel-Einreichung, keine Anlage

**Methode/Pfad:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Erforderliche Berechtigung:** `learner:write`.

**Erforderliches Konto:** Die `title`-Definition ist aktiviert und das einzige obligatorische Feld ohne Anhang; sind optional oder deaktiviert. Dies entspricht den Annahmen für obligatorische Felder in den Beispieleinstellungen. Wenn das Konto über zusätzliche Pflichtfelder oder obligatorische Anhänge verfügt, reicht dieser Text nicht aus.

**Ersetzen:** Der Lerntitel. Bestätigen Sie die Feld-ID `title` für die zurückgegebenen Einstellungen.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Einfügefähiges JSON-Gehäuse:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### Beispiel B: Felder und Abschlussnachweis

**Methode/Pfad:** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Erforderliche Berechtigung:** `learner:write`; Für die Upload-Informationen und die Einstellungslesevorgänge ist zusätzlich `learner:read` erforderlich.

**Für das Konto erforderliche Komponenten:** Titel, Dauer, Datum, Punktzahl, die ausgewählte benutzerdefinierte Dropdown-Liste und Anhänge sind aktiviert. Schließen Sie alle anderen vom Konto konfigurierten Pflichtfelder ein. Die optionalen/obligatorischen Flags des Beispiels sind keine universellen Standardwerte.

**Ersetzen:** Die S3-URL, die UUID des benutzerdefinierten Felds, die UUID der Option, der Titel, die Datumsangaben, die Dauer und die Punktzahl. Feld-/Option-UUIDs stammen von `GET /externalLearningSettings`; Die URL des Anhangs stammt aus dem abgeschlossenen unterstützten Upload und nicht aus einem konstruierten CDN-Pfad.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Einfügefähiges JSON-Gehäuse:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Diese URL ist ein Dummy-Speicherbeispiel und identifiziert keine hochgeladene Datei. Das Feld &quot;`attachments`&quot; wird durch &quot;`submissionUrl`&quot; dargestellt. keine `FILE_UPLOAD` Antwort in `fields` setzen.

### Unterstützende Upload-APIs

Diese unterstützen **misc**-Vorgänge, keine zusätzlichen Vorgänge unter dem externen Lern-Tag.

| Unterstützende Lese- | Teilnehmerberechtigung | Parameter | Zurückgegebene Informationen |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | Keine; keine Leiche | Upload-Informationen für einfache Objekte mit den Schlüsseln `awsKey`, `bucket`, `key`, `region` |
| `GET /uploadSignature` | `learner:read` | Erforderliche Abfrage `to_sign` und `datetime`; keine Leiche | Wert für einfaches Objekt `Signature` |

Verwenden Sie den unterstützten Uploader des Kontos mit seinen Upload-Informationen und Signaturanforderungen. Veröffentlichen Sie keine Upload-Zugangsdaten, Signatur-Eingaben, Signaturen oder URLs für vertrauliche Dateien. Die POST für externes Lernen sendet die URL der hochgeladenen Datei und die Übermittlungsfelder, nicht den Inhalt der Binärdatei.

Eine angegebene Erstellungs-URL muss eine unterstützte S3-HTTPS-URL sein. Eine beliebige Website, ein lokaler Dateipfad oder eine zurückgegebene CDN-URL ist kein Ersatz für diese Erstellungseingabe. Der Dienst überträgt akzeptierte Beweise an seinen Inhaltsübermittlungsort, sodass der zurückgegebene `submissionUrl` von der übermittelten S3-URL abweichen kann.

### Antwort und Bestätigung

Beispiel A: Ein illustrativer Erfolg ist **201 Erstellt**:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. Lesen Sie die zurückgegebenen `data.id` und `data.type`. die von der Antwort zugewiesene Einreichungs-ID beibehalten; die Beispiel-ID nicht als Eingabe verwenden, ohne einen echten Datensatz zu finden.
2. Bestätigen Sie den Titel und die Antwort-Array. Überprüfen Sie bei einer Anlagenübermittlung die zurückgegebenen `submissionUrl`, anstatt davon auszugehen, dass sie der S3-Eingabe entsprechen.
3. `status=PENDING` bestätigen. Eine erfolgreiche Erstellung bedeutet nicht, dass die Beweise genehmigt wurden oder dass andere Lernleistungen vergeben wurden.
4. Lesen Sie `GET /externalLearnings/{id}` mit demselben Teilnehmerkontext und der zurückgegebenen ID, wenn eine Bestätigung erforderlich ist. Die Liste enthält auch Übermittlungs-IDs.
5. Wenn eine Anforderung ein Timeout aufweist oder einen nicht eindeutigen Fehler zurückgibt, überprüfen Sie die Liste, bevor Sie die POST erneut senden. Die Rückgabe des Ergebnisses kann nach einer Änderung fehlschlagen, und eine andere POST kann eine doppelte Übermittlung erstellen.

Das Bedienfeld &quot;API-Referenz-Antwort&quot; kann 200 zur Erstellung auflisten. die **201 Created**-Ressourcenantwort für diesen Vorgang behandeln. Für einen ausstehenden Datensatz ist keine Prüfer-Beziehung oder kein Prüfkommentar erforderlich. Die Zustellung von Benachrichtigungen ist kein Erfolgskriterium für die Erstellung.

### Seitenumbruch, Sortierung, Einschließen und Fehler

Die Erstellungsantwort ist eine Ressource, keine paginierte Liste. Es gibt keine Sortier- oder Einschlusssteuerelemente. Die Erstellung von Administratoren und die Einbeziehung von Administratoren werden nicht unterstützt.

| Bedingung | Öffentliche Resonanz | Wiederherstellung |
| --- | --- | --- |
| Fehlende Daten oder Array der erforderlichen Felder | 400; data/field-missing title | Vollständige JSON-Datei korrigieren |
| Deaktivierte Funktion | 403; `ERROR_NO_PERMISSION` | Administrator überprüft den Status &quot;Externes Lernen aktiviert&quot; |
| Fehlendes/deaktiviertes/ungültiges Feld oder Antwort | 400; `ERROR_BAD_REQUEST` mit Felddetails | Einstellungen aktualisieren und IDs, erforderliche Antworten und Werte korrigieren |
| Unzulässige oder ungültige URL für Anhänge | 400; `ERROR_BAD_REQUEST` mit URL-Details | Überprüfen der Anlageneinstellungen und der tatsächlichen S3-Upload-URL |
| Schreibgeschützte Nutzlastwerte | 400; `Field Unexpected` | Entfernen von Änderungen, die nur die Antwort betreffen |
| Falsche Tokenrolle/falscher Zugriff | 401; Berechtigungsfehler | Überprüfen des Teilnehmerkontexts und der Finanzhilfen |
| Fehler bei Übertragung, internem oder Rücklauf | Fehlerdetails; ein interner Fehler kann 400 sein | Vorhandenen Status überprüfen, bevor die Erstellung wiederholt wird |

Verwenden Sie die geordneten, eigentümerspezifischen Schritte in [Fehlerbehebung](#troubleshoot-errors).

## Endpunkt 4

**GET /externalLearnings/{id}**

### Zweck und Zugriff

Lesen Sie die Einreichung des authentifizierten Teilnehmers, einschließlich verfügbarer Felder und Überprüfungsinformationen. Verwenden Sie diese Option, um einen Schreibvorgang zu bestätigen oder den Status einer Einreichung anzuzeigen.

| Teilnehmer | Administration | Berechtigung | Rate | Erfolgreich |
| --- | --- | --- | --- | --- |
| Eigene Einreichung im Konto des Tokens | Nicht unterstützt | `learner:read` | 15 Anfragen/Minute | 200; eine `externalLearning`-Ressource |

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Einreichungs-ID, die von der POST oder der Teilnehmerliste zurückgegeben wurde |
| `fields[externalLearning]` | Abfrage | Nein | Optionale Antwortfeldauswahl |

**Kein Text.** Ersetzen Sie die Dummy-ID durch eine echte ID, die von `POST /externalLearnings` oder `GET /externalLearnings` im selben Teilnehmerkontext abgerufen wurde.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ein abgekürztes Beispiel für die genehmigte Einreichung:

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### Antwort lesen

- `data.id` und `data.type` identifizieren die Übermittlung.
- `data.attributes.fields` enthält Antworteinträge. Ordnen Sie jeden Eintrag den Einstellungen nach Feld-ID zu, und interpretieren Sie dann den `value`-Eintrag mithilfe der Definitionen/Systemfeldregeln.
- `reviewedAt`, `reviewerComment` und `relationships.reviewerUserId` können ausgelassen werden. Ihre Abwesenheit ist keine universelle No-Review-Garantie.
- Wenn eine Reviewerverknüpfung vorhanden ist, können die zugehörige `type=user` und ID in einer autorisierten `GET /users/{id}` verwendet werden. Siehe die [Kurzanleitung für saubere Aufrufe](#conventions-pagination-and-include-support); Von diesem Endpunkt wird kein eingeschlossenes Benutzerprofil zurückgegeben.

### Seitenumbruch, Sortierung, Einschließen und Fehler

Es handelt sich um einen Einzelressourcenlesevorgang ohne Seitenumbruch oder Sortierung. Include- und verschachtelte Include-Pfade werden für Teilnehmer nicht unterstützt. Administratorvorgänge werden nicht unterstützt.

Eine fehlende, fremde oder nicht numerische Übermittlungs-ID gibt **400** zurück, mit `code=OBJECT_DOESNT_EXIST` und Titel **Objekt ist nicht vorhanden**. Dies ist keine leere erfolgreiche Detailantwort. Die Teilnehmerliste kann dagegen erfolgreich ein leeres Array zurückgeben.

| Bedingung | Antwort auf die Prüfung | Nächste Prüfung |
| --- | --- | --- |
| Einreichung für den Teilnehmer nicht verfügbar | 400; `OBJECT_DOESNT_EXIST` | Erneutes Auffinden einer eigenen Einreichungs-ID aus der Liste den Token-/Kontokontext beibehalten |
| Falsche Rolle/falscher Zugriff | 401; Berechtigungsfehler | Integrationsadministrator prüft Zuschüsse; Entwickler verwendet den Teilnehmerkontext |
| Ungültige ausgewählte Felder | 400; Feldauswahltitel | Korrigieren der Antwortfeldabfrage |
| Interner Fehler | Fehlertitel/Details | [Fehler beheben](#troubleshoot-errors) |

Ein Administrator kann diesen Lesevorgang nicht autorisieren, indem er eine ID eingibt, die vom Konto oder der Übermittlung eines anderen Teilnehmers kopiert wurde.

## Endpunkt 5

**PUT /externalLearnings/{id}**

### Zweck und Zugriff

Aktualisieren Sie die ausstehende Einreichung des Teilnehmers selbst. Dieser Vorgang verwendet PUT, die ausgelassenen Schreibattribute bleiben jedoch unverändert. Ein bereitgestelltes `fields`-Array ersetzt alle gespeicherten Antworten. Es handelt sich nicht nur um eine Zusammenführung der bearbeiteten Einträge.

| Teilnehmer | Administration | Berechtigung | Rate | Erfolgreich |
| --- | --- | --- | --- | --- |
| Eigene ausstehende Einreichung | Nicht unterstützt | `learner:write` | 15 Anfragen/Minute | 200; `externalLearning`-Ressource wurde aktualisiert |

Genehmigte und abgelehnte Einreichungen können mit diesem Vorgang nicht bearbeitet werden. Bestehende ausstehende Einreichungen können bearbeitet werden, wenn das Konto neue Einreichungen für externes Lernen deaktiviert. Es gelten weiterhin die Prüfungen des Eigentums und der Felder/Werte.

### Parameter und Nutzlast

| Parameter oder JSON-Taste | Standort | Erforderlich | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad | Ja | Eigene Einreichungs-ID von der POST oder der Teilnehmerliste/dem Teilnehmerdetail |
| `data.type` | JSON-Körper | Ja | `externalLearning` |
| `data.attributes.fields` | JSON-Körper | Nein | Wenn angegeben, vollständiges Ersatzantwortarray mit aktivierten Pflichtfeldern |
| `data.attributes.submissionUrl` | JSON-Körper | Nein | Neue unterstützte S3-URL zum Ersetzen von Anhängen Die tatsächlich zurückgegebene CDN-URL ist kein Ersatz |
| `fields[externalLearning]` | Abfrage | Nein | Optionale Antwortfeldauswahl |

Die Anforderung ist eine **JSON-Body-PUT**, kein reiner Abfrageaufruf oder eine PATCH. `data.id` nicht einschließen: Der Pfad identifiziert das Ziel, und eine Body ID wird nicht als Gleichheits- oder Parallelitätsprüfung verwendet.

### Zu ersetzende Voraussetzungen und Werte

1. **Integrationsadministrator:** Bestätigen Sie `learner:write` und den Teilnehmerkontext sowie `learner:read` zur Vorbereitung und Bestätigung.
2. **Entwickler:** Rufen Sie die eigentliche Übermittlungs-ID von der POST oder `GET /externalLearnings` ab, und lesen Sie dann die Details mit demselben Teilnehmerkontext.
3. **Teilnehmer und Entwickler:** Bestätigen Sie `status=PENDING`. Das genehmigte Muster mit der Nummer 86002 ist schreibgeschützt. die Update-Beispiele Ziel-Dummy ausstehende ID-86001.
4. **Administrator und Entwickler:** Überprüfen Sie die aktuellen Felddefinitionen. Fügen Sie beim Ersetzen von Antworten alle aktivierten Pflichtfelder hinzu und behalten Sie alle optionalen Antworten bei, die gespeichert bleiben müssen.
5. **Entwickler:** Ersetzen Sie alle Beispiel-IDs/UUIDs und Werte. Verwenden Sie für einen neuen Anhang den tatsächlich abgeschlossenen S3-Upload und bestätigen Sie, dass Anhänge die neue URL akzeptieren.

### Beispiel A: Ersetzen des Antwort-Arrays, Beibehalten der Anlage

**Methode/Pfad:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Erforderliche Berechtigung:** `learner:write`.

**Voraussetzungen:** Das eigentliche Ziel gehört dem Teilnehmer und ist ausstehend. Alle fünf aufgeführten Antwortdefinitionen sind aktiviert. Der Text enthält alle aktivierten Pflichtfelder. Das Dummy-Dropdownfeld und die Option-IDs müssen durch Werte von `GET /externalLearningSettings` ersetzt werden.

**Ersetzen:** Pfadübermittlungs-ID aus Erstellung/Liste, Dropdown-UUIDs aus Einstellungen und die Lernwerte. Bei Auslassung von &quot;`submissionUrl`&quot; bleibt jede gespeicherte Anlage unverändert.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Einfügefähiges JSON-Gehäuse:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Reduzieren Sie diesen Textkörper nicht auf den Punkteeintrag allein, wenn Titel oder andere Felder obligatorisch sind. Eine optionale Antwort, die in einem angegebenen Ersatz-Array ausgelassen wurde, wird nicht automatisch beibehalten.

### Beispiel B: Nur Anlage ersetzen

**Methode/Pfad:** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Erforderliche Berechtigung:** `learner:write`; &quot;`learner:read`&quot; ist für Einstellungen/Upload-Lesevorgänge erforderlich.

**Voraussetzungen:** Eigenes ausstehendes Ziel und unterstützter abgeschlossener S3-Upload; Anlagen akzeptieren eine neue URL. Es wurde kein Antwortarray angegeben, sodass vorhandene Antworten unverändert bleiben.

**Ersetzen:** Die Pfad-ID aus der Erstellung/Liste und die Dummy-URL durch die tatsächlich hochgeladene S3-URL.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Einfügefähiges JSON-Gehäuse:

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

Die Beispiel-URL ist kein echter Upload. Ändern Sie eine Anlage nicht, indem Sie eine CDN-URL bearbeiten oder eine andere zurückgegebene CDN-URL erneut senden: Eine erkannte CDN-Eingabe wird beim Ersetzen ignoriert. Eine Null-, fehlende oder leere URL löscht auch die Anlage nicht.

### Antwort und Bestätigung

Beispiel A: Eine illustrative **200 OK**-Ressource ist:

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. Bestätigen Sie, dass `data.id` das beabsichtigte Pfadziel und `data.type=externalLearning` ist.
2. Vergleichen Sie das zurückgegebene Antwort-Array mit der gewünschten vollständigen Ersetzung. Überprüfen Sie den Titel anhand der Antwort `title` und der schreibgeschützten Projektion des Titels.
3. Überprüfen Sie zum Ersetzen des Anhangs den zurückgegebenen `submissionUrl` und den zulässigen Beweis-Anzeige-/Download-Workflow. Hierbei kann es sich um eine Inhaltsübermittlungs-URL handeln, nicht um die übermittelte S3-URL.
4. Lesen Sie `GET /externalLearnings/{id}` mit demselben Teilnehmerkontext, wenn eine Bestätigung erforderlich ist. Behandeln Sie ein leeres Update oder ein geändertes `modifiedAt` allein nicht als Beweis dafür, dass sich ein ignoriertes Attribut geändert hat.
5. Bevor Sie einen unsicheren Schreibvorgang wiederholen, überprüfen Sie den Datensatz. Verwenden Sie keine wiederholten PUT-Anforderungen als Statusaktualisierungsmechanismus. GET verwenden.

### Seitenumbruch, Sortierung, Einschließen und Fehler

Die Antwort ist eine Ressource ohne Seitenumbruch, Sortierung oder Einschließen. Admin-Update und Admin Include werden nicht unterstützt.

| Bedingung | HTTP/public detail | Wiederherstellung |
| --- | --- | --- |
| Fehlendes numerisches Ziel bei aktivierter Funktion | 404; `ERROR_NOT_FOUND` | Erneutes Erkennen einer eigenen Ziel-ID und eines eigenen Kontokontexts |
| Anderer Eigentümer | 403; `ERROR_NO_PERMISSION` | Verwenden Sie den richtigen Teilnehmerkontext. keine Benutzer-ID-Abfrage hinzufügen |
| Bereits genehmigt/abgelehnt | 409; `ERROR_UPDATE_CONFLICT` | Lesestatus und Verwenden des Arbeitsablaufs für Überprüfungen/neue Einreichungen, nicht ein weiterer Bearbeitungsversuch |
| Deaktivierte Funktion ohne berechtigtes ausstehendes Ziel | 403; `ERROR_NO_PERMISSION` | Administrator überprüft den aktivierten Status. Entwickler bestätigt das eigentliche Ziel |
| Unvollständiges/ungültiges Antwortarray | 400; `ERROR_BAD_REQUEST` | Einstellungen aktualisieren und den gewünschten Austausch senden |
| Unzulässige/ungültige neue URL | 400; `ERROR_BAD_REQUEST` | Anhänge prüfen und S3-Upload abgeschlossen |
| Schreibgeschützte Werte oder fehlerhafter Körper | 400; Nutzlasttitel/-details | JSON-Fehler korrigieren die vollständige GET-Ressource nicht kopieren |
| Falsche Rolle/falscher Zugriff | 401; Berechtigungsfehler | Überprüfen des Teilnehmerkontexts und der Finanzhilfen |
| Interner/Rücklesefehler | Fehlerdetails | Inspect-Status vor dem Wiederholen der Änderung |

Bei der Validierung kann zuerst eine frühere fehlgeschlagene Voraussetzung gemeldet werden. Bei einer Anforderung für ein deaktiviertes Konto mit einem nicht verfügbaren Ziel wird nicht garantiert, dass dieselbe nicht gefundene Prüfung wie bei einer Anforderung für ein aktiviertes Konto erreicht wird. Verwenden Sie die geordneten Schritte in [Fehlerbehebung](#troubleshoot-errors).

## Fehlerbehebung

Lesen Sie zuerst den **HTTP-Status**, dann die verfügbaren `code`, `errorId`, `title` und `source.info`. Nehmen Sie keine einzelne `meta.error`-Struktur für diese Familie an. Nicht jeder Fehler enthält sowohl Code als auch errorId.

Eine abgekürzte Konfliktreaktion kann wie folgt aussehen:

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

Die spezifische errorId und die Informationen können nützlicher sein als der allgemeine Titel. Die folgenden Tabellen geben die Fehlerbehebungsschritte **in der Reihenfolge** an. Ersetzen Sie Nachrichtenplatzhalter wie `<fieldId>`, `<type>` und `<submissionId>` durch die in der tatsächlichen Antwort angegebenen Werte.

**Eigentümer der Benutzeroberfläche:** Der Integrationsadministrator besitzt Anwendungsberechtigungen und Autorisierungseinstellungen in **Anwendungen**. Der Administrator besitzt die Feldkonfiguration für das externe Konto-Lernen. Der Manager/festgelegte Prüfer besitzt Überprüfungsentscheidungen. Autoren beheben keine Token-Formate, Feld-Antwort-JSON, Eigentümer oder Überprüfungssperre, indem sie die Kurseinstellungen ändern. Wenn keine Änderung der Benutzeroberfläche erfolgt, korrigiert der Entwickler die Anforderung. keine Workaround für die Konfiguration erfinden.

### Authentifizierungs- und Rollenfehler

| Antwort oder Bedingung | Geordnete Schritte zur Fehlerbehebung |
| --- | --- |
| 401; `Unauthorized Access`, falsche effektive Rolle oder Tokenzugriffsfehler | &#x200B;1. **Entwickler:** Überprüfen Sie die Autorisierung des regionalen Hosts und des Bearers. Verwenden Sie das Token des angemeldeten Teilnehmers anstelle des Administratorkontexts.<br>2. **Integrationsadministrator:** Überprüfen Sie die Lese-/Schreibberechtigungen der Teilnehmer der Anwendung in Anwendungen und im Kontext des autorisierten Kontos/Benutzers. Ein ungültiges oder abgelaufenes Token muss über OAuth korrigiert werden, keine Autoren-/Admin-Funktionseinstellung.<br>3. **Entwickler:** Wiederholen Sie den erforderlichen Lese- oder Schreibvorgang mit der korrigierten Teilnehmerautorisierung. den API-Referenzselektor nicht als Autorisierungs-Fix ändern. |

Verwenden Sie für ein ungültiges Token den unterstützten OAuth-Workflow für Verlängerung/Neuautorisierung. Senden Sie niemals Clientgeheimnisse oder Aktualisierungstoken an eine öffentliche Teilnehmeroberfläche oder fügen Sie sie in ein Support-Beispiel ein.

### Anforderungstexte, Parameter und Antwortfelder

| Öffentliche Rechtstitel oder Bedingung | Geordnete Schritte zur Fehlerbehebung |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **Entwickler:** Fügen Sie das `data`-Objekt der obersten Ebene hinzu und geben Sie `type=externalLearning` exakt dem JSON-Text hinzu.<br>2. **Entwickler:** Vergleichen Sie mit dem vollständigen POST-/PUT-Beispiel. Keine Benutzeroberflächeneinstellung für Administratoren oder Autoren korrigiert das Envelope.<br>3. **Entwickler:** Senden Sie den korrigierten Text erneut in ein Testkonto, und überprüfen Sie die zurückgegebene Ressource. |
| 400; `Field Missing`, mit `source.info=fields` beim Erstellen | &#x200B;1. **Entwickler:** Geben Sie ein `data.attributes.fields`-Array ohne NULL an.<br>2. **Administrator und Entwickler:** Überprüfen Sie die aktivierten obligatorischen Felddefinitionen. Das Array muss auch diese Kontoanforderungen erfüllen. Entfernen Sie keine obligatorischen Einstellungen, um ein fehlendes JSON-Mitglied zu kompensieren.<br>3. **Entwickler:** Senden Sie den gesamten Erstellungstext, und bestätigen Sie die Antworten in der Antwort 201. |
| 400; `Field Unexpected` | &#x200B;1. **Entwickler:** Entfernen Sie bekannte reine Antwortänderungen wie Status, Zeitstempel, `attributes.title` oder Reviewerbeziehungen. Nur Felder und &quot;submissionUrl&quot; sind Schreibattribute.<br>2. **Entwickler:** Verwenden Sie das Schreibbeispiel, keine kopierte GET-Ressource. Keine Benutzeroberflächenberechtigung für Administrator/Autor macht diese Member hier schreibbar.<br>3. **Entwickler:** Wiederholen Sie den Vorgang und bestätigen Sie die gewünschten unterstützten Änderungen. |
| 400; `Field Type incorrect` | &#x200B;1. **Entwickler:** Überprüfen Sie den JSON-Typ des benannten Attributs. fields ist ein Array und submissionUrl ist eine Zeichenfolge.<br>2. **Administrator und Entwickler:** Vergleichen Sie die Antwortwerte mit der Felddefinition des Kontos. keine Änderung der Benutzeroberfläche behebt eine Fehlanpassung der Array-/Zeichenfolgenumhüllung.<br>3. **Entwickler:** Senden Sie korrekt eingegebene Werte, und überprüfen Sie das resultierende Feld-Array. |
| 400; `Allowed fields` oder ein ungültiger Titel im Text-/Attributformat | &#x200B;1. **Entwickler:** Stellen Sie die vollständige Daten-/Typ-/Attributform wieder her, und verwenden Sie nur die zulässigen Schreibattribute.<br>2. **Entwickler:** Überprüfen Sie die gültige JSON und den tatsächlichen Text, nicht nur das Antwortmodell des Verweises. Keine Änderung der Administrator-/Autoren-Benutzeroberfläche gilt für fehlerhaftes JSON.<br>3. **Entwickler:** Senden Sie das entsprechende POST- oder PUT-Beispiel erneut mit echten Kontowerten. |
| 400; `Incorrect field key` | &#x200B;1. **Entwickler:** Verwenden Sie `fields[externalLearning]` oder `fields[externalLearningSettings]` für den tatsächlichen Antworttyp.<br>2. **Entwickler:** Korrigieren des Abfrageschlüssels; Dies ist keine Anforderung zum Ändern der Felddefinition eines Kontos in der Admin-Benutzeroberfläche.<br>3. **Entwickler:** Wiederholen Sie den Vorgang ohne Feldauswahl, und fügen Sie dann die korrigierte Auswahl hinzu. |
| 400; `Incorrect field value` für die Antwortauswahl | &#x200B;1. **Entwickler:** Verwenden Sie den genauen Namen des Ressourcenattributs/der Beziehung, z. B. Titel, Status oder reviewerUserId.<br>2. **Entwickler:** Separate Antwortauswahl von benutzerdefinierten Antwort-IDs; Die Konfiguration eines Administrator-/Autorenfelds ist keine Korrektur für eine falsch geschriebene Antwortfeldabfrage.<br>3. **Entwickler:** Wiederholen Sie einen sauberen Anruf und anschließend die korrigierte Abfrage. |
| 400; Paginierungsfehler/Nicht-Ganzzahl oder generischer numerischer Eingabefehler | &#x200B;1. **Entwickler:** Ganzzahlen verwenden; Der Offset muss nicht negativ sein und das Limit muss positiv sein.<br>2. **Entwickler:** Entfernen Sie nicht unterstützte Abfrageschlüssel. Keine Änderung der Benutzeroberfläche für Administratoren/Autoren behebt die numerische Abfragesyntax.<br>3. **Entwickler:** Wiederholen Sie den Offset 0/limit 10, und fahren Sie dann normal fort. |
| 400; `Page limit exceeded`, da das Limit zu groß ist | &#x200B;1. **Entwickler:** Verwenden Sie 100 oder weniger ohne include; Entfernen Sie nicht unterstützte Includes. Eine nicht leere Include-Abfrage ist auf 10.0&rbrace;2 begrenzt. <br>**Entwickler:** Korrigieren Sie die Seitengröße, anstatt die Konto- oder Autoreneinstellungen zu ändern.<br>3. **Entwickler:** Starten Sie die Seitensequenz erneut mit einem gültigen positiven Grenzwert. |
| 400; `Page limit exceeded` bei Offset 5000 oder höher | &#x200B;1. **Entwickler:** Stoppen Sie vor der Decke; folgen Sie nicht einem nachfolgenden Link, der darüber hinausgeht.<br>2. **Entwickler:** Fügen Sie keinen IDs-Batch oder -Cursor ein, um das Limit zu umgehen. Es ist keine irreguläre Benutzeroberfläche für Administratoren/Autoren Teil dieses Endpunkts.<br>3. **Entwickler:** Starten Sie spätere Scans von der ersten Seite mit doppelten/wiederholten Verknüpfungssicherungen neu. |
| 400; `Unsupported Media Types` | &#x200B;1. **Entwickler:** Senden Sie den Header &quot;JSON API Accept&quot; und für POST/PUT den in diesem Handbuch angegebenen JSON-Inhaltstyp.<br>2. **Entwickler:** Überprüfen Sie die Header und den Haupttext der aktuellen Anforderung. Keine Einstellung der Administrator-/Autoren-Benutzeroberfläche ändert eine fehlerhafte Medienanforderung.<br>3. **Entwickler:** Wiederholen Sie die unterstützte Methode/den unterstützten Pfad mit korrigierten Kopfzeilen. |
| 400; `Method Not Supported` | &#x200B;1. **Entwickler:** Verwenden Sie die Methode in der Endpunktmatrix. Das Übermittlungsupdate ist PUT, nicht PATCH.<br>2. **Entwickler:** Fügen Sie unter diesen Pfaden keine Methoden zum Überprüfen, Löschen oder Schreiben von Einstellungen hinzu. Keine Rollenänderung in der Benutzeroberfläche führt zu einem fehlenden öffentlichen Vorgang.<br>3. **Entwickler:** Wiederholen Sie die unterstützte Anforderung. |

Unbekannte Attribute können ebenfalls ignoriert anstatt abgelehnt werden. Eine erfolgreiche Antwort ist kein Beweis dafür, dass sich ein nicht dokumentiertes Feld geändert hat. die unterstützten Ergebnisfelder lesen.

### Target, Ownership, Prüfung des Status und Verfügbarkeit

| Antwort und Nachricht | Geordnete Schritte zur Fehlerbehebung |
| --- | --- |
| GET: 400; `code=OBJECT_DOESNT_EXIST`, Titel `Object doesn't exist` | &#x200B;1. **Entwickler:** Abrufen einer eigenen Einreichungs-ID von der POST oder der Teilnehmerliste IDs nicht erraten oder die ID eines anderen Teilnehmers verwenden.<br>2. **Administrator/Teilnehmer:** Bestätigen Sie das beabsichtigte Konto und den Teilnehmerkontext. Der Zugriff auf die Admin-Benutzeroberfläche überschreibt nicht die Sichtbarkeit dieser API nur für Teilnehmer.<br>3. **Entwickler:** Wiederholungsdetails unter demselben autorisierten Teilnehmer; den nicht verfügbaren Datensatz bearbeiten, ohne Daten zu erstellen. |
| PUT: 404; `ERROR_NOT_FOUND` Externe Lernobjektübermittlung mit ID &#39;<submissionId>&#39; not found | &#x200B;1. **Entwickler:** Ermitteln Sie erneut eine numerische Übermittlungs-ID aus der Teilnehmerliste, und überprüfen Sie den Regional-/Account-Kontext.<br>2. **Administrator/Teilnehmer:** Bestätigen Sie den gewünschten Teilnehmer und den Datensatz. behandeln Sie ein Admin-Token nicht als alternativen Zielleser.<br>3. **Entwickler:** Aktualisieren Sie nur einen vorhandenen eigenen ausstehenden Datensatz. Eine frühere Verfügbarkeitsprüfung kann zu einem anderen Fehler führen, wenn die Funktion deaktiviert ist. |
| PUT: 403; `ERROR_NO_PERMISSION` Einreichung gehört nicht zum angegebenen Benutzer | &#x200B;1. **Entwickler:** Beenden Sie die Eigentümerübergreifende Anforderung und bestätigen Sie, welches Teilnehmer-Token verwendet wird.<br>2. **Administrator/Integrationsadministrator:** Überprüfen Sie die beabsichtigte Benutzer-/Kontoautorisierung. weder Author-Einstellungen noch Admin-Kontext-API-Zuwendungen autorisieren hier die Einreichungsbearbeitung eines anderen Teilnehmers.<br>3. **Entwickler:** Verwenden Sie einen autorisierten Arbeitsablauf für eigene Datensätze, keine hinzugefügte Benutzer-ID-Abfrage. |
| PUT: 409; `ERROR_UPDATE_CONFLICT` Die Übermittlung kann nicht aktualisiert werden, da sie bereits GENEHMIGT oder ABGELEHNT wurde. | &#x200B;1. **Entwickler:** Lesen Sie den aktuellen Status und beenden Sie Wiederholungsversuche derselben Bearbeitung.<br>2. **Manager/designierter Überprüfer:** Überprüfen Sie die aufgezeichnete Überprüfungsentscheidung. Kein Umschalten der Admin-/Autor-Berechtigung macht einen geschlossenen Datensatz über diese PUT bearbeitbar.<br>3. **Teilnehmer:** Verwenden Sie einen geeigneten Arbeitsablauf für neue Einreichungen, wenn ein neuer Lerndatensatz erforderlich ist und die Kontoerstellung aktiviert ist. den Überprüfungsstatus nicht überschreiben. |
| Nicht berechtigte Aktualisierung erstellen: 403; `ERROR_NO_PERMISSION` Die externe Lernfunktion ist für dieses Konto nicht aktiviert | &#x200B;1. **Entwickler:** Lesen Sie die Einstellungen, und lesen/identifizieren Sie den beabsichtigten eigenen Datensatz, um ihn zu aktualisieren.<br>2. **Administrator:** Überprüfen Sie den Status &quot;Aktiviertes externes Lernen&quot; und das beabsichtigte Konto. Integrationszuschüsse oder Autorenkurseinstellungen aktivieren keine deaktivierte Funktion.<br>3. **Entwickler:** Nur erstellen, wenn aktiviert; Ein vorhandener eigener ausstehender Datensatz kann für eine Aktualisierung berechtigt sein, dies ist jedoch kein allgemeiner Umweg über die Eigentümerschaft, den Überprüfungsstatus oder Feldprüfungen. |

### Felddefinitionen und normale Werte

Diese Geschäftsfeldfehler verwenden **400**, `errorId=ERROR_BAD_REQUEST` und die ausführliche Meldung in `source.info`.

| Nachricht | Geordnete Schritte zur Fehlerbehebung |
| --- | --- |
| Pflichtfelder fehlen: <fieldIds> | &#x200B;1. **Entwickler:** Lesen Sie die Einstellungen und schließen Sie alle gemeldeten aktivierten obligatorischen Felder ohne Anlage ein.<br>2. **Administrator:** Überprüfen Sie die obligatorische/aktivierte Feldkonfiguration. Bestätigen Sie auf dem PUT, dass die beabsichtigte Ersetzung erforderliche Antworten enthält, nicht nur geänderte Einträge.<br>3. **Entwickler:** Senden Sie das gesamte beabsichtigte Feld-Array erneut, und überprüfen Sie die zurückgegebenen Antworten. |
| Feld mit der ID &#39;<fieldId>&#39; ist in den Kontoeinstellungen nicht definiert. | &#x200B;1. **Entwickler:** Ersetzen Sie die geschätzte/veraltete ID durch eine in coreFields/customFields zurückgegebene ID.<br>2. **Administrator:** Überprüfen Sie die konfigurierten Felddefinitionen des Kontos. keine UUID in der Anforderung erstellen.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit der exakten aktuellen ID und der korrekten Wertform. |
| Feld &#39;<fieldId>&#39; ist nicht aktiviert | &#x200B;1. **Entwickler:** Entfernen Sie die deaktivierte Antwort aus der Anforderung, sofern sich die beabsichtigte Kontokonfiguration nicht ändert.<br>2. **Administrator:** Überprüfen Sie den aktivierten Status dieses Felds. Die Aktivierung muss eine bewusste Richtlinienentscheidung sein und keine Formatierungsumgehung.<br>3. **Entwickler:** Aktualisieren Sie die Einstellungen und senden Sie das entsprechende vollständige Array erneut. |
| Feld &#39;<fieldId>Typenkonflikt: Erwartet &quot;<type>&#39; | &#x200B;1. **Entwickler:** Verwenden Sie den Typ der zurückgegebenen Definition, oder lassen Sie den Antworttyp aus. den Wert korrekt eingeben lassen.<br>2. **Administrator:** Überprüfen Sie den konfigurierten Feldtyp und das beabsichtigte Formularsteuerelement. Autoren ändern dies nicht, indem sie Kursinhalte veröffentlichen.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit der richtigen Definition/dem richtigen Wert. Systembewertung/Datum/Dauer weiterhin ihre Objektformen erfordern. |
| Feld &#39;<fieldId>&#39; hat einen ungültigen Wert. | &#x200B;1. **Entwickler/Teilnehmer:** Geben Sie einen gültigen Wert an. Erforderliche Antworten können nicht NULL sein, und `TEXT` Antworten dürfen nicht die abgelehnten Sequenzen enthalten, die in [Zulässigen Feldwerten](#allowed-field-values).<br>2 aufgeführt sind. **Administrator:** Überprüfen Sie den Typ, den aktivierten Status und den obligatorischen Status der Definition. Eine Berechtigungs- oder Inhaltsprüfung durch nicht zugehörige UI-Einstellungen darf nicht überschrieben werden.<br>3. **Entwickler:** Senden Sie den korrigierten Wert und bestätigen Sie ihn in der Antwort. |
| Feld &#39;<fieldId>Wert muss eine Zahl innerhalb der Ganzzahl sein. | &#x200B;1. **Entwickler:** Senden Sie einen Ganzzahl-kompatiblen Skalar innerhalb des Ganzzahl-Bereichs, kein Objekt oder einen Bruchteil-/Zeichenfolgenwert, der nicht analysiert werden kann.<br>2. **Administrator:** Bestätigen Sie, dass die beabsichtigte Definition eine skalare NUMBER ist, nicht das strukturierte Punktfeld.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit der korrigierten numerischen Antwort. |
| Feld &#39;<fieldId>&#39; value must be a boolean (true/false) | &#x200B;1. **Entwickler:** Senden von JSON &quot;true&quot; oder &quot;false&quot;; Verwenden Sie nicht ja/nein oder 1/0.<br>2. **Administrator:** Bestätigen Sie, dass das Feld CHECKBOX ist und dass die Integration das richtige Steuerelement verwendet.<br>3. **Entwickler:** Wiederholen Sie den Vorgang und überprüfen Sie den booleschen Wert. |
| Feld &#39;<fieldId>Wert ist keine gültige Option. | &#x200B;1. **Entwickler:** Senden Sie die aktuelle option_id aus den Optionen dieses Felds, nicht eine Anzeigebezeichnung.<br>2. **Administrator:** Überprüfen Sie die konfigurierte Dropdown-Liste und die zugehörigen Option-IDs. Der Entwickler aktualisiert die Einstellungen, nachdem die Option geändert wurde.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit der Optionskennung des ausgewählten Felds. |
| Feld &#39;<fieldId>Der Wert muss ein gültiger UTC-Zeitstempel nach ISO 8601 sein. | &#x200B;1. **Entwickler:** Senden Sie einen gültigen UTC ISO 8601-Zeitstempel mit Z; Die detaillierte Meldung enthält einen Beispiel-Zeitstempel.<br>2. **Administrator:** Bestätigen Sie die beabsichtigte skalare TIMESTAMP-Definition. Als Datumsfeld im System verwendet der Entwickler stattdessen das Datumsobjekt. Keine Änderung der Benutzeroberfläche repariert eine ungültige Zeitstempelzeichenfolge.<br>3. **Entwickler:** Wiederholen Sie den richtig geformten Wert, und lesen Sie ihn zurück. |
| Feld &#39;<fieldId>&#39; hat einen nicht unterstützten Typ | &#x200B;1. **Entwickler:** Verwenden einer unterstützten Definition/Wertkombination; JSON_OBJECT ist für die Felder des strukturierten Systems und kein beliebiges benutzerdefiniertes Objekt.<br>2. **Administrator:** Überprüfen Sie den konfigurierten Typ des Felds. interpretieren Sie keine deaktivierte oder inkompatible Definition im Client neu.<br>3. **Entwickler:** Aktualisieren Sie die Einstellungen und senden Sie die unterstützte Antwortform. |

### Fehler bei Punktzahl, Datum und Dauer

Für diese Fehler wird auch **400 ERROR_BAD_REQUEST** verwendet. Durch leere optionale strukturierte Antworten werden keine Standardlernwerte erstellt.

| Nachricht oder Bedingung | Geordnete Schritte zur Fehlerbehebung |
| --- | --- |
| Das Feld &quot;score&quot; muss die numerische max_score und die erreichte_score enthalten | &#x200B;1. **Entwickler:** Senden eines Bewertungsobjekts mit beiden ausgefüllten Schlüsseln; Wenn die Antwort optional und unbekannt ist, lassen Sie sie stattdessen weg.<br>2. **Administrator:** Überprüfen Sie, ob die Punktzahl aktiviert und obligatorisch ist. Keine Einstellung für die Autorenbewertung füllt einen externen Lernwert aus.<br>3. **Entwickler:** Wiederholen Sie den vollständigen Wert und bestätigen Sie die gespeicherten Werte. |
| Das Feld &quot;max_score&quot; und &quot;achievements_score&quot; müssen Ganzzahlen sein. | &#x200B;1. **Entwickler:** Verwenden Sie Werte für die Ganzzahl, keine Brüche oder nicht numerische Zeichenfolgen.<br>2. **Administrator:** Bestätigen Sie die strukturierte Punktedefinition. Keine Benutzeroberflächeneinstellung repariert numerisches JSON.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit gültigen Ganzzahlen. |
| max_score darf nicht negativ sein | &#x200B;1. **Entwickler/Teilnehmer:** Korrigieren Sie die Höchstpunktzahl auf eine nicht negative Ganzzahl und stellen Sie sicher, dass die Lerndaten korrekt sind.<br>2. **Administrator:** Überprüfen Sie die Feldanforderungen für die Punktzahl, nicht die zugehörigen Kursstufen.<br>3. **Entwickler:** Senden der korrigierten Punktzahl; Erreichte Punktzahl auch in der Integration nicht negativ zu halten. |
| erzielte_Punktzahl darf max_score nicht überschreiten | &#x200B;1. **Entwickler/Teilnehmer:** Richtig erreichte oder maximale Punktzahl entsprechend dem tatsächlichen Ergebnis.<br>2. **Administrator:** Überprüfen Sie die Punktedefinition. Eine Berechtigungsänderung ist keine numerische Korrektur.<br>3. **Entwickler:** Wiederholen Sie den Vorgang, und überprüfen Sie beide Werte. |
| Der Wert des Datumsfelds muss ein JSON-Objekt sein, für das mindestens entweder start_date oder end_date angegeben wurde. | &#x200B;1. **Entwickler:** Verwenden Sie das in diesem Handbuch gezeigte Datumsobjekt und fügen Sie ein gültiges start_date- oder end_date-Objekt ein, wenn erforderlich/ausgefüllt; Der vollständige Fehlertext enthält auch das Objektbeispiel.<br>2. **Administrator:** Überprüfungsdatum aktiviert/obligatorische Konfiguration. Keine Einstellung des Autorenmoduls stellt diesen Wert bereit.<br>3. **Entwickler:** Wiederholen Sie den korrekt gestalteten Datumseintrag. |
| Der Wert für das Feld &quot;start_date&quot; oder &quot;end_date&quot; muss ein gültiger UTC-Zeitstempel nach ISO 8601 sein. | &#x200B;1. **Entwickler:** Korrigieren Sie die benannte Zeitstempelzeichenfolge im Datumsobjekt.<br>2. **Administrator:** Anforderungen für das Datumsfeld bestätigen; Keine Änderung der Benutzeroberfläche führt zu einer ungültigen Zeitstempelzeichenfolge.<br>3. **Entwickler:** Wiederholen Sie gültige UTC-Werte, und bestätigen Sie die Datumsnavigation unter den Feldern [].value. |
| start_date muss vor oder gleich end_date sein. | &#x200B;1. **Entwickler/Teilnehmer:** Korrigieren Sie die chronologische Reihenfolge, um das tatsächliche Lernerlebnis widerzuspiegeln.<br>2. **Administrator:** Überprüfen Sie die Datumsdefinition. Es gibt keine Autoren-/Berechtigungsüberschreibungen für zurückgesetzte Datumsangaben.<br>3. **Entwickler:** Wiederholen Sie den Vorgang, und überprüfen Sie beide zurückgegebenen Daten. |
| start_date darf nicht vor 1900-01-01T00:00:00Z liegen. | &#x200B;1. **Entwickler/Teilnehmer:** Korrigieren Sie einen ungültigen historischen Wert auf ein genaues unterstütztes Startdatum.<br>2. **Administrator:** Überprüfen Sie die Datumsanforderung. kein Datum nur zum Umgehen der Validierung erstellen.<br>3. **Entwickler:** Senden Sie den korrigierten unterstützten Wert. |
| duration-Feldwert muss ein JSON-Objekt sein, für das sowohl timeSpan als auch period angegeben sind. | &#x200B;1. **Entwickler:** Geben Sie das vollständige Duration-Objekt an. Die vollständige Meldung enthält ein timeSpan/period-Beispiel.<br>2. **Administrator:** Überprüfungsdauer aktiviert/obligatorische Konfiguration. Keine Einstellung für die Kursdauer des Autors füllt diese externe Antwort.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit beiden Werten, und überprüfen Sie das Ergebnis. |
| duration timeSpan muss eine positive Ganzzahl sein. | &#x200B;1. **Entwickler/Teilnehmer:** Geben Sie eine präzise positive Ganzzahl an. keine Null-, Negativ- oder Bruchwerte verwenden.<br>2. **Administrator:** Bestätigen Sie die beabsichtigte Dauerdefinition. Keine UI-Einstellung repariert eine ungültige Zahl.<br>3. **Entwickler:** Wiederholen Sie den Vorgang und lesen Sie den Wert für die Dauer. |
| Die Dauer muss MINUTEN, STUNDEN, TAGE, WOCHEN, MONATE, JAHRE lauten (Unterscheidung nach Groß- und Kleinschreibung). | &#x200B;1. **Entwickler:** Verwenden Sie einen dieser exakten Großbuchstabenwerte.<br>2. **Entwickler:** Richtige Anforderungsformatierung; Für die Groß-/Kleinschreibung ist keine Änderung der Benutzeroberfläche für Administratoren/Autoren erforderlich.<br>3. **Entwickler:** Wiederholen Sie den Vorgang für das vollständige Duration-Objekt. |

### Anlagenfehler

Für diese Fehler wird **400 ERROR_BAD_REQUEST** verwendet, es sei denn, eine andere Voraussetzung schlägt früher fehl.

| Nachricht oder Bedingung | Geordnete Schritte zur Fehlerbehebung |
| --- | --- |
| submissionUrl ist erforderlich | &#x200B;1. **Entwickler:** Schließen Sie den unterstützten Upload ab und fügen Sie die tatsächliche S3-URL bei der Erstellung ein.<br>2. **Administrator:** Überprüfen von Anlagen aktiviert/obligatorische Konfiguration. Ändern Sie die Richtlinie nur, wenn dies beabsichtigt ist, um erforderliche Nachweise nicht zu überspringen.<br>3. **Entwickler:** Wiederholen Sie den gesamten Erstellungstext, und überprüfen Sie die zurückgegebene Anlage-URL. |
| submitUrl wird nicht akzeptiert, wenn das Feld &quot;Anhänge&quot; deaktiviert ist | &#x200B;1. **Entwickler:** Entfernen Sie die neue URL aus der Anforderung, wenn Anhänge nicht zulässig sind.<br>2. **Administrator:** Überprüfen Sie den Status der vorgesehenen aktivierten Anhänge. Eine Einstellung für die Freigabe oder den Autor umgeht sie nicht.<br>3. **Entwickler:** Aktualisieren Sie die Einstellungen und senden Sie die entsprechende Anforderung erneut. |
| submissionUrl muss eine gültige S3-URL sein. | &#x200B;1. **Entwickler:** Verwenden Sie die abgeschlossene unterstützte S3 HTTPS-Upload-URL, keinen lokalen Pfad, keine willkürliche Site- oder CDN-Beispiel-URL.<br>2. **Integrationsadministrator/Entwickler:** Überprüfen Sie die Leseberechtigung der Teilnehmer für die unterstützenden Upload-Informationen/Signaturaufrufe. Der Administrator überprüft, ob Anhänge akzeptiert werden. Keine Benutzeroberflächeneinstellung behebt eine fehlerhafte URL.<br>3. **Entwickler:** Wiederholen Sie den Vorgang mit der URL der hochgeladenen Datei, und bestätigen Sie das Ergebnis. |
| Feld &#39;<fieldId>&#39; vom Typ FILE_UPLOAD muss als &quot;submissionUrl&quot; angegeben werden, nicht in Feldern. | &#x200B;1. **Entwickler:** Verschieben Sie die Anhangsbehandlung auf &quot;attributes.submissionUrl&quot; und entfernen Sie die Antwort &quot;FILE_UPLOAD&quot;.<br>2. **Administrator:** Konfiguration der Anlage überprüfen; den Werttyp nicht ändern, um vorzugeben, dass der Dateiinhalt Text ist.<br>3. **Entwickler:** Senden Sie den richtig geformten Text. |
| Fehler beim Herunterladen der Übermittlung von S3 oder beim Hochladen der Übermittlung in CDN. | &#x200B;1. **Entwickler:** Überprüfen Sie, ob der tatsächlich unterstützte Upload vorhanden ist und ob die URL intakt ist. Geheimnisse aus Diagnosebeispielen entfernen.<br>2. **Integrationsadministrator/Entwickler:** Überprüfen Sie die Autorisierung des Upload-Workflows. Der Administrator bestätigt die Konfiguration der Anhänge. Übertragungs-/Dienstfehler werden nicht über die Autorenkurseinstellungen behoben.<br>3. **Entwickler:** Inspect vorhandene Einreichungen vor dem erneuten Erstellen; einen dauerhaften Übertragungsfehler mit geschwärzten Anforderungsdetails eskalieren. |

Eine erkannte vorhandene CDN-URL auf dem PUT kann ohne Fehlermeldung ignoriert werden. Bestätigen Sie den Austausch des Anhangs über die zurückgegebene gespeicherte URL, nicht nur über den Erfolgsstatus.

### Interne Ausfälle und unsichere Ergebnisse

1. **Entwickler:** Inspect-Status, errorId/code, title und redigierte source.info. Einige interne Fehler oder Ressourcenrückgabefehler verwenden 400 mit **Es ist ein interner Fehler aufgetreten**; Ich nehme nicht an, dass jeder 400 ein Fehler im JSON-Format ist.
2. **Entwickler:** Lesen Sie die Liste/das Detail des Teilnehmers, um festzustellen, ob die beabsichtigte Änderung aufgetreten ist, bevor Sie eine Mutation wiederholen. Halten Sie die Ziel-ID und die gewünschten Werte verfügbar.
3. **Integrationsadministrator:** Die Anwendungsautorisierung ist weiterhin gültig. **Administrator:** Bestätigen Sie das beabsichtigte Konto und die Konfiguration. Weder die Rolle noch ein Autor sollten nicht zugehörige Einstellungen ändern, um einen Dienstfehler auszublenden.
4. **Entwickler/Support:** Wiederholen Sie geeignete Lesevorgänge mit begrenzten Verzögerungen, wenn der Fehler vorübergehend ist. Eskalieren Sie beständige Fehler mit Methode/Pfad, HTTP-Status, relevanten Fehlerfeldern und geschwärzten Konfigurations-/IDs. Verwenden Sie keine Tokens, Geheimnisse, Signaturwerte, URLs für vertrauliche Beweise oder interne Diagnosen.

## Wichtige Hinweise zur Verwendung

- **Ausstehend ist nicht genehmigt.** POST erstellt einen ausstehenden Datensatz. Weder eine erfolgreiche Erstellung noch ein hochgeladenes Zertifikat bedeuten, dass die Überprüfung abgeschlossen ist.
- **Hier werden nur die eigenen Datensätze des Teilnehmers gelegt.** In dieser Familie gibt es keinen unterstützten Benutzer-ID-Filter oder keine Administratorliste/keinen Erstellungs-/Aktualisierungsweg.
- **PUT ist kein vollständiger Ressourcenersatz.** Ausgelassene Schreibattribute bleiben unverändert, während ein bereitgestelltes Feld-Array das gespeicherte Antwort-Array ersetzt. Ausgelassene optionale Antworten in diesem Array werden nicht automatisch zusammengeführt.
- **Hier ist kein Löschvorgang/Löschvorgang vorhanden.** Null, fehlende oder leere submissionUrl entfernt keine Anlage. Eine zurückgegebene CDN-URL ist keine neue Anhangseingabe.
- **Schreibgeschützte Felder bleiben schreibgeschützt.** Senden Sie den Titel als Feldantwort, nicht &quot;attributes.title&quot;. Status, Erstellungsquelle, Zeitstempel und Prüferinformationen können durch diese Schreibvorgänge nicht bearbeitet werden.
- **Die Pfad-ID steuert die PUT.** Eine Body ID ist keine Identitätsgleichheit, keine Vermeidung von Duplikaten oder eine Parallelitätsprüfung. Lassen Sie es aus.
- Die **Funktionsdeaktivierung schließt keine vorhandenen ausstehenden Datensätze.** Eigene ausstehende Einreichungen können weiterhin aktualisiert werden. Wenn diese Option deaktiviert ist, folgt die Kernfeldvalidierung für diese Bearbeitungen den standardmäßigen Kerndefinitionen, anstatt davon auszugehen, dass gespeicherte Kernüberschreibungen aktiv bleiben. Überprüfen Sie die erforderlichen Kernantworten mit dem Administrator, wenn die Feldvalidierung von der angezeigten gespeicherten Konfiguration abweicht.
- **Es werden keine erfundenen Werte eingetragen.** Ausgelassene Punktzahl, Dauer oder Lerndaten werden nicht zu einem standardmäßigen Erreichungs- oder Abschlussdatum. Vom Server erstellte/geänderte Zeitstempel sind unabhängig von den übermittelten Lerndaten.
- **Die Abwesenheit ist kein Beweis für die Nichtexistenz.** Attribute, die auf NULL festgelegt werden können, und Verknüpfungen mit Reviewern können weggelassen werden. Änderungen am Benutzerlebenszyklus können identifizierende Review-Informationen entfernen, ohne den Review-Status zu löschen.
- **Seitenumbruch ist kein Änderungsfeed.** Geänderte Datensätze können zwischen Offset-Seiten verschoben werden. Es gibt hier keinen unterstützten Cursor, keine geänderte Abfrage, keinen dauerhaften Prüfpunkt oder keinen Löschstream.
- **Ein nächster Link ist keine Garantie.** Dies kann zu einer leeren Seite oder über die Offset-Decke hinaus führen. Positive Grenzwerte, Ursprungskontrollen und Mehrfachverbindungsschutz sind für einen zuverlässigen Seitenübergang erforderlich.
- **Nicht von ignorierten Eingaben abhängig.** Unbekannte Attribute und nicht unterstützte Abfrageschlüssel können keine Funktionen hinzufügen. &quot;Nicht unterstütztes Einschließen&quot; wirkt sich auf Listenbeschränkungen aus, und IDs können die Generierung der nächsten Verknüpfung beeinflussen, ohne einen unterstützten Stapel auszuwählen.
- **Bei diesen Einreichungen handelt es sich um separate Lerndatensätze.** Gehen Sie nicht davon aus, dass diese Familie den Teilnehmer für die Schulung registriert, den Kursfortschritt aktualisiert oder einen ALM-Preis als Nebeneffekt vergibt.

## Häufige Workflows erstellen

### Erstellen eines konfigurationsbasierten Übermittlungsformulars

1. Erhalten Sie die Lese-/Schreibberechtigung der Teilnehmer für den beabsichtigten Arbeitsablauf.
2. Lesen Sie GET /externalLearningSettings. Aktivieren Sie den Status &quot;Aktiviert&quot;, bevor Sie das Angebot erstellen. vorhandene eigene Datensätze können weiterhin angezeigt werden, wenn neue Übertragungen deaktiviert werden.
3. Stellen Sie aktivierte Kern-/benutzerdefinierte Felder mit zurückgegebenen Beschriftungen, Werttypen, Reihenfolge und obligatorischen Werten bereit. Verwenden Sie ein Kontrollkästchen für boolesche Werte und die eigentlichen Option-IDs für Dropdown-Werte.
4. Die Anlageneingabe muss von den üblichen Antworten getrennt sein. Bestimmen Sie, ob das Feld &quot;Anhänge&quot; einen Upload akzeptiert oder erfordert.
5. Bewahren Sie die Feld-IDs und Option-IDs aus der Antwort mit dem Formular auf. Aktualisieren Sie die Definitionen, bevor Sie ein veraltetes Formular nach Konfigurationsänderungen senden.
6. Senden Sie nur zulässige Attribute und zeigen Sie die zurückgegebene Einreichungs-ID/-status an. Erstellen Sie kein Formular, das schreibgeschützte Review- oder Zeitstempelfelder sendet.

### Lernen mit Beweisen senden

1. Vergewissern Sie sich, dass das Lernen und der Nachweis dem authentifizierten Teilnehmer gehören.
2. Lesen Sie die aktuellen Anforderungen für Felder/Anhänge mit Lesezugriff für Teilnehmer.
3. Schließen Sie den unterstützten Upload mit den Upload-Informationen und den Signaturanforderungen ab. Upload-Anmeldeinformationen und vertrauliche URLs bleiben privat.
4. Senden Sie POST /externalLearnings mit der aktuellen S3-URL und dem gesamten erforderlichen Antwort-Array.
5. Handle 201 Erstellt und behalten data.id. Zeigt den zurückgegebenen ausstehenden Status und die verfügbaren gespeicherten Anhangsinformationen an.
6. Lesen Sie den Datensatz später zum Überprüfungsstatus. Leiten Sie die Genehmigung nicht allein aus einer E-Mail, einem Datei-Upload oder einem erfolgreichen HTTP-Vorgang ab.

### Ausstehende Einreichung überarbeiten

1. Entdecken Sie die eigene Einreichungs-ID von der Erstellung oder die Teilnehmerliste.
2. Lesen Sie die aktuellen Details und bestätigen Sie den Status &quot;Ausstehend&quot; vor der Bearbeitung. Der Reviewer kann den Status ändern, während das Formular des Teilnehmers geöffnet ist.
3. Einstellungen aktualisieren. Erstellen Sie das gesamte beabsichtigte Antwort-Array, wobei optionale Antworten erhalten bleiben, die gespeichert bleiben sollen.
4. Senden Sie PUT mit diesem Array, eine neue unterstützte S3-URL, wenn Beweise ersetzt werden, oder beides. Lassen Sie ein Attribut aus, das unverändert bleiben soll.
5. Vergleichen Sie den zurückgegebenen Datensatz mit den gewünschten Werten. Behandeln Sie 409, indem Sie den aktuellen Überprüfungsstatus lesen, anstatt dieselbe Bearbeitung erneut zu versuchen.
6. Verwenden Sie für genehmigte/abgelehnte Datensätze den entsprechenden Arbeitsablauf für neue Einreichungen/Überprüfungen. diese APIs nicht erneut öffnen.

### Aktualisieren des Einreichungsverlaufs eines Teilnehmers

1. Starten Sie GET /externalLearnings bei Offset 0 mit einer positiven Grenze und demselben Teilnehmer-/Kontokontext während des gesamten Scans.
2. Verarbeiten aller Datenmember und Vergleichen von Datensätzen anhand von Typ und ID. Behandeln Sie modifiedAt als zurückgegebene Informationen, nicht als unterstützten Filter &quot;Geändert seit&quot;.
3. Folgen Sie den nächsten Links nur auf dem genehmigten regionalen Ursprung und unter Offset 5000. Bei leeren Ergebnissen oder fehlender Fortsetzung anhalten.
4. Schützen Sie sich vor doppelten Datensätzen, verschobenen Datensätzen und wiederholten Links, während sich der Verlauf des Teilnehmers ändert.
5. Beginnt später, aktualisiert von der ersten Seite. Speichern Sie einen Offset oder einen erfundenen Cursor nicht als dauerhafte Synchronisationsposition.

## Vorbereitung für den Start

| Überprüfen | Eigentümer | Bestätigung |
| --- | --- | --- |
| Regionales Konto und Teilnehmerkontext | Integrationsadministrator/Entwickler | Autorisierung und Anfragen verwenden den zugewiesenen Veranstalter und den gewünschten Teilnehmer |
| Erforderliche OAuth-Zuschüsse | Integrationsadministrator | Lesevorgänge verwenden Teilnehmer:read; schreibt &quot;Teilnehmer verwenden&quot;:write; ein kombinierter Workflow |
| Konto- und Feldkonfiguration | Administrator/Entwickler | Die gelesenen Einstellungen umfassen aktuelle aktivierte/obligatorische Felder und reale Feld-/Option-IDs. |
| Körperform schreiben | Entwickler | Daten-/Typ-/Attribute-Hüllkurve; Nur fields/submissionUrl; Keine schreibgeschützten Werte oder Textkörper-ID kopiert |
| Genauigkeit des Lernwerts | Teilnehmer/Entwickler | Gültige Daten/Dauer/Punktzahl und wahrheitsgemäße Lerninformationen keine gefälschten Standards |
| Nachweisfluss | Entwickler/Administrator | Tatsächliche abgeschlossene unterstützte Upload-URL und entsprechende Anlagenkonfiguration |
| Ergebnisse erstellen/aktualisieren | Entwickler | Handle 201 für POST, 200 für PUT, und bestätigen Sie die aktuellen IDs/Felder/den Status |
| Eigentümer- und Überprüfungssperren | Entwickler/Reviewer | Eigentümerübergreifende und genehmigte/abgelehnte Bearbeitungen werden ohne Problemumgehungen für die Berechtigung behandelt |
| Seitenumbruch und Einschließen | Entwickler | Positivgrenzen, Offset-Decke, Leer-/Repeat-Link-Handhabung; Keine nicht unterstützten Include/Filter/IDs/Cursortasten |
| Datenschutz und Recovery. | Entwickler-/Integrationsadministrator | Keine geheimen oder sensiblen Beweismittel-URLs in Protokollen/Beispielen Nicht eindeutige Schreibzugriffe vor Wiederholung überprüft |

Verwenden Sie ein Testkonto für repräsentative Erstellungen, ausstehende Aktualisierungen, Feldvalidierung, Anlagenbehandlung und Verhalten im Überprüfungsstatus. Bereiten Sie einen geschwärzten Supportdatensatz vor, der die Methode/den Pfad, den HTTP-Status, die relevanten öffentlichen Fehlerfelder und die beabsichtigte Aktion enthält. Der Nachweis der Anwendungsaktion ist von den Inhabertoken und persönlichen Beweisen zu trennen.

## Häufig gestellte Fragen

**Kann ein Admin-Token alle Einreichungen zu externem Lernen lesen?**
Anzahl Alle fünf Vorgänge in dieser Familie sind nur für Teilnehmer und betreffen das Konto/die Einreichungen des authentifizierten Teilnehmers. Die Verantwortlichkeiten für die Einrichtung von Administratoren und die Überprüfung sind von diesen öffentlichen Endpunkten getrennt.

**Ist externes Lernen dasselbe wie ein externes Registrierungsprofil?**
Anzahl Diese Familie zeichnet externe Lerneinreichungen auf. Es wird kein Registrierungsprofil für externe Benutzer erstellt und es wird kein Registrierungsarbeitsablauf ausgeführt.

**Warum wird &quot;Rückgabe 201&quot; erstellt, wenn im Referenzfenster &quot;200&quot; aufgelistet wird?**
Handle **201 erstellt** mit der zurückgegebenen externalLearning-Ressource für POST /externalLearnings. Erhalten Sie data.id und bestätigen Sie den Status/die Antworten dieser Ressource.

**Gibt es einen PATCH-Vorgang?**
Anzahl Das Update verwendet PUT /externalLearnings/{id}. Ausgelassene Attribute werden beibehalten. Ein bereitgestelltes Feld-Array ersetzt gespeicherte Antworten.

**Kann ich nur die geänderte Punktzahl in einem Feld-Array senden?**
Nur, wenn dieses Array auch der vollständige beabsichtigte gespeicherte Antwortsatz ist und die aktivierten Pflichtfelder erfüllt. Ein Ersatzarray führt unveränderte Antworten nicht aus dem vorherigen Datensatz zusammen.

**Kann ich &quot;attributes.title&quot;, &quot;status&quot; oder &quot;reviewerComment&quot; ändern?**
Anzahl Ändern Sie die Titelantwort in den Feldern. Überprüfungsstatus/Kommentare, Erstellungsquelle und Zeitstempel sind durch diese Mutationen schreibgeschützt.

**Kann ich eine abgelehnte Einreichung bearbeiten oder eine genehmigte erneut öffnen?**
Nicht mit dieser PUT. Genehmigte und abgelehnte Einreichungen sind für die Bearbeitung durch den Teilnehmer gesperrt. Verwenden Sie einen geeigneten Arbeitsablauf für neue Einreichungen/Überprüfungen, wenn ein neuer Datensatz benötigt wird.

**Warum kann ein ausstehendes Update noch funktionieren, wenn es aktiviert ist?**
Für vorhandene ausstehende Datensätze gilt eine Ausnahme bei der Berechtigung zur Aktualisierung. Die neue Erstellung bleibt blockiert, und die Eigentümerschaft, Feldvalidierung und die Einschränkungen für den Überprüfungsstatus gelten weiterhin.

**Soll ich eine CDN-URL oder eine S3-URL senden?**
Verwenden Sie zum Erstellen mit Beweisen die tatsächlich unterstützte S3-Upload-URL. Verwenden Sie für den Austausch von Anhängen auf einem PUT eine neue unterstützte S3-URL. Eine erkannte zurückgegebene CDN-URL auf dem PUT ersetzt nicht den gespeicherten Anhang. es wird zu diesem Zweck ignoriert.

**Wie entferne ich eine Anlage?**
Hier wird der Vorgang zum Löschen von Anhängen nicht unterstützt. Missing, null oder empty submissionUrl löscht es nicht.

**Wo erhalte ich IDs für benutzerdefinierte Felder und Dropdown-Optionen?**
Lesen Sie GET /externalLearningSettings. Feld-IDs befinden sich in coreFields/customFields; Die Option-IDs eines Dropdown-Menüs befinden sich in den Optionen [].option_id. Beschriftungen und vom Kunden generierte UUIDs sind kein Ersatz.

**Kann ich include=reviewerUserId oder einen tiefer gehenden Reviewerpfad verwenden?**
Anzahl Bei diesen fünf Vorgängen werden keine Include-Pfade unterstützt. Lesen Sie den verfügbaren Reviewerlink und verwenden Sie eine separat autorisierte GET /users/{id}; Typ und ID abgleichen und die Sichtbarkeit des Benutzers respektieren.

**Bedeutet ein abwesender Überprüfer, dass der Datensatz nie überprüft wurde?**
Nicht unbedingt. Verknüpfungen und andere Werte, die NULL-Werte zulassen, können weggelassen werden, auch nach einer Änderung des Lebenszyklus eines Benutzers. Verwenden Sie den verfügbaren Status und den Zeitstempel der Überprüfung, anstatt eine Identität zu erfinden.

**Kann ich einen Cursor oder einen Offset für meine nächste Synchronisierung speichern?**
Hier ist kein unterstützter Cursor vorhanden und Offset-Seiten sind keine dauerhaften Kontrollpunkte. Starten Sie einen neuen Scan, und verwenden Sie positive Grenzwerte, die Offset-Obergrenze und die Sicherheitsvorkehrungen für doppelte/wiederholte Verknüpfungen.

**Bedeutet jeder 400, dass mein JSON fehlerhaft ist?**
Anzahl Inspect den eigentlichen Titel, die Code-/Fehler-ID und source.info. Einige interne Fehler oder Fehler bei der Ergebnisrückgabe verwenden 400, und eine Mutation wurde möglicherweise abgeschlossen, bevor die Ressource zurückgegeben werden konnte. Überprüfen Sie den Status, bevor Sie die POST erneut versuchen.

## &#x200B;17. Weitere Informationsquellen

- [Wählen Sie den API-Verweis für die USA, die EU oder den APAC-Swagger aus](#test-in-the-swagger-api-reference).
- [Adobe Learning Manager-Entwicklerhandbuch](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual).
- [Adobe Learning Manager-Benutzerhandbuch](https://experienceleague.adobe.com/de/docs/learning-manager/using/user-guide).

Verwenden Sie die regionale Referenz für den zugewiesenen Host des Kontos. Wählen Sie Rolle ändert die API-Ansicht, nicht Anwendungsberechtigungen. Entfernen Sie Token und persönliche Daten aus gemeinsam genutzten Anforderungs-URL-, Curl- und Antwortbeispielen.
