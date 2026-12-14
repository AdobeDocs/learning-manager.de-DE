---
title: Adobe Learning Manager Channel APIs - Entwicklerhandbuch
description: Nutzen Sie kuratierte Videos, Kanalabonnements und Teilnehmerdiskussionen in Ihren Anwendungen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# Adobe Learning Manager Channel-APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Bringen Sie die kuratierten Videoinhalte Ihres Unternehmens in ein eigenes Lernerlebnis ein. Verwenden Sie Kanal-APIs, um verfügbare Kanäle und Aufzeichnungen aufzulisten, die Abonnements und &quot;Gefällt mir&quot;-Angaben des angemeldeten Teilnehmers zu verwalten, Diskussionen anzuzeigen und Videoansichten aufzuzeichnen.

Dieser Leitfaden behandelt 12-Kanal-API-Vorgänge. Alle sind Teilnehmervorgänge. Administratoren konfigurieren Kanäle in der Adobe Learning Manager-Oberfläche. Ein Admin-Token gewährt keinen Zugriff auf diese Endpunkte.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung mit den erforderlichen Teilnehmerberechtigungen. Ersetzen Sie jede Identifizierung mit Beispielen aus Ihrem Konto, testen Sie Abonnements, Kommentare, &quot;Gefällt mir&quot;-Angaben und zeigen Sie die Nachverfolgung in einem Testkonto an, bevor Sie Teilnehmerdaten verwenden.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen, Datenschutz und Schreibsicherheit](#authentication-regions-privacy-and-write-safety)
5. [Konventionen, Nutzdatenfamilien, Seitenumbrüche und Einschränkungen](#conventions-payload-families-pagination-and-limits)
6. [Ressourcenfeld und Beziehungsreferenz](#resource-field-and-relationship-reference)
7. [Endpunkt 1: GET /channels](#endpoint-1)
8. [Endpunkt 2: GET /channels/liked](#endpoint-2)
9. [Endpunkt 3: GET /channels/displayed](#endpoint-3)
10. [Endpunkt 4: GET /channels/{id}/comments](#endpoint-4)
11. [Endpunkt 5: POST /channels/{id}/comments](#endpoint-5)
12. [Endpunkt 6: GET /channels/{id}/postStats](#endpoint-6)
13. [Endpunkt 7: GET /channels/{id}/recordings](#endpoint-7)
14. [Endpunkt 8: POST /channels/{id}/subscription](#endpoint-8)
15. [Endpunkt 9: DELETE /channels/{id}/subscription](#endpoint-9)
16. [Endpunkt 10: POST /channels/{id}/upvote](#endpoint-10)
17. [Endpunkt 11 DELETE /channels/{id}/upvote](#endpoint-11)
18. [Endpunkt 12: POST /channels/{id}/view](#endpoint-12)
19. [Fehlerbehebung](#troubleshoot-errors)
20. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
21. [Häufige Workflows erstellen](#build-common-workflows)
22. [Beheben von Problemen und Vorbereiten des Starts](#resolve-issues-and-prepare-for-launch)
23. [Häufig gestellte Fragen](#faq)
24. [Weitere Informationsquellen](#additional-resources)

Informationen zu sauberen Aufrufen, exakten JSON-Schlüsseln und aufeinander folgenden Lesevorgängen für verwandte Ressourcen finden Sie unter [Weitere Informationen ohne include](#read-related-information-without-include) lesen.

## Umfang und Ressourcen-Map

Kanäle integrieren videobasierte informelle Lerninhalte von Unternehmenswebseiten und Confluence Cloud-Seiten in Adobe Learning Manager. Diese APIs dienen dem Browsing- und Interaktionserlebnis des angemeldeten Teilnehmers. Kanaldefinitionen werden nicht erstellt, bearbeitet, synchronisiert, ausgeblendet oder gelöscht.

| Ressource oder Workflow | Betrieb | Was Ihre Anwendung erhält oder ändert |
| --- | --- | --- |
| Verfügbare Kanäle | GET /channels | Kanal-Metadaten, Abonnementstatus, Aktivitätsanzahl und automatisch bereitgestellte Aufzeichnungsressourcen |
| Kanalaufzeichnungen | GET /channels/{id}/recordings | Eine Seite mit Video-Metadaten und Wiedergabe-URLs |
| Teilnehmer mag | GET /channels/liked; POST/DELETE /channels/{id}/upvote | vom Anrufer gewünschte POST-IDs; Ähnliche des Anrufers hinzufügen oder entfernen |
| Teilnehmeransichten | GET /channels/displayed; POST /channels/{id}/view | Zeitstempel der Nachansicht für den Aufrufer Einreichen eines View-Ereignisses |
| Videodiskussionen | GET/POST /channels/{id}/comments | Lesen Sie die erste Kommentarseite oder fügen Sie einen Kommentar hinzu |
| Videostatistik | GET /channels/{id}/postStats | &quot;Gefällt mir&quot;, &quot;Anzeigen&quot; und &quot;Kommentieren&quot; sowie aufruferspezifischer &quot;Gefällt mir&quot;-Zustand |
| Kanalabonnements | POST/DELETE /channels/{id}/subscription | Anrufer abonnieren oder abbestellen |

### Wichtige Terminologie

- **Kanal:** ist eine vom Administrator konfigurierte Sammlung von Videos. Der öffentliche Ressourcentyp ist `channel`.
- **Aufzeichnen:** der Metadaten eines Videos, dargestellt als `channelRecording`. Die Aufzeichnungsressourcen-ID, die Quellaufzeichnungs-ID und die Social-Media-Post-ID sind unterschiedliche Identifizierungen.
- **Board und Beitrag:** der mit einem Kanalvideo verknüpften Identifizierungen. Verwenden Sie das Board und den Beitrag, die für diese Aufzeichnung zurückgegeben werden, wenn Sie Kommentare, Statistiken, Likes oder Ansichten anfordern.
- **Kommentar:** ein Diskussionseintrag, der als `channelComment` dargestellt wird. Eine Kommentar-ID ist keine Beitrag-ID.
- **Abonnement:** die Entscheidung des Anrufers, einem Kanal zu folgen. Es handelt sich nicht um eine Registrierung oder eine Änderung der Kanalkonfiguration.
- **Teilnehmerkontext:** der effektive Kontext des Zugriffstokens. Wenn Sie in der Benutzeroberfläche Administrator- oder Autorenrollen innehaben, wird ein Admin-Token nicht in ein Teilnehmer-Token umgewandelt.

## Kurzreferenz und Rollenmatrix

Alle folgenden Pfade sind relativ zum regionalen Host Ihres Kontos, gefolgt von `/primeapi/v2`. Bei Namen und Pfaden wird zwischen Groß- und Kleinschreibung unterschieden. OAuth-Geltungsbereiche sind Anwendungszuschüsse, keine Kontorollen.

| # | Vorgang | Teilnehmerbereich | Verfügbarkeit für Administratoren | Erfolgreich | Anforderungstext |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /channels | Teilnehmer:read | Nicht unterstützt | 200 | Keine Körperschaft |
| 2 | GET /channels/liked | Teilnehmer:read | Nicht unterstützt | 200 | Keine Körperschaft |
| 3 | GET /channels/displayed | Teilnehmer:read | Nicht unterstützt | 200 | Keine Körperschaft |
| 4 | GET /channels/{id}/comments | Teilnehmer:read | Nicht unterstützt | 200 | Keine Körperschaft |
| 5 | POST /channels/{id}/comments | Teilnehmer:write | Nicht unterstützt | 201 | Flaches JSON mit Text der obersten Ebene |
| 6 | GET /channels/{id}/postStats | Teilnehmer:read | Nicht unterstützt | 200 | Keine Körperschaft |
| 7 | GET /channels/{id}/recordings | Teilnehmer:read | Nicht unterstützt | 200 | Keine Körperschaft |
| 8 | POST /channels/{id}/subscription | Teilnehmer:write | Nicht unterstützt | 200 | Keine Körperschaft |
| 9 | DELETE /channels/{id}/subscription | Teilnehmer:write | Nicht unterstützt | 200 | Keine Körperschaft |
| 10 | POST /channels/{id}/upvote | Teilnehmer:write | Nicht unterstützt | 200 | Keine Körperschaft |
| 11 | DELETE /channels/{id}/upvote | Teilnehmer:write | Nicht unterstützt | 200 | Keine Körperschaft |
| 12 | POST /channels/{id}/view | Teilnehmer:write | Nicht unterstützt | 200 | Keine Körperschaft |

Der API-Verweis zeigt eine Rate von **15 Anforderungen pro Minute** für jeden Teilnehmervorgang an. Dieser Wert ist eine Informationsbeschriftung, nicht der erzwungene Grenzwert (siehe Hinweis zu Anforderungsgrenzwerten oben in diesem Handbuch). Für diese nicht unterstützten Administratorvorgänge gibt es keine geltende Administratorrate.

### Zu berücksichtigende Zugriffsregeln

- Verwenden Sie `learner:read` für die sechs GET-Vorgänge und `learner:write` für die sechs Vorgänge, die die Interaktion ändern. Ein Schreib- und Bestätigungs-Workflow benötigt außerdem Lesezugriff für seine Bestätigungsanforderung.
- Abonnements, &quot;Gefällt mir&quot;-Angaben und Listen mit angezeigten Beiträgen beziehen sich auf den aktuellen Anrufer. Mit keinem `userId`-Zielparameter können diese Vorgänge für einen anderen Teilnehmer ausgeführt werden.
- Ein Admin-Token ist keine Übermenge eines Teilnehmer-Tokens. Verwenden Sie die Administratoroberfläche für die Kanalverwaltung und ein Teilnehmer-Kontext-Token für diese APIs.
- Eine Kanalpfad-ID ersetzt nicht die entsprechenden `boardId` und `postId` für ein Video. Beziehen Sie alle drei aus demselben Kanal/Aufzeichnungs-Workflow.
- In dieser Familie gibt es keinen PATCH-Vorgang. Nur die Kommentarerstellung akzeptiert einen JSON-Text.

## Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen

### Kanäle aktivieren und vorbereiten

Der **Administrator** besitzt eine Kanalkonfiguration.

1. Wählen Sie in der Administratoroberfläche **Kanaleinstellungen** und aktivieren Sie die Kanalfunktion.
2. Wählen Sie auf der Registerkarte **Kanäle** die Option **Kanal hinzufügen** aus. Geben Sie den Kanalnamen und die Beschreibung ein, wählen Sie **Webseite** oder **Seite** für Zusammenfluss aus und geben Sie die Quell-URL ein.
3. Für Confluence Cloud-Inhalte schließen Sie die Einrichtung der Quellauthentifizierung ab, die in [Kanäle erstellen](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/create-channels) beschrieben ist. Vermeiden Sie Details zur Quellauthentifizierung in API-Beispielen und freigegebenen Protokollen.
4. Legen Sie **Für Teilnehmer sichtbar** für den beabsichtigten Kanal fest. **Automatisch synchronisieren** separat konfigurieren; Teilnehmersichtbarkeit und automatische Synchronisierung sind unterschiedliche Einstellungen.
5. Verwenden Sie **Jetzt testen**, um zu bestätigen, dass die konfigurierte Quelle Videos liefert, und erstellen oder speichern Sie dann den Kanal.
6. Konfigurieren Sie ggf. die Kanaldesignfarbe, die Durchforstungsfrequenz und die Durchforstungseinstellungen unter **Erweiterte Tiefen anzeigen**. Die Benutzeroberfläche unterstützt eine maximale Crawl-Tiefe von 2; Dies ist eine Einstellung für die Quellcrawling-Funktion, keine API-Include-Tiefe.
7. Öffnen Sie die Teilnehmererfahrung mit einem geeigneten Teilnehmer, und bestätigen Sie, dass der Kanal und seine Videos verfügbar sind.

Die unterstützten Quellvideoformate sind MP4 und WebM. Die Navigation der Teilnehmerkanäle hängt von einem sichtbaren Kanal ab, der mindestens ein Video enthält. Die API-Kanalliste kann weiterhin einen aktiven Kanal ohne ausgefüllte Aufzeichnungsliste enthalten.

### Abhängigkeitszuordnung von Konfiguration zu API

| Eigentümer/Einstellung | API-Auswirkungen | Zu prüfende Inhalte |
| --- | --- | --- |
| Administrator: Kanal-KEs | Verfügbarkeit der Channel-Erfahrung | Kanaleinstellungen; bestätigen, dass die Funktion aktiviert ist |
| Administrator: Sichtbar für Teilnehmer | Gibt an, ob Teilnehmern ein Kanal gelegt wird | Kanal öffnen und seine Sichtbarkeit überprüfen; Überprüfen Sie es als gewünschten Teilnehmer. |
| Administrator: source und Jetzt testen | Aufzeichnen von Metadaten und Wiedergabe-URLs | Bestätigen Sie, dass die Quelle die gewünschten Videos liefert, und speichern Sie die Änderungen. |
| Administrator: Automatische Synchronisation und Durchforstungsfrequenz | Wie Quelländerungen den Kanal erreichen | Synchronisationseinstellungen getrennt von der Sichtbarkeit überprüfen |
| Administrator: Quellinhalt | Welche Videos sind noch verfügbar? | Inspect die Quelle an, wenn ein Video verschwindet oder keine Wiedergabe-URL hat |
| Integrationsadministrator: Antragsregistrierung | Lese-/Schreibberechtigungen für Teilnehmer | Anwendungen; Registrieren oder Überprüfen der Anwendung und der ausgewählten Geltungsbereiche |
| Teilnehmer: Abonnements, &quot;Gefällt mir&quot;-Angaben und Diskussionen | Aufruferspezifische Interaktion | Alle, abonnierte oder &quot;Gefällt mir&quot;-Kanäle öffnen und die Diskussion zum Video anzeigen |
| Autor: formale Lerninhalte | Separate Authoring-Workflows | Das Kanalmanagement ist eine Administratoraufgabe. Autor-Berechtigungen autorisieren diese APIs nicht |

### UI- und API-Grenzen

Die Administratoroberfläche unterstützt das Erstellen, Bearbeiten, Ausblenden, Deaktivieren, Löschen und Konfigurieren von Kanälen. Diese 12 APIs unterstützen den Zugriff und die Interaktion der Teilnehmer, nicht diese Verwaltungsaufgaben.

Die Teilnehmerschnittstelle stellt die Registerkarten **Alle**, **Abonniert** und **Gefällt mir**, **Alle anzeigen**, **Video ansehen** und den Abschnitt **Diskussion starten** eines Videos bereit. Verwenden Sie sie, um ein Abonnement, wie z. B., zu bestätigen oder um mit demselben Teilnehmer zu kommentieren, der für die API-Anforderung verwendet wurde.

Ein Ereignis in der Kanalansicht zeichnet informelle Videointeraktionen auf. Interpretieren Sie es nicht als Note, Abschlussergebnis oder Aktualisierung der formalen Lernteilnahme.

## Authentifizierung, Regionen, Datenschutz und Schreibsicherheit

Registrieren Sie die Anwendung und erhalten Sie ein OAuth-Zugriffstoken mit den erforderlichen Teilnehmern. Verwenden Sie den Ihrem Konto zugewiesenen Host sowohl für Autorisierungs- als auch für API-Anforderungen.

### Testen in der Swagger-API-Referenz

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | https://learningmanagereu.adobe.com |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | https://learningmanagerfr.adobe.com |

1. Öffnen Sie die Referenz für die Region Ihres Kontos. Wählen Sie in **Rolle auswählen** **Teilnehmer** für Kanalvorgänge aus. Durch die Auswahl von **Admin** wird kein Zugriff auf diese Vorgänge gewährt und die Berechtigungen eines vorhandenen Tokens werden nicht geändert.
2. Wählen Sie **Autorisieren** und melden Sie sich beim entsprechenden Testkonto mit den erforderlichen Anwendungsberechtigungen an.
3. Erweitern Sie **channel**, und wählen Sie den Vorgang aus. Geben Sie den Pfad und die Abfragewerte ein. Fügen Sie für die Kommentarerstellung den separaten JSON-Text ein, nachdem Sie die Beispieltexte und -Identifizierungen ersetzt haben.
4. Wählen Sie **Testen!**. Es sendet eine echte Bitte. Verwenden Sie ein Testkonto für Kommentare, Abonnements, &quot;Gefällt mir&quot;-Angaben und das Anzeigen der Nachverfolgung.
5. Inspect **Anforderungs-URL**, der generierte **Curl**-Wert, der Antwortstatus und der Text. Bestätigen Sie den regionalen Host, die einfachen Paging-Namen und die separaten Board-/Post-Identifizierungen.
6. Schwärzen Sie Token, persönliche Informationen und eingeschränkte Video-URLs, bevor Sie Anforderungs-URL, Curl-URL oder Antwortdetails freigeben. Der generierte Curl-Wert ist für die Überprüfung nützlich. Dieses Handbuch enthält keine Befehlszeilenbeispiele.

### Kopfzeilen

Verwenden Sie die folgenden Header für API-Anforderungen:

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

Für **POST /channels/{id}/comments** verwenden Sie außerdem:

```http
Content-Type: application/json
```

Die HTTP-Beispiele zeigen vollständige Anforderungs-URLs. Die Anforderungen für Abonnements, Upvote und View weisen **keinen Body** auf. Fügen Sie ihnen keinen JSON:API-Umschlag hinzu.

### Datenschutz und minimale Rechte

- Lassen Sie den Zugriff jedes Teilnehmers individuell. Verwenden Sie kein freigegebenes Teilnehmertoken, um anonymen Benutzern private Kanalinhalte legen.
- Geben Sie nur die für den angemeldeten Teilnehmer geeigneten Inhalte und Informationen zur Beteiligung zurück. Post-IDs und Video-URLs sind keine Berechtigungszugeständnisse oder Links zur öffentlichen Freigabe.
- Bei Kommentartext, Anzeigenamen, Benutzer-IDs, &quot;Gefällt mir&quot;-Angaben und Zeitstempeln kann es sich um persönliche oder organisatorische Zeichen handeln. Protokolle und zwischengespeicherte Daten minimieren.
- Geben Sie niemals Zugriffstoken, Anwendungsgeheimnisse, Quellauthentifizierungsdetails oder Antwortdiagnosen mit persönlichen Informationen frei.
- Autorenberechtigungen und der Benutzeroberflächenzugriff für Administratoren ersetzen nicht die von Teilnehmern gewährten Berechtigungen, die für diese API-Familie erforderlich sind.

### Sichere Behandlung von Veränderungen

Notieren Sie den gewünschten Kanal, das Board, den Beitrag, den Teilnehmer und die Aktion, bevor Sie sich ändern. Überprüfen Sie nach einem Timeout oder einem Fehler das Ergebnis, bevor Sie dieselbe Änderung erneut senden, insbesondere zur Kommentarerstellung.

Validieren Sie optionale Antwortfeldselektoren vor dem Schreiben. Ein Antwortformatierungsfehler kann auftreten, nachdem eine Änderung bereits angewendet wurde. Eine 200- oder 201-Antwort mit `data: null` ist kein JSON-Analysefehler, und die Ansichtsverfolgung erfordert eine separate Ergebnisüberprüfung.

## Konventionen, Nutzdatenfamilien, Seitenumbrüche und Einschränkungen

### Die richtigen Identifizierungen abrufen und verwenden

Alle Beispiel-Identifizierungen in diesem Leitfaden sind fiktiv. Ersetzen Sie sie durch Identifizierungen, die für Ihr Konto zurückgegeben wurden. Ressourcenkennungen beibehalten, wie zurückgegeben; leiten Sie keine Beitrags-ID ab, indem Sie eine Aufzeichnungs-ID teilen.

| Bezeichner | Bezugsquellen | Einsatzgebiete |
| --- | --- | --- |
| Kanal-ID | GET /channels: data[].id | {id} in Kanalpfaden ersetzen |
| Board-ID | GET /channels: data[].attributes.boardId; oder GET /channels/{id}/recordings: data[].attributes.boardId | boardId-Abfrageparameter für Kommentare, Statistiken, Upvote und Views |
| Beitrags-ID | GET /channels/{id}/recordings: data[].attributes.postId | postId-Abfrageparameter für Kommentare, Statistiken, Upvote und Views mit &quot;Gefällt mir&quot;-IDs vergleichen |
| Quellschlüssel | GET /channels/{id}/recordings: data[].attributes.sourceKey | sourceKey auf GET /channels/{id}/postStats, wenn die POST-ID aufgelöst werden muss |
| Aufzeichnungsressourcen-ID | GET /channels/{id}/recordings: data[].id; oder GET /channels: included[].id where type=channelRecording | Ressourcenabgleich und Anwendungscaching kein Kanalpfad oder keine PostId-Eingabe |
| Quellaufzeichnungs-ID | Aufzeichnungsattribute.recordingId | Quell-Video-Metadaten identifizieren keine POST-ID oder Kanal-ID |
| Kommentar-ID | GET /channels/{id}/comments: data[].id | Einen zurückgegebenen Kommentar identifizieren; Diese Familie hat keinen Kommentar-Aktualisierungs-/Löschvorgang. |
| Benutzer-ID des Anrufers | GET /user: data.id | Identifizieren des aktuellen Aufrufers in Ihrer Anwendung keine Eingabe des Zielbenutzers bei Kanalvorgängen |
| Kommentator-Benutzer-ID | GET /channels/{id}/comments: data[].attributes.userId | Autorisierte GET /users/{id}-Profilsuche, falls erforderlich und zulässig |

Wenn `postId` leer ist, aber `boardId` und `sourceKey` verfügbar sind, rufen Sie [postStats](#endpoint-6) an, und verwenden Sie die `meta.postId` nur, wenn sie zurückgegeben wird. Reichen Sie keine Kommentare oder Reaktionen mit einer ausgearbeiteten Post-ID ein.

Die Beispiele verwenden durchgehend Kanal `410`, Board `720` und Beitrag `93001`. Diese Zahlen sind keine Datensätze in Ihrem Konto.

### Ressourcen- und Metadatenumschläge

Ressourcenlisten verwenden `data` als Array. Ressourcen haben `id`, `type` und `attributes`. Kanal-, Aufzeichnungs- und Kommentarobjekte stellen kein `relationships`-Objekt bereit.

Mehrere Vorgänge geben stattdessen `data: null` mit nützlichen Informationen in `meta` zurück:

| Vorgang | Lesen Sie diese Tasten |
| --- | --- |
| GET /channels | data[], included[], meta.total, meta.count, meta.limit, meta.offset |
| GET /channels/{id}/recordings | data[], meta.total, meta.limit, meta.offset |
| GET /channels/{id}/comments | Daten[] |
| GET /channels/liked | meta.likedPostIds[], meta.total |
| GET /channels/displayed | meta.viewposts[].postId, meta.viewposts[].viewatMs, meta.total |
| GET /channels/{id}/postStats | meta.likeCount, meta.viewCount, meta.commentCount, meta.isLiked, optionale meta.postId |
| POST/DELETE /channels/{id}/subscription | meta.channel_id |
| POST /channels/{id}/comments; POST/DELETE /channels/{id}/upvote; POST /channels/{id}/view | links.self und data:null; Es wird keine erstellte Ressource angegeben. |

Ressourcenattribute mit Nullwert werden ausgelassen. Behandeln fehlender Felder getrennt von einem Wert vom Typ null, false oder eine leere Zeichenfolge. Automatische Aufzeichnungsressourcen werden in `included` angezeigt, wenn sie bereitgestellt werden, nicht in `data` in der Kanalliste.

### Anforderungsstellen sind nicht einheitlich

| Vorgang | Anforderungsformat | Wichtige Regel |
| --- | --- | --- |
| POST /channels/{id}/comments | Flaches JSON-Objekt mit Text der obersten Ebene | Content-Type: application/json; Verwenden einer nicht leeren Zeichenfolge; Kein Daten-/Typ-/Attribute-Wrapper |
| POST/DELETE /channels/{id}/subscription | Nur Pfad, kein Text | Ändert das Abonnement des Anrufers |
| POST/DELETE /channels/{id}/upvote | Pfad- und boardId-/postId-Abfragewerte, kein Haupttext | Beide Abfrageparameter sind erforderlich. |
| POST /channels/{id}/view | Pfad- und boardId-/postId-Abfragewerte, kein Haupttext | Beide Werte an Anforderungsverfolgung senden |

Bei Kommentaren wird der umgebende Leerraum zugeschnitten. Es wird nur der `text`-Wert der obersten Ebene verwendet. andere Textfelder keinen anderen Benutzer, Kanal oder Beitrag auswählen. Geben Sie eine JSON-Zeichenfolge an, obwohl andere JSON-Werte in Text konvertiert werden können. Eine explizite JSON-Null ist kein geeigneter Kommentar.

### Seitenumbruch und Beschränkungen

| Vorgang | Standardlimit | Standardoffset | Angewendete Höchstgrenze | Seitenumbruchinformationen |
| --- | --- | --- | --- | --- |
| GET /channels | 100 | 0 | 1-500 | meta.total/count/limit/offset |
| GET /channels/liked | 200 | 0 | 1-500 | meta.total; Vom Anrufer verwalteter Offset |
| GET /channels/displayed | 200 | 0 | 1-500 | meta.total; Vom Anrufer verwalteter Offset |
| GET /channels/{id}/recordings | 20 | 0 | 1-500 | meta.total/limit/offset |
| GET /channels/{id}/comments | Behobene ersten 20 | Fest 0 | Nicht anruferselektierbar | Keine Paging-Parameter oder nächste Verknüpfung |

Die vier ausgelagerten Vorgänge wenden Standardwerte an, wenn `limit` oder `offset` ausgelassen wird. Grenzwerte unter 1 werden zu 1; die Grenzwerte über 500 werden zu 500; Negative Offsets werden zu 0. Versenden Sie praktische positive Grenzen und nicht negative Abstände, anstatt sich auf die Korrektur zu verlassen.

Verwenden Sie **plain** `limit` und `offset`, nicht `page[limit]`, `page[offset]` oder `page[cursor]`. Die Seite [...] Namen steuern diese Seiten nicht. Das Angeben von Seite[limit] über 10 kann zu einem Fehler führen, dass das Seitenlimit überschritten wurde, obwohl das richtige Nur-Limit bis zu 500 unterstützt. Entfernen Sie den falschen Parameter, anstatt die Kanalbeschränkung auf 10 zu reduzieren.

Kein Kanalvorgang generiert `links.next`. Erweitern Sie nach dem Verarbeiten einer Seite den Versatz für den Standardstil um den angewendeten Grenzwert. `meta.limit` verwenden, wenn vorhanden; Andernfalls verwenden Sie Ihr angefordertes Limit nach der 1-500 Korrektur. Wird angehalten, wenn die angeforderte Seite leer ist. Verwenden Sie nicht eine Fallbackaufzeichnung `meta.total` allein als Nachweis dafür, dass alle Videos abgerufen wurden.

Werte müssen ganze Zahlen sein, die der Ganzzahl der Anforderung entsprechen. Sehr große Offsets können Offset-Arithmetikfehler verursachen. Seitenumbruchpositionen sind keine dauerhaften Synchronisationsprüfpunkte; Cursor aus anderen API-Familien können hier nicht verwendet werden.

### Sortieren, Filtern und Einfügen von Feldern mit wenig Platz

Bei diesen Vorgängen wird `sort`, `ids`, der Kanalnamenfilter, der Filter &quot;Nur abonniert&quot; oder der Datumsfilter nicht unterstützt. Durch das Hinzufügen werden diese Auswahlverhalten nicht bereitgestellt.

Verwenden Sie `isSubscribed` aus der Kanalliste, um eine abonnierte Ansicht zu erstellen. Schnittmenge mit verknüpften POST-IDs mit verfügbaren `postId`-Aufzeichnungswerten, um eine verknüpfte Ansicht zu erstellen. Gehen Sie nicht davon aus, dass die Liste der &quot;Gefällt mir&quot;-Angaben nur Kanalaufzeichnungen enthält oder jeder aufgeführte Beitrag noch verfügbar ist.

Automatisch mit der Kanalliste gelieferte Aufzeichnungen werden in Aktivitätsgruppen zusammengestellt, die nach absteigendem veröffentlichten Zeitstempel sortiert sind. Dies ist keine globale Bestellung über alle Kanäle hinweg. Der dedizierte Aufzeichnungsendpunkt behält seine zurückgegebene Reihenfolge bei. die anderen Listen keine vom Client auswählbare Reihenfolge festlegen.

Leseantworten können Selektoren für spärliche Felder wie `fields[channel]`, `fields[channelRecording]` und `fields[channelComment]` verwenden. Wählen Sie Namen aus den Feldtabellen in Abschnitt 6 aus. Die Ressourcen &quot;`id`&quot; und &quot;`type`&quot; bleiben außerhalb der Attribute, und die Feldauswahl filtert &quot;`meta`&quot; nicht.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

Behalten Sie die für den nächsten Vorgang benötigten Identifizierungen bei. Testen Sie Feldselektoren auf einer Leseanforderung, bevor Sie sie auf einer Schreibanforderung verwenden.

### Lesen Sie verwandte Informationen ohne Einschließen

Die angeforderte `include`-Erweiterung wird **nicht unterstützt** von einem Kanalvorgang. Dies gilt für beide Rollen: Teilnehmer-Vorgänge erweitern die angeforderten Pfade nicht, und die Vorgänge selbst sind im Administratorkontext nicht verfügbar. Es gibt keine verschachtelten oder polymorphen Include-Pfade in dieser Familie.

Automatische `included`-Aufzeichnungen auf GET/Channels bedeuten nicht, dass ein `include=recordings`-Parameter unterstützt wird. Bewahren Sie zuerst den Clean-Aufruf auf, und rufen Sie dann weitere Informationen mit dem entsprechenden Endpunkt ab.

**Schritt 1: Kanäle ohne Include.** lesen

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Dieses verkürzte Beispiel zeigt die Zuordnung zwischen einem Kanal und einer automatisch bereitgestellten Aufzeichnung:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**Schritt 2: Ressourcen und Zuordnungsfelder abgleichen.**

Suchen Sie den Kanal in `data[]` anhand von `(type,id)`: `(channel,410)` Suchen Sie Aufzeichnungsobjekte in `included[]` anhand ihrer eigenen `(type,id)`. Vergleichen Sie die numerische `attributes.channelId` der Aufzeichnung mit der Kanal-ID, die als derselbe Identifizierung-Text ausgedrückt wird. Nicht nach Arrayposition, nur nach `boardId` oder nach `id` ohne `type` abgleichen.

`boardId`, `postId`, `sourceKey` und `channelId` sind Attribute, keine Beziehungsverknüpfung. Ein abwesendes `relationships`-Objekt stellt nicht fest, dass der entsprechende Kanal, das entsprechende Board oder der Beitrag nicht vorhanden ist.

**Schritt 3: Abrufen einer dedizierten Aufzeichnungsseite.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Lesen Sie die Aufzeichnungen `data[].attributes.boardId`, `postId` und `sourceKey`. `offset`, wenn Sie weitere Videos benötigen. Die automatischen Aufzeichnungen aus der Kanalliste sind kein vollständiger Aufzeichnungsexport.

**Schritt 4: Abrufen von Statistiken und Diskussionen für diesen Beitrag.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Statistiken sind in `meta` vorhanden. Kommentare befinden sich in `data[]`, jeweils mit `type=channelComment`. Wenn die POST-ID gelöst werden muss, senden Sie stattdessen den Quellschlüssel der Aufzeichnung:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Verwenden Sie `meta.postId` nur, wenn es zurückgegeben wird. Eine Nullanzahl ohne Post-ID ist kein Beweis dafür, dass ein echter Post keine Aktivität hat.

**Schritt 5: Rufen Sie ein Benutzerprofil nur dann ab, wenn es erforderlich und zulässig ist.**

Kommentare liefern bereits `attributes.userName`, `initials` und `userId`. Wenn eine autorisierte Profilsuche erforderlich ist, verwenden Sie die zurückgegebene Benutzer-ID mit GET /users/{id}; GET /user für den Aufrufer verwenden. Das Hinzufügen von `include=user` zu einem Kanalaufruf führt diese Suche nicht aus.

Alle Aufzeichnungsaktivitäten behalten den Ressourcentyp &quot;`channelRecording`&quot;. `activityType` ist kein polymorpher Ressourcentyp oder ein Ersatz für `type` beim Ressourcenabgleich.

## Ressourcenfeld und Beziehungsreferenz

### Kanalattribute

Der Stamm &quot;`id`&quot; ist eine Zeichenfolge und &quot;`type`&quot; ist &quot;`channel`&quot;. Die folgenden Namen gehören unter &quot;`attributes`&quot;.

| Feld | JSON-Wert | Bedeutung und Handhabung |
| --- | --- | --- |
| name | Zeichenfolge | Kanalanzeigename |
| Beschreibung | Zeichenfolge | Kanalbeschreibung; kann leer sein |
| isSubscribed | Boolesche Wert | Gibt an, ob der aktuelle Aufrufer abonniert |
| enabled | Boolesche Wert | Kanalkonfigurationsstatus in Verbindung mit automatischer Synchronisierung keine eigene Sichtprüfung |
| state | Zeichenfolge | Aufgeführte Kanäle haben den Status AKTIV . |
| boardId | Ganzzahl | Board-ID für Videodiskussion als boardId und nicht als Kanal-ID verwenden |
| recordingCount | Ganzzahl | Zählung des abgerufenen Aufzeichnungssatzes; nicht als garantierte vollständige aktive Videosumme verwenden |
| newCount | Ganzzahl | Angegebene Anzahl neuer Aufzeichnungsaktivitäten; kann null sein |
| deletedCount | Ganzzahl | Anzahl der gelöschten Aufzeichnungsaktivitäten; kann null sein |
| summaryLabel | Zeichenfolge, sofern vorhanden | Nicht in diesen Antworten enthalten; sie nicht zur Anzeige benötigen |
| Farbe | Zeichenfolge | Kanaldesignfarbe, z. B. Hexadezimalfarbe |

### Aufzeichnen von Attributen

Root `id` ist eine undurchsichtige Aufzeichnungsressourcen-ID, z. B. `rec-410-a1111111-2222-4333-8444-555555555555`. `type` ist `channelRecording`.

| Feld | JSON-Wert | Bedeutung und Handhabung |
| --- | --- | --- |
| title | Zeichenfolge | Videotitel ein Fallback-Titel angegeben werden kann |
| Redner | Zeichenfolge | Text für Lautsprecheranzeige kann leer sein |
| Anhänger | Zeichenfolge | Text der Videokategorie; kann leer sein |
| durationSekunden | Ganzzahl | Dauer in Sekunden, wenn angegeben |
| url | Zeichenfolge | Wiedergabe-URL leer für eine gelöschte Aufzeichnung |
| Status | Zeichenfolge | Aufzeichnungsstatus; Der fehlende Status ist standardmäßig AKTIV. DELETED kennzeichnet das Löschen |
| isDeleted | Boolesche Wert | Ob die Aufzeichnung als gelöscht markiert wird |
| isNew | Boolesche Wert | Aktivitätsmarker spezielle Aufzeichnungsseiten verwenden false |
| activityType | Zeichenfolge | Aktivitätskategorie AKTIV, NEU oder GELÖSCHT; dedizierte Aufzeichnungsseiten verwenden ACTIVE |
| publishedDateMs | Ganzzahl | Epoche in Millisekunden kann auf createdDateMs zurückgreifen |
| createdDateMs | Ganzzahl | Zeitspanne in Millisekunden, wenn angegeben |
| channelId | Ganzzahl | ID des übergeordneten Kanals; mit der Zeichenfolgen-ID der Kanalressource verknüpfen |
| channelName | Zeichenfolge | Anzeigename des übergeordneten Kanals |
| boardId | Ganzzahl | Diskussions-Dashboard-ID |
| sourceKey | Zeichenfolge | Quellsuchschlüssel Verwendung mit postStats, wenn eine POST-ID gelöst werden muss |
| postId | Zeichenfolge | Beitrags-ID für Kommentare, Statistiken, Likes und Ansichten kann leer sein |
| recordingId | Zeichenfolge | Identifizierung der Quellaufzeichnung nicht austauschbar mit Root-ID oder postId |

Verwenden Sie eine 64-Bit-fähige numerische Verarbeitung für epochale Millisekunden und numerische Kanal-/Karten-IDs. Beschränken Sie sie nicht auf eine 32-Bit-Zeitstempeldarstellung. Null oder ungültige Zeitstempel können weggelassen werden. die Auslassung nicht als Unix-Epoche behandeln.

Der automatische Aufzeichnungssatz kann überlappende Aktivitätslisten enthalten. Ressourcen, die dieselben `(type,id)` freigeben, behalten ihr erstes Vorkommen bei, sodass `isNew` und `activityType` keine dauerhaften Markierungen für ungelesenen Status oder Änderungsfeed sind. Inspect `isDeleted` und `url`, bevor die Wiedergabe angeboten wird.

### Kommentarattribute

`type` ist `channelComment` und Stamm `id` ist die Kommentar-ID.

| Feld | JSON-Wert | Bedeutung und Handhabung |
| --- | --- | --- |
| Text | Zeichenfolge | Kommentartext; kann leer sein |
| userId | Zeichenfolge | Benutzer-ID des Kommentators, sofern angegeben |
| userName | Zeichenfolge | Anzeigename ein generischer Fallback kann bereitgestellt werden. |
| Initialen | Zeichenfolge | Initialen anzeigen; ein Fallback kann bereitgestellt werden |
| dateCreated | Zeichenfolge | Erstellungsdatum des Kommentars, sofern angegeben |

### Beziehungen und Metadaten

Diese drei Ressourcenmodelle haben keine Beziehungsfelder. Erstellen Sie keine `relationships.board`-, `relationships.post`- oder `relationships.user`-Pfade aus Attributnamen.

`meta.viewedPosts` enthält normale Objekte mit `postId` und `viewedAtMs`; Sie sind keine JSON:API-Ressourcen mit eigenen `type`/`id`. `meta.likedPostIds` ist eine Liste von Zeichenfolgen nach der ID. Behalten Sie diese Unterscheidung bei, wenn Sie sie mit Aufzeichnungsattributen abgleichen.

## Endpunkt 1

**GET /channels**

### Zweck

Lesen Sie Kanal-Metadaten und den Abonnementstatus des angemeldeten Teilnehmers. Die Antwort kann auch automatisch bereitgestellte Aufzeichnungsressourcen und Aktivitätszahlen enthalten.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:read | 15 Anfragen/Minute | Keine angeforderte Erweiterung; Aufzeichnungsressourcen werden automatisch bereitgestellt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| begrenzen | Abfrage | Nein | 100 | Ganze Nummer; korrigiert auf 1-500 |
| Offset | Abfrage | Nein | 0 | Ganze Nummer; negative Werte werden zu 0 |
| fields[channel] | Abfrage | Nein | Alle angegebenen Attribute | Durch Kommas getrennte Kanalfeldnamen aus Abschnitt 6 |
| fields[channelRecording] | Abfrage | Nein | Alle angegebenen Attribute | Kommagetrennte Aufzeichnungsfeldnamen aus Abschnitt 6 |

### Anfrage und Antwort

Beginne mit einem klaren Anruf. Mit der zweiten Anforderung wird die erste Seite explizit ausgewählt.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Illustrative 200-Antwort für die explizite Paging-Anforderung:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Kanal-IDs von `data[].id` lesen. Lesen Sie `boardId` aus dem Kanal oder seinen Aufzeichnungsattributen. Das Aufzeichnen von `postId`-Werten, nicht ihrer Stamm-Aufzeichnungs-ID, sind Eingaben für Videoeinbindungsvorgänge.

### Seitenumbruch, Sortierung und zugehörige Informationen

Nur `offset` um `meta.limit` vorrücken; Es gibt keinen nächsten Link oder Cursor. Beispiel: Nach Offset 0 mit Limit 20 wird Offset 20 angefordert. `meta.count` beschreibt die ausgewählte Kanal-ID-Seite und `meta.total` die aktive Kanal-ID-Liste.

Es gibt keinen unterstützten Sortier- oder Filterparameter. Verwenden Sie `isSubscribed`, um eine abonnierte Ansicht aus den zurückgegebenen Kanälen zu erstellen. Die angeforderte Erweiterung zum Einschließen wird für Teilnehmer nicht unterstützt; Der Administratorkontext kann den Vorgang nicht aufrufen. Weitere Informationen zum automatischen Abgleich von eingeschlossenen Ressourcen finden Sie in [der exemplarischen Vorgehensweise für saubere Aufrufe &#x200B;](#read-related-information-without-include).

### Fehler und Vorbehalte

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige numerische oder Paging-Eingabe | 400 | [Paging und numerische Eingabe](#paging-and-numeric-input) |
| Ungültige Feldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Kanalinformationen können nicht abgerufen werden. | 503; Dienst nicht verfügbar | [Dienst nicht verfügbar](#service-unavailable) |

Eine leere Kanalseite hat `data: []`. Ein aktiver Kanal kann mit `enabled: false` zurückgegeben werden. Dieses Feld ist kein eigenständiger Sichtbarkeitstest.

Der automatische Aufzeichnungssatz wird als Startseite mit 100 normalen Aufzeichnungen pro Kanal und mitgelieferten Aktivitätslisten angefordert. Die Aufzeichnungs-/Aktivitätsinformationen können unvollständig sein, während die Kanalanforderung erfolgreich ist. Verwenden Sie den dedizierten Aufzeichnungsendpunkt für aufeinander folgende Videoseiten, und interpretieren Sie `recordingCount` nicht als garantierte vollständige aktive Videosumme.

## Endpunkt 2

**GET /channels/liked**

### Zweck

Abrufen von Beitrag-IDs, die vom angemeldeten Teilnehmer unterstützt werden Verwenden Sie diese IDs mit den verfügbaren Aufzeichnungsmetadaten, um eine verknüpfte Ansicht zu erstellen.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:read | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| begrenzen | Abfrage | Nein | 200 | Ganze Nummer; korrigiert auf 1-500 |
| Offset | Abfrage | Nein | 0 | Ganze Nummer; negative Werte werden zu 0 |

### Anfrage und Antwort

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

Illustrative 200-Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

Lesen Sie `meta.likedPostIds`, nicht `data[].id`. Vergleichen Sie diese Zeichenfolgen mit `attributes.postId` in Aufzeichnungsressourcen, die aus GET /channels/{id}/recordings abgerufen oder automatisch mit GET /channels bereitgestellt wurden.

### Seitenumbruch, Sortierung und zugehörige Informationen

Verschieben Sie den einfachen Versatz um das angewendete Anforderungslimit. Diese Antwort enthält weder `meta.limit` noch einen nächsten Link. `meta.total` beschreibt die vollständige ID-Liste der verknüpften Beiträge, bevor diese Seite ausgewählt wird.

Es werden keine Sortierungs-, ID-Filter- oder Einschlusserweiterungen unterstützt. Die Antwort enthält keine Videotitel, URLs oder eine JSON:API-POST-Beziehung. Rufen Sie verfügbare Aufzeichnungen separat ab und vergleichen Sie die zugehörigen POST-IDs.

### Fehler und Vorbehalte

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige numerische oder Paging-Eingabe | 400 | [Paging und numerische Eingabe](#paging-and-numeric-input) |
| Ungültige Feldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Anforderung kann nicht abgeschlossen werden | 400; Allgemeiner Fehler. Überprüfe deine Eingaben. | [Allgemeine Anforderungsfehler](#generic-request-errors) |

Die ID-Liste &quot;Gefällt mir&quot; ist nicht auf Beiträge zur Kanalaufzeichnung beschränkt. Es handelt sich nicht um eine Löschungs- oder Sichtbarkeitsüberprüfung, und eine aufgeführte ID autorisiert keinen Zugriff auf ihren Beitrag. Nur übereinstimmende Aufzeichnungen anzeigen, die im Kanal-Workflow des Teilnehmers verfügbar sind. Eine leere Liste wird durch `meta.likedPostIds: []` und `meta.total: 0` dargestellt, während `data` NULL bleibt.

## Endpunkt 3

**GET /channels/displayed**

### Zweck

Abrufen von Zeitstempeln für die Aufzeichnung und Anzeige von Beiträgen, die dem angemeldeten Teilnehmer zugeordnet sind. Ordnen Sie jeden Beitrag-IDs den verfügbaren Aufzeichnungsmetadaten zu, um die vorherige Videointeraktion zu präsentieren.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:read | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| begrenzen | Abfrage | Nein | 200 | Ganze Nummer; korrigiert auf 1-500 |
| Offset | Abfrage | Nein | 0 | Ganze Nummer; negative Werte werden zu 0 |

### Anfrage und Antwort

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

Illustrative 200-Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts` enthält normale Objekte, keine JSON:API-Ressourcen. Lesen Sie alle `postId` und `viewedAtMs`; Der Zeitstempel lautet Epoche Millisekunden. Rufen Sie die Metadaten des entsprechenden Videos von GET /channels/{id}/recordings ab, und vergleichen Sie `attributes.postId`.

### Seitenumbruch, Sortierung und zugehörige Informationen

Verschieben Sie den einfachen Versatz um das angewendete Anforderungslimit. Es gibt keine nächste Sortierreihenfolge für einen Hyperlink, einen Cursor oder einen Anrufer. Die Erweiterung &quot;Kein Einschließen&quot; wird im Teilnehmerkontext unterstützt. Der Administratorkontext kann den Vorgang nicht aufrufen. In der Ansichtsliste werden der Beitrag, der Kanal oder das Teilnehmerprofil nicht erweitert.

### Fehler und Vorbehalte

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige numerische oder Paging-Eingabe | 400 | [Paging und numerische Eingabe](#paging-and-numeric-input) |
| Ungültige Feldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Ansichtsinformationen können nicht abgerufen werden. | 400; Allgemeiner Fehler. Überprüfe deine Eingaben. | [Allgemeine Anforderungsfehler](#generic-request-errors) |

Ein angezeigter Zeitstempel nach der Veröffentlichung ist keine Überwachungsdauer, kein Abschlussprozentsatz oder keine Note. Trennen Sie sie von der formellen Fortschrittsberichterstattung. Lesen Sie diese Liste nach POST /channels/{id}/view, um die Ansichtsinformationen des Zielpostens zu bestätigen. sich nicht allein auf den Status der POST verlassen.

## Endpunkt 4

**GET /channels/{id}/comments**

### Zweck

Rufen Sie die ersten 20 Kommentare für einen Aufzeichnungsposten ab, wobei die Kommentatoranzeigeinformationen angezeigt werden, sofern verfügbar.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:read | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID aus GET /channels data[].id. Es wird nicht zur Auswahl des Videos verwendet: `boardId` und `postId` tun dies, und die API überprüft nicht, ob sie zu diesem Kanal gehören. |
| boardId | Abfrage | Nein; Zum Zielposten senden | Leere Zeichenfolge | Passende Aufzeichnungsattribute.boardId |
| postId | Abfrage | Nein; Zum Zielposten senden | Leere Zeichenfolge | Passende Aufzeichnungsattribute.postId; data.id wird nicht aufgezeichnet. |
| fields[channelComment] | Abfrage | Nein | Alle angegebenen Attribute | Kommentarfeldnamen aus Abschnitt 6 |

Rufen Sie das Board/Post-Paar von GET /channels/{id}/recordings für den ausgewählten Kanal ab. Obwohl die Abfrageparameter über leere Standardwerte verfügen, geben diese Standardwerte nicht an, welche Videodiskussion angezeigt werden soll.

### Anfrage und Antwort

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Illustrative 200-Antwort:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

Lesen Sie `data[].attributes.text` für die Anzeige und `data[].id`, um den Kommentar zu identifizieren. Der Kommentator &quot;`userId`&quot; kann mit einer autorisierten GET /users/{id}-Suche verwendet werden, wenn weitere Profilinformationen erforderlich sind. die angegebenen Anzeigefelder bevorzugen, wenn sie ausreichend sind.

### Seitenumbruch, Sortierung und zugehörige Informationen

Dieser Vorgang ruft eine feste erste Seite mit 20 Kommentaren bei Offset 0 ab. Es gibt keine gelegt Limits-, Offset-, Sortier-, Next-Link- oder Cursor-Unterstützung. Durch das Hinzufügen von einfachem Limit/Offset werden spätere Kommentarseiten nicht abgerufen.

Es gibt keine Kommentarbeziehungen oder unterstützte Include-Pfade. Eine Benutzer-ID innerhalb von Attributen ist nicht `relationships.user.data`, und das Hinzufügen von include=user ruft kein Benutzerprofil ab.

### Fehler und Vorbehalte

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Feldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Anforderung kann nicht abgeschlossen werden | 400; Allgemeiner Fehler. Überprüfe deine Eingaben. | [Allgemeine Anforderungsfehler](#generic-request-errors) |

Anzeigenamen und Initialen können generische Fallbacks verwenden. Ein leeres Kommentararray kann auch auftreten, wenn Kommentarinformationen nicht interpretiert werden können. Überprüfen Sie die Diskussion desselben Videos in der Teilnehmeroberfläche, bevor Sie feststellen, dass es keine Kommentare enthält.

Die Kanalpfad-ID ist kein Ersatz für das Board/Post-Paar des Videos. Behalten Sie alle Identifizierungen bei, die mit derselben zurückgegebenen Aufzeichnung verknüpft sind, und behandeln Sie eine Pfad-ID nicht als Berechtigung für den Zugriff auf einen beliebigen Beitrag.

## Endpunkt 5

**POST /channels/{id}/comments**

### Zweck

Fügen Sie einen Kommentar zu einem Aufzeichnungsposten als angemeldeten Teilnehmer hinzu. Dies ist die einzige JSON-Körperoperation der Familie.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:write | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

Für Anforderungen zur Bestätigung der Rücklesebestätigung ist auch Teilnehmer :read erforderlich. Eine erfolgreiche Erstellung gibt **201 Erstellt** zurück, ohne dass eine neu erstellte Kommentarressource in der Antwort vorhanden ist.

### Vor dem Senden

1. **Integrationsadministrator:** bestätigt, dass die Anwendung über Teilnehmer verfügt:write, plus Teilnehmer:read für die Ermittlungs- und Bestätigungsaufrufe.
2. **Administrator:** stellt sicher, dass der beabsichtigte Kanal sichtbar ist, die Quelle den **Test jetzt bestehen** und das Video für den Testteilnehmer verfügbar ist.
3. **Teilnehmer:** öffnen das gewünschte Video und den Abschnitt **Diskussion starten**, um den entsprechenden Diskussionskontext zu bestätigen.
4. Rufen Sie die Kanal-ID aus GET /channels und das entsprechende Board/Post-Paar aus GET /channels/{id}/recordings ab.
5. Ersetzen Sie den Beispielkanal 410, Board 720, Post 93001 und den Beispieltext. Die Beispiel-Identifizierungen identifizieren keine Datensätze in Ihrem Konto.

### Parameter und Körper

| Parameter oder Feld | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID von GET /channels. Es wird nicht verwendet, um den Beitrag auszuwählen: `boardId` und `postId` tun dies, und die API überprüft nicht, ob sie zu diesem Kanal gehören. |
| boardId | Abfrage | Nein; Zum Zielposten senden | Leere Zeichenfolge | Passende Aufzeichnungsattribute.boardId |
| postId | Abfrage | Nein; Zum Zielposten senden | Leere Zeichenfolge | Passende Aufzeichnungsattribute.postId |
| Text | JSON-Gehäuse, oberste Ebene | Ja für einen gültigen Kommentar | Ohne | Nicht leere Kommentarzeichenfolge; umgebender Leerraum wird zugeschnitten |

Fügen Sie keinen Text unter &quot;`data.attributes`&quot; ein. Andere Textfelder werden ignoriert und wählen keinen anderen Teilnehmer oder Beitrag aus. Senden einer JSON-Zeichenfolge, nicht NULL, einer Zahl, einem Boolesche Wert, einem Array oder einem Objekt: -Werte können für ihren JSON-Typ in Text konvertiert anstatt abgelehnt werden.

### Methode und Pfad

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### Einfügefähiges JSON-Gehäuse

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

Dieses flache JSON-Objekt ist die vollständige Stelle für öffentliche Anfragen. Es ist kein Typ-, ID- oder Beziehungs-Wrapper erforderlich.

### Antwort und Bestätigung

Illustrative **201 Erstellt** Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. Fordern Sie GET /channels/410/comments mit derselben boardId und postId an, und verwenden Sie dabei denselben Teilnehmer.
2. Suchen Sie nach dem neuen Text und seinen Kommentatorinformationen. Kommentar-IDs stammen von `data[].id` beim Lesen, nicht von der Antwort der POST.
3. Wenn sich der Kommentar nicht in den ersten 20 Einträgen befindet, überprüfen Sie den Abschnitt **Diskussion starten** des Videos in der Teilnehmeroberfläche. Senden Sie kein Duplikat, nur weil die feste erste API-Seite es nicht angezeigt hat.
4. Überprüfen Sie nach einem Zeitüberschreitungs- oder Antwortfehler diese Diskussion, bevor Sie es erneut versuchen.

### Seitenumbruch, Sortierung, Fehler und Einschränkungen

Bei der Erstellung gibt es keine Seitenumbrüche, keine Sortierung und keine Erweiterung. Der Vorgang ist im Administratorkontext nicht verfügbar.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Fehlender oder nur Leerraum enthaltener Text | 400; Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen source.info: Kommentartext ist erforderlich. | [Kommentartext](#comment-text) |
| Fehlgeformter JSON-Körper | 400; Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | [JSON-Textkörper](#json-body) |
| Falscher Inhaltstyp | 400; Nicht unterstützte Medientypen | [Medientypen](#media-types) |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Antwortfeldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Kommentaranforderung kann nicht abgeschlossen werden | 400; Allgemeiner Fehler. Überprüfe deine Eingaben. | [Allgemeine Anforderungsfehler](#generic-request-errors) |

Ein fehlender Haupttext oder ein Haupttext ohne Text der obersten Ebene kann keinen gültigen Kommentar erstellen. Optionale Antwortfeldfehler können auftreten, nachdem ein Kommentar gesendet wurde. Führen Sie daher immer eine Ergebnisüberprüfung durch, bevor Sie einen weiteren Versuch durchführen.

## Endpunkt 6

**GET /channels/{id}/postStats**

### Zweck

Rufen Sie die &quot;Gefällt mir&quot;-, &quot;Ansehen&quot;- und &quot;Kommentar&quot;-Zählung eines Aufnahmebeitrags ab, und prüfen Sie, ob der aktuelle Teilnehmer ihn gemocht hat. Sie können auch einen Quellschlüssel verwenden, um eine fehlende POST-ID zu erhalten.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:read | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID von GET /channels. Es wird nicht verwendet, um den Beitrag auszuwählen: `boardId` und `postId` (oder `sourceKey`) tun dies, und die API überprüft nicht, ob sie zu diesem Kanal gehören. |
| boardId | Abfrage | Nein; Senden für eine sinnvolle Suche | Leere Zeichenfolge | Passende Aufzeichnungsattribute.boardId |
| postId | Abfrage | Nein | Leere Zeichenfolge | Passende Aufzeichnungsattribute.postId; hat Vorrang vor sourceKey |
| sourceKey | Abfrage | Nein | Leere Zeichenfolge | Passende Aufzeichnungsattribute.sourceKey; Wird mit boardId verwendet, wenn postId fehlt oder leer ist |

Senden Sie boardId entweder mit der POST-ID oder dem Quellschlüssel aus der ausgewählten Aufzeichnung. Wenn postId angegeben wird, ersetzt sourceKey diese nicht.

### Anfragen und Antworten

Verwenden Sie die POST-ID, wenn sie verfügbar ist:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

Verwenden Sie den Quellschlüssel, wenn eine POST-ID aufgelöst werden muss:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Illustrative 200-Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

Statistiken aus `meta` lesen, nicht aus Ressourcenattributen. Die Quellschlüsselsuchantwort kann `meta.postId` enthalten. Verwenden Sie diese zurückgegebene ID mit dem Board für Kommentare und Reaktionen.

### Fehlende Nachschlageinformationen

Wenn keine POST-ID verfügbar ist oder die Quellschlüsselsuche eine nicht auflöst, kann die Antwort 200 mit null Zählern sein und ist &quot;Liked=false&quot;, ohne `meta.postId`. Dieses abgekürzte Ergebnis zeigt diesen Fall:

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

Schließen Sie nicht von diesem Ergebnis ab, dass ein echter, zugänglicher Beitrag keine Aktivität hat. Rufen Sie die Identifizierungen der Aufzeichnung erneut ab und bestätigen Sie das gewünschte Video auf der Teilnehmeroberfläche, bevor Sie einen Schreibvorgang senden.

### Seitenumbruch, Sortierung, zugehörige Informationen und Fehler

Statistiken sind ein einzelnes Metadatenergebnis ohne Seitenumbruch, Sortierung oder Erweiterung. Es ist keine verwandte POST-Ressource enthalten, und es ist kein Pfad für polymorphe Beziehungen vorhanden.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Feldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Statistiken können nicht abgerufen werden. | 503; Dienst nicht verfügbar | [Dienst nicht verfügbar](#service-unavailable) |

Eine Kanalpfad-ID führt die Nachschlagefunktion nicht selbst aus. Behalten Sie das entsprechende Board/Post-Paar bei, und verwenden Sie `meta.isLiked` mit demselben Teilnehmer, wenn Sie eine Abstimmung bestätigen oder die Aufhebung bestätigen.

## Endpunkt 7

GET /channels/{id}/recordings

### Zweck

Rufen Sie eine Seite mit Aufzeichnungsmetadaten für den ausgewählten Kanal ab. Verwenden Sie diesen Endpunkt für aufeinander folgende Videoseiten, anstatt die automatischen Kanallistenaufzeichnungen als vollständigen Export zu behandeln.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:read | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Parameter

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID aus GET /channels data[].id |
| begrenzen | Abfrage | Nein | 20 | Ganze Nummer; korrigiert auf 1-500 |
| Offset | Abfrage | Nein | 0 | Ganze Nummer; negative Werte werden zu 0 |
| fields[channelRecording] | Abfrage | Nein | Alle angegebenen Attribute | Aufzeichnen von Feldnamen aus Abschnitt 6; Für die Interaktion erforderliche IDs aufbewahren |

### Anfrage und Antwort

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Illustrative 200-Antwort:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Verwenden Sie `attributes.postId` und `boardId` für die Diskussion und die Reaktionen des Videos. Verwenden Sie `sourceKey` mit postStats, wenn die POST-ID leer ist. Verwenden Sie nicht die Root-Aufzeichnungs-ID als POST-ID oder Kanal-ID.

### Seitenumbruch, Sortierung und zugehörige Informationen

Verschieben Sie den einfachen Offset um `meta.limit`. Es gibt keinen nächsten Link oder Cursor. Der gemeldete Wert &quot;`meta.total`&quot; kann auf die Größe der aktuellen Aufzeichnungsseite zurückfallen. Verwenden Sie diesen Fallback daher nicht als vollständige Videoanzahl.

Es gibt keine angeforderte Sortierung oder Einschlusserweiterung. Der Endpunkt behält die zurückgegebene Aufzeichnungsreihenfolge bei und stellt Aufzeichnungsressourcen in `data[]` bereit, nicht in erweiterten Board-, POST- oder Benutzerbeziehungen. Verwenden Sie die separaten Statistik-/Kommentar-Endpunkte mit den Identifizierungen der Aufzeichnung.

### Fehler und Vorbehalte

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige numerische oder Paging-Eingabe | 400 | [Paging und numerische Eingabe](#paging-and-numeric-input) |
| Ungültige Feldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Kanal- oder Aufzeichnungsinformationen können nicht abgerufen werden. | 503; Dienst nicht verfügbar | [Dienst nicht verfügbar](#service-unavailable) |

Eine leere Seite gibt `data: []` zurück. A 503 ist kein Beweis dafür, dass kein Kanal existiert; Rufen Sie die Kanal-ID erneut ab, und überprüfen Sie ihre Konfiguration, bevor Sie diese Schlussfolgerung ziehen.

Dedizierte Aufzeichnungsseiten verwenden `isNew=false` und `activityType=ACTIVE`. Inspect `status`, `isDeleted` und die Wiedergabe-URL separat. Gelöschte Aufzeichnungen haben eine leere URL. bieten keine Wiedergabe für sie an. Millisekunden-Zeitstempel erfordern eine 64-Bit-fähige numerische Verarbeitung.

## Endpunkt 8

**POST /channels/{id}/subscription**

### Zweck

Abonnieren Sie den angemeldeten Teilnehmer für einen Kanal. Dies ändert weder die Kanaldefinition noch das Abonnement eines anderen Teilnehmers.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:write | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Vor dem Senden

1. **Integrationsadministrator:** Teilnehmer bestätigen:write; Für Ermittlungs- und Rückleseanforderungen ist ebenfalls Teilnehmer erforderlich:read.
2. **Administrator:** bereitet einen sichtbaren Kanal vor und bestätigt die Verfügbarkeit der Quelle/des Videos in der Channels-Schnittstelle.
3. **Teilnehmer:** Wählen Sie den gewünschten Kanal aus GET /channels aus. Ersetzen Sie Beispiel 410 durch `data[].id`, und verwenden Sie für den Schreibvorgang und die Bestätigung denselben Teilnehmer.

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID aus GET /channels data[].id |

**Kein Text.** Es sind keine Abfrageparameter erforderlich.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Illustrative 200-Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

Der zurückgegebene Schlüssel ist `meta.channel_id` mit einem Unterstrich. Es identifiziert den Zielkanal, keine Abonnementressource oder eine neue Benutzer-ID.

### Ergebnis bestätigen

1. Lesen Sie GET /channels erneut mit demselben Teilnehmer, und rufen Sie bei Bedarf Paging auf, um das Ziel &quot;`data[].id`&quot; zu finden.
2. Bestätigen Sie `attributes.isSubscribed=true` auf diesem Kanal.
3. Überprüfen Sie in der Teilnehmeroberfläche **Abonnierte Kanäle** für den Kanal.
4. Führen Sie diesen Read-back nach einer Zeitüberschreitung oder einem Fehler vor einer anderen Abonnementanforderung durch.

### Seitenumbruch, Sortierung, zugehörige Informationen und Fehler

Der Schreibvorgang hat keinen Seitenumbruch, keine Sortierung oder keine Erweiterung. Die Antwort stellt `data:null` und Metadaten bereit, kein zugehöriges Abonnementobjekt. Der Administratorzugriff wird nicht unterstützt.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Tokenkontext oder verweigerter Zugriff | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Antwortfeldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Anforderung abgelehnt | 400; den zurückgegebenen Titel und die Informationen verwenden | [Allgemeine Anforderungsfehler](#generic-request-errors) |
| Fehler bei der Anforderungsverarbeitung | 500; Interner Fehler | [Allgemeine Anforderungsfehler](#generic-request-errors) |
| Dienst nicht verfügbar | 503; Dienst nicht verfügbar | [Dienst nicht verfügbar](#service-unavailable) |

Fügen Sie keine Zielbenutzer-ID oder JSON-Textkörper hinzu, um eine andere Person zu abonnieren. Eine Metadatenbestätigung ist nicht das aktuelle Feld für den Abonnementstatus. den Status über den gelesenen Kanal bestätigen.

## Endpunkt 9

**DELETE /channels/{id}/subscription**

### Zweck

Entfernen Sie das Abonnement des angemeldeten Teilnehmers für einen Kanal. Dies ist eine Aktion zum Abbestellen, nicht zum Löschen des Kanals.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:write | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Vor dem Senden

1. **Integrationsadministrator:** bestätigt Teilnehmer:write und Teilnehmer:read für den Rücklesearbeitsablauf.
2. **Teilnehmer:** Suchen Sie den gewünschten Kanal in GET /channels und überprüfen Sie `isSubscribed`. Ersetzen Sie Beispiel 410 durch die zurückgegebene Kanal-ID.
3. Verwenden Sie denselben Teilnehmer zum Abbestellen und zur Bestätigung. Die Steuerelemente für die Verwaltung der Kanäle des Administrators sind unabhängig von dieser Aktion für das persönliche Abonnement.

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID aus GET /channels data[].id |

**Kein Text.** Es sind keine Abfrageparameter erforderlich.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Illustrative **200**, nicht 204, Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### Ergebnis bestätigen

1. Lesen Sie GET /channels erneut durch, und suchen Sie den gleichen Kanal, gegebenenfalls durch Paging.
2. `attributes.isSubscribed=false` bestätigen.
3. Bestätigen Sie in der Teilnehmeroberfläche, dass der Kanal nicht mehr unter **Abonniert** angezeigt wird. Die Suche auf verfügbaren Kanälen ist unabhängig vom Abonnement.
4. Wenn die Anforderung abgelaufen ist oder einen Fehler zurückgegeben hat, überprüfen Sie den Status, bevor Sie ihn erneut senden.

### Seitenumbruch, Sortierung, zugehörige Informationen und Fehler

Es gibt keine Seitenumbrüche, Sortierungen oder Erweiterungen. Der Vorgang ist im Administratorkontext nicht verfügbar. Das Ergebnis sind Metadaten und keine Ressource für gelöschte Kanäle.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Tokenkontext oder verweigerter Zugriff | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Antwortfeldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Anforderung abgelehnt | 400; den zurückgegebenen Titel und die Informationen verwenden | [Allgemeine Anforderungsfehler](#generic-request-errors) |
| Fehler bei der Anforderungsverarbeitung | 500; Interner Fehler | [Allgemeine Anforderungsfehler](#generic-request-errors) |
| Dienst nicht verfügbar | 503; Dienst nicht verfügbar | [Dienst nicht verfügbar](#service-unavailable) |

Interpretieren Sie das Abbestellen nicht als Änderung der Kanalkonfiguration, oder gehen Sie davon aus, dass die Antwort ein aktualisiertes `isSubscribed`-Attribut enthält.

## Endpunkt 10

**POST /channels/{id}/upvote**

### Zweck

Fügen Sie dem ausgewählten Aufnahmebeitrag das Gefällt mir des angemeldeten Teilnehmers hinzu.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:write | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Vor dem Senden

1. **Integrationsadministrator:** Teilnehmer bestätigen:write; Für Discovery- und Bestätigungsaufrufe ist Teilnehmer erforderlich:read.
2. **Administrator:** bestätigt, dass der beabsichtigte Kanal sichtbar ist und seine Videoquelle verfügbar ist.
3. **Teilnehmer:** Wählen Sie ein Video aus, das im Erlebnis &quot;Kanäle&quot; geöffnet werden kann. Beziehen Sie die Kanal-ID von GET /channels und das Board/Post-Paar von GET /channels/{id}/recordings.
4. Ersetzen Sie Kanal 410, Mainboard 720 und veröffentlichen Sie 93001 mit den entsprechenden Werten aus Ihrem Testkonto. Verwenden Sie nicht die Aufzeichnungsressourcen-ID in postId.

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID von GET /channels. Es wird nicht verwendet, um den Beitrag auszuwählen: `boardId` und `postId` tun dies, und die API überprüft nicht, ob sie zu diesem Kanal gehören. |
| boardId | Abfrage | Ja | Ohne | Passende Aufzeichnungsattribute.boardId |
| postId | Abfrage | Ja | Ohne | Passende Aufzeichnungsattribute.postId; ggf. Behebung über postStats |

**Kein Text.** Senden Sie beide Abfrageparameter mit echten Identifizierungen.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Illustrative 200-Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Ergebnis bestätigen

1. Fordern Sie GET /channels/410/postStats mit boardId=720 und postId=93001 an, indem Sie Ihre Ersatzteilnehmer und die gleichen Identifizierungen verwenden.
2. `meta.isLiked=true` bestätigen. Die Antwort auf die POST selbst enthält diesen Zustand nicht.
3. Lesen Sie optional &quot;GET /channels/liked&quot; und rufen Sie ggf. Paging auf, und suchen Sie die POST-ID in &quot;`meta.likedPostIds`&quot;.
4. Überprüfen Sie in der Teilnehmeroberfläche das **Like**-Steuerelement des Videos oder den entsprechenden Eintrag unter **Gefällt mir**.
5. Bestätigen Sie nach einem Timeout oder Fehler den aktuellen Status, bevor Sie dasselbe wie erneut versuchen.

### Seitenumbruch, Sortierung, zugehörige Informationen und Fehler

Der Schreibvorgang hat keinen Seitenumbruch, keine Sortierung oder keine Erweiterung. Weder ein Beitrag noch eine Aufzeichnung wird in der Antwort erweitert. Der Administratorkontext wird nicht unterstützt.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Erforderlicher Abfrageparameter fehlt | 400; Fehlender Parameter; source.info nennt boardId oder postId | [Fehlende Abfrageparameter](#missing-query-parameters) |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Antwortfeldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Antrag auf Zustimmung kann nicht abgeschlossen werden | 400; Allgemeiner Fehler. Überprüfe deine Eingaben. | [Allgemeine Anforderungsfehler](#generic-request-errors) |

Der Zielpfosten wird vom Board/Post-Paar ausgewählt, nicht nur vom Kanalpfad. Eine aufgelistete Beitrags-ID ist keine Zugriffsberechtigung. Verwenden Sie keine globale Änderung der Anzahl der Gleich gesinnten allein, um den Status des Anrufers zu bestätigen. `isLiked` mit demselben Teilnehmer verwenden.

## Endpunkt 11

**DELETE /channels/{id}/upvote**

### Zweck

Entfernen Sie das &quot;Gefällt mir&quot; des angemeldeten Teilnehmers aus einem Aufzeichnungsposten. Der Beitrag, die Aufzeichnung oder der Kanal werden dadurch nicht gelöscht.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:write | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Vor dem Senden

1. **Integrationsadministrator:** bestätigt Teilnehmer:write und Teilnehmer:read für den Ermittlungs- und Bestätigungsarbeitsablauf.
2. **Teilnehmer:** identifiziert den ausgewählten Kanal und die Aufzeichnung. Rufen Sie die entsprechende Kanal-ID, BoardId und PostId aus den Kanal-/Aufzeichnungsleseprogrammen ab. Überprüfen Sie postStats, wenn der aktuelle ähnliche Status benötigt wird.
3. Ersetzen Sie den Beispielkanal 410, das Mainboard 720 und die 93001. Verwenden Sie den gleichen Teilnehmer zum Entfernen und zum Lesen.

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID von GET /channels. Es wird nicht verwendet, um den Beitrag auszuwählen: `boardId` und `postId` tun dies, und die API überprüft nicht, ob sie zu diesem Kanal gehören. |
| boardId | Abfrage | Ja | Ohne | Passende Aufzeichnungsattribute.boardId |
| postId | Abfrage | Ja | Ohne | Passende Aufzeichnungsattribute.postId |

**Kein Text.** Beide Abfrageparameter sind erforderlich.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Illustrative **200**, nicht 204, Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Ergebnis bestätigen

1. Lesen Sie postStats für dasselbe Board/Post-Paar und für denselben Teilnehmer. `meta.isLiked=false` bestätigen.
2. Wenn Sie die Liste &quot;Gefällt mir&quot; verwenden, rufen Sie die Seite &quot;GET /channels/liked&quot; auf und bestätigen Sie, dass der Zielbeitrag nicht mehr in `meta.likedPostIds` vorhanden ist.
3. Überprüfen Sie das Steuerelement **Like** des Videos in der Teilnehmeroberfläche. Schließen Sie den Erfolg nicht allein aus Änderungen an der globalen &quot;Like&quot;-Anzahl ab.
4. Überprüfen Sie nach einem Fehler oder Zeitlimit den Status, bevor Sie es erneut versuchen.

### Seitenumbruch, Sortierung, zugehörige Informationen und Fehler

Es gibt keine Seitenumbrüche, Sortierungen oder Erweiterungen. Die Antwort liefert keine gelöschte Ressource oder einen aktualisierten ähnlichen Status. Der Administratorzugriff wird nicht unterstützt.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Erforderlicher Abfrageparameter fehlt | 400; Fehlender Parameter; source.info nennt boardId oder postId | [Fehlende Abfrageparameter](#missing-query-parameters) |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Antwortfeldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| Das Entfernen der Abstimmung kann nicht abgeschlossen werden | 400; Allgemeiner Fehler. Überprüfe deine Eingaben. | [Allgemeine Anforderungsfehler](#generic-request-errors) |

Eine Kanalpfad-ID ersetzt nicht das entsprechende Board-/POST-Paar. Behalten Sie diese Identifizierungen aus der ausgewählten Aufzeichnung bei, und senden Sie keinen JSON-Körper, um einen anderen Zielteilnehmer auszuwählen.

## Endpunkt 12

**POST /channels/{id}/view**

### Zweck

Senden Sie eine Aufzeichnungspostenansicht für den angemeldeten Teilnehmer. Das Ereignis verwendet die aktuelle Teilnehmer- und Serverzeit. es akzeptiert keinen vom Client ausgewählten Zeitstempel oder Grad der Ansicht.

| Rolle | Verfügbarkeit | OAuth-Geltungsbereich | Unterstützte Rate | Support einbeziehen |
| --- | --- | --- | --- | --- |
| Teilnehmer | Unterstützt | Teilnehmer:write | 15 Anfragen/Minute | Nicht unterstützt |
| Administration | Nicht unterstützt | Nicht zutreffend | Nicht zutreffend | Vorgang nicht verfügbar |

### Vor dem Senden

1. **Integrationsadministrator:** bestätigt Teilnehmer:write und Teilnehmer:read für die Erkennung von Identifizierungen und das Lesen.
2. **Administrator:** bestätigt die Sichtbarkeit, die Quelle und das beabsichtigte Video des Kanals über die Kanaloberfläche und **Jetzt testen**.
3. **Teilnehmer:** rufen die Kanal-ID von GET /channels sowie die boardId und postId der ausgewählten Aufzeichnung von GET /channels/{id}/recordings ab. Ersetzen Sie die Beispiele 410, 720 und 93001.
4. Reichen Sie eine Ansicht für eine tatsächliche Video-View-Interaktion in Ihrem Arbeitsablauf für genehmigte Teilnehmer ein, und nicht für jede Anforderung einer Kanalliste. Wenn Sie einen Vorher/Nachher-Vergleich benötigen, lesen Sie zuerst den vorhandenen Eintrag Angezeigter Beitrag des Teilnehmers.

### Parameter und Anforderung

| Parameter | Standort | Erforderlich | Standard | Werte und Handhabung |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Ohne | Kanal-ID von GET /channels. Es wird nicht verwendet, um den Beitrag auszuwählen: `boardId` und `postId` tun dies, und die API überprüft nicht, ob sie zu diesem Kanal gehören. |
| boardId | Abfrage | Nein; erforderlich, um die Nachverfolgung anzufordern | Leere Zeichenfolge | Passende Aufzeichnungsattribute.boardId |
| postId | Abfrage | Nein; erforderlich, um die Nachverfolgung anzufordern | Leere Zeichenfolge | Passende Aufzeichnungsattribute.postId |

**Kein Text. Sowohl boardId als auch postId senden.** Eine Anforderung ohne einen der Werte kann 200 zurückgeben, ohne eine Ansicht aufzuzeichnen.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

Illustrative 200-Antwort:

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### Ergebnis bestätigen

1. Lesen Sie bei Bedarf die GET /channels/mit demselben Teilnehmer und blättern Sie die Ergebnisse durch.
2. Suchen Sie `meta.viewedPosts[].postId` für den Zielbeitrag und überprüfen Sie `viewedAtMs`. Wenn Sie einen vorherigen Eintrag aufgezeichnet haben, vergleichen Sie den zurückgegebenen Zeitstempel.
3. Wenn der Eintrag nicht vorhanden oder unverändert ist, überprüfen Sie sowohl die Identifizierungen der Abfrage als auch die beabsichtigte Videoanzeige auf der Teilnehmeroberfläche. Behandeln Sie die Antwort des POST 200 nicht als Bestätigung dafür, dass eine Ansicht gespeichert wurde.

Illustrativer Rückleseeintrag innerhalb einer angezeigten Antwort nach der Eingabe:

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### Seitenumbruch, Sortierung, zugehörige Informationen und Fehler

Der Schreibvorgang hat keinen Seitenumbruch, keine Sortierung oder keine Erweiterung. Die Antwort enthält keine View-Event-Ressource, keinen Zeitstempel oder keinen Persistenzindikator. Der Administratorkontext kann den Vorgang nicht aufrufen.

| Bedingung | HTTP/Nachricht | Wiederherstellung |
| --- | --- | --- |
| Falscher Token-Kontext | 401; Unberechtigter Zugriff | [Authentifizierung und Rolle](#authentication-and-role) |
| Ungültige Antwortfeldauswahl | 400; Falscher Feldschlüssel/Wert | [Feldauswahl](#field-selection) |
| 200 Antworten, aber kein bestätigter Ansichtseintrag | Ergebnisüberprüfung erforderlich, keine Erfolgsgarantie | [Nachverfolgungsergebnis anzeigen](#view-tracking-result) |

Verfolgungsfehler können unterdrückt werden, während die Anforderung immer noch 200 zurückgibt. Fehlende boardId-/postId-Werte sind kein zuverlässiges Fehlersignal, da sie die Verfolgung überspringen können. Benutzer-ID, nowMs, Überwachungsdauer, Abschlussstatus oder Bewertungsfelder nicht als Anforderungstext senden; Dieser Vorgang akzeptiert sie nicht.

Ein gespeicherter `viewedAtMs`-Wert ist ein Ansichtszeitstempel, kein Beweis für die vollständige Wiedergabe oder den formalen Abschluss.

## Fehlerbehebung

Lesen Sie den **HTTP-Status**, `title` und alle `source.info` zusammen. Fehlerkörper können `status`, `title`, `source` und andere optionale Details der obersten Ebene verwenden. Nicht jede Antwort muss `code` enthalten, oder es wird davon ausgegangen, dass jeder Fehler unter `meta.error` liegt.

Ein Token, das ungültig ist, abgelaufen ist oder den erforderlichen Bereich nicht besitzt, wird zuerst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor eine Text-, Parameter- oder Paging-Prüfung ausgeführt wird. Sobald das Token akzeptiert wurde, werden fehlerhafte Stellen, fehlende erforderliche Abfrageparameter und Paging-Fehler als Anforderungsfehler gemeldet. Der Kommentartext wird vor der Kommentarübermittlung überprüft, während die Auswahl des Antwortfelds nach einem Schreibvorgang fehlschlagen kann. Überprüfen Sie das Ergebnis eines Schreibvorgangs, bevor Sie es erneut versuchen, wenn der Abschluss nicht sicher ist.

### Authentifizierung und Rolle

**HTTP 401; title: Unberechtigter Zugriff.**

1. **Entwickler:** Überprüfen Sie den regionalen Host und den Autorisierungs-Header. Verwenden Sie ein Zugriffstoken für das beabsichtigte Konto und den angemeldeten Teilnehmer, kein Admin-Kontext-Token.
2. **Integrationsadministrator:** öffnet **Anwendungen**, überprüft die ausgewählten Anwendungsbereiche und bestätigt Teilnehmer:read oder Teilnehmer:write für den beabsichtigten Vorgang. Für einen Schreib- und Bestätigungsarbeitsablauf sind beide entsprechenden Zuwendungen erforderlich.
3. **Entwickler:** rufen das richtige Teilnehmer-Kontext-Token über den normalen OAuth-Workflow ab oder autorisieren es, und wiederholen Sie dann die entsprechende Anforderung. Wenn Sie die Rollenauswahl in der API-Referenz ändern, werden die Berechtigungen eines Tokens nicht geändert.
4. **Administrator, wenn der Inhaltszugriff ebenfalls überprüft werden muss:** Überprüfen Sie **Kanaleinstellungen**, die Einstellung **Für Teilnehmer sichtbar** des Kanals und das Zielvideo mit dem gewünschten Teilnehmer.

Die Inhaltsprüfungen des Administrators reparieren kein fehlerhaftes, abgelaufenes oder falsch verknüpftes Token. Ein Autor kann OAuth-Grants nicht überschreiben und auch keinen Administratorzugriff gewähren, der für diese Endpunkte unterstützt wird.

### Kommentartext

**HTTP 400; title: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen source.info: Der Kommentartext ist erforderlich.**

Abgekürzter Fehlertext:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **Entwickler:** verwenden den Inhaltstyp: application/json und ein JSON-Objekt mit Text der obersten Ebene.
2. **Entwickler:** geben eine nicht leere JSON-Zeichenfolge an. Entfernen Sie den Wrapper &quot;data/type/attributes&quot;, wenn er den Textwert ausblendet.
3. **Entwickler:** überprüft, ob der Text nicht nur ein Leerzeichen ist. Verwenden Sie keinen Null- oder einen anderen JSON-Typ als Ersatz für Kommentartext.
4. **Entwickler:** senden die korrigierte Anforderung erneut an das beabsichtigte Board-/POST-Paar für das Testkonto und bestätigen Sie sie dann im gelesenen Kommentar oder in der Teilnehmerdiskussion.

Keine Benutzeroberflächeneinstellung für Administratoren, Autoren oder Integrationsadministratoren behebt fehlende oder leere Anforderungstexte. Der Abschnitt **Diskussion starten** des Teilnehmers kann das Zielvideo bestätigen, aber er korrigiert den API-Text nicht.

### JSON-Körper

**HTTP 400; title: Ungültiges Format für Attribute/Textkörper angegeben. Überprüfen Sie die Nutzlast Ihrer Eingabe.**

1. **Entwickler:** bestätigt, dass der Textkörper eine gültige JSON-Datei ist, mit zitierten Eigenschaftennamen und Zeichenfolgenwerten, ohne nachfolgende Kommas und ohne Kommentare in der Programmiersprache.
2. **Entwickler:** verwenden das einfügefertige flache Objekt unter [Kommentarerstellung](#endpoint-5), kein JSON-Array oder JSON:API-Umschlag.
3. **Entwickler:** legt Inhaltstyp fest: application/json. Die Identifizierungen für Pfade und Abfragen sollten außerhalb des Textkörpers liegen.
4. **Entwickler:** korrigiert die Nutzlast und testet erneut. Wenn es bei einem separaten früheren Versuch zu einer Zeitüberschreitung gekommen ist, überprüfen Sie zunächst die Diskussion, um eine doppelte Kommentarfunktion zu vermeiden.

Keine Änderung der Administrator- oder Autoren-Benutzeroberfläche repariert ungültiges JSON. Anwendungsbereiche korrigieren die Body-Syntax nicht. der Entwickler ist Eigentümer dieser Korrektur.

### Medientypen

**HTTP 400; title: Nicht unterstützte Medientypen.**

1. **Entwickler:** fordern den dokumentierten Antworttyp mit &quot;Akzeptieren&quot; an: application/vnd.api+json;charset=UTF-8.
2. **Entwickler:** für POST /channels/{id}/comments, send Content-Type: application/json.
3. **Entwickler:** bewahren die fünf Onbody-Interaktionsvorgänge von einem erfundenen JSON-Anfragekörper frei.
4. **Entwickler:** wiederholt die richtig formatierte Anforderung in einem Testkonto. gegebenenfalls die Rücklesekontrolle des Schreibvorgangs durchführen.

Keine Administrator-, Autoren- oder Integrationsadministrator-Kontoeinstellung ändert den erforderlichen Medientyp. Korrigieren Sie die Anforderungsheader, anstatt die Inhaltsberechtigungen zu ändern.

### Paging und numerische Eingabe

**HTTP 400; Bei einem Fehler beim numerischen Format kann der generische Fehler verwendet werden. Überprüfe deine Eingaben. Eine falsche Seite [limit] kann das Seitenlimit überschreiten.**

1. **Entwickler:** verwenden für die vier ausgelagerten Vorgänge ein einfaches Limit und einen Offset. Entfernen Sie Seite[Limit], Seite[Offset] und Seite[Cursor]. Diese Seiten werden nicht ausgewählt.
2. **Entwickler:** sendet ganze Zahlen, wobei das Limit 1-500 und ein praktischer nicht-negativer Offset verwendet werden. Ganzzahl ohne Ganzzahl oder außerhalb des Bereichs ist kein gültiger Anforderungswert.
3. **Entwickler:** überprüfen, wo meta.limit und meta.offset angegeben wurden, oder verfolgen das angewendete Anforderungslimit für verknüpfte/angezeigte Listen. Ein einfacher negativer Versatz wird zu 0; es wird keine Seite vor der ersten Seite angefordert.
4. **Entwickler:** erweiterte Offsets in kleinen Seitenschritten und stoppen, wenn eine leere Seite zurückgegeben wird. Vermeiden Sie extreme Offsets, bei denen die arithmetische Überlaufabweichung auftreten kann.

Es gibt kein UI-Steuerelement für Administratoren oder Autoren, mit dem die Namen von Anforderungsparametern korrigiert oder die Begrenzung für das Kanal-Paging heraufgesetzt werden kann. Insbesondere bedeutet ein Fehler beim Überschreiten des Seitenlimits von Seite[limit]=20 nicht, dass das korrekte Nur-Limit auf 10 begrenzt ist.

### Feldauswahl

**HTTP 400; title: Falscher Feldschlüssel oder falscher Feldwert.**

1. **Entwickler:** verwenden das richtige Selektormodell, z. B. &quot;fields[channel]&quot;, &quot;fields[channelRecording]&quot; oder &quot;fields[channelComment]&quot;.
2. **Entwickler:** Wählen Sie aus Abschnitt 6 exakte Feldnamen aus. Wandeln Sie Attribut-IDs nicht in Beziehungspfade um, und erwarten Sie nicht, dass Felder Metadatenlisten filtern.
3. **Entwickler:** testet den Selektor auf einer GET, bevor er an einen Write angehängt wird. Behalten Sie boardId, postId und sourceKey bei, wenn die nächste Aktion sie benötigt.
4. **Entwickler:** Wenn ein Schreibvorgang einen Feldauswahlfehler zurückgegeben hat, überprüfen Sie das resultierende Abonnement, z. B. den Kommentar oder die Ansicht, bevor Sie es erneut versuchen. Die Änderung ist möglicherweise bereits erfolgt.

Keine Administrator- oder Autoreneinstellung erstellt ein nicht dokumentiertes Antwortfeld. Der Entwickler besitzt die Selektor- und Antwortnavigation. zusätzliche OAuth-Zuwendungen korrigieren kein falsch geschriebenes Feld.

### Dienst nicht verfügbar

**HTTP 503; title: Dienst nicht verfügbar.**

1. **Entwickler:** bestätigt den regionalen Host und den beabsichtigten Endpunkt. Pause vor dem Wiederholen eines Lesevorgangs; interpretieren 503 nicht als Nachweis dafür, dass ein Objekt nicht existiert.
2. **Entwickler:** rufen die Kanal-ID über GET /channels und die zugehörigen Aufzeichnungs-Identifizierungen über GET /channels/{id}/recordings erneut ab, wenn diese Lesevorgänge verfügbar sind.
3. **Administrator:** überprüfen Sie **Kanaleinstellungen**, die Sichtbarkeit des Zielkanals, die Quell-URL und die Synchronisierungseinstellungen. Verwenden Sie **Jetzt testen**, und bestätigen Sie, dass das beabsichtigte Quellvideo noch verfügbar ist.
4. **Teilnehmer und Administrator:** Überprüfen Sie dasselbe Video in der Benutzeroberfläche der Teilnehmerkanäle. Stellen Sie die beabsichtigte Quellkonfiguration bei Bedarf wieder her. den Zugang nicht erweitern, nur um einen Fehler zu unterdrücken.
5. **Entwickler:** Wenn der Fehler weiterhin auftritt, wenden Sie sich an den Support mit den geschwärzten Anfragedetails, dem Antwortstatus/Titel und einer verfügbaren Identifizierung. Wenn ein Schreibvorgang fehlgeschlagen ist, überprüfen Sie das Ergebnis vor einem weiteren Versuch.

Ein Integrationsadministrator kann die Anwendungs-/Token-Einrichtung bei Bedarf bestätigen, ein ungültiges Token wird jedoch durch Quell-/Videoprüfungen nicht repariert. Autoren verwalten keine Kanalquellen und überschreiben keine Anwendungsberechtigungen.

### Allgemeine Anforderungsfehler

**Eine Anforderung kann HTTP 400 mit einem generischen Fehler zurückgeben. Überprüfe deine Eingaben. oder Es ist ein interner Fehler aufgetreten. Abonnementanforderungen können auch HTTP 500 mit einem internen Fehler zurückgeben. Verwenden Sie den tatsächlich zurückgegebenen HTTP-Status.**

1. **Entwickler:** überprüft die Methode, den regionalen Pfad, die unterstützten Parameternamen und das Anforderungsformat. Verwende einen einfachen Textkörper nur für Kommentare, keinen Textkörper für die anderen Interaktionsschreibungen.
2. **Entwickler:**: Abrufen eines neuen Kanals und Aufzeichnen von Identifizierungen. Vergewissern Sie sich, dass boardId und postId zu der für diesen Arbeitsablauf ausgewählten Aufzeichnung gehören. ersetzen keine generierte Aufzeichnungsressourcen-ID.
3. **Teilnehmer:** Öffnen Sie den gewünschten Kanal/das gewünschte Video und überprüfen Sie das entsprechende Abonnement, das Like-Steuerelement oder das Diskussionsergebnis, bevor Sie einen Schreibvorgang wiederholen.
4. **Administrator, wenn der Zielinhalt nicht verfügbar ist:** Überprüfen Sie **Kanäle**, Sichtbarkeit, Quelleinstellungen und **Jetzt testen**. Die Rolle eines Autors repariert die Kanalverfügbarkeit nicht und autorisiert den API-Vorgang nicht.
5. **Integrationsadministrator, wenn Tokenkontext oder Finanzhilfen überprüft werden müssen:** Überprüfen Sie **Anwendungen** und die effektive Teilnehmerautorisierung. Gehen Sie nicht davon aus, dass ein allgemeiner Fehler bedeutet, dass mehr Berechtigungen erforderlich sind.
6. **Entwickler:** Wenn die unterstützte Anforderung und das Ziel korrekt sind, der Fehler jedoch weiterhin besteht, geben Sie geschwärzte Details an den Support weiter. Vermeiden Sie wiederholte Schreibzugriffe, während das Ergebnis ungewiss ist.

Ein generischer Titel identifiziert keine bestimmte Ursache. Ein Antwortfeldfehler nach einem Schreibvorgang ist ein weiterer Grund, das Ergebnis zuerst zu überprüfen.

### Fehlende Abfrageparameter

**HTTP 400; title: Fehlender Parameter; source.info identifiziert boardId oder postId.**

Abgekürztes Beispiel für eine fehlende boardId:

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **Entwickler:** liest den gemeldeten Parameternamen und sendet dann sowohl boardId als auch postId für POST/DELETE /channels/{id}/upvote.
2. **Entwickler:** ruft boardId aus dem ausgewählten Kanal oder den Aufzeichnungsattributen ab und postId aus GET /channels/{id}/recordings. Wenn postId leer ist, verwenden Sie die entsprechende boardId/sourceKey mit postStats und verwenden Sie meta.postId nur, wenn sie zurückgegeben wird.
3. **Entwickler:** hat die Identifizierungen in die Abfrage eingegeben, nicht einen JSON-Textkörper, und behält die Kanalpfad-ID aus GET /channels bei.
4. **Entwickler:** testet die korrigierte Anforderung und bestätigt, dass &quot;isLiked&quot; über postStats mit demselben Teilnehmer vorhanden ist.

Keine Benutzeroberflächeneinstellung für Administrator, Autor oder Integrationsadministrator gibt einen fehlenden Abfrageparameter an. Wenn das Video selbst nicht verfügbar ist, kann der Administrator die Kanalquelle mit **Jetzt testen** überprüfen. Dies ist jedoch nicht erforderlich, um die Anforderung zu korrigieren.

### Leere oder unvollständige Lesevorgänge

**Für eine Antwort mit dem Wert 200 kann weiterhin eine Inhalts- oder Antwortnavigationsprüfung erforderlich sein.**

1. **Entwickler:** hat die richtige Umhüllung gelesen: Daten[] für Ressourcen, einschließlich [] für automatische Aufzeichnungsressourcen, und Meta für verknüpfte/angezeigte IDs und Statistiken. Interpretieren Sie :null nicht als Fehler aufgrund eines fehlenden Objekts.
2. **Entwickler:** verwenden einen sauberen Aufruf oder unterstützte einfache Paging-Werte. Bestätigen Sie die ausgewählte Kanal-ID und die entsprechenden Identifizierungen für das Aufzeichnungsboard/den Beitrag.
3. **Administrator:** überprüft die Kanalfunktion, **Für Teilnehmer sichtbar**, den Quellinhalt und **Jetzt testen**. Ein aktiver Kanal kann in der API ohne einen ausgefüllten Aufzeichnungssatz vorhanden sein.
4. **Teilnehmer:** überprüfen dasselbe Video und seine Diskussion. Ein festes Ergebnis der ersten 20 Kommentare ist kein vollständiger Diskussionsexport.
5. **Entwickler:** unterscheidet keine zurückgegebenen Informationen von keiner Aktivität. Statistiken ohne meta.postId können ungelöst sein, Aufzeichnungssummen können nur eine aktuelle Seite beschreiben und automatische Aktivitätsinformationen können unvollständig sein.

Bieten Sie keine Interaktionsschriften mit fertigen Identifizierungen an oder behandeln Sie fehlende Verknüpfungen als Beweis dafür, dass verwandte Objekte nicht existieren.

### Tracking-Ergebnis anzeigen

**POST /channels/{id}/view kann 200 ohne gespeicherte Sicht zurückgeben.**

1. **Entwickler:** senden sowohl nicht leere boardId als auch postId aus der ausgewählten Aufzeichnung. Eine Kanal-ID allein, ein fehlender Abfragewert oder ein erfundener Body fordern nicht die beabsichtigte Nachverfolgung an.
2. **Entwickler:** hat &quot;GET /channels/viewed&quot; mit demselben Teilnehmer gelesen. Durchsuchen Sie die Ergebnisse und suchen Sie die Ziel-postId und ihre displayedAtMs.
3. **Teilnehmer und Administrator:** bestätigen, dass das gewünschte Video in Kanälen geöffnet werden kann. Der Administrator überprüft die Sichtbarkeit/Quellkonfiguration und **Jetzt testen**, wenn Inhalt nicht verfügbar ist.
4. **Entwickler:** Wenn der Eintrag abwesend oder unverändert bleibt, untersuchen Sie ihn mit geschwärzten Anfragedetails, bevor Sie es erneut versuchen. Die Antwort auf die POST hat keinen Persistenzindikator und Verfolgungsfehler können unterdrückt werden.
5. **Entwickler:** gibt keine vom Client ausgewählte Person (Ms), Benutzer-ID, Abschlussergebnis oder Bewertung als Textkörper an. Die Anzeigeverfolgung verwendet die aktuelle Teilnehmer- und Serverzeit.

Ein bestätigter Ansichts-Zeitstempel ist kein Beweis für die vollständige Wiedergabe oder ein formelles Ergebnis des Abschlusses.

## Wichtige Hinweise zur Verwendung

- **Nur Teilnehmer:** Für alle 12 Vorgänge ist der Teilnehmerkontext erforderlich. Administratoren verwalten Kanäle über die Benutzeroberfläche, nicht diese Endpunkte.
- **Die Erstellung eines**-Kommentars für einen JSON-Textkörper verwendet ein einfaches Textobjekt und gibt 201 zurück. Bei den anderen fünf Interaktionsschreibvorgängen sind keine BODY-Werte vorhanden, und es werden 200 zurückgegeben, einschließlich der DELETE-Vorgänge.
- **Richtige ID-Familie:** Kanal-IDs, Aufzeichnungsressourcen-IDs, Quellaufzeichnungs-IDs, POST-IDs, Board-IDs, Kommentar-IDs und Benutzer-IDs sind nicht austauschbar. Verwenden Sie die Discovery Map in Abschnitt 5.
- **Keine angeforderte Aufnahme:** Automatische eingeschlossene Aufzeichnungen erstellen keinen Include-Pfad. Es gibt keine verschachtelten oder polymorphen Beziehungserweiterungen für diese Modelle.
- **Einfaches Paging:** Verwendet Limit/Offset. Es werden keine links.next oder der Cursor generiert, und keine Seitenposition ist ein dauerhafter Synchronisationscheckpunkt.
- **Unvollständiger automatischer Aufzeichnungssatz:** Verwenden Sie dedizierte Aufzeichnungsseiten, wenn mehr Videos benötigt werden. Zähler und Aktivitätsmarkierungen sind kein vollständiger Export oder kein ungelesener Feed.
- **Kommentarseite mit fester Position:** Nur die ersten 20 Kommentare werden über diesen Endpunkt abgerufen. Überprüfen Sie die Teilnehmerdiskussion auf einen geposteten Kommentar außerhalb dieser ersten Seite.
- **Anruferspezifische Likes und Ansichten:** Diese Vorgänge akzeptieren keine Zielbenutzer-ID. Die Liste der &quot;Gefällt mir&quot;-Beiträge ist breiter als Kanalaufzeichnungen und kein Zugriffstest.
- **Kein aktueller Status in Schreibbestätigungen:** Lesen Sie die relevante Ressource oder die Metadaten erneut. Abonnementantworten identifizieren meta.channel_id; Für Upvote-/Kommentar-/View-Antworten ist eine separate Bestätigung erforderlich.
- **Wiederholungsversuche mit dem ersten Ergebnis:** Antwortauswahlfehler können auf einen angewendeten Schreibvorgang folgen, und Anzeigefehler können durch eine Antwort mit 200 Antworten ausgeblendet werden. Überprüfen Sie den Status vor einem weiteren Versuch.
- **Zeitbehandlung mit 64 Bit:** Behandeln Sie Epochen-Millisekunden als Millisekunden, nicht als Sekunden oder 32-Bit-Ganzzahlen. Behandeln Sie ausgelassene Zeitstempelattribute, ohne sie durch Null zu ersetzen.

## Häufige Workflows erstellen

### Alle, abonnierte und gefallene Ansichten erstellen

1. Lesen Sie GET /channels mit einfachem Paging und behalten Sie die Daten[].id, name, boardId und isSubscribed für jeden Kanal bei.
2. Ordnen Sie automatisch bereitgestellte channelRecording-Objekte über attributes.channelId zu, wobei die Typ-/ID-Identität jeder Ressource erhalten bleibt. Abrufen dedizierter Aufzeichnungsseiten, wenn zusätzliche Videos benötigt werden
3. **Abonniert** aus Kanälen mit isSubscribed=true erstellen; es gibt keinen unterstützten Filter &quot;Nur abonniert&quot; für die Listenanforderung.
4. Lesen Sie &quot;GET /channels/liked&quot;, öffnen Sie die Metadatenliste, und vergleichen Sie &quot;likedPostIds&quot; mit den verfügbaren Aufzeichnungsattributen.postId-Werten.
5. Erstellen Sie **Gefällt mir** nur aus übereinstimmenden, verfügbaren Kanalaufzeichnungen. Die Liste &quot;Gefällt mir-ID&quot; allein stellt keine Video-Metadaten bereit oder belegt den aktuellen Zugriff.
6. Wenn eine vorherige Interaktion erforderlich ist, lesen Sie GET /channels/visited und ordnen Sie &quot;viewposts[].postId&quot; diesen Aufzeichnungsattributen zu.

Für diese aufruferspezifischen Ansichten ist kein Include-Pfad oder Benutzerzielparameter erforderlich.

### Videodetail- und Diskussionsansicht erstellen

1. Wählen Sie eine Kanal-ID aus GET /channels und ein Video aus GET /channels/{id}/recordings aus.
2. Behalten Sie die boardId, postId, sourceKey, die Wiedergabe-URL und den Löschstatus der Aufzeichnung bei. Wenn postId leer ist, lösen Sie es über postStats mit derselben boardId/sourceKey auf. aktivieren Sie keinen Schreibvorgang mit einer erratenen POST-ID.
3. Lesen Sie postStats für das Board/Post-Paar und zeigen Sie die angegebenen Zähler und den Status &quot;Gefällt mir&quot; von meta an.
4. Lies die Kommentare zu diesem Paar. Zeigt den angegebenen Text, den Benutzernamen, die Initialen und das Erstellungsdatum an. -Konto für Fallbacks mit generischen Namen und das first-20-Limit.
5. Verwenden Sie die zurückgegebene Wiedergabe-URL nur für eine verfügbare, nicht gelöschte Aufzeichnung mit einer nicht leeren URL, wobei die Zugriffskontrollen der Quelle berücksichtigt werden.
6. Senden Sie für eine tatsächliche Ansichtsprojektion die Anfrage für die Körperansicht ein und bestätigen Sie separat die &quot;viewatMs&quot; des Beitrags.
7. Senden Sie einen flachen JSON-Kommentar, wenn der Teilnehmer entscheidet, einen Beitrag zu veröffentlichen, und bestätigen Sie ihn dann im Kommentar gelesen oder Diskussion starten.

Beispiel liest sich mit fiktiven Identifizierungen:

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### Jede Änderung der Vereinbarung bestätigen

| Ändern | Rückleseanforderung | Bestätigungen | Überprüfung der Teilnehmer-Benutzeroberfläche |
| --- | --- | --- | --- |
| Abonnieren | GET /channels; Ziel-ID suchen | attributes.isSubscribed=true | Abonnierte Kanäle |
| Abonnement kündigen | GET /channels; Ziel-ID suchen | attributes.isSubscribed=false | Kanal aus abonniertem Kanal entfernt |
| Like | GET /channels/{id}/postStats mit entsprechender boardId/postId | meta.isLiked=true; optional likedPostIds-Prüfung | &quot;Video Like&quot;-Steuerelement oder Registerkarte &quot;Gefällt mir&quot; |
| Ähnliche entfernen | GET /channels/{id}/postStats mit entsprechender boardId/postId | meta.isLiked=false; optional likedPostIds-Prüfung | &quot;Video Like&quot;-Steuerelement |
| Kommentar hinzufügen | GET /channels/{id}/comments with matching boardId/postId | Neuer Kommentartext und neuer Kommentator; nur die ersten 20 Einträge | Video Diskussion starten |
| Nachverfolgungsansicht | GET /channels/displayed | Passende postId und viewatMs | Bestätigen Sie, dass das gewünschte Video geöffnet werden kann. Die API-Persistenz muss noch rückgelesen werden. |

Für alle Bestätigungsanforderungen ist Teilnehmer :read erforderlich, und derselbe Teilnehmer muss für den Schreibvorgang verwendet werden. Die Liste wird seitenweise angezeigt, wenn sich das Ziel nicht auf der ersten Seite befindet. Der Benutzeroberflächenzugriff für Administratoren oder Autoren ersetzt diesen Teilnehmerkontext nicht.

### Aufzeichnungsmetadaten aktualisieren

1. Lesen Sie die aktuelle Kanalliste und rufen Sie die zugehörigen Kanal-IDs ab.
2. Rufen Sie für jeden ausgewählten Kanal aufeinander folgende dedizierte Aufzeichnungsseiten mit einfachem Limit/Offset ab.
3. Aufzeichnungsressourcen-IDs werden beibehalten und die Ressourcen werden innerhalb der Ergebnisse nach Typ/ID zugeordnet. Generieren Sie keine IDs durch Teilen anderer Identifizierungen.
4. Konto zum Ändern von Seiten, ausgelassenen Feldern, gelöschten Aufzeichnungen und überlappenden Ressourcen für automatische Aktivitäten. Behandeln Sie recordingCount, isNew, activityType oder einen Offset nicht als Checkpoint für den Änderungsfeed.
5. Aktualisieren Sie das teilnehmerspezifische Abonnement, z. B., und zeigen Sie Metadaten getrennt von den freigegebenen Videoanzeigeinformationen an. Verändern Sie nicht den Interaktionsstatus eines anderen Teilnehmers durch Zwischenspeichern.

## Beheben von Problemen und Vorbereiten des Starts

### Konfiguration und Anforderungs-Checkliste

| Eigentümer | Überprüfen | Bereit, wenn |
| --- | --- | --- |
| Integrationsadministrator | Anmeldungen und Zuschüsse | Die erforderlichen Lese-/Schreibzugriffe für Teilnehmer werden ausgewählt. Admin-Token werden nicht für Channel-Vorgänge verwendet. |
| Entwickler | Regionale Anfragen | Autorisierung und Anforderungen verwenden den zugewiesenen Host des Kontos |
| Administrator | Kanal einrichten | Funktion aktiviert, beabsichtigte Sichtbarkeit eingestellt, Quelldurchläufe Jetzt testen und Videos sind verfügbar |
| Teilnehmer und Administrator | Teilnehmererlebnis | Der gewünschte Teilnehmer kann den Kanal finden und das Video öffnen. |
| Entwickler | Erkennung von Identifizierungen | Kanal-, Board-, POST-, Aufzeichnungs- und Benutzer-IDs stammen aus den dokumentierten Antwortspeicherorten |
| Entwickler | Ressourcennavigation | Daten, Attribute, eingeschlossen und Meta werden getrennt behandelt; Typ/ID-Übereinstimmung wird verwendet |
| Entwickler | Paginierung | Es werden einfache Grenzwerte/Offsets verwendet. die zurückgegebenen Grenzwerte eingehalten werden; Es wird kein nächster Link oder Cursor angenommen |
| Entwickler | Kommentaranforderung | Flache, nicht leere Text-JSON-, Anwendungs-/JSON- und 2019-Erfolgsbehandlung |
| Entwickler | Schreibzugriffe ohne Text | Bei Abonnements, Upvote und Ansichtsverfolgung werden die dokumentierten Pfade/Abfragen ohne JSON-Körper verwendet. |
| Entwickler | Schreibbestätigung | Die Ergebnisse für Abonnements/Gefällt mir/Kommentar/Ansicht werden vor Wiederholungsversuchen mit demselben Teilnehmer überprüft |
| Entwickler | Fehlerbehandlung | HTTP-Status, Titel und optionale Informationen werden gelesen, ohne dass eine feste Fehlerumhüllung erforderlich ist |
| Entwickler | Numerische Verarbeitung | Epochen-Millisekunden und numerische Kanal-/Board-IDs werden nicht in 32-Bit-Zeitstempelfelder gezwungen |
| Entwickler | Datenschutz | Token, Quellauthentifizierungsdetails, persönliche Informationen und eingeschränkte URLs werden aus freigegebenen Protokollen geschwärzt |

### Häufige Symptome beheben

| Symptom | Erste Anforderungsprüfung | Anwendbarer Eigentümer/Prüfung der Benutzeroberfläche |
| --- | --- | --- |
| Kanal fehlt in der Teilnehmernavigation | verfügbare Kanäle lesen; bestätigen Sie den regionalen Lernkontext | Administrator: Kanalfunktion, für Teilnehmer sichtbar und mindestens ein verfügbares Video |
| Kanal zurückgegeben, aber keine Videos angezeigt | Inspect ist separat enthalten und fordert die Seite &quot;Dedizierte Aufzeichnungen&quot; an | Administrator: Quell-URL, Jetzt testen, Synchronisierungseinstellungen |
| &quot;Gefällt mir&quot;-ID stimmt nicht mit einem Video überein | postId vergleichen, data.id wird nicht aufgezeichnet; verfügbare Aufzeichnungsmetadaten verwenden | Teilnehmer: Registerkarte &quot;Gefällt mir&quot; Administrator: beabsichtigte Bildverfügbarkeit |
| Kommentar ist nicht im API-Ergebnis enthalten | Bestätigen Sie das Board/Post-Paar und merken Sie sich das Limit für die ersten 20 | Teilnehmer: Diskussion beginnen; kein Duplikat erneut posten |
| Statistiken sind Null ohne POST-ID. | Erneutes Abrufen der Identifizierungen für die Aufzeichnung und Verwendung der Quellschlüsselauflösung, falls erforderlich | Teilnehmer: beabsichtigtes Video; Administrator: Quell-/Bildverfügbarkeit |
| Abonnementantwort zeigt keinen Status an | Lesen Sie isSubscribed aus der Kanalliste. | Teilnehmer: Registerkarte Abonniert |
| POST anzeigen gibt 200 zurück, aber es wird keine Ansicht bestätigt. | Sowohl boardId als auch postId senden read viewte Beiträge für denselben Teilnehmer | Teilnehmer/Administrator: Videozugriff; Persistenz separat untersuchen |
| Ungültige JSON-, Header- oder Abfragenamen | Korrigieren des Anforderungsformats | Keine Fehlerbehebung für Administrator- oder Autoren-Benutzeroberfläche Der Entwickler ist Eigentümer der Anforderung. |

## Häufig gestellte Fragen

**Kann ein Administrator Kanal-APIs mit admin:read oder admin:write aufrufen?**
Anzahl Alle 12 Vorgänge sind nur für Teilnehmer möglich. Administratoren verwenden die Channels-Oberfläche, um Kanaldefinitionen und -konfigurationen zu verwalten. Die Administratorrolle eines Benutzers in der Benutzeroberfläche ändert kein Teilnehmer-Kontext-Token, und ein Admin-Token ist keine Teilnehmer-Token-Übermenge.

**Kann ein Autor einen Kanal über diese Endpunkte erstellen oder konfigurieren?**
Anzahl Kanalerstellung, Quellen, Sichtbarkeit und Synchronisierung sind Aufgaben der Administratoroberfläche. Diese APIs stellen diese Schreibvorgänge nicht bereit, und diese werden von den Autorenberechtigungen nicht autorisiert.

**Wo erhalte ich die Kanal-, Board- und POST-IDs?**
Verwenden Sie GET /channels data[].id für den Kanal und die selected channel/recording attributes.boardId für das Board. Verwenden Sie GET /channels/{id}/recordings attributes.postId für den Beitrag. Wenn postId leer ist, aber ein sourceKey angegeben wird, verwenden Sie postStats mit dieser boardId/sourceKey und lesen Sie bei der Rückgabe meta.postId. Die vollständige Karte finden Sie in Abschnitt 5.

**Benötige ich include=recordings, um Videos abzurufen?**
Anzahl GET /channels stellt automatisch Aufzeichnungsressourcen im Lieferumfang bereit, sofern verfügbar. Die angeforderte Include-Erweiterung wird nicht unterstützt. Verwenden Sie den Endpunkt für dedizierte Aufzeichnungen für aufeinander folgende Seiten. Es gibt keine Board-, POST-, Benutzer-, verschachtelten oder polymorphen Include-Pfade für diese Vorgänge.

**Warum enthält eine erfolgreiche Antwort Daten:null?**
Einige Vorgänge geben Informationen in Meta statt in einer Ressource zurück: IDs mit &quot;Gefällt mir&quot;, angezeigte Einträge, Statistiken und Bestätigungen von Abonnements. Bei Kommentar-, Upvote- und Ansichtsschreibvorgängen können Daten :null mit links.self und ohne erstellte Ressource zurückgegeben werden. Lesen Sie den richtigen Antwortspeicherort und verwenden Sie die entsprechende Bestätigungs-GET.

**Kann ich einen JSON:API-Daten-/Typ-/Attributtext für einen Kommentar verwenden?**
Anzahl Senden Sie ein flaches JSON-Objekt mit Text der obersten Ebene mithilfe des Inhaltstyps: application/json. Erfolgreiche Kommentarerstellung ergibt 201. Die anderen fünf Verlobungsschriften haben keine Leiche.

**Kann ich die Kommentarseite 2 anfordern oder das Kommentarlimit ändern?**
Nicht bei diesem Channel-Vorgang. Es ruft die ersten 20 Kommentare mit dem Offset 0 ab und legt keinen Paging- oder Sortierparameter. Verwenden Sie den Diskussionsabschnitt &quot;Diskussion starten&quot; im Teilnehmervideo, um einen Kommentar außerhalb des ersten Ergebnisses zu bestätigen. nicht ableiten, dass es nicht gebucht wurde.

**Warum schlägt Seite[Limit]=20 fehl, wenn das Kanallimit 500 unterstützt?**
Diese Endpunkte verwenden ein einfaches Limit, nicht Seite[Limit]. Die Seite [...Der Name &quot;]&quot; steuert die Seite nicht und kann einen separaten Fehler auslösen, bei dem das Seitenlimit überschritten wurde. Entfernen Sie sie und senden Sie limit=20 oder einen anderen unterstützten Plain-Wert.

**Kann ich nur abonnierte Kanäle anfordern oder nur Aufzeichnungen mit &quot;Gefällt mir&quot;-Angaben mit einem Filter?**
Für diese Ansichten gibt es keinen unterstützten Filter. Build Abonniert von Kanal isSubscribed-Werte und &quot;Gefällt mir&quot; durch Vergleich von meta.likedPostIds mit verfügbaren Aufzeichnungsattributen.postId-Werten. Die Liste der &quot;Gefällt mir&quot;-IDs ist breiter als Kanalaufzeichnungen und stellt keine Berechtigungsprüfung dar.

**Bedeutet enabled=false, dass der Kanal unsichtbar ist?**
Nicht von selbst. Aktive Kanäle können mit enabled=false zurückgegeben werden. Automatische Synchronisierung und Sichtbarkeit der Teilnehmer sind separate Einstellungen. Der Administrator überprüft &quot;Für Teilnehmer sichtbar&quot; und die beabsichtigte Quellkonfiguration.

**Ergibt die Nullzählung, dass ein Beitrag keine Aktivität hat?**
Anzahl postStats kann null Standardwerte ohne meta.postId zurückgeben, wenn kein Beitrag aufgelöst wurde. Holen Sie sich die Identifizierungen erneut und bestätigen Sie das beabsichtigte Video, anstatt dieses Ergebnis als Nachweis für keine Aktivität zu behandeln.

**Erweist sich eine 200-Ansicht-Antwort als vollständige Wiedergabe oder als Abschluss?**
Anzahl Die Nachverfolgung kann übersprungen werden oder fehlschlagen, ohne die 200-Antworten zu ändern. Bestätigen Sie den gewünschten Zeitstempel für den angezeigten Beitrag über GET /channels/displayed. Ein Zeitstempel für die Ansicht legt keine Überwachungsdauer, keine Entgeltgruppe oder keinen formalen Abschluss fest.

**Kann ich newCount, isNew oder einen Seitenoffset als Synchronisierungsprüfpunkt verwenden?**
Anzahl Informationen zur automatischen Aufzeichnung/Aktivität können unvollständig sein, sich überschneidende Ressourcen behalten ihr erstes Vorkommen und Seiten können sich ändern. Verwenden Sie aktuelle Lesezugriffe und absichtliche Aktualisierungen, anstatt diese Werte oder Cursor aus anderen API-Familien als dauerhafte Checkpoints zu behandeln.

**Warum fehlt summaryLabel?**
Diese Antworten liefern keinen summaryLabel-Wert. Erstellen Sie die Anzeige anhand des angegebenen Namens, der Aufzeichnungsmetadaten und der Anzahl, ohne dass dieses Feld erforderlich ist. Behandeln Sie andere ausgelassene Attribute getrennt von expliziten Null-, Falsch- oder Leerzeichenfolgenwerten.

## Weitere Informationsquellen

- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual)
- [Kanäle als Administrator erstellen](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/create-channels)
- [Kanäle als Teilnehmer entdecken und mit ihnen interagieren](https://experienceleague.adobe.com/de/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [US Swagger API-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [EU Swagger API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [API-Referenz APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [API-Referenz für France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

Verwenden Sie die API-Referenz für die Region Ihres Kontos, wählen Sie die entsprechende Rolle aus und verwalten Sie die Autorisierung und Anfragen auf dem zugewiesenen regionalen Host.
