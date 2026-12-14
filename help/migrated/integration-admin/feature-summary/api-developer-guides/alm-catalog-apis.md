---
title: Adobe Learning Manager Catalog APIs - Entwicklerhandbuch
description: Helfen Sie Teilnehmern, relevante Lerninhalte zu entdecken und Ihre Anwendungen mit ALM-Katalogen und -Inhalten zu verbinden.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# Adobe Learning Manager Catalog APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

* **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
* **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
* **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
* **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

**In diesem Handbuch verwendete Fehlernamen.** Wenn in diesem Handbuch ein Fehlername in Großbuchstaben verwendet wird, suchen Sie in der Antwort nach dem entsprechenden `title`. Einige Fehler enthalten keinen englischen Text und geben den Namen in Großbuchstaben selbst als Titel zurück (z. B. `FORBIDDEN`).

| In diesem Leitfaden verwendeter Name | `title` in der Antwort |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (auch als `code` zurückgegeben) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Helfen Sie Teilnehmern dabei, in den Programmen, die sie jeden Tag verwenden, das richtige Lernen zu finden. Mit Adobe Learning Manager-Katalog-APIs können Sie Kataloge anzeigen, verfügbare Kurse und Lernprogramme erkunden und Lerninhalte mit Ihrem Portal oder Ihren Geschäftsanwendungen verbinden.

Verwenden Sie dieses Handbuch, um Kataloge und Inhalte vorzubereiten, den Teilnehmer- oder Administratorzugriff auszuwählen, zugehörige Informationen mit `include` abzurufen und Anforderungen zu beheben. Es umfasst sieben Katalog- und Lernobjektvorgänge, einschließlich der schreibgeschützten Lernobjektabfrage.

**Bevor Sie beginnen:** Bestätigen Sie, dass der Inhalt veröffentlicht wurde, der Katalog aktiviert und für die gewünschte Zielgruppe freigegeben ist und Ihre Anwendung über die vom Endpunkt erforderlichen Berechtigungen verfügt.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
2. [Darstellungen von Katalogen und Lernobjekten](#what-catalogs-and-learning-objects-represent)
3. [Abhängigkeiten beim Einrichten von Administratoren und Autoren](#admin-and-author-setup-dependencies)
4. [Authentifizierung, Regionen und Grenzen für die öffentliche Nutzung](#authentication-regions-and-public-use-boundaries)
5. [Anforderungen, Antworten, IDs, Seitenumbruch und Einschränkungen](#requests-responses-ids-pagination-and-limits)
6. [Ressourcenfelder und Beziehungen](#resource-fields-and-relationships)
7. [Endpunkt 1: GET /catalogs](#endpoint-1-get-catalogs)
8. [Endpunkt 2: GET /catalogs/{id}](#endpoint-2-get-catalogsid)
9. [Endpunkt 3: GET /learningObjects](#endpoint-3-get-learningobjects)
10. [Endpunkt 4: GET /learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [Endpunkt 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5-get-learningobjectsidrelatedlos)
12. [Endpunkt 6: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [Endpunkt 7: POST /learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [Fehlerbehebung](#troubleshoot-errors)
15. [Wichtige Hinweise zur Verwendung](#15-important-usage-notes)
16. [Häufige Workflows erstellen](#build-common-workflows)
17. [Beheben von Problemen und Vorbereiten des Starts](#resolve-issues-and-prepare-for-launch)
18. [Häufig gestellte Fragen](#faq)
19. [Weitere Informationsquellen](#additional-resources)

Genaue JSON-Schlüssel und Schritte zum Erweitern des sauberen Aufrufs finden Sie unter [Verwenden von include zum Abrufen zugehöriger Informationen](#use-include-to-retrieve-related-information).

## Kurzreferenz und Rollenmatrix

Alle folgenden Pfade sind relativ zum regionalen Host, gefolgt von **/primeapi/v2**. Bei Pfaden und Parameternamen wird zwischen Groß- und Kleinschreibung unterschieden. Verwenden Sie **/catalogs**, nicht /catalogs, und **/learningObjects/{id}**, einschließlich des Schrägstrichs vor der ID.

| # | Methode und Pfad | Teilnehmerbereich | Umfang des Administrators | Zweck | Paging |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /catalogs | Teilnehmer:read | admin:read | Katalogdefinitionen, die im Kontext des Aufrufers verfügbar sind | Versatz |
| 2 | GET /catalogs/{id} | Teilnehmer:read | admin:read | Eine Katalogdefinition, abhängig von der Sichtbarkeit | Ohne |
| 3 | GET /learningObjects | Teilnehmer:read | admin:read | Durchsuchen/Abfragen von LOs Filter und Daten unterscheiden sich je nach Rolle | Cursor |
| 4 | GET /learningObjects/{id} | Teilnehmer:read | admin:read | ein LO; umfasst zulässige, rollenspezifische Felder. | Ohne |
| 5 | GET /learningObjects/{id}/relatedLOs | Teilnehmer:read | Nicht unterstützt | Recommendations, zugehörige Lernprogramme oder Quellalternativen für den aktuellen Teilnehmer | Top-N-Grenze, kein Cursor-Paging |
| 6 | GET /learningObjects/isMemberOfVisibleCatalogs | Teilnehmer:read | Nicht unterstützt | Prüfung auf Mitgliedschaft im reinen Kurs-Batch-Katalog | Keine; bis zu 10 angeforderte IDs |
| 7 | POST /learningObjects/query | Teilnehmer:read | Nicht unterstützt | Schreibgeschützte Teilnehmerabfrage mit Filtern in einem JSON-Textkörper | Cursor |

### Was unterscheidet sich zwischen Administrator und Teilnehmer?

| Sorge | Teilnehmerkontext | Admin-Kontext |
| --- | --- | --- |
| Wessen Perspektive? | der authentifizierte Teilnehmer; Diese Pfade akzeptieren keine Zielbenutzer-ID. | Administratorkonteninventar, keine willkürliche Perspektive von Teilnehmern |
| Katalogsichtbarkeit | Es gelten Regeln für die Katalogfreigabe und die Sichtbarkeit der Teilnehmer. | Der administrative Zugang ist unterschiedlich; gehen nicht davon aus, dass das Ergebnis die Katalogliste eines Teilnehmers reproduziert |
| LO-Liste | Für Teilnehmer sichtbarer Inhalt, persönlicher Registrierungs-/Lesezeichenkontext und ein breiterer Filtersatz | Administrative Auflistung; engerer veröffentlichter Filtersatz |
| Persönliche Registrierungsbeziehung | Gegebenenfalls im Teilnehmermodell vorhanden | Nicht im Admin-LO-Modell |
| duration / creditDuration | Im Teilnehmermodell veröffentlicht | Nicht im Admin-LO-Modell veröffentlicht |
| authorDetails / analysisLaunchUrl / isAlternateComplete | Felder für reine Teilnehmermodelle in der Swagger-API-Referenz | Nicht im Administratormodell veröffentlicht |
| adaptiveConfigs | Nicht im Teilnehmermodell veröffentlicht | Feld für das reine Administratormodell |
| Zugehörige LOs, Katalogmitgliedschaft anzeigen, Abfrage der POST | Unterstützt | nicht unterstützt; Verwenden Sie den korrekt autorisierten Teilnehmer-Arbeitsablauf, nicht die vermutete irreguläre Verwendung durch Administratoren. |

>[!IMPORTANT]
>
>Die Benutzeroberflächenrollen, die zugewiesenen Geltungsbereiche einer OAuth-Anwendung und die effektive Rolle, die für eine API-Anforderung verwendet wird, sind verwandt, aber eindeutig. Ein Administrator, der ein Teilnehmer-Kontext-Token verwendet, erhält immer noch Teilnehmer-Semantik. Ziehen Sie den effektiven API-Kontext nicht ausschließlich von dem ab, der Eigentümer des Kontos ist.

## Darstellungen von Katalogen und Lernobjekten

Ein **Katalog** ist eine administrativ verwaltete Sammlung von Lerninhalten, die für eine Zielgruppe freigegeben wird. Es ist keine Teilnehmerregistrierung und es ist selbst kein Kurs. Ein Lernobjekt kann zu mehr als einem Katalog gehören.

Ein **learningObject** ist die freigegebene öffentliche Ressourcendarstellung für:

| Öffentlicher loType | Typischer Begriff für die Benutzeroberfläche | Beispiel für eine öffentliche ID |
| --- | --- | --- |
| Kurs | Kurs | course:77341 |
| learningProgram | Lernprogramm (Lernpfad) | learningProgram:9102 |
| certification | Zertifizierung | Zertifizierung:2021 |
| jobAid | Arbeitshilfe | jobAid:8801 |

Die API verwendet den Namen **learningProgram** für Lernprogramme (in einigen Produkttexten auch als Lernpfade bezeichnet). Ersetzen Sie es nicht durch learningPath in IDs oder Filtern. Dieser Leitfaden verwendet &quot;Lernprogramm&quot; für das gleiche Ding.

### Vier Fragen, die nicht vermischt werden dürfen

1. **Katalogmitgliedschaft:** ist ein Kurs in einem Katalog, der für diesen Teilnehmer sichtbar ist?
2. **LO-Sichtbarkeit:** Kann dieser Anrufer dieses Lernobjekt abrufen?
3. **Berechtigung zur Registrierung:** Kann dieser Teilnehmer sich jetzt für eine bestimmte Instanz registrieren?
4. **Verbrauch/Abschluss:** kann der Teilnehmer Module starten und hat er sie abgeschlossen?

Eine positive Antwort auf die erste Frage lässt die anderen drei Fragen nicht zu. Die Veröffentlichungs-/Löschungsrichtlinie, die Voraussetzungen, der Registrierungstyp, die Fristen, die Lizenzen, die Genehmigung, der kostenpflichtige Zugriff und die Instanzkonfiguration können weiterhin von Bedeutung sein.

### Mit diesen sieben Vorgängen werden keine Kataloge konfiguriert.

Verwenden Sie die Anwendung &quot;Administrator&quot; oder &quot;Autor&quot; oder eine separat unterstützte API, um Kataloge und Lerninhalte zu erstellen und zu konfigurieren. Die sieben Vorgänge hier lesen Katalog-/Inhaltsinformationen; `POST /learningObjects/query` führt eine Abfrage aus und erstellt kein Lernobjekt.

## Abhängigkeiten beim Einrichten von Administratoren und Autoren

### Mindesteinrichtung für einen authentifizierten Teilnehmerkatalog

1. **Erstellen Sie den Lerninhalt.** Erstellen Sie in der Autorenanwendung den Kurs oder ein anderes LO. Module, lokalisierte Namen/Beschreibungen, Kenntnisse, Tags und relevante Einstellungen hinzufügen.
2. **Publish it.** Das Speichern eines Entwurfs wird nicht veröffentlicht. Eine Teilnehmer-API ist keine Authoring-Vorschau oder kein Export von Entwurfsinhalten.
3. **Nutzbare Instanzen konfigurieren.** Überprüfen Sie den Instanzstatus, Datumsangaben, Fristen, Sitzungsbeschränkungen, Sitzungsdetails und die Registrierungsrichtlinie. Ein veröffentlichter Kurs und eine offene Instanz sind keine austauschbaren Konzepte.
4. **Katalog erstellen oder auswählen.** Öffnen Sie in der Admin-Anwendung **Kataloge** und wählen/erstellen Sie den entsprechenden Katalog.
5. **Fügen Sie den Inhalt hinzu.** Fügen Sie im Bereich **Inhalt** des Katalogs die relevanten Kurse, Lernprogramme, Zertifizierungen oder Arbeitshilfen hinzu und speichern Sie.
6. **Katalog aktivieren.** Durch Erstellen und Hinzufügen von Inhalten wird diese nicht für sich allein aktiviert.
7. **Teilen Sie es mit der gewünschten Zielgruppe.** Verwenden Sie **Intern freigeben** und die entsprechenden Benutzergruppen. Bestätigen Sie die tatsächliche Gruppenmitgliedschaft des Testteilnehmers, einschließlich aller Regeln für die Auffüllung durch externe Benutzer.
8. **Überprüfen Sie den Standardkatalog.** Der von einem Konto erstellte Standardkatalog gibt standardmäßig Inhalte für Teilnehmer frei. Wenn der Zugang selektiv sein muss, prüfen Sie auch diese Route. Die Einschränkung nur eines benutzerdefinierten Katalogs reicht nicht aus, um nachzuweisen, dass alle alternativen Zugriffe entfernt wurden.
9. **Testen Sie den autorisierten Kontext des gewünschten Teilnehmers.** Der Vergleich einer Admin-UI-Ansicht mit einer Teilnehmer-API-Antwort ist kein gültiger Berechtigungstest.

### Abhängigkeitszuordnung von Einstellungen zu API

| Konfigurationseigentümer/-bereich | Zu überprüfende Elemente | API-Effekt/Integrationsfolge |
| --- | --- | --- |
| Administrator: Kataloge | Content-Mitgliedschaft, Status &quot;Aktiviert/Deaktiviert&quot;, Freigabe | Ändert den auffindbaren Katalog/Inhaltssatz. Katalogexistenz allein ist nicht sichtbar |
| Administrator: Benutzergruppen und aktive Felder | Aktuelle Zielgruppenmitgliedschaft des Teilnehmers | Eine richtige Katalog-ID gewährt keinem Teilnehmer außerhalb der freigegebenen Zielgruppe Zugriff. |
| Administrator: Standardkatalog | Seine Sichtbarkeitsrichtlinie und der alternative Zugriffspfad, den es bereitstellt | Erläutert, warum ein Kurs außerhalb des von Ihnen geänderten benutzerdefinierten Katalogs weiterhin verfügbar ist |
| Administrator: Katalogdarstellung | isListable, isInternallySearchable, Bilder, lokalisierte Metadaten | Die Flags für Präsentation/Auflistung/Suche sind nicht synonym mit der vollständigen Autorisierungsentscheidung. |
| Autor: Publikation/Lebenszyklus | Entwurf oder Veröffentlichung Pensionierung und Neuveröffentlichung | Bestimmt die Verfügbarkeit der Teilnehmer und die Frische/den Status der zurückgegebenen Metadaten |
| Administrator: **Einstellung einstellen** | Ob eingeschriebene Teilnehmer Zugriff auf eingestellte Inhalte behalten | Do: Verwende keine Hard-Code-Funktion, die verhindert, dass ein einzelner LO für alle sichtbar oder für alle unsichtbar ist. |
| Autor/Administrator: Registrierungstyp | Selbstregistrierung, Manager-Genehmigung, Manager-Nominierung, automatische Registrierung | Sichtbarkeit autorisiert keine direkte Selbstregistrierung |
| Autor/Administrator: Instanzkonfiguration | Anmelde-/Abschlussfristen, Lizenzen, Sitzungszeiten, Instanzenstatus | Ein sichtbares LO verfügt möglicherweise über keine derzeit registrierbare Instanz. |
| Autor: Voraussetzungen und Bestellung | Erforderliche LOs, die Voraussetzung sind; sub-LO/Modulreihenfolge | Verwenden Sie prerequisiteLOs und die Erzwingungsfelder. beim Rendern von Inhalten nicht auf Anforderungen verzichtet werden kann |
| Autor: lokalisierte Metadaten | Tatsächlich verfasste Übersetzungen | language und sortLanguage Kamera bewegt keine fehlenden Inhalte |
| Autor: Tags, Kenntnisse, Credits | Genaue Tag-/Kenntnisnamen und Ebenenzuweisungen | Fördert die entsprechenden Filter und Qualifikationsbeziehungen Aus dem Kurstitel kann kein fehlendes Tag abgeleitet werden. |
| Administrator: Katalogbeschriftungen | Ob Katalogbeschriftungen angezeigt werden (**Einstellungen > Allgemein > Katalogbeschriftungen anzeigen**) und die Beschriftungen, die unter **Einstellungen > Katalogbeschriftungen definiert sind** | Beschriftungsfilter können fehlschlagen, wenn die Beschriftung nicht vorhanden ist oder Beschriftungen nicht verwendet werden |
| Administrator/Autor: Empfehlungskriterien | Konfigurierte Empfehlungsprodukte/Rollen/Stufen und geeignete Lerninhalte | Empfehlungsfilter und Sortierung nach Empfehlungswerten erfordern die entsprechende Funktion/die entsprechenden Daten. |
| Administrator: Einrichtung des Handels; Autor: Preis | Verbindung/Konfiguration von Commerce und kostenpflichtige/kostenlose Inhalte | Preisfilter sind nur dann nützlich, wenn die kommerziellen Inhalte konfiguriert sind. Zahlungserlaubnis nicht von der Sichtbarkeit ableiten |
| Administrator/Autor: Orte im Klassenzimmer | Gültige Kontenstandorthierarchie und Sitzungszuweisungen | Verwenden Sie gültige Werte für den Stadt-/Standortfilter. location IDs sind hierarchische Werte, kein willkürlicher Text |
| Autor/Administrator: Lernprogramme | Verbesserte/adaptive Konfiguration und zugehörige LOs | Enhanced-Programme werden in der Standardeinstellung ignoreEnhancedLP weggelassen. Untergeordnete Inhalte benötigen möglicherweise das übergeordnete Lernprogramm oder die Zertifizierungsbehandlung. |
| Administrator: externe Katalogfreigabe | Angenommene Freigabe, Ablauf, Registrierungsobergrenze, Konfiguration des Empfangskontos | Ein Quellkontenkatalog kann von einem Teilnehmer mit einem empfangenden Konto nicht automatisch verwendet werden. |
| Autor/Administrator: Ausweise | Abzeichen an die entsprechende LO-Instanz oder Kenntnisstufe angehängt | instances.badge ist configuration; verdiente Abzeichen sind ein separates BenutzerAbzeichen-Anliegen |

### Externe Freigabe ist kein anonymer Zugriff.

Die öffentliche Produktdokumentation beschreibt die Katalogfreigabe zwischen ALM-Konten: der empfangende Administrator nimmt die Freigabe an. Ein Katalog wird entweder intern oder extern freigegeben, nicht beides, und der Standardkatalog kann nicht extern freigegeben werden. Die Freigabe kann Registrierungsobergrenzen und ein Ablaufdatum haben. Eigentum, Bearbeitungsbeschränkungen und Aktualisierungsverteilung unterscheiden sich für erfasste Inhalte. Mit Ablauf-/Freigabe können erworbene LOs eingestellt und neue Registrierungen blockiert werden, ohne das gleiche Verhalten für vorhandene Teilnehmer zu implizieren.

Verwenden Sie die IDs, die in dem Konto zurückgegeben werden, dessen Token die Anforderung durchführt. Bei erworbenen Katalogen bitten Sie den Administrator des empfangenden Kontos, die Freigabe, Annahme und Verfügbarkeit von Inhalten zu bestätigen. Wiederholen Sie den entsprechenden Lesevorgang nach einer Konfigurationsänderung. verbundenen Konten werden möglicherweise nicht genau zur gleichen Zeit aktualisiert.

### Was die integrierte Teilnehmer-Benutzeroberfläche tut, das diese Endpunkte nicht tun

Die ALM-Benutzeroberfläche kombiniert Kataloge mit Startseitenkonfiguration, Registrierungsdaten, Empfehlungen, Verfügbarkeit von Instanzen/Sitzungen, E-Commerce, Branding und anderen Services. Eine API-Liste ist keine serialisierte Kopie der vollständigen UI-Seite. Behandeln Sie Benutzeroberflächen-/API-Nichtübereinstimmungen zuerst als Konfigurations-/Kontextuntersuchung und nicht automatisch als Fehler aufgrund fehlender Datensätze.

## Authentifizierung, Regionen und Grenzen für die öffentliche Nutzung

Für alle sieben Vorgänge ist ein gültiges OAuth-Bearer-Token erforderlich. Verwenden Sie den am wenigsten privilegierten unterstützten Bereich: **Teilnehmer:read** für Teilnehmererlebnisse und **Administrator:read** für unterstützte administrative Lesezugriffe. Das Token muss für das richtige Konto, die richtige Anwendungsberechtigung und die richtige regionale Bereitstellung ausgestellt werden.

### Testen in der Swagger-API-Referenz

Öffnen Sie die Referenz für die Region, die Ihr Adobe Learning Manager-Konto hostet. Verwenden Sie für Autorisierungs- und API-Anfragen denselben regionalen Host. Wenn Sie sich nicht sicher sind, welche Region Sie verwenden sollen, bitten Sie Ihren Administrator, die Anmelderegion Ihres Kontos zu bestätigen.

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

1. Wählen Sie in **Rolle auswählen** die Option **Teilnehmer** oder **Administrator**, wie für den Endpunkt angegeben. Wählen Sie **Autorisieren** aus und melden Sie sich beim entsprechenden Konto an. Durch Auswahl einer Rolle in der API-Referenz ändern sich die angezeigten Endpunkte. der Anwendung werden keine zusätzlichen Berechtigungen erteilt.
2. Erweitern Sie **catalog**, und öffnen Sie den Endpunkt, den Sie testen möchten. Geben Sie den erforderlichen Pfad und die Abfragewerte ein. Bei Endpunkten, die einen JSON-Text akzeptieren, fügen Sie den Beispieltext in das Feld Textkörper anfordern ein, nachdem Sie die Beispielwerte durch Ihre Testkontodetails ersetzt haben.
3. Wählen Sie **Testen!** , um die Anforderung zu senden. Sie können die für Ihre Rolle und Ihr Konto verfügbaren Endpunkte ausprobieren. Überprüfen Sie **Anforderungs-URL**, den generierten **Curl**-Wert sowie den Antwortstatus und den Text auf derselben Seite. Vergewissern Sie sich, dass die Anforderungs-URL den regionalen Host Ihres Kontos verwendet.
4. Entfernen Sie alle Zugriffstoken und persönlichen Daten aus der Anforderungs-URL, dem Curl-Wert oder der Antwort, bevor Sie sie freigeben.

`POST /learningObjects/query` ruft Daten ab, ohne sie zu ändern. Fügen Sie die Filter-JSON in das Textfeld ein, und geben Sie `include`-, Sortier- und Paging-Werte in die Abfragefelder ein.

### Authentifizierte Teilnehmer, kein öffentlicher anonymer Katalog-Feed

Die Referenz beschränkt Teilnehmer-APIs explizit auf Workflows, an denen ein vollständig lizenzierter/registrierter Teilnehmer mit einem gültigen Benutzertoken beteiligt ist. Sie dürfen nicht unverändert für anonyme Besucher, nicht angemeldete Benutzer oder Zugriff auf freigegebene Benutzer wiederverwendet werden. Ein öffentlich lesbares Entwicklerhandbuch macht **not** die API ohne Authentifizierung öffentlich lesbar.

Halten Sie Administrator-Tokens und Geheimnisse des OAuth-Clients außerhalb von Browser-Code, Bundles mobiler Anwendungen, URLs, Analysen, Screenshots und Beispielen. Ein Backend-Proxy selbst autorisiert nicht die erneute Veröffentlichung beschränkter Inhalte oder die Verwendung eines Teilnehmer-Tokens für nicht verbundene Besucher. Bestätigen Sie die entsprechende unterstützte nicht angemeldete Produktfunktion mit Adobe für diesen Anwendungsfall.

### Kopfzeilen

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Senden Sie für die Abfrage &quot;POST&quot; auch Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

GET-Anforderungen haben keinen Anforderungstext. Verwenden Sie das für Ihre Anwendung geeignete OAuth-Setup. Wenn Sie in der Rollenauswahl der Dokumentation &quot;Admin&quot; auswählen, ändert sich die angezeigte API-Referenz, nicht die Berechtigungen eines vorhandenen Tokens.

## Anforderungen, Antworten, IDs, Seitenumbruch und Einschränkungen

### Öffentliche Identifizierungen

- Katalog-IDs sind Zeichenfolgen mit häufig numerischer Darstellung, z. B. **123**. Verwenden Sie die von der API zurückgegebenen IDs, anstatt Aliase zu synthetisieren.
- LO-IDs enthalten ihr Präfix für den öffentlichen Typ, z. B. **course:77341** oder **learningProgram:9102**. Eine reine Datenbanknummer ist keine öffentliche LO-ID.
- Der Ressourcentyp bleibt **learningObject** in JSON-Antworten. Es ist nicht der Kurs; Die bestimmte Art ist in **attributes.loType** enthalten.
- LO-Instanz-, Registrierungs-, Kenntnisstufen- und Ressourcen-IDs sind separate Identifizierungen. Leiten Sie keine Instanz-ID von einem anderen ab, oder übergeben Sie keine Instanz-ID an einen LO-Endpunkt.
- Behandeln Sie jede ID als Zeichenfolge und verwenden Sie einen URL-Generator zum Codieren von Pfad-/Abfragewerten. Behalten Sie die exakte vom Dienst zurückgegebene ID bei.

### JSON:API-style-Ressourcenstruktur

Katalogantworten und LO-GET/Abfrageantworten platzieren Datensätze unter **Daten**. Skalare Geschäftsfelder befinden sich unter **Attributen**, und die Verknüpfung mit verwandten Ressourcen unter **Beziehungen**. Eingeschlossene Ressourcen werden normalerweise in einer **eingeschlossenen**-Sammlung der obersten Ebene platziert.

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Dies ist eine bewusst verkürzte illustrative Detailantwort, keine umfassende Feldgarantie. Listen geben ein Array in Daten zurück. Einzelne Datensatzlesevorgänge geben eine Ressource zurück, wenn der Vorgang erfolgreich war. Fehlende optionale Attribute/Beziehungen und Nullwerte müssen behandelt werden.

**Ausnahme:** isMemberOfVisibleCatalogs gibt ein direktes **ID-to-boolean JSON-Objekt** zurück, nicht Daten/Ressourcen. Führen Sie es nicht in einen generischen JSON:API-Listendecoder ein.

Lösen Sie eingeschlossene Datensätze nach **(Typ, ID)** auf, nicht nach Arrayposition oder ID allein. Ein Include fordert zugehörige Ressourcen, keine zusätzlichen Skalarspalten; localizedMetadata ist ein Attribut, kein Beziehungseinschluss.

### Seitenumbruch nach Endpunkt

| Endpunkt | Erstanforderung | Weiter | Nicht annehmen |
| --- | --- | --- | --- |
| /catalogs | page\[offset]=0 und page\[limit]=10 | Folgen Sie dem angegebenen nächsten Link, falls vorhanden. andernfalls wird der Abstand um die angeforderte Seitengröße bis zu einer leeren Abschlussseite erhöht. | Cursor-Unterstützung Eine Seite ist das gesamte Kataloginventar. |
| GET /learningObjects | Seite\[Cursor] bei der ersten Anforderung auslassen | Den zurückgegebenen nächsten Cursor/Link mit derselben Rolle, denselben Filtern, Einschlüssen und derselben Sortierung verwenden | page\[offset] Unterstützung, ein numerischer Cursor, ein stabiler Snapshot oder eine gespeicherte Position für eine spätere Synchronisation |
| POST /learningObjects/query | Erste POST ohne Cursor | Wiederholen Sie die POST mit denselben Text- und Abfrageoptionen, und fügen Sie die zurückgegebene Seite hinzu\[Cursor] | Ein zurückgesandter Link kann sicher als GET verfolgt werden. Textkörper der POST werden in den nächsten Verknüpfungen nicht codiert |
| /relatedLOs | limit=5 (Standardeinstellung) | Keine veröffentlichte Cursor-/Offset-Fortsetzung | Diese meta.count-Angabe bedeutet, dass alle Ergebnisse durchgeblendet werden können. |
| Vorgänge mit einem Datensatz und Mitgliedschaft | Kein Seitenumbruch | Nicht zutreffend | Durch das Hinzufügen von Seitenparametern wird ihr Bereich erweitert. |

Eine kurze Seite bedeutet nicht unbedingt, dass der Scan abgeschlossen ist: Sichtbarkeit oder das Laden von Ressourcen kann zurückgegebene Datensätze reduzieren. Bevorzugen Sie den tatsächlichen nächsten Cursor/Link. Schützt euch vor wiederholten Cursorn, doppelten IDs und unendlichen Schleifen. Cursor sind anforderungskontextspezifisch; sie nicht auf mehrere Rollen oder geänderte Filter aufteilen, ändern oder wiederverwenden.

Bei einem geplanten vollständigen Bestand starten Sie bei jedem Durchlauf eine neue Anforderungssequenz und fügen Sie sie hinzu oder aktualisieren Sie sie nach (Typ, ID). Diese sieben Vorgänge stellen keinen gespeicherten Änderungsstrom oder Löschfeed her. Speichern Sie keinen End-of-Run-Cursor und beschreiben Sie die nächste Ausführung als garantierte inkrementelle Synchronisation.

### Seitengrößen und Anforderungslimits

| Limit | Veröffentlichte Referenz/konservative Integrationseinstellung | Hinweise zur Verwendung |
| --- | --- | --- |
| Standardseitenformat | 10 | Gilt, wenn page\[limit] ausgelassen wird |
| Seitengröße mit nicht leerem Include | Verwenden Sie höchstens 10 | Ein größerer Wert wird mit PAGE\_LIMIT\_OVER\_MAX abgelehnt. |
| Seitengröße ohne Include | Der API-Referenztext beschreibt maximal 10 | Listen- und Abfrageoperationen akzeptieren auch bis zu 100, wenn include nicht vorhanden oder leer ist. Behandeln Sie dies als Verwendungshinweis und nicht als bedingungsloses übertragbares Limit. |
| Katalog-/LO-ID-Stapel | Höchstens 10 | Explizite ID-Lesevorgänge verwenden einen ID-Nachschlagepfad. Listen-Seitenumbruch ist keine Möglichkeit, diese Obergrenze zu erhöhen |
| Stapel mit Mitgliedschafts-IDs | Erforderlich; höchstens 10 eingereichte IDs | Ausgabetasten werden dedupliziert; Wenn die Höchstzahl zählt, werden durch Kommas getrennte IDs gesendet, sodass Duplikate das Senden einer größeren Anforderung nicht rechtfertigen. |
| Jeder gepunktete Include-Pfad | Maximal 7 Segmente | Der Abschluss erfolgt pro durch Kommas getrenntem Pfad. |
| sortLanguage | Höchstens 4 Werte | Überschusswerte werden zurückgewiesen |
| Erweiterte Tag-/Beschriftungsausdrücke | Siehe Abfrage &quot;POST&quot; | Höchstens 10 UND-Zeilen und höchstens 20 ODER-Alternativen pro Zeile |
| Ergänzende Empfehlungen / Lernprogramme | Standardgrenzwert ist 5 | Die API begrenzt diese beiden Ergebnismodi auf 10 |

Für tragbare Beispiele verwendet dieses Handbuch **Seite\[limit]=10**. Wenn ein Vorgang eine Seitengröße von 100 zulässt, gilt diese Größe nur, wenn die Anforderung keine Aufnahme enthält. Mit include ist das Maximum 10, und ein größerer Wert gibt PAGE\_LIMIT\_OVER\_MAX (Titel `Page limit exceeded`) zurück. Diese Regel ist in die API integriert und variiert nicht je nach Konto oder Region. Durch das Hinzufügen von include zu einer zuvor aktiven Anforderung mit größeren Seiten wird diese daher ungültig. Gehen Sie nicht davon aus, dass eine 100-Datensatz-Seite 100 IDs zulässt.

### Angebotstarife für Anfragen

Die folgenden Raten sind die Werte, die in der API-Referenz für jeden Vorgang und jede Rolle angezeigt werden. Es handelt sich um informative Labels, nicht um erzwungene Einschränkungen, die von Adobe Learning Manager konfiguriert werden und die nach Konto, Anwendung oder Benutzer variieren können (siehe den Hinweis zu Anforderungsbeschränkungen oben in diesem Handbuch). **U/min** bedeutet Anforderungen pro Minute; **rph** bedeutet Anfragen pro Stunde. Beschleunigen Sie Ihre Integration konservativ und berücksichtigen Sie HTTP 429.

| Vorgang | Teilnehmerreferenz | Administratorreferenz |
| --- | --- | --- |
| GET /catalogs | 10 U/min | Keine Rate pro Vorgang, die in dieser Ansicht veröffentlicht wurde |
| GET /catalogs/{id} | 15 U/min | Keine Rate pro Vorgang, die in dieser Ansicht veröffentlicht wurde |
| GET /learningObjects | 70 U/min | 500 rph |
| GET /learningObjects/{id} | 15 U/min | 500 rph |
| GET /learningObjects/{id}/relatedLOs | 15 U/min | Nicht unterstützt |
| GET /learningObjects/isMemberOfVisibleCatalogs | 15 U/min | Nicht unterstützt |
| POST /learningObjects/query | 70 U/min | Nicht unterstützt |

Das Fehlen einer veröffentlichten Nummer ist nicht unbegrenzt zugänglich. Vorgänge ohne eigenes Limit teilen sich ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode, sodass Aufrufe an verschiedene Endpunkte, die dieselbe Methode verwenden, auf dasselbe Limit angerechnet werden. Honor Retry-After, sofern vorhanden, und Verwendung von begrenztem Back-Off mit Jitter für Drosselung. Vermeiden Sie einen separaten Detailaufruf pro Datensatz für jede Karte, wenn die Listenergebnisse und die angestrebten Includes ausreichen.

### Pfade und Felder einschließen

Die LO-Endpunkte akzeptieren Beziehungen wie **Instanzen**, **Qualifikationen.QualifikationLevel.Qualifikation**, **Autoren** und **erforderlicheLOs**. Eine Teilnehmerdetailanforderung kann auch **Registrierung** verwenden. Überprüfen Sie tiefere Pfade anhand des zugehörigen Ressourcenmodells und der aktuellen Rolle.

Beispiele:

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

Der Pfad &quot;**loResources**&quot; ist für LO **-Listen- und POST-Abfragevorgänge &quot;**&quot; als veraltet/nicht verfügbar gekennzeichnet. Die Verwendung kann abgelehnt werden, auch als verschachtelter Pfad wie &quot;instances.loResources&quot;. Rufen Sie stattdessen die entsprechende Detail-/Instanzressource ab und überprüfen Sie, ob die Include-API-Referenz dieses Endpunkts vorhanden ist. Versprechen Sie nicht, dass die Auflistung aller Kursmodule nur deshalb unterstützt wird, weil eine Modulbeziehung an einer anderen Stelle im Graf besteht.

Kataloglisten-/Detailanforderungen veröffentlichen **keinen Include-Parameter**, obwohl die Katalogfeldliste eine Seitenbeziehung legt. Gehen Sie nicht davon aus, dass ein Include nur deshalb akzeptiert wird, weil es im Ressourcenmodell angezeigt wird.

Verwenden Sie `fields[learningObject]=loType,localizedMetadata`, wenn Sie ausgewählte Felder benötigen. Überprüfen Sie die Feldnamen in der Swagger-API-Referenz, und behandeln Sie zusätzliche oder nicht verfügbare Werte sicher. Durch das Auswählen von Feldern werden die Zugriffsberechtigungen des Anrufers nicht geändert.

### Mit include können Sie zugehörige Informationen abrufen.

> **Hinweis:** Beispiele verwenden Beispiel-IDs und gekürzte Antworten. Ersetzen Sie IDs durch Werte aus Ihrem Konto. Verfügbare Felder und zugehörige Informationen hängen von den Berechtigungen des Anrufers und den Kontoeinstellungen ab.

#### Vor dem Hinzufügen eines Includes zu lesende JSON-Schlüssel

| Frage | Antwort auf eine einzelne Ressource | Listenantwort |
| --- | --- | --- |
| Wo ist die primäre Ressource? | **Daten** | Jeder Eintrag in **data\[]**; data\[0] ist nur ein Beispiel, nicht das gesamte Ergebnis. |
| Was ist das für eine Ressource? | **data.type** | **Daten\[Index].Typ** |
| Wo ist seine ID? | **data.id** | **Daten\[Index].id** |
| Wo befinden sich normale Feldwerte? | **data.attributes** | **Daten\[Index].attribute** |
| Wo ist die Verbindung einer Beziehung? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Wo sind die entsprechenden Ressourcen vollständig enthalten? | **auf oberster Ebene enthalten\[]** | Derselbe **der obersten Ebene enthalten\[]**, der von allen primären Datensätzen gemeinsam genutzt wird |
| Wo ist der Anzeigename eines LO? | **data.attributes.localizedMetadata\[].name** | **Daten\[Index].attributes.localizedMetadata\[].name** |

Die Daten einer Beziehung können ein **{type,id}**-Objekt, ein Array solcher Objekte oder null/leer sein. Ein Typ/ID-Verknüpfungsobjekt ist nicht das vollständige zugehörige Objekt. Die vollständigen Attribute werden, wenn sie zurückgegeben werden, durch Übereinstimmungen von **Typ und ID** in Included gefunden, nicht durch Verwendung von included\[0]. Ein learningObject verwendet Beziehungen wie Kenntnisse, Instanzen, Autoren und SubLOs. localizedMetadata ist ein Attribut, daher kann es nicht mit `include` erweitert werden.

#### Beginnen Sie mit einem unvoreingenommenen Anruf und erweitern Sie dann absichtlich

1. Rufen Sie den unterstützten Endpunkt &quot;**&quot; ohne &quot;include**&quot; auf, und bestätigen Sie die Rolle/das Konto, den primären Datentyp, die benötigten Attribute und jede tatsächlich zurückgegebene Beziehungsverknüpfung.
2. Wenn die gewünschte Beziehung fehlt, schließen Sie nicht sofort, dass kein zugehöriger Datensatz vorhanden ist. Bei einigen standardmäßigen/teilweisen Antworten entfällt die Verknüpfung. Inspect das Ressourcenmodell im Verweis unter der **gleichen Rolle** und bestätigen Sie, dass die vom Endpunkt veröffentlichten Inhalte enthalten sind.
3. Fordern Sie einen gültigen Beziehungsnamen an, z. B. include=instances auf einem learningObject. Vorhandene Filter, Sortierung, Seitengröße und Rolle unverändert lassen. **?include= verwenden...**, wenn keine Abfrageparameter vorhanden sind; **\&amp;include= verwenden...**, wenn bereits eine Abfragezeichenfolge vorhanden ist.
4. Lesen Sie die `relationships.<name>.data` der primären Ressource. Lösen Sie jede Verknüpfung für das flache eingeschlossene Array durch das Paar **(type,id)** auf, und lesen Sie dann die Attribute der übereinstimmenden Ressource.
5. Inspect die eigenen Beziehungen der zugeordneten Ressource oder die Feldliste an. Erweitern Sie den ursprünglichen Include-Pfad um einen Punkt und den Namen der **nächsten Beziehung**, nicht um den Typ, die ID oder den Attributnamen.
6. Wiederholen Sie diesen Vorgang nur für die Informationen, die Sie tatsächlich benötigen. Die Tiefe &quot;Pfad einschließen&quot; ist auf sieben Segmente begrenzt. Ein syntaktisch gültiger Pfad überschreibt immer noch keine Berechtigungen, nicht verfügbaren Daten, Endpunktbeschränkungen oder Funktionskonfigurationen.

In den Beispielen werden zur besseren Lesbarkeit die übergeordneten Pfade und die tiefer liegenden Pfade explizit aufgeführt. Verlassen Sie sich nicht auf eine angenommene Bestellung im Lieferumfang. Eine tiefere zusammengesetzte Antwort bleibt **flach auf oberster Ebene enthalten**; ALM muss nicht das gesamte skill-Objekt in das vollständige skillLevel-Objekt verschachteln.

#### Pfadgrammatik: nur Beziehungsnamen

| Wert einschließen | Interpretation |
| --- | --- |
| **Instanzen,Autoren** | Zwei gleichrangige Beziehungen vom primären learningObject |
| **skills.skillLevel.skill** | Befolgen Sie die LO-Kenntnisse, dann learningObjectSkill.skillLevel, dann skillLevel.skill |
| **instances.badge** | LO-Instanzen folgen und die Badge-Beziehung jeder Instanz |
| **data.relations.instances** | Falsch: JSON-Antwortcontainerschlüssel sind keine Include-Path-Segmente |
| **instances.attributes.state** | Falsch: state ist ein Attribut, das nach dem Auflösen des zugehörigen Objekts gelesen werden soll |
| **included.instances** | Falsch: eingeschlossen ist ein Antwort-Container, keine Beziehung |

Komma bedeutet &quot;schließen Sie auch diesen separaten Pfad ein&quot;. Punkt bedeutet &quot;entlang dieser Beziehungskette fortfahren&quot;.

#### Includes hinzufügen, ohne die Anforderung zu ändern

Beim Hinzufügen von &quot;`include`&quot; bleiben die ursprünglichen Filter, die Sortierung und die Seitengröße erhalten. Beginnen Sie bei der Änderung der Include-Pfade auf der ersten Seite. Behalten Sie beim Lesen der restlichen Seiten die Änderungen bei.

Fügen Sie für `POST /learningObjects/query` der URL `include` hinzu. POST und JSON-Filterkörper unverändert lassen.

#### Fehlende Daten und nicht unterstützte Includes

- Kein enthaltener Schlüssel bei einer sauberen Antwort ist normal. Keine Beziehungsverknüpfung bei einer sauberen Antwort ist keine universelle Garantie dafür, dass es keine Beziehung gibt.
- Wenn eine Beziehung explizit null/leer ist, ist in diesem Kontext möglicherweise kein zugehöriger Datensatz vorhanden. Wenn eine gültige Verknüpfung vorhanden ist, aber ihr gesamtes Objekt fehlt, behandeln Sie sie als ungelöst, anstatt vorzugeben, dass ihre Attribute vorhanden sind.
- Ein Modell mit Beziehungen beweist nicht selbst, dass **dieser Endpunkt/diese Rolle** Include unterstützt. Überprüfen Sie zuerst die Endpunktparametertabelle.
- Erstellen Sie keine Anschlussendpunkte durch Pluralisieren von Typ oder Splitting-IDs. Verwenden Sie nur separat dokumentierte Detail-APIs für die zurückgegebene Ressourcenfamilie und die zulässige Rolle oder einen unterstützten verwandten Link. Bevor Sie ein Bearer-Token an eine zurückgegebene URL senden, erzwingen Sie Ihre genehmigte Ursprungs- und Autorisierungsrichtlinie.
- Ungültige Beziehungsnamen können MODEL\_PATH\_DOESNT\_EXIST; Über-Deep-Pfade können zu TOO\_LONG\_MODEL\_PATH führen. Andere Endpunktbeschränkungen können als BAD\_REQUEST fehlschlagen. Inspect-Fehlerfelder enthalten eine Standardeigenschaft für Fehler, anstatt anzunehmen, dass jede Antwort eine Standardfehlereigenschaft aufweist.
- Mit &quot;Einschließen&quot; können Sie eine zulässige größere Seite auf die normale 10-Datensatz-Obergrenze reduzieren. Beginnen Sie mit Seite\[limit]=10, und behalten Sie den normalen Seitenumbruch bei. , einschließlich einer zugehörigen Sammlung, ist nicht der Nachweis, dass jeder zugehörige Datensatz ohne seine eigenen Grenzen zurückgegeben wird.
- Hierbei handelt es sich um exemplarische Vorgehensweisen in Form von Lesevorgängen, nicht um den Nachweis des abgeschlossenen Lernprozesses, einer erworbenen Berechtigung, der aktuellen Berechtigung oder der Berechtigung, die Daten öffentlich legen.

#### Include-Support-Map für Katalog-API

| Vorgang | Veröffentlichte einschließen für | Eindeutiger Anruf/erste Erweiterung | Nützlicher tiefer liegender Pfad oder Alternative |
| --- | --- | --- | --- |
| GET /catalogs | Keine Rolle | GET /catalogs?page\[limit]=10 | Katalogattribute lesen query learningObjekte mit filter.catalogIds für Inhalt |
| GET /catalogs/{id} | Keine Rolle | GET /catalogs/123 | Die Seitenbeziehung in der Feldliste erstellt keinen Include-Parameter. |
| GET /learningObjects | Teilnehmer und Administrator | Hinzufügen von include=skills zu einer zulässigen Liste | skills.skillLevel.skill instances.badge; Einschränkungen der Liste beachten |
| GET /learningObjects/{id} | Teilnehmer und Administrator | Include=Instanzen zum LO-Detail hinzufügen | instances.badge; skills.skillLevel.skill |
| GET /learningObjects/{id}/relatedLOs | Nur Teilnehmer | include=skills zur zugehörigen Liste hinzufügen | skills.skillLevel.skill, je nach Sichtbarkeit |
| GET /learningObjects/isMemberOfVisibleCatalogs | Keine Rolle | Abfrage &quot;Kurs-IDs&quot; direkte boolesche Karte | Keine JSON:API-Ressourcenliste und kein Include-Parameter |
| POST /learningObjects/query | Nur Teilnehmer | &quot;Einschließen&quot; zur URL hinzufügen, nicht zum Filtertext | skills.skillLevel.skill Keep-Methode und Filterkörper bei Fortsetzung |

Die **Kataloge** und **localizedMetadata** eines LO sind Attribute und keine einzuschließenden Beziehungen. Senden Sie weder include=catalogs noch include=localizedMetadata, um Katalogdefinitionen/Übersetzungen anzufordern. Lesen Sie &quot;attributes.localizedMetadata&quot; und verwenden Sie den separat dokumentierten Katalog, der gelesen wird, wenn Katalogdefinitionen erforderlich sind. Der Endpunkt muss include unterstützen, selbst wenn sein Modell einige Beziehungen enthält.

#### Katalogbeispiel A: Liste der sauberen Lernobjekte

Dieses Beispiel ist eine Seite mit sichtbaren Kursen für die autorisierte Rolle. Alle Werte sind anschaulich; Die Standardausgabe kann abweichen. Der primäre Ressourcentyp ist learningObject, &quot;attributes.loType&quot; gibt &quot;course&quot; an.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      }
    }
  ]
}
```

Lesen Sie **data\[index].attributes.localizedMetadata\[]** und wählen Sie das gewünschte Gebietsschema aus, um einen Anzeigenamen zu erhalten. Zum Lesen eines bereits vorhandenen Attributs ist keine Include-Angabe erforderlich. Die verkürzte Antwort hat absichtlich keine Qualifikationsverknüpfung. Überprüfen Sie das learningObject-Modell: Die Beziehung **skills** zielt auf learningObjectSkill ab, nicht auf die direkte Kenntnis.

#### Katalogbeispiel B: die Qualifikations-Tag-Datensätze einschließen

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

Der Pfad &quot;**data\[0].relations.skills.data\[0]**&quot; identifiziert einen learningObjectSkill-Datensatz. Übereinstimmungstyp=learningObjectSkill und id=course:77341_410 sind enthalten. Die **attribute.credits** beschreibt den Beitrag des LO; Es ist nicht der Name der Fähigkeit. Befolgen Sie zum Ermitteln der Level- und Skill-Definition die **skillLevel**-Beziehung dieser Ressource und dann die **skill**-Beziehung der skillLevel.

#### Katalogbeispiel C: die Definition von Kenntnissen und Stufen erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

| Von | Beziehungsgestänge | Objekt vollständig abgleichen | Lesewert |
| --- | --- | --- | --- |
| Jedes primäre LO | relations.skills.data\[] | learningObjectSkill, entsprechende ID | attributes.credits |
| Jedes übereinstimmende Kenntnistag | relations.skillLevel.data | skillLevel, Matching-ID | attributes.name / level |
| Jede übereinstimmende Ebene | relations.skill.data | Kenntnisse, passende ID | attributes.name |

Unter data\[0].relations.skills.data\[0].skillLevel.skill ist kein vollständiges Qualifikationsobjekt verschachtelt. Diese Datenelemente sind **Identifizierungen**, und die vollständigen Objekte bleiben unverändert darin enthalten.

Wiederholen Sie diese Schritte für jedes Lernobjekt und jedes verknüpfte Kenntnistag. Wenn sich ein Element nicht in `included` befindet, zeigen Sie die Details als nicht verfügbar an. Behandeln Sie einen fehlenden Wert nicht als Null-Credits oder als fehlende Kenntnisse.

#### Eine weitere Verzweigung: konfigurierte Kennzeichen in LO-Instanzen

| Start | Erste Erweiterung | Tiefenausdehnung | Bedeutung |
| --- | --- | --- | --- |
| LO-Details | include=instances | include=instances,instances.badge | Instanzkonfiguration und konfigurierte Kennzeichendefinition |
| Teilnehmer-LO-Details | include=enrollment | Inspect erweitert das Registrierungsmodell nur für Teilnehmer | Persönliche Anmeldung, keine kontoweite Liste |
| LO-Liste/Abfrage | include=skills | include=skills,skills.skillLevel,skills.skillLevel.skill | Kenntnisse-Tag zur Kenntnisstufe; Listeneinschränkungen gelten weiterhin |

Konfigurierte Instanz-Abzeichen sind kein Beweis dafür, dass der Teilnehmer sie verdient hat. Verwenden Sie das entsprechende userBadge read für verdiente Auszeichnungen. Das Administrator-LO-Modell veröffentlicht nicht die Nur-Teilnehmer-Registrierungsbeziehung; Kopieren Sie den Teilnehmerpfad nicht in ein Admin-Include, nur weil die URL gleich aussieht.

**Wichtig:** Verwenden Sie `loResources` oder `instances.loResources` nicht in der Lernobjektliste oder der Abfrage der POST. Verwenden Sie eine unterstützte Detail- oder Instanzanfrage, wenn Modulinformationen benötigt werden, und überprüfen Sie die zulässigen Beziehungen in der Swagger-API-Referenz.

#### Umwandeln einer POST in eine Abfragedatei ohne Änderung der Körperform

Die schreibgeschützte Abfrage enthält Filter in einem flachen JSON-Objekt, und die erweiterte Abfrage fügt &quot;include&quot; in der URL hinzu. Die folgende erweiterte Form wird angezeigt: Um es sauber zu machen, entfernen Sie nur den Parameter include query und lassen Sie die Methode/den Haupttext unverändert.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

Fügen Sie include nicht in data.attributes ein, oder wandeln Sie den Filtertext in eine JSON:API-Ressourcenantwortstruktur um. Behalten Sie den Haupttext/die Hauptmethode, die Rolle, die Sortierung und den Include-Code bei, wenn Sie einem zurückgegebenen Cursor für eine POST-Abfrage folgen.

## Ressourcenfelder und Beziehungen

Die folgenden Feldtabellen sind eine Momentaufnahme der beiden veröffentlichten Rollenmodelle. **Beide** bedeutet, dass das Feld in beiden Modellen veröffentlicht wird, nicht, dass jedes LO einen Wert hat, der nicht NULL ist. Funktionsabhängige, LO-typspezifische, fehlende und leere Werte sind normal.

### Katalog

Die Ressource verfügt über ID (Zeichenfolge) der obersten Ebene, Typ (Katalog), Attribute und jede zurückgegebene Beziehungsverknüpfung. Das Katalogstatusvokabular ist **aktiviert/deaktiviert**, im Gegensatz zum **veröffentlichten/abgelaufenen**-Vokabular eines LO.

| Attribut | Typ | Bedeutung |
| --- | --- | --- |
| `contentImageUrl` | Zeichenfolge | Inhaltsbild-URL für den Katalog |
| `dateCreated` | Zeichenfolge | Datum, an dem der Katalog erstellt wurde. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateUpdated` | Zeichenfolge | Änderungsdatum des Katalogs. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `description` | Zeichenfolge | Beschreibung des Katalogs |
| `imageUrl` | Zeichenfolge | Miniatur-URL für den Katalog |
| `isDefault` | boolesch | Ist dies der Standardkatalog? |
| `isInternallySearchable` | boolesch | Kann der Katalog intern gesucht werden? |
| `isListable` | boolesch | Ist sie für Anzeigezwecke verfügbar? |
| `name` | Zeichenfolge | Name des Katalogs |
| `state` | Zeichenfolge | Aktueller Status des Katalogs. Mögliche Werte sind Aktiviert und Deaktiviert |
| `localizedMetadata` | Feld | Array von localizationMetadata-Objekten: lokalisierte Metadaten für den Katalog |

Das Katalogmodell legt auch eine **Seiten**-Beziehung. Keiner der Katalogvorgänge wird veröffentlicht. Eine Katalogressource ist Metadaten und keine eingebettete Liste aller Kurse, die sie enthält. Zum Abrufen von Inhalten fragen Sie **/learningObjects?filter.catalogIds=...** und fordern Sie die gewünschten LO-Typen explizit an.

Behandeln Sie isListable, isInternallySearchable, isDefault und state nicht als austauschbar. Bei keinem dieser Beispiele wird die Berechtigung für eine Registrierung bestätigt. Bevorzugen Sie localizedMetadata, die Ihrem Anzeigegebietsschema und einem dokumentierten Anwendungsfallback entsprechen. Katalogname und Beschreibung sind auch als flache Attribute im veröffentlichten Modell vorhanden.

### Lernobjektfelder

ID der obersten Ebene ist die LO-ID mit dem öffentlichen Präfix. ist learningObject. In der Tabelle wird die Kombination der Teilnehmer- und Admin-Attribute in der Swagger-API-Referenz beschrieben. Verschachtelte Objekte verfügen über eine eigene Feldliste. werden nicht auf das übergeordnete Element reduziert.

| Attribut | Typ | Rolle | Beschreibung |
| --- | --- | --- | --- |
| `adaptiveConfigs` | Feld | Administration | \[erzwungen] Array von adaptiveConfig-Objekten: eine flache Liste der adaptiven Regeln für den Kurs pro Modul (Benutzergruppe). Jeder Eintrag bindet eine loResource an eine Benutzergruppe mit einem obligatorischen Flag. Nur Administrator. |
| `analysisLaunchUrl` | Zeichenfolge | Teilnehmer | Nur Arbeitshilfe und nur bei AI\_COACH: loSubType die LTI-Relaunch-URL zum Anzeigen einer zuvor generierten AI Coach-Analyse oder eine leere Zeichenfolge, wenn noch keine vorhanden ist. |
| `authorDetails` | Feld | Teilnehmer | Array von Autorenobjekten: Angaben zu den Autoren des Lernobjekts |
| `authorNames` | Feld | Beide | Autorennamen des Lernobjekts. Enthält auch ältere Autoren |
| `bannerUrl` | Zeichenfolge | Beide | Banner-URL für das Lernobjekt |
| `catalogLabels` | Feld | Beide | \[erzwungen] Array von catalogLabel-Objekten: Katalogbeschriftungen, die mit dem angegebenen Lernobjekt verknüpft sind |
| `catalogs` | Feld | Beide | \[erzwungen] Die Kataloge, zu denen das Lernobjekt gehört |
| `completionDateSameAsApprovalDate` | boolesch | Beide | Ob das Abschlussdatum mit dem Genehmigungsdatum übereinstimmt |
| `creditDuration` | Tage | Teilnehmer | Kreditdauer des Lernobjekts. Ein numerischer Rohwert, dessen Einheit durch die Kontonomenklatur definiert ist. |
| `dateCreated` | Zeichenfolge | Beide | Erstellungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `datePublished` | Zeichenfolge | Beide | Veröffentlichungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateUpdated` | Zeichenfolge | Beide | Änderungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `downloadable` | boolesch | Beide | Ob das Lernobjekt heruntergeladen werden kann. |
| `duration` | Ganzzahl | Teilnehmer | Dauer des Lernobjekts in Sekunden. Derzeit stellt dieses Feld die Gesamtdauer aller Module im Kurs zum Selbststudium dar. |
| `effectiveModifiedDate` | Zeichenfolge | Beide | Letztes Datum, an dem das Lernobjekt geändert wird. |
| `effectivenessData` | Zeichenfolge | Beide | \[erzwungen] Effektivitätsdaten des Lernobjekts |
| `effectivenessIndex` | Ganzzahl | Beide | Effektivitätsindex eines Lernobjekts |
| `enrollmentType` | Zeichenfolge | Beide | Registrierungstyp eines Lernobjekts. Selbstregistrierung, Vom Manager nominiert, Genehmigung durch Manager und automatische Registrierung |
| `extensionOverrides` | Feld | Beide | \[erzwungen] Array von nativen Extension-Objekten: Modifikationen von Erweiterungen im LO |
| `externalSkillNames` | Feld | Beide | Namen externer Kenntnisse, die einem Lernobjekt zugeordnet sind |
| `gracePeriod` | Ganzzahl | Beide | Nachfrist einer Zertifizierung |
| `gradebookAllModules` | boolesch | Beide | Gibt an, ob das Schulungsmaterial für alle Module im Kurs gilt. |
| `gradebookEnabled` | boolesch | Beide | Ob das Schulungsbuch für den Kurs aktiviert ist |
| `gradebookPassingScore` | Ganzzahl | Beide | Bestehende Punktzahl für das Kurs-Schulungsbuch konfiguriert |
| `gradebookVisibleLearner` | boolesch | Beide | Ob das Schulungsbuch für die Teilnehmer des Kurses sichtbar ist |
| `hasOptionalLoResources` | boolesch | Beide | Ob loResource des angegebenen LO optionale Module enthält |
| `hasPreview` | boolesch | Beide | Ob das Lernobjekt ein Vorschaumodul enthält |
| `imageUrl` | Zeichenfolge | Beide | Miniatur-URL für das Lernobjekt |
| `instanceSwitchEnabled` | boolesch | Beide | Wenn der Instanzwechsel für das Konto aktiviert ist |
| `isAdaptive` | boolesch | Beide | Ob das LO adaptiv ist |
| `isAlternateComplete` | boolesch | Teilnehmer | Ob das LO alternativ von einem anderen LO abgeschlossen wurde |
| `isBookmarked` | boolesch | Beide | Gibt an, ob das Lernobjekt mit einem Lesezeichen versehen ist. |
| `isEnhancedLP` | boolesch | Beide | Ob das Lernprogramm ein erweitertes Lernprogramm ist |
| `isExternal` | boolesch | Beide | Ob das Lernobjekt intern oder extern ist |
| `isMqaEnabled` | boolesch | Beide | Ob mehrere Quizversuche aktiviert sind |
| `isPrerequisiteEnforced` | boolesch | Beide | Ob die Reihenfolge der erforderlichen Lernobjekte in einem Lernobjekt erzwungen wird |
| `isSubLoOrderEnforced` | boolesch | Beide | Ob die Reihenfolge der untergeordneten Lernobjekte in einem Lernobjekt erzwungen wird |
| `localizedMetadata` | Feld | Beide | Array von localizationMetadata-Objekten: Alle lokalisierten Zeichenfolgen wie Name, Beschreibung, Übersicht |
| `loFormat` | Zeichenfolge | Beide | Lieferart des LO z.B. ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | Ganzzahl | Beide | Mindestanzahl von loResources, die zum Abschließen des Kurses verwendet werden müssen |
| `loSubType` | Zeichenfolge | Beide | Typ des Lernobjekts wie ONLINE, F2F, BLENDED, VC oder ACTIVITY-basiert |
| `loType` | Zeichenfolge | Beide | Typ des Lernobjekts wie Kurs, Lernprogramm, Zertifizierung, jobAid |
| `moduleResetEnabled` | boolesch | Beide | Zurücksetzen des Modulfortschritts für dieses Konto aktivieren |
| `modulesMandatory` | boolesch | Beide | obligatorische Module für eine Zertifizierung |
| `multienrollmentEnabled` | boolesch | Beide | Wenn die Mehrfacheinschreibung für das Konto aktiviert ist |
| `prequisiteConstraints` | Feld | Beide | \[erzwungen] Array von prerequisiteConstraints-Objekten: ob Voraussetzungen optional oder obligatorisch sind. Der API-Feldname ist prequisiteConstraints geschrieben. |
| `price` | Tage | Beide | Preis für Lernobjekte |
| `products` | Feld | Beide | \[VERALTET] \[erzwungen] Array von recommendationProduct-Objekten: Empfehlungsprodukte für das LO |
| `rating` | Einspruch | Beide | Bewertungsobjekt: Bewertung eines Lernobjekts |
| `recurred` | boolesch | Beide | Gibt an, ob eine Zertifizierung wiederholt wurde |
| `recurringMonths` | Ganzzahl | Beide | Wiederkehrende Monate einer Zertifizierung |
| `recurVersion` | Ganzzahl | Beide | Wiederkehrende Version einer Zertifizierung |
| `retireOn` | Zeichenfolge | Beide | Datum, an dem das Lernobjekt eingestellt wurde. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `roles` | Feld | Beide | \[VERALTET] \[erzwungen] Array von recommendationRole-Objekten: Empfehlungsrollen für das LO |
| `rootCertificationId` | Zeichenfolge | Beide | Dies ist die ID der Stammzertifizierung der Kette. Dieses Attribut gilt nur für den Zertifizierungstyp |
| `sections` | Feld | Beide | \[erzwungen] Array von Abschnittsobjekten: Abschnitte in einem Lernprogramm |
| `showAggregatedResources` | boolesch | Beide | Auf Lernprogrammebene aggregierte verfassungsmäßige Kursressourcen anzeigen |
| `state` | Zeichenfolge | Beide | Aktueller Status des Lernobjekts. Mögliche Werte sind Veröffentlicht und Abgelaufen . |
| `tags` | Feld | Beide | Mit einem Lernobjekt verknüpfte Tags |
| `unenrollmentAllowed` | boolesch | Beide | Ob der Teilnehmer die Registrierung selbst aufheben darf |
| `uniqueId` | Zeichenfolge | Beide | Eindeutige ID, die einem learningObject vom Autor/Administrator zugewiesen wurde |
| `whoShouldTake` | Feld | Beide | Beschreibung, auf wen sich das LO bezieht. Dies ist derzeit auf Kurse beschränkt. |

### Lernobjektbeziehungen

| Beziehung | Rolle | Ziel / veröffentlichte Bedeutung |
| --- | --- | --- |
| `alternateCompletions` | Teilnehmer | learningObject: LOs, mit denen dieses LO alternativ abgeschlossen wurde. Gibt nur das letzte LO zurück. |
| `authors` | Beide | Benutzer: Autoren des Lernobjekts |
| `enrollment` | Teilnehmer | learningObjectInstanceEnrollment: primäre Registrierungs-ID dieses Lernobjekts für den Benutzer. |
| `instances` | Beide | \[erzwungen] learningObjectInstance: Instanzen, die mit einem Lernobjekt verknüpft sind |
| `prerequisiteLOs` | Beide | \[erzwungen] learningObject: Voraussetzungen eines Lernobjekts |
| `recommendationProducts` | Beide | recommendationProdukt: Empfehlungsprodukte für das LO |
| `recommendationRoles` | Beide | recommendationRole: Empfehlungsrollen für das LO |
| `skills` | Beide | learningObjectSkill: Kenntnisse, die mit einem Lernobjekt verknüpft sind. Für ein Lernprogramm oder eine Zertifizierung werden alle Sub-LO-Kenntnisse vermittelt. |
| `subLOs` | Beide | \[erzwungen] learningObject: untergeordneten Lernobjekten, die in diesem Lernobjekt enthalten sind. |
| `supplementaryLOs` | Beide | \[erzwungen] learningObject: ergänzender Arbeitshilfeinhalt für ein Lernobjekt |
| `supplementaryResources` | Beide | \[erzwungene] Ressource: ergänzende Inhalte für ein Lernobjekt |

**Wichtige Interpretationshinweise:**

- Es ist **kein Attribut für einen einfachen Namen für learningObject** vorhanden. Lesen Sie localizedMetadata\[].name. Wählen Sie das gewünschte Gebietsschema und anschließend einen Anwendungs-/Kontofallback. nicht annehmen, dass die Arrayposition 0 immer mit der Sprache des Teilnehmers übereinstimmt.
- `catalogLabels` beschreibt Beschriftungen, während `catalogs` Katalogmitgliedschaftsinformationen beschreibt. Es gibt auch keinen Grund, `include=catalogs` hinzuzufügen. Rufen Sie Katalogdefinitionen über den unterstützten Katalogendpunkt ab, wenn Sie deren Details benötigen.
- duration ist seconds und wird derzeit als die kombinierte Dauer des Moduls zum Selbststudium beschrieben. Es ist keine garantierte Wanduhrzeit für den Unterricht/das gemischte Lernen. creditDuration hat eine kontodefinierte Nomenklatureinheit. beschriften Sie es nicht als Sekunden, ohne diese Konfiguration zu überprüfen.
- Die Registrierung ist die primäre Registrierungsbeziehung des Teilnehmers, keine unternehmensweite Liste und kein vollständiger Registrierungsverlauf für mehrere Instanzen. Informationen zu Workflows mit mehreren Registrierungen finden Sie in den separaten APIs für Instanz/Registrierung.
- isExtern in Bezug auf ein LO betrifft die externe Natur von LO; Es handelt sich nicht um die interne/externe Benutzerklassifizierung des Teilnehmers.
- Die API-Schreibweise **prequisiteConstraints** ist der veröffentlichte Feldname. Behalten Sie es bei wie veröffentlicht und benennen Sie es nicht in Ihrem eigenen Code in prerequisiteConstraints um.
- Der Verweis markiert mehrere Attribute/Beziehungen **\[erzwungen]**. Ein erzwungenes Feld wird aus der Antwort ausgelassen, es sei denn, Sie fordern es mit dem Abfrageparameter &quot;`enforcedFields`&quot; an, z. B. &quot;`enforcedFields[learningObject]=catalogLabels`&quot; (eine durch Kommas getrennte Liste von Feldnamen für einen Ressourcentyp). Einige mit Tags versehene Felder werden weiterhin ohne Anforderung zurückgegeben. Behandeln Sie sie daher als optional. Schließen Sie nicht ab, dass in jeder referenzierten Beziehung immer ein vollständiges Objekt enthalten ist oder dass jedes Array ausgefüllt ist. Defensiv analysieren.
- Produkte und Rollen in der Referenz als veraltet gekennzeichnet sind. Bevorzugen Sie die Beziehungen &quot;recommendationProducts&quot; und &quot;recommendationRoles&quot; für neue Integrationen.
- Gradebook-Felder beschreiben die Kurskonfiguration. Ein sichtbares gradebookEnabled-Feld ist kein Teilnehmergradbericht. Die Anzeige der Teilnehmer hängt auch von den Einstellungen für die Kurs- und Kontosichtbarkeit ab.
- extensionOverrides und startbezogene URLs sind funktionsabhängig. Führen Sie keinen beliebigen zurückgegebenen Text/HTML als Code aus oder behandeln Sie eine gespeicherte Start-URL nicht als unbefristete öffentliche URL.

### Von den Beispielen verwendete unterstützende Ressourcen

| Ressource | Wichtige Attribute/Beziehungen | Warum es wichtig ist |
| --- | --- | --- |
| learningObjectInstance | startDate, enrollmentDeadline, completeDeadline, unenrollmentDeadline, seatLimit, state, timeZoneCode, locale, localizedMetadata; badge, learningObject, loResources, subLoInstances | Eine Kursdefinition enthält nicht alle verwertbaren Sitzungs-/Instanzdetails |
| learningObjectSkill | Credits, learningObjectId, type; skillLevel | Verknüpfung zwischen einem LO und der ihm gutgeschriebenen Kenntnisstufe |
| skillLevel | name, level, maxCredits; Geschicklichkeit, Abzeichen | Ermöglicht das Auflösen von Kenntnisnamen/Stufen und konfigurierten Kenntnisabzeichen |
| skill | Qualifikationsdefinition erreicht über skills.skillLevel.skill | In der Filterung zu Kenntnissen werden konfigurierte Werte und keine abgeleiteten Schlüsselwörter für Kurstitel verwendet. |
| Benutzer | Benutzer des Autors über Autoren erreicht | Autorennamen und Benutzerdatensätze müssen nicht mit allen alten/externen Autorendarstellungen identisch sein |
| learningObjectInstanceEnrollment | Teilnehmerregistrierung/Fortschrittsdarstellung | Trennung der Ressource vom LO; hier nur im LO-Beziehungskontext des Teilnehmers veröffentlicht |
| badge | Konfigurierte Abzeichendefinition, die über eine Instanz oder Kenntnisstufe erreicht wurde | Die Konfiguration ist kein Nachweis dafür, dass der aktuelle Teilnehmer sie erhalten hat |
| catalogLabel | Name, Beschreibung, obligatorisch, Werte, catalogLabelValueIds | Beschriftungsdefinitionen/Werte unterscheiden sich von der Katalogmitgliedschaft |

## Endpunkt 1: GET /catalogs

**Zweck:** Listenkatalogdefinitionen. **Rollen:** Teilnehmer:read und Administrator:read. **Gibt:** Datenarray von Katalogressourcen zurück. **include:** nicht veröffentlicht. **Anforderungstext:** keiner.

### Parameter

| Parameter | Typ | Erforderlich/Standard | Rolle | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `page[offset]` | Ganzzahl | Optional. `0` | Beide | Startindex der auf der Seite anzuzeigenden Datensätze |
| `page[limit]` | Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Größere Seiten (bis zu 100) können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `sort` | Zeichenfolge | Optional. `"name"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Zulässig: `name`, `-name`, `dateCreated`, `-dateCreated`, `dateUpdated`, `-dateUpdated` |
| `ids` | Feld | Optional | Beide | IDs von Katalogen, für die Daten angefordert werden. Maximal 10 IDs |

In der generischen Sortierbeschreibung werden Empfehlungswerte erwähnt, aber die Katalogsortierung ist auf die tatsächlichen oben zulässigen Katalogwerte beschränkt. Senden Sie -recommendationScore hier nicht.

### Teilnehmer und Administrator

Teilnehmeranfragen werden mit Katalogen überschnitten, die für diesen Teilnehmer sichtbar sind; IDs umgehen diese Prüfung nicht. Administrative Anforderungen verwenden den administrativen Kontext und können von den Teilnehmerergebnissen abweichen. Beschreiben Sie diesen Endpunkt nicht als uneingeschränkte kontoweite Katalogliste für jedes Token. Der Status &quot;Deaktiviert&quot; oder die Präsentations-Flags eines Katalogs sollten nicht mit dem Berechtigungsergebnis eines Teilnehmers verwechselt werden.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Katalogstatus, den Inhalt und die interne Freigabe für die Gruppe des Teilnehmers zu bestätigen.
3. Bitten Sie den Autor, die Veröffentlichung nur zu überprüfen, wenn das Problem den Inhalt im Katalog betrifft.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Erläuternde Antwort

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

In dieser gekürzten Antwort fehlen optionale Felder und Paginierungsmetadaten. Ein Teilnehmer ohne übereinstimmende sichtbare Kataloge kann eine leere erfolgreiche Liste erhalten. Stapelfilter geben möglicherweise weniger Datensätze zurück als angefordert. vergleichen Sie die zurückgegebenen IDs mit den von Ihnen angeforderten IDs, anstatt die Positionskorrespondenz zu übernehmen.

### Unzulässige Anforderungen und Vorbehalte

Verwenden Sie eine unterstützte Sortierung, nicht negative Seitenwerte und maximal 10 IDs. Ein `sort`-Wert außerhalb der zulässigen Liste gibt `FIELD_TYPE_INCORRECT` zurück. Beginnen Sie mit `page[limit]=10`, insbesondere beim Hinzufügen von `include`. Befolgen Sie die Paging-Anweisungen des Endpunkts, um zusätzliche Ergebnisse abzurufen.

## Endpunkt 2: Rufen Sie Metadaten für einen Katalog ab.

**GET /catalogs/{id}**

**Zweck:** Abrufen von Metadaten für einen Katalog. **Rollen:** Teilnehmer:read und Administrator:read. **Gibt:** eine Katalogressource unter Daten zurück. **include/pagination/sort/body:** wurde für diesen Vorgang nicht veröffentlicht.

| Parameter | Standort | Typ | Erforderlich | Bedeutung |
| --- | --- | --- | --- | --- |
| id | Pfad | Zeichenfolge | Ja | Katalog-ID, die von der API abgerufen wurde |

Sowohl Teilnehmer- als auch Administratortoken können Katalogdetails abrufen. Der Teilnehmerzugriff entspricht den Freigaberegeln des Katalogs. Wenn Sie eine Katalog-ID kennen, wird kein Zugriff auf diesen Katalog gewährt.

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Die Administratoranforderung verwendet denselben Pfad und ein Admin:read-Token. Success gibt dasselbe Katalogmodell zurück, aber der Zugriffskontext kann abweichen.

**Fehlervorbehalt:** versprechen keinen einheitlichen 404 für einen unbekannten oder nicht zugänglichen Katalog. Für einen Teilnehmer gibt ein unsichtbarer oder unbekannter Katalog HTTP 400 mit einem generischen Fehler wie `ERROR_INTERNAL` oder `ERROR_OTHER` zurück. Die Bedingung ist nicht temporär. Korrigieren Sie daher die ID oder die Freigabe des Katalogs, anstatt dieselbe Anforderung erneut zu versuchen. Eine normale Administratordetailanforderung für einen fehlenden Katalog gibt HTTP 400 `OBJECT_DOESNT_EXIST` mit dem Titel `Object doesn't exist` zurück. Ein Fehler bei der Teilnehmersichtbarkeit verwendet HTTP 400 `ERROR_INTERNAL` mit Titel `An internal error occurred`. dies sind unterschiedliche Bedingungen. Beheben Sie nicht autorisierte (401), fehlerhafte Eingaben, unzugängliche/fehlende Daten und generische Fehler eindeutig, wenn die Antwort genügend Informationen liefert. Bevorzugen Sie die Erkennung über die Liste der Teilnehmer/Kataloge, anstatt IDs zu testen.

Um Inhalte aufzulisten, die zu diesem Katalog gehören, verwenden Sie &quot;/learningObjects&quot; mit filter.catalogIds; dieser Detailaufruf bettet nicht jedes LO ein.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Katalog und seine Zielgruppe zu bestätigen.
3. Verwenden Sie eine ID, die von der Katalogliste dieser Rolle zurückgegeben wird. Erweitern Sie die Freigabe nicht, um eine vermutete ID zu beheben.

## Endpunkt 3: GET /learningObjects

**Zweck:** Liste/Abfrage von Lernobjekten. **Rollen:** Teilnehmer:read und Administrator:read mit wesentlich unterschiedlichen Filtern und Ergebnissen. **Gibt:** Datenarray von learningObject-Ressourcen, optional enthaltene Ressourcen und Paginierung/Meta, sofern angegeben, zurück. **Standard-LO-Typ:** nur Kurs. **Haupttext:** keiner.

### Vollständige veröffentlichte Abfrageparametermatrix

| Parameter | Typ | Erforderlich/Standard | Rolle | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Zeichenfolge | Optional | Beide | Zusätzliche verwandte Ressourcen, die mit jedem Lernobjekt zurückgegeben werden sollen (siehe [Verwenden von include zum Abrufen verwandter Informationen](#use-include-to-retrieve-related-information)) |
| `page[cursor]` | Zeichenfolge | Optional | Beide | Cursor, der von der vorherigen Seite zurückgegeben wird und verwendet wird, um dieselbe Anforderung fortzusetzen |
| `page[limit]` | Ganzzahl | Optional. `10` | Beide | Maximale Anzahl der pro Seite anzuzeigenden Datensätze. Die API-Referenz gibt maximal 10 an. Größere Seiten (bis zu 100) können akzeptiert werden, wenn `include` nicht verwendet wird. |
| `filter.loTypes` | Feld | Optional. `"course"` | Beide | Filtern Sie basierend auf dem Typ des Lernobjekts. Zulässig: `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.catalogIds` | Feld | Optional | Beide | Katalog-IDs zum Filtern des Ergebnisses aus |
| `filter.learnerState` | Feld | Optional | Teilnehmer | Filtern Sie basierend auf dem Teilnehmerstatus. Zulässig: `enrolled`, `completed`, `started`, `notenrolled` |
| `filter.bookmarks` | boolesch | Optional | Beide | Gibt an, ob nach Lesezeichen gefiltert werden soll. Bei Auswahl dieses Filters ist kein anderer Filter oder Feld anwendbar, außer `page[limit]`, `page[cursor]` und `include`. |
| `sort` | Zeichenfolge | Optional. `"name"` | Beide | Typ der Sortierung, die auf die Ergebnisse angewendet werden soll. Teilnehmer: `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore`; Administrator: 13, 14, 15, 16, 17, 18, 19, 20`name`&#x200B;`date`&#x200B;`-name`&#x200B;`-date`&#x200B;`dueDate`&#x200B;`effectiveness`&#x200B;`rating`&#x200B;`-rating` |
| `filter.cityName` | Feld | Optional | Teilnehmer | Exakter Ortsname zum Filtern der Ergebnisse |
| `filter.lo.locationId` | Feld | Optional | Teilnehmer | LOs nach Standort-ID filtern (Standardgebietsschema des Kontos). Akzeptiert einen oder mehrere hierarchische Pfadwerte: Nur Land, Land\|Bundesstaat oder Land\|Bundesstaat\|Stadt. IDs werden von /data/filters?type=structuredLocations zurückgegeben. |
| `filter.announcedGroups` | Feld | Optional | Teilnehmer | Ankündigungsgruppen-IDs zum Filtern der Ergebnisse |
| `filter.skillName` | Feld | Optional | Teilnehmer | Exakter Qualifikationsname zum Filtern der Ergebnisse |
| `filter.skill.level` | Feld | Optional | Teilnehmer | Exakte Kompetenzniveaus zum Filtern der Ergebnisse |
| `filter.tagName` | Feld | Optional | Teilnehmer | Exakter Tag-Name zum Filtern der Ergebnisse |
| `language` | Feld | Optional | Teilnehmer | Zu berücksichtigende Sprachen, z. B. en, fr, ja |
| `ids` | Feld | Optional | Beide | Lernobjekt-IDs, für die Daten angefordert werden. `page[limit]` und `page[offset]` werden nicht berücksichtigt, wenn dieses Feld angegeben wird. Maximal 10 IDs |
| `filter.duration.range` | Feld | Optional | Teilnehmer | Durch Komma getrennte Dauerbereiche, z. B. `filter.duration.range=0-200,300-1200` |
| `filter.priceRange` | Feld | Optional | Teilnehmer | Durch Komma getrennte Preisbereiche, z. B. `filter.priceRange=0-200,300-1200` |
| `filter.price` | Zeichenfolge | Optional | Teilnehmer | Legen Sie `filter.price=paid` fest, um nur kostenpflichtige Lernobjekte abzurufen, oder `filter.price=free`, um kostenlose Lernobjekte abzurufen. Zulässig: `free`, `paid` |
| `filter.loFormat` | Feld | Optional | Teilnehmer | Eine oder mehrere Bereitstellungstypen, die als Filter angewendet werden sollen. Zulässig: 0, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom`&#x200B;`Activity` |
| `filter.jobAidType` | Zeichenfolge | Optional | Teilnehmer | Filtern Sie Lernobjekte nach Arbeitshilfetyp (nur bei Filterung von Arbeitshilfen). Zulässig: `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | boolesch | Optional | Teilnehmer | Legen Sie `filter.ignoreHigherOrderLOEnrollment=true` fest, um Kurse aufzulisten, die Teil eines LO höherer Ordnung sind, bei dem sich der Teilnehmer registriert. Der Standardwert lautet false: Kurse, die Teil eines LO höherer Ordnung sind, bei dem der Teilnehmer nicht registriert ist, werden nicht aufgelistet |
| `filter.ignoreEnhancedLP` | boolesch | Optional. `true` | Beide | `filter.ignoreEnhancedLP=false` zum Auflisten erweiterter Lernprogramme festlegen; Der Standardwert ist true. |
| `sortLanguage` | Feld | Optional | Beide | Die Reihenfolge, in der die Suchergebnisse nach Sprache sortiert werden sollen. Wird mit Sortierparametern wie Name verwendet. Es können maximal 4 Werte übergeben werden. |
| `filter.creationDate.range` | Feld | Optional | Beide | CreationDate-Zeitbereichsfilter. Nur ein Zeitbereich kann als Array [startTime, endTime] übergeben werden. Start- und Endzeit müssen im ISO 8601-Format angegeben werden. |
| `filter.excludeAdaptiveLps` | boolesch | Optional | Beide | Adaptive Lernprogramme aus Suchergebnissen ausschließen |
| `filter.alternateCompleteLo.mode` | Zeichenfolge | Optional | Beide | Filtern von Lernobjekten basierend auf dem alternativen Abschlussstatus. Zulässig: `union` (alternative vollständige LOs neben normalen Ergebnissen einschließen), `intersection` (nur alternative vollständige LOs zurückgeben) |
| `filter.alternateCompleteLo.exclude` | Zeichenfolge | Optional | Beide | Ausschließen der Teilnehmerstatus von alternativen Abschlussergebnissen. Nur anwendbar, wenn `filter.alternateCompleteLo.mode` festgelegt ist. Zulässig: `completed` |

Arrayabfragewerte werden normalerweise durch Kommas getrennt. URL-Kodierung verwenden senden kein JSON-Array-Literal in IDs. Die Abfrage der POST verwendet stattdessen echte JSON-Arrays.

### Sortierfolge auswählen

| Sortieren | Teilnehmer | Administration |
| --- | --- | --- |
| name / -name | Unterstützt; Verhalten von lokalisierten Namen kann sortLanguage verwenden | Veröffentlicht/unterstützt nehmen Sie nicht das Verhalten der Teilnehmer-Sprachenrangliste an |
| date / -date | Veröffentlichte Aliasse für Datum und Sortierung | Sortiert nach dem Datum der letzten Aktualisierung; ersetzen Sie nicht das literale dateUpdated-Sortiertoken, das sich nicht in der LO-Liste der zulässigen Werte befindet. |
| dateCreated / -dateCreated | Veröffentlicht; abgelehnt, wenn jobAid in loTypes enthalten ist | Nicht in den zulässigen Werten für die Administratorsortierung enthalten |
| dueDate | Erfordert eine explizite learnerState-Untergruppe von &quot;Registriert/Begonnen/Abgeschlossen&quot; | Wird in der API-Referenz angezeigt, wird aber für Administratoren nicht unterstützt. Die Antwort meldet SORT\_FIELD\_NOT\_SUPPORTED in den Metadaten, sodass es sich nicht um eine brauchbare Fälligkeitsdatumsreihenfolge für Administratoren handelt |
| dateEnrolled / -dateEnrolled | Erfordert eine explizite learnerState-Untergruppe von &quot;Registriert/Begonnen/Abgeschlossen&quot; | Nicht in den zulässigen Werten für die Administratorsortierung enthalten |
| Effektivität | Veröffentlicht | Veröffentlicht |
| Bewertung / -Bewertung | Veröffentlicht | Veröffentlicht |
| -recommendationScore | Nur Teilnehmer; relevante Empfehlungsfunktion/erforderliche Daten | Nicht veröffentlicht |

Fügen Sie nicht zu jeder Sortierung nach Konvention ein Minuszeichen hinzu: **-dueDate** und **-effectiveness** werden nicht aufgelistet. Für die Sortierung &quot;dueDate&quot; oder &quot;enrollment-date&quot; reicht das Auslassen von &quot;learnerState&quot; nicht aus. der implizite Statussatz enthält nicht registriert und kann INCORRECT\_FIELD\_VALUE auslösen. Verwenden Sie filter.learnerState=enrolled,started,completed. Ein Sortierwert außerhalb der zulässigen Liste gibt FIELD\_TYPE\_INCORRECT zurück.

### Vorbehalte gegen rollenspezifische Filterungen

- Die Teilnehmersuche respektiert die Sichtbarkeit der Teilnehmer. Der gesamte Kontoinhalt wird nicht gelegt, nur weil filter.catalogIds oder ids angegeben wurden.
- Teilnehmerorientierte Filter werden bei Lernobjektlistenanforderungen für Administratoren **ignoriert, nicht abgelehnt**. Für ein Administratortoken wird das Ergebnis von `filter.tagName`, `filter.skillName`, `filter.learnerState`, `filter.cityName`, `filter.priceRange`, `filter.duration.range`, `filter.loFormat` und `language` nicht eingegrenzt, sodass ein von ihnen abhängiger Export ungefiltert mit HTTP 200 zurückkommt. Nur die Administratorparameter in der Rollentabelle, wie z. B. `filter.loTypes`, `filter.catalogIds`, `ids`, `sort` und Paging, werden wirksam. Wenden Sie die anderen Filter auf die zurückgegebenen Datensätze in Ihrer Anwendung an. Einige ungültige Werte werden weiterhin mit HTTP 400 abgelehnt, obwohl der Filter keine Auswirkungen hat: ungültig `filter.learnerState`, `filter.loFormat` oder `filter.price` (Titel `Field Type incorrect`) und fehlerhaft `filter.duration.range` (Meldung &quot;Ungültiger Bereich&quot;). Ein ungültiger `filter.tagName`-, `filter.skillName`-, `filter.cityName`-, `filter.priceRange`- oder `language`-Wert wird akzeptiert und ignoriert.
- **Wichtig:** Verlassen Sie sich nicht auf `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` oder `filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude`, um die Ergebnisse der Lernobjektliste des Administrators einzugrenzen. Verwenden Sie die unterstützten Administratorfilter oder filtern Sie die autorisierten Ergebnisse in Ihrer Anwendung. Entfernen Sie diese Optionen aus Administratoranforderungen, wenn sie nicht benötigt werden, da ungültige Werte (z. B. ein falsch formatierter `filter.creationDate.range`-Wert oder mehr als vier `sortLanguage`-Werte) immer noch mit HTTP 400 abgelehnt werden, obwohl die Option keine Auswirkungen hat.
- filter.ignoreEnhancedLP ist standardmäßig auf true festgelegt und gilt für beide Rollen. Um erweiterte Lernprogramme anzufordern, senden Sie filter.loTypes=learningProgram und filter.ignoreEnhancedLP=false. Dadurch werden weder die Kontoberechtigungen noch die Funktionsverfügbarkeit überschrieben.
- filter.ignoreHigherOrderLOEnrollment ist ein Teilnehmersuchsteuerelement für konstituierende Kurse. Wenn Kurse, die in ein übergeordnetes Lernprogramm oder Zertifizierungs-LO eingebettet sind, fehlen, überprüfen Sie sowohl die Registrierungssituation der übergeordneten Kurse als auch diese Einstellung. sie nicht als Zugangsberechtigung zu behandeln.
- filter.bookmarks=true wählt einen separaten persönlichen Lesezeichenpfad aus und ist nicht auf eine Rolle beschränkt. Kombinieren Sie es nicht mit anderen Filtern. Die API lehnt Kombinationen mit Katalog, learnerState, Kenntnissen, Tags, Sprache, IDs, Dauer, Preis, Bereitstellungstyp, übergeordnetem Lernprogramm oder Zertifizierungsregistrierung und adaptiven Ausschlussfiltern (`INCORRECT_FIELD_VALUE`) ab. Andere Parameter, wie `filter.loTypes`, `sort` und `filter.ignoreEnhancedLP`, werden nicht abgelehnt, sondern ignoriert. Der Cursor auf diesem Pfad ist eine Zahl, und eine Seite kann kurz oder leer sein. Fahren Sie daher fort, bis kein Cursor mehr zurückgegeben wird. Der Seitenversatz der öffentlichen Beschreibung ist generisch. Dieser Vorgang veröffentlicht Seite\[Cursor].
- ids wählt einen direkten Nachschlaepfad aus. Es ist keine Möglichkeit, nach einer gefilterten Suchüberschneidung zu fragen. mehrere Suchfilter/Sortierpfade werden umgangen. Rufen Sie maximal 10 bekannte IDs ab, und überprüfen Sie dann die zurückgegebenen IDs und Fehler. Gehen Sie nicht davon aus, dass die Antwortreihenfolge der Eingabereihenfolge entspricht. Für einen Teilnehmer werden unbekannte oder missgebildete IDs im Hintergrund aus dem Ergebnis ausgelassen, anstatt gemeldet zu werden. Für einen Administrator wird IDs nicht mit der Sichtbarkeit von Teilnehmern abgeglichen und es wird kein Cursor zurückgegeben.
- Es gibt keinen freien q/query-Parameter für diesen Vorgang. Verwenden Sie die separat dokumentierte Such-API, wenn Sie eine Volltextsuche benötigen. POST /learningObjects/query filtert nach den dokumentierten Feldern und ist keine Freitextsuche.

### Filtern von Syntax und Abhängigkeiten

| Filterfamilie | Richtige Interpretation | Häufiger Fehler |
| --- | --- | --- |
| filter.loTypes | course, learningProgram, certification, jobAid; Standardkurs | Angenommen, alle vier werden standardmäßig zurückgegeben oder learningPath verwendet |
| filter.learnerState | Registriert, gestartet, abgeschlossen, nicht registriert | Verwenden von UI-Text wie &quot;In Bearbeitung&quot; oder &quot;nicht registriert&quot; |
| filter.duration.range | Array/Liste numerischer Bereiche, z. B. 0-200,300-1200; Die LO-Dauer wird in Sekunden beschrieben. Eine negative Grenze wird zu 0, und umgekehrte Grenzen werden ausgetauscht. ein nicht numerischer Wert gibt BAD\_REQUEST &quot;Ungültiger Bereich&quot; zurück. | Übergeben von Zeitstempeln oder Behandeln der Wanduhrlänge einer Live-Sitzung als identisch mit der Dauer des Selbststudiums |
| filter.priceRange | exakte Parameterschreibweise numerische Bereiche | Verwenden des falsch geschriebenen Formulars filter.price.range |
| filter.price | kostenlos oder kostenpflichtig | Behandeln eines sichtbaren bezahlten Artikels als gekauft oder automatisch registrierbar |
| filter.loFormat | Aktivität, Gemischt, Klassenzimmer, Selbststudium, virtuelles Klassenzimmer | Unter der Annahme, dass loFormat-Ausgabewerte die veröffentlichten zulässigen Eingabewerte sind |
| filter.skillName / filter.tagName | Exakt konfigurierte Namen | Bestehen von Qualifikations-IDs, wenn Namen angefordert werden |
| filter.skill.level | Konfigurierte Pegelwerte | Die Annahme einer Stufennummer allein identifiziert eine globale Kenntnisstufe. |
| filter.cityName | Gültige Werte für die Stadt des Kontos | Erfinden einer Stadt Unbekannte Werte werden zurückgewiesen |
| filter.lo.locationId | Hierarchiewerte für Account-default-locale: Land, Land\|Bundesland, Land\|Bundesland\|Stadt | Übergeben eines Klassenzimmernamens oder Erfinden einer numerischen Standort-ID Werte über /data/filters?type=structuredLocations ermitteln |
| filter.announcementGroups | Für diesen Teilnehmer verfügbare Ankündigungsgruppen-IDs | Behandlung als Filter für beliebige Kontobenutzergruppen |
| Sprache | Von der Teilnehmersuche berücksichtigte Sprachen, z. B. en, fr | Vorausgesetzt, es Kamera bewegt Metadaten oder ändert die Autorisierung |
| sortLanguage | Voreinstellung der Sprachenanordnung, höchstens 4; Beispiel fr-FR. Ein nicht unterstützter Wert wird abgelehnt | Verwechseln mit localizedMetadata-Zeichenfolgen für das Gebietsschema wie fr\_FR oder unter der Annahme, dass Übersetzungen erstellt werden |
| filter.creationDate.range | Genau zwei ISO 8601 Zeitstempel in einem Bereich | Mehr als zwei Werte, ungültige Zeitstempel, umgekehrte Begrenzungen oder Verwendung als Filter mit veränderter Wirkung |
| filter.jobAidType | AI\_COACH; sinnvoll für jobAid-Abfragen | Erwartung, dass Kursabfragen in AI Coach-Arbeitshilfen umgewandelt werden |
| filter.alternateCompleteLo.mode | Vereinigung oder Schnittmenge von Ergebnissen alternativer Vervollständigung mit normalen Ergebnissen | Dies als Abschlussänderung behandeln |
| filter.alternateCompleteLo.exclude | Nur abgeschlossene Dokumente werden veröffentlicht. muss ebenfalls eingestellt werden | Ohne Modus ausschließen |

Verwenden Sie nicht negative, wohlgeformte Bereichsgrenzen und validieren Sie sie lokal. Einige falsch formatierte Werte werden abgelehnt, während einige Filterwerte je nach Rolle/Pfad normalisiert oder nicht angewendet werden können. HTTP 200 allein weist nicht nach, dass ein falsch geschriebener/nicht unterstützter Filter die Daten wie beabsichtigt einschränkt.

### Beispiele für Teilnehmer

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Um die persönliche Registrierung eines Teilnehmers für einen aufgelisteten Kurs zu lesen, verwenden Sie `include=enrollment` auf der Lernobjektdetailanforderung (Endpunkt 4).

### Beispiele für Administratoren

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Eine Admin-Anforderung ist keine teilnehmerspezifische Verfügbarkeitsüberprüfung und gibt keine Registrierungsbeziehung nur für Teilnehmer zurück. Verwenden Sie den relevanten Teilnehmerkontext oder einen separat dokumentierten administrativen Anmelde-/Berichtsvorgang für diese Frage.

### Antwort und leere Ergebnisse

Jedes Listenelement verwendet die LO-Struktur in Abschnitt 5. Enthaltene Ressourcen werden nach Typ und ID verknüpft. Die Teilnehmerergebnisse können eine Zählung enthalten. gehen nicht davon aus, dass jede administrative Liste eine identische Anzahl enthält oder dass sie immer gleich data.length ist. Eine leere erfolgreiche Seite kann keinen übereinstimmenden barrierefreien Inhalt bedeuten, kein ungültiges Token.

### Typische Fehler

Falsch zulässige Werte, ungültige IDs, zu viele IDs, ungültiger/negativer Seitenumbruch, Include-Pfad-Fehler, veraltete/unzugängliche loResources-Pfade, ungültige Ort-/Ankündigungsfilter, inkompatible Lesezeichen, mehr als vier Sortiersprachen, ungültige Datumsbereiche, Sortierung nach Fälligkeits-/Registrierungsdatum ohne einen geeigneten learnerState und nicht unterstützte Sortierung nach Erstellungsdatum für die Arbeitshilfe. Siehe die Fehlertabelle und die Beispiele für fehlerhafte Anforderungen in Abschnitt 14.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, &quot;Kataloge&quot; > &quot;Inhalt und Freigabe&quot; zu aktivieren.
3. Bitten Sie den Autor, die Veröffentlichung, die Verfügbarkeit der Instanz, die Tags/Kenntnisse und die angeforderten Spracheinträge zu bestätigen.

## Endpunkt 4: Eine LO-Definition und ausgewählte zugehörige Ressourcen abrufen

**GET /learningObjects/{id}**

**Zweck:** Eine LO-Definition und ausgewählte verwandte Ressourcen. **Rollen:** Teilnehmer:read und Administrator:read. Dieser Leitfaden behandelt diese beiden Berechtigungen. Andere in der API-Definition angezeigte Rollenbereiche werden hier nicht abgedeckt, und dies bedeutet nicht, dass diese Rollen die anderen sechs Vorgänge aufrufen können.

| Parameter | Standort | Erforderlich | Bedeutung |
| --- | --- | --- | --- |
| id | Pfad | Ja | Öffentliche LO-ID, z. B. Kurs:77341 |
| mitrechnen | Abfrage | Nein | Gültige LO-Beziehungspfade für die effektive Rolle |

Für diesen Vorgang werden keine Listenfilter, Sortierung oder Seitenumbrüche veröffentlicht. Ein Detaillesevorgang kann nicht durch Hinzufügen einer Benutzer-ID in einen teilnehmerspezifischen Administratorlesevorgang konvertiert werden.

### Teilnehmerbeispiel

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Admin-Beispiel

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Der Teilnehmerzugriff wird auf Sichtbarkeit überprüft. Ein unsichtbares LO kann als OBJECT\_DOESNT\_EXIST gemeldet werden, anstatt legen, ob ein verborgener Datensatz vorhanden ist. Die Lesezugriffe des Administrators erfolgen weiterhin innerhalb des autorisierten Kontos, nicht kontoübergreifend, und erhalten keine Felder nur für Teilnehmer, indem sie lediglich aufgenommen werden.

Verwenden Sie diesen Vorgang, um eine ausgewählte Detailseite nach der Liste zu laden, anstatt einen Detailaufruf für jede Listenkarte auszuführen. Um konfigurierte Abzeichen zu überprüfen, folgen Sie instance.badge; Um **verdiente** Abzeichen zu überprüfen, verwenden Sie die Endpunkte userBadge, die sich außerhalb dieser Familie befinden.

### Typische Fehler

Eine leere numerische ID, falsches Präfix/Groß-/Kleinschreibung, eine ungültige LO-ID, ein ungültiger Include-Pfad, ein übertiefer Include, ein falsches Konto/eine falsche Region, ein unbekanntes oder nicht zugängliches LO und eine unzureichende Rolle/ein unzureichender Umfang. Fehlende/unsichtbare LO-Fehler verwenden häufig HTTP 400 mit OBJECT\_DOESNT\_EXIST, nicht REST-style 404. Siehe Abschnitt 14 für die eigentliche Einschränkung der Fehlerantwortstruktur.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Zugriff der Teilnehmer auf den gewünschten Katalog/Inhalt zu bestätigen.
3. Bitten Sie den Autor, die Veröffentlichung, den Lebenszyklus und die ausgewählte Kurs- oder Lernprogramminstanz zu überprüfen.

## Endpunkt 5: Zugehörige Lernobjekte für den authentifizierten Teilnehmer abrufen

**GET /learningObjects/{id}/relatedLOs**

**Zweck:** Rufen Sie verwandte Lernobjekte für den authentifizierten Teilnehmer ab. **Umfang: Nur** Teilnehmer:read. **Admin:** wird in der Swagger-API-Referenz nicht unterstützt. **Gibt:** LO-Liste zurück, optional eingeschlossene Ressourcen und &quot;meta.count&quot;.

### Parameter

| Parameter | Typ | Erforderlich/Standard | Rolle | Bedeutung / zulässige Werte |
| --- | --- | --- | --- | --- |
| `include` | Zeichenfolge | Optional | Teilnehmer | Zusätzliche Ressourcen, die bei jedem Lernobjekt verfügbar sind |
| `limit` | Ganzzahl | Optional. `5` | Teilnehmer | Obergrenze für die Anzahl der zugehörigen LOs, die zurückgegeben werden |
| `id` | Zeichenfolge | Erforderlich | Teilnehmer | Die ID des Lernobjekts, für das die Daten angefordert werden, abhängig von den Berechtigungen des Teilnehmers |
| `type` | Zeichenfolge | Optional. `"recommendations"` | Teilnehmer | Der Typ der zugehörigen LOs, die abgerufen werden sollen. `recommendations` gibt empfohlene LOs zurück, während `learningPrograms` zugehörige Lernprogramme zurückgibt. Zulässig: `recommendations`, `learningPrograms`, `sourceAlternateLOs` |

### Beziehungsmodi

| type | Bedeutung | Abhängigkeiten/Einschränkungen |
| --- | --- | --- |
| Empfehlungen | Empfohlene verwandte Lernobjekte; Versäumnis | Empfehlungsdaten müssen vorhanden sein. Kandidaten sind Lernobjekte, die der Teilnehmer sehen kann und die für die Registrierung geöffnet sind. Kurse, die bereits in einem Quell-Lernprogramm oder einer Zertifizierung enthalten sind, und in ein anderes eingebettete Lernprogramme werden entfernt |
| Lernprogramme | Verwandte Lernprogramme | Hängt von den tatsächlich konfigurierten Beziehungen und der Teilnehmersichtbarkeit ab; kein Synonym für empfohlene Inhalte |
| sourceAlternateLOs | Sichtbare alternative Quell-LOs, die das Ziel-LO vervollständigen können | Es werden nur Kursziele und Ziele des Lernprogramms akzeptiert. Es muss eine Konfiguration mit alternativer Vervollständigung vorhanden sein. Es werden höchstens 50 sichtbare Stellvertreter berücksichtigt |

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Sichtbarkeit der Teilnehmer und die entsprechende Empfehlungsfunktion zu bestätigen.
3. Bitten Sie den Autor, die veröffentlichten Elemente, Kenntnisse/Tag-Zuweisungen und das anwendbare Lernprogramm oder die Einrichtung eines alternativen Abschlusses zu überprüfen.

### Beispiele

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Zählungen, Grenzwerte und leere Ergebnisse

- **limit**, nicht page\[limit], steuert das top-N-Ergebnis. Der Standardwert ist 5.
- Die API begrenzt Empfehlungen und die Ergebnisse von Lernprogrammen auf 10, selbst wenn ein größeres Limit angefordert wird. Für diesen Vorgang ist keine veröffentlichte Cursor-/Offset-Anforderungssequenz vorhanden.
- sourceAlternateLOs berücksichtigt höchstens 50 sichtbare Alternativen und unterliegt nicht der gleichen unbedingten 10-Ergebnis-Obergrenze. In diesem Leitfaden wird kein tragbares größeres Maximum festgelegt. Verwenden Sie ein kleines positives Limit und bestätigen Sie die Zielbereitstellung, wenn eine größere alternative Liste erforderlich ist.
- meta.count wird berechnet, bevor das Ergebnis auf den Grenzwert gekürzt wird; kann data.length überschreiten. Für Quellenvarianten ist dies kein Nachweis für eine vollständige, kontoweite Zählung.
- Keine verwandten oder keine sichtbaren Kandidaten können eine erfolgreiche leere Liste mit Zählung 0 erstellen. Das allein ist kein Authentifizierungsfehler. `limit=0` gibt eine leere Datenliste zurück, während `meta.count` noch die Anzahl der Kandidaten meldet.
- Für zurückgegebene Elemente sind weiterhin eigene Instanzen-/Registrierungsprüfungen erforderlich. Eine Empfehlung ist keine Registrierung, abgeschlossene Voraussetzung oder Kaufberechtigung.
- Alternative Quell-LOs sind nicht identisch mit **alternativenCompletions**, das die tatsächliche Beziehung eines Teilnehmers zu einer alternativen Abschlussbeziehung in einem LO beschreibt.

### Fehlerhafte Anforderungen

Fehlerhafte LO-IDs, Werte unbekannter Typen, eine ungültige Quell-ID, ungültige Include-Pfade und ein nicht unterstütztes Zertifizierungs-/jobAid-Ziel mit type=sourceAlternateLOs können fehlschlagen. Der Alternativzielfehler verwendet BAD\_REQUEST und erklärt, dass Alternativen nur für Kurse und Lernprogramme unterstützt werden. Eine unbekannte Quell-LO-ID gibt HTTP 400 &quot;Invalid LoId&quot; für type=recommendations zurück. Grenzwerte für positive Ganzzahlen verwenden; Ein negativer Grenzwert gibt ein generisches HTTP 400 zurück, wenn Kandidaten vorhanden sind, und ist keine unterstützte Möglichkeit, alle Ergebnisse anzufordern. Ein Admin-Token wird nicht akzeptiert, nur weil sein Eigentümer auch eine Teilnehmerrolle in der Benutzeroberfläche hat.

## Endpunkt 6: GET /learningObjects/isMemberOfVisibleCatalogs

**Zweck:** Geben Sie für einen Stapel öffentlicher **Kurs-IDs** an, ob jeder Kurs Mitglied eines Katalogs ist, der für den authentifizierten Teilnehmer sichtbar ist, und zwar direkt in einem freigegebenen aktivierten Katalog oder über den Standardkatalog des Kontos.

**Umfang: Nur** Teilnehmer:read. **Admin:** wird nicht unterstützt. **Dies ist nur die Mitgliedschaft, keine vollständige LO-Berechtigung oder Registrierungsprüfung.**

| Parameter | Standort | Typ | Erforderlich | Regeln |
| --- | --- | --- | --- | --- |
| IDs | Abfrage | Kommagetrennte IDs für öffentliche Kurse | Ja | Nicht leer; höchstens 10 eingereichte IDs; Jeder muss ein gültiges Kursformat haben: `<id>` |

Es wird keine &quot;include&quot;, &quot;sort&quot;, &quot;pagination&quot;, &quot;body&quot; oder &quot;target userId&quot; veröffentlicht.

### Anforderung

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Antwort: eine direkte Karte

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Dies ist keine Katalogressource, keine LO-Ressource oder kein Datenarray. Die Reihenfolge der Schlüssel hat keine Bedeutung.

### Genaue Auslegung

- Jede eindeutige, wohlgeformte angeforderte Kurs-ID wird als Ergebnisschlüssel beibehalten. Duplikate werden zu einer Taste reduziert.
- Eine ID im gültigen Format, die kein Mitglied ist, nicht gefunden wurde oder zu einem anderen Konto gehört, wird **false** zugeordnet. Die API gibt &quot;false&quot; zurück, wenn kein Mitgliedschaftsergebnis gefunden wird, anstatt den Schlüssel abzugeben oder Null zurückzugeben.
- Diese absichtliche Mehrdeutigkeit bedeutet &quot;false&quot; ist **kein Beweis dafür, dass der Kurs nicht global vorhanden ist**.
- true ist nicht der Nachweis, dass der Kurs veröffentlicht wurde, derzeit registrierbar ist, selbst registriert werden kann, bezahlt wurde, über Lizenzen verfügt, eine offene Registrierungsfrist hat, Voraussetzungen erfüllt oder von diesem Teilnehmer gestartet werden kann.
- Dies ist keine allgemeine Batch-Sichtbarkeit-API für learningProgram, die Zertifizierung oder jobAid. Diese Präfixe werden abgelehnt, obwohl sie von anderen LO-Endpunkten unterstützt werden.

### Validierungsreihenfolge und häufige fehlerhafte Anforderungen

1. Fehlende IDs werden als Fehler aufgrund eines erforderlichen Parameters zurückgewiesen. ids= wird explizit als ungültige/leere Eingabe abgelehnt.
2. Die API entfernt doppelte Werte, bevor Format und Typ jeder ID überprüft werden. Fehlgeformte Token oder Nicht-Kurs-Präfixe werden vor der Validierung der Stapelgröße abgelehnt.
3. Die ID-Obergrenze zählt die übermittelten durch Kommas getrennten IDs. Die **übersandte Liste** muss mindestens 10 sein, einschließlich Duplikaten. nicht auf Deduplizierung angewiesen sind, um die Begrenzung zu umgehen.
4. Nur dann wird die Katalogmitgliedschaft im Konto des Anrufers und im Teilnehmerkontext aufgelöst.

| Falsche Anforderung | Warum das falsch ist |
| --- | --- |
| ?ids=\[&quot;course:77341&quot;,&quot;course:77342&quot;] | Die JSON-Arraysyntax ist nicht das Abfragelistenformat. Klammern/Anführungszeichen werden zu missgebildeten Token |
| ?ids=77341 | Fehlendes Präfix für öffentliche Kurse |
| ?ids=learningProgram:9102 | Gültige LO-Familie an anderer Stelle, jedoch nicht von diesem Endpunkt nur für Kurse unterstützt |
| ?ids=course:77341,course:77342 | leeres/fehlerhaftes Token; keine doppelten Kommas generieren |
| Mehr als 10 eingereichte Werte | Batch-Cap, auch wenn Duplikate vorhanden sind |
| Benutzer-ID=jemandAnderes hinzufügen | Es wird kein Zielbenutzerparameter veröffentlicht. es ändert den authentifizierten Teilnehmer nicht |

Verwenden Sie einen URL-/Abfragegenerator und verknüpfen Sie validierte IDs mit Kommas. Behandeln Sie eine Ganzanforderung 400 als Eingabefehler, nicht als Karte, in der alle Kurse als &quot;false&quot; markiert werden sollten. Ersetzen Sie einen fehlgeschlagenen Anruf niemals durch eine gefälschte erfolgreiche falsche Karte.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, die Katalogmitgliedschaft, den Aktivierungsstatus, die Freigabe und die Standardkatalogroute für den Teilnehmer zu bestätigen.
3. Bestätigung der Kursidentität; Die Mitgliedschaft ist keine Garantie für die Verfügbarkeit von Veröffentlichungen oder Anmeldungen.

## Endpunkt 7: POST /learningObjects/query

**Zweck:** Führen Sie eine schreibgeschützte LO-Abfrage für Teilnehmer mit Filtern in einem JSON-Textkörper aus. Es eignet sich für komplexe Filter und Nutzdaten, die für eine GET-URL unangenehm oder zu lang sind. Es gibt dieselbe LO-Ressourcenfamilie wie die Teilnehmerliste zurück, keine neu erstellte GET.

**Umfang: Nur** Teilnehmer:read. **Admin:** wird nicht unterstützt. Verwenden Sie für unterstützte Administratorabfragen GET /learningObjects und den Parametersatz admin . Senden Sie diesem Vorgang kein Admin-Token und erwarten Sie einen Admin-Export.

### URL-Parameter und Textfelder

| Wobei | Namen | Regel |
| --- | --- | --- |
| URL-Abfrage | include, page\[cursor], page\[limit], sort | Fügen Sie diese Steuerelemente in die URL ein. Werte in der URL ersetzen alle übereinstimmenden Werte im Haupttext |
| JSON-Körper | Flache gepunktete Filterschlüssel, IDs, Sprache, sortLanguage, unterstützte komplexe Filter | Verwenden Sie echte JSON-Arrays/boolesche/Objekte, keine durch Kommas getrennten Zeichenfolgen, es sei denn, das Feld selbst ist eine Zeichenfolge. |
| Kopfzeilen | Autorisierung, Akzeptieren, Inhaltstyp | Medientyp aus Abschnitt 4 verwenden |

**Der Textkörper ist ein flaches JSON-Objekt, keine JSON:API-Daten-/Typ-/Attribute-Antwortstruktur.** Eine Eigenschaft mit dem Namen filter.catalogIds ist ein literaler Schlüssel. wandeln Sie es nicht in ein verschachteltes Filterobjekt um.

Der Text ist in der API optional. &quot;Keine Filter&quot; bedeutet Standardeinstellungen, einschließlich &quot;course&quot; als Standard-LO-Typ. Hängen Sie nicht davon ab, dass unbekannte Körperschlüssel zurückgewiesen werden. Ein falsch geschriebenes Feld oder ein falsch umschlossener Text können in einigen Bereitstellungen die beabsichtigten Filter unbeaufsichtigt nicht anwenden.

Senden Sie die Lernobjektabfrage als flaches JSON-Objekt, wie im Beispiel gezeigt. Geben Sie &quot;`include`&quot;, &quot;`sort`&quot;, &quot;`page[cursor]`&quot; und &quot;`page[limit]`&quot; in die URL ein. Verwenden Sie keinen `data.attributes`-Wrapper oder ein Textfeld mit dem Namen `pageLimit`, um diese Abfrage zu steuern.

### Hauptfilterfelder

Die Filter für gemeinsam genutzte Teilnehmer behalten die in Abschnitt 9 beschriebenen Bedeutungen und Einschränkungen bei. Die wichtigsten JSON-Formulare sind:

| Hauptschlüssel | JSON-Typ | Werte/Regeln |
| --- | --- | --- |
| filter.loTypes | Zeichenfolgen-Array | course, learningProgram, certification, jobAid; standardmäßig auf Kurs |
| filter.catalogIds | Zeichenfolgen-Array | Katalog-IDs im Konto/Kontext des Teilnehmers |
| filter.learnerState | Zeichenfolgen-Array | Registriert, gestartet, abgeschlossen, nicht registriert |
| filter.bookmarks | Boolesche Wert | true wählt den separaten Lesezeichenpfad aus; nicht mit anderen Filtern kombinieren |
| filter.cityName | Zeichenfolgen-Array | Gültige Städtenamen für das Konto |
| filter.lo.locationId | Zeichenfolgen-Array | Hierarchische Positionswerte aus structuredLocations |
| filter.announcementGroups | Zeichenfolgen-Array | Für diesen Teilnehmer verfügbare Ankündigungsgruppen-IDs |
| filter.skillName | Zeichenfolgen-Array | Exakt konfigurierte Qualifikationsnamen |
| filter.skill.level | Zeichenfolgen-Array | Qualifikationsstufen, z. B. \[&quot;2&quot;] |
| filter.tagName | Zeichenfolgen-Array | Exakt konfigurierte Tag-Namen |
| Sprache | Zeichenfolgen-Array | Suchsprachwerte, z. B. \[&quot;en&quot;,&quot;fr&quot;] |
| IDs | Zeichenfolgen-Array | höchstens 10 öffentliche LO-IDs; direkte Suche anstelle einer beliebigen Suchüberschneidung |
| filter.duration.range | Zeichenfolgen-Array | Numerische Dauerbereiche, z. B. \[&quot;0-200&quot;,&quot;300-1200&quot;] |
| filter.priceRange | Zeichenfolgen-Array | Numerische Preisbereiche, z. B. \[&quot;0-200&quot;] |
| filter.price | Zeichenfolge | kostenlos oder kostenpflichtig |
| filter.loFormat | Zeichenfolgen-Array | Aktivität, Gemischt, Klassenzimmer, Selbststudium, virtuelles Klassenzimmer |
| filter.jobAidType | Zeichenfolge | AI\_COACH; aussagekräftig für jobAid |
| filter.ignoreHigherOrderLOEnrollment | Boolesche Wert | Steuert, ob Kurse innerhalb eines übergeordneten Lernprogramms oder einer Zertifizierung in der Teilnehmersuche angezeigt werden |
| filter.ignoreEnhancedLP | Boolesche Wert | Default true; false, um erweiterte Lernprogramme einzuschließen |
| filter.excludeAdaptiveLps | Boolesche Wert | Adaptive Lernprogramme in der unterstützten Teilnehmersuche ausschließen |
| filter.excludeIgnoredRecommendations | Boolesche Wert | Von Teilnehmern ignorierte Empfehlungs-LOs ausschließen |
| filter.creationDate.range | Array von genau zwei Zeitstempelzeichenfolgen | Start/Ende ISO 8601; Dies ist die Erstellungszeit, kein inkrementeller Prüfpunkt für das Änderungsdatum. |
| sortLanguage | Zeichenfolgen-Array | Höchstens vier Werte für die Sprachenreihenfolge |
| filter.alternateCompleteLo.mode | Zeichenfolge | Verbindungsstück |
| filter.alternateCompleteLo.exclude | Zeichenfolge | nur abgeschlossen; Modus erforderlich |

### Komplexe Filter und Abhängigkeiten

| Hauptschlüssel | Form | Regeln/Vorbehalte |
| --- | --- | --- |
| filter.authors | Array von Objekten mit authorId und authorType | Verwenden Sie interne oder externe. Versenden Sie keine Zeichenfolgenliste, sondern Autorenobjekte. Die API lehnt das Mischen interner und externer Autoren in einer Anforderung ab (INCORRECT\_FILTER) |
| filter.recommendationProducts | Array von Produktobjekten | Im öffentlichen Beispiel werden Name und Ebenen verwendet. erfordert gültige konfigurierte Kriterien |
| filter.recommendationRoles | Array von Rollenobjekten | Im öffentlichen Beispiel werden Name und Ebenen verwendet. erfordert gültige konfigurierte Kriterien |
| filter.advanced.catalogLabel | Array von Arrays mit Identifizierungen für Katalogbeschriftungswerte | OR in einer Zeile, AND in mehreren Zeilen die Kennzeichnungen müssen vorhanden sein und verwendet werden |
| filter.advanced.tagName | Array von Arrays exakter Tag-Zeichenfolgen | ODER in einer Zeile, UND in mehreren Zeilen |
| filter.available | Zeichenfolgen-Array | seatAvailable und/oder waitlistAvailable; höchstens zwei Werten entspricht. Die Verfügbarkeit ist keine reservierte Lizenz oder Registrierungstransaktion. |
| filter.session.range | Zeichenfolgen-Array | Jeder Wert verknüpft eine Startzeit und eine Endzeit mit einem Unterstrich (startTime_endTime), beide in ISO 8601. Das Ende muss nach dem Start liegen, der Start darf nicht in der Vergangenheit liegen und die beiden dürfen höchstens 365 Tage auseinander liegen; Andernfalls gibt die Anforderung BAD\_REQUEST zurück. Bestätigen Sie das genaue Zeitstempelformat in einem Testkonto, bevor Sie sich darauf verlassen. |

Die erweiterte Tag-/Label-Validierung erlaubt maximal **10 AND Zeilen** und **20 OR-Werte in jeder Zeile**. Verwenden von nicht leeren Zeilen; die Bedingungen des äußeren Arrays, nicht die Kataloge. Beispielsweise bedeutet \[\[A,B],\[C,D]] **(A ODER B) UND (C ODER D)**.

Verwenden Sie `filter.effectiveModifiedDate.fromDate` und `filter.effectiveModifiedDate.toDate` nicht als Tastaturbefehl für die Teilnehmersynchronisierung. Sie werden akzeptiert, aber nicht auf Teilnehmerabfragen angewendet, sodass sie nicht nur geänderte Datensätze abrufen. Verwenden Sie einen neuen Scan oder einen separat unterstützten Synchronisierungs-Workflow.

Verwenden Sie nur die für den Endpunkt und die Rolle beschriebenen Parameter. Überprüfen Sie die Swagger-API-Referenz oder wenden Sie sich an den Adobe Learning Manager-Support, bevor Sie einen Filter verwenden, dessen Format nicht angegeben ist.

### Kurse suchen

Beginnen Sie mit dieser Anforderung in der **Teilnehmer**-Ansicht der [regionalen Swagger-API-Referenz](#test-in-the-swagger-api-reference). Autorisieren Sie als registrierter Teilnehmer. Geben Sie in den Abfragefeldern `page[limit]` und `sort` ein, und fügen Sie dann nur die JSON-Datei in das Textfeld ein. Für diese erste Abfrage ist keine Katalog-ID, kein Tag oder kein anderer kontospezifischer Wert erforderlich.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

In der Antwort werden Kurse aufgelistet, die für diesen Teilnehmer verfügbar sind. Eine leere Liste bedeutet, dass keine Kurse zugeordnet wurden oder für den Teilnehmer verfügbar waren. Zum Testen einer gefilterten Abfrage fügen Sie dem gleichen JSON-Objekt `"filter.catalogIds": ["123"]` hinzu und ersetzen Sie `123` durch eine ID, die von `GET /catalogs` für den gleichen Teilnehmer zurückgegeben wird.

### Erweiterte UND/ODER-Tags

Verwenden Sie für die verbleibenden Beispiele denselben Endpunkt für die POST und den Teilnehmerzugriff. Fügen Sie jeweils einen JSON-Körper ein. Ersetzen Sie die Beispiel-Tags, Label-IDs und Autoren-IDs durch Werte aus demselben Konto.

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

Hier werden je nach Sichtbarkeit des Teilnehmers Kursübereinstimmungen (Sicherheit ODER Datenschutz) UND (Grundlagen ODER Fortgeschrittene) verlangt. Es werden keine Tags erstellt oder der Kurs wird nicht geändert.

### Erweiterte Katalogbeschriftungen

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

Die obigen Beschriftungsformate veranschaulichen das Format im öffentlichen Beispiel, nicht die bestehenden IDs in Ihrem Identifizierung. Entdecken Sie gültige Werte, und stellen Sie sicher, dass Katalogbeschriftungen konfiguriert sind und verwendet werden. Eine Beschriftungsabfrage kann auch dann fehlschlagen, wenn der Teilnehmer den Kurs anderweitig abrufen kann.

### Beispiele für Autoren und Verfügbarkeit

Verwenden Sie zum Filtern nach Autor die tatsächlichen Autoren-IDs und die entsprechenden `authorType`. Speichern Sie alle Autoren in einer Anforderung desselben Typs.

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

Verwenden Sie das Verfügbarkeitsbeispiel allein. Bitten Sie den Administrator oder Autor zu bestätigen, dass der Teilnehmer auf ein Klassenzimmer oder einen virtuellen Klassenzimmerkurs mit Lizenzen oder einer Warteliste zugreifen kann. Eine gültige Anforderung kann keine Übereinstimmungen zurückgeben.

### Seitenumbruch einer Abfrage der POST

Behalten Sie den ursprünglichen Filtertext für jede Seite bei, und behalten Sie dieselben Sort/Include-Einstellungen bei. Extrahieren Sie den Cursor aus dem nächsten Link der Antwort. die POST-URL mit diesem Cursor neu erstellen. Folgen Sie nicht einem Link wie GET und verlieren Sie versehentlich den Körper.

Beim Speichern der Ergebnisse müssen Sie Datensätze nach Typ und ID abgleichen, Antwortfehler überprüfen und doppeltes Speichern desselben Datensatzes vermeiden. Überprüfung eines sich ändernden Datensatzes nach Bedarf; Der Seitenumbruch liefert keine permanente Momentaufnahme und garantiert nicht, dass jeder Datensatz genau einmal angezeigt wird.

### Typische Fehler

Falsche Rolle/falscher Umfang, falsch formatiertes JSON, falsche Körperform, falsche JSON-Werttypen, ungültige LO-Typen/Zustände/Preis/zulässige Werte, übermäßige ID-Batches, Include-Path-Fehler, veraltete Ressourcenpfade, ungültige Stadt-/Ankündigungsfilter, gemischte Autorentypen, nicht verfügbarer Beschriftungszugriff, übergroße UND/ODER-Ausdrücke, zu viele Sortiersprachen, ungültige Datums-/Sitzungsbereiche, ungültige Verfügbarkeitswerte und inkompatible Lesezeichenfilter.

### Anforderungsfehler lösen

1. Überprüfen Sie den Antwortstatus/die Nachricht und befolgen Sie die entsprechenden Schritte in [Fehlerbehebung](#troubleshoot-errors). Bestätigen Sie die Endpunktberechtigungen und fordern Sie ein Beispiel an, bevor Sie es erneut versuchen.
2. Bitten Sie den Administrator, den Katalogzugriff, die Beschriftungen, Speicherorte und Ankündigungsgruppen zu überprüfen, die von der Abfrage verwendet werden.
3. Bitten Sie den Autor, die Tags, Kenntnisse, die Veröffentlichung und die Spracheinstellungen für den gewünschten Inhalt zu bestätigen.

## Fehlerbehebung

Überprüfen Sie den HTTP-Status und die Fehlerinformationen, die mit der Anforderung zurückgegeben werden. Eine Fehlerantwort enthält den HTTP-Status, eine `title` und eine `source.info`-Nachricht mit den Details. Ein `code`-Feld wird nur zurückgegeben, wenn der Titel `Object doesn't exist` ist, und einige Antworten fügen `meta` oder `errors` Details hinzu. Ordnen Sie den Status und `title` den folgenden Schritten zu.

Bei Anfragevalidierungsfehlern wird in der Regel HTTP 400 und bei API-Rollenprüfungen HTTP 401 verwendet. Dienstfehler können andere Status zurückgeben, einschließlich HTTP 503. nicht alle 5xx als eine Nur-Gateway-Antwort klassifizieren. Inspect zeigt den aktuellen HTTP-Status und die verfügbaren Fehlerfelder an.

>[!IMPORTANT]
>
>Korrigieren Sie identifizierbare Validierungsfehler vor einem erneuten Versuch. Eine generische HTTP 400 identifiziert die Ursache nicht für sich selbst. Überprüfen Sie die Nachricht und die Zielkonfiguration, anstatt davon auszugehen, dass jeder dieser Fehler dauerhaft ist.

### Zugriffstoken- oder Anmeldefehler (HTTP 401; Titel `Unauthorized Access` oder `Execution Error`)

1. Überprüfen Sie, ob die Anforderung `Authorization: Bearer <access-token>` enthält und ob das Token zum richtigen regionalen Konto gehört. Aktualisieren Sie ein abgelaufenes Token über den unterstützten OAuth-Flow.
2. Bitten Sie den **Integrationsadministrator**, **Anwendungen** zu öffnen, wählen Sie die Anwendung aus und überprüfen Sie die Teilnehmer- oder Administratorberechtigungen. Bitten Sie den **Administrator** zu bestätigen, dass die Person, die die Anwendung autorisiert, über die erforderliche Rolle und ein aktives Konto verfügt.
3. Rufen Sie `GET /user` mit dem Token an, um den angemeldeten Benutzer zu bestätigen, bevor Sie die ursprüngliche Anforderung wiederholen. Ein Autor muss Kursinhalte nicht ändern, um ein Token-Problem zu beheben.

### Die Anwendung darf diesen Vorgang nicht verwenden (HTTP 401 oder HTTP 403).

1. Überprüfen Sie die Berechtigungstabelle für den Endpunkt. Ein Teilnehmertoken wird nicht zu einem Administratortoken, wenn Sie eine Benutzer-ID in der URL ändern. Ein Token, dessen Berechtigungen nicht mit der Rolle übereinstimmen, die der Endpunkt benötigt, wird mit HTTP 401 abgelehnt.
2. Bitten Sie den **Integrationsadministrator**, die Anwendungsberechtigungen in **Anwendungen** zu überprüfen. Bitten Sie den **Administrator**, die beabsichtigte Benutzerrolle in **Benutzer** und den für diese Integration genehmigten Zugriff zu bestätigen.
3. Verwenden Sie einen unterstützten Vorgang für diese Rolle. Erteilen Sie keinen breiteren Teilnehmerzugriff, oder ändern Sie die Katalogfreigabe nicht einfach, um eine Endpunktbeschränkung zu umgehen.

### Der Datensatz ist nicht verfügbar (HTTP 400; Titel `Object doesn't exist`)

1. Überprüfen Sie den Host und das Konto der Region und kopieren Sie die ID aus einer Antwort auf eine autorisierte Liste. Verwenden Sie die vollständige ID und den richtigen Ressourcentyp. Ein fehlender oder ausgeblendeter Datensatz gibt HTTP 400 zurück, nicht HTTP 404.
2. Bitten Sie den **Administrator** zu bestätigen, dass der Benutzer oder das Element im Konto vorhanden ist und der Teilnehmer den gewünschten Zugriff hat. Überprüfen Sie für Kataloginhalte **Kataloge > Inhalt**, Katalogstatus und **Intern freigeben** mit der richtigen Benutzergruppe.
3. Bitten Sie den **Autor** zu bestätigen, dass der Inhalt veröffentlicht wurde und die gewünschte Instanz verfügbar ist. Wenn der Datensatz absichtlich gelöscht, eingestellt oder nicht für diesen Teilnehmer freigegeben wird, verwenden Sie den entsprechenden verfügbaren Datensatz, anstatt dieselbe ID erneut zu versuchen.

### Erforderliche Informationen fehlen (Titel `Data object missing`, `Field Missing`, `Missing Param` oder `Missing Parameter`)

1. Vergleichen Sie die Anforderung mit dem Endpunktbeispiel. Geben Sie die erforderlichen Pfad-/Abfragewerte und für `POST /learningObjects/query` einen flachen JSON-Text an.
2. Wenn Informationen zu Kursen oder Instanzen fehlen, bitten Sie den **Autor** oder **Administrator**, den gewünschten Inhalt und die Instanz zu bestätigen.
3. Korrigierte Anforderung senden. Das Ändern einer UI-Einstellung ist nicht erforderlich, wenn das Problem einfach ein nicht angegebener Parameter oder ein nicht angegebenes Textfeld ist.

### Ein Wert oder Datentyp wird nicht akzeptiert (Titel `Field Type incorrect` oder `Incorrect field value` oder ein anderes HTTP 400).

1. Überprüfen Sie den Feldnamen, die Groß-/Kleinschreibung, die zulässigen Werte und den JSON-Typ in der Endpunkttabelle. Senden Sie eine Zahl als Zahl, einen booleschen Wert wie `true` oder `false` und IDs als Zeichenfolgen.
2. Wenn der Wert aus der Kontokonfiguration stammt, bitten Sie den **Administrator**, den Feldnamen und die zulässigen Auswahlmöglichkeiten zu bestätigen. Wenn er sich auf einen Kurs, ein Modul, eine Qualifikation oder eine Instanz bezieht, bitten Sie den **Autor** zu überprüfen, ob das Element wie vorgesehen konfiguriert ist.
3. Rufen Sie neue IDs über die entsprechende Lese-API ab und versuchen Sie es erneut, sobald die Anforderung korrigiert wurde. Ändern Sie keine Einstellungen für nicht zugehörige Konten, damit ein ungültiger Wert übergeben wird.

### Ein Pfad für verwandte Informationen ist nicht verfügbar (Titel `Model path doesn't exist`).

1. Entfernen Sie `include`, und bestätigen Sie, dass der einfache Aufruf erfolgreich ist. Überprüfen Sie, ob der Endpunkt und die Rolle `include` unterstützen.
2. Verwenden Sie die Antwortbeziehungen und das Modell in der Swagger-API-Referenz, um jeweils eine Beziehung hinzuzufügen. Verwenden Sie nur Beziehungsnamen, nicht `data`, `included`, Attributnamen oder IDs.
3. Wenn der Pfad gültig ist, aber ein zugehöriger Wert leer ist, bitten Sie den **Autor**, die entsprechende Kenntnis, das Abzeichen, die Instanz oder die Inhaltszuordnung zu überprüfen. Bitten Sie den **Administrator**, den Zugriff zu überprüfen. Durch eine Konfigurationsänderung kann ein nicht unterstützter Beziehungsname nicht gültig gemacht werden.

### Ein Include-Pfad ist zu lang (Titel `Model path too long`).

1. Zählen Sie die durch Punkte getrennten Beziehungsnamen in jedem durch Kommas getrennten Include-Pfad. Positionieren Sie jeden Pfad innerhalb von sieben Segmenten.
2. Teilen Sie eine lange Anforderung in ein kleineres Include und einen separat unterstützten Detailaufruf auf. Behalten Sie das Konto und die Benutzerberechtigungen bei.
3. Für die Pfadlänge ist keine Änderung der Benutzeroberfläche für Administratoren oder Autoren erforderlich. Bestätigen Sie den Zugriff separat, wenn die kürzere Anforderung das zugehörige Element immer noch nicht abrufen kann.

### Es wurden zu viele IDs angegeben (Titel `Bad request. Check url, params and headers`; 1: Die maximale Anzahl der IDs, die gleichzeitig übergeben werden können, beträgt 10).`source.info`

1. Zählen Sie die übermittelten IDs, einschließlich Duplikate. Belassen Sie jede Anforderung auf maximal 10 IDs und verwenden Sie das exakte Listenformat, das vom Endpunkt erforderlich ist.
2. Entfernen Sie leere Einträge, Klammern oder Anführungszeichen aus kommagetrennten Abfragelisten. Behalten Sie die tatsächlichen JSON-Arrays nur dort bei, wo der Anforderungstext sie erwartet.
3. Größere Lookups in Stapeln aufteilen. Keine Administrator- oder Autoreneinstellung erhöht dieses Anforderungslimit.

### Die angeforderte Seitengröße ist zu groß (Titel `Page limit exceeded`).

1. Legen Sie `page[limit]=10` fest und wiederholen Sie den Vorgang. Jede Anforderung mit `include` ist auf 10 Datensätze pro Seite beschränkt.
2. Behalten Sie beim Lesen nachfolgender Seiten die Rolle, die Filter und die unterstützten Fortsetzungswerte bei. Überprüfen Sie die Swagger-API-Referenz, bevor Sie eine größere Seite ohne `include` verwenden.
3. Es müssen keine Inhaltseinstellungen von einem Administrator oder Autor geändert werden.

### Ein ausgewähltes Feld wird nicht erkannt (Titel `Incorrect field key` oder `Incorrect field value`).

1. Überprüfen Sie `fields[resourceType]` und die ausgewählten Feldnamen in der Swagger-API-Referenz. Ein Attribut wird aus &quot;`attributes`&quot; gelesen. Es handelt sich nicht automatisch um eine `include`-Beziehung.
2. Wenn Kamera bewogen Inhalte fehlen, bitten Sie den **Autor**, den Spracheintrag für den Kurs oder das Lernprogramm zu überprüfen.
3. Korrigieren Sie die Auswahl oder entfernen Sie sie, um die Standardantwort zu überprüfen. Ein Rechtschreib- oder Ressourcentypfehler muss in der Anforderung behoben werden, nicht indem die Berechtigungen eines Teilnehmers geändert werden.

### Die ausgewählte Sortierreihenfolge wird nicht unterstützt (Titel `Incorrect sort field`, `Sort field not supported`, `Incorrect field value` oder `Field Type incorrect`).

1. Verwenden Sie einen der Sortierwerte, die für den Endpunkt und die Rolle aufgeführt sind. Ein Sortierwert außerhalb der zulässigen Liste gibt den Titel `Field Type incorrect` zurück. Gehen Sie nicht davon aus, dass jede Sortierung ein führendes Minuszeichen unterstützt oder mit jedem Lernobjekttyp funktioniert.
2. `dueDate` oder `dateEnrolled` ohne registriert/gestartet/abgeschlossen `filter.learnerState` gibt den Titel `Incorrect field value` zurück, und `dateCreated` zusammen mit `jobAid` gibt den Titel `Incorrect sort field` zurück. Verwenden Sie für eine unterstützte Sortierung des Fälligkeitsdatums oder des Registrierungsdatums eines Teilnehmers einen geeigneten Filter für &quot;Registriert/Begonnen/Abgeschlossen&quot;. Bitten Sie den **Administrator**, die Registrierung des Teilnehmers und den **Autor** zu überprüfen, ob die relevanten Instanzdaten fehlen, wenn erwartete Daten fehlen.
3. Wählen Sie eine andere unterstützte Sortierung für eine nicht unterstützte Kombination aus. Wenn Sie einen Kurstermin ändern, wird keine Sortierung aktiviert, die für diesen Endpunkt oder diese Rolle nicht verfügbar ist.

### Filter können nicht kombiniert werden, oder ein Filterwert wird abgelehnt (Titel `Incorrect filter`, `Field Unexpected`, `Incorrect field value` oder `Bad request. Check url, params and headers`).

1. Beginnen Sie mit dem einfachen Aufruf und fügen Sie Filter nacheinander hinzu. Befolgen Sie die Endpunktregeln für IDs, Lesezeichen, Autorentypen und Teilnehmerstatus. Der Titel gibt Aufschluss über den Bereich: gemischte interne und externe Autoren geben `Incorrect filter` zurück; `filter.availability` und mehr als vier `sortLanguage` Werte geben `Incorrect field value` zurück. Eine unbekannte Stadt, eine Ankündigungsgruppe, ein Label, ein Tag, eine falsch formatierte Dauer, ein ID-Problem, ein negativer Paging-Wert oder ein ungültiger Datumsbereich geben `Bad request. Check url, params and headers` zurück.
2. Bitten Sie den **Administrator**, die vom Filter verwendeten Kontowerte zu überprüfen, z. B. Benutzergruppen, Zielgruppen für Ankündigungen oder Beschriftungen. Bitten Sie den **Autor**, die relevanten Tags, Kenntnisse oder Autorenzuweisungen zu bestätigen.
3. Verwenden Sie separate Anforderungen für inkompatible Auswahlen. Mit einer UI-Einstellung kann keine nicht unterstützte Filterkombination gültig gemacht werden.

### Der Anforderungstext, die Methode oder die Header sind falsch (HTTP 400; Andere HTTP-Status können ebenfalls auftreten)

HTTP 400 kann `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` oder `Invalid format supplied for attributes/body, please check your input payload` verwenden. Korrigieren Sie die Anforderung entsprechend dem zurückgegebenen Titel und den Informationen.

1. Überprüfen Sie die HTTP-Methode, die URL, den `Accept`-Header und das Anforderungsbeispiel des Endpunkts. Verwenden Sie für die Abfrage &quot;POST&quot; den erforderlichen Inhaltstyp und eine gültige JSON-Datei.
2. Verschieben Sie die Abfrageparameter nicht in einen JSON-Haupttext, und fügen Sie dem Haupttext der POST-Abfrage keinen `data`-Wrapper hinzu.
3. Es sind keine Änderungen am Inhalt des Autors oder Administrators erforderlich. Bitten Sie den **Integrationsadministrator**, einen Proxy oder eine Middleware nur dann zu überprüfen, wenn die Methode, die Header oder der Body neu geschrieben werden.

### Anforderungen sind eingeschränkt (HTTP 429)

1. Halten Sie Anforderungen an und folgen Sie `Retry-After` (die Anzahl der Sekunden, die gewartet werden soll), wenn sie zurückgegeben werden. Eine gedrosselte Anforderung gibt HTTP 429 mit dem Haupttext `{"message":"429 Too many requests"}` und den Kopfzeilen `Retry-After`, `x-rate-limit` und `x-burst` zurück. Es wird nicht das Standardfehlerformat verwendet. Die in [Angebotssätze für angeforderte &#x200B;](#advertised-request-rates) angegebenen Sätze sind Referenzbeschriftungen, und das erzwungene Limit kann abweichen.
2. Bitten Sie den **Integrationsadministrator**, parallele Aufträge, wiederholte Abfragen und andere Anwendungen, die dasselbe Konto verwenden, zu überprüfen. Reduzieren Sie parallele Anforderungen und verwenden Sie Paging oder Stapel innerhalb der unterstützten Grenzen.
3. Wiederholen Sie den Vorgang mit einer begrenzten Verzögerung. Ein Autor muss die Lerninhalte nicht ändern.

### Die Anforderung konnte nicht abgeschlossen werden (Titel `An internal error occurred` oder HTTP 5xx).

1. Notieren Sie den Antwortstatus, die Fehlermeldung und jede beliebige Anforderungs-ID. Entfernen Sie Token, Geheimnisse, signierte URLs und persönliche Daten, bevor Sie die Diagnose freigeben.
2. Bei einer HTTP 5xx-Antwort versuchen Sie es nach einer kurzen, begrenzten Wartezeit erneut. Korrigieren Sie bei einem HTTP 400-Objekt mit dem Titel &quot;`An internal error occurred`&quot; (z. B. einer Teilnehmeranforderung für einen unsichtbaren oder unbekannten Katalog) die ID oder die Einrichtung der Freigabe. Wenn die Anforderung unverändert wiederholt wird, ist das nicht hilfreich. Ein unerwarteter Fehler kann auch HTTP 400 mit dem Titel `Generic Error. Check your input.` zurückgeben.
3. Bitten Sie den **Administrator**, den Zieldatensatz zu überprüfen, und den **Autor**, den zugehörigen Inhalt zu überprüfen, wenn die Meldung ein Inhaltsproblem identifiziert. Wenn das Problem weiterhin besteht, wenden Sie sich mit der geschwärzten Anfrage und Antwort an den Adobe Learning Manager-Support.

### Ein Katalog oder Kurs fehlt in den Teilnehmerergebnissen

1. Bestätigen Sie den Anrufer mit `GET /user`. Beginnen Sie mit einer einfachen Abfrage, fordern Sie die beabsichtigte `filter.loTypes` an, und verwenden Sie `filter.ignoreEnhancedLP=false`, wenn erweiterte Lernprogramme benötigt werden.
2. Bitten Sie den **Administrator**, **Kataloge > Inhalt** zu überprüfen, zu bestätigen, dass der Katalog aktiviert ist, und **Intern freigeben** für die eigentliche Gruppe des Teilnehmers zu aktivieren. Überprüfen Sie auch den Standardkatalog und alle anderen Kataloge, die Zugriff gewähren.
3. Bitten Sie den **Autor** zu bestätigen, dass der Kurs oder das Lernprogramm veröffentlicht wurde und die gewünschte Instanz verfügbar ist. Wiederholen Sie die Teilnehmeranforderung, nachdem die gewünschten Einstellungen gespeichert wurden. Ein Administratorergebnis ist keine Teilnehmervorschau.

### Ein sichtbarer Kurs kann nicht für

1. Lesen Sie den gewünschten Kurs und die gewünschte Instanz. Das Ergebnis der Katalogmitgliedschaft von `true` bestätigt nicht, dass eine Registrierung verfügbar ist.
2. Bitten Sie den **Administrator**, die vorhandene Registrierung des Teilnehmers, die Verfügbarkeit der Instanz, die Sitzplatzbeschränkungen, Fristen und jeden Arbeitsablauf für den kostenpflichtigen Zugriff oder die Genehmigung zu überprüfen.
3. Bitten Sie den **Autor**, den Registrierungstyp und die erforderlichen Voraussetzungen in den Kurseinstellungen zu überprüfen. Verwenden Sie den unterstützten Registrierungsfluss für diese Einstellungen. nicht versuchen, sie mit einem Katalog- oder Sichtbarkeitsaufruf zu umgehen.

### Katalogbeschriftung, Speicherort oder Ankündigungsfilter werden abgelehnt

1. Verwenden Sie die im Konto verfügbaren Werte. Überprüfen Sie den genauen Filternamen und entfernen Sie während des Tests nicht zugehörige Filter. Für erweiterte Beschriftungen/Tags sollten 10 UND-Gruppen und 20 Auswahlmöglichkeiten pro Gruppe vorhanden sein.
2. Bitten Sie den **Administrator**, die konfigurierten Katalogbeschriftungen (**Einstellungen > Katalogbeschriftungen**) zu bestätigen und zu bestätigen, ob Beschriftungen angezeigt werden (**Einstellungen > Allgemein > Katalogbeschriftungen anzeigen**) oder die für die Anforderung relevanten Speicherorte im Klassenzimmer und die Ankündigungszielgruppen.
3. Für Tag- oder Kenntnisfilter bitten Sie den **Autor**, die Tags und Kenntnisse zu überprüfen, die dem Inhalt zugewiesen sind. Korrigieren unbekannter Werte in der Anforderung Wenn Sie einen Kurs ändern, wird kein nicht unterstützter Filter aktiviert.

### Beispiele für Antworten

Verwenden Sie den HTTP-Status und alle Details in der Antwort, um die entsprechenden Schritte zur Fehlerbehebung auszuwählen. Das folgende Beispiel zeigt eine Fehlerantwort. Eine leere erfolgreiche Antwort muss nicht als JSON analysiert werden.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. Wichtige Hinweise zur Verwendung

1. **Die Katalogtag-Gruppen-Vorgänge, nicht ein einheitliches Berechtigungsmodell.** Vier Support-Teilnehmer und -Administrator es gibt nur Teilnehmer. Überprüfen Sie die Rollenmatrix erneut, wenn Sie Token ändern.
2. **Die standardmäßige LO-Abfrage gibt nur Kurse zurück.** Ein anscheinend unvollständiger Katalog ist häufig ein fehlender filter.loTypes-Wert.
3. **Das Lernprogramm ist der API-Name für den Lernpfad.** Die UI-Nomenklatur benennt IDs, zulässige Parameterwerte oder den loType der Ressource nicht um, wodurch learningProgram beibehalten wird.
4. **Bekannte IDs gewähren keinen Zugriff.** Teilnehmer-IDs werden durch Sichtbarkeit gefiltert, und durch Detaillesen können ausgeblendete LOs als nicht vorhanden gemeldet werden.
5. **Mitgliedschaft, Sichtbarkeit, Berechtigung und Nutzung sind separate Prüfungen.** Verwenden Sie niemals membership=true als alleinigen Grund, um die Registrierung oder den Start zu aktivieren.
6. **Die Mitgliedschaft ist nur für Kurse und absichtlich mehrdeutig für &quot;false&quot;.** Bei unbekannten und anderen Konto-IDs wird nicht angezeigt, ob ein Kurs vorhanden ist.
7. **Eine Administratorantwort ist keine Teilnehmervorschau.** Die persönliche Registrierung und mehrere Teilnehmerfelder werden nicht im Administratormodell veröffentlicht.
8. **Die Veröffentlichung ist keine Instanzverfügbarkeit.** Registrierungsfristen, Richtlinien zur Einstellung der Teilnahme, Lizenzen, Genehmigung, kostenpflichtiger Zugriff, Voraussetzungen und Status der Kursinstanz gelten weiterhin.
9. **Katalogsichtbarkeit kann mehrere Routen haben.** Der Standardkatalog, ein anderer freigegebener Katalog und die vorhandene Teilnehmerregistrierung können Unterschiede erklären, nachdem ein benutzerdefinierter Katalog geändert wurde.
10. **Die Einstellung kann konfiguriert werden.** In der Dokumentation der öffentlichen Benutzeroberfläche wird die Einstellung **Einstellen** beschrieben, die steuert, ob registrierte Teilnehmer weiterhin Zugriff haben.
11. **Katalogflags sind nicht austauschbar.** Aktiviert, listable, intern durchsuchbar und default beschreiben jeweils unterschiedliche Dinge; keine Autorisierung von einem booleschen Wert aufbauen.
12. **Es ist keine Übersetzung impliziert.** Metadaten müssen für das Gebietsschema erstellt werden. language Filterung und sortLanguage werden nicht Kamera bewogen.
13. **LO-Namen sind lokalisierte Attribute.** Die Suche mit &quot;flat attributes.name&quot; ist für LOs falsch, obwohl der Katalog einen einfachen Namen hat.
14. **Veröffentlichter Text in Seitengröße und tatsächliches Verhalten sind unterschiedlich.** tragbare Nutzung von 10; Bei größeren No-Include-Seiten (bis zu 100) ist eine Validierung Ihres Kontos und ein Fallback erforderlich. Durch das Hinzufügen von &quot;Einschließen&quot; kann ein zuvor gültiges Seitenformat fehlschlagen.
15. **Batch-IDs sind immer noch auf 10 begrenzt.** Eine größere No-Include-Seite ist keine größere Batch-Nachschlagemöglichkeit.
16. **Explicit-ID-Nachschlagemöglichkeiten sind nicht mit der gefilterten Suche identisch.** Verlassen Sie sich nicht darauf, dass jeder andere Filter oder jede Sortierung auf diesem Pfad berücksichtigt wird.
17. **Cursor sind Fortsetzungstoken, keine Abonnements.** Sie stellen keine dauerhafte inkrementelle Synchronisierung, keine stabilen Snapshots oder keinen kontoweiten Löschfeed her.
18. **Der Seitenumbruch für die POST muss den Haupttext der POST beibehalten.** Der nächste Link ist kein Ersatz für die ursprüngliche Nutzlast des Filters.
19. **Zugehörige LOs sind top-N, kein paginierter Katalog.** Die Anzahl kann das zurückgegebene Array überschreiten. Ergebnisse hängen von den zugehörigen Daten und der Sichtbarkeit ab.
20. **Fehlende oder leere Werte sind normal.** Suchen Sie nach fehlenden, leeren oder leeren Feldern und ungelösten zugehörigen Datensätzen, einschließlich der Felder, die als **\[erzwungen]** markiert sind.
21. **LO-Ressourcen können nicht wahllos in Listen aufgenommen werden.** loResources-Pfade sind dort veraltet/nicht zugänglich. gezielte unterstützte Operationen verwenden.
22. **Einige Admin-Parameter werden angekündigt, aber nicht als Filter angewendet.** Siehe Abschnitt 9.3, bevor sie zur Geltendmachung eines vollständigen Berichts verwendet werden; Ungültige Werte werden weiterhin abgelehnt.
23. **HTTP 200 ist nicht das gesamte Erfolgskriterium.** Inspect-Metadaten-/Ressourcenfehler, nächste Links und fehlende angeforderte IDs.
24. **HTTP 400 ist nicht nur falsch formatierte Syntax.** Sie kann versteckte/fehlende Ressourcen oder einen generischen Fehler darstellen. Fehlerantwortformen sind nicht einheitlich.
25. **Bilder/Startlinks können gesichert oder temporär sein.** Einige Medien-URLs sind signiert. Speichern Sie sie nicht als permanente öffentliche Elemente oder entfernen Sie Abfragesignaturen.
26. **Listen- und Detaillesevorgänge können zu unterschiedlichen Zeiten geändert werden.** Inhaltsaktualisierungen, Gruppenänderungen, Indizierung und Zwischenspeicherung können zu temporären Nichtübereinstimmungen führen. Lesen Sie die Details erneut durch und vergleichen Sie die Ergebnisse. hier wird keine feste Frischeverpflichtung veröffentlicht.
27. **Die schreibgeschützte API bedeutet nicht die uneingeschränkte Wiederverwendung von Daten.** Beim Zwischenspeichern/Exportieren sollten Sie die Lizenzierung von Teilnehmern, die Sichtbarkeit von Zielgruppen, den Datenschutz und die Berechtigungen für Inhalte respektieren.
28. **Ein gelesener Inhalt ist keine Schreib-API.** Mit der Abfrage zur POST werden keine Elemente erstellt, registriert, veröffentlicht, freigegeben, vergeben oder vervollständigt.

### Verhalten von UI und API

| UI-Beobachtung | API-Interpretation | Richtige Integrationsantwort |
| --- | --- | --- |
| Der Administrator sieht einen Kurs. Teilnehmerliste nicht | Anderer Kontext, Veröffentlichung/Freigabe, Instanz-/Ausscheidungsrichtlinie oder Suchaktualität | Mit dem gewünschten Teilnehmer testen und dann die Konfiguration überprüfen |
| Ein Kurs wird in einem Katalog angezeigt | Die Mitgliedschaft ist in dieser Ansicht festgelegt, nicht unbedingt die Berechtigung zur Selbsteinschreibung. | Inspect-LO/Instanz/Registrierungsrichtlinie |
| Ein Lernprogramm ist in der Benutzeroberfläche sichtbar, fehlt aber in einer Standardabfrage | Default loTypes=course und ignoreEnhancedLP=true können den gewünschten Typ/die gewünschte Variante ausblenden | Ausführbare Typen und erweitertes Programmverhalten explizit festlegen |
| Die Benutzeroberfläche bietet ein konfiguriertes Abzeichen für einen Kurs. | Badge-Definition/Instanzkonfiguration vorhanden | Informationen zur Konfiguration finden Sie unter instances.badge . userBadges für den verdienten Datensatz |
| Die Benutzeroberfläche wird auf Französisch angezeigt, aber die API zeigt zuerst englische Metadaten an | Metadaten enthalten Gebietsschemaeinträge; Arrayreihenfolge ist nicht die Gebietsschemaauswahl | Wählen Sie den richtigen localizedMetadata-Eintrag und Fallback bewusst aus. |
| Auf der Benutzeroberfläche kann ein Autor einen Entwurf bearbeiten oder in der Vorschau anzeigen | Der Authoring-Arbeitsablauf ist keine Teilnehmererkennung | Verwenden Sie keine Teilnehmerkatalog-APIs als Entwurfsvorschau/Export |
| Kurs hat mehrere Instanzen/Registrierungen | Eine LO-Definition und eine Registrierung als primärer Teilnehmer stellen nicht jeden Versuch dar | Instanz-/Registrierungs-APIs für den gesamten Workflow verwenden |
| Ein neuer Katalog ist für Teilnehmer nicht sichtbar | Es sind bereits Inhalte vorhanden, aber die Aktivierung, Freigabe oder Gruppenmitgliedschaft ist möglicherweise unvollständig. | Überprüfen Sie alle Einrichtungsschritte, anstatt dieselbe Anforderung auf unbestimmte Zeit zu wiederholen |
| Ein extern freigegebener Katalog hat sich unerwartet geändert | Eigentümeraktualisierungen, lokale Bearbeitungen, Annahme/Ablauf der Freigabe oder Einschränkungen wirken sich auf erworbene Inhalte aus | Überprüfen der Einrichtung der Kontofreigabe und des Lesens der Empfangskonto-IDs |
| Katalogliste und zugehörige Liste stimmen nicht überein | Verschiedene Zwecke: Bestand durchsuchen und Top-N-Beziehungen anzeigen | Erwarten Sie keine identische Deckung oder Bestellung |

## Häufige Workflows erstellen

### Teilnehmerkatalog-Browser

1. Authentifizieren Sie den lizenzierten Teilnehmer und rufen Sie GET/Kataloge an.
2. Nur geeignete Katalogeinträge für das Erlebnis rendern; ein Präsentationsflag nicht als Genehmigungsentscheidung neu interpretieren.
3. Rufen Sie bei der Katalogauswahl GET /learningObjects mit filter.catalogIds und expliziten loTypes auf. Entscheiden Sie, ob erweiterte Lernprogramme aufgenommen werden sollen.
4. Rendern Sie lokalisierte Metadaten, Grafiken und verfügbare Zusammenfassungsfelder. Auflösen von zielgerichteten Einschlüssen nach Typ/ID.
5. Benutzen Sie den zurückgegebenen Cursor weiter, bis keine nächste Seite mehr übrig bleibt, mit repeat-cursor und duplicate-record -Guards.
6. Rufen Sie bei der Auswahl eines Elements Details und relevante Instanz-/Registrierungsinformationen ab, bevor Sie entscheiden, welche Aktionen angeboten werden sollen.

**Abhängigkeiten:** Katalog aktiviert/freigegeben; Teilnehmer in der gewünschten Zielgruppe; veröffentlichte Inhalte; nutzbare Instanzen und konfigurierte Features. **Vermeiden Sie:** ein Admin-Token hinter einer Benutzeroberfläche, die auf die Teilnehmer wirkt, eine Detailanforderung pro Karte und präsentieren Sie die Mitgliedschaft als Registrierungsberechtigung.

### Verwaltungskataloginventar

1. Verwenden Sie admin:read für den unterstützten Katalog und die LO-GET-Endpunkte.
2. Kataloge mit Offset-Seitenumbruch und LOs mit Cursor-Seitenumbruch auflisten, wobei jeder beabsichtigte LO-Typ angefordert wird.
3. Datensätze normalisieren nach (Typ, ID) Ein LO kann in mehr als einem Katalog auftreten. Führen Sie daher nicht die Anzahl pro Katalog als unterschiedliche LO-Anzahl zusammen.
4. Katalogstatus, LO-Status, Gebietsschemaeinträge und zurückgegebene Warnungen beibehalten. Erfinden Sie keine Felder nur für fehlende Teilnehmer, z. B. die Dauer.
5. Starten einer neuen Anforderungssequenz bei nachfolgenden Ausführungen und Hinzufügen oder Aktualisieren von Datensätzen nach (Typ, ID) Diese Endpunkte allein garantieren keine Änderungen/Löschungen seit der vorherigen Ausführung.

**Abhängigkeiten:** unterstützte Administratorkontext und anwendbaren Kontozugriff. **Vermeiden Sie:** POST-Abfragen für Administratoren, Filter nur für Teilnehmer, und gehen Sie davon aus, dass ein Admin-Datensatz beweist, dass ein bestimmter Teilnehmer sie sehen kann.

### Preflight für Kursmitgliedschaften für ein Teilnehmer-Widget

1. Validieren Sie Bewerber-IDs lokal als öffentliche Kurs-IDs.
2. Entfernen Sie doppelte IDs lokal und stapeln Sie dann maximal 10 pro Anforderung.
3. Rufen Sie isMemberOfVisibleCatalogs auf, und ordnen Sie jeden zurückgegebenen Schlüssel dem gewünschten Kandidaten zu.
4. Verwenden Sie diese Ergebnisse, um nur die Katalogmitgliedschaft zu überprüfen. Verwenden Sie die unterstützten Workflows für Details und Registrierung, um die Sichtbarkeit, Registrierung oder Verfügbarkeit zu überprüfen.
5. Zeigen Sie bei einem Anforderungsfehler einen Status &quot;Nicht verfügbar/Fehler&quot; an, anstatt jedes Element als &quot;Falsch&quot; zu behandeln.

**Abhängigkeiten:** gültiger autorisierter Teilnehmerkontext. **Vermeiden Sie:**, diesen Endpunkt auf Zertifizierungen, Arbeitshilfen oder Lernprogramme anzuwenden.

### Kompetenzorientierte Lernerfahrung

1. Fragen Sie die LOs der Teilnehmer mit genau konfigurierten Kenntnisnamen/Stufen oder unterstützten Filtern für komplexe POST ab.
2. Schließen Sie skills.skillLevel.skill ein, um den Graf &quot;actual skill&quot; aufzulösen.
3. Bei Lernprogrammen und Zertifizierungen wird die LO-Kompetenzbeziehung dokumentiert, um Sub-LO-Kenntnisse zusammenzufassen. zu vermeiden, jedes Kind blind zu gehen, nur um das gleiche Set zu rekonstruieren.
4. Verwenden Sie die speziellen APIs für Benutzerkenntnisse außerhalb dieses Handbuchs, wenn Sie persönliche Credits/Fortschritte anstelle von Inhalts-Kenntnistags benötigen.

**Abhängigkeiten:** hat Qualifikationszuordnungen und gültige Stufen erstellt. **Vermeiden Sie es:**, ein konfiguriertes Kenntnisabzeichen mit einem erworbenen Abzeichen zu verwechseln.

### Verbesserte Lernprogrammerkennung

1. Request filter.loTypes=learningProgram.
2. Legen Sie filter.ignoreEnhancedLP=false fest, wenn erweiterte Programme vorgesehen sind.
3. Gelesen: isEnhancedLP, Abschnitte, SubLOs und Bestell-/Voraussetzungsfelder werden zurückgegeben.
4. die Sichtbarkeit der einzelnen Kurse getrennt zu untersuchen; das übergeordnete Lernprogramm oder die Steuerung für die Teilnehmersuche nach Zertifizierungen kann sich darauf auswirken, ob Komponentenkurse aufgelistet werden.

**Abhängigkeiten:** Kontofunktionen, erstellte Programmkonfiguration, Veröffentlichung und Freigabe. **Vermeiden Sie in der API-Syntax das Ersetzen von learningProgram durch learningPath:**.

### Bereich &quot;Verwandte Inhalte&quot;

1. Rufen Sie für das ausgewählte LO relatedLOs mit einem expliziten Typ und einem bescheidenen Grenzwert auf.
2. Rendern Sie einen leeren Status normalerweise, wenn keine sichtbaren zugehörigen Ergebnisse vorhanden sind.
3. Geben Sie Empfehlungen, zugehörige Lernprogramme und alternative LOs in Ihrer Produktlogik separat an.
4. Verwenden Sie beim Anzeigen der Optionen für die alternative Vervollständigung die unterstützten Zieltypen. Durch das Abrufen der Alternativen wird das Ziel-Lernobjekt nicht abgeschlossen.

**Abhängigkeiten:** zugehörige/Empfehlungen/alternative Daten und Teilnehmersichtbarkeit. **Vermeiden Sie es:**, einen Massenkatalogexport von einem Top-N-Beziehungsendpunkt aus zu erstellen.

### Erweitertes Durchsuchen von Tags oder Labels nach Facetten

1. Entdecken Sie gültige konfigurierte Werte und bestätigen Sie, dass Katalogbeschriftungen konfiguriert sind und verwendet werden.
2. Erstellen Sie den POST-Filtertext als literale gepunktete Schlüssel mit verschachtelten Arrays für Boolesche Wert-Ausdrücke.
3. Innerhalb von 10 UND -Zeilen und 20 ODER -Alternativen pro Zeile aufbewahren.
4. Sortieren, Einschließen und Seitenumbruch in der URL senden hält den Filterkörper für jede Fortsetzungs-POST.
5. Bestätigen Sie, dass sich ein bekannter ausgeschlossener/eingeschlossener Artikel wie erwartet verhält. Eine 200-Antwort ist kein Ersatz für die Überprüfung der Filtersemantik.

**Abhängigkeiten:** verfasste Tags/Labels und Zugriff auf relevante Teilnehmerfunktionen. **Vermeiden:** leere Zeilen, erratene Identifizierungen, gemischte Autorentypen und unbeaufsichtigt verschachtelte Filterobjekte.

### Vorschau des Abzeichens vor Abschluss und Bestätigung der Anmeldedaten nach Abschluss

1. Lesen Sie im LO-Detail die Datei &quot;instances.badge&quot; oder das entsprechende Kennzeichen für Kenntnisstufen, um die konfigurierte Prämie anzuzeigen.
2. Fragen Sie nach dem tatsächlichen Abschluss des Teilnehmers die Benutzer-Badges des Teilnehmers mithilfe der separat dokumentierten Abzeichen-API-Berechtigungen ab.
3. Treten Sie dem erworbenen Abzeichen zu seinen Definitions-/Teilnehmer-/Modellbeziehungen bei. analysieren keine userBadge-IDs für LO-IDs.

**Abhängigkeiten:** ein Abzeichen, das auf der richtigen Instanz-/Kenntnisstufe konfiguriert ist, und die zugrunde liegende Leistung, die tatsächlich erzielt wurde. **Vermeiden Sie es:**, einen Abzeichenanhang als Nachweis für die Ausstellung zu behandeln, oder behandeln Sie eine JSON-URL für eine Assertion als vorgefertigten Baking geführt Image-/PDF-Download.

## Beheben von Problemen und Vorbereiten des Starts

### Fehlerbehebungstabelle

| Symptom | Wahrscheinliche Erklärung | Zu prüfende Inhalte |
| --- | --- | --- |
| Das Admin-Token schlägt bei der Abfrage der POST fehl. | Kein Administratorbereich für diesen Vorgang | Verwenden Sie die unterstützte Admin GET oder den richtigen Teilnehmer-Arbeitsablauf |
| Der Administrator sieht mehr/andere Inhalte als der Teilnehmer | Verschiedene Rollen-/Sichtbarkeitssemantik | Teilnehmerzielgruppe, Katalogfreigabe, Veröffentlichung und tatsächliches Teilnehmertoken |
| Lernprogramme/Zertifizierungen/Arbeitshilfen fehlen | Default loTypes=course | Bestimmt die gewünschten Typen. |
| Verbesserte Programme fehlen | ignoreEnhancedLP defaults true | Falsch festlegen und Funktion/Sichtbarkeit bestätigen |
| Katalog vorhanden, aber der Teilnehmer kann ihn nicht abrufen | Freigabe-/Aktivierungs-/Gruppenregeln | Liste der Teilnehmer/Kataloge und Einrichtung des Admin-Katalogs |
| Kurs bleibt sichtbar, nachdem ein benutzerdefinierter Katalog geändert wurde | Standard oder ein anderer Katalog/vorhandene Registrierungsroute | Alle geltenden Zugangsrouten und die Ruhestandsregelung |
| Sichtbarer Kurs kann nicht für registriert werden | Sichtbarkeit ist nicht berechtigt | Registrierungstyp, Genehmigung/Nominierung durch den Manager, Voraussetzungen, Frist, Lizenzen, Preis/Berechtigung, Instanzstatus |
| Die Mitgliedschaft gibt für eine bekannte ID &quot;false&quot; zurück. | Kein sichtbares Katalogelement in diesem Konto/Kontext oder in einem anderen Konto | Richtige Teilnehmer-, Konto-, Region- und Kurskennung nicht auf globale Nichtexistenz schließen |
| Die Mitgliedschaft ergibt 400 | Leere/missgebildete/nicht unterstützte IDs oder übergroße Anforderung | Nur durch Kommas getrennte Kurs-IDs, höchstens 10 |
| Die Mitgliedschaftsantwort hat kein Datenfeld. | Erwartete direkte Antwort auf die Karte | Lesen Sie die Antwort als ID-to-Boolean-Map |
| Nur eine Seite wird angezeigt | Seitenumbruch vom Client nicht implementiert | Versatz für Kataloge; Cursor für LO-Listen |
| POST nächste Seite wird ungefiltert | Der Kunde folgte dem nächsten als GET oder verlor den Körper | Wiederholen Sie die POST mit dem Originaltext und dem extrahierten Cursor |
| Größere Seite schlägt nach dem Hinzufügen von Include fehl | &quot;Einschlusskappe&quot; ist 10. | Seitengröße reduzieren und Stapel-IDs trennen |
| Filter scheint ignoriert zu sein | Nicht unterstützte Rolle/Pfade, Tippfehler, ID-Nachschlagezweig, eingegliederter Text oder ein angekündigter, aber nicht angewendeter Admin-Parameter | API-Referenz zur genauen Rolle vergleichen und anhand bekannter Inhalte überprüfen |
| Lesezeichenanforderung schlägt mit anderen Filtern fehl | Gegenseitig inkompatibler API-Pfad | Ausführen einer eigenständigen Lesezeichenabfrage |
| dueDate/dateEnrolled sort failed | notenrolled wurde implizit oder explizit aufgenommen | Legen Sie die Teilmenge &quot;learnerState&quot; auf &quot;Registriert/Begonnen/Abgeschlossen&quot; fest. |
| Admin dueDate gibt Warnung oder seltsame Reihenfolge zurück | Angekündigt, aber im Administratorpfad nicht sinnvoll | Unterstützte Reihenfolge verwenden Metawarnungen überprüfen |
| dateCreated-Sortierung schlägt für jobAid fehl | Nicht unterstützte Kombination aus Sortierung und Typ | Wählen Sie eine andere veröffentlichte Sortierung |
| Einschließen schlägt fehl | Als Beziehung verwendetes Attribut, ungültiger Pfad/Groß-/Kleinschreibung, übermäßige Tiefe, unzugängliche loResources | Prüfen jeder Beziehungskette und jedes Endpunkts/jeder Rolle |
| Der Administrator hat keine Dauer/Registrierung | Felder für reine Teilnehmermodelle | Nicht identische Antwortfelder nach Rolle annehmen |
| Abzeichenvorschau wird angezeigt, aber kein erworbenes Abzeichen | Konfiguration vs. Prämie | Überprüfen der tatsächlichen Vervollständigung und der BenutzerBadge-Datensätze |
| Falsche Sprache | Fehlende verfasste Übersetzung, falsche Gebietsschemaauswahl oder Sortier-/Filterverwirrung | localizedAuswahl des Metadaten-Gebietsschemas und Fallback |
| Abfrage mit gemischtem Autor schlägt fehl | Interne/externe Autoren können in der Teilnehmerabfrage nicht gemischt werden | Anforderungen nach authorType aufteilen |
| Fehler bei erweiterten Beschriftungen | Beschriftung nicht vorhanden, Beschriftungen nicht verwendet oder übergroßer Ausdruck | Kontoeinstellungen, konfigurierte Werte, 10 x 20 Grenzen |
| Verlaufsliste/Detailabweichung nach Änderungen | Verschiedenes Aktualisierungsintervall für Suche/Cache | erneut lesen und vergleichen; nicht von sofortiger vollständiger Konsistenz ausgehen |
| Nicht-JSON-Fehlertext | Gateway/Auth/Infrastrukturantwort | Status beibehalten und geschwärzte Diagnose JSON-Analyse ohne Kontext nicht fehlschlagen |
| Externe freigegebene Inhalte sind eingestellt/nicht verfügbar | Freigabe nicht akzeptiert, abgelaufen, nicht freigegeben, begrenzt oder lokal geändert | Katalogkonfiguration für Quell- und Empfangskonto |
| Anforderungen drosseln unerwartet | Stunden- oder Minutenkontingent oder gemeinsam genutzte Grenzen | Exakt angekündigte Einheit, wie Limits geteilt werden, Parallelität/Backoff |

### Bevor Sie den Live-Betrieb aufnehmen

Verwenden Sie diese Checkliste in einem Testkonto, bevor Sie die Integration starten. Schließen Sie Benutzer und Inhalte ein, die die Arbeitsabläufe darstellen, die Sie unterstützen möchten.

- [ ] Korrigieren Sie den regionalen Host, die OAuth-Anwendungsberechtigung, den effektiven Teilnehmer-/Admin-Kontext und die lizenzierte Teilnehmernutzung.
- [ ] Ein Teilnehmer in einer freigegebenen Zielgruppe sieht den erwarteten Katalog. ein zweiter Teilnehmer außerhalb dieses Publikums erhält keinen Zugriff über eine erratene ID.
- [ ] Standardkatalog- und alternative Katalogrouten werden beim Testen von Einschränkungen berücksichtigt.
- [ ] Alle vorgesehenen LO-Typen werden abgefragt. Verbesserte Lernprogramme verhalten sich wie vorgesehen.
- [ ] Mindestens zwei Katalogseiten und zwei LO-Seiten werden durchlaufen, ohne dass Datensätze gelöscht oder auf unbestimmte Zeit wiederholt werden.
- [ Bei der Fortsetzung der ]-POST werden Text, Rolle, Sortierung und Einschließen beibehalten.
- [ ] Seitengröße 10 funktioniert mit dem vorgesehenen Inhalt; Jeder optionale größere No-Include-Modus wird überprüft und verfügt über einen Fallback.
- [ ] Ein 11-ID-Batch ist fehlerfrei. IDs werden lokal bei 10 gechargt.
- [ Die ]-Mitgliedschaft behält jeden eindeutigen, wohlgeformten Kursschlüssel bei und unterscheidet zwischen falschen Ergebnissen und einem Anforderungsfehler.
- [ ] Fehlende/ausgeblendete LOs, ungültige IDs, Aufrufe falscher Rollen, ungültige Includes und abgelaufene Token erzeugen geeignete benutzerseitige Status.
- [ ] Ungültige Filterformen/Typos können einen sensiblen Export nicht im Hintergrund erweitern. Es werden bekannte Einschluss-/Ausschlussbeispiele getestet.
- [ ] Nur für Administratoren und Nur für Teilnehmer verfügbare Felder sind in Modellen für gemeinsam genutzte Antworten optional und werden nicht erstellt.
- [ ] Lokalisierte Namen, fehlende Übersetzungen, Null/Nicht-vorhanden-Beziehungen und leere Listen werden korrekt gerendert.
- [ ] Die Steuerelemente für Registrierung/Start verwenden den relevanten unterstützten Berechtigungsarbeitsablauf, nicht nur die Katalogmitgliedschaft.
- [ ] Richtlinien für Drosselungen und vorübergehende Fehler sind begrenzt. Anmeldeinformationen und signierte URLs werden geschwärzt.
- [ ] Die ausgewählte Cache-/Exportrichtlinie berücksichtigt Sichtbarkeitsänderungen, Datenschutz und Inhaltslizenzierung.

## Häufig gestellte Fragen

**Kann ein Administrator alle sieben Endpunkte anrufen?**
Anzahl Die API-Verweise für öffentliche Rollen unterstützen Administratorlesevorgänge für Kataloglisten/Details und LO-Listen/Details. Verwandte LOs, die Kursmitgliedschaft im sichtbaren Katalog und die Abfrage der POST sind nur für Teilnehmer verfügbar.

**Berechtigt die Auswahl des Administrators in der API-Referenz mein vorhandenes Token?**
Anzahl Die angezeigte API-Referenz wird geändert. Das Token/die Berechtigung/die effektive Rolle steuert weiterhin die tatsächliche Anforderung.

**Warum wird die POST zum Lesen verwendet?**
Um komplexe Filter in einem Körper zu tragen. Dieser Vorgang erstellt kein LO, registriert einen Teilnehmer oder führt nicht dazu, dass die Abfrage fortgesetzt wird.

**Muss ich die POST-Filter in data.attributes eingliedern?**
Anzahl Verwenden Sie ein flaches JSON-Objekt mit literalen gepunkteten Tasten, wie in Abschnitt 13 dargestellt. Fügen Sie &quot;Einschließen&quot;, &quot;Sortieren&quot; und &quot;Seitenumbruch&quot; in die URL ein.

**Kann ich den Katalog im Namen eines Teilnehmers abfragen, indem ich Benutzer-ID hinzufüge?**
Nicht mit diesen Pfaden. Die Teilnehmersemantik bezieht sich auf den authentifizierten Teilnehmer. Ein Aufruf des Administratorinventars entspricht nicht der Ansicht dieses Teilnehmers.

**Wie erhalte ich alle Kurse in einem Katalog?**
Verwenden Sie /learningObjects mit filter.catalogIds, filter.loTypes=course und der Cursoranforderungssequenz. /catalogs/{id} sind Katalogmetadaten, keine eingebettete vollständige Inhaltsliste.

**Warum fehlen Lernprogramme?**
Fordern Sie learningProgram explizit an, und überprüfen Sie filter.ignoreEnhancedLP, das standardmäßig true lautet. Überprüfen Sie dann die Veröffentlichung, Freigabe und Sichtbarkeit der Teilnehmer.

**Ist die maximale Seitengröße 10 oder 100?**
Verwenden Sie 10 als Standardseitengröße, insbesondere mit `include`. Einige Listen-/Abfrageanforderungen können bis zu 100 ohne `include` zulassen. Überprüfen Sie den Endpunkt in der Swagger-API-Referenz und testen Sie die größere Anforderung, bevor Sie sie verwenden. ID-Stapel sind weiterhin auf 10 beschränkt.

**Kann ich den endgültigen Cursor speichern, um nur die neuen Objekte von morgen abzurufen?**
Starten Sie für jede geplante Ausführung einen neuen Scan oder verwenden Sie einen unterstützten Änderungs-/Synchronisierungs-Workflow. Ein Erstellungsdatumsfilter bietet keinen vollständigen Datensatz über spätere Änderungen oder Löschungen.

**Bedeutet membership=true, dass ich die Schaltfläche &quot;Registrieren&quot; anzeigen sollte?**
Nicht von selbst. Es wird lediglich darauf hingewiesen, dass der Kurs zu einem Katalog gehört, der für den Teilnehmer sichtbar ist. Überprüfen Sie die Verfügbarkeit der Instanz und den unterstützten Arbeitsablauf für Registrierung/Berechtigung.

**Warum gibt &quot;membership=false&quot; nicht den Fehler &quot;missing-object&quot; zurück?**
Der Endpunkt ordnet Kurskennungen für Nichtmitglieder, fehlende und andere Konten absichtlich &quot;false&quot; zu, wobei die angeforderten Schlüssel beibehalten werden, ohne anzugeben, ob ein Kurs an einer anderen Stelle vorhanden ist.

**Kann ich den Mitgliedschaftsvorgang für ein Lernprogramm verwenden?**
Anzahl Es werden nur öffentliche Kurs-IDs akzeptiert.

**Warum unterscheiden sich die Felder &quot;Administrator&quot; und &quot;Teilnehmer&quot;?**
Die veröffentlichten Modelle sind rollenspezifisch. Zum Beispiel sind die LO-Registrierungsbeziehung und die Dauer nur für Teilnehmer verfügbar. adaptiveConfigs ist in der Swagger-API-Referenz Admin-only.

**Warum gibt ein bekanntes fehlendes LO 400 zurück?**
Die API meldet häufig fehlende oder unsichtbare Objekte mit HTTP 400. Inspect die Antwortdetails und den Code; nicht auf 404 allein angewiesen sind.

**Ist jeder Fehler nur Fehler und Details?**
Anzahl Die tatsächliche und die Referenzfehlerform sind unterschiedlich. Verarbeiten Sie den aktuellen Status und die verfügbaren Code-/Titel-/Quell- oder Meta-Diagnosen der obersten Ebene, und tolerieren Sie Gateway-/Nicht-JSON-Fehler.

**Kann ich Kataloge für anonyme Site-Besucher mit einem Teilnehmertoken anzeigen?**
In der öffentlichen Referenz wird explizit angegeben, dass Teilnehmer-APIs nicht unverändert für den nicht angemeldeten/freigegebenen Benutzerzugriff verwendet werden dürfen. Verwenden Sie ein entsprechend unterstütztes Produkt/einen entsprechend unterstützten Arbeitsablauf und bestätigen Sie die Lizenz-/Sicherheitsanforderungen mit Adobe.

**Kamera bewegt language oder sortLanguage Kursnamen?**
Anzahl Der Arbeitsablauf des Autors muss die Übersetzungen bereitstellen. Die Benutzeroberfläche wählt einen localizedMetadata-Eintrag aus und wendet einen absichtlichen Fallback an.

**Kann ich den gesamten Inhalt von einem zurückgegebenen Bild oder einer Start-URL herunterladen?**
Eine zurückgegebene URL ist keine allgemeine Berechtigung zum Weiterverteilen von Inhalten, und einige Medien-/Start-URLs können signiert oder temporär sein. Befolgen Sie die relevanten Inhalte/Player-APIs und Lizenzierungsregeln.

**Schließt das Abrufen von sourceAlternateLOs das Ziel-LO ab?**
Anzahl Es erkennt konfigurierte Alternativen. Der Abschluss ist ein separater Arbeitsablauf für die Teilnehmerleistung.

**Können die Katalogfreigabe und die Kurserstellung über diese sieben Vorgänge konfiguriert werden?**
Anzahl Sie lesen Ermittlungs-/Abfragedaten. Verwenden Sie die entsprechende Admin/Autor-Benutzeroberfläche oder separat dokumentierte unterstützte APIs für Änderungen.

## Weitere Informationsquellen

Erweitern Sie Ihre Integration mit diesen Adobe Learning Manager-Ressourcen weiter:

- [Entwicklerhandbuch: Authentifizierung, API-Modelle, Parameter und Beispiele](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual).
- [Swagger-API-Referenz nach Region](#test-in-the-swagger-api-reference). Wählen Sie die Rolle aus, die Ihrer Anwendung entspricht.
- [Benutzer hinzufügen und verwalten](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Kataloge einrichten und freigeben](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/catalogs).
- [Kurse erstellen und Instanzen konfigurieren](https://experienceleague.adobe.com/de/docs/learning-manager/using/authors/courses).
- [Gamification einrichten](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/gamification).

Wenden Sie sich für einen dauerhaften Fehler an den Adobe Learning Manager-Support mit dem Endpunkt, den betroffenen Konto-/Datensatz-IDs, dem Antwortstatus und den geschwärzten Fehlerdetails. Fügen Sie niemals Zugriffstoken oder Clientgeheimnisse hinzu.
