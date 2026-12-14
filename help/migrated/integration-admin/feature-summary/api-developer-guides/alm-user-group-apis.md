---
title: Adobe Learning Manager-Benutzergruppen-APIs - Entwicklerhandbuch
description: Organisieren Sie die Zielgruppen der Teilnehmer, und verwalten Sie die unterstützten Arbeitsabläufe für die Mitgliedschaft in Benutzergruppen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user group
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '15326'
ht-degree: 3%
---

# Adobe Learning Manager-Benutzergruppen-APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

**In diesem Handbuch verwendete Fehlernamen.** Wenn in diesem Handbuch ein Fehlername in Großbuchstaben verwendet wird, suchen Sie in der Antwort nach dem entsprechenden `title`. Einige Fehler enthalten keinen englischen Text und geben den Namen in Großbuchstaben selbst als Titel zurück (z. B. `FORBIDDEN`).

| In diesem Leitfaden verwendeter Name | `title` in der Antwort |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (auch als `code` zurückgegeben) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |

Mithilfe von Adobe Learning Manager-Benutzergruppen-APIs können Sie die Zielgruppen der Teilnehmer organisieren und unterstützte Gruppenmitgliedschaften auf die Anwendungen abstimmen. Gruppen abrufen, benutzerdefinierte Gruppen mit einer anfänglichen Gruppe von Benutzern erstellen, Gruppendetails aktualisieren und direkte Mitglieder über synchrone oder asynchrone Anforderungen hinzufügen oder entfernen.

Dieses Handbuch behandelt die 12 Vorgänge unter **Benutzergruppe** in der API-Referenz. Hier werden der Zugriff von Teilnehmern und Administratoren getrennt erläutert sowie Formate für Anfragen, Einschränkungen bei verwandten Informationen, die Einrichtung des Kontos und die Fehlerbehebung erläutert.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung mit den erforderlichen OAuth-Berechtigungen. Verwenden Sie ein Testkonto und Testgruppen zum Erstellen, Aktualisieren, Ändern der Mitgliedschaft und Löschen. Alle Beispiel-IDs und UUIDs sind Dummy-Werte. Ersetzen Sie sie durch autorisierte Werte aus Ihrem Konto. Beispiele veranschaulichen Anforderungs- und Antwortformen, nicht die Zusage, dass eine Anforderung mit den Beispielwerten erfolgreich sein wird.

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Administrator- und Integrationseinstellung](#administrator-and-integration-setup)
4. [Authentifizierung, Regionen und Schreibsicherheit](#authentication-regions-and-write-safety)
5. [Anforderungen, Seitenumbruch, Sortierung und Includes](#requests-pagination-sorting-and-includes)
6. [Ressourcenfeldreferenz](#resource-field-reference)
7. [Endpunkt 1: GET /userGroups](#endpoint-1)
8. [Endpunkt 2: POST /userGroups](#endpoint-2)
9. [Endpunkt 3: GET /userGroups/search](#endpoint-3)
10. [Endpunkt 4: GET /userGroups/{id}](#endpoint-4)
11. [Endpunkt 5: PUT /userGroups/{id}](#endpoint-5)
12. [Endpunkt 6: DELETE /userGroups/{id}](#endpoint-6)
13. [Endpunkt 7: POST /userGroups/{id}/users](#endpoint-7)
14. [Endpunkt 8: DELETE /userGroups/{id}/users](#endpoint-8)
15. [Endpunkt 9: POST /async/userGroups/{id}/users](#endpoint-9)
16. [Endpunkt 10: DELETE /async/userGroups/{id}/users](#endpoint-10)
17. [Endpunkt 11 GET /userGroups/{userGroupId}/userGroups](#endpoint-11)
18. [Endpunkt 12: GET /users/{userId}/userGroups](#endpoint-12)
19. [Asynchrone Beendigung verfolgen](#track-asynchronous-completion)
20. [Fehlerbehebung](#troubleshoot-errors)
21. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
22. [Häufige Workflows erstellen](#build-common-workflows)
23. [Vorbereitung für den Start](#prepare-for-launch)
24. [Häufig gestellte Fragen](#faq)
25. [Weitere Informationsquellen](#additional-resources)

## Umfang und Ressourcen-Map

Eine Benutzergruppe organisiert Benutzer in einer Zielgruppe. Eine Gruppe kann von anderen ALM-Workflows verwendet werden, z. B. von Katalogfreigabe, Empfehlungen, Berichten oder Lernzuweisungen. Durch Erstellen oder Beitritt zu einer Gruppe wird nicht automatisch festgestellt, dass ein Teilnehmer auf einen Katalog zugreifen kann oder für eine bestimmte Schulung registriert ist.

| Ressource oder Konzept | Bedeutung | Wichtiger Unterschied |
| --- | --- | --- |
| `userGroup` | Eine Gruppe, die durch ihre kontospezifische Gruppen-ID identifiziert wird | Eine Gruppe ist kein Benutzerprofil oder keine Registrierung. |
| Automatisch generierte Gruppe | Eine Gruppe, die über Systemrollen oder Benutzerattribute verwaltet wird | Diese APIs bieten keine Möglichkeit, Regeln neu zu schreiben oder sie bearbeitbar zu machen |
| Benutzerdefinierte Gruppe | Eine vom Administrator erstellte Gruppe | Unterstützte Metadatenaktualisierungen und das Löschen von Gruppen erfordern eine bearbeitbare benutzerdefinierte Gruppe |
| Direktes Mitglied | Ein Benutzer, der explizit in der direkten Benutzerliste der Gruppe enthalten ist | Die Direktmitgliedschaft unterscheidet sich von der Mitgliedschaft, die über eingeschlossene Gruppen übernommen wurde |
| Enthaltene Gruppe | Eine Gruppe, die als Teil der Mitgliedschaftskriterien einer anderen Gruppe verwendet wird | Der Endpunkt der untergeordneten Gruppe gibt sofortige untergeordnete Elemente zurück, keine vollständige rekursive Hierarchie. |
| Ausgeschlossener Benutzer oder Gruppe | Eine in den Kriterien der Gruppe konfigurierte Ausnahme | Das Entfernen eines direkten Benutzers über diese APIs führt nicht zu einem Ausschluss |
| `userGroupSearchResult` | Ein einfaches Gruppensuchergebnis | Gruppendetails lesen, um die vollständigen Gruppenattribute abzurufen |
| Asynchrone Anforderung | Ein übersandter Stapel für die Änderung der Mitgliedschaft | Eine sofortige `event_id` bestätigt die Übermittlung. Abschluss wird getrennt gemeldet |

Die Admin-Benutzeroberfläche unterstützt Einbeziehungssätze, Ausschlusssätze und Regeln für die Gruppenkombination, die über die in diesem Handbuch beschriebenen Write-Body-Elemente hinausgehen. Senden Sie keine Kriterien ohne Papiere, Gruppen-IDs anstelle von Benutzer-IDs oder E-Mail-Adressen in einem Feld für die Identifizierung des Benutzers.

**Die zugehörige API außerhalb dieses Tags:** `GET /userGroups/{userGroupId}/users` gehört zur API-Familie **Benutzer**. Es handelt sich um eine Administratormitgliedschaft, die gelesen wird und nützlich ist, um eine effektive Mitgliedschaft zu bestätigen. In dieser 12-Arbeitsgänge-Anleitung handelt es sich nicht um eine zusätzliche Operation. Die Berechtigungen und der Seitenumbruch müssen in der Benutzer-API-Referenz überprüft werden.

## Kurzreferenz und Rollenmatrix

Die folgenden Pfade sind relativ zum regionalen Host des Kontos, gefolgt von `/primeapi/v2`. Bei Parameter- und JSON-Schlüsselnamen wird zwischen Groß- und Kleinschreibung unterschieden. Nicht unterstützt bedeutet, dass der Vorgang für diese Rolle nicht veröffentlicht wird. Wenn Sie die eigene ID des Teilnehmers ersetzen, steht kein Administratorvorgang zur Verfügung.

| # | Vorgang | Teilnehmerkontext | Admin-Kontext | Erfolgreich |
| --- | --- | --- | --- | --- |
| 1 | `GET /userGroups` | Nicht unterstützt | `admin:read` | 200, Gruppenliste |
| 2 | `POST /userGroups` | Nicht unterstützt | `admin:write` | 201, Gruppe erstellt |
| 3 | `GET /userGroups/search` | Nicht unterstützt | `admin:read` | 200, Suchergebnisliste |
| 4 | `GET /userGroups/{id}` | Nicht unterstützt | `admin:read` | 200, Gruppe |
| 5 | `PUT /userGroups/{id}` | Nicht unterstützt | `admin:write` | 200, aktualisierte Gruppe |
| 6 | `DELETE /userGroups/{id}` | Nicht unterstützt | `admin:write` | 204, keine Eingreiftruppe |
| 7 | `POST /userGroups/{id}/users` | Nicht unterstützt | `admin:write` | 204, keine Eingreiftruppe |
| 8 | `DELETE /userGroups/{id}/users` | Nicht unterstützt | `admin:write` | 204, keine Eingreiftruppe |
| 9 | `POST /async/userGroups/{id}/users` | Nicht unterstützt | `admin:write` | 200, Identifizierung der Einreichung |
| 10 | `DELETE /async/userGroups/{id}/users` | Nicht unterstützt | `admin:write` | 200, Identifizierung der Einreichung |
| 11 | `GET /userGroups/{userGroupId}/userGroups` | Nicht unterstützt | `admin:read` | 200, unmittelbare untergeordnete Gruppen |
| 12 | `GET /users/{userId}/userGroups` | `learner:read`, nur Self | `admin:read`, kontospezifisches Ziel | 200, Gruppenliste |

### Preise und Berechtigungen

| Funktionsweise und Rolle | Veröffentlichte betriebsspezifische Rate |
| --- | --- |
| Asynchrone Ergänzung, Admin | 500 Anfragen pro Stunde |
| Async entfernen, Admin | 500 Anfragen pro Stunde |
| Benutzergruppen, Teilnehmer | 15 Anfragen pro Minute |
| Alle anderen Kombinationen von Vorgängen und Rollen in diesem Leitfaden | nicht veröffentlicht; Dies bedeutet nicht, dass die Nutzung unbegrenzt ist. |

OAuth-Geltungsbereiche sind Anwendungszuschüsse, keine Kontorollen. Ein Integrationsadministrator registriert die Anwendung und wählt ihre Geltungsbereiche aus. Die effektiven Benutzer-, Konto-, Rollen- und vorgangsspezifischen Prüfungen des Tokens gelten weiterhin. Der Administratorzugriff ist keine universelle Übermenge des Teilnehmerverhaltens. Insbesondere `filter.announcedGroupsOnly` wird nur für die Teilnehmermitgliedschaft veröffentlicht, die gelesen wurde.

## Administrator- und Integrationseinstellung

### Gruppen und Benutzer vorbereiten

1. Wählen Sie als **Administrator** **Benutzer > Benutzergruppen**. Geben Sie die beabsichtigte Gruppe an und geben Sie an, ob sie automatisch generiert oder benutzerdefiniert ist.
2. Wählen Sie für eine neue Gruppe in der Benutzeroberfläche **Hinzufügen**, geben Sie den Namen und die Beschreibung ein und konfigurieren Sie **Teilnehmer einschließen** und alle **Teilnehmer ausschließen** Kriterien. Verwenden Sie die Benutzeroberfläche, wenn Sie gruppenbasierte Einbeziehungs-, Ausschließungs- oder UND/ODER-Regeln benötigen, die nicht von diesen öffentlichen Schreib-Stellen dargestellt werden.
3. Bestätigen Sie die Zielbenutzer in **Benutzer** und die entsprechende interne oder externe Auffüllung. API-Anforderungen verwenden numerische Benutzer-IDs, die als Zeichenfolgen dargestellt werden, nicht als E-Mail-Adressen oder benutzerdefinierte UUIDs.
4. Wählen Sie für die API-Erstellung 1 bis 100 verschiedene aktive Benutzer im selben Konto aus. Bestehende Gruppen können mehr Mitglieder haben. 100 ist das Limit für den ersten Benutzer für diese Erstellungsanforderung, nicht eine maximale Gruppengröße.
5. Bevor Sie eine vorhandene Gruppe ändern, bestätigen Sie ihren aktuellen Status, die Bearbeitbarkeit, direkte Einschlüsse und die geerbte Mitgliedschaft. Ein Benutzer, der in der Liste der effektiven Mitglieder angezeigt wird, muss nicht direkt einbezogen werden.
6. Wenn ein Verzeichnis, eine HR-Integration, ein CSV-Import oder ein anderer Administrator-Prozess Benutzerattribute steuert, koordinieren Sie die Änderungen mit diesem Eigentümer. Änderungen an Attributen können sich auf automatisch generierte Gruppen und auf davon abhängige Gruppen auswirken.

Lesen Sie [Benutzergruppen in Adobe Learning Manager](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/user-management/user-group) für die unterstützten Workflows zum Einschließen und Ausschließen der Benutzeroberfläche.

### Registrieren Sie die Anwendung

1. Öffnen Sie als **Integrationsadministrator** **Anwendungen > Register**.
2. Registrieren Sie die Anwendung mit den Umleitungsdomänen und Berechtigungen, die für die geplanten Vorgänge erforderlich sind. Wählen Sie für vertrauenswürdige Administrator-Workflows den Lese-/Schreibzugriff nur für Administratoren aus.
3. Speichern Sie die Anwendung und schließen Sie den OAuth-Autorisierungsfluss für das beabsichtigte Konto und die effektive Rolle ab.
4. Speichern Sie Verwaltungstoken auf einem vertrauenswürdigen Backend. Es wird kein Weiterleitungsdienst gelegt, mit dem ein nicht vertrauenswürdiger Anrufer beliebige Gruppen- oder Benutzer-IDs unter Ihrem Administrator-Token übermitteln kann.

Ein Autor erhält keine Berechtigung, eine Gruppe zu ändern, indem er Eigentümer einer Schulung ist, die die Gruppe verwendet. Nehmen Sie einen Autor nur mit auf, um Schulungsveröffentlichung, Kataloginhalte oder andere Inhaltsvoraussetzungen für den nachgeordneten Lern-Workflow zu überprüfen.

### Konfigurationsabhängigkeiten

| Überprüfung auf Eigentümer und Benutzeroberfläche | Warum es wichtig ist | Was diese APIs nicht ersetzen |
| --- | --- | --- |
| Administrator: Benutzer > Benutzergruppen | Gruppenstatus, benutzerdefinierter oder automatisch generierter Status, direkte Benutzer, Einschluss- und Ausschlussregeln | Der vollständige Gruppenregel-Editor |
| Administrator: Benutzer | Richtiges Konto, richtige Benutzeridentität und korrekter AKTIVER Status für Benutzer der ersten Erstellung | Benutzerregistrierung, -aktivierung oder -identitätsverwaltung |
| Administrator: Kataloge > Ausgewählter Katalog > Intern freigeben | Die Zielgruppe, für die ein Katalog freigegeben wird | Katalogerstellung, Aktivierung oder Veröffentlichung von Inhalten |
| Administrator: Ankündigungen > Empfehlung | Veröffentlichte oder geplante Empfehlungen für die Gruppe | Alle Arten von Ankündigungen veröffentlichen |
| Integrationsadministrator: Anwendungen | OAuth-Anwendungsbereich und Kontoautorisierung | Gewähren von Kontorollen nur durch Ändern einer Anforderung |
| Integrationsadministrator: Webhooks | Ziel-URL, Authentifizierung, Trigger-Ereignisse, Aktivierung und Tests auf asynchrone Ergebnisse | Einreichung als abgeschlossene Mitgliedschaft behandeln |
| Autor oder Eigentümer des Inhalts: Schulungsdetails | Voraussetzungen für Inhalte und Instanzen für eine spätere Zuweisung oder Empfehlung | Benutzergruppenberechtigungen oder direkte Mitgliedschaftsverwaltung |

### Vorbereiten der Behandlung für asynchronen Abschluss

Wählen Sie als **Integrationsadministrator** **Webhooks > Webhook hinzufügen** aus. Konfigurieren Sie die Ziel-URL, die unterstützte Authentifizierungsmethode, die relevanten Triggerereignisse und **Aktivierungsstatus**. Verwenden Sie **Webhooks testen**, um die Listener-Konnektivität zu testen, schließen Sie dann eine echte Testkonto-Mitgliedschaftsanforderung ab und überprüfen Sie den Rückruf.

Die Abschlussereignisse sind:

- `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`
- `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`

Ein erfolgreicher Webhook-Verbindungstest ist kein Beweis dafür, dass ein bestimmter Mitgliedschaftsstapel abgeschlossen wurde. Siehe [Asynchronen Abschluss verfolgen](#track-asynchronous-completion).

## Authentifizierung, Regionen und Schreibsicherheit

### Testen in der Swagger-API-Referenz

Verwenden Sie die Ihrem Konto zugewiesene Region für Autorisierungs- und API-Anfragen. Über die nachstehenden Links können regionale Eintrittspunkte angegeben werden. gehen Sie nicht davon aus, dass Ihr Konto verschoben wird, wenn Sie eine andere Region auswählen, oder dass jede Region das gleiche Verhalten hat.

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [APAC-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Frankreich-API-Referenz öffnen](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Öffnen Sie die Referenz für die Kontoregion. Wählen Sie in **Rolle auswählen** **Teilnehmer** oder **Administrator** für den Vorgang aus, den Sie verwenden möchten.
2. Wählen Sie **Autorisieren** und autorisieren Sie das entsprechende Konto. Die Rollenauswahl ändert die angezeigte Referenz. Die Berechtigungen eines vorhandenen Tokens werden dadurch nicht geändert.
3. Erweitern Sie **Benutzergruppe**, öffnen Sie den Vorgang und geben Sie die erforderlichen Werte ein. Wenn Sie eine körpereigene Anforderung haben, verwenden Sie nach dem Ersetzen der Platzhalter-IDs und des Textes das eigenständige JSON-Beispiel.
4. Wählen Sie **Testen!**. Es sendet eine echte Anforderung und kann eine Gruppe ändern oder löschen oder ihre Mitgliedschaft ändern.
5. Inspect **Anforderungs-URL**, der generierte **Curl**-Wert, der HTTP-Status und die Antwort. Bestätigen Sie den regionalen Host und die genaue Methode/den genauen Pfad. Geben Sie niemals den generierten Curl-Wert oder die generierte Antwort frei, ohne Token, persönliche Informationen und sensible Gruppendaten zu entfernen.

Verwenden Sie ein Testkonto für Änderungen. US-Anfragebeispiele in diesem Leitfaden veranschaulichen den Pfad und die Form; Ersetzen Sie den Host, wenn Ihr Konto eine andere Region verwendet, und überprüfen Sie vor der Verwendung die Referenz dieser Region.

### Kopfzeilen

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Senden Sie bei Anfragen mit einer JSON-Instanz auch Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Die API-Referenz veröffentlicht diesen Medientyp für die Vorgänge in diesem Handbuch. Verwenden Sie die Kopfzeilen und die Körperform des Vorgangs, anstatt davon auszugehen, dass ein allgemeines JSON-Beispiel aus einer anderen API-Familie zutrifft.

### Datenschutz und sichere Änderungen

Gruppennamen und Mitgliedschaften können die Organisationsstruktur oder persönliche Informationen enthalten. Beschränken Sie Exporte und Protokolle auf genehmigte Zwecke. Es werden keine Administratortoken, vollständigen Mitgliederprofile, Webhook-Anmeldeinformationen oder Diagnoseanforderungsdetails gelegt.

Zeichnen Sie vor dem Schreiben die beabsichtigte Gruppe, die Benutzer und die Aktion in der Anwendung auf. Überprüfen Sie nach einem mehrdeutigen Timeout die Ergebnisse der Einreichung oder Mitgliedschaft, bevor Sie es erneut versuchen. Eine Korrelations-ID ist kein Versprechen der Vermeidung doppelter Anforderungen. Vermeiden Sie gleichzeitige Änderungen an derselben Gruppe, wenn Sie vorhersehbare Ergebnisse benötigen, und lesen Sie den endgültigen Status zurück.

Das Löschen einer Gruppe unterscheidet sich vom Löschen von Benutzern. Das Ändern der Gruppenmitgliedschaft unterscheidet sich von der Registrierung oder Aufhebung der Registrierung. Überprüfen Sie die Abhängigkeiten von nachgelagerten Katalogen, Empfehlungen, Zuweisungen und Berichten, bevor Sie eine Produktionspublikation ändern.

## Anforderungen, Seitenumbruch, Sortierung und Includes

### Körperformate

| Vorgang | Anforderungsformat | Tastenregel |
| --- | --- | --- |
| Gruppe erstellen | Flache JSON-Karte: `name`, optional `description`, erforderliches `data`-Array | Jede Identifizierung ist `{"type":"user","id":"48213"}`. Kein `attributes`-Wrapper |
| Gruppe aktualisieren | Flache JSON-Karte: `name` und/oder `description` | `data` nicht einschließen, auch nicht als leeres Array |
| Direkte Mitglieder hinzufügen/entfernen | JSON-Objekt mit einem `data`-Array | Dies schließt Anträge auf Mitgliedschaft im DELETE ein. |
| Asynchrone Mitglieder hinzufügen/entfernen | JSON-Objekt mit erforderlichem `data` und optionalem `metadata` | Die Übermittlung gibt `event_id` zurück. Endstatus ist getrennt |
| GET Operations- und DELETE-Gruppe | Keine Körperschaft | Veröffentlichten Pfad und Abfrageparameter verwenden |

Dieses Tag enthält keine reinen Abfrageschreibvorgänge oder PATCH-Vorgänge. PUT und beide Mitgliedschafts-DELETE-Operationen verdienen die gleichen Körpervorbereitungs- und -bestätigungsschritte wie die POST.

**API-Verweishinweis:** Das generierte Textmodell kann Felder im Ressourcenstil `id/type/attributes` anzeigen, selbst wenn im Beispiel ein flacher Textkörper verwendet wird. Verwenden Sie die operationsspezifischen Körper in dieser Anleitung. Eine `userGroup`-Antwort ist keine Nutzlast zum Erstellen oder Aktualisieren.

### Seitenumbruch und Sortierung

| Liste | Paginierung | Standard | Werte sortieren |
| --- | --- | --- | --- |
| Kontogruppen | Versatz | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Gruppensuche | Cursor | Kein anfänglicher Cursor; `page[limit]=10` | `name`, `-name` |
| Unmittelbare untergeordnete Gruppen | Versatz | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Benutzergruppen, beide unterstützte Rollen | Versatz | `page[offset]=0`, `page[limit]=10` | `name`, `-name` |

Die Standardsortierung ist `name`. Ein vorangestelltes Minuszeichen erfordert eine absteigende Reihenfolge. Ersetzen Sie keine Benutzer-API-ID-Sortierungen oder nicht unterstützte Sortierungen für Empfehlungsergebnisse.

Beginnen Sie mit einem klaren Aufruf und einer Seitengröße von 10. `links.next` folgen, wenn zurückgegeben, Konto, Benutzer, Rolle, Sortierung und Filter werden beibehalten. Offset-Listen können eine ganze Seite, gefolgt von einer leeren Seite, zurückgeben. Überprüfen Sie die Antwort-Metadaten und schützen Sie sich vor wiederholten Verknüpfungen. Änderungen während eines Scans können die Ergebnisse verschieben. nach Ressourcentyp und ID abstimmen, anstatt einen stabilen Snapshot anzunehmen.

Übergeben Sie für die Suche den zurückgegebenen Cursor innerhalb derselben Anfragesequenz. **Ein Cursor ist kein dauerhafter Synchronisierungs-Checkpoint, Löschungs-Feed oder ein exakt einmalig bearbeiteter Änderungsstream.** Starten Sie eine neue Sequenz für einen späteren Scan. Erstellen oder decodieren Sie keinen Suchcursor.

Der Pfad &quot;`filter.announcedGroupsOnly=true`&quot; des Teilnehmers ignoriert `page[offset]` und `page[limit]`: Gibt alle qualifizierenden Gruppen in einer Antwort zurück, und die Paging-Werte werden nur in den Antwort-Links angezeigt. Verwenden Sie diese gefilterte Antwort nicht als auslagerungsfähigen kontoweiten Export.

### Grenzwerte und zulässige Werte

| Element | Grenzwert oder Verhalten | Integrationsberatung |
| --- | --- | --- |
| Standardseitenformat | 10 | In den Beispielen wird diese tragbare Anfangsgröße beibehalten. |
| Seitengröße ohne `include` | Bis zu 100 für diese Listenvorgänge | In den Referenzbeschreibungen kann noch immer 10 angegeben werden. eine abgelehnte größere Anforderung bearbeiten und auf 10 reduzieren |
| Nicht leerer `include`-Abfragewert | Generischer Seitenverschluss 10; keine unterstützte Erweiterung in dieser Familie | `include` vollständig auslassen |
| `ids` in der Kontengruppenliste | Maximal 10 durch Kommas getrennte IDs | Seitenumbruch wird umgangen; IDs nicht mit Filtern für das Verhalten von tragbaren Geräten kombinieren |
| Erste Benutzer beim Erstellen | 1-100 verschiedene aktive Benutzer aus demselben Konto | Nicht die maximale Anzahl von Mitgliedern, die eine Gruppe enthalten kann |
| Asynchroner Benutzerstapel | Bis zu 20 Identifizierungen standardmäßig | Stapel innerhalb der dokumentierten 20-Benutzer-Größe halten |
| Asynchrone Metadaten | Bis zu 50 Einträge und 1.000 kombinierte Schlüssel-Wert-Zeichen als Standard | Verwenden von Zeichenfolgenschlüsseln und nicht vollständigen Zeichenfolgenwerten mit Platz für Korrelationsdaten |
| Aktive benutzerdefinierte Gruppen in einem Konto | Die Erstellung überprüft eine Obergrenze von 15.000. | Bitten Sie den Administrator, nicht verwendete benutzerdefinierte Gruppen zu überprüfen, bevor Sie eine weitere anfordern. |
| `filter.readOnly` | `true` oder `false` | Veröffentlicht in Konto- und Untergruppenlisten |
| `filter.states` | `Active` oder `Deleted` | Ein veröffentlichter Statusfilterwert; von der Schreibweise abhängig |
| `filter.announcedGroupsOnly` | Boolesche Wert, Standard `false` | Nur für Gruppenanfragen von Teilnehmern veröffentlicht |

Versatz und Grenzwerte müssen nicht negativ sein; bei normalen Anfragen einen positiven Grenzwert verwenden. Hier wird kein größtmöglicher Offset für die gesamte Familie veröffentlicht. Kopieren Sie nicht die Offset-Obergrenze der User API oder behandeln Sie das Fehlen einer veröffentlichten Obergrenze nicht als unbegrenzte Exportkapazität. Eine große No-Include-Seite löst keine explizite ID- oder Write-Body-Batchbeschränkung aus.

Fehlende numerische IDs können in den Listenergebnissen ausgelassen werden. Ungültige Identifizierungen, ungültige Abfragen, Berechtigungsfehler und nicht verfügbare Datensätze sind nicht austauschbar. Eine leere 200-Antwort weist nicht nach, dass ein bereitgestellter Katalog, ein bereitgestellter Benutzer oder jede angeforderte Gruppen-ID gültig war.

### Unterstützung nach Vorgang und Rolle einbeziehen

Kein Vorgang in diesem Tag veröffentlicht `include`. Die beiden Antwortmodelle haben keine erweiterbaren Beziehungen. Die Tabelle unterscheidet einen nicht unterstützten Vorgang von einem unterstützten Vorgang ohne Include-Unterstützung.

| Vorgang | Include-Unterstützung für Teilnehmer | Support für Admin Include |
| --- | --- | --- |
| `GET /userGroups` | Vorgang nicht unterstützt | Nicht unterstützt |
| `POST /userGroups` | Vorgang nicht unterstützt | Nicht unterstützt |
| `GET /userGroups/search` | Vorgang nicht unterstützt | Nicht unterstützt |
| `GET /userGroups/{id}` | Vorgang nicht unterstützt | Nicht unterstützt |
| `PUT /userGroups/{id}` | Vorgang nicht unterstützt | Nicht unterstützt |
| `DELETE /userGroups/{id}` | Vorgang nicht unterstützt | Nicht unterstützt |
| `POST /userGroups/{id}/users` | Vorgang nicht unterstützt | Nicht unterstützt |
| `DELETE /userGroups/{id}/users` | Vorgang nicht unterstützt | Nicht unterstützt |
| `POST /async/userGroups/{id}/users` | Vorgang nicht unterstützt | Nicht unterstützt |
| `DELETE /async/userGroups/{id}/users` | Vorgang nicht unterstützt | Nicht unterstützt |
| `GET /userGroups/{userGroupId}/userGroups` | Vorgang nicht unterstützt | Nicht unterstützt |
| `GET /users/{userId}/userGroups` | Nicht unterstützt, nur Self | Nicht unterstützt |

Ein unbekannter `include`-Wert kann ineffektiv sein, anstatt konsequent abgelehnt zu werden. Verlassen Sie sich nicht darauf, erwarten Sie ein `included`-Array, oder versuchen Sie, Gruppenmitglieder mithilfe eines erfundenen Include-Pfads abzurufen. Die Begrenzung der allgemeinen API-Include-Tiefe erstellt keinen gültigen Pfad für diese Ressourcen.

### Lesen Sie die genauen Antwortschlüssel

| Informationen | Einzelne Gruppe | Gruppenliste oder Suchliste |
| --- | --- | --- |
| Primäre Ressource | `data`-Objekt | Jeder Eintrag im `data`-Array |
| Ressourcenidentität | `data.type` und `data.id` | `data[index].type` und `data[index].id` |
| Normale Werte | `data.attributes` | `data[index].attributes` |
| Fortsetzung | Keine Anforderung für ausgelagerte Details | `links.next`, wenn vorhanden |
| Verknüpfungen mit verwandten Ressourcen | Keine veröffentlichten Beziehungen zu diesen Modellen | Keine veröffentlichten Beziehungen zu diesen Modellen |
| Erweiterte verwandte Objekte | Keine unterstützte `included`-Erweiterung | Keine unterstützte `included`-Erweiterung |

`userCount` ist ein Attribut, keine Benutzerliste. Das Array &quot;`data`&quot; eines Erstellungstextes wird eingegeben, keine Antwortbeziehung. Die asynchrone `metadata` gehört zum gesendeten Stapel, nicht zur Gruppenressource.

Bei der Verwaltung eines Ressourcenspeichers Ressourcen mit **(Typ, ID)** abgleichen. Ein Suchergebnis und eine ganze Gruppe können dieselbe ID haben, aber unterschiedliche Typen: `userGroupSearchResult` und `userGroup`. Überschreiben Sie nicht die gesamte Gruppe mit dem kleineren Suchdatensatz, nur weil die IDs übereinstimmen.

### Starten Sie sauber, und rufen Sie dann absichtlich weitere Informationen ab.

1. Rufen Sie den unterstützten Listen- oder Detailvorgang ohne `include` ab. Bestätigen Sie den Aufrufer, und lesen Sie die primären `type`, `id` und `attributes`.
2. Verwenden Sie für einen Suchtreffer die zurückgegebene Gruppen-ID im Gruppen-Detail-Vorgang des Administrators. Dies ist eine separate autorisierte Anforderung, keine Include-Erweiterung.
3. Verwenden Sie für sofortige untergeordnete Elemente den Endpunkt für untergeordnete Gruppen. Gehen Sie nicht davon aus, dass alle nachfolgenden Elemente zurückgegeben werden oder dass eine Gruppenbeziehung in JSON erstellt wird.
4. Verwenden Sie für effektive Mitglieder die separat dokumentierte Administrator-Benutzer-API &quot;`GET /userGroups/{userGroupId}/users`&quot;. Ein Teilnehmer kann einen Include nicht verwenden, um diesen reinen Administratorzugriff zu erhalten.
5. Wenn kein Attribut vorhanden ist, erstellen Sie keinen Standardwert, oder schließen Sie daraus, dass das zugrunde liegende Objekt nicht vorhanden ist. Behandeln Sie optionale und nicht verfügbare Werte, und lesen Sie die entsprechende autorisierte Ressource.

In dieser Familie gibt es keine verschachtelten Include-Pfade oder polymorphen Beziehungsmodelle. Der richtige Fortschritt ist eine klare Antwort, gefolgt von der entsprechenden unterstützten Anforderung, und kein tieferer, punktabgetrennter Include.

Administratoraufruf bereinigen:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Illustrative verkürzte Antwort:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

Lesen Sie den Gruppennamen aus `data.attributes.name`. Nichts in dieser Antwort ist eine `relationships.users`-Verknüpfung zum Erweitern. Ein fehlender `relationships`-Schlüssel bedeutet nicht, dass die Gruppe keine Mitglieder oder konfigurierte Abhängigkeiten hat.

## Ressourcenfeldreferenz

### Benutzergruppe

| JSON-Speicherort | Typ | Bedeutung und Vorbehalt |
| --- | --- | --- |
| `id` | Zeichenfolge | Rückgabegruppen-ID nicht durch einen Namen, eine E-Mail oder eine UUID ersetzen |
| `type` | Zeichenfolge | `userGroup` |
| `attributes.name` | Zeichenfolge | Gruppenname |
| `attributes.description` | Zeichenfolge | Gruppenbeschreibung; abwesend sein kann; gespeicherte Erstellung Fallback kann den Namen verwenden |
| `attributes.dateCreated` | Zeichenfolge | Erstellungszeitstempel im ISO 8601-Format, wenn zurückgegeben |
| `attributes.readOnly` | Boolesche Wert | Gibt an, ob die Gruppe schreibgeschützt ist. `false` allein stellt nicht fest, dass jeder Schreibvorgang zulässig ist. |
| `attributes.state` | Zeichenfolge | Veröffentlichte Werte `Active` und `Deleted` |
| `attributes.userCount` | Ganzzahl | Anzahl der Gruppenmitglieder, wenn angegeben; nicht die Liste der direkten Benutzer, ein Abschlusssignal oder eine Paginierungssumme |

Beide unterstützten Rollenverweise veröffentlichen dieselben Gruppenfelder, aber der Zugriff auf den Anrufer, die Auswahl und die Frage, ob Werte verfügbar sind, spielen immer noch eine Rolle. Gehen Sie nicht davon aus, dass jede Schreibantwort Status, Erstellungsdatum und Benutzeranzahl enthält. Die API-Referenzbezeichnungen &quot;`userCount`&quot; werden erzwungen. -Clients sollten ihre Abwesenheit weiterhin behandeln und nicht zum Nachweis verwenden, dass eine asynchrone Anforderung abgeschlossen wurde.

Nur die dokumentierten Felder zum Erstellen/Aktualisieren und die Mitgliedschaftsvorgänge sind schreibgeschützt. Antwortfelder wie `state`, `readOnly`, `dateCreated` und `userCount` sind keine allgemeine Aktualisierungsschnittstelle. Die Löschung verwendet einen eigenen Vorgang.

### Suchergebnis für Benutzergruppe

| JSON-Speicherort | Typ | Bedeutung und Vorbehalt |
| --- | --- | --- |
| `id` | Zeichenfolge | Gruppen-ID, die von der Suche zurückgegeben wird es für eine autorisierte Detailanfrage verwenden |
| `type` | Zeichenfolge | `userGroupSearchResult`, nicht `userGroup` |
| `attributes.name` | Zeichenfolge | Name des Suchergebnisses |
| `attributes.type` | Zeichenfolge | In der Referenz aufgeführt, jedoch nie in ein Suchergebnis eingetragen. Sie benötigen sie nicht oder leiten Sie Berechtigungen davon ab |

Die Suche gibt nicht die Beschreibung, den Status, die Bearbeitbarkeit, die Mitgliederanzahl oder die Beziehungen der gesamten Gruppe als garantierten Datensatz zurück. Lesen Sie die Gruppendetails, bevor Sie einen Schreibvorgang anbieten.

### Asynchrone Identifizierungen

Die sofortige asynchrone Antwort ist ein flaches Objekt mit `event_id`. Es ist kein Gruppenumschlag `data` vorhanden. Der Webhook verwendet `events[index].eventId` für die Ereigniskorrelation und `events[index].data.status` für das gemeldete Ergebnis. Das vollständige Navigationsbeispiel finden Sie unter [Verfolgen des asynchronen Abschlusses](#track-asynchronous-completion).

## Endpunkt 1

**GET /userGroups**

`GET /userGroups` ruft Gruppen für das Konto ab. Verwenden Sie sie, um eine Zielgruppe auszuwählen, den Status und die Bearbeitbarkeit zu überprüfen oder einen kleinen Satz bekannter Gruppen-IDs abzurufen. Es handelt sich nicht um einen Endpunkt für die Teilnehmererkennung.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:read` | Nicht veröffentlicht | Lese für kontenspezifische Gruppen |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Bedeutung und zulässige Werte |
| --- | --- | --- | --- |
| `page[offset]` | Abfrage/Ganzzahl | Optional / 0 | Startversatz nichtnegativ |
| `page[limit]` | Abfrage/Ganzzahl | Optional / 10 | Seitengröße zunächst 10 verwenden; siehe Hinweis zu No-Include-Limits |
| `ids` | Abfrage-/durch Kommas getrennte IDs | Optional | höchstens 10 Gruppen-IDs normale Seitenumbrüche werden nicht berücksichtigt, wenn |
| `sort` | Abfrage/Zeichenfolge | Optional / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Abfrage/Zeichenfolge | Optional | `true` für schreibgeschützte Gruppen; `false` für bearbeitbare Gruppen |
| `filter.states` | Abfrage/Zeichenfolge | Optional | `Active` oder `Deleted` |
| `catalogId` | Abfrage/Zeichenfolge | Optional | Auswahl auf Gruppen beschränken, die mit dem Katalog verknüpft sind |
| Anforderungstext | Ohne | Nicht zutreffend | JSON für diese GET nicht senden |

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Illustrative verkürzte Antwort von 200:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/userGroups?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "description": "Learners included in the safety onboarding cohort",
        "dateCreated": "2026-01-15T09:00:00.000Z",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Gefilterter Aufruf für aktive bearbeitbare Gruppen:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?filter.readOnly=false&filter.states=Active&sort=name&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Known-ID-Aufruf, getrennt von Filterung und Paging:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?ids=73120,73121
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Seitenumbruch, Sortierung und Include

Verwenden Sie das Offset-Paging für eine normale Liste, und folgen Sie `links.next`, wenn vorhanden. Die Standardsortierung ist der aufsteigende Name. Sortierungen nach Erstellungsdatum werden ebenfalls unterstützt. Anforderungen mit `ids` umgehen das normale Paging. Es wird keine Erweiterung &quot;`include`&quot; unterstützt.

**Hinweis zur Parameterkombination:** Filter können umgangen werden, wenn `ids` angegeben wird. Verlassen Sie sich nicht auf `ids` in Kombination mit `catalogId`, `filter.readOnly` oder `filter.states`, um Ihre Auswahl zu erzwingen. Verwenden Sie eine Suche nur nach IDs, und überprüfen Sie zurückgegebene Attribute, oder führen Sie eine separate gefilterte Anforderung durch. Filter sind keine Autorisierungsgrenze.

### Fehler, Einschränkungen und Bestätigung

- Zu viele IDs, eine ungültige Seitengröße, negative Paging-Werte und nicht unterstützte Sortier-/Filterwerte sind Anfragefehler. Siehe [Abfrage- und Paginierungsfehler](#query-and-pagination-errors).
- Eine gültige numerische ID ohne eine entsprechende Kontengruppe kann im Ergebnis einer IDs ausgelassen werden. Vergleich der angeforderten IDs mit den zurückgegebenen IDs behandeln eine Teilliste nicht als Beweis dafür, dass alle gefunden wurden.
- Eine leere kataloggefilterte Liste ist kein Beweis dafür, dass die Katalog-ID gültig war. Bestätigen Sie den Katalog separat.
- Ohne `filter.states` enthält die Liste Gruppen im Status &quot;Gelöscht&quot;. Geben Sie `filter.states=Active` an, wenn Ihr Workflow aktive Gruppen erfordert.
- Eine Gruppenanzahl ist keine Liste direkter Mitglieder. Verwenden Sie die zugehörige Benutzer-API, wenn Sie effektive Mitglieder benötigen.

1. **Entwickler:** bestätigt die genauen Parameter, Werte, Seitengröße und Rolle; nur nach Korrektur einer ungültigen Anforderung erneut versuchen.
2. **Administrator:** überprüft **Benutzer > Benutzergruppen** und die Konfiguration **Intern freigeben** des ausgewählten Katalogs, wenn `catalogId` verwendet wird.
3. **Integrationsadministrator:** überprüft Anwendungsberechtigungen, wenn die Anforderung nicht autorisiert ist. Ein Autor kann keinen Gruppenlesezugriff gewähren.

## Endpunkt 2

**POST /userGroups**

`POST /userGroups` erstellt eine bearbeitbare benutzerdefinierte Gruppe mit einer anfänglichen Liste direkter Benutzer. Es wird keine automatisch generierte Gruppe erstellt und die vollständigen Regelkriterien der Benutzeroberfläche werden nicht akzeptiert.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | Nicht veröffentlicht | Erstellen einer benutzerdefinierten Kontogruppe |

### Parameter und Textfelder

| Parameter oder Feld | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| Anforderungstext | JSON-Objekt | Erforderlich | flaches Objekt; Kein `attributes`-Wrapper |
| `name` | Text/Zeichenfolge | Erforderlich | Nicht leerer Gruppenname |
| `description` | Text/Zeichenfolge | Optional | Beschreibung Gespeicherte Beschreibung kann auf den Namen zurückgreifen. |
| `data` | Haupttext/Array | Erforderlich | 1-100 verschiedene Benutzer-Identifizierungen |
| `data[index].type` | Text/Zeichenfolge | Erforderlich | Genau `user` |
| `data[index].id` | Text/Zeichenfolge | Erforderlich | Numerische ID eines ACTIVE-Benutzers im selben Konto |
| Pfad- oder Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Fügen Sie keine Gruppen-ID, Status oder Regeldefinition hinzu. |

### Zu ersetzende Voraussetzungen und Werte

1. **Integrationsadministrator:** bestätigt, dass die Anwendung über Administratorschreibberechtigungen und ein autorisiertes Token für das beabsichtigte Konto verfügt.
2. **Administrator:** bestätigt, dass die Benutzer im selben Konto AKTIV sind. Wählen Sie eindeutige IDs aus und bestätigen Sie, dass im Konto Platz für eine andere aktive benutzerdefinierte Gruppe ist.
3. Ersetzen Sie `48213` und `48214` durch diese Benutzer-IDs. Ersetzen Sie den Beispielnamen und die Beschreibung durch die beabsichtigten Gruppendetails.
4. Überprüfen Sie die Zielgruppe, bevor Sie die Anforderung senden. Durch diesen Vorgang wird eine neue Gruppe erstellt. ein Name ist kein bestätigter doppelter Anforderungsschlüssel.

Methode und Pfad:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Eigenständiges JSON-Gehäuse:

```json
{
  "name": "Safety cohort",
  "description": "Learners included in the safety onboarding cohort",
  "data": [
    {
      "type": "user",
      "id": "48213"
    },
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

### Antwort und Bestätigung

Der Erfolg ist **201 erstellt**, mit einer `userGroup`-Ressource. Die erstellte Gruppen-ID wird von ALM zurückgegeben. wählen Sie sie nicht aus oder verwenden Sie die unten stehende Beispielgruppen-ID erneut.

Illustrative verkürzte Antwort:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "readOnly": false
    }
  }
}
```

1. Zeichnen Sie die zurückgegebenen `data.id` auf, und bestätigen Sie `data.type=userGroup`.
2. Lesen Sie `GET /userGroups/{id}` mithilfe dieser zurückgegebenen ID und eines autorisierten Administrator-Lesetokens. Bestätigen Sie den gespeicherten Namen, die Beschreibung, den Status und die Bearbeitbarkeit.
3. Bestätigen Sie gültige Mitglieder über die zugehörige Benutzer-API oder **Administrator > Benutzer > Benutzergruppen** und die **Nein-Nummer der Gruppe. des Eintrags &quot;People**&quot;. Wenn eine separate Mitgliedschaftsansicht nicht aktualisiert wurde, überprüfen Sie sie erneut, bevor Sie doppelte Erstellungsanforderungen senden.

Das Limit für den Erstbenutzer ist kein ständiges Limit für die Gruppengröße. Die Gruppe wird als bearbeitbar und benutzerdefiniert erstellt. `state`, `readOnly`, `dateCreated`, `userCount`, Gruppenkriterien und untergeordnete Gruppen sind keine vom Aufrufer gesteuerten Erstellungsfelder. Eine Schreibreaktion muss nicht jedes Feld enthalten, das ein späterer Detaillesevorgang zurückgibt.

### Seitenumbruch, Sortierung und Include

Gilt nicht für die Erstellung. Es ist kein `include`-Parameter oder eine Nur-Abfrage-Variante dieser Anforderung vorhanden.

### Fehler und Vorbehalte

Die Anwesenheit des Namens und die ursprüngliche Liste werden überprüft, bevor die Berechtigung für eine Benutzermitgliedschaft besteht. Die Identifizierungen müssen einen Typ und eine ID enthalten, `type=user` verwenden, 100 Einträge beibehalten, numerische Zeichenfolgen-IDs verwenden und die Anzahl der ACTIVE-Benutzer mit demselben Konto auf die angeforderte Anzahl auflösen. Doppelte IDs können daher bei der Überprüfung der Benutzeranzahl fehlschlagen.

Siehe [Erstellungsfehler](#creation-errors) und [Haupttext- und Identifizierung-Fehler](#body-and-identifier-errors). Die genauen maximalen Längen für Namen/Beschreibungen und eine Richtlinie für doppelte Namen sind hier nicht angegeben. keine Eindeutigkeits- oder Deduplizierungsgarantie um sie herum aufbauen.

**API-Referenzhinweis:** Der Verweis kann HTTP 200 auflisten und die erforderliche Einschränkung für den Erstbenutzer auslassen. Bereiten Sie sich auf die 201-Reaktion vor und verwenden Sie den obigen flachen Körper, einschließlich der erforderlichen Benutzer.

## Endpunkt 3

**GET /userGroups/search**

`GET /userGroups/search` ruft leichte Gruppenname-Suchergebnisse ab. Verwenden Sie es für einen Auswahlfluss für Administratoren, und lesen Sie dann die Details der ausgewählten Gruppe, bevor Sie Maßnahmen ergreifen.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:read` | Nicht veröffentlicht | Kontengruppensuche |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Bedeutung und zulässige Werte |
| --- | --- | --- | --- |
| `page[cursor]` | Abfrage/Zeichenfolge | Optional | Zurückgegebener Fortsetzungscursor; bei der ersten Anforderung weglassen |
| `page[limit]` | Abfrage/Ganzzahl | Optional / 10 | Seitengröße erst 10 verwenden |
| `nameStartsWith` | Abfrage/Zeichenfolge | Optional | Text, nach dem in Gruppennamen gesucht wird |
| `sort` | Abfrage/Zeichenfolge | Optional / `name` | `name` oder `-name` |
| Anforderungstext | Ohne | Nicht zutreffend | Kein JSON-Gremium |

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/search?nameStartsWith=Safety&page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Illustrative verkürzte Antwort von 200:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroupSearchResult",
      "attributes": {
        "name": "Safety cohort"
      }
    }
  ]
}
```

Eine nachfolgende Detailanforderung verwendet die zurückgegebene Gruppen-ID:

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Seitenumbruch, Sortierung und Include

Die Suche verwendet **Cursor-Seitenumbruch**, nicht `page[offset]`. Folgen Sie `links.next`, wenn vorhanden, oder kopieren Sie den zurückgegebenen Cursor genau in dieselbe Suchanforderung. Lassen Sie Abfrage, Rolle, Konto, Seitengröße und Sortierung während der Fortsetzung unverändert. Es wird keine Include-Erweiterung unterstützt.

Der Parameter hat den Namen &quot;`nameStartsWith`&quot;, während der Verweis die Namenseinschränkung beschreibt. Präfix-, Groß- und Kleinschreibung, Tokenisierung und Unterzeichenfolgenübereinstimmung sollten nicht angenommen werden. Inspect hat Namen zurückgegeben und die Suchbegriffe getestet, die Ihre Anwendung im Zielkonto benötigt. Diese Suche ist keine Prüfung der Eindeutigkeit des genauen Namens.

### Fehler, Einschränkungen und Bestätigung

- Behandeln Sie ungültige Grenzwerte und Sortierwerte wie in [Abfrage- und Paginierungsfehler](#query-and-pagination-errors) beschrieben.
- Lassen Sie einen zurückgegebenen Cursor intakt. Der genaue Fehlertext für den ungültigen/abgelaufenen Cursor ist hier nicht angegeben. die Suche neu starten, wenn die Fortsetzung nicht mehr verwendbar ist.
- Für ein Suchergebnis sind weder `attributes.type` noch vollständige Gruppenmetadaten erforderlich. Lesen Sie stattdessen die ausgewählte Gruppe.
- Ein Suchtreffer ist kein Beweis dafür, dass die Gruppe aktiv, bearbeitbar, ausgefüllt oder für den vorgeschlagenen Schreibvorgang zulässig ist.
- Such- und Gruppendetailergebnisse sollten nicht als atomare Momentaufnahme behandelt werden.

1. **Entwickler:** überprüft die Abfrage und die zurückgegebenen Namen, behält den richtigen Cursor bei und liest die ausgewählte Gruppen-ID separat.
2. **Administrator:** bestätigt die Gruppe in **Benutzer > Benutzergruppen**, wenn ein Ergebnis fehlt, veraltet, gelöscht oder für den beabsichtigten Workflow nicht geeignet ist.
3. **Integrationsadministrator:** überprüft die Leseberechtigung des Administrators der Anwendung auf nicht autorisierte Anforderungen. Ändern Sie die Gruppenregeln nicht, um einen fehlerhaften Cursor zu reparieren.

## Endpunkt 4

**GET /userGroups/{id}**

`GET /userGroups/{id}` ruft eine Gruppe im Kontokontext des Administrators ab. Verwenden Sie sie, um die Gruppenmetadaten vor oder nach einem Schreibvorgang zu bestätigen.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt, einschließlich der eigenen Gruppen eines Teilnehmers |
| Administration | `admin:read` | Nicht veröffentlicht | Kontogruppendetail |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Gruppen-ID, die von ALM für das Konto zurückgegeben wurde |
| Anforderungstext | Ohne | Nicht zutreffend | Kein JSON-Gremium |
| Abfrageparameter | Keine für diesen Vorgang veröffentlicht | Nicht zutreffend | Kein Paging, Sortieren oder Einschließen von Erweiterungen |

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Illustrative verkürzte Antwort von 200:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "dateCreated": "2026-01-15T09:00:00.000Z",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

### Seitenumbruch, Sortierung und Include

Gilt nicht für diesen Lesevorgang für eine einzelne Ressource. Eine Zählung ist keine eingebettete Elementliste. Verwenden Sie den Endpunkt der untergeordneten Gruppe für sofortige untergeordnete Elemente und die zugehörige Benutzer-API für effektive Elemente. Hier gibt es keine Include-Pfade.

### Fehler, Einschränkungen und Bestätigung

Eine fehlende oder eine andere numerische Gruppen-ID für ein Konto führt zu einem Fehler, bei dem das Objekt nicht gefunden wurde. Normalerweise wird **400** mit `code=OBJECT_DOESNT_EXIST` und dem Titel `Object doesn't exist` als HTTP-Adresse verwendet. Gehen Sie nicht von HTTP 404 aus. Siehe [Fehler wegen Gruppenbestehens und -status](#group-existence-and-state-errors).

Eine lesbare Gruppe kann weiterhin gelöscht oder schreibgeschützt sein. Die Lesbarkeit autorisiert keine Änderungen an Metadaten, kein Löschen von Gruppen oder keine direkten Mitgliedschaftsänderungen. Bestätigen Sie das genaue Ziel vor dem Schreiben und überprüfen Sie es nach einer mehrdeutigen Antwort erneut.

1. **Entwickler:** verwenden die zurückgegebene Gruppen-ID unverändert und das richtige Regionalkonto. Unterscheiden Sie ein fehlendes Objekt von missgestaltetem Identifizierung-Text.
2. **Administrator:** Suchen Sie die Gruppe in **Benutzer > Benutzergruppen** und bestätigen Sie ihren Status und ihre Eignung für den Vorgang.
3. **Integrationsadministrator:** Korrigieren Sie die Kontoautorisierung der Anwendung oder die Leseberechtigung, wenn erforderlich. Ein Autor kann den Gruppenzugriff nicht überschreiben.

## Endpunkt 5

**PUT /userGroups/{id}**

`PUT /userGroups/{id}` ändert den Namen und/oder die Beschreibung einer bearbeitbaren benutzerdefinierten Gruppe. Es ersetzt nicht die Mitgliedschaft und ist keine allgemeine Aktualisierung aller Felder, die von einer gelesenen Gruppe zurückgegeben werden.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | Nicht veröffentlicht | Bearbeitbare benutzerdefinierte Gruppen, die nicht gelöscht werden |

### Parameter und Textfelder

| Parameter oder Feld | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Zielgruppen-ID |
| Anforderungstext | JSON-Objekt | Erforderlich | Flaches Objekt, das die zu ändernden unterstützten Felder enthält |
| `name` | Text/Zeichenfolge | Optional | Neuer nicht leerer Name, falls angegeben |
| `description` | Text/Zeichenfolge | Optional | Neue Beschreibung; nicht auf Null oder leeren Text angewiesen sind, um ihn zu löschen |
| `data` | Text | Nicht zulässig, wenn keine | Die Mitgliedschaft muss die dedizierten Hinzufügen/Entfernen-Vorgänge verwenden. |
| Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Kein Seitenumbruch, Sortieren oder Einschließen von Erweiterungen |

### Zu ersetzende Voraussetzungen und Werte

1. **Administrator:** liest die Gruppe und bestätigt, dass es sich um eine bearbeitbare benutzerdefinierte Gruppe im richtigen Konto handelt, nicht um &quot;Gelöscht&quot;. Überprüfen Sie **Benutzer > Benutzergruppen**, wenn Sie sich nicht sicher sind.
2. **Integrationsadministrator:** bestätigt die Schreibberechtigung des Administrators für die Anwendung. Ein Lesezuschuss reicht für diese Anforderung nicht aus.
3. Ersetzen Sie `73120` durch die beabsichtigte Gruppen-ID. Ersetzen Sie den Beispielnamen/die Beispielbeschreibung durch genehmigte Werte. Senden Sie mindestens einen unterstützten Wert, den Sie ändern möchten.
4. Fügen Sie im Textkörper keinen `id`- oder `type`-Wrapper, keine Mitgliedschaftsdaten, keine Kriterien, keinen Status oder keine Zähler ein.

Methode und Pfad:

```http
PUT https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Eigenständiges JSON-Gehäuse:

```json
{
  "name": "Safety cohort - West",
  "description": "Learners included in the western region safety cohort"
}
```

### Antwort und Bestätigung

Der Erfolg ist **200 OK** mit einer Gruppenressource. Illustrative verkürzte Antwort:

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort - West",
      "description": "Learners included in the western region safety cohort",
      "readOnly": false
    }
  }
}
```

1. Bestätigen Sie, dass die Antwort &quot;`data.id`&quot; der Pfadgruppen-ID entspricht.
2. Lesen Sie &quot;`GET /userGroups/73120`&quot; mit der Leseberechtigung des Administrators und bestätigen Sie die gespeicherten Werte.
3. Bitten Sie den Administrator, den Namen und die Beschreibung der Gruppe unter **Benutzer > Benutzergruppen** zu überprüfen, wenn das angezeigte Ergebnis unterschiedlich ist.

Ausgelassene Felder bleiben unverändert. Keine oder leere Beschreibung ist kein zuverlässiger Löschvorgang. Ein leeres Objekt ist keine sinnvolle Änderungsanforderung und kann die Gruppe unverändert lassen. Verwenden Sie nicht eine 200-Antwort allein als Nachweis dafür, dass ein nicht unterstütztes Feld angewendet wurde.

### Seitenumbruch, Sortierung und Include

Nicht zutreffend. Dieser Vorgang veröffentlicht keine `include`. Folgen Sie einer autorisierten GET, um das Ergebnis zu bestätigen.

### Fehler und Vorbehalte

Ein nicht vollständiges `data`-Feld wird vor der Statusprüfung der vorhandenen Gruppe abgelehnt, selbst wenn `data` `[]` ist. Ein angegebener leerer Name wird abgelehnt. Für die Gruppenüberprüfung sind dann eine vorhandene Gruppe, ein nicht gelöschter Status, Bearbeitbarkeit und ein benutzerdefinierter Gruppentyp erforderlich.

Siehe [Haupttext- und Identifizierung-Fehler](#body-and-identifier-errors) und [Gruppenexistenz- und -statusfehler](#group-existence-and-state-errors). Wenn in einer Antwort der Gruppentyp &quot;`HIGHER`&quot; erwähnt wird, wählen Sie eine unterstützte benutzerdefinierte Gruppe aus. Dies ist kein zu sendendes Feld oder eine Rolle, die Sie erteilen können.

Die Admin-Benutzeroberfläche kann darüber hinaus die Regelbearbeitung unterstützen. Verwenden Sie diese Benutzeroberfläche, wenn Sie Änderungen an Einschluss-/Ausschlusskriterien benötigen. Erfinden Sie keine PATCH-Route und konvertieren Sie diesen PUT-Body nicht in eine Nutzlast im User API-Stil.

## Endpunkt 6

**DELETE /userGroups/{id}**

`DELETE /userGroups/{id}` löscht eine bearbeitbare benutzerdefinierte Gruppe, indem ihr Status in &quot;Gelöscht&quot; geändert wird. Hierbei handelt es sich um Gruppen-Lebenszyklusmanagement, nicht um das Löschen von Benutzern oder das Bereinigen von Benutzerdaten.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | Nicht veröffentlicht | Bearbeitbare benutzerdefinierte Gruppen, die nicht bereits gelöscht wurden |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Zu löschende Gruppe |
| Anforderungstext | Ohne | Nicht zutreffend | **Kein Text** |
| Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Kein Paging, Sortieren oder Einschließen |

### Zu ersetzende Voraussetzungen und Werte

1. **Administrator:** bestätigt den Zweck, den aktuellen Status und die Bearbeitbarkeit der Gruppe in **Benutzer > Benutzergruppen**. Überprüfen Sie die Freigabe abhängiger Kataloge, Empfehlungen, Aufgaben und Berichte, bevor Sie die Zielgruppe löschen.
2. **Integrationsadministrator:** bestätigt die Schreibberechtigung des Administrators und die korrekte Kontoautorisierung.
3. Ersetzen Sie `73120` durch die Gruppen-ID, und holen Sie die Genehmigung des entsprechenden Operators ein. Verwenden Sie diese Anforderung nicht, um ausgewählte Mitglieder zu entfernen.

Anforderung, mit **keinem Text**:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Erfolgsantwort:

```http
HTTP/1.1 204 No Content
```

### Bestätigung

1. 204 ohne Körper als Erfolg behandeln; versuchen Sie nicht, ein Gruppen-JSON-Objekt daraus zu analysieren.
2. Lesen Sie die Details der Gruppe oder rufen Sie gelöschte Gruppen mit einer Leseanforderung eines autorisierten Administrators ab, um ihren Status zu bestätigen.
3. Bitten Sie den Administrator, das beabsichtigte Ergebnis in **Benutzer > Benutzergruppen** zu bestätigen und die betroffene Downstream-Konfiguration zu überprüfen. Gehen Sie nicht davon aus, dass bei der Löschung jede vorherige Registrierung oder Zuweisung rückgängig gemacht wurde.

### Seitenumbruch, Sortierung und Include

Nicht zutreffend. Es gibt keine zu erweiternde Antwortressource und keine `include`-Unterstützung.

### Fehler und Vorbehalte

Die Gruppe muss im Konto vorhanden, noch nicht gelöscht sein, editierbar sein und eine unterstützte benutzerdefinierte Gruppe sein. Wiederholter Löschvorgang kann den Fehler Gelöschte Gruppe anstelle eines weiteren 204-Fehlers zurückgeben. Überprüfen Sie den Status nach einer unsicheren Antwort, bevor Sie es erneut versuchen.

Siehe [Fehler wegen Gruppenbestehens und -status](#group-existence-and-state-errors). Die API-Referenz kann HTTP 200 auflisten. die hier angezeigte Antwort auf inhaltslose 204-Meldungen zu bearbeiten. In dieser Familie wird kein Wiederherstellungsvorgang veröffentlicht. Entwerfen Sie daher kein Rollback, das einfach `state=Active` schreibt.

## Endpunkt 7

**POST /userGroups/{id}/users**

`POST /userGroups/{id}/users` fügt den direkten Einschlüssen der Gruppe vorhandene Benutzer hinzu. Verwenden Sie es für kleine, interaktive Änderungen an Verwaltungsabonnements. Es fügt keine weitere Gruppe als untergeordnetes Element hinzu und ersetzt keine Einbeziehungs-/Ausschlussregeln.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | Nicht veröffentlicht | Vorhandene bearbeitbare, nicht gelöschte Gruppen |

### Parameter und Textfelder

| Parameter oder Feld | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Zielgruppen-ID |
| Anforderungstext | JSON-Objekt | Erforderlich | Enthält ein nicht leeres `data`-Array |
| `data` | Haupttext/Array | Erforderlich | Identifizierungen für Benutzerressourcen unterschiedliche IDs verwenden |
| `data[index].type` | Text/Zeichenfolge | Erforderlich | Genau `user` |
| `data[index].id` | Text/Zeichenfolge | Erforderlich | Numerische ID eines gültigen Benutzers im Konto |
| Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Kein Seitenumbruch, Sortieren oder Einschließen |

### Zu ersetzende Voraussetzungen und Werte

1. **Administrator:** überprüfen die direkten Einschlüsse und Ausschlüsse der Zielgruppe in **Benutzer > Benutzergruppen**. Die Gruppe muss bearbeitbar sein und darf nicht gelöscht werden.
2. Bestätigen Sie, dass die Benutzerdatensätze gültig und im Konto verfügbar sind. Das Hinzufügen weist gelöschte Benutzer zurück. Verwenden Sie keine E-Mail-Adressen oder UUIDs als IDs.
3. **Integrationsadministrator:** bestätigt die Schreibberechtigung des Administrators.
4. Ersetzen Sie `73120` durch die Gruppen-ID und `48215` durch den hinzuzufügenden Benutzer. Senden Sie keinen Benutzer, der bereits explizit als direktes Mitglied enthalten ist, über diesen synchronen Vorgang.

Methode und Pfad:

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Eigenständiges JSON-Gehäuse:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

Erfolgsantwort:

```http
HTTP/1.1 204 No Content
```

### Bestätigung

1. Akzeptieren Sie eine 204-Antwort, ohne zu versuchen, JSON zu analysieren.
2. Lesen Sie effektive Mitglieder über die zugehörige Benutzer-API &quot;`GET /userGroups/{userGroupId}/users`&quot;, oder öffnen Sie &quot;**Benutzer&quot; > &quot;Benutzergruppen&quot;**, und wählen Sie die **Nein&quot; der Gruppe aus. des Eintrags &quot;People**&quot;.
3. Wenn der Benutzer nicht angezeigt wird, bitten Sie den Administrator, die Einbeziehungs- und Ausschlussregeln der Gruppe zu überprüfen. Eine direkte Einbindung darf nicht verwendet werden, um zu versprechen, dass ein konfigurierter Ausschluss überschrieben wurde.
4. Überprüfen Sie nach einer Zeitüberschreitung die Mitgliedschaft, bevor Sie die POST wiederholen. Die synchrone API kann einen Benutzer ablehnen, der bereits direkt enthalten ist.

### Seitenumbruch, Sortierung und Include

Gilt nicht für den Schreibvorgang. Es wird kein `include` unterstützt. Ein für die Bestätigung verwendeter Lesevorgang hat einen eigenen Seitenumbruch, der befolgt werden muss, um den Benutzer zu finden.

### Fehler und Vorbehalte

Überprüfungen der Körperstruktur und des Typs der Identifizierung können fehlschlagen, bevor Existenz-/Zustandsprüfungen für Gruppen durchgeführt werden. Die Gruppe und die Benutzer müssen dann gültig sein, die Liste muss nicht leer sein und alle angegebenen Benutzerdatensätze müssen auflösbar sein. Das synchrone Hinzufügen weist bereits direkt eingeschlossene IDs mit `INVALID_EXISTENT_USERIDS` und gelöschte Benutzer mit `INVALID_UNPORCESSABLE_USER` zurück. Behalten Sie diese exakten Identifizierungen bei, wenn Sie einen Fehler behandeln.

Siehe [Haupttext- und Identifizierung-Fehler](#body-and-identifier-errors), [Gruppenexistenz- und -statusfehler](#group-existence-and-state-errors) und [Mitgliedschaftsfehler](#membership-errors).

Hier ist keine Stapelobergrenze für synchrone Mitgliedschaft angegeben. Kopieren Sie nicht das Erstellungslimit von 100 oder das asynchrone Limit von 20 als garantiertes Synchronisierungslimit. Nutzen Sie kleine getestete Anfragen oder den dokumentierten asynchronen Batch-Workflow. Die Referenz kann HTTP 200 auflisten; erfolgreiche synchrone Addition ergibt keinen Inhalt 204.

## Endpunkt 8

**DELETE /userGroups/{id}/users**

`DELETE /userGroups/{id}/users` entfernt Benutzer aus den direkten Einschlüssen der Gruppe. Es handelt sich nicht um einen Delete-User-Vorgang und es wird keine Ausschlussregel für Benutzer erstellt, die über eingeschlossene Gruppen geerbt werden.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | Nicht veröffentlicht | Vorhandene bearbeitbare, nicht gelöschte Gruppen mit den angegebenen direkten Benutzern |

### Parameter und Textfelder

| Parameter oder Feld | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Zielgruppen-ID |
| Anforderungstext | JSON-Objekt | Erforderlich | DELETE **benötigt einen body** für diesen Mitgliedschaftsvorgang. |
| `data` | Haupttext/Array | Erforderlich | Nicht leere Liste der zu entfernenden direkten Identifizierungen des Benutzers |
| `data[index].type` | Text/Zeichenfolge | Erforderlich | Genau `user` |
| `data[index].id` | Text/Zeichenfolge | Erforderlich | Numerische Benutzer-ID auflösen und direkt einbeziehen |
| Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Kein Seitenumbruch, Sortieren oder Einschließen |

### Zu ersetzende Voraussetzungen und Werte

1. **Administrator:** überprüft die Gruppe in **Benutzer > Benutzergruppen**. Vergewissern Sie sich, dass jeder angeforderte Benutzer direkt einbezogen wird und nicht nur ein effektives Mitglied über eine untergeordnete oder andere eingeschlossene Gruppe.
2. Stellen Sie sicher, dass beim Entfernen keine Gruppen ohne direkte Benutzer und ohne enthaltene Gruppen verbleiben. Wenn die gesamte Zielgruppe nicht mehr benötigt wird, sollten Sie den separaten Arbeitsablauf zum Löschen von Gruppen überprüfen, anstatt den letzten direkten Benutzer zu entfernen.
3. **Integrationsadministrator:** bestätigt die Schreibberechtigung des Administrators und stellt sicher, dass jeder Proxy/Client die Textkörper der DELETE-Anforderung beibehält.
4. Ersetzen Sie `73120` durch die Gruppen-ID und `48215` durch einen direkt zu entfernenden Benutzer. Die verbleibenden Benutzer/Gruppen müssen die nicht leeren Anforderungen der Gruppe erfüllen.

Methode und Pfad:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Eigenständiges JSON-Gehäuse:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

Erfolgsantwort:

```http
HTTP/1.1 204 No Content
```

### Bestätigung

1. Behandlung von 204 ohne Reaktionskörper als erfolgreiche Aktualisierung der direkten Inklusion.
2. Bitten Sie den Administrator, die direkten Benutzer und effektiven Mitglieder der Gruppe zu überprüfen oder die zugehörige Benutzer-API zu verwenden, um eine effektive Mitgliedschaft zu lesen.
3. Wenn der Benutzer weiterhin ein effektives Mitglied ist, überprüfen Sie die enthaltenen Gruppen und andere anwendbare Kriterien. Entfernen Sie nicht wiederholt dieselbe direkte ID, um zu versuchen, die geerbte Mitgliedschaft zu überschreiben.
4. Für eine erforderliche Ausnahme muss der Administrator die unterstützte Benutzeroberfläche für Gruppenregeln verwenden und die Ausnahmen überprüfen. Erstellen Sie keine Ausschlussnutzlast für diese API.

### Seitenumbruch, Sortierung und Include

Gilt nicht für den Schreibvorgang. Es wird keine Erweiterung &quot;`include`&quot; unterstützt. Folgen Sie der Bestätigung lesen Sie den eigenen Seitenumbruch.

### Fehler und Vorbehalte

Häufige Fehler sind ein leeres oder fehlerhaft formatiertes `data`-Array, ungültige/nicht verfügbare IDs, eine fehlende/gelöschte/schreibgeschützte Gruppe, Benutzer, die nicht in der direkten Liste enthalten sind, und das Entfernen, durch das eine schreibgeschützte Direktgruppe leer würde. Siehe [Fehler bei der Mitgliedschaft](#membership-errors).

Der synchrone Vorgang kann IDs ablehnen, die bei direkten Einschlüssen fehlen, selbst wenn sie in einer effektiven Mitgliedschaft angezeigt werden. Sie kann auch eine wiederholte Entfernung ablehnen. gehen nicht davon aus, dass jede DELETE-Anforderung ein ideempotent no-op ist. Die ACTIVE-only-Initial-User-Regel von Creation ist keine allgemeine Anweisung für jede Entfernungsprüfung.

Eine synchrone Stapelobergrenze ist hier nicht angegeben. Verwenden Sie kleine Anforderungen, die für Ihr Konto getestet wurden, und verwenden Sie den asynchronen Vorgang, wenn sein Stapel-/Ergebnismodell zur Integration passt. Die API-Referenz kann HTTP 200 auflisten. erfolgreiche synchrone Entfernung ergibt 204 ohne Körper.

## Endpunkt 9

**POST /async/userGroups/{id}/users**

`POST /async/userGroups/{id}/users` sendet einen Batch, der Benutzer asynchron zu direkten Einschlüssen hinzufügt. Verwenden Sie sie, wenn Ihre Integration die Übermittlung verfolgen und auf ein separates Abschlussergebnis warten kann.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | 500 Anfragen pro Stunde | Zusätzliches Abonnement für eine bearbeitbare, nicht gelöschte Gruppe einreichen |

### Parameter und Textfelder

| Parameter oder Feld | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Zielgruppen-ID |
| Anforderungstext | JSON-Objekt | Erforderlich | Erforderlich `data` und optional `metadata` |
| `data` | Haupttext/Array | Erforderlich | 1-20 Identifizierungen für Benutzer; unterschiedliche IDs verwenden |
| `data[index].type` | Text/Zeichenfolge | Erforderlich | Genau `user` |
| `data[index].id` | Text/Zeichenfolge | Erforderlich | Numerische ID eines gültigen Kontobenutzers; Hinzufügen lehnt gelöschte Benutzer ab |
| `metadata` | Körper/Objekt | Optional | Korrelationsinformationen; Standardmäßig bis zu 50 Einträge und 1.000 kombinierte Schlüssel-Wert-Zeichen |
| `metadata.event_id` | Haupttext/nicht leere Zeichenfolge | Optionale/generierte UUID | Identifizierung der Aufruferkorrelation, wenn sie als nicht leere Zeichenfolge bereitgestellt wird |
| Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Kein Seitenumbruch, Sortieren oder Einschließen |

Verwenden Sie Metadatenwerte ohne vollständige Zeichenfolge. Nicht-Zeichenfolgenwerte können in Zeichenfolgen konvertiert werden, und fehlerhafte/nicht-objektspezifische Metadaten sind keine unterstützte Möglichkeit, den Anwendungsstatus beizubehalten. Die Standardeinstellungen für den Benutzerstapel und die Metadaten können den Einstellungen für den Kontodienst unterliegen. nicht größer als die dokumentierten 20 Benutzer.

### Zu ersetzende Voraussetzungen und Werte

1. **Administrator:** bestätigt, dass die Zielgruppe bearbeitbar und nicht gelöscht ist, überprüft die Kriterien und bestätigt die Benutzer-IDs im Konto.
2. **Integrationsadministrator:** bestätigt die Schreibberechtigung des Administrators und konfiguriert den Webhook für den Abschluss des Hinzufügens, bevor asynchrone Ergebnisse verwendet werden.
3. **Entwickler:** behält die beabsichtigte Gruppen-, Aktion-, Benutzer- und Korrelations-ID bei, bevor die Anforderung gesendet wird.
4. Ersetzen Sie `73120` und `48215` durch die beabsichtigten IDs. Ersetzen Sie die UUID und den Wert &quot;`sourceSystem`&quot; des Dummy durch Ihre eigenen, nicht vertraulichen Korrelationsinformationen, oder lassen Sie &quot;`metadata`&quot; aus, damit ALM die Identifizierung generieren kann.

Methode und Pfad:

```http
POST https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Eigenständiges JSON-Gehäuse:

```json
{
  "metadata": {
    "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Sofortige Antwort und Bestätigung

Eine erläuternde **200 OK**-Übermittlungsantwort:

```json
{
  "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20"
}
```

1. Zeichnen Sie den zurückgegebenen `event_id` auf. Es handelt sich nicht um eine `userGroup`-Ressource, eine Jobs-API-ID oder einen Nachweis der abgeschlossenen Mitgliedschaft.
2. Warten Sie auf `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`, und korrelieren Sie `eventId` mit dieser Übermittlung.
3. Inspect meldet den Status. Behandeln Sie einen Fehler, ohne den Stapel als abgeschlossen zu markieren.
4. Bestätigen Sie die endgültige effektive Mitgliedschaft über die zugehörige Benutzer-API oder die Admin-Benutzeroberfläche, wenn der Arbeitsablauf dies erfordert. Folgen Sie dem [Arbeitsablauf für den asynchronen Abschluss](#track-asynchronous-completion).

### Seitenumbruch, Sortierung und Include

Nicht zutreffend. Teilen Sie größere geplante Änderungen in separate Stapel mit bis zu 20 Benutzern auf und verfolgen Sie jeden Stapel einzeln. Es ist keine `include`-Erweiterung oder garantierte Stapelfertigstellungsreihenfolge vorhanden, die hier beschrieben wird.

### Fehler und Vorbehalte

Ungültige Textkörperstruktur, ungültige Benutzer und Fehler bei Gruppenstatus/Bearbeitbarkeit können eine Anforderung vor der Übermittlung ablehnen. Die Batchgrößenüberprüfung und die Metadatenüberprüfung können HTTP 400 mit `Model size exceeded`, `Metadata counts exceeded` oder `Metadata size exceeded` zurückgeben. Siehe [Validierungsfehler für asynchrone Anforderungen](#async-request-validation-errors).

Im Gegensatz zum synchronen Hinzufügen weist das asynchrone Hinzufügen die Anforderung nicht allein deshalb zurück, weil sich eine ID bereits in direkten Einschlüssen befindet. Dies ist keine allgemeine Garantie für doppelte Anforderungen. Die Wiederverwendung von `event_id` ist kein dokumentierter Idempotenzmechanismus, und das Senden überlappender Add/Remove-Änderungen kann die Interpretation der Ergebnisse erschweren.

Nach der Annahme kann sich die Gruppe vor der Verarbeitung ändern. Ein späteres Ergebnis von &quot;Gelöscht&quot;, &quot;Schreibgeschützt&quot; und &quot;Fehlende Gruppe&quot; ist ein Abschlussfehler und kein Widerspruch zu einer erfolgreichen Übermittlung. Versuchen Sie nicht, eine unsichere Übermittlung blind zu wiederholen.

## Endpunkt 10

**DELETE /async/userGroups/{id}/users**

`DELETE /async/userGroups/{id}/users` sendet das Entfernen von Benutzern aus direkten Einschlüssen. Die Form des Körpers entspricht der asynchronen Addition, aber die Aktion und das Abschlussereignis unterscheiden sich.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:write` | 500 Anfragen pro Stunde | Entfernen von Einschlüssen für eine bearbeitbare, nicht gelöschte Gruppe einreichen |

### Parameter und Textfelder

| Parameter oder Feld | Speicherort/Typ | Erforderlich/Standard | Bedeutung |
| --- | --- | --- | --- |
| `id` | Pfad/Zeichenfolge | Erforderlich | Zielgruppen-ID |
| Anforderungstext | JSON-Objekt | Erforderlich | DELETE **erfordert einen Textkörper** |
| `data` | Haupttext/Array | Erforderlich | 1-20 Identifizierungen für Benutzer; unterschiedliche IDs verwenden |
| `data[index].type` | Text/Zeichenfolge | Erforderlich | Genau `user` |
| `data[index].id` | Text/Zeichenfolge | Erforderlich | Numerische Benutzer-ID, die im Konto aufgelöst wird |
| `metadata` | Körper/Objekt | Optional | Bis zu 50 Einträge und standardmäßig 1.000 kombinierte Schlüssel-Wert-Zeichen; Verwenden von nicht-linearen Zeichenfolgen |
| `metadata.event_id` | Haupttext/nicht leere Zeichenfolge | Optionale/generierte UUID | Identifizierung der Anruferkorrelation |
| Abfrageparameter | Keine veröffentlicht | Nicht zutreffend | Kein Seitenumbruch, Sortieren oder Einschließen |

### Zu ersetzende Voraussetzungen und Werte

1. **Administrator:** bestätigt die beabsichtigte direkte Entfernung und überprüft, ob Benutzer über eingeschlossene Gruppen Mitglieder bleiben. Stellen Sie sicher, dass die beabsichtigte endgültige Gruppe keine leere reine Direktgruppe ist.
2. **Integrationsadministrator:** bestätigt die Schreibberechtigung des Administrators, das Beendigungsereignis für das Entfernen, die Listener-Authentifizierung und die Beibehaltung der DELETE-Body des HTTP-Clients/Proxys.
3. **Entwickler:** zeichnet diese Entfernung als eigenen Stapel mit einer eindeutigen Korrelations-ID auf. Verwenden Sie die zusätzliche Beispiel-ID nicht erneut für eine andere Aktion in Ihrem Tracking-System.
4. Ersetzen Sie `73120`, `48215`, die Dummy-UUID und die Bezeichnung des Quellsystems. Die Anforderungsbeispiele belegen nicht, dass der Beispielbenutzer ein entfernbares Mitglied einer echten Gruppe ist.

Methode und Pfad:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Eigenständiges JSON-Gehäuse:

```json
{
  "metadata": {
    "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Sofortige Antwort und Bestätigung

Illustrative **200 OK**-Übermittlungsantwort:

```json
{
  "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439"
}
```

1. Datensatz &quot;`event_id`&quot; wurde übermittelt, nicht abgeschlossen.
2. Warten Sie auf `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`, und überprüfen Sie die entsprechende Korrelations-ID und den entsprechenden Status.
3. Bestätigen Sie bei Bedarf die direkten und effektiven Ergebnisse der Mitgliedschaft. Ein Benutzer kann über andere eingeschlossene Gruppen oder Kriterien ein effektives Mitglied bleiben.
4. Wenn beim Entfernen eine Nur-Direkt-Gruppe leer bleibt, verarbeiten Sie den Abschlussfehler. Gehen Sie nicht davon aus, dass ein akzeptierter Stapel auf die Einschränkungen des endgültigen Status der Gruppe verzichtet hat.

### Seitenumbruch, Sortierung und Include

Nicht zutreffend. Jeder Stapel hat seine eigene Identifizierung und sein eigenes Ergebnis. Es wird keine Erweiterung &quot;`include`&quot; unterstützt.

### Fehler und Vorbehalte

Die freigegebenen Anforderungsprüfungen und die asynchronen Batch-/Metadatenbeschränkungen gelten weiterhin. Das aktuelle Verhalten von &quot;Direkte Mitgliedschaft&quot; und &quot;Endgültige leere Gruppe&quot; unterscheidet sich vom synchronen Entfernen: Eine Entfernung kann ohne synchrone `USERS_NOT_EXIST_IN_GROUP`-Überprüfung akzeptiert werden, und während der Verarbeitung kann ein Problem mit einer endgültigen leeren Gruppe gemeldet werden.

Verwenden Sie [Fehler bei der Validierung von Async-Anforderungen](#async-request-validation-errors) für sofortige HTTP-Fehler und [Fehler bei der Async-Beendigung](#async-completion-failures) für spätere Ergebnisse. Erstellen Sie keinen falschen Erfolg, wenn kein sofortiger synchroner Mitgliedschaftsfehler vorliegt. Diese API löscht den Benutzer nicht und erstellt keine Ausschlussregel.

## Endpunkt 11

**GET /userGroups/{userGroupId}/userGroups**

`GET /userGroups/{userGroupId}/userGroups` ruft unmittelbare untergeordnete Gruppen einer Gruppe ab. Verwenden Sie diese Option, um eine Ebene der Gruppenkomposition zu überprüfen. Es gibt nicht alle nachfolgenden Elemente rekursiv zurück und es wird keine untergeordnete Gruppe hinzugefügt oder entfernt.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | Keine für diesen Vorgang | Nicht zutreffend | Nicht unterstützt |
| Administration | `admin:read` | Nicht veröffentlicht | Übergeordnete und untergeordnete Gruppe mit Kontobereich lesen |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Bedeutung und zulässige Werte |
| --- | --- | --- | --- |
| `userGroupId` | Pfad/Zeichenfolge | Erforderlich | ID der übergeordneten Gruppe |
| `page[offset]` | Abfrage/Ganzzahl | Optional / 0 | Startversatz nichtnegativ |
| `page[limit]` | Abfrage/Ganzzahl | Optional / 10 | Seitengröße erst 10 verwenden |
| `sort` | Abfrage/Zeichenfolge | Optional / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Abfrage/Zeichenfolge | Optional | `true` oder `false` |
| `filter.states` | Abfrage/Zeichenfolge | Optional | `Active` oder `Deleted` |
| `catalogId` | Abfrage/Zeichenfolge | Optional | Untergeordnete Gruppenauswahl auf die angegebene Katalogzuordnung beschränken |
| Anforderungstext | Ohne | Nicht zutreffend | Kein JSON-Gremium |

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73130/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Illustrative verkürzte Antwort von 200:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active"
      }
    }
  ]
}
```

Hier ist `73130` das übergeordnete Element und `73120` ein zurückgegebenes untergeordnetes Element. Die Liste ist keine Antworthülle, die das übergeordnete Element, gefolgt von allen nachfolgenden Elementen, enthält.

### Seitenumbruch, Sortierung und Include

Verwenden Sie das Offset-Paging und die vier veröffentlichten Sortierwerte. Hier wird kein `ids`-Parameter oder keine `include`-Erweiterung veröffentlicht. jeweils eine Ebene filtern; folgen Sie jedem relevanten untergeordneten Element nur dann separat, wenn Ihr Arbeitsablauf eine andere Ebene benötigt. Verfolgen Sie besuchte IDs und vermeiden Sie, mehrere Verweise als unterschiedliche Gruppen zu behandeln.

### Fehler, Einschränkungen und Bestätigung

Ein ungültiges/fehlendes numerisches übergeordnetes Element erzeugt HTTP 400 mit `Bad request. Check url, params and headers` und Quellinformationen `Invalid userGroupId`. Ein vorhandenes übergeordnetes Element ohne entsprechende untergeordnete Elemente kann eine leere Liste mit dem Wert 200 erstellen. Diese Ergebnisse haben unterschiedliche Bedeutungen.

Siehe [Abfrage- und Paginierungsfehler](#query-and-pagination-errors) und [Fehler wegen Gruppenbestehens und -status](#group-existence-and-state-errors). Ein leeres, kataloggefiltertes Ergebnis validiert den Katalog nicht unabhängig. Es gibt keine implizite Garantie für reine aktive Kinder. den Zustandsfilter dafür bereitstellen.

1. **Entwickler:** überprüft die übergeordnete ID, die Filter und das Paging und unterscheidet eine Ebene von rekursivem Traversal.
2. **Administrator:** überprüft die übergeordneten und die enthaltenen Gruppen in **Benutzer > Benutzergruppen**. Überprüfen Sie die Katalogfreigabe separat, wenn sie nach Katalog Filterung wird.
3. **Integrationsadministrator:** überprüft die Leseberechtigung des Administrators auf nicht autorisierte Anforderungen. Versuchen Sie nicht, ein ungültiges übergeordnetes Element zu reparieren, indem Sie eine Teilnehmer-ID angeben.

## Endpunkt 12

**GET /users/{userId}/userGroups**

`GET /users/{userId}/userGroups` ruft Gruppen für den Pfadbenutzer ab. Dies ist der einzige Teilnehmervorgang in diesem Tag. Es listet Gruppenressourcen auf, nicht die anderen Personen in diesen Gruppen.

| Kontext | Berechtigung | Veröffentlichte Rate | Verfügbarkeit |
| --- | --- | --- | --- |
| Teilnehmer | `learner:read` | 15 Anfragen pro Minute | Nur authentifizierte Benutzer-ID des Teilnehmers |
| Administration | `admin:read` | Nicht veröffentlicht | Zielbenutzer im Kontokontext |

### Parameter

| Parameter | Speicherort/Typ | Erforderlich/Standard | Verfügbar für | Bedeutung und zulässige Werte |
| --- | --- | --- | --- | --- |
| `userId` | Pfad/Zeichenfolge | Erforderlich | Teilnehmer/Administrator | Der Teilnehmer muss die ID des authentifizierten Benutzers verwenden. Administrator wählt Ziel aus |
| `page[offset]` | Abfrage/Ganzzahl | Optional / 0 | Teilnehmer/Administrator | Startversatz für die ordentliche Mitgliederliste |
| `page[limit]` | Abfrage/Ganzzahl | Optional / 10 | Teilnehmer/Administrator | Seitengröße für die normale Mitgliedschaftsliste |
| `sort` | Abfrage/Zeichenfolge | Optional / `name` | Teilnehmer/Administrator | `name` oder `-name` |
| `filter.announcedGroupsOnly` | Abfrage/boolean | Optional / `false` | Nur Teilnehmer | Qualifizierende Gruppen für Empfehlungen und Ankündigungen auswählen |
| Anforderungstext | Ohne | Nicht zutreffend | Teilnehmer/Administrator | Kein JSON-Gremium |

### Anforderung und Antwort eines sauberen Teilnehmers

Verwenden Sie `48213` nur, wenn es durch die eigene ID des authentifizierten Teilnehmers ersetzt wurde.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Illustrative verkürzte Antwort von 200:

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Administratoranforderung für einen autorisierten Zielbenutzer:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filter für Teilnehmerempfehlung/Ankündigung

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?filter.announcedGroupsOnly=true&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Dieser Filter ist schmaler als alle Ankündigungszielgruppen. Es wählt Gruppen aus, die mit qualifizierten **Empfehlungs**-Ankündigungen für den Teilnehmer verknüpft sind, wobei die Gruppennamenanzeige aktiviert ist und ein anwendbares Live-/geplantes Zeitfenster angezeigt wird. Eine Benachrichtigungs-, Mastertitel- oder E-Mail-Zielgruppe allein reicht nicht aus.

Der Administrator sollte **Ankündigungen** und die im Konto verfügbaren Zielgruppen, den Veröffentlichungs-/Zeitplan und die Sichtbarkeitseinstellung für den Gruppennamen überprüfen. Die genauen UI-Beschriftungen für diese Sichtbarkeitseinstellung können variieren. interpretieren diesen Parameter nicht als Möglichkeit, eine Gruppe anzukündigen.

### Seitenumbruch, Sortierung und Include

Normale Mitgliedschaftslisten verwenden Offset-Paging mit `name` oder `-name`. Der Pfad zur reinen Teilnehmerankündigung (`filter.announcedGroupsOnly=true`) ignoriert Offset und Limit, obwohl Paging-Parameter für den Vorgang aufgelistet sind. Erhöhen Sie den Versatz nicht wiederholt, um das Spezialergebnis zu paginieren, und verwenden Sie es nicht als vollständigen Export.

Keine Include-Erweiterung wird für beide Rollen unterstützt. `filter.announcedGroupsOnly` ist kein Administratorparameter. gehen nicht davon aus, dass ein Admin-Token die Teilnehmer-gefilterte Ansicht bereitstellt. Im Administratorpfad sollte dies weggelassen werden.

### Fehler, Einschränkungen und Bestätigung

Ein Teilnehmer, der einen anderen Benutzer als Ziel hat, erhält HTTP 400 `User mismatch`. Verwenden Sie die tatsächliche authentifizierte Identität, kein Administrator-Token, um den Teilnehmerfilter zu imitieren. Siehe [Authentifizierungs- und Kontextfehler](#authentication-and-context-errors).

Ein nicht vorhandenes numerisches Administratorziel kann eine leere Liste anstelle eines Fehlers &quot;Objekt nicht gefunden&quot; erzeugen. Bestätigen Sie die Benutzeridentität separat, bevor Sie feststellen, dass ein echter Benutzer keine Gruppen hat. Die Verfügbarkeit von Gruppenstatus und Attributen muss ebenfalls überprüft werden. Diese Liste ist keine Karte zur Bearbeitung einer direkten Mitgliedschaft.

1. **Entwickler:** bestätigt den tatsächlichen Benutzer, das Konto und die Rolle des Tokens; Verwenden Sie die eigene ID des Teilnehmers für Teilnehmeranfragen und das unterstützte Paging für gewöhnliche Lesevorgänge.
2. **Administrator:** bestätigt die Benutzer- und Gruppenmitgliedschaft in **Benutzer** und **Benutzer > Benutzergruppen**. Überprüfen Sie für den Teilnehmerfilter die Konfiguration, den Zeitplan und die Zielgruppe der qualifizierenden Empfehlungen.
3. **Integrationsadministrator:** bestätigt die korrekte Leseerteilung. Ein Autor kann den Zugriff auf die Gruppen eines anderen Teilnehmers nicht gewähren.

## Asynchrone Beendigung verfolgen

### Einreichung und Abschluss sind getrennt

Unterscheiden Sie diese Status in Ihrer Anwendung: vorbereitet, übermittelt, erfolgreich abgeschlossen, fehlgeschlagen und Ergebnis unbekannt. Ein Timeout ist nicht mit einem fehlgeschlagenen Vorgang identisch, und eine sofortige Antwort vom Typ 200 `event_id` ist keine abgeschlossene Mitgliedschaftsänderung.

1. **Entwickler:** zeichnet vor dem Senden die beabsichtigte Gruppen-ID, die Aktion zum Hinzufügen/Entfernen, die genauen Benutzer-IDs, die Korrelations-ID und den Quellsystem-Batchverweis auf.
2. Senden Sie den unterstützten POST- oder DELETE-Text und zeichnen Sie die zurückgegebenen `event_id` auf. Eine nicht leere Zeichenfolge &quot;`metadata.event_id`&quot; wird wiederverwendet. Andernfalls generiert ALM eine UUID.
3. Erhalten Sie den entsprechenden Abschluss-Webhook über den konfigurierten Listener des Integrationsadministrators. Authentifizieren und validieren Sie den Rückruf mithilfe der konfigurierten Webhook-Methode.
4. Abgleichen des Rückrufs mit dem gesendeten Stapel mithilfe von `events[index].eventId` oder den Metadaten der Echoanfrage überprüfen Sie auch den Namen und das Konto des erwarteten Vorgangsereignisses.
5. Inspect gibt den gemeldeten Status für jedes Ereignis einzeln an. Behalten Sie das Ergebnis und alle Fehlerdetails bei der übermittelten Anforderung bei.
6. Bestätigen Sie die effektive Mitgliedschaft mit einem paginierten autorisierten Lesezugriff oder bei Bedarf über die Admin-Benutzeroberfläche. Eine Zählung allein gibt nicht an, dass der bestimmte Benutzer hinzugefügt oder entfernt wurde.
7. Untersuchen Sie ein unbekanntes oder fehlgeschlagenes Ergebnis, bevor Sie sich überschneidende oder doppelte Änderungen senden. Für diese Ereignis-IDs ist kein dokumentierter Jobs-API-Abrufvorgang vorhanden.

### Erfolgreiches Rückrufbeispiel

Das Beispiel ist anschaulich und verkürzt. Behandeln Sie die Beispiel-UUID oder die Konto-ID nicht als eine echte Übermittlung. Ein Webhook kann mehrere Ereignisse enthalten.

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:05:00.000Z",
      "eventInfo": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "data": {
        "status": "SUCCESS",
        "request": {
          "metadata": {
            "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        }
      }
    }
  ]
}
```

Eine fehlgeschlagene Fertigstellung verwendet denselben Umschlag. `data.status` ist `FAILURE`, und das Ereignis fügt `data.message` und ein `data.error`-Objekt mit einem `errorCode` und einem `description` hinzu:

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:07:00.000Z",
      "eventInfo": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "data": {
        "status": "FAILURE",
        "message": "User group is read only",
        "request": {
          "metadata": {
            "event_id": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        },
        "error": {
          "errorCode": "USER_GROUP_READ_ONLY",
          "description": "User group is read only"
        }
      }
    }
  ]
}
```

### Exakte Rückrufschlüssel

| JSON-Pfad | Bedeutung |
| --- | --- |
| `accountId` | Mit dem Rückruf verknüpftes Konto |
| `events` | Array behandelt jedes Ereignis, nicht nur das erste |
| `events[index].eventId` | Korrelation mit `event_id` des übermittelten Stapels |
| `events[index].eventName` | Abschlussereignis beim Hinzufügen oder Entfernen |
| `events[index].timestamp` | gemeldete Ereigniszeit; keine zugesagte Bearbeitungsfrist |
| `events[index].eventInfo` | Korrelationsinformationen, wenn zurückgegeben |
| `events[index].data.status` | Gemeldetes Ergebnis: `SUCCESS` oder `FAILURE` |
| `events[index].data.message` | Fehlermeldung; nur vorhanden, wenn der Status &quot;`FAILURE`&quot; lautet |
| `events[index].data.error.errorCode` | Fehlercode, nur bei Fehler vorhanden: `USER_GROUP_NOT_FOUND`, `USER_GROUP_DELETED`, `USER_GROUP_READ_ONLY`, `GROUP_CANNOT_BE_EMPTY`, `UPDATE_FAILED` oder `INTERNAL_ERROR` |
| `events[index].data.error.description` | Fehlertext, nur bei Fehler vorhanden. Für `INTERNAL_ERROR` kann sie eine technische Nachricht enthalten. |
| `events[index].data.request.metadata.event_id` | Echoed-Korrelationswert |
| `events[index].data.request.data` | Gesendetes Feld für die Identifizierung des Benutzers |

Der Schlangenfall &quot;`event_id`&quot; der sofortigen Antwort unterscheidet sich vom Kamelfall &quot;`eventId`&quot; des Ereignishüllkurses. Die Gruppen-ID ist kein Ersatz für die beiden. Bewahren Sie Ihre eigene Gruppen-/Aktionszuordnung mit dem übermittelten Stapel auf, da der Hauptteil der wiedergegebenen Mitgliedschaft die Pfadgruppe nicht identifizieren muss.

Verwenden Sie String-Metadaten, wenn die genauen Roundtripping-Werte von Bedeutung sind. Metadatenwerte können in Zeichenfolgen normalisiert und eine generierte Korrelations-ID hinzugefügt werden. stellen keine unveränderten willkürlichen JSON-Metadaten von Byte zu Byte sicher.

### Fehlschläge, Wiederholungsversuche und endgültige Mitgliedschaft

Eine Gruppe kann nach der Übermittlung fehlen, gelöscht oder schreibgeschützt werden. Das Entfernen kann auch fehlschlagen, weil die endgültige Nur-Direkt-Gruppe leer wäre. Behandeln Sie einen gemeldeten Abschlussfehler getrennt von sofortigen HTTP-Validierungsfehlern. Wenn ALM den gesamten Stapel nicht anwenden kann, versucht es jeden Benutzer einzeln erneut und meldet die einzelnen Ergebnisse. Behandeln Sie daher jedes Ereignis und jedes `data.status` einzeln.

Ein wiederholtes Ereignis darf nicht dazu führen, dass der Verbraucher den gleichen externen Nebeneffekt zweimal anwendet. Verwalte deine eigenen Aufzeichnungen zur Ereignisverarbeitung. Diese verbraucherseitige Behandlung von Duplikaten unterscheidet sich von der erneuten Übermittlung einer API-Anforderung: Vom Aufrufer bereitgestelltes `event_id` stellt keine serverseitige Idempotenz fest.

Ziehen Sie keine Garantie für die Abschlusszeit aus der Ratenbegrenzung oder den Beispiel-Zeitstempeln hervor. Wenn kein Ergebnis eingeht, überprüft der **Integrationsadministrator** die Webhook-Aktivierung, die Triggerauswahl, die Authentifizierung und die Listener-Konnektivität. Der **Administrator** überprüft den aktuellen Status und die effektive Mitgliedschaft der Gruppe. Der **Entwickler** korreliert die gespeicherte Anforderung und Antwort, bevor er entscheidet, ob eine andere Anforderung geeignet ist.

## Fehlerbehebung

Verwenden Sie den HTTP-Status, den zurückgegebenen Titel, die optionale Fehler-Identifizierung und die verfügbaren Quellinformationen gemeinsam. Gehen Sie nicht davon aus, dass jede fehlgeschlagene Anforderung HTTP 404 zurückgibt, jeder interne Fehlertitel HTTP 500 ist oder jede Antwort denselben JSON-Hüllkurve verwendet.

Das Fehlermodell des API-Verweises kann `meta.error` und `meta.detail` anzeigen. API-Fehler können stattdessen `status`, `title`, `errorId`, `code` und `source.info` der obersten Ebene zurückgeben. Nicht jedes Feld ist vorhanden. Gateway-Antworten und Downstream-Fehler können weiter voneinander abweichen. Behandeln Sie einen 204-Erfolg als keinen Körper, nicht als ungültiges JSON.

Validierungsnamen in den Tabellen helfen bei der Identifizierung von Bedingungen. Es handelt sich um **keine Zusage, dass alle Namen in`code`** angezeigt werden. Einige Bedingungen geben eine `errorId` zurück, andere nur einen Titel und Quellinformationen. Behalten Sie die exakte Schreibweise in Nachrichten bei, einschließlich `INVALID_UNPORCESSABLE_USER`.

Illustrativer verkürzter Fehler &quot;Fehlendes Objekt&quot;:

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "73199"
  }
}
```

Illustrativer Fehler bei schreibgeschützter Gruppe beim Schreiben:

```json
{
  "status": "BAD_REQUEST",
  "errorId": "READ_ONLY_USERGROUP",
  "title": "Error",
  "source": {
    "info": "UserGroup is read only"
  }
}
```

Eine Antwort kann zusätzliche Diagnosedetails enthalten. Entfernen Sie Geheimnisse, persönliche Informationen und den Kontext einer Diagnoseanforderung, bevor Sie sie freigeben. Veröffentlichen Sie keine vollständigen Fehlerantworten, die vertrauliche Anforderungs-URLs oder Kontodaten legt.

Anforderungsprüfungen sind kein Versprechen einer universellen Fehlerordnung. Generische Prüfungen können IDs und Seitenumbrüche vor der Rolle oder den zulässigen Werten überprüfen. Texteinbindung kann früher fehlschlagen. Die Analyse der Identifizierung der Mitgliedschaft kann fehlschlagen, bevor der Existenz-/Zustandsfehler der Gruppe gemeldet wird. Korrigieren Sie den zurückgegebenen Fehler und bewerten Sie dann das nächste Ergebnis erneut. Ziehen Sie niemals die Autorisierung ab, aus der der Fehler zuerst erscheint.

### Authentifizierungs- und Kontextfehler

| Bedingung | HTTP und Identifizierung | Titel oder Nachricht | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Fehlendes, abgelaufenes, falsch formatiertes oder falsch formatiertes Bearer-Token für falsche Region | Üblicherweise 401; Gateway-Body/-Status kann variieren | Authentifizierungsfehler; Die genaue Gateway-Hüllkurve ist hier nicht festgelegt. | &#x200B;1. **Entwickler:** überprüft den regionalen Host und überprüft, ob der Autorisierungsheader das beabsichtigte Trägertoken enthält, ohne es zu protokollieren. 2. **Integrationsadministrator:** überprüft die registrierte Anwendung und ihre Autorisierung für das beabsichtigte Konto. die Autorisierung bei Bedarf über den unterstützten OAuth-Flow verlängern. 3. **Entwickler:** wiederholen einen zulässigen Lesevorgang vor dem Schreiben. Es gibt keine Änderungen in der Gruppen- oder Autoren-Benutzeroberfläche, die ein falsch formatiertes oder abgelaufenes Token reparieren. |
| Die effektive Rolle unterstützt den Vorgang nicht. | 401; `UNAUTHORIZED_ACCESS` | `Unauthorized Access` | &#x200B;1. **Entwickler:** vergleichen den Vorgang mit der Rollenmatrix; Ein Teilnehmer-Token aktiviert keine Administratorvorgänge. 2. **Integrationsadministrator:** überprüft **Anwendungen**, die angeforderten Bereiche und die autorisierte Rolle/das autorisierte Konto. 3. **Entwickler:** Rufen Sie das entsprechende autorisierte Token ab, oder wählen Sie einen unterstützten Teilnehmervorgang aus. Wenn Sie nur die Swagger-Rollenauswahl ändern, wird kein Zugriff gewährt. |
| Die erforderliche Anwendungsberechtigung fehlt. | Autorisierungsfehler; häufig 401 oder Gateway-spezifisch | Inspect die tatsächliche Antwort; nicht jede Ebene gibt einen eindeutigen Code für fehlende Bereiche zurück | &#x200B;1. **Entwickler:** bestätigt, dass für den Vorgang `admin:read`, `admin:write` oder `learner:read` erforderlich sind. 2. **Integrationsadministrator:** Überprüfen Sie **Anwendungen** und korrigieren Sie die Erteilung/Autorisierung über den genehmigten Prozess. 3. **Entwickler:** Erneuter Test mit den neuen effektiven Berechtigungen; Ein Autor oder eine Bearbeitung einer Gruppenmitgliedschaft kann den Zuschuss nicht umgehen. |
| Teilnehmer richtet sich auf die Gruppen eines anderen Benutzers | 400; `USER_MISMATCH` | `User mismatch` | &#x200B;1. **Entwickler:** vergleicht die Pfad-ID mit der ID des authentifizierten Teilnehmers. 2. **Integrationsadministrator:** bestätigt das Konto und den Benutzerkontext des Tokens, wenn die Identität nicht erwartet wird. 3. **Entwickler:** verwenden den Selbstzugriff oder einen genehmigten Administrator-Workflow. Administrator oder Autor nicht auffordern, Gruppenregeln zu ändern, um den reinen Selbstzugriff zu umgehen. |

### Abfrage- und Paginierungsfehler

| Bedingung | HTTP und Identifizierung | Titel- oder Quellinformationen | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Mehr als 10 `ids` in der Kontogruppenliste | 400; `BAD_REQUEST` | Titel `Bad request. Check url, params and headers`; Informationen `Max number of ids that can be passed at a time is 10` | &#x200B;1. **Entwickler:** zählen alle durch Kommas getrennten Einträge, einschließlich Wiederholungen, und teilen sich in Stapeln von maximal 10 auf. 2. **Entwickler:** entfernen Paging und Filter aus der Suche mit der bekannten ID und stimmen zurückgegebene IDs ab. 3. Keine Benutzeroberflächeneinstellung für Administrator, Autor oder Integrations-Admin ist eine dokumentierte Möglichkeit, dieses Batch-Kontingent zu erhöhen. |
| Das Seitenlimit überschreitet den geltenden Höchstwert. | 400; `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` Quellinformationen können das entsprechende Maximum enthalten, z. B. `100` oder `10` | &#x200B;1. **Entwickler:** lässt nicht unterstützte `include` aus und reduziert `page[limit]` auf 10. 2. **Entwickler:** überprüft, ob eine größere Größe ohne Einbeziehung für diese Liste geeignet ist, und behält diese Größe während der Fortsetzung bei. 3. Keine Änderung der Gruppen- oder Autoren-Benutzeroberfläche repariert die Anforderung. bitten Sie den **Integrationsadministrator**, den Support nur dann zu koordinieren, wenn die dokumentierte kleine Anforderung weiterhin fehlschlägt. |
| Negativer Versatz oder Grenzwert | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers` | &#x200B;1. **Entwickler:** verwenden Offset 0 oder höher und eine positive Seitengröße. 2. **Entwickler:** setzt den Seitenumbruch für eine geänderte Abfrage zurück, anstatt einen Cursor oder eine Identifizierung zu entfernen. 3. Für eine Korrektur des numerischen Formats ist keine Änderung der Benutzeroberfläche des Administrators, Autors oder Integrationsadministrators erforderlich. |
| Nicht-Ganzzahl oder falsch formatierter Abfragewert | 400; Die genaue Bindungs-/Validierungsantwort kann variieren. | Kann `Generic Error. Check your input.` oder einen Titel im Anforderungsformat zurückgeben | &#x200B;1. **Entwickler:** sendet Ganzzahlen-Paging-Werte und gültige Boolesche Wert-/Zeichenfolgenparameterformulare. 2. **Entwickler:** vergleicht die Rechtschreibung und Codierung mit der Tabelle des Vorgangs und versucht es mit einer sauberen Anforderung erneut. 3. Es gibt keine Korrektur für die Benutzeroberfläche für die Gruppenverwaltung. den **Integrationsadministrator** nur für ein separat identifiziertes Konto-/Autorisierungsproblem einbeziehen. |
| Nicht unterstützte Sortierung, Status oder schreibgeschützter Wert | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect` -Informationen den Parameter und seine zulässigen Werte identifizieren | &#x200B;1. **Entwickler:** verwendet nur die exakten zulässigen Werte und die Groß-/Kleinschreibung des Vorgangs. 2. **Administrator:** überprüfen den beabsichtigten Gruppenstatus/die Bearbeitbarkeit in **Benutzer > Benutzergruppen**, wenn Sie einen Filter auswählen, ohne die Gruppe lediglich zu ändern, um die falsch formatierte Syntax zu erfüllen. 3. **Entwickler:** sendet einen einzelnen unterstützten Wert und testet ihn erneut. keine Sortieroptionen aus der Benutzer-API kopieren. |
| Der Suchcursor kann nicht fortgesetzt werden | Fehlerantwort kann variieren; Die genaue Zuordnung von ungültigem/abgelaufenem Cursor ist hier nicht angegeben. | Inspect den aktuellen Status und die Nachricht | &#x200B;1. **Entwickler:** verwendet den exakt zurückgegebenen Cursor mit demselben Konto, derselben Rolle, derselben Abfrage, derselben Sortierung und demselben Seitenformat. 2. **Entwickler:** startet auf der ersten Seite neu, wenn diese Sequenz nicht mehr verwendbar ist; nicht decodieren oder einen Cursor erfinden. 3. Keine Änderung der Benutzeroberfläche des Administrators oder Autors repariert einen fehlgeformten Cursor; Der **Integrationsadministrator** kann die Unterstützung für einen reproduzierbaren Fehler mit geschwärzten Anforderungsdetails koordinieren. |
| Nicht unterstützter `include` oder anderer zusätzlicher Abfrageparameter hat keinen nützlichen Effekt. | Kann immer noch 200 zurückgeben; keine konsistente Ablehnung versprochen wird | Hier wird keine Erweiterung der zugehörigen Ressourcen unterstützt. | &#x200B;1. **Entwickler:** entfernen `include` und andere unveröffentlichte Parameter. 2. **Entwickler:** verwenden die Details der autorisierten Gruppe, die gelesenen untergeordneten Gruppen oder die zugehörige Benutzer-API für die erforderlichen Informationen. 3. **Administrator:** überprüft die Gruppenkomposition nur, wenn der unterstützte Lesevorgang weiterhin unerwartete Daten liefert; suchen Sie nicht nach einem Umschalter der Benutzeroberfläche, der einen API-Include-Pfad hinzufügt. |

### Fehler bei Text und Identifizierung

| Bedingung | HTTP und Identifizierung | Titel- oder Quellinformationen | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Ungültiges JSON, unlesbarer Text oder inkompatibles Textkörperformat | 400; Formatierungsfehler des Anfrage-Textkörpers | `Invalid format supplied for attributes/body, please check your input payload` | &#x200B;1. **Entwickler:** validiert die JSON-Syntax und verwendet den exakten eigenständigen Text für die Methode. 2. **Entwickler:** stellt sicher, dass der Text gesendet wurde, auch für Mitgliedschafts-DELETE, und vermeidet einen Wrapper im Ressourcenstil `attributes` für einfache Erstellungs-/PUT-Anforderungen. 3. Keine Änderung der Benutzeroberfläche für Admin-, Autoren- oder Integrations-Admin behebt die JSON-Syntax. Korrigieren Sie den Client oder den Proxy. |
| Fehlende/null-Mitgliedschaft `data` | 400; `DATA_OBJECT_MISSING` | `Data object missing` | &#x200B;1. **Entwickler:** fügen der Mitgliedschaftsanforderung das erforderliche Array der obersten Ebene `data` hinzu. 2. **Entwickler:** Überprüfen Sie einen Mittler, der einen DELETE-Body entfernt. 3. Der **Integrationsadministrator** überprüft die Eigentümerschaft der Infrastruktur nur, wenn dies erforderlich ist. group- oder Author-Einstellungen keinen fehlenden Textkörper an. |
| Die Mitgliedschaft `data` ist kein Array. | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect` Informationen `Expecting data list` | &#x200B;1. **Entwickler:** machen `data` zu einem Array von Identifizierung-Objekten, selbst für einen Benutzer. 2. **Entwickler:** vergleichen Sie die Beispiel- und Beibehalten-Zeichenfolgen-IDs des Vorgangs. 3. Keine Benutzeroberflächenaktion des Administrators, Autors oder Integrationsadministrators ändert den erforderlichen JSON-Typ. |
| Identifizierung fehlt `type` oder `id` | 400; `INCORRECT_RESOURCE_IDENTIFIER` | `Either type or id is missing. Check your input` | &#x200B;1. **Entwickler:** überprüft jeden Arrayeintrag und gibt beide Schlüssel mit Zeichenfolgenwerten an. 2. **Administrator:**: Verwenden Sie **Benutzer**, um den beabsichtigten richtigen Benutzerdatensatz zu bestätigen, wenn der Quelle eine ID fehlt. 3. **Entwickler:** Ersetzen von Platzhalter-IDs vor dem erneuten Versuch; E-Mail-Adressen sind kein Ersatz. |
| Der Identifizierung-Typ ist nicht `user`. | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect` Quellinformationen können den angegebenen Typ anzeigen | &#x200B;1. **Entwickler:** verwenden `type=user` für jede Mitgliedschaft/Erstbenutzer-Identifizierung. 2. **Administrator:** verwendet die unterstützte Benutzeroberfläche für Gruppenregeln, wenn eine andere Gruppe enthalten sein soll. 3. **Entwickler:** können eine Gruppen-ID nicht erneut als Benutzer kennzeichnen, um die Typüberprüfung zu umgehen. |
| Benutzer-ID ist leer, nicht numerisch, unbekannt, von einem anderen Konto aus oder nicht vollständig auflösbar | 400; `INVALID_USER_IDS` | `Invalid User IDs.` Quellinformationen können `Invalid userIds`, `Invalid User Ids` oder eine ID-Liste sein. | &#x200B;1. **Entwickler:** verwendet numerische Zeichenfolgen, entfernt doppelte Einträge und vergleicht die IDs mit dem richtigen Konto. 2. **Administrator:** bestätigt jeden Benutzer in **Benutzer** und die beabsichtigte interne/externe Auffüllung; zusätzlich ACTIVE-Benutzer erforderlich. 3. **Integrationsadministrator:** überprüft das autorisierte Konto, wenn alle IDs falsch angezeigt werden; keine Benutzer ohne den vom Administrator genehmigten Lebenszyklusprozess erstellen oder reaktivieren. |
| Fehlgeformte Gruppen-ID oder eine numerische Identifizierung außerhalb des Bereichs | Normalerweise 400 oder eine leere/fehlgeschlagene Suche; Die genaue Reaktion ist im Betrieb nicht einheitlich. | Inspect - die eigentlichen Titel- und Quellinformationen | &#x200B;1. **Entwickler:** verwendet eine von ALM zurückgegebene ID, keinen Namen, keinen präfixierten Suchtyp, keine E-Mail oder UUID. 2. **Administrator:** Suchen Sie die gewünschte Gruppe in **Benutzer > Benutzergruppen**. 3. **Entwickler:** wiederholen den richtigen unterstützten Lesevorgang; eine missgebildete ID nicht als verlässlichen Existenztest behandeln. |
| Falsche HTTP-Methode oder URL | 400 im API-Anforderungshandler oder eine Gateway-spezifische Antwort | Kann `Method Not Supported` oder `Invalid Url` zurückgeben | &#x200B;1. **Entwickler:** Überprüfen des regionalen Hosts, des `/primeapi/v2`-Präfixes, des Pfads unter Beachtung der Groß- und Kleinschreibung und der genauen Methode; Gruppenupdate ist PUT, nicht PATCH. 2. **Entwickler:** vergleichen mit dem Verweis auf die entsprechende Rolle. 3. Keine Änderung der Benutzeroberfläche des Administrators oder Autors erstellt eine unveröffentlichte Route. Der **Integrationsadministrator** überprüft die Routinginfrastruktur nur auf ein separates Problem mit dem konfigurierten Proxy. |
| Nicht unterstützte Akzeptieren oder Inhaltstyp | 400 beim API-Anforderungshandler; Gatewayantwort kann unterschiedlich sein | `Unsupported Media Types` | &#x200B;1. **Entwickler:** verwendet die JSON-Header des veröffentlichten Anbieters des Vorgangs. 2. **Entwickler:** stellt sicher, dass der Inhaltstyp für ein körpertragendes DELETE sowie für POST/PUT enthalten ist. 3. Keine Änderung des Benutzeroberflächeninhalts eines Administrators oder Autors repariert einen Header des Medientyps; den **Integrationsadministrator** nur einbeziehen, wenn er von einem Gateway neu geschrieben wird. |

### Erstellungsfehler

| Bedingung | HTTP und Identifizierung | Titel oder genaue Quellinformationen | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Name fehlt oder ist beim Erstellen leer | 400; `MISSING_PARAM` | `Missing Param`; `name is required to create a user group` | &#x200B;1. **Entwickler:** geben eine nicht leere oberste Ebene `name` an. 2. **Administrator:** genehmigt den Gruppennamen und die Zielgruppe in **Benutzer > Benutzergruppen**. 3. **Entwickler:** senden den korrigierten Text erneut; Eine Rollenänderung liefert keinen fehlenden Wert. |
| Initiale Benutzer fehlen oder sind leer | 400; `MISSING_PARAM` | `Missing Param`; `At least one user must be provided to create a user group` | &#x200B;1. **Entwickler:** stellt eine nicht leere Liste der obersten Ebene `data` bereit. 2. **Administrator:** Wählen Sie mindestens einen genehmigten aktiven Benutzer mit demselben Konto in **Benutzer** aus. 3. **Entwickler:** sendet die echte numerische ID und behält die anderen erforderlichen Erstellungskomponenten bei. |
| Mehr als 100 Erstbenutzer | 400; `USERGROUP_USERS_MAX_LIMIT_EXCEEDED` | `Maximum 100 users can be added while creating a user group` | &#x200B;1. **Entwickler:** erstellen mit 1-100 verschiedenen berechtigten ersten Benutzern. 2. **Administrator:** überprüft die geplante vollständige Zielgruppe und alle abhängigen Regeln. 3. **Entwickler:** weitere Benutzer über separat bestätigte unterstützte Mitgliedschaftsanfragen hinzufügen; gehen nicht von einer atomaren Transaktion über die erstellten und nachfolgenden Stapel hinweg aus. |
| Bei den ersten Benutzern handelt es sich nicht nur um AKTIV, ein und dasselbe Konto und unterschiedliche Benutzer | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; `One or more user IDs do not belong to this account or not in an active state` | &#x200B;1. **Entwickler:** entfernen Duplikate und bestätigen das Konto, das mit jeder ID verknüpft ist. 2. **Administrator:** Benutzerstatus und Identität in **Benutzern** überprüfen; rechtmäßige Lebenszyklusprobleme über den genehmigten Prozess zu lösen. 3. **Entwickler:** sendet nur berechtigte IDs erneut; nicht darauf schließen, dass für jeden Entfernungsvorgang dieselbe ACTIVE-only-Regel gilt. |
| Konto hat das aktive Limit für die Erstellung benutzerdefinierter Gruppen erreicht | Fehler, der von der Erstellung zurückgegeben wurde; Der genaue öffentliche Umschlag/die Nachricht kann variieren. | Aktivierter Grenzwert: 15.000 aktive benutzerdefinierte Gruppen | &#x200B;1. **Administrator:** überprüft benutzerdefinierte Gruppen in **Benutzer > Benutzergruppen** und bestimmt, ob eine vorhandene Zielgruppe wiederverwendet werden kann. 2. **Administrator:** überprüft Abhängigkeiten, bevor eine nicht verwendete Gruppe gelöscht wird; Gruppen nicht löschen, um sie ohne Genehmigung erneut zu versuchen. 3. **Integrationsadministrator:** Koordinatenunterstützung, wenn das Konto weitere Kapazitäten benötigt oder die angezeigte Anzahl unklar ist. |
| Die erstellte Gruppe kann nicht zurückgegeben werden. | 400; `ERROR_GENERIC` für den spezifischen Fehler | `Error`; `Failed to create user group` | &#x200B;1. **Entwickler:** behält die Antwort bei und überprüft, ob die Erstellung bereits erfolgt ist, bevor Sie es erneut versuchen. 2. **Administrator:** überprüft **Benutzer > Benutzergruppen** und die beabsichtigten ersten Benutzer. 3. **Integrationsadministrator:** koordiniert die Unterstützung mit geschwärzten Anforderungsdetails, wenn das Ergebnis unbekannt ist; gehen Sie nicht davon aus, dass dieser Fehler beweist, dass nichts erstellt wurde. |

### Fehler beim Bestehen der Gruppe und beim Status

| Bedingung | HTTP und Identifizierung | Titel oder genaue Quellinformationen | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Fehlende Gruppe beim Lesen des Details | 400; `OBJECT_DOESNT_EXIST` | `Object doesn't exist` Quellinformationen können die angeforderte ID enthalten | &#x200B;1. **Entwickler:** überprüft die genaue ID, den regionalen Host und das Konto. 2. **Administrator:** Suchen Sie die Gruppe und ihren Status in **Benutzer > Benutzergruppen**. 3. **Integrationsadministrator:** überprüft die Kontoautorisierung, wenn die Gruppe an einem anderen Ort vorhanden ist; interpretieren die ID eines anderen Kontos nicht erneut als barrierefrei. |
| Fehlende Gruppe auf PUT- oder Gruppen-DELETE | 400; `OBJECT_DOESNT_EXIST`, auch als Fehler-ID verwendbar | `Object doesn't exist`; `UserGroup Id provided is invalid` | &#x200B;1. **Entwickler:** überprüft die Pfadgruppen-ID mit einem zulässigen Lesezugriff. 2. **Administrator:** bestätigt die Gruppe in **Benutzer > Benutzergruppen** und ob sie gelöscht oder ersetzt wurde. 3. **Entwickler:** verwendet das richtige vorhandene Ziel; keine Mutationen mit einer unbestätigten ID wiederholen. |
| Fehlende Gruppe bei einem Mitgliedschaftsschreiben | 400; `OBJECT_DOESNT_EXIST`, auch als Fehler-ID verwendbar | `Object doesn't exist`; `UserGroup id incorrect` | &#x200B;1. **Entwickler:** bestätigt die Gruppen-ID separat und unterscheidet die Identifizierungen der Benutzer davon. 2. **Administrator:** überprüfen **Benutzer > Benutzergruppen**. 3. **Integrationsadministrator:** bestätigt das beabsichtigte Konto, wenn die ID in einem anderen Kontext gültig ist; Ein Teilnehmer-Token kann einem Administrator keinen Zugriff auf die Mitgliedschaft gewähren. |
| Fehlendes/ungültiges übergeordnetes Element für Liste der untergeordneten Gruppen | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers`; `Invalid userGroupId` | &#x200B;1. **Entwickler:** geben die ID der übergeordneten Gruppe an, keine Benutzer-ID. 2. **Administrator:** bestätigt die übergeordnete und beabsichtigte Komposition in **Benutzer > Benutzergruppen**. 3. **Entwickler:** Wiederholen Sie den Lesevorgang für eine saubere untergeordnete Gruppe; ein Elternteil ohne untergeordnete Elemente eine leere Liste legitim zurückgeben kann. |
| Gruppe ist gelöscht | 400; `ERROR_GENERIC` mit `errorId=DELETED_USERGROUP` | `Error`; `UserGroup is in Deleted state` | &#x200B;1. **Entwickler:** stoppt die Mutation und liest den aktuellen Status der Gruppe. 2. **Administrator:** überprüft, ob die Gruppe absichtlich gelöscht wurde, und wählt bei Bedarf eine genehmigte aktive Zielgruppe aus. 3. **Entwickler:** wiederholen das DELETE der Gruppe nicht oder erfinden einen `state=Active` Wiederherstellungstext; keine Wiederherstellungs-API wird hier veröffentlicht. |
| Gruppe ist schreibgeschützt | 400; `ERROR_GENERIC` mit `errorId=READ_ONLY_USERGROUP` | `Error`; `UserGroup is read only` | &#x200B;1. **Entwickler:** bestätigt `readOnly` und stoppt die Mutation. 2. **Administrator:** inspizieren Sie **Benutzer > Benutzergruppen** und verwenden Sie eine bearbeitbare benutzerdefinierte Gruppe oder den unterstützten Arbeitsablauf für Upstream-Attribute. 3. **Entwickler:** senden `readOnly=false` nicht oder bitten einen Autor, die Gruppeneigentümerschaft zu überschreiben. |
| Gruppentyp wird für die Aktualisierung oder Löschung von Metadaten nicht unterstützt | 400; `BAD_REQUEST` | `Only user groups of type HIGHER can be updated or deleted` | &#x200B;1. **Entwickler:** behandeln dies als Einschränkung für unterstützte benutzerdefinierte Gruppen, kein schreibfähiges Feld. 2. **Administrator:** wählen Sie die richtige bearbeitbare benutzerdefinierte Gruppe in **Benutzer > Benutzergruppen** aus. 3. **Entwickler:** sendet keine Änderung an nicht dokumentierten Typen/Kriterien, um die Gruppe zu konvertieren. |
| PUT enthält keine `data`, einschließlich eines leeren Arrays. | 400; `BAD_REQUEST` | `User addition or removal is not allowed in update. Use the dedicated add/remove users endpoints.` | &#x200B;1. **Entwickler:** entfernen `data` aus dem PUT-Hauptteil und behalten nur unterstützte Metadatenfelder bei. 2. **Administrator:** bestätigt, ob die eigentliche Absicht eine Namens-/Beschreibungsänderung oder eine direkte Änderung der Mitgliedschaft ist. 3. **Entwickler:** verwendet die entsprechende dedizierte Mitgliedschaftsanforderung mit eigenen Prüfungen und Bestätigung. |
| PUT stellt leere `name` bereit. | 400; `BAD_REQUEST` | `name cannot be blank when provided` | &#x200B;1. **Entwickler:** Geben Sie einen nicht leeren Namen an oder lassen Sie ihn weg, wenn Sie nur die Beschreibung ändern. 2. **Administrator:** bestätigt den genehmigten Gruppennamen in **Benutzer > Benutzergruppen**. 3. **Entwickler:** hat das gespeicherte Ergebnis nach der korrigierten Anforderung zurückgelesen. |
| Aktualisierte Gruppen können nicht erfolgreich zurückgegeben werden | 400; `ERROR_GENERIC` für den spezifischen Fehler | `Error`; `Failed to update user group` | &#x200B;1. **Entwickler:** liest die aktuellen Gruppendetails, bevor es erneut versucht wird. 2. **Administrator:** überprüft den aktuellen Namen, die Beschreibung, den Status und alle konkurrierenden Änderungen der Gruppe. 3. **Integrationsadministrator:** koordiniert die Unterstützung für eine ungelöste Diskrepanz mit einer geschwärzten Anforderung; gehen nicht davon aus, dass jede Änderung durch einen zurückgegebenen Fehler rückgängig gemacht wurde. |

### Abo-Fehler

| Bedingung | HTTP und Identifizierung | Titel oder genaue Quellinformationen | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Die Liste der Mitgliedschaft `data` ist leer. | 400; `MISSING_PARAM` mit `errorId=EMPTY_USER_IDS` | `Missing Param`; `UserIds empty` | &#x200B;1. **Entwickler:** stellt mindestens eine gültige Identifizierung bereit. 2. **Administrator:** bestätigt die beabsichtigten Benutzer und die Aktion für die direkte Mitgliedschaft in **Benutzer > Benutzergruppen**. 3. **Entwickler:** verwenden kein leeres Array als Anforderung zum Löschen der Gruppe. |
| Synchrone Addition beinhaltet einen bereits direkt einbezogenen Benutzer | 400; `INVALID_EXISTENT_USERIDS` | `User Id already Exists` Quellinformationen können die IDs auflisten | &#x200B;1. **Entwickler:** sucht nach einer abgeschlossenen früheren Anforderung, einem doppelten Stapel oder einem mehrdeutigen Timeout. 2. **Administrator:** überprüft direkte Einschlüsse in **Benutzer > Benutzergruppen**, nicht nur die effektive Anzahl. 3. **Entwickler:** stimmen Sie das gewünschte Ergebnis ab und senden Sie nur die erforderlichen neuen Ergänzungen. |
| Das Hinzufügen umfasst einen gelöschten Benutzer. | 400; `INVALID_UNPORCESSABLE_USER` | `Deleted Users can not be processed.` Quellinformationen können die IDs auflisten | &#x200B;1. **Entwickler:** entfernt die abgelehnten IDs aus dem geplanten Zusatz. 2. **Administrator:** überprüft den Status jedes Benutzers in **Benutzern** und befolgt den genehmigten Lebenszyklusprozess, wenn eine legitime Reaktivierung erforderlich ist. 3. **Entwickler:** wiederholen Sie den Vorgang erst, nachdem die Berechtigung bestätigt wurde; Ein Autor kann eine Prüfung für gelöschte Benutzer nicht überschreiben. |
| Synchrones Entfernen zielt auf einen Benutzer ab, der nicht in direkten Einschlüssen enthalten ist | 400; `USERS_NOT_EXIST_IN_GROUP` | `Users do not belong to the Usergroup` Quellinformationen können die IDs auflisten | &#x200B;1. **Entwickler:** vergleicht die angeforderten IDs mit der beabsichtigten direkten Entfernung und jeder früheren erfolgreichen Anforderung. 2. **Administrator:** überprüft eingeschlossene Gruppen und Ausschlüsse in **Benutzern > Benutzergruppen**; ein effektives Mitglied geerbt werden kann. 3. **Administrator/Entwickler:** verwendet die entsprechende unterstützte Regeländerung oder korrigierte Anforderung zum direkten Entfernen; die geerbte Mitgliedschaft nicht wiederholt löschen. |
| Beim synchronen Entfernen bleibt eine reine Direktgruppe leer. | 400; `PARAM_NOT_AS_EXPECTED` mit `errorId=USERGROUP_CANNOT_BE_EMPTY` | `Param not as expected`; `Group should have atleast one user` | &#x200B;1. **Entwickler:** Beenden und überprüfen Sie die beabsichtigten direkten Endbenutzer/eingeschlossenen Gruppen. 2. **Administrator:** behält eine genehmigte, nicht leere Zielgruppe bei oder überprüft den Workflow zum Löschen separater Gruppen, wenn die Gruppe nicht mehr benötigt wird. 3. **Entwickler:** fügen kein Dummy-Produktionsmitglied hinzu oder gehen davon aus, dass die asynchrone Route auf die Einschränkung des endgültigen Status verzichtet. |
| Die effektive Mitgliedschaft unterscheidet sich von einer erfolgreichen Änderung der direkten Einbeziehung | Kann ein 204/2020-Erfolg sein, nicht unbedingt ein API-Fehler | Regeln für eingeschlossene Gruppen, Ausschlüsse oder ein unbestätigtes späteres Ergebnis können den Unterschied erklären | &#x200B;1. **Entwickler:** überprüfen den genauen Benutzer durch Lesen einer vollständigen unterstützten Mitgliedschaft, nicht nur `userCount`. 2. **Administrator:** überprüft direkte Einschlüsse, eingeschlossene Gruppen und Ausschlüsse in **Benutzer > Benutzergruppen**. 3. **Entwickler:** stimmen Sie die beabsichtigte regelbasierte Zielgruppe ab; überschreiben keine nicht verwandten Kriterien oder wiederholen Schreibvorgänge blind. |

### Validierungsfehler bei asynchronen Anforderungen

Unmittelbare Validierungsfehler unterscheiden sich von späteren Webhook-Ergebnissen. Gehen Sie bei einem mehrdeutigen Transport- oder Übermittlungsfehler nicht davon aus, dass nichts in die Warteschlange gestellt wurde.

| Bedingung | HTTP und Identifizierung | Titel oder genaue Quellinformationen | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- | --- |
| Array asynchroner Identifizierungen ist zu groß | 400; `BAD_REQUEST`, möglicherweise mit `errorId=BAD_REQUEST` | `Bad request. Check url, params and headers`; `Model size exceeded` | &#x200B;1. **Entwickler:**, aufgeteilt in Stapel mit höchstens 20 unterschiedlichen Benutzer-IDs. 2. **Entwickler:** weisen jedem geplanten Stapel einen eigenen Korrelationsdatensatz zu und behalten den Gruppen-/Aktionskontext bei. 3. Keine Einstellung für Administrator- oder Autorengruppe erhöht die dokumentierte Anfragegröße. Der **Integrationsadministrator** koordiniert Fragen zu den Dienstbeschränkungen. |
| Zu viele Metadateneinträge | 400; `BAD_REQUEST`, möglicherweise mit `errorId=BAD_REQUEST` | `Metadata counts exceeded` | &#x200B;1. **Entwickler:** reduzieren die Metadaten auf maximal 50 Einträge, einschließlich Ihres Korrelationsschlüssels. 2. **Entwickler:** bewahren nur knappe, nicht vertrauliche Zeichenfolgen auf, die für die Zuordnung des Rückrufs erforderlich sind. 3. Es sind keine Änderungen an der Gruppen- oder Autoren-Benutzeroberfläche erforderlich. Der **Integrationsadministrator** überprüft kontenspezifische Servicefragen nur, wenn eine kleine gültige Anforderung fehlschlägt. |
| Die kombinierte Schlüssel-Wert-Länge der Metadaten ist zu groß | 400; `BAD_REQUEST`, möglicherweise mit `errorId=BAD_REQUEST` | `Metadata size exceeded` | &#x200B;1. **Entwickler:** reduzieren die Summe aller Schlüssel- und Wertelängen auf höchstens 1.000 Zeichen, mit genügend Spielraum. 2. **Entwickler:** speichert große Quelldatensätze in Ihrem eigenen System und sendet einen kurzen Verweis. 3. Geben Sie keine Anmeldeinformationen in die Metadaten ein. Keine Änderung der Benutzeroberfläche des Administrators oder Autors repariert eine übergroße Nutzlast. |
| Metadaten haben null/nicht unterstützte Werte oder behalten die beabsichtigten Typen nicht bei | Kann 400 zurückgeben, in nicht unterstützten Formularen ignoriert oder normalisiert werden | Für jedes Metadaten-Shape-Problem wird keine eindeutige Fehler-Identifizierung versprochen. | &#x200B;1. **Entwickler:** sendet ein Objekt mit nicht leeren Zeichenfolgenwerten und einer nicht leeren Zeichenfolge `event_id`, wenn es bereitgestellt wird. 2. **Entwickler:** vergleicht die sofort zurückgegebene ID und die Echoanfrage, anstatt Byte-für-Byte-JSON-Beibehaltung anzunehmen. 3. Keine Änderung der Gruppenbenutzeroberfläche behebt die Datenform. Der **Integrationsadministrator** überprüft die Rückrufkonfiguration nur auf ein separates Übermittlungsproblem. |
| Übermittlung fehlgeschlagen oder Timeout | Der spezifische API-Fehler kann 400 sein. `ERROR_INTERNAL` | `An internal error occurred`; `Failed to call API` | &#x200B;1. **Entwickler:** behält die beabsichtigte Korrelations-ID bei und überprüft, ob bereits ein Ergebnis oder eine Mitgliedschaftsänderung vorhanden ist. 2. **Integrationsadministrator:** überprüft die Listener-/Dienstkonnektivität und koordiniert die Unterstützung mithilfe geschwärzter Details. 3. **Entwickler:** entscheiden erst dann über einen Wiederholungsversuch, wenn das unsichere Ergebnis abgeglichen wurde; Das Wort internal bedeutet nicht selbst HTTP 500 oder sichere Wiederholung. |

Die Fehler &quot;Freigegebener Text&quot;, &quot;Benutzer-ID&quot; und &quot;Gruppenstatus&quot; gelten auch für beide asynchronen Methoden. Vor der Größenüberprüfung können Validierungsnamen und -fehler auftreten, sodass ein großer fehlgeformter Stapel nicht zuerst mit einer Größenmeldung fehlschlagen muss.

### Asynchrone Abschlussfehler

Dies sind die gemeldeten Abschlussprobleme nach der Annahme. Sie sind nicht der HTTP-Status der ursprünglichen Anforderung. Ein Fehler beim Abschluss meldet `data.status` als `FAILURE`, mit der Identifizierung in `data.error.errorCode` und dem Text in `data.error.description` (siehe [Exakte Rückrufschlüssel](#exact-callback-keys)). Verarbeiten Sie den aktuellen Status und die zurückgegebenen Details.

| Abschluss-Problem | Mögliche Identifizierung/Nachricht | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- |
| Gruppe ist während der Verarbeitung nicht verfügbar | `USER_GROUP_NOT_FOUND` / `User group not found` | &#x200B;1. **Entwickler:** gleicht den Abschluss mit dem gespeicherten Gruppen-/Aktionsstapel ab. 2. **Administrator:** Überprüfen Sie, ob die Gruppe entfernt wurde oder das Ziel in **Benutzer > Benutzergruppen** falsch war. 3. **Entwickler:** Wählen Sie ein genehmigtes vorhandenes Ziel vor der erneuten Übermittlung aus. ersetzen nicht automatisch eine andere Gruppe. |
| Gruppe wurde gelöscht | `USER_GROUP_DELETED` / `User group is deleted` | &#x200B;1. **Entwickler:** beendet abhängige Aktionen für den fehlgeschlagenen Stapel. 2. **Administrator:** bestätigt den beabsichtigten Gruppenlebenszyklus und wählt bei Bedarf eine genehmigte aktive Zielgruppe aus. 3. **Entwickler:** versuchen nicht, einen Schreibvorgang in die Gruppe &quot;Gelöscht&quot; zu wiederholen oder einen Wiederherstellungstext zu erfinden. |
| Gruppe ist während der Verarbeitung schreibgeschützt | `USER_GROUP_READ_ONLY` / `User group is read only` | &#x200B;1. **Entwickler:** Datensatzfehler, ohne die Übermittlung als erfolgreich zu behandeln. 2. **Administrator:** inspizieren Sie die Gruppe in **Benutzer > Benutzergruppen** und wählen Sie eine unterstützte bearbeitbare Zielgruppe aus. 3. **Entwickler:** übermitteln Sie erneut, nachdem das Ziel angemessen ist; Ein Autor kann keine Bearbeitbarkeit gewähren. |
| Beim Entfernen wird eine leere Nur-Direkt-Gruppe hinterlassen | `GROUP_CANNOT_BE_EMPTY` / `Group cannot be empty` | &#x200B;1. **Entwickler:** stimmen Sie die endgültigen vorgesehenen Benutzer und die enthaltenen Gruppen ab. 2. **Administrator:** genehmigt eine nicht leere Zielgruppe oder eine separate Entscheidung zum Löschen von Gruppen. 3. **Entwickler:** überarbeitet den geplanten Vorgang; verlassen sich nicht auf die Akzeptanz, um die Endzustandsprüfung zu umgehen. |
| Update nicht abgeschlossen | `UPDATE_FAILED` / `Update failed` | &#x200B;1. **Entwickler:** behält die Anforderung und das tatsächliche Ergebnis bei und überprüft die aktuelle Mitgliedschaft. 2. **Administrator:** überprüft die Gruppe und alle gleichzeitigen Bearbeitungen. 3. **Integrationsadministrator:** Koordinatenunterstützung, wenn das Ergebnis unklar bleibt; erst nach der Abstimmung erneut versuchen. |
| Verarbeitungsfehler | `INTERNAL_ERROR` Begleitdetail kann variieren | &#x200B;1. **Entwickler:** notiert den aktuellen Status/die Details und überprüft die aktuelle Mitgliedschaft, bevor die Anforderung wiederholt wird. 2. **Integrationsadministrator:** überprüft das Rückruf- und Dienstproblem mit dem Support unter Verwendung geschwärzter Daten. 3. **Administrator:** bestätigt den Gruppenstatus und die Zielgruppe; ändern keine Gruppenregeln, die nichts mit einem technischen Fehler zu tun haben. |
| Es wurde kein Rückruf oder keine Korrelation gefunden. | Kein abgeschlossenes Ergebnis festgestellt | &#x200B;1. **Entwickler:** überprüft die gespeicherten sofortigen `event_id`, den Ereignisnamen, das Konto und die Rückrufdatensätze für jedes Ereignis. 2. **Integrationsadministrator:** Überprüfen Sie **Webhooks**, Triggerauswahl, Aktivierungsstatus, Authentifizierung, Ziel-URL und **Webhooks testen**. 3. **Administrator/Developer:** bestätigt die Mitgliedschaft und stimmt das unbekannte Ergebnis ab, bevor es erneut versucht wird; Ein Verbindungstest ist kein Batchergebnis. |

### Service-, Downstream- und Gatewayfehler

| Bedingung | HTTP- und Nachrichtenbehandlung | Fehlerbehebung und Eigentümer bestellt |
| --- | --- | --- |
| Andere interne oder nachgelagerte Anforderungsfehler | Einige Fehler der API-Ebene `ERROR_INTERNAL` / `ERROR_OTHER` sind 400 mit `An internal error occurred`. Die genaue nachgelagerte Übersetzung kann variieren. | &#x200B;1. **Entwickler:** überprüfen den aktuellen Status/Titel, bewahren den beabsichtigten Vorgang und lesen den Status zurück, bevor ein Schreibvorgang wiederholt wird. 2. **Administrator:** überprüft den relevanten Gruppen-/Benutzerstatus und ob ein anderer genehmigter Kontoprozess ausgeführt wird. 3. **Integrationsadministrator:** koordiniert die Unterstützung, wenn eine gültige minimale Anforderung weiterhin fehlschlägt; stellen geschwärzte Details bereit, keine Tokens oder Diagnosen mit persönlichen Informationen. |
| Drosselung | Ein Gateway kann 429 zurückgeben. Die für diese Familie geltende betriebspezifische Fehlergrenze wurde nicht zugesagt. | &#x200B;1. **Entwickler:** honor Retry-After, wenn bereitgestellt, reduzieren Sie die Parallelität und verwenden Sie Bounded Backoff für geeignete Wiederholungsversuche. 2. **Integrationsadministrator:** überprüft den Gesamtanwendungsdatenverkehr und die veröffentlichten Raten pro Vorgang. 3. **Entwickler:** stimmen Sie einen nicht sicheren Schreibvorgang ab, bevor Sie den Vorgang wiederholen; Keine Einstellung der Gruppen- oder Autoren-Benutzeroberfläche entfernt die Ratenbegrenzungen. |
| Gateway, Methode, Medientyp oder Upstream-Dienststatus außerhalb der aufgelisteten API-Fehler | Gateways können 403, 404, 405, 406, 415, 5xx oder einen anderen Hauptteil zurückgeben. | &#x200B;1. **Entwickler:** Überprüfen Sie Host, Methode, Pfad, Header und Anforderungs-Identifizierungen, ohne Geheimnisse zu protokollieren. 2. **Integrationsadministrator:** untersuchen die Autorisierung, die Gateway-Richtlinie oder die Dienstverfügbarkeit, wie durch die tatsächliche Antwort angegeben. 3. **Administrator/Autor:** überprüft die Gruppen- oder Inhaltskonfiguration nur, wenn der Fehler diese Ressource identifiziert; Verwenden Sie keine UI-Bearbeitungen als universelle Reparatur. |
| HTTP 200 mit teilweisen/leeren Ergebnissen oder Warnungen | Inspect `data`, angeforderte und zurückgegebene IDs, Fortsetzung und `meta.errors`, sofern vorhanden | &#x200B;1. **Entwickler:** gehen nicht davon aus, dass jede angeforderte ID oder jedes Feld zurückgegeben wurde; Abstimmung der vollständigen Antwort. 2. **Administrator:** bestätigt die beabsichtigte Gruppe/den Benutzer/Katalog unabhängig in der entsprechenden Benutzeroberfläche. 3. **Entwickler:** wiederholt nur den erforderlichen autorisierten Lese- oder Eskalationsfehler. Eine leere Liste ist kein Nachweis für eine gültige Eingabe oder keine Kontodaten. |

## Wichtige Hinweise zur Verwendung

- **Wählen Sie die effektive Rolle absichtlich aus.** Ein Teilnehmer kann nur seine eigenen Gruppen über den einen unterstützten Teilnehmervorgang auflisten. Beim Administratorzugriff wird die Ankündigung nur für Teilnehmer nicht zu einem Admin-Parameter.
- **Direkte und effektive Mitgliedschaft separat behandeln.** Ein Benutzer kann über eine eingeschlossene Gruppe auftreten, und ein Ausschluss kann sich auf die endgültige Zielgruppe auswirken. Direktes Hinzufügen/Entfernen von Textkörpern ist kein vollständiger Kriterieneditor.
- **Verwenden Sie keine Antwortmodelle als Schreibkörper.** Erstellung und PUT verwenden Felder für einfache Namen/Beschreibungen; -Mitgliedschaft verwendet einen Array-Wrapper der Identifizierung Benutzer. Eine Gruppen-ID ist keine Benutzer-ID.
- **Es wird keine maximale Gruppengröße aus einem Anforderungslimit abgeleitet.** Das Erstellungslimit von 100 Benutzern, die asynchrone Batchgröße von 20 Benutzern, die Lookup-Cap von 10 IDs und die Seitenformate zum Lesen dienen unterschiedlichen Zwecken.
- **Suchen mit bekannter ID getrennt von Filtern aufbewahren.** Filter können mit `ids` umgangen werden. Eine Anforderungskombination ist keine zuverlässige Datenauswahl- oder Autorisierungsregel.
- **Überprüfen Sie die Antwort, die tatsächlich angekommen ist.** Eine erstellte Gruppe verwendet 201. die drei synchronen No-Content-Vorgänge verwenden 204; Eine asynchrone Übermittlung verwendet 200 mit `event_id`. Keine JSON-Ressource für eine inhaltslose Antwort erforderlich.
- **Ein Fehlertitel ist keine HTTP-Klasse.** Mehrere API-Ebenenfehler mit einem internen Fehlertitel sind HTTP 400. Einige fehlende Objekte geben ebenfalls 400 zurück, nicht 404.
- **Hier ist kein Include-Graf vorhanden.** Fehlende Beziehungen belegen nicht die Abwesenheit von Mitgliedern. Verwenden Sie die unterstützten separaten Lesezugriffe, nicht erfundene Include-Pfade oder generische Ressourcenpluralisierung.
- **Suche nicht in eine Eindeutigkeitsgarantie umwandeln.** Lesen Sie die ausgewählten Gruppendetails und bestätigen Sie deren Eignung. Die genaue Namensübereinstimmungssemantik und die Richtlinie für doppelte Namen werden in diesem Handbuch nicht garantiert.
- **Ein Cursor ist ein temporärer Fortsetzungskontext.** Behalten Sie es nicht als dauerhaften Synchronisierungs-Checkpoint bei. Gruppenlisten sind weder ein Lösch-/Änderungs-Feed noch ein atomarer Schnappschuss.
- **Verwenden Sie die asynchrone Korrelation sorgfältig.** `event_id` beibehalten und jedes Rückrufereignis korrelieren. Gehen Sie nicht davon aus, dass die Wiederverwendung eines Aufruferwerts eine doppelte Übermittlung verhindert oder dass ein Zeitstempel einen Verarbeitungstermin anzeigt.
- **Koordinatenänderungen für dieselbe Gruppe.** Vermeiden Sie nicht verfolgte überlappende Schreibvorgänge oder eine Mischung aus UI- und API-Bearbeitungen, die Ihre Anwendung nicht miteinander vereinbaren kann. Diese Vorgänge dokumentieren kein Client-Parallelitätstoken oder keine Transaktion mit mehreren Anforderungen.
- **Überprüfen Sie den Downstream-Lernzugriff separat.** Gruppenmitgliedschaft, Katalogfreigabe, Katalogaktivierung, Empfehlungen, Schulungsveröffentlichung und Registrierung sind separate Konfigurationen.
- **Sicherheitsgrenzen in Ihrer Integration beibehalten.** Protect-Gruppen-IDs, Mitgliederdaten, Token, Rückrufauthentifizierung und Protokolle. Ein ausgewähltes Antwortfeld oder ein ausgewählter Filter ist keine Berechtigungsgrenze.

## Häufige Workflows erstellen

### Benutzerdefinierte Zielgruppe erstellen und bestätigen

1. **Administrator:** genehmigt die Zielgruppe und wählt berechtigte erste Benutzer im Konto aus. Überprüfen Sie, ob noch keine entsprechende benutzerdefinierte Gruppe vorhanden ist.
2. **Entwickler:** senden den flachen Erstellungstext mit 1-100 unterschiedlichen aktiven Benutzer-IDs mithilfe eines autorisierten `admin:write`-Tokens.
3. Notieren Sie die Gruppen-ID der 201-Antwort, und lesen Sie die Gruppendetails mit `admin:read`.
4. Bestätigen Sie die gespeicherten Metadaten und effektiven Member. Wenn die Beschreibung ausgelassen/leer war, überprüfen Sie den gespeicherten Fallback, anstatt davon auszugehen, dass er nicht vorhanden war.
5. Fügen Sie weitere direkte Benutzer über den unterstützten Mitgliedschafts-Workflow hinzu und bestätigen Sie jede Anforderung oder jeden Stapel. Gehen Sie nicht davon aus, dass es sich bei der ersten Gruppe und den nachfolgenden Schreibvorgängen um eine Transaktion handelt.
6. **Administrator:** Konfigurieren Sie alle erforderlichen Katalogfreigaben, Empfehlungen, Zuweisungen oder anderen abhängigen Workflows separat.

### Externe Zielgruppe abstimmen

1. **Entwickler:** definieren, welches System über die beabsichtigte Liste der direkten Benutzer verfügt. Gehen Sie nicht davon aus, dass jedes effektive Mitglied ein direktes Mitglied ist, das durch Ihre Integration entfernt werden sollte.
2. **Administrator:** überprüft gruppenbasierte Einschlüsse und Ausschlüsse und stimmt zu, wie sie mit der Zielgruppe des externen Systems interagieren.
3. Lesen Sie die erforderlichen Konto-/Benutzer-/Gruppendaten mit der entsprechenden Berechtigung, indem Sie allen Seiten folgen. Zuordnen externer Identitäten zu tatsächlichen numerischen ALM-Benutzer-IDs.
4. Die beabsichtigten direkten Zusätze sind von den direkten Abbaumaßnahmen zu trennen. Überprüfen Sie die Berechtigung des Benutzers, die Bearbeitbarkeit von Gruppen und die endgültigen, nicht leeren Anforderungen, bevor Sie Änderungen vornehmen.
5. Verwenden Sie kleine synchrone Anforderungen für einen genehmigten interaktiven Flow, oder senden Sie asynchrone Stapel mit maximal 20 Benutzern mit separaten Korrelationsdatensätzen.
6. Fehler unabhängig voneinander verfolgen. Bestätigen Sie die endgültige effektive Mitgliedschaft nach der Verarbeitung, anstatt sie aus einer übermittelten Zählung abzuleiten.
7. Prüfen Sie die unerwartete geerbte oder ausgeschlossene Mitgliedschaft beim Administrator. Überschreiben Sie keine nicht zugehörigen Kriterien, und verwenden Sie keinen gespeicherten Suchcursor als nächsten Synchronisierungsstartpunkt.

### Einen Gruppennamen ändern, ohne die Mitgliedschaft zu ändern

1. **Administrator:** bestätigt die genaue bearbeitbare benutzerdefinierte Gruppe und den genehmigten neuen Namen/die genehmigte Beschreibung.
2. **Entwickler:** liest die aktuelle Gruppe und sendet dann PUT mit nur den vorgesehenen unterstützten flachen Feldern. `data` vollständig auslassen.
3. Überprüfen Sie die zurückgegebene Gruppen-ID und lesen Sie die Details erneut. Bestätigen Sie die gespeicherten Werte, anstatt sich nur auf den Status 200 zu verlassen.
4. Lassen Sie direkte Mitgliedschaft, enthaltene Gruppen, Ausschlüsse und den Gruppenlebenszyklus unverändert. Eine leere Beschreibung ist kein dokumentierter Löschvorgang.

### Untersuchen des fehlenden Katalogs oder der fehlenden Empfehlung eines Teilnehmers

1. **Entwickler:** bestätigt das Teilnehmer-Token und verwendet die eigene ID des Teilnehmers für die gelesene Mitgliedschaft. Verwenden Sie kein freigegebenes Teilnehmertoken für eine andere Person.
2. **Administrator:** Überprüfen Sie den Teilnehmer und die effektive Mitgliedschaft in **Benutzer > Benutzergruppen**, einschließlich Einschlüssen und Ausschlüssen.
3. Überprüfen Sie für den Katalogzugriff **Kataloge > ausgewählter Katalog > Intern freigeben**, die Zielgruppen und die Katalogaktivierung. Ein Gruppenergebnis allein gewährt keinen Katalogzugriff.
4. Überprüfen Sie für Empfehlungen **Ankündigungen**, die Einstellung für die Zielgruppe der Empfehlung, die Veröffentlichung/den Zeitplan und den Gruppennamen. Der Filter Nur Ankündigung von Teilnehmern ist nicht eine Liste aller Ankündigungszielgruppen.
5. **Autor oder Inhaltseigentümer-Administrator:** überprüft die Veröffentlichung/Verfügbarkeit der Schulung nur, wenn das Downstream-Problem Inhalte identifiziert. Das Eigentum an Inhalten gewährt keine Gruppenbearbeitungsberechtigungen.
6. Testen Sie die entsprechende Teilnehmeransicht erneut. Ändern Sie die Gruppenmitgliedschaft nicht nur, um ein ungültiges Token, eine falsche Benutzer-ID oder eine nicht unterstützte Abfrage zu umgehen.

### Einstellung einer durch Integration verwalteten Zielgruppe

1. **Entwickler:** stoppen neue automatisierte Schreibvorgänge auf die beabsichtigte Gruppe und stimmen ausstehende asynchrone Stapel ab, bevor sich ein Lebenszyklus ändert.
2. **Administrator:** überprüft Katalog, Empfehlung, Zuweisung und Berichterstellungsabhängigkeiten und entscheidet, ob die Gruppe gelöscht werden soll.
3. Lesen Sie die Gruppendetails, um zu bestätigen, dass es sich bei dem Ziel um eine bearbeitbare benutzerdefinierte Gruppe handelt, die noch nicht gelöscht wurde.
4. Senden Sie das unterstützte Gruppen-DELETE ohne Körper ein und behandeln Sie einen 204-Fehler ohne JSON-Analyse als erfolgreich.
5. Bestätigen Sie den Gruppenstatus durch einen autorisierten Lesezugriff und aktualisieren Sie Ihre eigenen Datensätze. Gehen Sie nicht davon aus, dass Benutzerdatensätze gelöscht wurden, vorherige Registrierungen rückgängig gemacht wurden oder ein Wiederherstellungsendpunkt vorhanden ist.
6. Wenn das Ergebnis unsicher war, überprüfen Sie den Zustand, bevor Sie es erneut versuchen. Der wiederholte Löschvorgang kann den Fehler Gelöschte Gruppe zurückgeben.

## Vorbereitung für den Start

Verwenden Sie ein Testkonto und einen kleinen Satz genehmigter Testdatensätze. Beispiel-IDs in diesem Leitfaden sind keine echten Testfixturen.

| Überprüfen | Eigentümer | Abschlusskriterium |
| --- | --- | --- |
| Richtige Region und Autorisierung | Integrationsadministrator/-entwickler | Autorisierungs- und API-Hosts stimmen mit dem Konto überein. Token sind geschützt |
| Trennung von Teilnehmer und Administrator | Entwickler | Die Funktion zum Selbstlesen des Teilnehmers funktioniert für den angemeldeten Benutzer. nicht unterstützte Teilnehmervorgänge werden nicht angeboten |
| Leseanforderungen | Entwickler/Administrator | Kontolisten, Details, Suchen, untergeordnete Gruppen und Benutzergruppen werden als ihre eigenen Ressourcenformen interpretiert |
| Paging und Filter | Entwickler | Ordentliche Offset- und Such-Cursor-Flows werden separat behandelt. ID-Suchvorgänge basieren nicht auf Filtern. die Teilnehmerankündigungsausnahme wird verarbeitet |
| Flatcreation body | Entwickler/Administrator | Eine benutzerdefinierte Testgruppe wird mit berechtigten ersten Benutzern erstellt, die zurückgegebene ID aufgezeichnet und die gespeicherten Werte bestätigt. |
| PUT-Verhalten | Entwickler/Administrator | Name/Beschreibung werden zurückgelesen; Mitgliedschaftsdaten werden nicht gesendet. null/leere Werte werden nicht als Abrechnungsgarantie verwendet |
| Synchrone Mitgliedschaft | Entwickler/Administrator | Die Ergebnisse zum Hinzufügen/Entfernen werden bestätigt, einschließlich der Fälle &quot;Bereits direkt&quot;, &quot;Vererbt&quot;, &quot;Ausgeschlossen&quot; und &quot;Letzter Benutzer&quot; |
| Asynchrone Übermittlung | Entwickler | Jeder Stapel bleibt innerhalb der Beschränkungen für Benutzer/Metadaten und wird mit einem eigenen Gruppen-/Aktions-/Korrelationsdatensatz gespeichert. |
| Asynchrone Beendigung | Integrationsadministrator/-entwickler | Rückrufe zum Hinzufügen und Entfernen von Elementen werden abgeglichen, der Status verarbeitet und die beabsichtigte Mitgliedschaft bestätigt. |
| Unbekannte Ergebnisse und Wiederholungen | Entwickler | Zeitüberschreitungen, wiederholte Rückrufe, fehlende Ergebnisse und mehrdeutige Schreibvorgänge führen nicht zu einer blinden erneuten Übermittlung |
| Fehlerdarstellung | Entwickler | Die App akzeptiert verschiedene Fehlerumschläge, behält nützliche Titel/IDs bei und legt keine diagnostischen oder persönlichen Daten |
| Löschen von Gruppen | Administrator/Entwickler | Das genehmigte Löschen von Tests gibt keinen Inhalt zurück und wird unabhängig vom Lebenszyklus des Benutzers oder der Registrierung bestätigt. |
| Abhängige Workflows | Gegebenenfalls Administrator/Autor | Katalogfreigabe, Ankündigungen und erforderliche Inhalte werden unabhängig überprüft |
| Verkehrssteuerung | Integrationsadministrator/-entwickler | Veröffentlichte Betriebsraten und beobachtete Service-Antworten werden eingehalten, ohne unbegrenzt viele nicht aufgeführte Endpunkte anzunehmen. |

Dokumentieren Sie vor Produktionsänderungen, wer Eigentümer der Gruppenregeln ist, welches System über eine direkte Mitgliedschaft verfügt, wer das Löschen genehmigen kann und wie das Team einen übermittelten Stapel mit einem unbekannten Ergebnis löst. Bei diesen Vorgängen wird keine Mehrfach-Anforderungs-Atomizität, eine exakt-einmalige Lieferung, eine Garantie für die Fertigstellungszeit oder eine unbegrenzte Batch-/Exportkapazität festgestellt.

## Häufig gestellte Fragen

**Kann ein Teilnehmer eine eigene Gruppe erstellen oder ändern?**
Kein Vorgang in diesem Tag stellt diese Funktion bereit. Der Teilnehmervorgang ist `GET /users/{userId}/userGroups` für die eigene ID des authentifizierten Teilnehmers. Die Erstellung, Metadatenaktualisierungen, Mitgliedschaftsänderungen, das Löschen von Gruppen, die Kontoauflistung, das Detail, die Suche und die Lesevorgänge für untergeordnete Gruppen sind hier Administratorvorgänge.

**Schließt der Administratorzugriff den Filter für die Teilnehmerankündigung ein?**
Nicht als veröffentlichter Admin-Parameter. `filter.announcedGroupsOnly` ist &quot;Nur Teilnehmer&quot; und seine Bedeutung ist spezifisch für Ankündigungen qualifizierter Empfehlungen. Fügen Sie sie nicht einer Administratoranforderung hinzu, die die Ansicht des Teilnehmers erwartet.

**Kann ich eine leere Gruppe erstellen oder nur einen Namen verwenden?**
Nicht durch diesen Erstellungsvorgang. Senden Sie einen nicht leeren Namen und 1-100 verschiedene ACTIVE-Benutzer mit demselben Konto. Der vollständige regelbasierte Erstellungsarbeitsablauf der Admin-Benutzeroberfläche unterscheidet sich von der hier gezeigten eingeschränkten öffentlichen Stelle.

**Ist eine Gruppe auf 100 Mitglieder beschränkt?**
Das Limit von 100 Benutzern gilt für die ursprüngliche Erstellungsanforderung. Es wird keine permanente maximale Gruppengröße festgelegt. Das Limit für asynchrone Anforderungen beträgt separat 20 Benutzer pro Stapel, und ein Limit für die synchrone Mitgliedschaft wird hier nicht angegeben.

**Warum gibt die Erstellung 201 zurück, wenn der Verweis 200 anzeigt?**
Creation verwendet 201 Created. Behandeln Sie die zurückgegebene Gruppenressource und zeichnen Sie die tatsächliche Gruppen-ID auf. Synchrones Löschen von Gruppen und Hinzufügen/Entfernen direkter Mitglieder verwenden 204 ohne Text, selbst wenn im generischen Erfolgseintrag des Verweises 200 angezeigt wird.

**Soll ich einen Erstellungs- oder PUT-Text in &quot;data.attributes&quot; einfügen?**
Anzahl Verwenden Sie das flache `name`, `description` und das anfängliche `data`-Identifizierungen-Array für die Erstellung, das im entsprechenden Abschnitt angezeigt wird. PUT lehnt nicht vollständige `data` ab. Ein Antwortressourcenmodell ist keine Anforderungsvorlage.

**Bedeutet DELETE immer keine Leiche?**
Anzahl Die Gruppenlöschung hat keinen Hauptteil, aber für DELETE für synchrone und asynchrone Mitgliedschaften ist der Hauptteil des Arrays &quot;`data`&quot; erforderlich. Vergewissern Sie sich, dass der HTTP-Client und die Proxys ihn beibehalten.

**Kann ich include verwenden, um Gruppenmitglieder oder untergeordnete Gruppen abzurufen?**
In dieser Familie ist kein unterstützter Include-Pfad vorhanden. Verwenden Sie für effektive Mitglieder die separate unmittelbar untergeordnete Gruppe gelesen oder die zugehörige Administrator-Benutzer-API . Eine ignorierte Einbindung ist keine erfolgreiche Erweiterung und kann sich dennoch auf die generische Validierung der Seitengröße auswirken.

**Warum verbleibt ein Benutzer beim Entfernen in der effektiven Gruppe?**
Die API entfernt eine direkte Einbindung, keinen regelbasierten Pfad durch eine andere eingeschlossene Gruppe, und es wird kein Ausschluss erstellt. Der Administrator muss Einschluss- und Ausschlussregeln überprüfen. Das wiederholte direkte Entfernen ersetzt diese Regeländerung nicht.

**Warum wird das Entfernen des letzten Benutzers abgelehnt?**
Der Vorgang kann eine Nur-Direkt-Gruppe nicht ohne Benutzer belassen. Eine asynchrone Entfernung kann zuerst akzeptiert werden und schlägt später bei dieser Endzustandsbedingung fehl. Bitten Sie den Administrator, eine geeignete, nicht leere Zielgruppe oder eine separate Entscheidung zum Löschen von Gruppen zu genehmigen.

**Weist eine asynchrone event_id nach, dass die Benutzer geändert wurden?**
Anzahl Er bestätigt die Unterwerfung. Warten Sie auf das entsprechende Abschlussereignis beim Hinzufügen/Entfernen, überprüfen Sie den Status und bestätigen Sie ggf. das beabsichtigte Abonnement. Es handelt sich nicht um eine Jobs-API-ID oder einen dokumentierten Identitätsschlüssel.

**Werden die bereitgestellten Metadaten unverändert wiederhergestellt?**
Verwenden Sie prägnante, nicht vollständige Zeichenfolgenwerte. Andere Werte können auf Zeichenfolgen normalisiert werden, und ALM kann die Korrelations-ID hinzufügen oder generieren. Vergleichen Sie die zurückgegebene Identifizierung mit der tatsächlichen echoed-Anforderung, anstatt die willkürliche JSON-Roundtripping-Äquivalenz anzunehmen.

**Kann ich einen Suchcursor speichern und ihn für die nächste tägliche Synchronisierung verwenden?**
Behandeln Sie einen Cursor nicht als dauerhaften Synchronisations-Checkpoint. Es gehört zu seiner Anforderungssequenz und erstellt keinen vollständigen Änderungs- oder Löschfeed. Starten Sie einen neuen Scan, und stimmen Sie die Ergebnisse nach Ressourcenidentität ab, um eine spätere Synchronisierung durchzuführen.

**Gibt eine leere 200-Liste an, ob die Benutzer-, Katalog- oder Gruppen-IDs gültig waren?**
Anzahl Das Verhalten einer leeren oder teilweisen Liste unterscheidet sich vom fehlenden Verhalten einer einzelnen Ressource. Bestätigen Sie die Zielressource separat. Ein fehlendes Gruppendetail kann 400 `OBJECT_DOESNT_EXIST` zurückgeben, während die Gruppenanforderung eines Admin-Benutzers für einen unbekannten numerischen Benutzer eine leere Liste zurückgeben kann.

**Wird nameStartsWith garantiert eine exakte Präfixübereinstimmung ausführen?**
Der Parametername und der Text für die Namenseinschränkung des Verweises stellen keine exakte übereinstimmende Semantik her. Testen Sie das von Ihrer Anwendung benötigte Suchverhalten, überprüfen Sie zurückgegebene Namen und verwenden Sie die ID der ausgewählten Gruppe für Details. Verwenden Sie die Suche nicht als exakte Überprüfung der Eindeutigkeit.

**Kann ein Autor einen schreibgeschützten Gruppen- oder OAuth-Fehler reparieren?**
Ein Autor überschreibt keine Gruppenberechtigungen oder OAuth-Zuwendungen. Der Administrator besitzt die Gruppen-/Benutzerkonfiguration und der Integrationsadministrator die Anwendungsautorisierung und das Webhook-Setup. Nehmen Sie einen Autor für inhaltsspezifische Voraussetzungen nur dann an, wenn diese relevant sind.

## Weitere Informationsquellen

| Ressource | Verwenden Sie es für |
| --- | --- |
| [US Swagger API-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/) | Rolle auswählen und Vorgang für ein US-Konto auswerten |
| [API-Verweis für EU-Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Regionaler Referenzeingangsort für ein EU-Konto |
| [API-Verweis für APAC-Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Regionaler Referenzeingabepunkt für ein APAC-Konto |
| [API-Referenz für France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Regionaler Referenzeintragspunkt für ein Frankreich-Konto |
| [Adobe Learning Manager-Entwicklerhandbuch](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual) | OAuth-Anwendungsregistrierung und allgemeine v2-API-Konzepte |
| [Benutzergruppen in Adobe Learning Manager](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/user-management/user-group) | Einrichten von Administratorgruppen, Regeln für Einschlüsse/Ausschlüsse, Bearbeiten, Mitglieder und Löschen |
| [Kataloge](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/catalogs) | Katalogkonfiguration, Aktivierung und Gruppenfreigabe |
| [Ankündigungen](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/announcements) | Empfehlung von Zielgruppen und Veröffentlichung/Planung |
| [Asynchrone öffentliche APIs für Benutzergruppenmitgliedschaft](https://experienceleague.adobe.com/de/docs/learning-manager/using/api-changes/api-changes-alm#asynchronous-public-apis-for-user-group-membership) | Öffentliche asynchrone Anforderung und Korrelationsleitfaden |
| [Webhooks zum Hinzufügen und Entfernen von Benutzergruppenmitgliedschaft](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/webhooks/webhooks#webhooks-for-adding-and-removing-user-group-membership) | Abschlussereignisse, Rückrufbeispiele und Einrichtung des Integrationsadministrators |

Verwenden Sie den zugewiesenen regionalen Host des Kontos für Autorisierungs- und API-Anfragen. Schwärzen Sie Token und persönliche Informationen, bevor Sie URL-, Curl-, Antworten- oder Webhook-Datensätze anfordern. Änderungen mit genehmigten Prüfprotokollen vor der Verwendung in der Produktion testen.
