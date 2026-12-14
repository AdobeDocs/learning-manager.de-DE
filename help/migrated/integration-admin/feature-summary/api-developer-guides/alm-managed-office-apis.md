---
title: Adobe Learning Manager Managed Office APIs - Entwicklerhandbuch
description: Konfigurieren Sie ein Store-Feld, entdecken Sie verwaltete Büros und verwalten Sie die Zuweisung von Managern zu Büros.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# Adobe Learning Manager Managed Office APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Verbindet die Verwaltung von Büros und Filialen mit euren Adobe Learning Manager-Workflows. Verwenden Sie die Managed Office-APIs, um das Speicherfeld des Kontos zu konfigurieren, Ämter und ihre Benutzer aufzulisten und die Büroverwaltungszuweisungen eines Benutzers hinzuzufügen oder zu entfernen.

Dieses Handbuch behandelt sechs Vorgänge, deren Administratorberechtigungen, Anforderungsformate, Antworten, Seitenumbruch und Fehlerbehebung. Diese Vorgänge sind im Teilnehmerkontext nicht verfügbar. Unterstützende Benutzer-APIs werden separat identifiziert, wenn sie Ihnen helfen, IDs zu erkennen oder eine Änderung zu bestätigen.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung mit den erforderlichen OAuth-Grants. Verwenden Sie ein Testkonto für Konfigurations- und Zuweisungsänderungen. Eine Bürozuweisung kann die Managerrolle des Zielbenutzers ändern. bestätigen Sie die resultierenden Büros und Rollen nach jedem Wechsel.

[Öffnen Sie den API-Verweis für Ihre Kontoregion](#authentication-and-regions).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen](#scope-and-resources)
2. [Kurzanleitung und Berechtigungen](#quick-reference-and-permissions)
3. [Administrator- und Integrationseinstellung](#administrator-and-integration-setup)
4. [Authentifizierung und Regionen](#authentication-and-regions)
5. [Anforderungs- und Paginierungskonventionen](#request-and-pagination-conventions)
6. [Ressourcenfelder und Identifizierungen](#resource-fields-and-identifiers)
7. [Einschließen und zugehörige Informationen](#include-and-related-information)
8. [Endpunkt 1: GET /managedOffices](#endpoint-1)
9. [Endpunkt 2: POST /managedOffices/configuration](#endpoint-2)
10. [Endpunkt 3: GET /managedOffices/{id}/users](#endpoint-3)
11. [Endpunkt 4: GET /users/{id}/managedOffices](#endpoint-4)
12. [Endpunkt 5: POST /users/{id}/managedOffices](#endpoint-5)
13. [Endpunkt 6: DELETE /users/{id}/managedOffices](#endpoint-6)
14. [Fehlerbehebung](#troubleshoot-errors)
15. [Häufige Workflows erstellen](#build-common-workflows)
16. [Häufige Fragen](#frequently-asked-questions)
17. [Weitere Informationsquellen](#additional-resources)

## Umfang und Ressourcen

Das `managed office`-Tag gruppiert Vorgänge für Büros oder Geschäfte, die von Kontobenutzern verwaltet werden. Es ist keine Registrierungs-, Content- oder allgemeine User-Management-API.

| Begriff | Bedeutung | Wichtiger Unterschied |
| --- | --- | --- |
| Verwaltetes Büro | Ein Büro oder Geschäft, das dem konfigurierten Speicherfeld des Kontos zugeordnet ist | Der öffentliche Ressourcentyp ist `managedOffice`. Behalten Sie die vollständige zurückgegebene ID bei. |
| Speicherfeld | Das aktive Feld, das für die Verwaltung von Büros/Geschäften ausgewählt wurde | Der Feldname ist eine Zeichenfolge, keine Büro-ID. Bei der Konfiguration des Felds werden nicht alle benannten Ämter erstellt. |
| Office-Benutzer | Ein Benutzer, der einem Büro zugeordnet ist | Wenn diese Benutzer aufgelistet werden, wird weder ein Manager zugewiesen noch werden Benutzer zwischen Büros verschoben. |
| Office-Manager | Ein interner Benutzer, dem die Verwaltung eines Büros zugewiesen ist | Die Zuweisung unterscheidet sich von der direkten Managerbeziehung im Profil eines Benutzers. |
| Leiter der Geschäftsführung | Der von `relationships.manager.data` in einer Benutzer-API-Antwort identifizierte Benutzer | In dieser Beziehung werden nicht alle Büroleiter aufgelistet. |
| OAuth-Zuschuss | Eine Anwendungsberechtigung wie `admin:read` oder `admin:write` | Finanzhilfen sind keine Kontorollen. Beim Auswählen einer Rolle in der Referenz werden einem Token keine Berechtigungen erteilt. |

### Grenzen des öffentlichen Betriebs

Diese Produktreihe unterstützt die Erkennung von Office-Benutzern, die Erkennung von Office-Benutzern, die Konfiguration von Filialen und individuelle Zuweisungsänderungen von Managern zu Büros. Es werden keine Office-Umbenennungen, keine individuellen Office-Erstellungen oder -Löschungen, keine Einzelbüro-Detail-GET, kein PATCH oder kein Massenzuweisungsvorgang veröffentlicht.

Das DELETE &quot;Zuordnung&quot; entfernt die Beziehung zwischen einem Benutzer und einem Büro. Der Benutzer wird nicht gelöscht, das Büro wird gelöscht, Büromitglieder werden entfernt und die Konfiguration des Speicherfelds wird nicht gelöscht.

## Kurzanleitung und Berechtigungen

Alle Pfade sind relativ zu Ihrem regionalen Host, gefolgt von `/primeapi/v2`. Bei Pfad- und Abfragenamen wird zwischen Groß- und Kleinschreibung unterschieden. Auswahl der effektiven Rolle des Tokens und der OAuth-Zuschüsse für den jeweiligen Vorgang; Der Administratorzugriff ist keine allgemeine Übermenge des Teilnehmerzugriffs über die ALM-API-Familie hinweg.

| # | Methode und Pfad | Zweck | Teilnehmerkontext | Admin-Kontext | Erfolgsantwort |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | Liste der verwalteten Büros des Kontos | Nicht unterstützt | `admin:read` | 200; `data` Array von verwalteten Büros |
| 2 | `POST /managedOffices/configuration` | Konfigurieren Sie das Speicherfeld des Kontos | Nicht unterstützt | `admin:write` | 204; No-Response-Body |
| 3 | `GET /managedOffices/{id}/users` | Benutzer auflisten, die einer Niederlassung zugeordnet sind | Nicht unterstützt | `admin:read` | 200; `data` Benutzerarray |
| 4 | `GET /users/{id}/managedOffices` | Auflisten der Büromanagementzuweisungen eines Benutzers | Nicht unterstützt | `admin:read` | 200; `data` Array von verwalteten Büros |
| 5 | `POST /users/{id}/managedOffices` | Benutzer eine vorhandene Niederlassung zuweisen | Nicht unterstützt | `admin:write` | 201; No-Response-Body |
| 6 | `DELETE /users/{id}/managedOffices` | Entfernen einer einzelnen Office-Verwaltungszuweisung | Nicht unterstützt | `admin:write` | 204; No-Response-Body |

Ein Teilnehmer-Token kann diese Pfade nicht verwenden, indem es die eigene ID des Teilnehmers ersetzt. Wenn Sie über die Managerrolle verfügen, wird nicht die erforderliche administrative API-Zuweisung bereitgestellt.

**Raten:** In der API-Referenz wird für keinen dieser sechs Vorgänge eine vorgangsspezifische numerische Administratorrate aufgeführt. Interpretieren Sie dies nicht als unbegrenzten Zugriff. Überprüfen Sie ratenbezogene Antwortkopfzeilen, berücksichtigen Sie `Retry-After`, wenn angegeben, und verwenden Sie begrenzte Wiederholungsversuche für geeignete Drosselungen oder vorübergehende Fehler. Siehe [Ratenbegrenzung und vorübergehende Fehler](#rate-limiting-and-transient-failures).

## Administrator- und Integrationseinstellung

### Klare Eigentümerschaft zuweisen

| Eigentümer | Einrichten oder Prüfen | API-Auswirkungen |
| --- | --- | --- |
| Integrationsadministrator | Registrieren Sie die OAuth-Anwendung unter **Anwendungen**, und gewähren Sie die erforderlichen administrativen Lese-/Schreibberechtigungen. | Die Anwendung kann nur Vorgänge aufrufen, die für ihr Token und ihr Konto autorisiert sind. |
| Administrator | Überprüfen Sie **Benutzer > Aktive Felder**, den Namen des Speicherfelds und seine Einstellung mit einem oder mehreren Werten. | Die Konfiguration muss ein kompatibles Feld und einen kompatiblen Wertmodus verwenden. |
| Administrator | Überprüfen Sie die Speicherfeldwerte und die mit diesen Werten verknüpften Benutzer | Bevor Sie ihre IDs abrufen und Manager zuweisen können, müssen Niederlassungen vorhanden sein. |
| Administrator | Überprüfen Sie das Ziel unter **Benutzer > Intern**, einschließlich Konto, Status und Rollen. | Für die Zuweisung ist ein interner, nicht gelöschter Benutzer im selben Konto erforderlich. |
| Administrator und Eigentümer der Integration | Legen Sie fest, welche Benutzeroberfläche, welcher CSV-Import oder welche Verbindung über Speicherwerte und Benutzerdaten verfügt. | Ein späterer Import kann sich auf die Daten auswirken, die die Anwendung liest. Änderungen mit diesem Eigentümer koordinieren. |
| Autor | Keine Konfigurations- oder Berechtigungsüberschreibungen für verwaltete Office | Inhalts-Authoring-Berechtigungen autorisieren diese Vorgänge nicht. |

Die dokumentierten Schritte zur Benutzeroberfläche finden Sie unter [Aktive Felder](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/active-fields) und [Benutzer in Adobe Learning Manager hinzufügen](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups).

### Planen des Speicherfelds vor der Aktivierung der Verwaltung

1. Bitten Sie den Administrator, den gewünschten Namen des aktiven Felds zu bestätigen und zu bestätigen, ob ein Benutzer einen oder mehrere Speicherwerte enthalten soll.
2. Überprüfen Sie in **Benutzer > Aktive Felder** das vorhandene Feld und seine **Gruppierbar**- und **Mehrwertige**-Einstellungen. Verwenden Sie **Werte anzeigen**, um die genehmigten Werte über den unterstützten Arbeitsablauf der Benutzeroberfläche zu überprüfen oder zu verwalten.
3. Überprüfen Sie, ob das Konto bereits ein anderes Speicherfeld verwendet. Der Konfigurationsvorgang aktiviert ein ausgewähltes Feld. es ersetzt kein vorhandenes konfiguriertes Feld durch einen anderen Namen.
4. Wenn das Feld bereits vorhanden ist, verwenden Sie denselben Modus mit einem oder mehreren Werten. Verwenden Sie diesen Vorgang nicht als Feldtypkonvertierung.
5. Koordinieren Sie die Werte für das Büro und die Mitgliedschaft mit dem Administrator und dem Eigentümer des Imports oder der Verbindung. Entdecken Sie nach der Festlegung der Werte die tatsächlichen Büros mit `GET /managedOffices`.

Die Konfiguration verwendet ein aktives Feld für den internen Benutzer. Dadurch sind externe Benutzer nicht für die Zuweisung eines Office-Managers berechtigt. Verwenden Sie einen aktiven internen Testbenutzer für die ersten Tests, wobei die Berechtigungsregel der API klar definiert ist: Das Ziel muss intern sein und darf nicht gelöscht werden.

### Rollenänderungen verstehen

Durch Zuweisen eines Büros erhält der Zielbenutzer die Manager-Rolle, sofern noch nicht vorhanden, und ALM fügt eine Benachrichtigung für einen neuen Manager in die Warteschlange ein, die nach dem Übernehmen der Änderung gesendet wird. Durch das Entfernen einer Zuweisung wird diese Rolle nur entfernt, wenn der Benutzer keine anderen Büros verwaltet und keine aktiven Berichtsgruppen hat. Überprüfen Sie die Rollen separat über `GET /users/{id}` nach dem Rücklesen der Bürozuweisung.

Durch keine der beiden Aktionen wird `relationships.manager` in einem Teilnehmerprofil geändert. Büromanagement und direkte Berichterstattung sind unterschiedliche Beziehungen.

## Authentifizierung und Regionen

Verwenden Sie den Ihrem Konto zugewiesenen regionalen Host für Autorisierungs- und API-Anfragen. Bitten Sie den Administrator, die Region zu bestätigen, wenn Sie sich nicht sicher sind. Die folgenden regionalen Links sind Einstiegspunkte in die API-Referenz und kein Grund, das Token eines Kontos an eine andere Region zu senden.

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Frankreich-API-Referenz öffnen](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Die US-Rollendefinitionen sind auch als [Admin Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN) und [Learner Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER) verfügbar.

### Testen in der Swagger-API-Referenz

1. Öffnen Sie die Referenz für die Region Ihres Kontos. Wählen Sie in **Rolle auswählen** die Option **Administrator** für einen verwalteten Office-Vorgang aus. Durch die Auswahl von **Teilnehmer** werden diese Vorgänge nicht aktiviert.
2. Wählen Sie **Autorisieren** aus und verwenden Sie die Autorisierung für das beabsichtigte Testkonto. Die Rollenauswahl ändert die angezeigte Referenz, nicht die Berechtigungen eines vorhandenen Tokens.
3. Erweitern Sie **verwaltetes Büro**, und wählen Sie den Vorgang aus. Ersetzen Sie die Beispielpfad-IDs, die Office-IDs und die Feldnamen durch die Werte aus Ihrem Testkonto.
4. Füllen Sie zum Konfigurieren die Abfrageparameter aus, und senden Sie **keinen Text**. Geben Sie für die POST oder das DELETE der Zuweisung den separaten flachen JSON-Textkörper ein, der im Endpunktabschnitt angezeigt wird.
5. Wählen Sie **Testen!**. Inspect **Anforderungs-URL** zum Bestätigen des regionalen Hosts, Pfads und der codierten Abfragewerte. Der generierte **Curl**-Wert ist eine Darstellung der Anforderung. Überprüfen Sie es auf unerwartete Parameter, ohne das Authentifizierungs-Material freizugeben.
6. Inspect gibt den Antwortstatus und den Text an. Eine erfolgreiche 201- oder 204-Schreibreaktion in dieser Familie verfügt über keinen Ressourcentext. Befolgen Sie die Rückleseschritte des Endpunkts, um das gewünschte Ergebnis zu bestätigen.

**Wichtig:** Jetzt testen! sendet eine echte Anforderung. Verwenden Sie ein Testkonto für Konfiguration, Zuweisung und Entfernung. Schwärzen Sie Token, personenbezogene Daten und vertrauliche Antwortfelder, bevor Sie Anfragen oder Antworten freigeben.

### Anforderungsheader

Für Lesevorgänge:

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

Senden Sie bei POST und DELETE der Aufgabe auch Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Speichern Sie Token auf einem vertrauenswürdigen Backend und gewähren Sie nur die Berechtigungen, die für den Arbeitsablauf erforderlich sind. Ergebnisse von Office-Mitgliedern können personenbezogene Daten enthalten, einschließlich E-Mail-Adressen, Profilfeldern und Managerbeziehungen. Beschränkt die Archivierung, Freigabe von Antworten und Protokollierung auf genehmigte Anwendungen.

## Anforderungs- und Paginierungskonventionen

### Textkörper und Antwortformen anfordern

| Vorgang | Anforderungstext | Antwortform |
| --- | --- | --- |
| Die drei GET-Maßnahmen | Keine Körperschaft | JSON mit einem `data`-Array |
| `POST /managedOffices/configuration` | Keine Stelle; nur Abfrageparameter | 204 ohne Körper |
| `POST /users/{id}/managedOffices` | Flaches JSON mit `id` und `type` auf oberster Ebene | 201 ohne Körper |
| `DELETE /users/{id}/managedOffices` | Dieselbe flache JSON-Form | 204 ohne Körper |

Wenden Sie keinen `data`-Wrapper auf die beiden Zuweisungstexte an. Fügen Sie kein ganzes Antwortobjekt für verwaltete Büros, einschließlich `attributes`, in die Zuweisungsanforderung ein. Die Einrichtung wählt eine bestehende Dienststelle aus; Es ist kein Office-Update.

**API-Referenznotizen:** Der Verweis listet 200 für die drei Schreibvorgänge auf und beschreibt Ressourcenantworten für die Zuweisung und Entfernung. Verwenden Sie die in diesem Handbuch aufgeführten Statuscodes und die Handhabung des leeren Körpers. Der Verweis markiert `isMultiValued` auch als erforderlich. Ein nicht angegebener Wert wird als &quot;`true`&quot; angewendet. Geben Sie diese explizit an, um die Konfigurationsabsicht deutlich zu machen.

### Seitengröße und ID-Stapel

| Einstellung | In dieser Familie verwenden |
| --- | --- |
| `page[offset]` | Der Standardwert ist 0. Verwenden Sie den Offset für nicht negative Ganzzahlen. |
| `page[limit]` | Der Standardwert ist 10. Verwenden Sie einen positiven Wert zwischen 1 und 100 für eine Anforderung zum Löschen einer Liste ohne `include`. |
| Kein Seitenformat | Akzeptiert, aber vermeiden, da der Scanvorgang dadurch nicht vorangetrieben wird. |
| `ids` | Veröffentlicht nur auf den zwei Büroplans. Übergeben Sie maximal 10 durch Kommas getrennte vollständige Büro-IDs. Wiederholte IDs werden bis zum angegebenen Grenzwert gezählt. |
| `include` | Nicht für diese Vorgänge veröffentlicht. Ein nicht deklarierter, nicht leerer Wert reduziert die Validierungsbeschränkung für die Seitengröße auf 10. es stellt keine unterstützte Expansion her. |
| `page[cursor]` | Kein veröffentlichter Seitenumbruchparameter für diese Familie. |

Die Seitenbeschreibungen der Referenz geben maximal 10 an. Größere saubere Seiten bis 100 werden akzeptiert. Beginnen Sie mit 10, es sei denn, Ihr Arbeitsablauf erfordert eine größere Seite. Eine größere Seite erhöht das Limit für 10-ID-Stapel nicht.

Verwenden Sie `ids` für eine kleine Suche, nicht für einen paginierten Export. Lassen Sie `page[offset]` und `page[limit]` bei Verwendung von `ids` deaktiviert. Bei der Kombination dieser Parameter darf es sich nicht um dasselbe Paging handeln.

### Fortsetzung und Bestellung

Verwenden Sie die folgenden endpunktspezifischen Paging-Schritte. Office-Listen können eine Offset-basierte `links.next` auf einer vollständigen, ungefilterten Seite zurückgeben. Explizite ID-Nachschlagemöglichkeiten bieten keine normalen Fortsetzungsverknüpfungen.

Erweitern Sie `page[offset]` explizit für den Vorgang des Büromitglieds: Die erste Antwort kann `links.next` auslassen, selbst wenn die Seite voll ist. Ein fehlender nächster Link in dieser Antwort ist kein Abschlusssignal.

Gehen Sie nicht davon aus, dass IDs als Zahlen sortiert werden. `sort=id` für wiederholbare Scans der Office-Liste beibehalten und absteigende Office-Seiten pro Benutzer nicht als zuverlässigen globalen absteigenden Scan verwenden. Lesevorgänge für Office-Mitglieder veröffentlichen keinen Sortierparameter. Entfernen Sie während eines Scans Duplikate vom Paar &quot;`(type, id)`&quot; und das Konto für Mitgliedschaftsänderungen.

Ein von einer unterstützenden API zurückgegebener Fortsetzungswert ist kein dauerhafter Synchronisationscheckpunkt. Starten Sie einen neuen Scan, um eine spätere Synchronisierung zu ermöglichen, sorgen Sie dafür, dass die Konto- und Anforderungseinstellungen während jedes Scans konsistent bleiben, und schützen Sie sich vor wiederholten Verknüpfungen oder nicht fortschreitenden Verschiebungen. Bei diesen Listenvorgängen handelt es sich nicht um einen Löschfeed oder einen stabilen Snapshot.

### Änderungen vor dem erneuten Versuch bestätigen

Assignment-POST und -DELETE werden asynchron verarbeitet. Nur die Validierungsprüfungen werden vor dem Senden der Antwort ausgeführt. Ein Fehler bei der späteren Verarbeitung wird dem Aufrufer nicht zurückgegeben, sodass ein 201- oder 204-Fehler nicht beweist, dass die Änderung angewendet wurde. Lesen Sie nach der Anforderung `GET /users/{id}/managedOffices`, und lesen Sie dann `GET /users/{id}`, wenn die Managerrolle für Ihren Workflow wichtig ist.

Bestätigen Sie in einem Massenlauf jeden Schreibvorgang mit `GET /users/{id}/managedOffices` und lesen Sie `GET /users/{id}` nur, wenn Sie die Managerrolle überprüfen müssen. Weniger Aufrufe verringern die Wahrscheinlichkeit einer HTTP 429-Antwort.

Überprüfen Sie nach einem Timeout oder einer unerwarteten Antwort die aktuelle Beziehung, bevor Sie einen Schreibvorgang wiederholen. Wiederholende POST nach der Zuweisung können `User already manages the office` zurückgeben. Das wiederholte DELETE nach dem Entfernen kann `User does not manage the office` zurückgeben. Auch ist es kein Grund, es auf unbestimmte Zeit zu versuchen.

## Ressourcenfelder und Identifizierungen

In den Beispielen werden Platzhalter-IDs, Namen und E-Mail-Adressen verwendet. Ersetzen Sie sie durch die für Ihr Konto zurückgegebenen Werte. Abgekürzte Antwortbeispiele zeigen die Struktur, nicht jedes Feld oder ein garantiertes Live-Ergebnis.

### Verwaltetes Büro

| JSON-Taste | Typ | Bedeutung |
| --- | --- | --- |
| `data[index].id` | Zeichenfolge | Vollständige Büro-ID, z. B. `managedOffice:41001` |
| `data[index].type` | Zeichenfolge | `managedOffice` |
| `data[index].attributes.name` | Zeichenfolge | Der Name des Büros/Geschäfts |

Eine Ressource für verwaltete Büros hat keine veröffentlichten Beziehungen. Sein Name ist keine Eingabe für die Zuweisungsvorgänge.

### Benutzerfelder, die vom Membervorgang zurückgegeben werden

Der Membervorgang gibt `user` Ressourcen zurück. Schreibgeschützte Felder, die tatsächlich vorhanden sind, und Handle ausgelassene oder Null-Felder. Ein lesbares Benutzerfeld ist nicht automatisch durch einen Managed Office-Vorgang beschreibbar.

| JSON-Schlüssel unter `data[index]` | Typ | Bedeutung |
| --- | --- | --- |
| `id` | Zeichenfolge | ALM-Benutzer-ID |
| `type` | Zeichenfolge | `user` |
| `attributes.name` | Zeichenfolge | Anzeigename |
| `attributes.email` | Zeichenfolge | E-Mail-Adresse personenbezogene Daten |
| `attributes.userUniqueId` | Zeichenfolge | Kundendefinierte Identifizierung des Benutzers; nicht der Pfad der Benutzer-ID |
| `attributes.binUserId` | Zeichenfolge | Binäre Identifizierung des Benutzers; kein Ersatz für die Pfad-ID |
| `attributes.userType` | Zeichenfolge | Interne oder externe Benutzerklassifizierung |
| `attributes.state` | Zeichenfolge | Aktueller Benutzerstatus nicht von der Mitgliedschaft im Amt ableiten |
| `attributes.profile` | Zeichenfolge | Stellenprofil oder Bezeichnung; keine ID für externes Profil |
| `attributes.roles` | Zeichenfolgen-Array | Kontorollen des Benutzers |
| `attributes.fields` | Objekt | Namen und Werte von aktiven Feldern -Werte können Zeichenfolgen oder Arrays sein. |
| `attributes.metadata` | Objekt | Zusätzliche Benutzermetadaten |
| `attributes.bio` | Zeichenfolge | Benutzerbiografie |
| `attributes.avatarUrl` | Zeichenfolge | Avatar-Speicherort |
| `attributes.uiLocale` | Zeichenfolge | Bevorzugtes Gebietsschema der Benutzeroberfläche |
| `attributes.contentLocale` | Zeichenfolge | Bevorzugtes Inhaltsgebietsschema |
| `attributes.timeZoneCode` | Zeichenfolge | Registrierter Zeitzonencode |
| `attributes.lastLoginDate` | Zeichenfolge | Datum der letzten Anmeldung, wenn zurückgegeben |
| `attributes.enrollOnClick` | Boolesche Wert | Benutzerstart-/Registrierungsvoreinstellung |
| `attributes.preferredResolution` | Zeichenfolge | Voreinstellung für die Benutzerauflösung |
| `attributes.gamificationEnabled` | Boolesche Wert | Einstellung für Gamification für Benutzer |
| `attributes.pointsEarned` | Ganzzahl | Sammelpunkte bei Rückgabe |
| `attributes.pointsRedeemed` | Ganzzahl | Eingelöste Punkte bei Rückgabe |
| `relationships.account.data` | Ressourcen-Identifizierung | Kontoverknüpfung mit `type=account` und einer ID |
| `relationships.manager.data` | Ressourcen-Identifizierung | Direktverwaltungsverknüpfung mit `type=user` und einer ID |

`attributes.fields` sind normale Felddaten, keine Beziehung zum Erweitern. In den Verknüpfungen &quot;Konto&quot; und &quot;Direkt-Manager&quot; werden keine Zuweisungen für die Büroverwaltung aufgeführt.

### Abrufen der einzelnen IDs

| ID oder Wert | Entdecken Sie es von | Einsatzgebiete |
| --- | --- | --- |
| ID des verwalteten Büros | `GET /managedOffices` oder `GET /users/{id}/managedOffices`, um `data[index].id` | Pfad für Office-Benutzer, Filter für Office-Liste `ids`, Zuweisungs-/Entfernungstext |
| Benutzer-ID des Ziel-Managers | `GET /users`, bei `data[index].id`; mit `GET /users/{id}` bestätigen | Von Benutzern verwaltete Pfade für GET, POST und DELETE |
| Benutzer-ID des Office-Mitglieds | `GET /managedOffices/{id}/users`, um `data[index].id` | Autorisierte Unterstützung von `GET /users/{id}` |
| Benutzer-ID des Direkt-Managers | `relationships.manager.data.id` in einer Antwort eines autorisierten Benutzers | Unterstützt das Lesen von Benutzerdetails, abhängig von den Berechtigungen |
| Benutzer-ID des aktuellen Anrufers | `GET /user`, um `data.id` | Rufnummer des Anrufers es ist nicht automatisch das beabsichtigte Zuweisungsziel |
| Konto-ID | `GET /account`, um `data.id` oder Benutzer `relationships.account.data.id` | Kontobestätigung Diese sechs Vorgänge berücksichtigen keinen Konto-ID-Parameter. |
| Name des Speicherfelds | Konfiguration des Administrators **Benutzer > Aktive Felder** | `storeAttributeName` Abfrageparameter, kein ID-Parameter |

Wenn `GET /users`, `GET /users/{id}`, `GET /user` und `GET /account` unterstützt werden, wird hier `admin:read` in den administrativen Arbeitsabläufen verwendet. Die separat dokumentierten Teilnehmerlesevorgänge verwenden `learner:read` und behalten ihre eigenen Sichtbarkeitsregeln bei.

Kurs, Lernpfad, Zertifizierung, Modul, Registrierung und externe Profil-IDs sind keine Eingaben in diese Managed Office-Familie. Ersetzen Sie sie nicht durch eine Büro- oder Benutzer-ID.

## Einschließen und zugehörige Informationen

### Unterstützung nach Operation und Rolle

Kein verwalteter Office-Vorgang veröffentlicht `include`. Fügen Sie kein Include hinzu, das nur auf einem in der Referenz angezeigten Modell basiert. Das Fehlen eines veröffentlichten Parameters bedeutet nicht, dass jeder nicht deklarierte Wert die gleiche Ablehnung erzeugt.

| Vorgang | Include-Unterstützung für Teilnehmer | Support für Admin Include | Unterstützter nächster Schritt |
| --- | --- | --- | --- |
| `GET /managedOffices` | Vorgang nicht verfügbar | Nicht veröffentlicht | Lesen Sie die zurückgegebenen Office-Attribute. Verwenden des Endpunkts &quot;office-user&quot; für Mitglieder. |
| `POST /managedOffices/configuration` | Vorgang nicht verfügbar | nicht veröffentlicht; leere Antwort | Überprüfen Sie das Feld in der Admin-Benutzeroberfläche und lesen Sie dann die Office-Liste. |
| `GET /managedOffices/{id}/users` | Vorgang nicht verfügbar | Nicht veröffentlicht | Lesen Sie die Details eines ausgewählten Benutzers über die unterstützende Benutzer-API. |
| `GET /users/{id}/managedOffices` | Vorgang nicht verfügbar | Nicht veröffentlicht | Lesen Sie Office-Attribute oder rufen Sie die Benutzer eines Büros separat ab. |
| `POST /users/{id}/managedOffices` | Vorgang nicht verfügbar | nicht veröffentlicht; leere Antwort | Lesen Sie die verwalteten Büros und Benutzerrollen des Benutzers zurück. |
| `DELETE /users/{id}/managedOffices` | Vorgang nicht verfügbar | nicht veröffentlicht; leere Antwort | Lesen Sie die verwalteten Büros und Benutzerrollen des Benutzers zurück. |

Für diese sechs Vorgänge wird keine Einstellung der Include-Tiefe oder polymorphe Bürobeziehung zum Dokument unterstützt. Erfinden Sie `include=users`, `include=managedOffices` oder eine generische `model`-Beziehung nicht.

### Mit einem klaren Familienanruf beginnen

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Lesen Sie `data[index].id`, `data[index].type` und `data[index].attributes.name`. Diese Ressource hat keine Manager-, Benutzer- oder Lernobjektbeziehung. Um Benutzer abzurufen, senden Sie ein separates `GET /managedOffices/managedOffice:41001/users`-Objekt unter Verwendung der von Ihnen entdeckten Office-ID.

### Anreicherung eines Benutzers über einen unterstützenden Endpunkt

`GET /users/{id}` ist ein unterstützender Benutzer-API-Vorgang, keiner der sechs verwalteten Office-Vorgänge. `include` wird sowohl für Teilnehmer- als auch für Administratorlesevorgänge veröffentlicht. In der folgenden exemplarischen Vorgehensweise wird der autorisierte `admin:read`-Zugriff verwendet. Der Teilnehmerzugriff unterliegt weiterhin den Sichtbarkeitsregeln der Benutzer-API und autorisiert keinen Aufruf von Managed Office.

Ermitteln Sie zunächst eine Benutzer-ID über `GET /users` oder die Antwort der Office-Mitglieder. Lesen Sie die Details dieses Benutzers, ohne Folgendes einzuschließen:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

In der Verknüpfung werden verwandte Ressourcen identifiziert. es ist nicht ihr voller Inhalt. Beginnen Sie mit einer veröffentlichten Beziehung:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

Entspricht `data.relationships.manager.data` dem Eintrag in `included` mit `type=user` und `id=48001`. Lesen Sie die `attributes.name`-Datei des übereinstimmenden Objekts. nicht den ersten eingeschlossenen Eintrag nach Position verwenden.

Um eine gleichrangige Beziehung anzufordern, fügen Sie &quot;`account`&quot; hinzu. Fügen Sie `manager.manager` hinzu, um mit der Managerbeziehung fortzufahren:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

Eine gekürzte Antwort auf die verschachtelte Anforderung kann wie folgt aussehen, wenn die Beziehungen verfügbar sind:

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

Die beiden vollständigen Managerobjekte verbleiben im flachen Array der obersten Ebene `included`. Der Kontoeintrag wird hier auf seine Identität gekürzt. Die ID des zweiten Managers stammt von `relationships.manager.data.id` des ersten übereinstimmenden Managers, nicht von einer ID des verwalteten Büros.

### Exakte Schlüssel und Beziehungstypen lesen

| Frage | JSON-Schlüssel oder -Regel |
| --- | --- |
| Wo ist ein primärer Listeneintrag? | `data[index]` |
| Wo befindet sich ein primärer Benutzerdetaildatensatz? | `data` |
| Wo sind die üblichen Werte? | `attributes` für die ausgewählte Ressource |
| Wo ist die Beziehungsverknüpfung? | `relationships.<name>.data` |
| Wo sind die erweiterten Ressourcen? | `included[index]` auf oberster Ebene |
| Wie behebe ich eine Verknüpfung? | Entspricht `type` und `id`, nie nur der ID oder der Arrayposition. |
| Was bedeutet ein Punkt in include? | Folgen Sie der nächsten Beziehung, z. B. `manager.manager`. |
| Was bedeutet ein Komma? | Fordern Sie einen anderen Pfad an, z. B. `manager,account`. |
| Sind diese Beziehungen polymorph? | Anzahl Der Benutzer &quot;`manager`&quot; verweist auf &quot;`user`&quot; und &quot;`account`&quot; auf &quot;`account`&quot;. Fügen Sie kein generisches `model`-Shape ein. |

Verwenden Sie Beziehungsnamen, nicht Antwortcontainerschlüssel oder -attribute. `data.relationships.manager`, `included.manager` und `manager.attributes.name` sind keine Einschlusspfade.

Eine ausgelassene Beziehung ist keine universelle Anweisung, dass kein zugehöriger Datensatz vorhanden ist. Eine aktuelle Verknüpfung ohne ein entsprechendes eingeschlossenes Objekt ist ungelöst. nicht ihre Attribute fabrizieren. Respektieren Sie null, ausgelassene oder eingeschränkte Daten. Die unterstützte Benutzer-API-Erweiterung gewährt keine Berechtigung zum Offenlegen der Manager-Kette einer Person oder zum Umwandeln dieser Familie in eine Teilnehmer-API.

## Endpunkt 1

**GET /managedOffices**

### Zweck und Zugriff

`GET /managedOffices` listet verwaltete Büros für das konfigurierte Speicherfeld des Kontos auf. Verwenden Sie sie, um Office IDs zu erkennen, bevor Sie Office-Benutzer lesen oder Manager zuweisen.

| Element | Anforderung oder Verhalten |
| --- | --- |
| Teilnehmerverfügbarkeit | Nicht unterstützt |
| Verfügbarkeit für Administratoren | Unterstützt mit `admin:read` |
| Rate | Es wird keine vorgangsspezifische numerische Admin-Rate angegeben. Ehre hat Drosselung und `Retry-After` beobachtet. |
| Anforderungstext | Keine Körperschaft |
| Erfolgreich | 200 mit einem `data`-Array von `managedOffice` Ressourcen |
| Einschließen | nicht veröffentlicht; keine Beziehungen zu verwalteten Niederlassungen |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Zulässige Werte und Verwendung |
| --- | --- | --- | --- | --- |
| `page[offset]` | Abfrage | Nein | 0 | Nicht negative Ganzzahl für ungefilterte Seiten |
| `page[limit]` | Abfrage | Nein | 10 | 1 bis 100 ohne `include` verwenden; Vermeiden Sie Null. |
| `sort` | Abfrage | Nein | `id` | `id` oder `-id`; keine numerische ID-Reihenfolge annehmen. |
| `ids` | Abfrage | Nein | Nicht festgelegt | Höchstens 10 durch Kommas getrennte Büro-IDs aus einer vorherigen Antwort auf eine Büroliste |

`include` und `page[cursor]` sind keine veröffentlichten Parameter. Verwenden Sie separate Anforderungen für zugehörige Benutzerinformationen.

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

`data[index].id` wird genau wie zurückgegeben gespeichert. Leitet keine ID von `attributes.name` ab.

Eine kleine Suche mit bereits erkannten IDs:

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

Lassen Sie die Parameter für Seitenumbrüche bei dieser Suche ungesetzt. Gut geformte IDs, die nicht mit den verfügbaren Büros übereinstimmen, können im Ergebnis weggelassen werden. Eine leere 200-Liste ist keine Prüfung auf Existenz im 404-Format.

### Seitenumbruch, Sortierung und Einschränkungen

Beginnen Sie mit Versatz 0. Befolgen Sie bei einer ungefilterten Liste bei der Rückgabe eine auf einem Offset basierende `links.next`. andernfalls um die angeforderte Seitengröße vorrücken, wenn die Antwort eine andere Seite aufruft. Verwenden Sie einen Abschlusswächter und überprüfen Sie, ob sich die Liste während des Scans wiederholt.

`sort=id` während eines Scans beibehalten. Die Sortierung erfolgt nach ID, nicht nach Büroname, Empfehlung oder Geschäftsablauf. Hängen Sie nicht von der identischen numerischen Reihenfolge bei Office-Lesevorgängen ab. Nachschlagemöglichkeiten mit expliziter ID sind keine Fortsetzungssequenz.

Eine leere Liste kann bedeuten, dass keine Büros mit dem Filter übereinstimmen oder keine Speicherkonfiguration verfügbar ist. Lassen Sie den Administrator **Benutzer > Aktive Felder**, genehmigte Speicherwerte und den konfigurierten Speicherfeld-Workflow überprüfen. Schließen Sie nicht ab, dass alle Bürodaten gelöscht wurden.

### Fehler

| Fehlschlag | HTTP-Status | Fehlerbehebung |
| --- | --- | --- |
| Falsch formatierter Office-ID-Filter | 400 | [Ungültige Büro-IDs](#invalid-office-ids) |
| Mehr als 10 angegebene IDs | 400 | [Zu viele IDs](#too-many-ids) |
| Ungültige oder übergroße Seitenwerte | 400 | [Seitenwerte](#page-values) |
| Nicht unterstützter Sortierwert | 400 | [Sortieren und Feldauswahl](#sort-and-field-selection) |
| Falscher Autorisierungskontext | 401 | [Autorisierung](#authorization) |

## Endpunkt 2

**POST /managedOffices/configuration**

### Zweck und Zugriff

`POST /managedOffices/configuration` konfiguriert das aktive Feld des Kontos für die Verwaltung von Büros/Geschäften. Hierbei handelt es sich um eine Kontoeinrichtung, nicht um die Einrichtung eines Büros oder die Zuweisung eines Managers.

| Element | Anforderung oder Verhalten |
| --- | --- |
| Teilnehmerverfügbarkeit | Nicht unterstützt |
| Verfügbarkeit für Administratoren | Unterstützt mit `admin:write` |
| Rate | Es wird keine vorgangsspezifische numerische Admin-Rate angegeben. Ehre hat Drosselung und `Retry-After` beobachtet. |
| Anforderungstext | **Kein Text**; nur Abfrageparameter |
| Erfolgreich | 204 ohne Kontaktstelle |
| Seitenumbruch und Sortierung | Nicht zutreffend |
| Einschließen | nicht veröffentlicht; Keine Ressourcenantwort zum Erweitern |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Zulässige Werte und Verwendung |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | Abfrage | Ja | Ohne | Nicht leerer Name des aktiven Felds, der mit dem Administrator vereinbart wurde |
| `isMultiValued` | Abfrage | Nein; ausdrücklich angeben | `true` | `true` für mehrere Speicherwerte oder `false` für einen einzelnen Wert |

Die erforderlichen Referenzzeichen &quot;`isMultiValued`&quot; und die Liste &quot;200 erfolgreich&quot;. Verwenden Sie den expliziten Abfragewert und die hier gezeigte 204-Behandlung mit leerem Körper.

### Zu ersetzende Berechtigungen, Voraussetzungen und Werte

- Verwenden Sie ein Admin-Kontext-Token mit `admin:write`.
- Bitten Sie den Administrator, **Benutzer > Aktive Felder**, den gewünschten Feldnamen und den Wertemodus zu überprüfen.
- Ersetzen Sie `Store` im Beispiel durch den gewünschten Feldnamen. Es handelt sich um einen Dummy-Feldnamen, keine Büro-ID.
- Wenn das Feld vorhanden ist, passen Sie seinen Ein- oder Mehrwertemodus an. Wenn ein Speicherfeld bereits konfiguriert ist, versuchen Sie nicht, es durch einen anderen Feldnamen zu ersetzen.
- Überprüfen Sie die Kontenkapazität für zusätzliche mehrwertige Felder, bevor Sie eines erstellen. Sorgen Sie für eine koordinierte Verwendung der maßgeblichen Feldwerte und des Importeigentums.

### Methode und Pfad

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**Anforderungstext: Kein Text.** Senden Sie kein leeres JSON-Objekt, oder verschieben Sie diese Werte in `attributes`. Codieren Sie den Abfragewert, wenn der Feldname Leerzeichen oder andere reservierte Zeichen enthält.

Für ein vereinbartes Feld mit einem Einzelwert:

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### Antwort

```http
HTTP/1.1 204 No Content
```

Es wurde keine Office-ID, Feldressource oder `data`-Objekt zum Analysieren zurückgegeben. Wenn Sie dasselbe konfigurierte Feld und denselben kompatiblen Wertmodus wiederverwenden, wird keine Konfiguration für einen zweiten Speicher erstellt.

### Ergebnis bestätigen

1. Lassen Sie den Administrator das Feld unter **Benutzer > Aktive Felder** überprüfen, einschließlich seines Namens, der Einstellung **Gruppierbar** und der Einstellung **Mehrwertig**.
2. Bestätigen Sie die genehmigten Speicherwerte und die mit ihnen verknüpften Benutzer über die Eigentümer-Benutzeroberfläche oder den Import-Arbeitsablauf.
3. Senden Sie `GET /managedOffices`, und behalten Sie die tatsächlich zurückgegebenen Office-IDs bei.
4. Wenn die Büroliste leer ist, überprüfen Sie, ob die Store-Werte und die Büromitgliedschaft festgelegt wurden. Die Feldkonfiguration allein ist kein Beweis dafür, dass benannte Büros vorhanden sind.

### Fehler und Vorbehalte

| Fehlschlag | HTTP-Status | Fehlerbehebung |
| --- | --- | --- |
| `storeAttributeName` Abfrageparameter fehlt. | 400 | [Fehlende Parameter](#missing-parameters) |
| Inkompatibler Feldname oder Wertmodus, Feldkapazität oder anderer Konfigurationsfehler | 400 | [Konfigurationsfehler](#configuration-failure) |
| Falsch formatierter Abfragewert oder Anforderungsformat | 400 | [Anforderungsformat](#request-format) |
| Falscher Autorisierungskontext | 401 | [Autorisierung](#authorization) |

Konfigurationsfehler können als &quot;`Error`&quot; mit &quot;`Unable to create store configuration`&quot; gemeldet werden. Erwarten Sie keine eindeutige öffentliche Fehlermeldung für jedes inkompatible Feld oder jede nicht kompatible Kontoeinstellung. Ein Autor kann ein Speicherfeld- oder OAuth-Berechtigungsproblem nicht beheben.

## Endpunkt 3

**GET /managedOffices/{id}/users**

### Zweck und Zugriff

`GET /managedOffices/{id}/users` listet Benutzer auf, die einem verwalteten Büro zugeordnet sind. Verwenden Sie die von einem Vorgang auf der Office-Liste zurückgegebene Office-ID, nicht einen Office-Namen oder eine Benutzer-ID.

| Element | Anforderung oder Verhalten |
| --- | --- |
| Teilnehmerverfügbarkeit | Nicht unterstützt |
| Verfügbarkeit für Administratoren | Unterstützt mit `admin:read` |
| Rate | Es wird keine vorgangsspezifische numerische Admin-Rate angegeben. Ehre hat Drosselung und `Retry-After` beobachtet. |
| Anforderungstext | Keine Körperschaft |
| Erfolgreich | 200 mit einem `data`-Array von `user` Ressourcen |
| Paginierung | Es wird kein Sortierparameter veröffentlicht. Nehmen Sie keine stabile Memberreihenfolge an. |
| Einschließen | nicht veröffentlicht; Einzelne Benutzer über die unterstützende Benutzer-API anreichern. |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Zulässige Werte und Verwendung |
| --- | --- | --- | --- | --- |
| `id` | Pfad | Ja | Ohne | Vollständige ID des verwalteten Büros von `GET /managedOffices` oder `GET /users/{id}/managedOffices` |
| `page[offset]` | Abfrage | Nein | 0 | Nicht-negative Ganzzahl |
| `page[limit]` | Abfrage | Nein | 10 | 1 bis 100 ohne `include` verwenden; Vermeiden Sie Null. |

Für diesen Vorgang werden kein `ids`, Benutzerstatusfilter, `sort`, `include` oder `page[cursor]` Parameter veröffentlicht. Kopieren Sie diese Parameter nicht aus `GET /users` oder einer Office-Liste.

### Anfrage und gekürzte Antwort

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

Die primäre ID ist die Benutzer-ID des Mitglieds. Das Feld &quot;`Store`&quot; ist anschaulich. den tatsächlichen Feldnamen des Kontos verwenden. Das Benutzerbeispiel ist abgekürzt und verspricht nicht, dass jede Antwort alle diese Felder enthält.

### Seitenumbruch und zugehörige Lesevorgänge

1. Beginnen Sie mit `page[offset]=0` und einer festen positiven Seitengröße, z. B. 10.
2. Lesen Sie die zurückgegebenen Benutzer und deren aktuellen Status. Dieser Vorgang veröffentlicht keinen Statusauswahlfilter.
3. Wenn Sie eine andere Seite benötigen, ändern Sie den Abstand in die gewünschte Seitengröße, z. B. 0, 10, 20. Warten Sie nicht auf eine erste Seite `links.next`, die möglicherweise nicht vorhanden ist.
4. Vergleichen Sie Benutzer-IDs, um Duplikate zu entfernen und nicht fortschreitende Ergebnisse zu erkennen. Überprüfen Sie einen Scan erneut, wenn sich die Büromitgliedschaft während des Paging ändert.
5. Wenn ein Lesevorgang nur teilweise oder inkonsistent ist, überprüfen Sie alle Antwortmetadaten und bestätigen Sie die relevanten Benutzer über `GET /users/{id}`. Behandeln Sie einen unterbrochenen Scan nicht als abgeschlossenen Export.

Um weitere Informationen zu einem ausgewählten Benutzer zu erhalten, senden Sie zunächst die unterstützenden `GET /users/{id}`-Elemente ohne Include. Fügen Sie nur die veröffentlichten Beziehungen dieses Endpunkts hinzu, wie in [Einschließen und zugehörige Informationen](#include-and-related-information) gezeigt.

### Fehler und Vorbehalte

| Fehlschlag | HTTP-Status | Fehlerbehebung |
| --- | --- | --- |
| Ungültige Büro-ID | 400 | [Ungültige Büro-IDs](#invalid-office-ids) |
| Office fehlt oder ist in den konfigurierten Niederlassungen des Kontos nicht verfügbar | 400 | [Office nicht verfügbar](#office-not-available) |
| Ungültige oder übergroße Seitenwerte | 400 | [Seitenwerte](#page-values) |
| Falscher Autorisierungskontext | 401 | [Autorisierung](#authorization) |

Eine Aufgabe als Büroleiter und eine Mitgliedschaft im Büro sind nicht das Gleiche. Diese Liste identifiziert nicht jeden Benutzer, der das Büro verwaltet, und das Abrufen eines Mitglieds autorisiert nicht die Zuweisung dieses Mitglieds als Manager. Verwenden Sie die Zuweisungsvoraussetzungen separat.

## Endpunkt 4

**GET /users/{id}/managedOffices**

### Zweck und Zugriff

`GET /users/{id}/managedOffices` listet Büroverwaltungszuweisungen für einen explizit ausgewählten Benutzer auf. Es ist nicht die Liste der Büros, zu denen der Benutzer als Mitglied gehört.

| Element | Anforderung oder Verhalten |
| --- | --- |
| Teilnehmerverfügbarkeit | Nicht unterstützt, einschließlich Selbstanforderungen |
| Verfügbarkeit für Administratoren | Unterstützt mit `admin:read` |
| Rate | Es wird keine vorgangsspezifische numerische Admin-Rate angegeben. Ehre hat Drosselung und `Retry-After` beobachtet. |
| Anforderungstext | Keine Körperschaft |
| Erfolgreich | 200 mit einem `data`-Array von `managedOffice` Ressourcen |
| Einschließen | nicht veröffentlicht; keine Beziehungen zu verwalteten Niederlassungen |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Zulässige Werte und Verwendung |
| --- | --- | --- | --- | --- |
| `id` | Pfad | Ja | Ohne | Numerische ALM-Benutzer-ID von `GET /users`; Bestätigung über `GET /users/{id}` |
| `page[offset]` | Abfrage | Nein | 0 | Nicht negative Ganzzahl für ungefilterte Seiten |
| `page[limit]` | Abfrage | Nein | 10 | 1 bis 100 ohne `include` verwenden; Vermeiden Sie Null. |
| `sort` | Abfrage | Nein | `id` | `id` oder `-id`; `id` für einen Scan verwenden. |
| `ids` | Abfrage | Nein | Nicht festgelegt | Maximal 10 Office IDs aus einer Office-Liste, keine Benutzer-IDs |

### Anfrage und Antwort

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

So überprüfen Sie eine kleine Anzahl bekannter Büros nach einem Wechsel:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

Eine vollständige Bestätigung der verbleibenden Aufgaben finden Sie auch in der ungefilterten Büroliste. `ids` darf nicht mit Seitenparametern kombiniert werden.

### Seitenumbruch, Sortierung und Identitätsprüfungen

Für einen ungefilterten Scan behalten Sie `sort=id` und die gleiche Seitengröße bei. Folgen Sie einem auf einem Offset basierenden nächsten Link, der zurückgegeben wird, und schützen Sie sich vor wiederholten Seiten. Verwenden Sie `sort=-id` nicht mit mehreren Seiten als zuverlässige globale absteigende Sequenz. die zurückgegebene Seitenreihenfolge ist keine Garantie für die Gesamtscannreihenfolge.

Diese Liste ist keine Prüfung der Benutzerexistenz oder des Benutzerstatus. Eine numerische ID ohne Zuweisungen kann 200 und ein leeres Array zurückgeben. Bestätigen Sie das Ziel unabhängig durch `GET /users/{id}`, und bitten Sie den Administrator, vor dem Schreiben **Benutzer > Intern** zu überprüfen. Schließen Sie nicht davon ab, dass eine zurückgegebene Aufgabe einen gelöschten oder anderweitig ungeeigneten Benutzer für eine neue Aufgabe berechtigt.

Die Liste der Kontobüros ist die Quelle für derzeit konfigurierte Büros. Bestätigen Sie dort ein Büro, bevor Sie es zuweisen oder entfernen. Die Zuweisungsliste eines Benutzers allein ist kein Ersatz für diese Prüfung.

### Fehler

| Fehlschlag | HTTP-Status | Fehlerbehebung |
| --- | --- | --- |
| Benutzer-ID für nicht numerischen Pfad | 400 | [Ungültige Benutzer-ID](#invalid-user-ids) |
| Falsch formatierter Office-ID-Filter | 400 | [Ungültige Büro-IDs](#invalid-office-ids) |
| Mehr als 10 angegebene IDs | 400 | [Zu viele IDs](#too-many-ids) |
| Ungültige Seite oder ungültiger Sortierwert | 400 | [Seitenwerte](#page-values) und [Sortieren und Feldauswahl](#sort-and-field-selection) |
| Falscher Autorisierungskontext | 401 | [Autorisierung](#authorization) |

## Endpunkt 5

**POST /users/{id}/managedOffices**

### Zweck und Zugriff

`POST /users/{id}/managedOffices` fügt den Büroverwaltungszuweisungen des angegebenen Benutzers ein vorhandenes Büro hinzu. Die Managerrolle wird einem berechtigten internen Benutzer zugewiesen, der noch nicht über die Rolle verfügt.

| Element | Anforderung oder Verhalten |
| --- | --- |
| Teilnehmerverfügbarkeit | Nicht unterstützt |
| Verfügbarkeit für Administratoren | Unterstützt mit `admin:write` |
| Rate | Es wird keine vorgangsspezifische numerische Admin-Rate angegeben. Ehre hat Drosselung und `Retry-After` beobachtet. |
| Anforderungstext | Erforderlich; Flache JSON, nicht in `data` eingeschlossen |
| Erfolgsantwort | 201 ohne Einrichtung; die resultierende Zuordnung separat zu bestätigen. |
| Seitenumbruch, Sortierung und Einschließen | Nicht zutreffend; keine veröffentlichten Abfragesteuerelemente für diese Funktionen |

### Parameter und Textfelder

| Name | Standort | Erforderlich | Wert und Quelle |
| --- | --- | --- | --- |
| `id` im Pfad | Pfad | Ja | Numerische ALM-ID des Zielbenutzers von `GET /users` |
| `id` im Textkörper | JSON, oberste Ebene | Ja | Vorhandene Office ID von `GET /managedOffices` |
| `type` | JSON, oberste Ebene | Empfohlen wie gezeigt | Verwenden Sie &quot;`managedOffice`&quot;, wie in der API-Referenz gezeigt. |

Die beiden IDs identifizieren unterschiedliche Ressourcen. Der Pfad wählt einen Benutzer aus. wählt das Gremium ein Büro aus. Es sind keine Punktzahlen, Datumsangaben, Benutzerprofilfelder oder Office-Attribute erforderlich. Durch das Angeben eines Namens wird das Büro nicht umbenannt oder erstellt.

### Berechtigungen und Voraussetzungen

1. Verwenden Sie ein Admin-Kontext-Token mit `admin:write`. Verwenden Sie `admin:read` für die unterstützenden Bestätigungslesevorgänge.
2. Entdecken und bestätigen Sie den Zielbenutzer über `GET /users` und `GET /users/{id}`. Bitten Sie den Administrator, zu überprüfen, ob der Benutzer zum selben Konto gehört, intern ist und nicht gelöscht wird.
3. Entdecken Sie das Büro über `GET /managedOffices`. Das Büro muss aktiv und unter dem konfigurierten Store-Feld des Kontos verfügbar sein.
4. Lesen Sie `GET /users/{id}/managedOffices`, und bestätigen Sie, dass der Benutzer das Büro noch nicht verwaltet.
5. Stimmen Sie den Effekt &quot;Manager-Rolle&quot; mit dem Administrator zu. Der Status eines bestehenden Managers ist keine Voraussetzung. diese Aufgabe sie gewähren kann.

### Methode und Pfad

Ersetzen Sie `48213` durch die oben erkannte echte Benutzer-ID.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Einfügefähiges JSON-Gehäuse

Ersetzen Sie `managedOffice:41001` durch eine vorhandene Office-ID, die für dasselbe Konto zurückgegeben wurde. Diese Dummy-IDs versprechen keine erfolgreiche Anfrage.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Antwort und Bestätigung

```http
HTTP/1.1 201 Created
```

Es wurde kein verwaltetes Büroobjekt oder keine Vorgangskennung zurückgegeben. Analysieren Sie keinen JSON-Körper aus dieser Antwort, oder behandeln Sie ihn allein als Bestätigung, dass die Beziehung fortbesteht.

1. Lesen Sie `GET /users/48213/managedOffices?ids=managedOffice:41001` mithilfe der tatsächlichen IDs und des `admin:read`-Zugriffs.
2. Bestätigen Sie, dass das gewünschte Büro in `data` angezeigt wird. Falls es nicht erschienen ist, verwenden Sie einen begrenzten Follow-up-Lesevorgang; die POST nicht sofort wiederholen.
3. Lesen Sie `GET /users/48213`, und überprüfen Sie `data.attributes.roles`, ob die Managerrolle Teil des beabsichtigten Ergebnisses ist. Der Administrator kann auch die Rollen des Benutzers unter **Benutzer > Intern** überprüfen.
4. Wenn die Zuweisung immer noch nicht angezeigt wird, bestätigen Sie die Verfügbarkeit des Kontos, des Büros, die Zielberechtigung und ob eine andere Integration die Daten geändert hat. Eskalieren Sie eine dauerhafte Diskrepanz mit geschwärzten Anfrage- und Antwortdetails.

### Fehler

| Fehlschlag | HTTP-Status | Fehlerbehebung |
| --- | --- | --- |
| Fehlender, unlesbarer oder umschlossener Text | 400 | [Zuweisungstext](#assignment-body) |
| Ungültiges Office-ID-Format | 400 | [Ungültige Büro-IDs](#invalid-office-ids) |
| Büro nicht für das Konto verfügbar | 400 | [Office nicht verfügbar](#office-not-available) |
| Ungültiger Zielbenutzer oder fehlende Benutzerberechtigung | 400 | [Benutzerberechtigung](#user-eligibility) |
| Benutzer verwaltet bereits das Büro | 400 | [Zuordnung bereits vorhanden](#assignment-already-exists) |
| Falscher Autorisierungskontext | 401 | [Autorisierung](#authorization) |

Eine Anforderung kann zurückgegeben werden, bevor die spätere Verarbeitung abgeschlossen ist. Der Bestätigungslesevorgang ist Teil des Workflows, auch nach Zeitüberschreitungen. Dies ist kein Massenvorgang oder kein direktes Manager-Profilupdate.

## Endpunkt 6

**DELETE /users/{id}/managedOffices**

### Zweck und Zugriff

`DELETE /users/{id}/managedOffices` entfernt eine Büroverwaltungszuweisung vom angegebenen Benutzer. Das Amt selbst und seine Mitglieder werden beibehalten.

| Element | Anforderung oder Verhalten |
| --- | --- |
| Teilnehmerverfügbarkeit | Nicht unterstützt |
| Verfügbarkeit für Administratoren | Unterstützt mit `admin:write` |
| Rate | Es wird keine vorgangsspezifische numerische Admin-Rate angegeben. Ehre hat Drosselung und `Retry-After` beobachtet. |
| Anforderungstext | Erforderlich; Flache JSON, nicht in `data` eingeschlossen |
| Erfolgsantwort | 204 ohne Einrichtung; die resultierende Zuordnung separat zu bestätigen. |
| Seitenumbruch, Sortierung und Einschließen | Nicht zutreffend; keine veröffentlichten Abfragesteuerelemente für diese Funktionen |

### Parameter und Textfelder

| Name | Standort | Erforderlich | Wert und Quelle |
| --- | --- | --- | --- |
| `id` im Pfad | Pfad | Ja | Numerische ALM-ID des Zielbenutzers von `GET /users` |
| `id` im Textkörper | JSON, oberste Ebene | Ja | Office-ID von `GET /managedOffices` und die Zuweisungsliste des Benutzers |
| `type` | JSON, oberste Ebene | Empfohlen wie gezeigt | Verwenden Sie &quot;`managedOffice`&quot;, wie in der API-Referenz gezeigt. |

DELETE benötigt diese Körperschaft. Ersetzen Sie sie nicht durch einen Abfrageparameter für ein nicht dokumentiertes Büro, oder gehen Sie davon aus, dass alle Zuweisungen entfernt werden, wenn keine Büro-ID angegeben wird.

### Berechtigungen und Voraussetzungen

1. Verwenden Sie ein Admin-Kontext-Token mit `admin:write`- und `admin:read`-Zugriff für Bestätigungslesevorgänge.
2. Bestätigen Sie den Benutzer über die unterstützende `GET /users/{id}`. Der Benutzer muss intern, nicht gelöscht und sich im selben Konto befinden.
3. Bestätigen Sie das Büro über `GET /managedOffices`, und überprüfen Sie die vorhandene Zuweisung über `GET /users/{id}/managedOffices`.
4. Bitten Sie den Administrator, die Auswirkungen auf die Rolle zu bewerten. Durch Entfernen des endgültigen verwalteten Büros kann die Managerrolle entfernt werden, wenn keine aktiven Berichtsgruppen mehr vorhanden sind.
5. Bestätigen Sie, dass das Entfernen beabsichtigt ist. Sie ist unabhängig vom Löschen eines Büros oder Verschieben der Benutzer.

### Methode und Pfad

Ersetzen Sie die Benutzer-ID des Dummy-Pfads durch die oben erkannte Benutzer-ID.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Einfügefähiges JSON-Gehäuse

Ersetzen Sie die Office ID durch die Office ID, die aus der Liste der Benutzer entfernt werden soll. Das Beispiel verspricht keinen Erfolg mit den Dummy-Werten.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Antwort und Bestätigung

```http
HTTP/1.1 204 No Content
```

Es ist kein JSON-Ressourcentext vorhanden. Eine Antwort auf den leeren Körper ist normal, aber die beabsichtigte Beziehungsänderung muss noch bestätigt werden.

1. Lesen Sie `GET /users/48213/managedOffices?ids=managedOffice:41001` mit den tatsächlichen IDs und bestätigen Sie, dass das Büro nicht mehr angezeigt wird.
2. Lesen Sie die ungefilterte Aufgabenliste, um die verbleibenden Büros zu bestätigen. Wenn das Zielbüro immer noch angezeigt wird, verwenden Sie begrenzte Nachlese, bevor Sie entscheiden, ob das Entfernen fehlgeschlagen ist.
3. Lesen Sie `GET /users/48213`, und überprüfen Sie `data.attributes.roles`. Lassen Sie den Administrator die verbleibenden verwalteten Büros und aktiven Berichtsbeziehungen überprüfen, wenn die Managerrolle erhalten bleibt.
4. Überprüfen Sie nach einem Timeout die Zuweisung, bevor Sie das DELETE wiederholen. Wenn er bereits abwesend ist, versenden Sie den Arbeitsablauf, anstatt die Entfernung wiederholt zu senden.

### Fehler und Vorbehalte

| Fehlschlag | HTTP-Status | Fehlerbehebung |
| --- | --- | --- |
| Fehlende oder unlesbare Body ID oder fehlende Body ID | 400 | [Zuweisungstext](#assignment-body) |
| Ungültige Büro-ID oder Büro nicht verfügbar | 400 | [Ungültige Office-IDs](#invalid-office-ids) und [Office nicht verfügbar](#office-not-available) |
| Ungültiger oder nicht berechtigter Zielbenutzer | 400 | [Benutzerberechtigung](#user-eligibility) |
| Benutzer verwaltet das Büro nicht | 400 | [Aufgabe nicht vorhanden](#assignment-does-not-exist) |
| Falscher Autorisierungskontext | 401 | [Autorisierung](#authorization) |

Durch das Entfernen eines Büros wird die Managerrolle nicht unbedingt entfernt. Die Direct-Manager-Verknüpfung im Profil eines anderen Benutzers wird nicht geändert, und die Office-Mitgliedschaft oder das Feld &quot;Store&quot; werden nicht gelöscht.

## Fehlerbehebung

Lesen Sie den HTTP-Status, bevor Sie den Text interpretieren. Eine Anforderung kann fehlschlagen, bevor der Vorgang seine Geschäftsprüfungen erreicht, und durch die Korrektur einer Eingabe kann das nächste Problem gelegt werden. Gehen Sie nicht davon aus, dass jeder Fehler die gleiche JSON-Form verwendet oder dass alle Validierungsfehler gleichzeitig zurückgegeben werden.

Eine abgekürzte 400-Antwort kann diese Form verwenden:

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

Lesen Sie `title` und `source.info`, wenn vorhanden. Andere Antworten können `source` auslassen oder einen anderen Textkörper verwenden. Der HTTP-Status bleibt die primäre Statusanzeige. Veröffentlichen Sie keine Token, personenbezogenen Daten oder Diagnosedaten aus Fehlerantworten oder Material.

### Fehlerreferenz

| HTTP-Status | Titel | Detail oder Bedingung | Vorgehensweise |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | Der administrative Kontext oder die Autorisierung werden nicht akzeptiert. | [Autorisierung](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [Fehlende Parameter](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | Fehlende oder unlesbare Aufgabenstellung | [Zuweisungstext](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [Zuweisungstext](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [Ungültige Büro-IDs](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [Ungültige Büro-IDs](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Office nicht verfügbar](#office-not-available) |
| 400 | `Invalid User IDs.` | Nicht numerische Benutzer-ID auf der Benutzer-Office-GET | [Ungültige Benutzer-ID](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [Benutzerberechtigung](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [Zuordnung bereits vorhanden](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [Aufgabe nicht vorhanden](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [Zu viele IDs](#too-many-ids) |
| 400 | `Page limit exceeded` | Das anwendbare Seitengrößenlimit, z. B. `100` oder `10` | [Seitenwerte](#page-values) |
| 400 | `Bad request. Check url, params and headers` | Negative Seitenwerte | [Seitenwerte](#page-values) |
| 400 | `Field Type incorrect` | Nicht unterstützter `sort`-Wert; detail kennzeichnet die zulässigen Werte | [Sortieren und Feldauswahl](#sort-and-field-selection) |
| 400 | `Incorrect field key` oder `Incorrect field value` | Ungültige zusätzliche Feldauswahleingabe. | [Sortieren und Feldauswahl](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [Konfigurationsfehler](#configuration-failure) |
| 400 | `Unsupported Media Types` | Nicht unterstützte Medienheader | [Anforderungsformat](#request-format) |
| 400 | `Generic Error. Check your input.` | Ungültige Abfragekonvertierung, Zuweisungs-Benutzer-ID-Konvertierung oder ein anderer Anforderungsfehler | [Anforderungsformat](#request-format) |
| 400 | `Method Not Supported` oder `Invalid Url` | Falsche Methode oder falscher Anforderungspfad | [Anforderungsformat](#request-format) |
| 429 | Haupttext kann von der Ressourcenfehlerform abweichen | Rate Limit erreicht; `Retry-After` überprüfen | [Ratenbegrenzung und vorübergehende Fehler](#rate-limiting-and-transient-failures) |

Der Wortlaut der Meldung und die Groß-/Kleinschreibung können je nach Antwort variieren. Verwenden Sie die Bedingung, den HTTP-Status und die verfügbaren Details zusammen. nicht eine universelle Fehlerumhüllung fest codieren. Für leere 200-Listen ist eine separate Ergebnisüberprüfung erforderlich, die unter [Leere oder unvollständige Ergebnisse](#empty-or-incomplete-results) beschrieben wird.

### Autorisierung

**Eigentümer:** Integrationsadministrator für Anwendungszuschüsse und Tokenausgabe; Anwendungsentwickler für Anforderungsheader. Ein Autor kann keinen administrativen API-Zugriff gewähren.

1. Bestätigen Sie den richtigen regionalen Host und das Vorhandensein der Autorisierungsheader. Fügen Sie kein Token in Protokolle, freigegebene Anforderungs-URLs oder Screenshots ein.
2. Lassen Sie den Integrationsadministrator die Anwendung unter **Anwendungen**, die administrativen Lese-/Schreibberechtigungen und die effektive Rolle des Tokens überprüfen. Die Rollenauswahl des Verweises ändert das Token nicht.
3. Vergewissern Sie sich, dass das Token zum vorgesehenen Konto gehört und nicht abgelaufen ist oder widerrufen wurde. Bei Bedarf können Sie über den genehmigten OAuth-Workflow ein gültiges Token abrufen.
4. Wiederholen Sie die richtig autorisierte Anforderung. Ersetzen Sie bei diesen sechs Vorgängen kein Teilnehmer- oder Manager-Kontext-Token durch ein Admin-Kontext-Token.

Es gibt keine Fehlerbehebungen für aktive Felder oder die Benutzeroberfläche des Autors für ein ungültiges oder abgelaufenes Token. Eine Anwendungserteilung ist von der Managerrolle des Zielbenutzers getrennt.

### Fehlende Parameter

**Eigentümer:** Anwendungsentwickler. Die Administratorbestätigung ist nur für die Auswahl des Namens des Speicherfelds relevant, nicht für die Korrektur eines fehlenden Abfrageschlüssels.

1. Fügen Sie zur Konfiguration der Abfragezeichenfolge &quot;`storeAttributeName`&quot; mit der genauen Schreibweise und einem nicht leeren Wert hinzu.
2. Bitten Sie den Administrator, diesen Wert unter **Benutzer > Aktive Felder** zu bestätigen. Ersetzen Sie es nicht durch eine Büro-ID oder einen Profilnamen.
3. Geben Sie &quot;`isMultiValued=true`&quot; oder &quot;`isMultiValued=false`&quot; explizit an, damit sie dem vorgesehenen Feldmodus entsprechen. Die Standardeinstellung für &quot;Auslassung&quot; ist &quot;true&quot;. Es handelt sich nicht um einen separaten Fall von fehlenden Parametern.
4. Senden Sie die Nur-Abfrage-POST ohne Text erneut und bestätigen Sie das Konfigurationsergebnis.

### Aufgabeorgan

**Eigentümer:** Anwendungsentwickler. Keine Administrator- oder Autoreneinstellung repariert ungültige JSON oder eine fehlende ID der obersten Ebene.

1. Senden Sie für die POST oder das DELETE der Zuweisung das separate JSON-Flachbeispiel aus dem Endpunktabschnitt. Beide Methoden erfordern einen Körper.
2. Legen Sie die vollständige Büro-ID in der obersten Ebene `id` ab. Ein in &quot;`data`&quot; eingeschlossener Text oder eine nur in &quot;`attributes`&quot; platzierte ID stellt diesen Wert der obersten Ebene nicht bereit.
3. Verwenden Sie `type=managedOffice` wie gezeigt, eine JSON-Zeichenfolge für die ID und die dokumentierte Zeichenfolge `Content-Type`. Entfernen Sie nicht zugehörige Antwortfelder aus dem Textkörper.
4. Entdecken Sie die tatsächliche Office-ID bis `GET /managedOffices`. Der Administrator kann die Verfügbarkeit des Büros bestätigen, nachdem die Formatierung korrigiert wurde, aber diese UI-Prüfung ist keine JSON-Reparatur.
5. Wiederholen Sie den Vorgang nur, nachdem Sie überprüft haben, ob eine vorherige Anforderung die Aufgabe bereits erstellt oder entfernt hat.

### Ungültige Büro-IDs

**Eigentümer:** Anwendungsentwickler für die Formatierung; Administrator für die Bestätigung des beabsichtigten Büros.

1. Beziehen Sie IDs von `GET /managedOffices` oder `GET /users/{id}/managedOffices`. Das vollständige Präfix &quot;`managedOffice:`&quot; gefolgt von den zurückgegebenen Ziffern beibehalten.
2. Verwenden Sie keine reine numerische ID, keinen Büronamen, keine Benutzer-ID oder die ID einer anderen Ressource. Entfernen Sie zusätzliche Leerzeichen und lassen Sie die Groß-/Kleinschreibung unverändert.
3. Verwenden Sie für `ids` durch Kommas getrennte Büro-IDs ohne leere oder fehlerhafte Einträge und höchstens 10 angegebene Werte.
4. Bitten Sie den Administrator, das Speicherfeld und den gewünschten Wert unter **Benutzer > Aktive Felder** zu bestätigen, wenn Sie das Büro nicht wiederfinden können.
5. Korrigierte Anforderung erneut senden. Für eine syntaktisch gültige Büro-ID muss unten noch die Prüfung der Kontoverfügbarkeit durchgeführt werden.

### Büro nicht verfügbar

**Eigentümer:** Administrator für Speicherfeldkonfiguration und -werte; Anwendungsentwickler für die Auswahl von IDs desselben Kontos. Autoren können ein Büro nicht zur Verfügung stellen.

1. Lesen Sie `GET /managedOffices` unter Verwendung desselben Konto- und Autorisierungskontexts wie die fehlerhafte Anforderung.
2. Bestätigen Sie, dass das Zielbüro zurückgegeben wird. Verlassen Sie sich nicht nur auf eine gespeicherte ID oder die bisherige Zuweisungsliste eines Benutzers.
3. Lassen Sie den Administrator **Benutzer > Aktive Felder**, den konfigurierten Speicherfeldnamen, genehmigte Werte und ob das verbundene Büro noch aktiv und verfügbar ist überprüfen.
4. Koordinieren Sie dies mit dem Import- oder Verbindung-Eigentümer, wenn Speicherwerte oder Benutzerzuordnungen von Upstream verwaltet werden. Erstellen Sie kein Office, das dem anderen ähnelt, nur um eine alte ID wiederzuverwenden.
5. Verwenden Sie eine neu entdeckte gültige Büro-ID oder eskalieren Sie den Konflikt mit geschwärzten Anfragedetails. Überprüfen Sie die Zuweisung, bevor Sie einen Schreibvorgang erneut versuchen.

### Ungültige Benutzer-IDs

**Eigentümer:** Anwendungsentwickler für die ID-Auswahl; Administrator für die Bestätigung des beabsichtigten Zielbenutzers.

1. Entdecken Sie das Ziel über `GET /users`, und verwenden Sie die Zeichenfolge `data[index].id` im Pfad des Benutzerbüros.
2. Verwenden Sie keine E-Mail-Adresse `userUniqueId`, binäre UUID, Büro-ID oder die Dummy-ID aus diesem Handbuch.
3. Lesen Sie `GET /users/{id}`, um die gewünschte Person und das Konto zu bestätigen. Eine Benutzerbüroliste, die ein leeres Array zurückgibt, ist keine Identitätsprüfung.
4. Lassen Sie den Administrator das Ziel unter **Benutzer > Intern** überprüfen, bevor Zuweisung oder Entfernung erfolgt. Gehen Sie wie folgt vor, wenn die ID gültig ist, der Schreibvorgang aber abgelehnt wird.
5. Senden Sie das Dokument erneut mit der richtigen numerischen ALM-ID. Ungültige Zuweisungspfad-IDs können als generischer Anforderungsfehler anstelle von `Invalid User IDs.` angezeigt werden.

### Benutzerberechtigung

**Eigentümer:** Administrator für Benutzertyp, Status und Konto; Integrationsadministrator für die Stipendien des Anrufers.

1. Bestätigen Sie das Ziel über `GET /users/{id}`, und überprüfen Sie, ob die Anforderung das beabsichtigte Konto verwendet.
2. Lassen Sie den Administrator **Benutzer > Intern** überprüfen. Zuweisung und Entfernung erfordern einen internen Benutzer, der nicht gelöscht wird. ersetzen Sie keinen externen Benutzer.
3. Lassen Sie den Integrationsadministrator den Administratorkontext des Anrufers überprüfen und `admin:write` unter **Anwendungen** gewähren. Die Managerrolle des Ziels ist nicht die OAuth-Berechtigung des Aufrufers.
4. Weisen Sie keine zusätzlichen Rollen als spekulative Korrektur zu. Der vorhandene Manager-Status ist für eine geeignete Aufgabe nicht erforderlich.
5. Prüfen Sie das Büro und die aktuelle Zuweisung und versuchen Sie es dann nur mit einem geeigneten Ziel und der richtigen Autorisierung erneut. Autoren können diese Prüfungen nicht außer Kraft setzen.

### Aufgabe bereits vorhanden

**Eigentümer:** Anwendungsentwickler für die Abstimmung; Administrator für die Bestätigung der beabsichtigten Büromanagementbeziehung.

1. Lesen Sie `GET /users/{id}/managedOffices`, und suchen Sie das Büro nach der vollständigen ID.
2. Wenn die beabsichtigte Aufgabe vorhanden ist, behandeln Sie diese als aktuellen Status. Wiederholen Sie die POST nicht, um eine andere Antwort zu erhalten.
3. Bitten Sie den Administrator, das Ziel unter **Benutzer > Intern** und das gewünschte Büro zu bestätigen. Überprüfen Sie `GET /users/{id}`, ob das Rollenergebnis wichtig ist.
4. Wenn eine andere Aufgabe beabsichtigt war, korrigieren Sie die Benutzer- oder Büro-ID. Entfernen Sie eine gültige Zuweisung nicht, nur um sie neu zu erstellen.
5. Behalten Sie das abgestimmte Ergebnis mit dem Vorgangsdatensatz der Anwendung bei, insbesondere nach Zeitüberschreitungen oder Wiederholungsversuchen.

### Aufgabe nicht vorhanden

**Eigentümer:** Anwendungsentwickler für die Abstimmung; Administrator zum Bestätigen des Entfernungsziels.

1. Lesen Sie &quot;`GET /users/{id}/managedOffices`&quot; mit demselben Benutzer- und Kontokontext.
2. Wenn das Büro nicht anwesend ist, kann der Umzug bereits erfolgen. Wiederholen Sie das DELETE nicht ständig.
3. Erneutes Erkennen des Büros und unabhängige Bestätigung des Zielbenutzers. Ein fehlendes Büro und ein fehlender Auftrag sind unterschiedliche Bedingungen.
4. Bitten Sie den Administrator, **Benutzer > Intern** und verbleibende Zuständigkeiten für Büro/Berichterstattung zu überprüfen, wenn die Managerrolle noch vorhanden ist.
5. Stimmen Sie die fehlende Zuweisung ab oder korrigieren Sie die Ziel-IDs. Fügen Sie nicht nur eine Aufgabe hinzu, damit eine Entfernungsanforderung erfolgreich ist.

### Zu viele IDs

**Eigentümer:** Anwendungsentwickler. Keine Administrator- oder Autoreneinstellung ändert die veröffentlichte Stapelverwendung dieser Anforderung.

1. Zählen Sie jeden kommagetrennten Wert in `ids`. Wiederholte Werte werden bis zur 10-ID-Grenze berücksichtigt.
2. Dividieren die Suche in Stapeln mit maximal 10 IDs. Es werden nur vollständige Office IDs aus den Office-Listen entdeckt.
3. Lassen Sie die Seitenumbruchparameter für diese kleinen Nachschlagemöglichkeiten ungesetzt. Bei einer Seite mit 100 Datensätzen wird die ID-Obergrenze nicht erhöht.
4. Wenn die ausgewählten Büros unklar sind, bitten Sie den Administrator, die gewünschten Werte unter **Benutzer > Aktive Felder** zu bestätigen. Sie sollten nicht aufgefordert werden, das Stapellimit zu erhöhen.
5. Wiederholen Sie die kleinere Suche, und stimmen Sie die zurückgegebenen Ressourcen von `(type, id)` ab.

### Seitenwerte

**Eigentümer:** Anwendungsentwickler. Seitenformat- und Seitengrößenfehler haben keine aktiven Felder oder keine Korrektur der Benutzeroberfläche des Autors.

1. Sendet nicht-negative Ganzzahlen-Offsets und eine positive Seitengröße. Beginnen Sie mit `page[offset]=0` und `page[limit]=10`.
2. Verwenden Sie für diese sauberen Listenaufrufe eine Seitengröße, die nicht größer als 100 ist. Vermeiden Sie null, negative Werte, Dezimalstellen und nicht numerische Zeichenfolgen.
3. Nicht deklarierte `include` Parameter entfernen. Eine nicht leere Einfügemarke reduziert die Validierung der Seitengröße auf 10, ohne die Erweiterung zu unterstützen.
4. `ids` darf nicht mit Seitenparametern kombiniert werden. Bei Lesevorgängen für Office-Mitglieder müssen Sie den Offset explizit vorziehen und dürfen sich nicht auf den nächsten Link der ersten Antwort verlassen.
5. Senden Sie den korrigierten Lesevorgang erneut. Wenn die Ergebnisse immer noch unvollständig sind, bitten Sie den Administrator, die Office- oder Benutzerdaten zu überprüfen. Diese Prüfung repariert keine ungültigen Seitenumbruchwerte.

### Sortieren und Feldauswahl

**Eigentümer:** Anwendungsentwickler. Die Beteiligung des Administrators ist auf die Bestätigung der Daten- oder aktiven Feldnamen beschränkt, sodass keine willkürlichen Sortierwerte aktiviert werden.

1. Verwenden Sie für die beiden Bürolisten nur `id` oder `-id`. `sort=id` während eines Scans beibehalten.
2. Entfernen eines Sortierparameters aus `GET /managedOffices/{id}/users`; es wird dort nicht veröffentlicht.
3. Fordern Sie bei diesen Vorgängen keine Sortierung nach Namen oder Empfehlungswert an. Absteigende Benutzerbüroseiten sind kein zuverlässiger globaler absteigender Scan.
4. Entfernen Sie zusätzliche Feldauswahleingaben aus einer fehlerhaften Familienanforderung und wiederholen Sie das saubere Beispiel. Wenn eine vorhandene Integration eine andere Feldauswahl hinzufügt, überprüfen Sie, ob der unterstützende Endpunkt und das unterstützende Modell verwendet werden, anstatt die Feldnamen zu erraten.
5. Bitten Sie den Administrator, die tatsächlichen Werte unter **Benutzer > Aktive Felder** nur zu bestätigen, wenn die Daten einer Klärung bedürfen. Autoren können keine nicht unterstützte Sortierung aktivieren oder einen falsch formatierten Feldschlüssel korrigieren.

### Konfigurationsfehler

**Eigentümer:** Administrator für die Feldeinrichtung und die vorhandene Speicherkonfiguration; Integrationsadministrator für die Stipendien des Anrufers Anwendungsentwickler für explizite Abfragewerte.

1. Überprüfen Sie `storeAttributeName`, und geben Sie explizit den gewünschten `isMultiValued`-Wert an. Die Aufrufabfrage darf nur keinen Text enthalten.
2. Lassen Sie den Administrator **Benutzer > Aktive Felder** überprüfen und den Ein- oder Mehrwertemodus des vorhandenen Felds vergleichen. Versuchen Sie über diesen Vorgang keine Moduskonvertierung.
3. Überprüfen Sie, ob bereits ein anderes Speicherfeld konfiguriert ist. Diese Anforderung ersetzt keinen anderen konfigurierten Feldnamen. Die Wiederverwendung eines kompatiblen vorhandenen Felds ist ein anderer Fall.
4. Überprüfen Sie die Kapazität für zusätzliche Felder mit mehreren Werten und koordinieren Sie diese mit dem bestehenden Import- oder Verbindung-Eigentümer. Löschen Sie keine Felder oder Konfigurationen als spekulative Wiederherstellungsaktion.
5. Lassen Sie den Integrationsadministrator den Administratorkontext und `admin:write` unter **Anwendungen** bestätigen, wenn die Autorisierung angezweifelt ist.
6. Überprüfen Sie die aktuelle Konfiguration erneut, bevor Sie erneut schreiben. Wenn der allgemeine Fehler mit den kompatiblen Einstellungen weiterhin auftritt, wenden Sie sich an den Adobe Learning Manager-Support mit den geschwärzten Anfrage-, Status- und Antwortdetails.

Ein allgemeiner Konfigurationsfehler ermittelt nicht, welche Einstellung fehlgeschlagen ist. Ein Autor kann die Konfiguration nicht ersetzen, ein Feld konvertieren oder fehlende OAuth-Berechtigungen angeben.

### Anforderungsformat

**Eigentümer:** Anwendungsentwickler. Die Beteiligung des Integrationsadministrators ist für Autorisierungsprüfungen geeignet, nicht als UI-Fix für Syntax.

1. Vergleichen Sie die Methode und den Pfad mit der Matrix für sechs Vorgänge. Geben Sie den richtigen `/primeapi/v2`-Basispfad und den regionalen Host des beabsichtigten Kontos an.
2. Senden Sie den dokumentierten `Accept`-Header. Senden Sie zur POST und zum DELETE der Zuweisung die dokumentierte JSON-Datei &quot;`Content-Type`&quot; und einen lesbaren, flachen JSON-Text.
3. Senden Sie zur Konfiguration die benannten Abfrageparameter und keinen Text. Verwenden Sie Boolesche Wert `true` oder `false` absichtlich und verwenden Sie numerische ALM-Benutzer-IDs in Zuweisungspfaden.
4. Entfernen Sie nicht deklarierte Abfrageparameter und nicht zugehörige JSON-Felder. Korrigieren Sie Formatprobleme, bevor Sie einen Administrator bitten, die Kontoeinstellungen zu ändern.
5. Wenn die Bereinigungsanforderung immer noch fehlschlägt, bitten Sie den Integrationsadministrator, die Rolle, die Zuschüsse und das Konto der Anwendung zu bestätigen. Lassen Sie den Administrator die Zieldaten nur bestätigen, wenn der Fehler auf die Berechtigung für ein Büro oder einen Benutzer hinweist. Bewahren Sie geschwärzte Details für den Support auf.

### Ratenbegrenzung und vorübergehende Ausfälle

**Eigentümer:** Anwendungsentwickler für Anforderungspakete; Integrationsadministrator zum Koordinieren des Anwendungsdatenverkehrs. Es gibt keine Einstellung für Autor oder aktive Felder, mit der eine einzelne eingeschränkte Anforderung repariert werden kann.

1. Überprüfen Sie unter HTTP 429 `Retry-After`, und halten Sie Anforderungen für das angegebene Intervall an, wenn es bereitgestellt wird. Ratenbeschränkungsantworten können vom Ressourcenfehlerbeispiel abweichen.
2. Inspect `x-rate-limit` und `x-burst`, wenn zurückgegeben. Kopieren Sie ein Beispielkontingent nicht von einer anderen API oder interpretieren Sie eine fehlende numerische Deklaration nicht als unbegrenzte Verwendung.
3. Reduzieren Sie die Parallelität und verwenden Sie begrenzte Wiederholungsversuche für geeignete Lesefehler. Koordinieren des gemeinsam genutzten Datenverkehrs mit dem Integrationsadministrator und anderen Anwendungen
4. Bevor Sie eine Zuweisung oder ein Entfernen nach einem vorübergehenden Fehler oder Timeout wiederholen, sollten Sie die Beziehung lesen. Die beabsichtigte Änderung kann bereits vorliegen, auch wenn die ursprüngliche Antwort nicht empfangen wurde.
5. Bei dauerhaften Dienstfehlern stoppen Sie automatische Wiederholungsversuche und wenden sich an den Support mit geschwärzten Methoden-, Pfad-, Status- und Antwortdetails. Senden Sie keine Tokens oder personenbezogenen Daten als Material zur Fehlerbehebung.

### Leere oder unvollständige Ergebnisse

**Eigentümer:** Anwendungsentwickler für die Scanvalidierung; Administrator für Bürokonfiguration und Benutzerdaten; Import oder Eigentümer der Verbindung für Upstream-Änderungen.

1. Wiederholen Sie den sauberen Lesevorgang für die erste Seite mit demselben Konto, derselben Rolle und demselben positiven Seitenformat. Entfernen Sie Filter und nicht deklarierte Parameter, wenn Sie eine unerwartete leere Liste untersuchen.
2. Bitten Sie den Administrator, für eine Liste der Büros **Benutzer > Aktive Felder**, das konfigurierte Speicherfeld und die Werte für genehmigte Büros zu überprüfen. Ein Feld kann konfiguriert werden, bevor benannte Büros verfügbar sind.
3. Bestätigen Sie den Benutzer für eine Benutzerbüroliste separat über `GET /users/{id}` und **Benutzer > Intern**. Eine leere Zuweisungsliste ist kein Beweis dafür, dass der Benutzer vorhanden ist oder berechtigt ist.
4. Verwenden Sie für Office-Mitglieder keine fehlende erste Seite `links.next` als Abschlusssignal. Überprüfen Sie die explizite Offset-Progression, den tatsächlichen Benutzerstatus und alle Metadaten, die auf eine Teillast hinweisen.
5. Koordinieren Sie Mitgliedschaftsänderungen mit dem Upstream-Eigentümer. Zeichnen Sie Duplikate, unterbrochene Scans und ungelöste Ressourcen auf, anstatt Teilergebnisse im Hintergrund als vollständigen Export zu behandeln.
6. Verwenden Sie nach einem Schreibvorgang begrenzte Leseüberprüfungen, bevor Sie den Vorgang wiederholen. Eskalieren Sie eine dauerhafte Nichtübereinstimmung, nachdem Konto, IDs, Konfiguration und beabsichtigte Beziehung bestätigt wurden.

## Häufige Workflows erstellen

### Konfiguration, Erkennung und Zuweisung

1. Der Integrationsadministrator registriert die Anwendung und ordnet die erforderlichen administrativen Lese-/Schreibberechtigungen an.
2. Der Administrator wählt den Speicherfeldnamen und -wertmodus unter **Benutzer > Aktive Felder** aus und bestätigt das Eigentum an seinen Werten und Benutzerzuordnungen.
3. Senden Sie die POST der reinen Abfragekonfiguration mit dem gewünschten Feldnamen und dem Modus für explizite Werte. Behandeln Sie die leere 204-Antwort.
4. Richten Sie genehmigte Speicherwerte und Benutzerzuordnungen über die unterstützte Benutzeroberfläche ein oder besitzen Sie einen Import-Arbeitsablauf. Lesen Sie `GET /managedOffices`, um echte Office-IDs zu ermitteln.
5. Lesen Sie `GET /users` und `GET /users/{id}`, um einen berechtigten internen Benutzer auszuwählen. Lesen Sie die aktuellen verwalteten Büros, bevor Sie ein weiteres zuweisen.
6. Senden Sie die POST mit der Pfad-Benutzer-ID und der ID des Standardbüros. Behandeln Sie die leere 201-Antwort und bestätigen Sie dann die Bürozuweisung und die Benutzerrollen.

Erstellen Sie keine Büro-ID, indem Sie einen Feld- und einen Büronamen kombinieren. Konfigurations- und Zuweisungsantworten enthalten keine neue ID zum Extrahieren.

### Erstellen eines Berichts für Büromitglieder

1. Entdecken Sie Büros über `GET /managedOffices`, und behalten Sie die vollständige ID und den Namen jeder Ressource bei.
2. Lesen Sie `GET /managedOffices/{id}/users` für jedes ausgewählte Büro mit expliziten Offsets und einer festen positiven Seitengröße.
3. Sie behalten den aktuellen Status der zurückgegebenen Benutzer bei und wenden die Berechtigungsregeln Ihres Berichts außerhalb der Anforderung an. Dieser Vorgang hat keinen veröffentlichten Benutzerstatusfilter.
4. Lösen Sie zusätzliche Benutzerdetails nur bei Bedarf über die unterstützende `GET /users/{id}` auf. Nutzen Sie die veröffentlichten Beziehungen und halten Sie Ihre persönlichen Daten für den genehmigten Berichtszweck bereit.
5. Entfernen Sie doppelte Datensätze nach Ressourcenidentität, Konto für Mitgliedschaftsänderungen und markieren Sie unterbrochene oder teilweise Scans im Berichtsarbeitsablauf der Anwendung.

Dieser Workflow ersetzt nicht den vollständigen Export für Kontobenutzer und weist nicht nach, dass jeder aufgeführte Benutzer für die Zuweisung eines Office-Managers berechtigt ist.

### Eine Verantwortung für die Büroverwaltung entfernen oder übertragen

1. Lesen Sie die verwalteten Büros des aktuellen Benutzers, und bestätigen Sie, dass das Büro entfernt werden soll.
2. Wenn eine andere Person die Verantwortung übernehmen sollte, ermitteln und bestätigen Sie die ID, das Konto und die Berechtigung dieses Benutzers separat.
3. Lassen Sie den Administrator die beabsichtigte Zuweisungsreihenfolge festlegen und die Auswirkungen der Managerrolle bewerten. Hinzufügen zu einem Benutzer und Entfernen von einem anderen sind separate Anforderungen, nicht ein atomarer Transfer.
4. Führen Sie jede genehmigte Aufgabe oder Entfernung mit dem entsprechenden flachen JSON-Körper durch. Bestätigen Sie das Ergebnis nach jeder Anforderung, bevor Sie fortfahren.
5. Lesen Sie die verbleibenden Büros und Rollen der Benutzer. Stimmen Sie ein Timeout oder ein Teilergebnis ab, bevor Sie es erneut versuchen.

Die Mitgliedschaft in Office und direkte Berichte werden durch diesen Arbeitsablauf nicht verschoben.

## Häufige Fragen

**Kann ein Teilnehmer seine eigenen verwalteten Büros auflisten?**
Nicht durch diese sechs Operationen. Sie erfordern einen Administratorkontext und die entsprechende administrative OAuth-Zuweisung, selbst wenn die Pfad-ID die eigene ID des Aufrufers ist.

**Kann ein Admin-Token mit einem Teilnehmer-Token ausgetauscht werden?**
Anzahl Geltungsbereiche sind OAuth-Zuwendungen, keine Kontorollen, und der Administrator ist keine universelle Obermenge von Teilnehmern in den ALM-APIs. Verwenden Sie die effektive Rolle und die Finanzhilfen, die für jeden Vorgang veröffentlicht wurden.

**Erstellt die Konfiguration jedes Büro?**
Anzahl Das Speicherfeld des Kontos wird konfiguriert. Richten Sie die genehmigten Werte und Benutzerzuordnungen über den unterstützten Setup- oder Import-Arbeitsablauf ein, und entdecken Sie dann die resultierenden Büros über `GET /managedOffices`.

**Warum unterscheidet sich ein Zuweisungstext von einem Benutzer-API-Text?**
POST und DELETE der Zuweisung verwenden `id` und `type` der obersten Ebene. Sie dürfen sie nicht in `data` einschließen oder einen Benutzer-API-Erstellungs-/Aktualisierungstext kopieren.

**Entfernt das DELETE alle verwalteten Büros?**
Anzahl Die von ihr benötigte JSON-Stelle wählt eine Büromanagementaufgabe aus. Es löscht weder das Büro noch die Kontokonfiguration.

**Benötigt das Ziel die Managerrolle vor der Zuweisung?**
Für ein berechtigtes internes, nicht gelöschtes Ziel ist keine vorhandene Manager-Rolle erforderlich. Aufgabe kann die Rolle zuweisen; Überprüfen Sie es danach. Der Aufrufer benötigt weiterhin den Administratorkontext und `admin:write`.

**Reicht eine 201- oder 204-Antwort aus, um die Änderung als abgeschlossen zu markieren?**
Anzahl Behandeln Sie die leere Antwort normal, und lesen Sie anschließend die verwalteten Büros des Zielbenutzers. Überprüfen Sie die Benutzerrollen separat, wenn der Rolleneffekt wichtig ist.

**Kann ich einen gespeicherten Cursor als Prüfpunkt für die nächste Synchronisierung verwenden?**
Diese Familie veröffentlicht keinen Cursor-Seitenumbruch. Ein von einer unterstützenden API zurückgegebener Cursor ist eine Fortsetzung seiner Anforderungssequenz und kein dauerhafter Synchronisations-Checkpoint oder Löschungs-Feed.

**Kann ich Office-Benutzer oder -Manager mit Include erweitern?**
Für diese sechs Vorgänge wird kein Include-Parameter veröffentlicht. Verwenden Sie den separaten Lesevorgang für Mitglieder des Office-Benutzers und das unterstützende Benutzer-API-Detail, das für die zulässige Erweiterung &quot;`manager`&quot; und &quot;`account`&quot; gelesen wurde.

**Gibt eine leere 200-Liste an, dass das Büro oder der Benutzer gültig ist?**
Anzahl Überprüfen Sie die Geschäftsstelle anhand von `GET /managedOffices`, bestätigen Sie den Benutzer mit `GET /users/{id}`, und überprüfen Sie die entsprechende Einrichtung der Admin-Benutzeroberfläche. Leere gefilterte Listen und Identitätsprüfungen dienen unterschiedlichen Zwecken.

**Was soll ich tun, wenn die API-Referenz einen anderen Erfolgsstatus anzeigt?**
Handle-Konfiguration 204, Zuweisung 201 und Entfernung 204, mit leeren Körpern. Erwarten Sie nicht, dass das verwaltete Office-Antwortobjekt für diese Schreibvorgänge in der Referenz angezeigt wird. Verwenden Sie die Bestätigungsschritte des Endpunkts.

## Weitere Informationsquellen

- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Verwaltete Office-APIs in der US-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [US Swagger API-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [EU Swagger API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [API-Referenz APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [API-Referenz für France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Aktive Felder konfigurieren](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/active-fields)
- [Benutzer hinzufügen und Benutzerrollen verwalten](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups)

Verwenden Sie die API-Referenz für Ihre Kontoregion, testen Sie Änderungen mit genehmigten Testdaten und bestätigen Sie die resultierenden Büros und Rollen, bevor Sie den Workflow auf Produktionsbenutzer anwenden.
