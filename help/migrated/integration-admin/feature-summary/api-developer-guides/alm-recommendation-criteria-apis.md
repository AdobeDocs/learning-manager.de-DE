---
title: APIs für Adobe Learning Manager-Empfehlungskriterien - Entwicklerhandbuch
description: Verknüpfen Sie Produkt-, Rollen- und Stufenpräferenzen mit personalisierten Lernerlebnissen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# APIs für Adobe Learning Manager-Empfehlungskriterien

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Integrieren Sie Produkt-, Rollen- und Stufenvoreinstellungen in Ihre Lernerfahrung. Verwenden Sie die APIs für Empfehlungskriterien, um verfügbare Kriterien zu laden, die Einstellungen eines angemeldeten Teilnehmers zu verwalten und Schulungen zur Liste der ignorierten Empfehlungen dieses Teilnehmers hinzuzufügen oder daraus zu entfernen.

Dieser Leitfaden deckt acht Vorgänge ab. Alle acht benötigen Zugriff auf den Teilnehmer. Administratoren konfigurieren Empfehlungskriterien in der Admin-App. Diese APIs erstellen oder löschen keine kontoweiten Produkt- oder Rollendefinitionen.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung, rufen Sie die erforderlichen Teilnehmerberechtigungen ab, und verwenden Sie ein Testkonto für Änderungen an den Einstellungen und der Ignorierungsliste. POST ersetzt bestehende Produkt- und Rollenpräferenzen; Wahlmöglichkeiten mit PATCH-Updates; DELETE entfernt ausgewählte Auswahlmöglichkeiten.

[Öffnen Sie den API-Verweis für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen](#admin-author-and-integration-setup-dependencies)
4. [Authentifizierung, Regionen, Datenschutz und Schreibsicherheit](#authentication-regions-privacy-and-write-safety)
5. [Konventionen, Nutzdaten, Seitenumbrüche und zugehörige Informationen](#conventions-payloads-pagination-and-related-information)
6. [Ressourcenfeld und Beziehungsreferenz](#resource-field-and-relationship-reference)
7. [Endpunkt 1: GET /recommendationProducts](#endpoint-1)
8. [Endpunkt 2: GET /recommendationRoles](#endpoint-2)
9. [Endpunkt 3: GET /users/{userId}/recommendationPreferences](#endpoint-3)
10. [Endpunkt 4: POST /users/{userId}/recommendationPreferences](#endpoint-4)
11. [Endpunkt 5: PATCH /users/{userId}/recommendationPreferences](#endpoint-5)
12. [Endpunkt 6: DELETE /users/{userId}/recommendationPreferences](#endpoint-6)
13. [Endpunkt 7: POST /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [Endpunkt 8: DELETE /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [Fehlerbehebung](#troubleshoot-errors)
16. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
17. [Häufige Workflows erstellen](#build-common-workflows)
18. [Vorbereitung für den Start](#prepare-for-launch)
19. [Häufig gestellte Fragen](#faq)
20. [Weitere Informationsquellen](#additional-resources)

Informationen zu sauberen Aufrufen und genauen Antwortschlüsseln finden Sie unter [Support und zugehörige Informationen einschließen](#include-support-and-related-information).

## Umfang und Ressourcen-Map

| Bereich | Betrieb | Mögliche Aktionen |
| --- | --- | --- |
| Produktkriterien | GET /recommendationProducts | Im Konto verfügbare aktive Produkt- oder Themenkriterien lesen |
| Rollenkriterien | GET /recommendationRoles | Lesen Sie die Kriterien für aktive Geschäftsrollen. Dies sind keine Kontoberechtigungsrollen. |
| Teilnehmervoreinstellungen | GET, POST, PATCH, DELETE /users/{userId}/recommendationPreferences | Produkt- und Rollenauswahl des angemeldeten Teilnehmers lesen, ersetzen, aktualisieren oder entfernen |
| Liste der ignorierten Empfehlungen | POST, DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Hinzufügen oder Entfernen eines Kurses, eines Lernpfads oder einer Zertifizierung für den angemeldeten Teilnehmer |

### Wichtige Terminologie

- **Produktkriterium:** Ein Produkt oder Thema, das von einem Administrator konfiguriert wurde. Die UI-Bezeichnung kann umbenannt werden. Die API verwendet weiterhin `products` und `recommendationProduct`.
- **Rollenkriterium:** Eine Geschäftsrolle oder eine andere konfigurierte Interessenkategorie. Teilnehmer-, Administrator-, Autor- oder Integrations-Admin-Berechtigungen werden nicht gewährt.
- **Ebene:** Einer von `BEGINNER`, `INTERMEDIATE` oder `ADVANCED`. Die Kontokonfiguration verknüpft die Ebenen mit den Produkten oder Rollen.
- **Teilnehmervoreinstellungen:** Die ausgewählten Kriterien und die zugehörigen Stufen des angemeldeten Teilnehmers. Diese Ressource enthält nicht die Ignorierliste des Teilnehmers.
- **Lernobjekt:** Ein Kurs, ein Lernpfad oder eine Zertifizierung, die von den Ignoriervorgängen verwendet werden. Die Lernpfade behalten den API-Namen &quot;`learningProgram`&quot; bei. Arbeitshilfen werden von diesen Ignoriervorgängen nicht unterstützt.
- **Liste ignorieren:** Ein teilnehmerspezifischer Empfehlungsausschluss. Es handelt sich nicht um eine Schulungslöschung, eine Aktion zum Aufheben der Registrierung oder eine kontoweite Inhaltsbeschränkung.

### Benötigte IDs finden

Alle IDs in den Beispielen sind fiktiv. Ersetzen Sie sie durch IDs, die für Ihr Konto zurückgegeben werden. Behalten Sie Identifizierungen als Zeichenfolgen bei und behalten Sie ihre vollständigen Präfixe bei.

| Bezeichner | Beispiel | Bezugsquellen | Verwendungszweck |
| --- | --- | --- | --- |
| Benutzer-ID des angemeldeten Teilnehmers | 89701 | GET /user: data.id, Teilnehmer :read wird verwendet | Der Pfad-Parameter &quot;userId&quot; bei allen vier Voreinstellungsvorgängen |
| Ressourcen-ID für die Teilnehmervoreinstellung | userRecommendationsPreferences:89701 | GET /users/89701/recommendationVoreinstellungen: data.id | data.id in POST und PATCH |
| Produktkriterium-ID | recommendationProduct:2101 | GET /recommendationProdukte: data[].id | Produktnachschlage-IDs, body attributes.products[].id und ID des Einstellungsattributs, DELETE-IDs |
| Kennung des Rollenkriteriums | recommendationRole:3101 | GET /recommendationRoles: data[].id | IDs für die Rollensuche, body attributes.roles[].id und ID des DELETE für Voreinstellungen |
| Kurs-Lernobjekt-ID | Kurs:4101 | GET /learningObjects?filter.loTypes=course: data[].id | loId für die beiden Ignoriervorgänge |
| Lernobjekt-ID &quot;Lernpfad&quot; | learningProgram:4201 | GET /learningObjects?filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false: data[].id | loId für die beiden Ignoriervorgänge |
| ID des Zertifizierungslernobjekts | Zertifizierung:4301 | GET /learningObjects?filter.loTypes=certification: data[].id | loId für die beiden Ignoriervorgänge |
| Optionale Seitenbeziehungs-ID | Zurückgegebene Identifizierung verwenden | GET /recommendationProducts oder GET /recommendationRoles: data[].relations.pages.data[].id, sofern vorhanden | Verknüpfungen mit verwandten Seiten in einer Suchantwort keine Voreinstellung oder Ignorieren der Eingabe |

GET /user und die Erkennungsendpunkte für Lernobjekte verfügen ebenfalls über Admin:read-Versionen. Ein Admin-Context Discovery-Aufruf autorisiert jedoch keinen Empfehlungskriterienvorgang. Rufen Sie für einen Teilnehmer-Workflow die Benutzer-ID und die Einstellungskennung des Anrufers mit dem Token dieses Teilnehmers ab.

Verwenden Sie GET /learningObjects/{id}, um ein Lernobjekt zu überprüfen, das in der Erkennungsliste ausgewählt wurde. Die Liste wird standardmäßig mit Kursen angezeigt. Wählen Sie daher die erforderlichen Lernobjekttypen explizit aus:

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

Erstellen Sie keine Follow-up-Endpunkte, indem Sie einen Ressourcentyp pluralisieren oder eine Identifizierung auf ihr numerisches Suffix kürzen. Rufen Sie die ID der Voreinstellungsressource aus ihrer GET-Antwort ab, einschließlich vor dem ersten Voreinstellungsschreibvorgang.

## Kurzreferenz und Rollenmatrix

Alle Pfade sind relativ zum regionalen Host Ihres Kontos, gefolgt von `/primeapi/v2`. Bei Pfaden, Abfragenamen, Ressourcentypen und zulässigen Werten wird zwischen Groß- und Kleinschreibung unterschieden.

| # | Vorgang | Teilnehmer-OAuth-Grant | Admin-Kontext | Erfolgreiche Antwort | Anforderungstext |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | Teilnehmer:read | Nicht unterstützt | 200, Ressourcen-Array | Keine Körperschaft |
| 2 | GET /recommendationRoles | Teilnehmer:read | Nicht unterstützt | 200, Ressourcen-Array | Keine Körperschaft |
| 3 | GET /users/{userId}/recommendationPreferences | Teilnehmer:read; Nur-Selbst | Nicht unterstützt | 200, eine Präferenzressource | Keine Körperschaft |
| 4 | POST /users/{userId}/recommendationPreferences | Teilnehmer:write; Nur-Selbst | Nicht unterstützt | 202 Akzeptiert, keine Leiche | JSON |
| 5 | PATCH /users/{userId}/recommendationPreferences | Teilnehmer:write; Nur-Selbst | Nicht unterstützt | 202 Akzeptiert, keine Leiche | JSON |
| 6 | DELETE /users/{userId}/recommendationPreferences | Teilnehmer:write; Nur-Selbst | Nicht unterstützt | 204 Kein Inhalt | Keine Stelle; ID-Abfrage erforderlich |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | Teilnehmer:write; Ignorierliste des Anrufers | Nicht unterstützt | 202 Akzeptiert, keine Leiche | Keine Körperschaft |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Teilnehmer:write; Ignorierliste des Anrufers | Nicht unterstützt | 202 Akzeptiert, keine Leiche | Keine Körperschaft |

**Der Administrator ist keine Obermenge des Teilnehmerzugriffs.** Eine Person mit mehreren Kontorollen muss weiterhin das entsprechende Teilnehmer-Kontext-Token für diese Vorgänge verwenden. Wenn Sie die Rollenauswahl in der API-Referenz ändern, werden die Berechtigungen eines Tokens nicht geändert.

Jeder Vorgang veröffentlicht eine unterstützte Rate von **15 Anforderungen pro Minute**. Für die Schreibvorgänge ist Teilnehmer :write erforderlich. Für die ID-Erkennung und das Zurücklesen von Voreinstellungen ist zusätzlich Teilnehmer :read erforderlich. Behandeln Sie eine Berechtigungsbeschriftung nicht als eine automatisch in einer anderen Berechtigung enthaltene Erlaubnis.

## Abhängigkeiten bei der Einrichtung von Administratoren, Autoren und Integrationen

### Konfigurieren des Empfehlungserlebnisses

Folgen Sie [Recommendations in Adobe Learning Manager](https://experienceleague.adobe.com/de/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) für den Workflow zur Kontoeinrichtung.

1. **Administrator:** Öffnen Sie Recommendations in der Admin-App. Verwenden Sie gegebenenfalls den Arbeitsablauf &quot;Upgrade&quot; und &quot;Fortfahren&quot; und konfigurieren Sie dann die Produkt-, Rollen- und Ebenenkriterien, die für das Konto erforderlich sind.
2. **Administrator:** Fügen Sie die gewünschten Kriterienwerte hinzu und überprüfen Sie deren aktiven Status. Das dokumentierte Produkt-Setup beginnt mit mindestens zwei Produkten. Dies unterscheidet sich von der Anforderung an die POST von Teilnehmern für mindestens eine Auswahl pro aktivierte Familie. Sie folgen dem Arbeitsablauf für die Einrichtung von Rollenkriterien für die Rollenwerte des Kontos.
3. **Administrator und Kundenerfolg:** Bereiten Sie Empfehlungsbenutzer- und Schulungsdaten mithilfe des dokumentierten CSV-Workflows vor und koordinieren Sie die erforderlichen Uploads.
4. **Autor:** Ordnen Sie Produkte, Rollen und die anwendbare Ebene in den Schulungseinstellungen zu. Überprüfen Sie die Veröffentlichung der Schulung und die beabsichtigten Empfehlungszuordnungen.
5. **Administrator:** Überprüfen Sie die vorbereitete Konfiguration und die Daten, bevor Sie &quot;Go live&quot; auswählen.
6. **Integrationsadministrator:** Registrieren Sie die Anwendung mit den erforderlichen Teilnehmerberechtigungen. Bestätigen Sie, dass der beabsichtigte Teilnehmer die Anwendung autorisiert.
7. **Entwickler:** Beginnen Sie mit GET-Aufrufen von sauberen Produkten, Rollen und Selbstvoreinstellungen, bevor Sie Änderungen senden.

>[!IMPORTANT]
>
>Durch den Vorgang des Voreinstellungskontos wird die Einrichtung des DELETE für Empfehlungen nicht rückgängig gemacht. Verwenden Sie einen genehmigten Kontoeinrichtungsprozess und ein Testkonto für Integrationsänderungen.

Die Produkt-, Rollen- und Empfehlungsfunktion ist in FedRAMP-autorisierten Umgebungen nicht verfügbar.

### Abhängigkeitszuordnung von Konfiguration zu API

| Überprüfung auf Eigentümer und Benutzeroberfläche | API-Effekt | Zu prüfende Inhalte |
| --- | --- | --- |
| Administrator: Recommendations-Konfiguration und Go-Live | Verfügbarkeit von bewachten Empfehlungsoperationen | Die Konfiguration allein ist nicht mit der Aktivierung der Funktion identisch. |
| Administrator: Aktivierte Produkt- und Rollenfamilien | Welche Listen und Nutzdatenfamilien gelten | Für jede aktivierte POST ist eine nicht leere Auswahl erforderlich. keine behinderte Familie senden |
| Administrator: Ebenenzuordnung | Ob Ebenen zu Produkten oder Rollen gehören | Ebenen nur für die zugehörige Familie senden, wobei höchstens ein Wert pro Auswahl zulässig ist |
| Administrator: Aktive Produkt- und Rollenwerte | Welche Kriterien in API-Lesevorgängen angezeigt werden und ausgewählt werden können | In der Benutzeroberfläche kann ein Wert vorhanden sein, ohne aktiv zu sein. neu hinzugefügte Werte nach Go-Live Start inaktiv |
| Administrator: Katalogzugriff und Konfiguration von Kriterien, die für Teilnehmer sichtbar sind | Standardergebnisse für Produkt- und Rollensuche | Überprüfen Sie die verfügbaren Kataloge des Teilnehmers und die beabsichtigte Sichtbarkeit der Kriterien |
| Autor: Schulungseinstellungen und Empfehlungszuordnungen | Welche Produkte, Rollen und Stufen beschreiben die Schulung? | Bestätigen Sie die beabsichtigte Zuordnung, anstatt die Teilnehmervoreinstellungen zu ändern, um falsche Schulungseinstellungen zu kompensieren. |
| Integrationsadministrator: Anwendungen und OAuth-Berechtigungen | Lese- und Schreibberechtigung | Wählen Sie die Teilnehmerberechtigungen aus. eine Administratorberechtigung diese Endpunkte nicht autorisiert |
| Teilnehmer: Recommendations-Setup | Die ausgewählten Produkte, Rollen und Ebenen des Teilnehmers | Persönliche Auswahlen sind von der Definition kontenweiter Kriterien getrennt |
| Teilnehmer: Empfehlen Sie das nicht | Ausschluss von teilnehmerspezifischen Schulungen | Das Speichern einer Schulung und das Ignorieren einer Empfehlung sind unterschiedliche Aktionen |

### UI- und API-Grenzen

Administratoren verwalten die globale Empfehlungskonfiguration und die Kriterienwerte. Autoren verwalten Schulungszuordnungen. Teilnehmer wählen ihre eigenen Voreinstellungen und Ausnahmen für Empfehlungen.

Diese acht APIs erstellen keine globalen Kriterien, benennen keine Kriterien um, ändern die Zuordnung auf Kontoebene, veröffentlichen keine Schulungen, erteilen keine Kontorollen oder legte zur Oberfläche eines Administrators für die Bearbeitung mehrerer Voreinstellungen. Die schreibgeschützte Erkennung von administrativen Lernobjekten bleibt eine separate API-Funktion.

## Authentifizierung, Regionen, Datenschutz und Schreibsicherheit

### Testen in der Swagger-API-Referenz

Öffnen Sie die Referenz für die Region, in der Ihr Konto gehostet wird. Verwenden Sie denselben regionalen Host für OAuth-Autorisierungs- und API-Anforderungen.

| Region | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| EU | [Öffnen Sie die EU-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [APAC-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Frankreich | [Frankreich-API-Referenz öffnen](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Wählen Sie in **Rolle auswählen** **Teilnehmer** aus. Die Gruppe mit den Empfehlungskriterien ist unter &quot;Administrator&quot; nicht verfügbar.
2. Wählen Sie **Autorisieren** und autorisieren Sie die Anwendung für den gewünschten Teilnehmer und das Konto. OAuth-Geltungsbereiche sind Anwendungszuweisungen und nicht einfach die Rollen, die im Profil eines Benutzers sichtbar sind.
3. Erweitern Sie **Empfehlungskriterien**, und wählen Sie einen Vorgang aus. Geben Sie den erforderlichen Pfad und die Abfragewerte ein. Ersetzen Sie bei POST- oder PATCH-Voreinstellungen die Beispiel-IDs und fügen Sie den JSON-Text in das Textfeld ein.
4. Wählen Sie **Testen!**. Das ist eine echte Bitte. Verwenden Sie ein Testkonto für Voreinstellungen und Änderungen an der Ignorierliste.
5. Inspect **Anforderungs-URL**, der generierte **Curl**-Wert, der HTTP-Status und die Antwort. Überprüfen Sie den regionalen Host und den vollständigen Pfad, bevor Sie ein Nutzlastproblem diagnostizieren.
6. Entfernen Sie Token, personenbezogene Daten und vertrauliche zurückgegebene URLs aus URL-, URL-, Curl- und Antwortdetails anfordern, bevor Sie sie freigeben. Ein leerer Textkörper ist normal für die erfolgreichen Schreibvorgänge, die in diesem Handbuch aufgeführt sind.

Der generierte Curl-Wert ist nützlich, um zu überprüfen, was der Verweis gesendet hat. In diesem Handbuch werden statt Befehlszeilenbeispielen HTTP- und JSON-Beispiele verwendet.

### Kopfzeilen

Verwenden Sie ein gültiges Teilnehmerzugriffstoken mit der erforderlichen Berechtigung. Kopfzeilenwerte unten sind Platzhalter:

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Für POST- und PATCH-Anfragen verwenden Sie außerdem:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Die POST &quot;Ignorieren&quot; und beide DELETE-Vorgänge verfügen über **keinen Anforderungstext**. Verwandeln Sie ihre Pfad- oder Abfrageeingaben nicht in eine JSON-Payload.

### Datenschutz und minimale Rechte

- Verwenden Sie ein individuelles Token für einen vollständig registrierten, angemeldeten Teilnehmer. Verwenden Sie kein freigegebenes Teilnehmertoken, um anonymen Benutzern Dienste bereitzustellen.
- Bewahren Sie Autorisierungsprüfungen in Ihrer Anwendung auf. Eine von Anrufern angegebene Benutzer-ID erlaubt nicht, die Voreinstellungen eines anderen Teilnehmers zu bearbeiten.
- Rufen Sie nur die Informationen ab, die für den Arbeitsablauf erforderlich sind. Die Auswahl von Präferenzen kann die Interessen oder den geschäftlichen Kontext einer Person aufzeigen.
- In Protokollen oder Support-Beispielen dürfen keine Inhabertoken, Anwendungsgeheimnisse, vollständigen Benutzerprofile oder Diagnosen für sensible Reaktionen gelegt werden.
- Behandeln Sie zurückgegebene Bild- und Ressourcen-URLs gemäß der Richtlinie für den zulässigen Ursprung der Anwendung. Hängen Sie keine Teilnehmeranmeldeinformationen an willkürlich zurückgegebene URLs an.

### Schreibsicherheit

Notieren Sie den gewünschten Teilnehmer, die ausgewählten IDs und den Vorgang, bevor Sie eine Änderung senden. Lesen Sie die aktuellen Voreinstellungen vor einer Austausch-POST. Speichern Sie die Auswahl, die der Teilnehmer im Ersatztext behalten möchte.

Verwenden Sie nach dem Schreiben einer Voreinstellung GET /users/{userId}/recommendationPreferences mit Teilnehmer:read, um die zurückgegebenen IDs und Stufen mit dem gewünschten Ergebnis zu vergleichen. Eine 202-Antwort ist kein aktualisierter Ressourcentext. Bevor Sie einen Schreibvorgang nach einem unsicheren Netzwerkausgang wiederholen, überprüfen Sie den relevanten aktuellen Status, und vermeiden Sie, dass eine Aktion blind wiederholt wird.

Unterscheiden Sie zwischen dem Entfernen einer persönlichen Präferenz, dem Entfernen aus der persönlichen Ignorierliste und Änderungen an den globalen Kontokriterien. Es sind unterschiedliche Arbeitsabläufe mit unterschiedlichen Eigentümern.

## Konventionen, Nutzdaten, Seitenumbrüche und zugehörige Informationen

### Ressourcen-Hüllkurven und Identifizierungen

Die Produkt- und Rollensuche gibt ein Array unter `data` zurück. Ein gelesene Voreinstellung gibt ein Objekt an `data` zurück. Lesen Sie `type` und `id`, bevor Sie die Attribute interpretieren.

| Ressource | Ressourcentyp | Beispiel für eine Identifizierung | Normale Werte |
| --- | --- | --- | --- |
| Produktkriterium | recommendationProduct | recommendationProduct:2101 | data[index].attributes.name, description, imageUrl |
| Rollenkriterium | recommendationRole | recommendationRole:3101 | data[index].attributes.name, description, imageUrl |
| Teilnehmervoreinstellungen | userRecommendationsPreferences | userRecommendationsPreferences:89701 | data.attributes.products und data.attributes.roles |

Die ID der Einstellungsressource stimmt nicht mit der ID des Benutzers in seinem Pfad überein. Kopieren Sie die Benutzer-ID aus GET /user und die Voreinstellungs-ID aus GET self preferences. Verwenden Sie die Kriterien-IDs, die von der entsprechenden Produkt- oder Rollenliste zurückgegeben werden.

Beispiele: fiktive IDs und gekürzte Antworten. Ersetzen Sie Werte durch die zurückgegebenen Identifizierungen und Konfigurationen Ihres Kontos, bevor Sie eine Anforderung senden.

### Voreinstellungen ersetzen, aktualisieren und entfernen

| Aktion | Vorgang | Andere Optionen beibehalten |
| --- | --- | --- |
| Produkt- und Rollenauswahl des Teilnehmers ersetzen | POST-Voreinstellungen | Fügen Sie jede Auswahl ein, die der Teilnehmer für jede aktivierte Familie behalten möchte |
| Bestimmte Auswahlen hinzufügen oder aktualisieren | PATCH-Voreinstellungen | die Optionen zum Hinzufügen oder Aktualisieren angeben; weggelassene oder leere Arrays lassen andere Auswahlen unverändert |
| Ausgewählte Kriterien entfernen | DELETE-Voreinstellungen mit IDs | Geben Sie die zu entfernenden Produkt- oder Rollen-IDs an. verbleibende Auswahlen beibehalten |
| Schulungen für diesen Teilnehmer ausschließen (&quot;Nicht empfehlen&quot;) | POST ignorieren | Ändern Sie nur den Ausschluss des Anrufers für dieses Lernobjekt. angewendet von `POST /learningObjects/query` mit `filter.excludeIgnoredRecommendations=true` |
| Diesen Ausschluss entfernen | DELETE ignorieren | Verwenden Sie dieselbe vollständige Lernobjekt-ID |

POST und PATCH akzeptieren einen JSON-Body. Die beiden DELETE &quot;Ignorieren&quot; und &quot;Voreinstellungen&quot; werden nicht ignoriert.

Wenn ein angegebenes Kriterium Pegel unterstützt, fügen Sie diese bewusst hinzu. Das Auslassen oder Leeren des `levels`-Arrays auf dem PATCH behält keine vorherige Ebene bei: Die gespeicherte Ebene wird gelöscht, und die gelesene Voreinstellung verwendet `ADVANCED`, wenn Ebenen für diese Familie aktiviert sind.

### Seitenumbruch und Sortierung

Diese acht Vorgänge unterstützen `page[limit]`, `page[offset]`, `page[cursor]` oder `sort` nicht. Bei Produkt- und Rollensuchen wird die entsprechende Sammlung zurückgegeben. &quot;`ids`&quot; für fokussierte Stapel bekannter Kriterien verwenden, nicht als Seitencursor.

Fügen Sie keine Paginierungsparameter aus einer anderen API-Familie hinzu. Ein nicht unterstützter Seitenparameter kann weiterhin die Anforderungsvalidierung auslösen, ohne diese Auflistung einzuschränken. Es gibt keinen Standardseitenformat, unterstützten Offset-Höchstwert oder Fortsetzungscursor für diese Familie, der implementiert werden muss.

Befolgen Sie die Paginierungsanweisungen dieses Endpunkts, um die ID über eine andere API zu ermitteln. Ein Cursor aus einer anderen API ist ein Fortsetzungswert für seine Lesesequenz, kein dauerhafter Synchronisierungs-Checkpoint.

### Höchstmengen und Sätze für Chargen

- Die DELETE für Produktsuche, Rollensuche und Voreinstellungen akzeptieren maximal **10 durch Kommas getrennte Abfrage-IDs** pro Aufruf. Wiederholte IDs werden weiterhin auf das Abfragelimit angerechnet.
- Bei der Produktsuche werden nur Produkt-IDs akzeptiert. Die Rollen-Suche akzeptiert nur Rollen-IDs. Das DELETE &quot;Voreinstellungen&quot; kann Produkt- und Rollen-IDs in derselben Abfrage kombinieren.
- Das Limit von 10 IDs ist keine Anforderung für die ersten zehn Kontokriterien und keine Einstellung für größere Seiten. Wenden Sie die Einschränkungen einer nicht zugehörigen API-Familie nicht auf diese Aufrufe an.
- Jeder Vorgang veröffentlicht **15 Anforderungen pro Minute**. Fügen Sie ID Discovery, Voreinstellungs-Lesezugriffe und eine bewusste Schreibbestätigung in Ihr Anforderungsbudget ein.

### Feldauswahl

Die drei GET-Vorgänge unterstützen die Feldauswahl über `fields[resourceType]`. Dieser Parameter ist nicht in den Operationsparametertabellen in der API-Referenz aufgeführt. Die Feldnamen sind die API-Namen des Modells und keine umbenannten UI-Bezeichnungen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

Verwenden Sie die aufgelisteten Modellfeldnamen, nicht JSON-Containerpfade wie data.attributes.name. Die Feldauswahl fügt kein fehlendes Feld hinzu, erweitert keine zugehörige Ressource oder gewährt keine zusätzlichen Berechtigungen. Beginnen Sie ohne ihn, wenn Sie fehlende Werte diagnostizieren. Wenn Sie Felder in einem eingebetteten Kriterienmodell auswählen, behalten Sie dessen `id` für die nachfolgende Zuordnung bei.

### Support und zugehörige Informationen einschließen

**Keiner dieser acht Vorgänge unterstützt die Erweiterung.** Ein Modell, das eine Beziehung auflistet, macht `include` auf seinem Endpunkt nicht verfügbar. Voreinstellungsprodukte und -rollen sind eingebettete Attribute und kein eingeschlossener Beziehungs-Graf.

| # | Vorgang | Teilnehmer einschließen | Verwaltungsvorgang und Einschließen | Unterstützte Möglichkeit zum Lesen zugehöriger Informationen |
| --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | Nicht unterstützt | Nicht unterstützt | Suchattribute und alle zurückgegebenen Seitenverknüpfungen lesen keine Seitenerweiterung durch diesen Vorgang |
| 2 | GET /recommendationRoles | Nicht unterstützt | Nicht unterstützt | Suchattribute und alle zurückgegebenen Seitenverknüpfungen lesen keine Seitenerweiterung durch diesen Vorgang |
| 3 | GET /users/{userId}/recommendationPreferences | Nicht unterstützt | Nicht unterstützt | Lesen Sie eingebettete Produkte/Rollen und verwenden Sie dann deren IDs in den separaten Endpunkten der Suche. |
| 4 | POST /users/{userId}/recommendationPreferences | Nicht unterstützt | Nicht unterstützt | Lesen Sie die Informationen mit den Voreinstellungen für GET self zurück. führen Sie dann fokussierte Produkt-/Rollen-Suchen durch |
| 5 | PATCH /users/{userId}/recommendationPreferences | Nicht unterstützt | Nicht unterstützt | Lesen Sie die Informationen mit den Voreinstellungen für GET self zurück. führen Sie dann fokussierte Produkt-/Rollen-Suchen durch |
| 6 | DELETE /users/{userId}/recommendationPreferences | Nicht unterstützt | Nicht unterstützt | Verbleibende Auswahlmöglichkeiten mit den GET-Selbsteinstellungen lesen |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | Nicht unterstützt | Nicht unterstützt | Inspect die Schulung mit dem separaten Lernobjekt &quot;GET&quot; ab und prüfen Sie die Teilnehmerempfehlung |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Nicht unterstützt | Nicht unterstützt | Verwenden der zuvor erfassten Lernobjekt-ID Es wird keine Ignorierlistenressource zurückgegeben. |

Senden Sie `include=products`, `include=roles` oder `include=pages` nicht, wenn eine Erweiterung erwartet wird. Es gibt keine unterstützten verschachtelten Include-Pfade in dieser Familie. Das Hinzufügen einer nicht unterstützten Abfrage ist keine Möglichkeit, zugehörige Informationen zu autorisieren.

#### Schritt A: mit einer sauberen Voreinstellung starten

In diesem Beispiel wird davon ausgegangen, dass Produkte und Rollen aktiviert sind und dass Ebenen Rollen zugeordnet sind.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Lesen Sie die genauen Tasten:

| Informationen | JSON-Pfad | Bedeutung |
| --- | --- | --- |
| Präferenzkennung | data.type und data.id | userRecommendationsPreferences und die vollständige zurückgegebene Identifizierung |
| Ausgewählte Produkte | data.attributes.products | Eingebettete Produktoptionen |
| Produkt-Identifizierung | data.attributes.products[index].id | Eine ID für eine nachfolgende Produktsuche |
| Produktanzeigename | data.attributes.products[index].name | Der Name, der dieser Auswahl zugeordnet ist |
| Ausgewählte Rollen | data.attributes.roles | Eingebettete Rollenauswahlobjekte |
| Identifizierung der Rolle | data.attributes.roles[index].id | Eine ID für eine nachfolgende Rollensuche |
| Ausgewählte Rollenebene | data.attributes.roles[index].levels[0] | Die eine effektive Voreinstellungsebene, wenn Rollenebenen aktiviert sind |

In diesem Beispiel ist kein Array der obersten Ebene `included` vorhanden, und es ist kein Array der obersten Ebene `data.relationships.products` oder `data.relationships.roles` vorhanden, das durchlaufen werden muss. Verschieben Sie die eingebetteten Objekte nicht in die Beziehungsverknüpfung in einem Anforderungstext.

#### Schritt B: die ausgewählten Produkte in einem separaten Aufruf lesen

Kopieren Sie Produkt-IDs von `data.attributes.products`, und fragen Sie den Produktendpunkt ab, wobei höchstens zehn IDs verwendet werden:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Ordnen Sie für jedes ausgewählte Produkt seine exakte ID einem Nachschlageobjekt zu, dessen `type` `recommendationProduct` ist. Die Auswahl mit der ID &quot;`recommendationProduct:2102`&quot; entspricht beispielsweise der Produktressource mit derselben ID und demselben Typ. Lesen Sie die `attributes.description` oder `attributes.imageUrl` des übereinstimmenden Objekts, wenn vorhanden.

Das Paar ist **(Typ, ID)**. Eine eingebettete Produktauswahl benötigt keine eigene Typeigenschaft: Das Feld &quot;`products`&quot; gibt den erwarteten Nachschlagetyp an. Behandeln Sie `data[0]` nicht als jede Wahl oder verwenden Sie das numerische Suffix als Identität.

#### Schritt C: die ausgewählten Rollen separat lesen

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

Verwenden Sie den erwarteten Typ &quot;`recommendationRole`&quot; und die exakte Auswahl-ID, um die Rollenressource zu finden. Die Beschreibung gehört zu `data[index].attributes.description`. Die ausgewählte Stufe des Teilnehmers gehört zur Option für eingebettete Voreinstellungen. sie nicht durch eine angenommene Ebene aus der Rollensuche ersetzen.

#### Verschachtelte Schlüssel, Seitenverknüpfungen und fehlende Werte

- `data.attributes.roles[index].levels[0]` ist ein zu lesender JSON-Antwortpfad, kein Einschlusswert.
- Wenn eine Produkt- oder Rollensuche `data[index].relationships.pages.data` enthält, lesen Sie alle zurückgegebenen `type` und `id` als Seitenverknüpfung. Diese Identifizierungen kommen aus der Nachschlageantwort. Sie sind kein vollständiger Seiteninhalt und diese Familie erweitert sie nicht durch &quot;Einschließen&quot;.
- Keine Seitenverknüpfung in einer Antwort ist kein Beweis dafür, dass keine Seite vorhanden ist. Keine Bild-URL ist keine Anweisung, eine zu erfinden.
- Wenn ein ausgewähltes Kriterium nicht in der Suche nach aktiven Kriterien angezeigt wird, lassen Sie es ungelöst und überprüfen Sie die aktiven Kriterien mit dem Administrator. Erstellen Sie keine Attribute oder verknüpfen Sie sie mit einer anderen ID.
- Ein Teilnehmer ohne zurückgegebene Auswahlmöglichkeiten kann immer noch eine Voreinstellungsressource mit leeren Attributen haben. Fehlende `products` oder `roles` bedeuten nicht, dass die Voreinstellungsressource selbst fehlt.

#### Lernobjekttypen

Die Präferenz- und Kriteriumsantworten verfügen über feste primäre Ressourcentypen. Für die Lernobjektermittlung ist der primäre Typ `learningObject`, während `attributes.loType` einen Kurs, einen Lernpfad oder eine Zertifizierung unterscheidet:

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

Für einen Ignorieraufruf kopieren Sie den vollständig zurückgegebenen `id`, z. B. `learningProgram:4201`. Ersetzen Sie `learningObject` nicht als ID-Präfix. Die Ignorieren-Vorgänge akzeptieren die drei hier gezeigten Schulungstypen, nicht Arbeitshilfen.

## Ressourcenfeld und Beziehungsreferenz

### Nachschlagefelder für Produkte und Rollen

| JSON-Taste oder -Feld | Typ | Beschreibung und Verwendung |
| --- | --- | --- |
| data[].id | Zeichenfolge | Vollständige Kriterium-ID es von der entsprechenden Produkt- oder Rollen-GET abrufen |
| data[].type | Zeichenfolge | recommendationProduct oder recommendationRole; es zusammen mit id verwenden |
| data[].attributes.name | Zeichenfolge | Anzeigename des Kriteriums |
| data[].attributes.description | Zeichenfolge, sofern vorhanden | Kriterienbeschreibung |
| data[].attributes.imageUrl | Zeichenfolge, sofern vorhanden | URL des zurückgegebenen Bildes; Eine example.com URL in diesem Handbuch veranschaulicht |
| Niveaus | In der API-Referenz angezeigtes Array-Feld | Produkt-/Rollen-Suchantworten geben nicht die ausgewählte Stufe des Teilnehmers an. die Voreinstellungsressource für diese Informationen lesen |
| data[].relations.pages.data | Identifizierungen-Array, sofern vorhanden | Seitenverknüpfung mit zurückgegebenem Typ und zurückgegebener ID; keine unterstützte Erweiterung in diesen Vorgängen einbeziehen |
| links.self | Zeichenfolge | Die URL der aktuellen Ressourcenanforderung |

Erstellen Sie keine Stufenauswahl, indem Sie davon ausgehen, dass `levels` von einer Produkt- oder Rollensuche zurückgegeben wird. Verwenden Sie die zulässigen Ebenennamen und die Ebenenzuordnung des Kontos. Diese Zuordnung wird durch diese Nachschlagevorgänge nicht konfiguriert.

### Voreingestellte Lesefelder

| JSON-Taste | Typ | Beschreibung und Verwendung |
| --- | --- | --- |
| data.id | Zeichenfolge | Vollständige userRecommendationsPreferences-ID Kopieren Sie es in die bevorzugten POST-/PATCH-Körper |
| data.type | Zeichenfolge | userRecommendationsPreferences |
| data.attributes.products | Eingebettetes Objekt-Array, sofern vorhanden | Aktive Produktauswahl für den Teilnehmer |
| data.attributes.products[].id | Zeichenfolge | Produkt-ID von GET /recommendationProducts |
| data.attributes.products[].name | Zeichenfolge, sofern vorhanden | Anzeigename des ausgewählten Produkts |
| data.attributes.products[].levels | String-Array, sofern zutreffend | Eine effektive Voreinstellungsebene, wenn Produktebenen aktiviert sind |
| data.attributes.roles | Eingebettetes Objekt-Array, sofern vorhanden | Aktive Rollenauswahl für den Teilnehmer |
| data.attributes.roles[].id | Zeichenfolge | Role ID from GET /recommendationRoles |
| data.attributes.roles[].name | Zeichenfolge, sofern vorhanden | Anzeigename der ausgewählten Rolle |
| data.attributes.roles[].levels | String-Array, sofern zutreffend | Eine effektive Voreinstellungsebene, wenn Rollenebenen aktiviert sind |

Nur die zugehörige Familie verwendet Ebenen. Wenn diese Familie über eine Auswahl ohne gespeicherte Ebene verfügt, wird für den Voreinstellungslesevorgang `ADVANCED` verwendet. Eine Auswahl ist kein Beweis dafür, dass der Teilnehmer auf jede Schulung zugreifen kann, die mit diesem Kriterium verknüpft ist.

### Felder für Voreinstellungen

| JSON-Taste | Typ | POST | PATCH-Verwendung |
| --- | --- | --- | --- |
| data | Objekt | Erforderlich | Erforderlich |
| data.id | Zeichenfolge | Erforderlich; Verwenden Sie die Selbstvoreinstellung GET&#39;s data.id. | Erforderlich; die gleiche ID für Teilnehmer-Einstellungen verwenden |
| data.type | Zeichenfolge | Erforderlich; userRecommendationsPreferences | Erforderlich; userRecommendationsPreferences |
| data.attributes | Objekt | Geben Sie die aktivierten Kriterienfamilien an | Optionen zum Hinzufügen oder Aktualisieren angeben |
| data.attributes.products | Objekt-Array | Nicht leer, wenn Produktkriterien aktiviert sind | Ausgelassene/leere Produktauswahl bleibt unverändert |
| data.attributes.products[].id | Zeichenfolge | Erforderlich für jede Produktauswahl; Kopieren aus der Produktsuche | Erforderlich für jede gelieferte Produktauswahl |
| data.attributes.products[].levels | String-Array | Nur fakultativ, wenn die Mengen zu den Produkten gehören; höchstens ein Wert | Die angegebene Auswahl ohne Ebene löscht den gespeicherten Pegel. |
| data.attributes.roles | Objekt-Array | Nicht leer, wenn Rollenkriterien aktiviert sind | Ausgelassene/leere Rollenauswahl bleibt unverändert |
| data.attributes.roles[].id | Zeichenfolge | Erforderlich für jede Rollenauswahl; Kopieren aus der Rollensuche | Erforderlich für jede angegebene Rollenauswahl |
| data.attributes.roles[].levels | String-Array | Optional nur, wenn Ebenen zu Rollen gehören; höchstens ein Wert | Die angegebene Auswahl ohne Ebene löscht den gespeicherten Pegel. |

Senden Sie keine globalen Kriteriennamen, Beschreibungen, Bilder oder Seitenbeziehungen, um ihre Definitionen durch einen Voreinstellungsschreibvorgang zu ändern. Verwenden Sie nur die hier gezeigten Auswahlfelder. Diese Writes aktualisieren keine Kenntnisse oder Empfehlungsergebnisse.

## Endpunkt 1

**GET /recommendationProducts**

Laden Sie die Produkt- oder Themenkriterien für die Auswahl von Teilnehmervoreinstellungen. Verwenden Sie fokussierte ID-Nachschlagemöglichkeiten, um Metadaten für Kriterien zu lesen, die der Teilnehmer bereits ausgewählt hat.

**Teilnehmer:** Teilnehmer:read. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Kein Text.

### Voraussetzungen und Parameter

Für eine saubere Liste muss das Empfehlungserlebnis live sein und die Produktkriterien müssen aktiviert sein. Der Administrator ist Eigentümer der Empfehlungskonfiguration und der aktiven Werte. die Standardergebnisse des Teilnehmers hängen auch von der konfigurierten Sichtbarkeit, dem Katalogzugriff und den Schulungszuordnungen ab.

| Parameter | Speicherort und Typ | Erforderlich | Standardwerte oder zulässige Werte | Nutzung |
| --- | --- | --- | --- | --- |
| IDs | Query durch Kommas getrennte String-IDs | Nein | ausgelassen; max. 10 | Vollständige Empfehlungsprodukt-IDs aus den Daten dieses Endpunkts verwenden[].id; Rollen-IDs werden hier nicht akzeptiert |
| filter.showAllRecommendationsCriteria | Query Boolesche Wert | Nein | false; true oder false | Ohne IDs liest true alle aktiven Produktkriterien für das Konto, anstatt die Filterungen aus dem Teilnehmerkatalog anzuwenden. |
| fields[recommendationProduct] | Query durch Kommas getrennte Feldnamen | Nein | ausgelassen; id, name, description, imageUrl, pages, levels | Optionale Feldauswahl sie ist nicht in der API-Referenzparametertabelle dieses Vorgangs aufgeführt. |

Wenn ID vorhanden ist, werden die angeforderten Kriterien direkt ausgewählt. Der Parameter &quot;Alles anzeigen&quot; wird ignoriert. Eine explizite ID-Suche bleibt auf aktive Produktkriterien im Konto beschränkt, führt jedoch nicht den standardmäßigen Erkennungsschritt für die sichtbare ID aus. Beginnen Sie mit dem Clean-Aufruf, um die Produktverfügbarkeit zu überprüfen, anstatt IDs als Funktionskonfigurationsprüfung zu verwenden.

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**, gekürzte Antwort:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Lesen Sie die `data[index].id` der einzelnen Objekte und bestätigen Sie `data[index].type = recommendationProduct`. Verwenden Sie diese vollständige ID in einer Produktauswahl oder einer nachfolgenden Suche. Beschreibende Werte sind unter `attributes`.

### Fokussierte Suche und rein aktive Suche

IDs aus der Produktliste kopieren:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

Um Produktkriterien für aktive Konten ohne Teilnehmerkatalogdaten abzurufen, lassen Sie IDs aus und verwenden Sie den Parameter für öffentliche Filterungen:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

In der API-Referenzbeschreibung wird ein recommendationCriteria-Filter erwähnt. Für diesen Vorgang ist kein solcher zusätzlicher Parameter erforderlich. showAllRecommendationsCriteria direkt wie oben gezeigt verwenden. Es enthält keine inaktiven oder eingestellten Werte und gewährt keinen Zugriff auf Schulungen.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Es werden keine Seitenumbrüche, Sortierungen oder Einfügungserweiterungen unterstützt. Die 10-ID-Obergrenze ist ein Abfragestapellimit, nicht die maximale ungefilterte Sammlungsgröße.
- Fehlerhafte IDs werden zurückgewiesen. Gut geformte IDs, die fehlen, inaktiv oder von einem anderen Konto stammen, werden nicht in das Ergebnis aufgenommen. Eine Suche kann `data: []` mit 200 zurückgeben.
- Gehen Sie nicht davon aus, dass das Feld mit dem Modell der beworbenen Ebenen durch diese Suche ausgefüllt wird. Lesen Sie die ausgewählten Stufen aus den Teilnehmervoreinstellungen und verwenden Sie die Zuordnung der Kontoebene.
- Globale Produktdefinitionen werden in der Admin-App verwaltet. Voreinstellungen schreiben ausgewählte Produkte; können sie nicht umbenennen oder bearbeiten.
- Lesen Sie die optionale Seitenverknüpfung nur, wenn sie vorhanden ist. Bei einer Seitenbeziehung wird kein Include-Parameter hinzugefügt.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Ungültige Anmeldeinformationen oder Administratorkontext | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | Produktkriterien sind in einer sauberen Liste nicht verfügbar | [Suchkriterienfamilie deaktiviert](#disabled-lookup-criterion-family) |
| 400 | Fehlgeformte Produkt-IDs | [IDs für ungültige Nachschlagekriterien](#malformed-lookup-criterion-ids) |
| 400 | Mehr als 10 Abfrage-IDs | [Abfrage-ID-Limit](#query-id-limit) |
| 400 | Ungültige Feldauswahl | [Falscher Feldauswahlschlüssel](#incorrect-field-selector-key) und [Wert](#incorrect-field-selector-value) |
| 200 mit leeren Daten | Keine übereinstimmenden aktiven Kriterien in diesem Ergebnis | [Suche nach leeren Kriterien](#empty-criterion-lookup) |

Informationen zu Headerfehlern finden Sie unter [Nicht unterstützte Medientypen](#unsupported-media-types).

## Endpunkt 2

**GET /recommendationRoles**

Laden Sie die Geschäftsrollenkriterien für die Auswahl der Präferenzen des Teilnehmers. Eine Empfehlungsrolle kann in der Benutzeroberfläche umbenannt werden und ist keine ALM-Kontoberechtigungsrolle.

**Teilnehmer:** Teilnehmer:read. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Kein Text.

### Voraussetzungen und Parameter

Für eine klare Liste muss das Empfehlungserlebnis live sein und Rollenkriterien müssen aktiviert sein. Der Administrator steuert die aktivierte Familie, die aktiven Werte und die Sichtbarkeit der Teilnehmer. Autoren verwalten die relevanten Schulungszuordnungen.

| Parameter | Speicherort und Typ | Erforderlich | Standardwerte oder zulässige Werte | Nutzung |
| --- | --- | --- | --- | --- |
| IDs | Query durch Kommas getrennte String-IDs | Nein | ausgelassen; max. 10 | Vollständige recommendationRole-IDs aus den Daten dieses Endpunkts verwenden[].id; Produkt-IDs werden hier nicht akzeptiert |
| filter.showAllRecommendationsCriteria | Query Boolesche Wert | Nein | false; true oder false | Ohne IDs liest &quot;true&quot; alle aktiven Rollenkriterien für das Konto, anstatt die Filterungen aus dem Teilnehmerkatalog anzuwenden. |
| fields[recommendationRole] | Query durch Kommas getrennte Feldnamen | Nein | ausgelassen; id, name, description, imageUrl, pages, levels | Optionale Feldauswahl sie ist nicht in der API-Referenzparametertabelle dieses Vorgangs aufgeführt. |

Wenn &quot;ids&quot; vorhanden ist, wird der Parameter &quot;show-all&quot; ignoriert. Explizite Nachschlagemöglichkeiten beschränken die Ergebnisse weiterhin auf aktive Rollenkriterien im Konto, umgehen jedoch den standardmäßigen Erkennungsschritt &quot;Sichtbare ID&quot; und die entsprechende Prüfung auf Rollenaktivierung. Verwenden Sie einen Aufruf einer sauberen Liste, wenn Sie die Konfiguration überprüfen.

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**, gekürzte Antwort:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

Lesen Sie `data[index].id` und `data[index].type = recommendationRole`. Verwenden Sie diese IDs in `attributes.roles` für Voreinstellungsschreibvorgänge, nicht als Benutzerkontorollenzuweisungen.

### Fokussierte Suche und rein aktive Suche

Rollen-IDs aus der Rollenliste kopieren:

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

Verwenden Sie diese als separate Alternativen. Beim zweiten Aufruf werden IDs ausgelassen und aktive Kontorollenkriterien ohne Teilnehmerkatalogdaten abgerufen. Es ist kein zusätzlicher recommendationCriteria-Filter erforderlich, obwohl in der API-Referenzbeschreibung einer angegeben ist.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Es werden keine Seitenumbrüche, Sortierungen oder Einfügungserweiterungen unterstützt. Eine ungefilterte Sammlung ist keine Zehn-Datensatz-Seite.
- Fehlerhafte Rollen-IDs können nicht validiert werden. Gut geformte IDs für fehlende, inaktive oder kontoübergreifende IDs werden weggelassen, wodurch möglicherweise ein leeres 200-Array entsteht.
- Nachschlagemöglichkeiten geben nicht die ausgewählte Rollenebene des Teilnehmers an. Voreinstellungslesevorgänge übernehmen die ausgewählte Ebene, wenn Ebenen mit Rollen verknüpft sind.
- Wenn Ebenen zu Produkten gehören, hängen Sie keine Ebenen an die Rollenauswahl in der POST oder auf dem PATCH an.
- Eine ausgewählte Rolle gewährt keinen Zugriff auf Schulungen oder die Berechtigung, als Administrator, Autor oder ein anderer Benutzer zu fungieren.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Ungültige Anmeldeinformationen oder Administratorkontext | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | Rollenkriterien sind in einer sauberen Liste nicht verfügbar | [Suchkriterienfamilie deaktiviert](#disabled-lookup-criterion-family) |
| 400 | Falsch formatierte Rollen-IDs | [IDs für ungültige Nachschlagekriterien](#malformed-lookup-criterion-ids) |
| 400 | Mehr als 10 Abfrage-IDs | [Abfrage-ID-Limit](#query-id-limit) |
| 400 | Ungültige Feldauswahl | [Falscher Feldauswahlschlüssel](#incorrect-field-selector-key) und [Wert](#incorrect-field-selector-value) |
| 200 mit leeren Daten | Keine übereinstimmenden aktiven Kriterien in diesem Ergebnis | [Suche nach leeren Kriterien](#empty-criterion-lookup) |

Informationen zu Headerfehlern finden Sie unter [Nicht unterstützte Medientypen](#unsupported-media-types).

## Endpunkt 3

**GET /users/{userId}/recommendationPreferences**

Lesen Sie die aktuellen Produkt- und Rollenvoreinstellungen des angemeldeten Teilnehmers. Verwenden Sie diesen Anruf vor einer Ersatzeinstellung und um die unterstützten POST zu bestätigen.

**Teilnehmer:** Teilnehmer:read; nur sich selbst. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Kein Text.

### Voraussetzungen und Parameter

Die Empfehlungserfahrung muss live sein. Rufen Sie die Benutzer-ID des Anrufers mit demselben Teilnehmertoken ab:

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

Kurze Identitätsantwort:

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| Parameter | Speicherort und Typ | Erforderlich | Quell- oder zulässige Werte | Nutzung |
| --- | --- | --- | --- | --- |
| userId | Path Schnur | Ja | GET /user: data.id | Muss den eigenen Teilnehmer des Tokens identifizieren |
| fields[userRecommendationsPreferences] | Query durch Kommas getrennte Feldnamen | Nein | id, products, roles | Optionale Feldauswahl für die saubere Antwort auslassen |

Für diesen Endpunkt gibt es keine Leseberechtigung für einen beliebigen Benutzer. Ein Admin-Token kann die Voreinstellungen einer anderen Person nicht über diesen Pfad lesen.

### Anforderung und Antwort bereinigen

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200 OK**, gekürzte Antwort für ein Konto mit Ebenen, die Rollen zugeordnet sind:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Kopieren Sie `data.id` für die POST oder den PATCH desselben Teilnehmers. Der Pfad verwendet `89701`, während der Textkörper die zurückgegebene `userRecommendationPreferences:89701`-Identifizierung verwendet.

Wenn keine Auswahlmöglichkeiten zurückgegeben werden, kann die Voreinstellungsressource weiterhin vorhanden sein:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

Verwenden Sie diese GET, um die ID der Einstellungsressource vor dem ersten Schreiben des Teilnehmers abzurufen. Behandeln Sie leere Attribute nicht als fehlenden Benutzer oder als fehlende Voreinstellungsressource.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Dies ist ein einzelner Ressourcen-Lesevorgang ohne Paginierungs- oder Sortierparameter.
- Include-Erweiterung wird nicht unterstützt. Produkte und Rollen sind in `data.attributes.products` und `data.attributes.roles` eingebettet.
- Verwenden Sie für Beschreibungen oder Images ihre vollständigen IDs in separaten Produkt- oder Rollenaufrufen, wie in [der exemplarischen Vorgehensweise mit den verwandten GET](#include-support-and-related-information) erläutert.
- Es werden nur aktive Kriterien als Produkt- und Rollenauswahl zurückgegeben. Eine fehlende Auswahl darf nicht mit einer fehlenden globalen Definition gleichgesetzt werden.
- Eine gespeicherte Auswahl ohne Ebene wird als &quot;`ADVANCED`&quot; gelesen, wenn für diese Familie Ebenen aktiviert sind. Bei einer Familie ohne Ebenenzuordnung werden Ebenen ausgelassen.
- Diese Antwort listet keine ignorierten Schulungen auf und ist kein Feed für Empfehlungsergebnisse.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Ungültige Anmeldeinformationen oder Administratorkontext | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | userId unterscheidet sich vom Teilnehmer des Tokens | [Benutzer- und Voreinstellungs-IDs, die nur für Self-Service verfügbar sind](#self-only-user-and-preference-ids) |
| 400 | Die Empfehlungserfahrung ist nicht live | [Empfehlungsfunktion nicht live](#recommendation-feature-not-live) |
| 400 | Ungültige Feldauswahl | [Falscher Feldauswahlschlüssel](#incorrect-field-selector-key) und [Wert](#incorrect-field-selector-value) |
| 400 | Falsche Kopfzeile &quot;Akzeptieren&quot; | [Nicht unterstützte Medientypen](#unsupported-media-types) |

Eine vorhandene Selbstvoreinstellungsressource mit leeren Attributen ist ein erfolgreiches Lesen und kein Fehler, der in der Administrator- oder Autoren-Benutzeroberfläche repariert werden muss.

## Endpunkt 4

**POST /users/{userId}/recommendationPreferences**

Erstellen oder erstellen Sie die Produkt- und Rolleneinstellungen des Teilnehmers neu. **Dies ist ein Ersetzungsvorgang:** vorherige Produkt- und Rollenauswahl werden entfernt und durch den angegebenen Satz ersetzt.

**Teilnehmer:** Teilnehmer:write; nur sich selbst. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Erforderliches JSON. Verwenden Sie Teilnehmer :read auch für die ID-Erkennung und den Rücklesevorgang.

### Zu ersetzende Voraussetzungen und IDs

1. **Entwickler:** Verwenden Sie GET /user mit dem Teilnehmertoken, um die Benutzer-ID abzurufen. Lesen Sie GET /users/{userId}/recommendationPreferences und kopieren Sie die data.id-Datei für den Textkörper.
2. **Administrator:** Bestätigen Sie, dass die Empfehlungsfunktion live ist, und identifizieren Sie jede aktivierte Kriterienfamilie.
3. **Administrator:** Für das folgende Hauptbeispiel müssen sowohl Produkte als auch Rollen aktiviert sein, wobei Ebenen mit Rollen verknüpft sind.
4. **Entwickler:** Abrufen aktiver Produkt-IDs von GET /recommendationProducts und aktiver Rollen-IDs von GET /recommendationRoles. Ersetzen Sie alle Beispiel-IDs durch diese Kontowerte.
5. **Teilnehmer und Entwickler:** Überprüfen Sie die vorhandene Auswahl und die vorgeschlagene Ersetzung. Fügen Sie alle Produkt- und Rollenoptionen hinzu, die der Teilnehmer behalten möchte. jede aktivierte Familie benötigt mindestens eine Auswahl.

| Beispielwert | Durch ersetzen |
| --- | --- |
| Pfad: userId-89701 | GET /user: data.id für den angemeldeten Teilnehmer |
| Textkörper-BenutzerEmpfehlungVoreinstellungen:89701 | GET-Voreinstellungen: data.id für denselben Teilnehmer |
| recommendationProduct:2101 | Eine von GET /recommendationProducts zurückgegebene Produkt-ID |
| recommendationRole:3101 | Eine von GET /recommendationRoles zurückgegebene Rollen-ID |
| ZWISCHENVERSION | Die vorgesehene zulässige Rollenebene des Teilnehmers für ein Konto, für das Rollenebenen aktiviert sind |

Voreinstellungen überprüfen die angegebenen Produkt- und Rollen-IDs anhand aktiver Kontokriterien. Sie erstellen keine neuen Definitionen aus Namen oder IDs und gewähren keinen Zugriff auf die zugehörige Schulung.

### Parameter

| Parameter | Speicherort und Typ | Erforderlich | Nutzung |
| --- | --- | --- | --- |
| userId | Path Schnur | Ja | Die Benutzer-ID des Teilnehmers aus GET /user |
| body | body; JSON-Objekt | Ja | Datenwrapper mit der zurückgegebenen Voreinstellungs-ID type=userRecommendationsPreferences und den Attributen &quot;product/role choice&quot; |

Verwenden Sie den detaillierten [Anforderungsfeldverweis](#preference-request-fields). Im Zusammenfassungsmodell für API-Verweise sind nicht alle Voreinstellungsattribute aufgeführt. den vollständigen Datenwrapper und die unten aufgeführten Attribut-Arrays zu behalten.

### Methode, Pfad und kopierbarer Text

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

Ersetzen Sie die Beispiel-IDs, und bestätigen Sie die Voraussetzungen, bevor Sie diese JSON-Datei in das Feld &quot;Textkörper für Anforderungen&quot; einfügen:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

In diesem Beispiel werden die Auswahlen durch ein Produkt und eine Rolle auf der Ebene &quot;INTERMEDIATE&quot; ersetzt. Es ist keine Anweisung, diese Wahlmöglichkeiten an die vorhandene Menge anzuhängen.

### Erfolgreiche Antwort und Bestätigung

```http
HTTP/1.1 202 Accepted
```

**Kein Antworttext** vorhanden. Die API-Referenzliste enthält 200 für diesen Vorgang. Die erfolgreiche Antwort lautet 202 Accepted (Angenommen). Analysieren Sie keine aktualisierte Voreinstellungsressource aus dieser Antwort.

1. Rufen Sie GET /users/89701/recommendationPreferences über den Teilnehmer :read auf.
2. Vergleichen Sie zurückgegebene Produkt- und Rollen-IDs mit dem gewünschten Ersatz. Bei der Ersetzung ausgelassene Optionen werden nicht beibehalten.
3. Überprüfen Sie die zurückgegebene Stufe für die zugehörige Familie. Verwenden Sie separate Produkt- oder Rollen-Lookups für Beschreibungen und Bilder.

Beispielauswahlform nach dem Ersetzen, gekürzt:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### Stellen für andere Kontokonfigurationen

Verwenden Sie nur die Variante, die mit den aktivierten Familien und der Ebenenzuordnung des Kontos übereinstimmt. Jedes der folgenden JSON-Objekte ist ein **Ersetzungstext** und keine inkrementelle Aktualisierung. Die oben genannte Methode, die selbstständigen Berechtigungen, der Pfad, die Schritte zum Ersetzen der ID und das Verfahren zum Zurücklesen gelten für jede Variante.

#### Produkte nur mit Produktebenen

**Voraussetzungen:** Produktkriterien aktiviert, Rollenkriterien deaktiviert und mit Produkten verknüpfte Ebenen. Beziehen Sie die Produkt-ID von GET /recommendationProducts.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### Rollen nur mit Rollenebenen

**Voraussetzungen:** Rollenkriterien aktiviert, Produktkriterien deaktiviert und mit Rollen verknüpfte Ebenen. Rufen Sie die Rollen-ID von GET /recommendationRoles ab.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### Produkte und Rollen ohne Ebenen

**Voraussetzungen:** Beide Familien aktiviert; keine der beiden Familien verwendet Ebenen. Beziehen Sie beide IDs von ihren jeweiligen Nachschlageendpunkten.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### Produkte und Rollen mit Produktebenen

**Voraussetzungen:** Beide Familien aktiviert; Ebenen, die mit Produkten und nicht mit Rollen verknüpft sind. Beziehen Sie beide IDs von ihren jeweiligen Nachschlageendpunkten.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Für eine einzelne aktivierte Familie ohne Ebenen lassen Sie das Ebenen-Element aus dem Auswahlobjekt dieser Familie weg. Senden Sie keine deaktivierte Familie, um ein für eine andere Konfiguration geschriebenes Beispiel zu erfüllen.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Für diesen Schreibvorgang werden keine Parameter wie Seitenumbruch, Sortierung oder Einschließen unterstützt. Bei Read-back und Metadaten-Lookup handelt es sich um separate Anforderungen.
- Jede aktivierte Familie muss mindestens eine Wahlmöglichkeit in der POST haben. Ein leeres Array ist keine Möglichkeit, eine aktivierte Familie zu überspringen.
- Verwenden Sie einen einzelnen Eintrag pro Kriterium-ID. Höchstens eine Ebene wird akzeptiert, und nur auf der dazugehörigen Familie.
- Lassen Sie Namen, Beschreibungen, Bild-URLs und Seitenverknüpfungen aus dem Schreibtext heraus. Es handelt sich nicht um globale Definitionsupdates.
- Durch das Ersetzen der Voreinstellungen wird die Liste der empfohlenen Ignorieren des Teilnehmers nicht gelöscht oder die Einstellungen für Kontoempfehlungen werden nicht geändert.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Falsche Anmeldeinformationen oder effektive Rolle | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | Die Pfad- oder Textkörper-ID des Aufrufers ist nicht | [Benutzer- und Voreinstellungs-IDs, die nur für Self-Service verfügbar sind](#self-only-user-and-preference-ids) |
| 400 | Die Empfehlungserfahrung ist nicht live | [Empfehlungsfunktion nicht live](#recommendation-feature-not-live) |
| 400 | Eine aktivierte Familie fehlt in der POST | [POST erforderlich](#required-post-selections) |
| 400 | Eine bereitgestellte Familie ist deaktiviert. | [Die Payload-Kriterienfamilie wurde deaktiviert](#disabled-payload-criterion-family) |
| 400 | Stufen, die der falschen Familie zugeordnet sind | [Stufen für die falsche Familie](#levels-on-the-wrong-family) |
| 400 | Ungültige ausgewählte IDs | [Ungültige ausgewählte Produkt- oder Rollen-ID](#invalid-selected-product-or-role-ids) |
| 400 | Mehrere oder ungültige Pegelwerte | [Mehrere Ebenen](#multiple-levels-for-one-choice) und [ungültiger Ebenenwert](#invalid-level-value) |
| 400 | Widersprüchliche Einträge für eine ID | [Konflikte bei doppelten Auswahlmöglichkeiten](#conflicting-duplicate-choices) |
| 400 | Ungültiger Body Wrapper, Typen oder JSON. | [Fehlendes Datenobjekt &#x200B;](#missing-data-object), [Attributtyp &#x200B;](#incorrect-attribute-type) und [JSON-Text](#invalid-json-body) |

Informationen zu Inhaltstyp- und Ressourcentypfehlern finden Sie unter [Nicht unterstützte Medientypen](#unsupported-media-types) und [Nicht erkannter Präferenzressourcentyp](#unrecognized-preference-resource-type).

## Endpunkt 5

**PATCH /users/{userId}/recommendationPreferences**

Fügen Sie ausgewählte Produkte oder Rollen hinzu oder aktualisieren Sie sie, ohne die anderen Auswahlen des Teilnehmers zu ersetzen. Bestehende Einträge mit den angegebenen IDs werden aktualisiert. können neue aktive Kriterien hinzugefügt werden.

**Teilnehmer:** Teilnehmer:write; nur sich selbst. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Erforderliches JSON. Verwenden Sie Teilnehmer :read zur Erkennung und Bestätigung.

### Voraussetzungen und Parameter

1. **Entwickler:** Rufen Sie die Benutzer-ID des Aufrufers von GET /user und die Textkörper-Voreinstellungs-ID von den GET Self-Voreinstellungen ab.
2. **Administrator:** Bestätigen Sie, dass die Empfehlungsfunktion live ist und die Familie, die geändert wird, aktiviert ist.
3. **Admin:** Für das Hauptbeispiel sind Ebenen erforderlich, die Rollen zugeordnet sind.
4. **Entwickler:** Kopieren Sie recommendationRole:3101 aus GET /recommendationRoles und ersetzen Sie sie durch die beabsichtigte aktive Kontorollen-ID. Verwenden Sie die tatsächlich zurückgegebene Selbstvoreinstellungs-ID im Textkörper.
5. **Teilnehmer und Entwickler:** Überprüfen Sie die beabsichtigte Änderung. Fügen Sie eine explizite Ebene hinzu, wenn Sie eine zuvor ausgewählte Ebene beibehalten oder ändern.

| Parameter | Speicherort und Typ | Erforderlich | Nutzung |
| --- | --- | --- | --- |
| userId | Path Schnur | Ja | Aufruferidentität von GET /user |
| body | body; JSON-Objekt | Ja | Datenwrapper mit der Voreinstellungs-ID des Aufrufers, type=userRecommendationsPreferences, und den angegebenen Auswahlmöglichkeiten |

PATCH erfordert nicht, dass alle aktivierten Familien angegeben werden. Ein ausgelassenes oder leeres Produkt- oder Rollen-Array lässt die vorhandenen Auswahlmöglichkeiten dieser Familie unverändert.

### Methode, Pfad und kopierbarer Text

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Erforderliches Setup:** Rollen aktiviert; Ebenen, die mit Rollen verknüpft sind. Ersetzen Sie userId, die Voreinstellungs-ID und die Rollen-ID mithilfe der oben genannten Ermittlungsendpunkte.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

Dadurch wird die angegebene Rollenauswahl in ERWEITERT geändert. Andere Rollen und Produkte werden nicht durch Auslassung entfernt.

### Erfolgreiche Antwort und Bestätigung

```http
HTTP/1.1 202 Accepted
```

**Kein Antworttext** vorhanden. Die API-Referenzlisten 200; Die erfolgreiche Antwort lautet 202 Accepted (Angenommen).

1. Lesen Sie GET /users/89701/recommendationPreferences with learner:read.
2. Suchen Sie die aktualisierte Rolle anhand ihrer vollständigen ID unter data.attributes.roles.
3. Bestätigen Sie, dass die Stufe ERWEITERT ist, und vergleichen Sie die anderen Auswahlen mit den Voreinstellungen für die Vorabänderung.

gekürzter Rollenanteil der Rückleseantwort; andere Auswahlbereiche werden nicht angezeigt:

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### Beispiel für Produktaktualisierung

**Erforderliche Einrichtung:** Aktivierte Produkte und mit Produkten verknüpfte Ebenen. Dies ist eine alternative Konfiguration zum Beispiel auf Hauptrollenebene. recommendationProduct:2102 von GET /recommendationProducts; die Identität des Aufrufers und der Person mit Selbstpräferenz beibehalten.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

Bestätigen Sie die Stufe des ausgewählten Produkts über die GET-Selbsteinstellungen. Andere Produkt- und Rollenoptionen bleiben erhalten, sofern sie nicht explizit durch das DELETE entfernt werden.

### Ebene einer angegebenen Rolle als Standard festlegen

**Erforderliches Setup:** Aktivierte Rollen und mit Rollen verknüpfte Ebenen. Verwenden Sie diesen Textkörper nur, wenn der Teilnehmer die Standardstufe beabsichtigt, anstatt eine vorherige Stufe beizubehalten. Rufen Sie die Rollen-ID von GET /recommendationRoles und die Voreinstellungs-ID von GET self preferences ab.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Bei dieser Auswahl wird durch Weglassen von Levels der gespeicherte Level gelöscht. Eine Voreinstellung GET verwendet ERWEITERT , während Rollenebenen aktiviert sind. Die Rollenauswahl wird dadurch nicht entfernt. Um eine vorherige Ebene beizubehalten, senden Sie diesen zulässigen Wert explizit.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Auf dem PATCH werden keine Seitenumbrüche, Sortierungen oder Einfügungserweiterungen unterstützt.
- Bei leeren Familien-Arrays werden keine Auswahlmöglichkeiten gelöscht. Verwenden Sie zum Entfernen DELETE mit ausgewählten Kriterien-IDs.
- Die Ebene einer angegebenen Auswahl ist keine teilweise Aktualisierung von Unterfeldern: Durch das Auslassen von Ebenen wird eine gespeicherte Ebene nicht beibehalten.
- Es wird maximal eine zulässige Stufe pro bereitgestelltem Kriterium akzeptiert. Die Stufen müssen mit der Familienzuordnung des Kontos übereinstimmen.
- Verwenden Sie eindeutige Kriterium-IDs im Textkörper und senden Sie nur die Auswahlfelder, nicht globale Metadaten.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Falsche Anmeldeinformationen oder effektive Rolle | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | Die ID der Pfad- oder Textkörpervoreinstellung ist nicht die des Aufrufers. | [Benutzer- und Voreinstellungs-IDs, die nur für Self-Service verfügbar sind](#self-only-user-and-preference-ids) |
| 400 | Die Empfehlungserfahrung ist nicht live | [Empfehlungsfunktion nicht live](#recommendation-feature-not-live) |
| 400 | Eine bereitgestellte Familie ist deaktiviert. | [Die Payload-Kriterienfamilie wurde deaktiviert](#disabled-payload-criterion-family) |
| 400 | Stufen, die der falschen Familie zugeordnet sind | [Stufen für die falsche Familie](#levels-on-the-wrong-family) |
| 400 | Ungültige ausgewählte IDs | [Ungültige ausgewählte Produkt- oder Rollen-ID](#invalid-selected-product-or-role-ids) |
| 400 | Mehrere oder ungültige Ebenen | [Mehrere Ebenen](#multiple-levels-for-one-choice) und [ungültiger Ebenenwert](#invalid-level-value) |
| 400 | Widersprüchliche Auswahlmöglichkeiten bei Duplikaten | [Konflikte bei doppelten Auswahlmöglichkeiten](#conflicting-duplicate-choices) |
| 400 | Ungültiger Body Wrapper, Attributtyp oder JSON. | [Fehlende Daten](#missing-data-object), [Attributtyp](#incorrect-attribute-type) und [JSON-Text](#invalid-json-body) |

Die Regel für die POST der fehlenden aktivierten Familie gilt nicht für PATCH. Informationen zu Header- oder Ressourcentypfehlern finden Sie unter [Nicht unterstützte Medientypen](#unsupported-media-types) und [Nicht erkannter Präferenzressourcentyp](#unrecognized-preference-resource-type).

## Endpunkt 6

**DELETE /users/{userId}/recommendationPreferences**

Entfernen Sie ausgewählte Produkt- oder Rollenvoreinstellungen vom angemeldeten Teilnehmer. Dieser Vorgang entfernt persönliche Auswahlen, nicht die globalen Kriteriendefinitionen des Kontos.

**Teilnehmer:** Teilnehmer:write; nur sich selbst. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Kein Text. Die ID-Abfrage ist erforderlich.

### Voraussetzungen und Parameter

1. Rufen Sie die Benutzer-ID des Teilnehmers von GET /user mit demselben Teilnehmer-Token ab.
2. Lesen Sie GET /users/{userId}/recommendationPreferences , um zu ermitteln, welche Produkt- und Rollen-IDs entfernt werden sollen. Produkt-IDs stammen auch von GET /recommendationProducts; Rollen-IDs stammen von GET /recommendationRoles.
3. Bestätigen Sie, dass das Entfernen die beabsichtigte Aktion des Teilnehmers ist. Die Empfehlungserfahrung muss live sein.
4. Bereiten Sie maximal zehn vollständige Kriterien-IDs pro Anforderung vor. Verwenden Sie Teilnehmer:read, um das Ergebnis anschließend zu überprüfen.

| Parameter | Speicherort und Typ | Erforderlich | Nutzung |
| --- | --- | --- | --- |
| userId | Path Schnur | Ja | Benutzer-ID des Aufrufers aus GET /user |
| IDs | Query durch Kommas getrennte String-IDs | Ja | Produkt- oder Rollen-IDs aus den Voreinstellungen oder der Suche nach passenden Kriterien; höchstens 10; beide Typen können kombiniert werden |

Verwenden Sie die vollständigen Zeichenfolgen, einschließlich der Präfixe recommendationProduct und recommendationRole. Das Angeben von Namen, numerischen Suffixen oder der ID der Voreinstellungsressource ist kein Ersatz für Kriterium-IDs.

### Anfrage und Antwort

Ersetzen Sie die Beispiel-Benutzer-ID und die Kriterium-ID, bevor Sie diese unformatierte Anforderung verwenden:

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

**Kein Anforderungstext und kein Antworttext**. Die API-Referenzliste enthält 200 für diesen Vorgang. Bei erfolgreicher Entfernung wird 204 No Content zurückgegeben.

### Ergebnis bestätigen

1. Lesen Sie GET /users/89701/recommendationPreferences mithilfe von Teilnehmer:read.
2. Überprüfen Sie, ob die beabsichtigten Kriterium-IDs nicht mehr zu den zurückgegebenen Auswahlbereichen gehören.
3. Vergewissern Sie sich, dass andere Optionen, die der Teilnehmer beibehalten möchte, weiterhin vorhanden sind.

Wenn keine aktiven Optionen zurückgegeben werden, kann eine verkürzte Antwort wie folgt aussehen:

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

Die Voreinstellungsressource kann mit leeren Attributen vorhanden bleiben. Gehen Sie nicht davon aus, dass DELETE den Benutzer oder die globale Produkt- oder Rollenressource entfernt.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Es werden keine Seitenumbrüche, Sortierungen oder Einfügungserweiterungen unterstützt.
- Bei der Abfrage der erforderlichen IDs handelt es sich um eine Liste zum Entfernen ausgewählter Elemente, nicht um eine Seite oder einen Filter für eine zurückgegebene Auflistung.
- Durch das Löschen einer Kriterienpräferenz wird auch die Ebenenauswahl entfernt. Hier gibt es keinen ebenenspezifischen DELETE-Parameter.
- Das Entfernen einer bereits entfernten Auswahl kann mit 204 immer noch erfolgreich sein. Dieser Status weist nicht nach, dass ein globales Kriterium gelöscht wurde.
- Verwenden Sie keinen leeren ID-Wert, um die gesamte Voreinstellungsressource zu löschen. Rufen Sie die gewünschten Kriterien-IDs ab und senden Sie explizite Stapel.
- Dieser Aufruf löscht keine ignorierten Schulungen oder ändert die Konfiguration globaler Empfehlungen.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Falsche Anmeldeinformationen oder effektive Rolle | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | userId ist nicht der Teilnehmer des Anrufers. | [Benutzer- und Voreinstellungs-IDs, die nur für Self-Service verfügbar sind](#self-only-user-and-preference-ids) |
| 400 | Die Empfehlungserfahrung ist nicht live | [Empfehlungsfunktion nicht live](#recommendation-feature-not-live) |
| 400 | ID-Abfrage weggelassen | [Fehlende DELETE-IDs](#missing-delete-ids) |
| 400 | id enthält keine verwendbaren Werte | [Leere DELETE-IDs](#blank-delete-ids) |
| 400 | Ungültiges Produkt- oder Rollen-ID-Format | [Fehlerhafte DELETE-Kriterien-IDs](#malformed-delete-criterion-ids) |
| 400 | Mehr als 10 Abfrage-IDs | [Abfrage-ID-Limit](#query-id-limit) |

## Endpunkt 7

**POST /recommendationPreferences/learningObjects/{loId}/ignore**

Fügen Sie ein Lernobjekt zur Liste der empfohlenen Ignorierungen für angemeldete Teilnehmer hinzu. Verwenden Sie diese Option für die persönlichen Daten eines Teilnehmers. Sie sollten diesen Arbeitsablauf nicht empfehlen, nicht die Schulung aus dem Konto entfernen.

**Teilnehmer:** Teilnehmer:write; eigene Ignorierliste des Anrufers. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Kein Text.

### Voraussetzungen und Parameter

1. Verwenden Sie das Token des gewünschten Teilnehmers und ein Konto, auf dem die Empfehlungserfahrung live ist.
2. Wählen Sie eine vorhandene Testschulung aus, deren Ausschluss der Teilnehmer ändern möchte.
3. Rufen Sie die vollständige ID von GET /learningObjects mit dem entsprechenden Wert filter.loTypes ab. Verwenden Sie GET /learningObjects/{id}, um die ausgewählte Schulung zu überprüfen. Im Abschnitt [Benötigte IDs suchen](#find-the-ids-you-need) wird der Erkennungsaufruf für jeden akzeptierten Typ aufgelistet.
4. Die akzeptierten Typen sind Kurs, Lernprogramm und Zertifizierung. Reichen Sie keine Arbeitshilfe ein oder benennen Sie das API-ID-Präfix eines Lernpfads nicht um.

| Parameter | Speicherort und Typ | Erforderlich | Quelle und akzeptiertes Formular |
| --- | --- | --- | --- |
| loID | Path Schnur | Ja | Vollständige ID aus der Lernobjektermittlung/Details: course:4101, learningProgram:4201 oder certification:4301 |

Der Vorgang hat keinen userId-Parameter. Das Zugriffstoken bestimmt, wessen Ignorierliste geändert wird.

### Anfragen und Antworten ohne Text

Ersetzen Sie course:4101 durch die zurückgegebene ID des ausgewählten Kurses:

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

Senden Sie keine JSON-Nachricht. Die API-Referenzliste enthält 200 für diesen Vorgang. Die erfolgreiche Antwort ist **202 Akzeptiert ohne Text**.

Die Anforderung überprüft nur, ob die ID wohlgeformt ist, ob es sich bei dem Typ um einen Kurs, einen Lernpfad oder eine Zertifizierung (keine Arbeitshilfe) handelt und ob die Empfehlungskriterien für das Konto aktiviert sind. Andernfalls wird HTTP 400 zurückgegeben. **not** überprüft, ob die Schulung vorhanden ist. Eine ID, die zwar wohlgeformt, aber unbekannt ist, gibt ebenfalls den Wert 202 zurück. HTTP 202 bestätigt daher, dass die Anforderung akzeptiert wurde, nicht, dass die Schulung gefunden wurde.

Verwenden Sie für einen Lernpfad oder eine Zertifizierung seine eigene vollständige Identifizierung im selben Pfad, z. B. learningProgram:4201 oder certification:4301. Rufen Sie diese IDs von den entsprechenden Lernobjekterkennungsaufrufen ab, nicht indem Sie das Präfix einer Kurs-ID ändern.

### Bestätigen der Annahme und Überprüfen der Teilnehmererfahrung

1. Überprüfen Sie die 202-Antwort und behalten Sie die vollständige Lernobjekt-ID im Datensatz der Anwendung für die Aktion bei.
2. Um den Ausschluss zu überprüfen, fragen Sie die Lernobjekte desselben Teilnehmers mit `POST /learningObjects/query` und `filter.excludeIgnoredRecommendations=true` ab (siehe Handbuch für Katalog-APIs). Die Ignorierliste wird nur von dieser Abfrage und nur dann angewendet, wenn der Filter `true` ist. Der Standardwert ist `false`. Sie gilt für die Lernobjekttypen in `filter.loTypes` (Standard `course`) und wird übersprungen, wenn `ids` angegeben wird. `GET /learningObjects` wendet die Ignorierliste nicht an. Verwenden Sie sie daher nicht, um die Änderung zu bestätigen. Diese Anleitung dokumentiert keine Auswirkungen der Ignorierliste auf `GET /recommendations`.
3. Wenn der Teilnehmer später beschließt, den Ausschluss zu entfernen, verwenden Sie DELETE auf demselben Ignorierungspfad und derselben ID.

In dieser Achtvorgangsfamilie gibt es keine Operation zur GET der Ignorierungsliste. GET self preferences enthält Produkt- und Rollenoptionen, nicht ignorierte Lernobjekte.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Pro Aufruf wird ein Lernobjekt adressiert. Es gibt keine Abfrage, keinen Seitenumbruch, keine Sortierung oder keine Erweiterung der Stapelkennung.
- Durch den Vorgang wird nur der persönliche Ausschluss des Anrufers geändert. Es löscht oder löscht keinen Kurs, entfernt keine Registrierung und ändert den Katalogzugriff nicht.
- Durch das Hinzufügen eines vorhandenen Ignorieren-Eintrags wird kein zweiter Ausschluss für denselben Teilnehmer und dasselbe Lernobjekt erstellt.
- Verwenden Sie eine Lernobjekt-ID, die für das beabsichtigte Konto und den Arbeitsablauf mit den Teilnehmern zurückgegeben wird. Lesen Sie die Schulung, bevor Sie ihren Ausschluss ändern.
- Die Konfiguration globaler Kriterien und die Schulungszuordnungen verbleiben beim Administrator und Autor.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Falsche Anmeldeinformationen oder effektive Rolle | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | Fehlerhafte Lernobjekt-ID | [Ungültiges Lernobjekt-ID-Format &#x200B;](#invalid-learning-object-id-format) |
| 400 | Nicht unterstützter Typ, einschließlich jobAid | [Nicht unterstützter Lernobjekttyp](#unsupported-learning-object-type) |
| 400 | Die Empfehlungserfahrung ist nicht live | [Empfehlungsfunktion nicht live](#recommendation-feature-not-live) |

Keine Admin- oder Autor-Einstellung macht jobAid zu einem akzeptierten Typ für diese Ignoriervorgänge.

## Endpunkt 8

**DELETE /recommendationPreferences/learningObjects/{loId}/ignore**

Entfernen Sie ein Lernobjekt aus der Liste der empfohlenen Ignorierungen für den angemeldeten Teilnehmer. Dadurch wird der persönliche Ausschluss aufgehoben. es sich nicht um eine Schulungsveröffentlichung, eine Registrierung oder eine erzwungene Empfehlungsoperation handelt.

**Teilnehmer:** Teilnehmer:write; eigene Ignorierliste des Anrufers. **Administrator:** Nicht unterstützt. **Unterstützte Rate:** 15 Anforderungen pro Minute. **Anforderungstext:** Kein Text.

### Voraussetzungen und Parameter

1. Verwenden Sie das Token des gewünschten Teilnehmers in einem Konto, in dem die Empfehlungserfahrung live ist.
2. Verwenden Sie die vollständige Lernobjekt-ID, die für die frühere Ignorieren-Aktion erfasst wurde, erneut. Die Originalquelle ist GET /learningObjects oder GET /learningObjects/{id}; Der Abschnitt [Benötigte IDs suchen](#find-the-ids-you-need) enthält typspezifische Erkennungsaufrufe.
3. Bestätigen Sie, dass der Teilnehmer beabsichtigt, den Ausschluss zu entfernen. Die akzeptierten Typen bleiben Kurs, Lernprogramm und Zertifizierung.

| Parameter | Speicherort und Typ | Erforderlich | Nutzung |
| --- | --- | --- | --- |
| loID | Path Schnur | Ja | Vollständige Kurs-, Lernpfad- oder Zertifizierungs-ID, die von der Lernobjekterkennung/-details abgerufen und für die Ignorierungsaktion beibehalten wurde |

Es gibt keinen Parameter für den beliebigen Benutzer und keinen Anforderungstext.

### Anfragen und Antworten ohne Text

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

Die API-Referenzlisten 200; Die erfolgreiche Antwort ist **202 Akzeptiert ohne Text**. Verwechseln Sie diese Antwort nicht mit dem 204, das vom Preferences-DELETE zurückgegeben wird.

### Bestätigen der Annahme und Überprüfen der Teilnehmererfahrung

1. Überprüfen Sie die 202-Antwort auf die Anforderung mit der gewünschten vollständigen Lernobjekt-ID.
2. Aktualisieren Sie den Datensatz der Anwendung für die Ausschlussaktion dieses Teilnehmers.
3. Um das Ergebnis zu überprüfen, fragen Sie die Lernobjekte desselben Teilnehmers mit `POST /learningObjects/query` und `filter.excludeIgnoredRecommendations=true` ab. Andere Abfragefilter und die Sichtbarkeit des Teilnehmers gelten weiterhin. Die Aufhebung eines Ausschlusses zwingt die Schulung nicht in die Ergebnisse.

Es gibt keine zurückgegebene Ignorierlistenressource zum Analysieren. GET /users/{userId}/recommendationPreferences legt diesen Ausschlussstatus nicht zu.

### Seitenumbruch, Sortierung, Includes und Einschränkungen

- Es werden keine Parameter wie Seitenumbruch, Sortierung, Einschlussausweitung oder Stapel-IDs unterstützt.
- Das Entfernen eines bereits entfernten Ignorieren-Eintrags kann immer noch 202 Accepted (Angenommen) zurückgeben. Wenn Sie eine nicht vorhandene ID entfernen, wird ebenfalls 202 zurückgegeben.
- Die Anforderung ändert nicht die Produkt- oder Rollenauswahl des Teilnehmers, die globalen Kriterien, die Veröffentlichung von Schulungen oder die Registrierungen.
- Verwenden Sie dieselbe vollständige Identifizierung, die die ignorierte Schulung identifiziert hat. Ersetzen Sie keinen Titel oder ein numerisches Suffix.

### Fehler und Fehlerbehebung

| HTTP-Ergebnis | Bedingung | Fehlerbehebung |
| --- | --- | --- |
| 401 | Falsche Anmeldeinformationen oder effektive Rolle | [Anmeldeinformationen und effektive Rolle](#credentials-and-effective-role) |
| 400 | Fehlerhafte Lernobjekt-ID | [Ungültiges Lernobjekt-ID-Format &#x200B;](#invalid-learning-object-id-format) |
| 400 | Nicht unterstützter Typ, einschließlich jobAid | [Nicht unterstützter Lernobjekttyp](#unsupported-learning-object-type) |
| 400 | Die Empfehlungserfahrung ist nicht live | [Empfehlungsfunktion nicht live](#recommendation-feature-not-live) |

## Fehlerbehebung

Verwenden Sie zuerst den HTTP-Status, und lesen Sie dann die zurückgegebenen `title` und `source.info`, sofern vorhanden. Das generische Fehlermodell in der API-Referenz zeigt `meta.error` und `meta.detail` an. Validierungsantworten für diese Vorgänge verwenden Felder wie `status`, `title` und `source`. Zum Lesen der Diagnose ist keine `data`-Ressource oder ein universeller Fehlerwrapper erforderlich.

Es folgt ein **Antwortfragment**, kein vollständiger Fehlerrahmen:

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

Wenden Sie die sortierten Schritte auf die entsprechende Bedingung an. Korrigieren Sie Probleme mit dem Anforderungsformat in der Anwendung. Mit der Option &quot;Administrator, Autor oder Integrations-Admin-Benutzeroberfläche&quot; können Sie nur nach den Einstellungen suchen, die dieser Rolle gehören. Ein Autor kann Tokenberechtigungen, den selbstständigen Zugriff oder eine nicht unterstützte Identifizierung nicht überschreiben.

Nachrichten mit `[...]` zeigen eine variable Liste von Werten in der Diagnose an. Behalten Sie bei der Fehlerbehebung den tatsächlich zurückgegebenen Text bei. Die ungewöhnliche Schreibweise in einer zitierten Nachricht ist kein Nutzlastfeldname.

### Vollmachten und effektive Rolle

**HTTP:** 401. **Fehlertitel:** `Unauthorized Access` für Rollenkonflikt.

**Betrifft:** Alle acht Vorgänge.

1. Entwickler: Überprüfen Sie, ob die Autorisierung ein gültiges Teilnehmerzugriffstoken enthält und die Anforderung den zugewiesenen regionalen Host des Kontos verwendet.
2. Integrationsadministrator: Überprüfen Sie in Anwendungen die Lese- oder Schreibberechtigungen der Teilnehmer der Anwendung für diesen Vorgang. Eine Administratorzuweisung ist kein Ersatz für den Teilnehmerzugriff.
3. Entwickler- und Integrationsadministrator: Autorisieren Sie für den gewünschten Teilnehmer mit den erforderlichen Stipendien. Wenn Sie Teilnehmer in der API-Referenz auswählen, ändert sich die Dokumentationsansicht, nicht das Token.

**Benutzeroberflächeneigentümer und Überprüfen:** Integrationsadministrator > Anwendungen besitzt Anwendungsberechtigungen. Durch die Einstellungen des Administrator- oder Autorenkontos wird kein ungültiges Token repariert und die Regeln für die ausschließliche Verwendung werden nicht überschrieben.

### Autonome Benutzer- und Einstellungskennungen

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `User different from requested user Id`

**Betrifft:** Alle vier Voreinstellungsvorgänge; POST/PATCH überprüfen Sie auch die Textkörper-Voreinstellungs-ID.

1. Entwickler: Rufen Sie GET /user mit demselben Teilnehmertoken auf und verwenden Sie dessen data.id als userId im Pfad.
2. Entwickler: Rufen Sie GET self preferences auf, und kopieren Sie die Datei &quot;data.id&quot; in einen POST-/PATCH-Body. Verwenden Sie nicht die ID eines anderen Benutzers oder die reine Benutzer-ID als ID der Einstellungsressource.
3. Integrationsadministrator: Bestätigen Sie, welcher Teilnehmer die Anwendung autorisiert hat. Korrigieren Sie den Aufruferkontext, anstatt ein beliebiges Ziel unter einem Admin-Token weiterzuleiten.

**UI-Eigentümer und -Prüfung:** Integrations-Admin > Anwendungen ist die anwendbare Autorisierungsprüfung. Der Administrator/Autor kann die Bearbeitung eines anderen Teilnehmers durch diese Endpunkte nicht autorisieren.

### Empfehlungsfunktion nicht live

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**Betrifft:** Die Voreinstellungen für GET/DELETE verwenden die erste Nachricht. POST-/PATCH-Voreinstellungen und die Ignorierungsvorgänge verwenden den zweiten.

1. Administrator: Unterscheiden Sie in Recommendations zwischen abgeschlossener Konfiguration und &quot;Go live&quot;. Überprüfen Sie die Kontoeinrichtung und die Daten, bevor Sie eine endgültige Aktivierungsentscheidung treffen.
2. Admin- und Kundenreferenzen: Führen Sie bei Bedarf den dokumentierten Arbeitsablauf zur Vorbereitung von Empfehlungsdaten und zur Einrichtung des Kontos durch. Bitten Sie einen Autor nicht, den Status der Kontoaktivierung zu ändern.
3. Entwickler: Wiederholen Sie den entsprechenden sauberen Teilnehmer-GET, nachdem das Konto bereit ist, und bereiten Sie dann den Schreibvorgang mit den aktuellen IDs und den konfigurierten Familien vor.

**UI-Eigentümer und Überprüfung:** Admin > Recommendations besitzt Go Live. &quot;Go live&quot; ist dauerhaft. Es gibt kein API-Rollback über das Voreinstellungs-DELETE.

### Suchkriterienfamilie deaktiviert

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**Gilt für:** Produkt- oder Rollensuche ohne explizite IDs.

1. Administrator: Suchen Sie in Recommendations nach der Live-Funktion und dem aktivierten Produkt oder der aktivierten Rollenfamilie, die dem fehlerhaften Endpunkt entspricht.
2. Entwickler: Verwenden Sie die Suche nach einer aktivierten Familie. Fügen Sie keine IDs oder einen nicht dokumentierten Filter hinzu, nur um die Überprüfung der sauberen Konfiguration erfolgreich durchzuführen.
3. Administrator: Wenn die Familie für die Teilnehmererfahrung vorgesehen ist, überprüfen Sie die aktiven Werte und die Konfiguration, bevor Sie den Clean-Aufruf wiederholen.

**UI-Eigentümer und Überprüfung:** Admin > Recommendations-Steuerelemente aktiviert Familien und aktive Kriterien. Schulungszuordnungen für Autoren aktivieren keine deaktivierte Kontofamilie.

### Fehlerhafte Suchkriterium-IDs

**HTTP:** 400. **Fehlertitel:** `Incorrect field value`.

**Diagnosetext oder -wert:**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**Gilt für:** GET /recommendationProducts und GET /recommendationRoles mit IDs.

1. Entwickler: Lesen Sie die IDs aus der Datei &quot;data[].id&quot; des entsprechenden Nachschlageendpunkts. Bewahren Sie jede vollständige recommendationProduct- oder recommendationRole-Identifizierung als Zeichenfolge auf.
2. Entwickler: Kombinieren Sie Rollen-IDs nicht mit einer Produktsuche oder Produkt-IDs nicht mit einer Rollensuche. Entfernen Sie Namen, numerische Suffixe und falsch formatierte Werte.
3. Administrator: Wenn ein erwarteter Wert nicht wiedererkannt werden kann, überprüfen Sie seinen aktuellen Status in Recommendations. Dies ist unabhängig vom Korrigieren des ID-Formats.

**Benutzeroberflächeneigentümer und Überprüfung:** Der Entwickler behebt fehlerhafte Eingaben. &quot;Admin > Recommendations&quot; ist nur relevant, wenn das gewünschte Kriterium aktiviert ist. Keine Einstellung der Benutzeroberfläche ändert das akzeptierte Format der Identifizierung.

### Abfrage-ID-Grenzwert

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Max number of ids that can be passed at a time is 10`

**Gilt für:** Abfragen zu Produktsuche, Rollensuche und DELETE-IDs für Voreinstellungen.

1. Entwickler: Teilen Sie die IDs in Stapel mit maximal zehn durch Kommas getrennten Werten auf.
2. Entwickler: Entfernen leerer oder doppelter Werte vor dem Senden wiederholte Werte werden trotzdem auf die gesendete Abfragegrenze angerechnet.
3. Entwickler: Verarbeiten Sie den nächsten Stapel als separate Anforderung und halten Sie sich innerhalb der veröffentlichten Anforderungsrate. Fügen Sie keinen Seitenparameter hinzu, um die IDs zu vergrößern.

**UI-Eigentümer und -Überprüfung:** Keine Einstellung der Admin/Author-Benutzeroberfläche erhöht diese Abfragebeschränkung. Dies ist eine Anfragekorrektur, die dem Entwickler gehört.

### Erforderliche Auswahl der POST

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**Gilt nur für die POST der**-Voreinstellungen. Die obige Formulierung ist der Diagnosetext.

1. Administrator: Bestätigen Sie, welche Kriterienfamilien in Recommendations aktiviert sind.
2. Entwickler und Teilnehmer: Fügen Sie für jede aktivierte POST in der Ersatzfamilie mindestens eine beabsichtigte aktive Auswahl hinzu. Erhalten Sie Produkt-IDs von GET /recommendationProducts und Rollen-IDs von GET /recommendationRoles.
3. Entwickler: Verwenden Sie stattdessen PATCH, wenn die beabsichtigte Aktion darin besteht, ausgewählte Auswahlmöglichkeiten zu aktualisieren, ohne den gesamten Satz zu ersetzen. Ein leeres Array der aktivierten Familie in der POST darf nicht als optional behandelt werden.

**Der Eigentümer der Benutzeroberfläche und die Überprüfung:** Admin > Recommendations richtet aktivierte Familien ein. Der Entwickler korrigiert den Ersatzkörper. das globale Mindestmaß für die Produkteinrichtung des Kontos ist keine Voraussetzung für zwei Teilnehmeroptionen.

### Deaktivierte Nutzlastkriterienfamilie

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**Gilt für:** Voreinstellungsfamilie oder PATCH, wenn diese deaktivierte POST angegeben wird.

1. Administrator: Bestimmen Sie die aktivierte Produkt-/Rollenkonfiguration in Recommendations.
2. Entwickler: Entfernen Sie die deaktivierte Familie aus dem Textkörper und verwenden Sie das entsprechende konfigurationsspezifische Beispiel. Behalten Sie die erforderliche Auswahl von POST für die aktivierten Familien bei.
3. Administrator: Wenn eine andere Konfiguration beabsichtigt ist, überprüfen Sie zuerst die unterstützte Kontoeinrichtung. Bitten Sie den Autor nicht, eine Familie über eine Schulungszuordnung zu aktivieren.

**Benutzeroberflächeneigentümer und Überprüfung:** Admin > Recommendations besitzt die Familienkonfiguration. Der Entwickler darf keine deaktivierte Familie senden, nur weil sie in einem Beispiel für eine andere Konfiguration angezeigt wird.

### Ebenen auf der falschen Familie

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**Gilt für:** Voreinstellungs-POST/PATCH, wenn Ebenen für eine Familie bereitgestellt werden, die keine Ebenenzuordnung hat.

1. Administrator: Überprüfen Sie, ob in Recommendations Ebenen mit Produkten, Rollen oder keiner Ebene verknüpft sind.
2. Entwickler: Entfernen Sie Ebenen aus der nicht zugeordneten Familie. Wenn Ebenen aktiviert sind, senden Sie für jede angegebene Auswahl höchstens eine der Optionen BEGINNER, INTERMEDIATE oder ADVANCED.
3. Autor: Überprüfen Sie die Empfehlungszuordnungen der Schulung für die beabsichtigte Konfiguration, nachdem der Administrator die Zuordnung bestätigt hat. Dies autorisiert keine andere Nutzlastzuordnung.

**UI-Eigentümer und Überprüfung:** Administrator > Recommendations besitzt Ebenenzuordnung; Erstellen von Schulungseinstellungen und eigenen Schulungszuordnungen. Senden Sie keine Ebenen für beide Familien.

### Ungültige ausgewählte Produkt- oder Rollen-IDs

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**Gilt für:** Voreinstellungsauswahlen/PATCH, wenn die angegebenen POST nicht zu den aktuellen Kontokriterien gehören.

1. Entwickler: Entdecken Sie die IDs erneut über das entsprechende Produkt oder die entsprechende Rolle im GET mit dem Kontokontext des Teilnehmers. Wenn Sie die Option all-active verwenden, lassen Sie IDs aus, und verwenden Sie filter.showAllRecommendationsCriteria=true.
2. Administrator: Überprüfen Sie in Recommendations, ob jedes beabsichtigte Kriterium aktiv ist und nicht nur als inaktiver oder eingestellter Wert vorliegt. Neu hinzugefügte Werte nach go-live beginnen inaktiv.
3. Entwickler: Ersetzen Sie veraltete oder falsche Konto-IDs, behalten Sie die Selbstvoreinstellungs-ID aus der GET bei und senden Sie nur die beabsichtigte aktive Auswahl. Erstellen Sie keine ID aus einem Kriteriennamen.

**UI-Eigentümer und Überprüfung:** Admin > Recommendations besitzt aktive globale Werte. Bei Autorenschulungszuordnungen kann ein inaktives globales Kriterium nicht durch diesen Schreibvorgang ausgewählt werden.

### Mehrere Ebenen für eine Auswahl

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `More than one levels supplied : [...]`

**Gilt für:** POST/PATCH der Voreinstellung, wenn eine angegebene Auswahl mehr als eine Ebene aufweist.

1. Entwickler und Teilnehmer: Wählen Sie eine beabsichtigte Ebene für das Kriterium aus und senden Sie ein Array mit Ebenen für ein Element.
2. Administrator: Vergewissern Sie sich, dass Ebenen mit der Familie verknüpft sind, die geändert wird. Diese Einstellung erhöht nicht die Anzahl der Ebenen pro Präferenzauswahl.
3. Entwickler: Lesen Sie die Voreinstellung nach dem korrigierten Schreiben zurück, um die ausgewählte Kriterium-ID und den Level zu überprüfen.

**UI-Eigentümer und -Prüfung:** Admin > Recommendations ist die Prüfung der Ebenenzuordnung. Keine Einstellung der Administrator-/Autoren-Benutzeroberfläche macht ein mehrstufiges Voreinstellungsarray hier gültig.

### Ungültiger Pegelwert

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Invalid level supplied : [...]`

**Gilt für:** POST/PATCH der Voreinstellung, wenn ein angegebener Ebenenwert ungültig ist.

1. Entwickler: Verwenden Sie in einem Ebenen-Array den exakten Wert für BEGINNER, INTERMEDIATE oder ADVANCED, der zwischen Groß- und Kleinschreibung unterscheidet, und nicht eine Kamera bewogen Anzeigenbezeichnung oder eine benutzerdefinierte Bezeichnung.
2. Administrator: Überprüfen Sie, ob die Familie eine Ebenenzuordnung hat. Ebenen entfernen, wenn sie nicht für diese Familie konfiguriert sind.
3. Entwickler: Senden Sie den korrigierten Textkörper und bestätigen Sie die effektive Ebene durch GET Self Preferences.

**UI-Eigentümer und Überprüfung:** Admin > Recommendations besitzt Assoziation. Weder Admin noch Autor können ein beliebiges neues API-Level-Literal über eine umbenannte UI-Bezeichnung hinzufügen.

### Widersprüchliche Auswahlmöglichkeiten bei Duplikaten

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**Gilt für:** POST/PATCH der Voreinstellung mit widersprüchlichen Einträgen für dasselbe Kriterium.

1. Entwickler: Vergleichen Sie jede angegebene Kriterium-ID und behalten Sie ein Auswahlobjekt pro ID bei.
2. Entwickler und Teilnehmer: Lösen Sie vor dem Senden verschiedene Ebenen für dieselbe ID auf. Entfernen Sie beschreibende Metadaten aus dem Write; nur die Auswahl-ID und die entsprechende Ebene senden.
3. Entwickler: Erstellen Sie den beabsichtigten Ersatz- oder Aktualisierungstext neu und verwenden Sie dann eine Voreinstellungs-GET, um das Ergebnis zu bestätigen.

**UI-Eigentümer und -Prüfung:** Für doppelte Anforderungseinträge ist keine Änderung der Admin/Author-Benutzeroberfläche erforderlich. Der Entwickler und der Teilnehmer schließen die beabsichtigte Auswahl auf.

### Fehlendes Datenobjekt

**HTTP:** 400. **Fehlertitel:** `Data object missing`.

**Gilt für:** Voreinstellungs-POST/PATCH, wenn der erforderliche Datenwrapper fehlt.

1. Entwickler: Verwenden Sie das vollständige eigenständige JSON-Beispiel mit einem Datenobjekt der obersten Ebene, nicht nur Produkte/Rollen oder nur Attribute.
2. Entwickler: Fügen Sie ID, Typ und Attribute in Daten ein. Rufen Sie die Voreinstellungs-ID in den GET Self-Voreinstellungen ab und verwenden Sie type=userRecommendationsPreferences.
3. Entwickler: Bestätigen Sie, dass die Anforderung als JSON mit dem dokumentierten Inhaltstyp gesendet wird, und wiederholen Sie dann den korrigierten Textkörper.

**Benutzeroberflächeneigentümer und Überprüfung:** Durch keine Einstellung der Administrator-/Autor-Benutzeroberfläche wird ein fehlender JSON-Wrapper repariert. Dies ist eine vom Entwickler getragene Nutzlastkorrektur.

### Falscher Attributtyp

**HTTP:** 400. **Fehlertitel:** `Field Type incorrect`.

**Gilt für:** Voreinstellungsattribut/PATCH, wenn ein analysiertes POST-Attribut einen falschen Typ aufweist.

1. Entwickler: Benutzer- und Kriterium-IDs als Zeichenfolgen beibehalten Senden von Produkten/Rollen als Arrays ausgewählter Objekte und Ebenen als Zeichenfolgen-Array und nicht als Zeichenfolge auf skalarer Ebene.
2. Entwickler: Vergleichen Sie den Text mit dem Abschnitt [Präferenzanforderungsfelder](#preference-request-fields), und entfernen Sie die Nur-Antwort-Metadaten. Andere missgestaltete Körperformen können einen generischen Eingabefehler erzeugen. Führen Sie daher nicht die Diagnose nur mit einem Feldnamen durch.
3. Entwickler: Wiederholen Sie den korrigierten JSON-Text, und überprüfen Sie den zurückgegebenen HTTP-Status sowie die Diagnoseinformationen.

**Benutzeroberflächeneigentümer und Überprüfung:** Durch die Einstellung der Benutzeroberfläche für Administratoren/Autoren werden die JSON-Feldtypen nicht geändert. Der Entwickler korrigiert das Anforderungsformat.

### Ungültiger JSON-Text

**HTTP:** 400. **Fehlertitel:** `Invalid format supplied for attributes/body, please check your input payload`.

**Gilt für:** Unlesbares oder fehlerhaftes JSON für die POST/PATCH der Voreinstellung.

1. Entwickler: Verwende einen kompletten, pastösen Körper. Überprüfen Sie, ob doppelte Eigenschaftennamen und Zeichenfolgen, ausgeglichene Klammern/Klammern und keine nachgestellten Kommas vorhanden sind.
2. Entwickler: Überprüfen Sie Content-Type und dass der Textkörper JSON ist und kein in Anführungszeichen stehendes JSON-Dokument oder -Formularfeld.
3. Entwickler: Ersetzen Sie die Beispiel-IDs durch die zurückgegebenen Zeichenfolgen-IDs des Kontos, und senden Sie die korrigierte Anforderung.

**UI-Eigentümer und -Überprüfung:** Keine Änderung der Admin/Author-Benutzeroberfläche behebt die JSON-Syntax. Die Beteiligung des Integrations-Admins ist nur bei einem separaten Problem mit den Anmeldeinformationen oder der Berechtigung erforderlich.

### Fehlende DELETE-IDs

**HTTP:** 400. **Fehlertitel:** `Missing Parameter`.

**Diagnosetext oder -wert:**

- `ids`

**Gilt für:** Preference-DELETE, wenn die erforderliche ID-Abfrage fehlt.

1. Entwickler: Lesen Sie die aktuellen Voreinstellungen und identifizieren Sie die ausgewählten Produkt-/Rollen-IDs, die entfernt werden sollen.
2. Entwickler: Fügen Sie eine nicht leere ID-Abfrage mit maximal zehn durch Kommas getrennten Kriteriums-IDs hinzu.
3. Entwickler: Senden Sie keinen JSON-Text und bestätigen Sie die verbleibenden Auswahlmöglichkeiten mit den GET-Self-Voreinstellungen.

**UI-Eigentümer und -Prüfung:** Keine Einstellung der Admin/Author-Benutzeroberfläche ersetzt einen fehlenden Anforderungsparameter. Der Entwickler stellt die Abfrage bereit.

### Leere DELETE-IDs

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `No valid criteria Ids supplied!`

**Gilt für:** Preference-DELETE, wenn die Abfrage keine nicht leeren Kriterien-IDs enthält.

1. Entwickler: Senden Sie keinen leeren ID-Wert als Tastaturbefehl zum Löschen der Voreinstellungen.
2. Entwickler und Teilnehmer: Wählen Sie die gewünschten vorhandenen Optionen aus den GET-Selbsteinstellungen aus. Wenn keine Optionen zum Entfernen vorhanden sind, ist keine Entfernungsanforderung erforderlich.
3. Entwickler: Senden Sie explizite nicht leere IDs in Stapeln von maximal zehn und lesen Sie die Voreinstellungen zurück.

**UI-Eigentümer und -Prüfung:** Für leere Abfragewerte ist keine Änderung der Benutzeroberfläche für Administratoren/Autoren erforderlich. Der Entwickler bereitet eine eigentliche Anforderung zum ausgewählten Entfernen vor.

### Fehlgeformte DELETE-Kriterien-IDs

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Invalid criteria Ids supplied : [...]`

**Gilt für:** Preference-DELETE, wenn eine ID keine Identifizierung von Produkt- oder Rollenkriterium ist.

1. Entwickler: Kopieren Sie die vollständige Empfehlungs-Produkt- oder Empfehlungs-Rollen-IDs aus den Selbsteinstellungen oder der entsprechenden Suche.
2. Entwickler: Fügen Sie keine Benutzer-ID, Präferenzressourcen-ID, Lernobjekt-ID oder einen Kriteriennamen in diese Abfrage ein.
3. Entwickler: Senden Sie die korrigierten durch Kommas getrennten IDs ohne einen Anfragetext und überprüfen Sie die verbleibenden Optionen danach.

**Benutzeroberflächeneigentümer und Überprüfung:** Keine Einstellung der Administrator-/Autoren-Benutzeroberfläche ändert die Grammatik der Kriterium-ID. Verwenden Sie Admin > Recommendations nur, wenn ein beabsichtigter globaler Wert nicht wiedererkannt werden kann.

### Ungültiges Lernobjekt-ID-Format

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Either LO id is blank or not as per public api specification`

**Gilt für:** Beide ignorieren Vorgänge.

1. Entwickler: Rufen Sie die vollständige Lernobjekt-ID von GET /learningObjects mit dem entsprechenden Typfilter ab, und überprüfen Sie sie mit GET /learningObjects/{id}.
2. Entwickler: Verwenden Sie die zurückgegebene Kurs-, LearningProgram- oder Zertifizierungs-ID in loId. Verwenden Sie keinen Titel, keine reine Nummer oder kein geändertes Präfix.
3. Administrator und Autor: Wenn die beabsichtigte Schulung während der Erkennung nicht gefunden werden kann, überprüfen Sie den Katalogzugriff und die Veröffentlichung der Schulung. Bei diesen Überprüfungen wird keine fehlgeformte Zeichenfolge repariert. der Entwickler weiterhin die richtige zurückgegebene ID angibt.

**Benutzeroberflächeneigentümer und Überprüfung:** Der Entwickler korrigiert die ID-Formatierung. Der Administrator besitzt den Katalogzugriff. Der Autor ist Eigentümer der beabsichtigten Schulung und Veröffentlichung, ohne dass die Berechtigung überschrieben wird.

### Nicht unterstützter Lernobjekttyp

**HTTP:** 400. **Fehlertitel:** `Bad request. Check url, params and headers`.

**Diagnosetext oder -wert:**

- `Lo type supplied is not valid`

**Gilt für:** Beide ignorieren Vorgänge, einschließlich Anforderungen, die jobAid verwenden.

1. Entwickler: Wählen Sie einen Kurs, einen Lernpfad oder eine Zertifizierung für diesen unterstützten Ignorieren-Workflow aus.
2. Entwickler: Ermitteln Sie die entsprechende ID über GET /learningObjects mit dem expliziten filter.loTypes-Wert, und behalten Sie das zurückgegebene Präfix bei.
3. Administrator und Autor: Arbeitshilfen außerhalb dieses Ignorieren-Workflows lassen. Benennen Sie ihre IDs nicht um, und ändern Sie auch nicht die Kontoberechtigungen, damit der Endpunkt sie akzeptiert.

**Benutzeroberflächeneigentümer und Überprüfung:** Es ist keine Benutzeroberflächeneinstellung für Administratoren/Autoren vorhanden, die jobAid für diese beiden Vorgänge aktiviert.

### Falsche Feldauswahltaste

**HTTP:** 400. **Fehlertitel:** `Incorrect field key`.

**Betrifft:** Die drei GET-Vorgänge, wenn eine Feldauswahl einen ungültigen Ressourcenschlüssel verwendet.

1. Entwickler: Verwenden Sie die Felder[recommendationProduct], fields[recommendationRole] oder fields[userrecommendationPreferences] für den entsprechenden Lesevorgang.
2. Entwickler: Behalten Sie die exakte Schreibweise des Ressourcentyps bei, anstatt eine umbenannte UI-Kategorie oder einen pluralisierten Endpunktnamen.
3. Entwickler: Entfernen Sie den Selektor und erstellen Sie eine saubere GET, wenn die Feldauswahl nicht erforderlich ist.

**UI-Eigentümer und Überprüfung:** Keine Änderung der Admin/Author-Benutzeroberfläche korrigiert einen API-Ressourcenschlüssel. Dies ist eine Abfragekorrektur, die dem Entwickler gehört.

### Falscher Feldauswahlwert

**HTTP:** 400. **Fehlertitel:** `Incorrect field value`.

**Gilt für:** Die drei GET-Vorgänge, wenn ein angeforderter Feldname ungültig ist.

1. Entwickler: Verwenden Sie die Feldnamen, die für dieses Modell in der Parametertabelle des Endpunkts aufgeführt sind. Verwenden Sie keinen vollständigen Pfad &quot;data.attributes&quot; als Feldnamen.
2. Entwickler: Behalten Sie die ID des eingebetteten Kriteriums bei, wenn Sie eine nachfolgende Typ-ID-Übereinstimmung durchführen.
3. Entwickler: Lassen Sie die Feldauswahl für eine saubere Antwort bei der Diagnose fehlender Werte aus.

**UI-Eigentümer und -Prüfung:** Das Umbenennen von UI-Kriterien fügt kein neues API-Feld hinzu. Keine Administrator-/Autor-Einstellung repariert einen ungültigen Feldnamen.

### Nicht unterstützte Medientypen

**HTTP:** 400. **Fehlertitel:** `Unsupported Media Types`.

**Betrifft:** Anforderungen, deren Medienheader für den Vorgang nicht akzeptiert werden.

1. Entwickler: Verwenden Sie Akzeptieren: application/vnd.api+json;charset=UTF-8 für die Antwort.
2. Entwickler: Senden Sie als Voreinstellung &quot;POST/PATCH&quot; den JSON-Text mit dem Inhaltstyp: application/vnd.api+json;charset=UTF-8. Fügen Sie dem DELETE path-only ignore calls or preferences keinen JSON-Body hinzu.
3. Entwickler: Inspect Request-URL, Methode, Header und der eigentliche Text in der API-Referenz, mit geschwärzten Geheimnissen.

**Benutzeroberflächeneigentümer und Überprüfung:** Keine Benutzeroberflächeneinstellung für Administrator/Autor behebt Medienkopfzeilen. Der Entwickler korrigiert die HTTP-Anforderung. Der Integrationsadministrator überprüft Berechtigungen nur auf einen separaten Autorisierungsfehler.

### Seitenvalidierung bei nicht unterstütztem Seitenumbruch

**HTTP:** 400. **Fehlertitel:** `Page limit exceeded` für ein übermäßiges bereitgestelltes Limit; `Bad request. Check url, params and headers` für negative Seitenwerte.

**Diagnosetext oder -wert:**

- `10`&quot; für ein übermäßiges Seitenlimit.

**Gilt für:** Ein nicht unterstützter Seitenparameter kann die Validierung immer noch fehlschlagen. Diese Vorgänge führen nicht zu Seitenumbrüchen.

1. Entwickler: Entfernen Sie page[limit], page[offset], page[cursor], und sortieren Sie aus diesen acht Vorgängen, anstatt eine Seitengröße zu reduzieren und davon auszugehen, dass die Antwort ausgelagert ist.
2. Entwickler: Verwenden Sie höchstens zehn IDs für fokussierte Kriteriensuche oder zum Entfernen von Präferenzen. Befolgen Sie für die Erkennungsliste einer anderen API ihre eigenen Paginierungsregeln.
3. Entwickler: Erstellen Sie eine saubere Anforderung und überprüfen Sie das Ergebnis anhand der korrekten Liste oder des Umschlags für eine einzelne Ressource.

**Benutzeroberflächeneigentümer und -prüfung:** Keine Einstellung der Benutzeroberfläche für Administratoren/Autoren aktiviert die Paginierung in dieser Familie oder macht negative Seitenwerte gültig.

### Unbekannter Voreinstellungsressourcentyp

**HTTP:** 400. **Fehlertitel:** `Model path doesn't exist`.

**Gilt für:** Ein unbekannter data.type in einem Voreinstellungstext. Ein anderer registrierter Ressourcentyp kann stattdessen einen generischen Eingabefehler verursachen.

1. Entwickler: Verwenden Sie data.type=userRecommendationsPreferences mit genau dieser Schreibweise.
2. Entwickler: Kopieren Sie die Voreinstellungs-ID desselben Teilnehmers aus den GET-Selbstvoreinstellungen und behalten Sie Produkte/Rollen in data.attributes bei.
3. Entwickler: Ersetzen Sie eine für eine andere API-Familie vorbereitete Stelle durch das eigenständige Einstellungsbeispiel und versuchen Sie es dann mit der richtigen Teilnehmerberechtigung erneut.

**Benutzeroberflächeneigentümer und Überprüfung:** Mit der Einstellung &quot;Keine Administrator-/Autor-Benutzeroberfläche&quot; wird ein neuer Voreinstellungsressourcentyp hinzugefügt. Der Entwickler korrigiert den Körper.

### Allgemeiner Eingabefehler

**HTTP:** 400. **Fehlertitel:** `Generic Error. Check your input.`.

**Gilt für:** andere ungültige Eingabeformen oder Konvertierungen, die keine spezifischere Diagnose bieten.

1. Entwickler: Überprüfen Sie Methode, regionalen Host, Pfad-IDs, Abfragenamen und die erforderliche JSON-Daten-/ID-/Typstruktur anhand des Beispiels für diesen Vorgang.
2. Entwickler: Entfernen Sie nicht unterstützte Parameter und reine Antworttextfelder. Erstellen Sie den Textkörper mit den String-IDs und den dokumentierten Arrays neu.
3. Entwickler: Führen Sie die entsprechenden sauberen GET aus, um den Anrufer und die Kriterien zu überprüfen. Wenn Sie Hilfe benötigen, geben Sie die Methode/den Pfad, den Status und die geschwärzte Diagnose weiter, anstatt die Anmeldeinformationen oder eine vollständige Benutzerantwort zu erhalten.

**Benutzeroberflächeneigentümer und Überprüfung:** Der Entwickler korrigiert die Anforderungsform. Admin > Recommendations ist für die Kontokonfiguration relevant. Integrations-Admin > Anwendungen ist für ein separates Autorisierungsproblem relevant. Beides ist kein Ersatz für gültige Eingaben.

### Leere Kriteriensuche

**HTTP:** 200. **Ergebnis:** Eine leere erfolgreiche Sammlung; Es wird kein Fehlertitel erwartet.

**Die Antwortform:** `data` ist ein leeres Array.

**Gilt für:** Produkt- oder Rollensuche ohne zurückgegebene Kriterien.

1. Entwickler: Entfernen Sie IDs und Feldauswahl, um eine saubere Liste auszuprobieren. Bestätigen Sie den gleichen Teilnehmer-/Kontokontext, anstatt eine leere ID-Suche als globales Inventar zu interpretieren.
2. Administrator: Überprüfen Sie die Live-Funktion, die aktivierte Familie und die aktiven Werte in Recommendations. Überprüfen Sie bei standardmäßigen Teilnehmerdaten auch den Katalogzugriff des Teilnehmers.
3. Autor: Überprüfen Sie die Produkt- oder Rollenzuordnungen der gewünschten Schulung, wenn katalogverknüpfte Kriterien erwartet werden.
4. Entwickler: Verwenden Sie filter.showAllRecommendationsCriteria=true ohne IDs, wenn der Workflow aktive Kontokriterien anstelle des vom Teilnehmer gefilterten Standardsatzes benötigt. Halte eine fehlende Übereinstimmung ungelöst, anstatt Metadaten zu erfinden.

**UI-Eigentümer und Überprüfung:** Der Administrator besitzt die Empfehlungskonfiguration, die aktiven Werte und die Kataloge. Der Autor besitzt Schulungszuordnungen. Ein leeres 200-Array ist kein Problem im Tokenformat und weist nicht nach, dass kein globales Kriterium vorhanden ist.

## Wichtige Hinweise zur Verwendung

| Thema | Was Sie noch beachten sollten |
| --- | --- |
| Persönliche und globale Daten | Voreinstellungen ändern die Auswahl des Teilnehmers. Der Administrator verwaltet die globalen Produkt-/Rollenwerte und die Kontokonfiguration. |
| Rollen und OAuth-Zuschüsse | Eine Empfehlungsrolle ist eine Interessenkategorie, keine Kontorolle oder eine OAuth-Berechtigung |
| Sicherheit der POST | POST ersetzt das Produkt und den Rollensatz; alle Wahlmöglichkeiten einbeziehen, die bleiben sollen |
| PATCH-Sicherheit | Fehlende oder leere Arrays entfernen keine Auswahlmöglichkeiten. Ein ausgelassener Pegel in einer angegebenen Auswahl löscht den gespeicherten Pegel |
| Effektive Ebenen | Die gelesene Voreinstellung verwendet ERWEITERT für eine Auswahl ohne gespeicherte Ebene, wenn für diese Familie Ebenen aktiviert sind. |
| Löschung | Das DELETE &quot;Voreinstellungen&quot; benötigt explizite Kriterien-IDs. &quot;DELETE ignorieren&quot; benötigt eine Lernobjekt-ID. Weder die globalen Schulungs- noch die Kontokriterien werden gelöscht |
| Aktive Werte | neu hinzugefügte Kriterien nach inaktivem Go-Live-Start; Die Existenz in der Admin-Benutzeroberfläche allein reicht nicht aus |
| Leere Lesevorgänge | Fehlende, inaktive oder nicht im Gültigkeitsbereich befindliche Nachschlagekennungen können ausgelassen werden. Verwenden Sie kein leeres Ergebnis als Nachweis für die globale Löschung |
| Weitere Informationen | Produkte/Rollen sind eingebettete Voreinstellungsattribute. Lesen von Beschreibungen und Bildern durch separate Suchvorgänge, nicht einbeziehen |
| Fortsetzung | Diese acht Vorgänge verfügen weder über einen Seitenumbruch noch über eine Cursorschnittstelle. Von einer anderen API verwendete Cursor sind keine dauerhaften Synchronisations-Checkpoints |
| Erfolgsgremien | Voreinstellungs-POST/PATCH und beide Ignorieraktionen geben leer 202 zurück; Voreinstellungen-DELETE gibt leer zurück 204 |

Bevor Sie eine Änderung nach einem unsicheren Netzwerkergebnis wiederholen, überprüfen Sie den relevanten Status und den gewünschten Teilnehmer. Unterscheiden Sie klar zwischen dem Ersetzen von Auswahlmöglichkeiten, dem Entfernen von Auswahlmöglichkeiten und dem Entfernen eines Schulungsausschlusses.

## Häufige Workflows erstellen

### Einstellungsbildschirm für Teilnehmer einrichten

1. **Administrator und Autor:** Schließen Sie die Live-Einrichtung der Empfehlungen, die aktiven Kriterienwerte und die beabsichtigten Schulungszuordnungen ab.
2. **Integrations-Admin:** Registrieren Sie eine Anwendung mit den für diesen Workflow erforderlichen Lese- und Schreibberechtigungen für Teilnehmer.
3. **Entwickler:** Rufen Sie GET /user an und bewahren Sie die data.id des angemeldeten Teilnehmers für die userId auf.
4. **Entwickler:** Rufen Sie die GET-Selbstvoreinstellungen auf und behalten die data.id-ID für den Haupttext der POST bei, selbst wenn die aktuellen Attribute leer sind.
5. **Entwickler:** Laden Sie die Produkt- und Rollenlisten für die aktivierten Familien. Verwenden Sie die für Teilnehmer sichtbaren Standardlisten oder die dokumentierte Option für alle aktiven Teilnehmer, die für den Einstellungsbildschirm geeignet ist.
6. **Teilnehmer:** Wählen Sie Produkte, Rollen und eine zulässige Ebene für die zugehörige Familie aus.
7. **Entwickler:** Senden Sie den entsprechenden Ersatztext von Endpunkt 4 und vergleichen Sie die zurückgegebenen Auswahlmöglichkeiten über die GET-Selbsteinstellungen.

Lassen Sie API-Schlüssel und Ressourcentypen unverändert, wenn die Benutzeroberfläche Beschriftungen wie Themen oder Regionen verwendet. Kriterien-IDs aus ihren Listenantworten abrufen; sie nicht von Anzeigenamen ableiten.

### Eine Voreinstellung ändern, ohne andere Optionen zu verlieren

1. Lesen Sie die aktuelle Selbstvoreinstellungsressource und geben Sie an, welche Option durch die vollständige ID geändert werden soll.
2. Rufen Sie diese Kriterium-ID aus der entsprechenden Produkt- oder Rollenliste ab, wenn sie erneut erkannt werden muss.
3. Verwenden Sie das entsprechende PATCH-Beispiel. Lassen Sie nicht zugehörige Auswahlmöglichkeiten aus, anstatt eine Ersatz-POST zu senden.
4. Geben Sie die beabsichtigte effektive Stufe explizit in einer angegebenen niveaufähigen Auswahl an.
5. Lesen Sie die Voreinstellungsressource zurück und vergleichen Sie sowohl die geänderte Auswahl als auch die Optionen, die beibehalten werden sollen.

Ein leeres Familienarray auf PATCH ist kein Entfernungsbefehl. Verwenden Sie stattdessen den Arbeitsablauf zum ausgewählten Entfernen.

### Ausgewählte Auswahl in Stapeln entfernen

1. Lesen Sie die GET-Selbstvoreinstellungen und identifizieren Sie die Produkt-/Rollen-IDs, die der Teilnehmer entfernen möchte.
2. Verwenden Sie das DELETE &quot;Voreinstellungen&quot; mit maximal 10 vollständigen, durch Kommas getrennten IDs, wobei Produkt- und Rollen-IDs nur dann gemischt werden, wenn dies beabsichtigt ist.
3. Überprüfen Sie die leere 204-Erfolgsressource und lesen Sie die Voreinstellungsressource erneut.
4. Wenn Sie weitere Elemente entfernen möchten, erstellen Sie den nächsten expliziten Stapel aus den verbleibenden vorgesehenen IDs.
5. Beenden Sie den Vorgang, wenn die beabsichtigte Entfernung abgeschlossen ist. Senden Sie keine leere IDs-Abfrage, oder implementieren Sie keine Cursorschleife für diese Familie.

Dieser Arbeitsablauf entfernt persönliche Auswahlmöglichkeiten. Die Kriteriendefinitionen des Administrators bleiben getrennt.

### Eine Empfehlung ignorieren und den Ausschluss später entfernen

1. Wählen Sie die beabsichtigte vorhandene Schulung für den Teilnehmerworkflow aus und rufen Sie ihre ID im entsprechenden Lernobjekterkennungsaufruf im Abschnitt [Benötigte IDs suchen](#find-the-ids-you-need) ab.
2. Inspect führt die ausgewählte Schulung mit GET /learningObjects/{id} durch und behält den exakt zurückgegebenen ID- und Typkontext bei.
3. Fügen Sie den Ausschluss mit POST /recommendationPreferences/learningObjects/{loId}/ignore mithilfe des Teilnehmertokens und ohne Anforderungstext hinzu.
4. Überprüfen Sie die leere 202-Antwort. Führen Sie `POST /learningObjects/query` für denselben Teilnehmer mit `filter.excludeIgnoredRecommendations=true` aus, um den Ausschluss zu bestätigen.
5. Wenn der Teilnehmer den Ausschluss entfernt, verwenden Sie DELETE auf demselben Pfad und die vollständige ID, erneut ohne Text.

Der Aktionsdatensatz der Anwendung und die Benutzeroberfläche für Teilnehmer sind unabhängig vom GET für die Voreinstellungen. Diese GET legt keine Liste der ignorierten Schulungen. Das Entfernen eines Ausschlusses ist kein Befehl zum Veröffentlichen, Registrieren oder Erzwingen einer Empfehlung für die Schulung.

### Lesen umfangreicherer Voreinstellungsmetadaten

1. Beginnen Sie mit den GET-Voreinstellungen ohne Feldauswahl oder Einschließen.
2. Lesen Sie die eingebetteten Produkt- und Rollen-IDs unter data.attributes.
3. Gruppieren Sie die Produkt-IDs und Rollen-IDs getrennt in Stapeln von höchstens zehn.
4. Verwenden Sie GET /recommendationProducts?ids=... und GET /recommendationRoles?ids=... mit den tatsächlich kopierten IDs.
5. Ordnen Sie jede Auswahl dem erwarteten Ressourcentyp und ihrer vollständigen ID zu. Lesen Sie die Attribute des abgeglichenen Nachschlageobjekts nach seiner Beschreibung oder Bild-URL.
6. Lassen Sie eine fehlende Übereinstimmung ungelöst und überprüfen Sie die aktiven Kriterien mit dem Administrator, anstatt die Metadaten einer anderen Ressource nach Arrayposition anzuhängen.

Siehe [Support und zugehörige Informationen einschließen](#include-support-and-related-information) für vollständige Anforderung und JSON-Beispiele. Dies sind separate Leseaufrufe, keine verschachtelte Include-Erweiterung.

### Gewünschtes Niveau während der Bearbeitung beibehalten

1. Lesen Sie die aktuelle Auswahl der Präferenzen und deren effektive Ebene für die dem Konto zugeordnete Familie.
2. Bestätigen Sie die beabsichtigte Stufe des Teilnehmers, bevor Sie diese Auswahl ändern.
3. Senden Sie die Ebene explizit mit der angegebenen Auswahl, wenn die Beibehaltung beabsichtigt ist.
4. Verwenden Sie die PATCH-Variante nur für IDs nur, wenn der Teilnehmer die Standardstufe vorgibt.
5. Lesen Sie die Auswahl zurück und vergleichen Sie ihre Stufe. Verwechseln Sie das Löschen einer Ebene nicht mit dem Löschen der Kriterienauswahl.

## Vorbereitung für den Start

- **Administrator:** Bestätigen Sie die Live-Empfehlungserfahrung und die unterstützte Kontenumgebung. Treat Go live als permanente Kontoentscheidung nutzen.
- **Administrator:** Bestätigen Sie, dass Familien, aktive Werte und die Zuordnung auf Produkt-/Rollenebene aktiviert sind. Überprüfen Sie neu hinzugefügte inaktive Werte, bevor Sie sie im Teilnehmerauswahlfluss gelegt.
- **Autor:** Überprüfen Sie die vorgesehenen Schulungszuordnungen und die Veröffentlichung. **Admin** überprüft den relevanten Katalogzugriff.
- **Integrations-Admin:** Überprüfen Sie die Lese- und Schreibberechtigungen sowie die Autorisierung des Teilnehmers für den gewünschten Teilnehmer/das gewünschte Konto.
- **Entwickler:** Benutzer-IDs, Voreinstellungs-IDs, Produkt-IDs, Rollen-IDs und Lernobjekt-IDs müssen voneinander abgegrenzt sein. Rufen Sie sie von den Erkennungsendpunkten ab, die im Abschnitt [Benötigte IDs suchen](#find-the-ids-you-need) aufgeführt sind.
- **Entwickler:** Überlegen Sie, ob eine POST zum Austausch durchgeführt werden soll. Verwenden Sie PATCH für ausgewählte Änderungen und DELETE für ausgewählte Entfernungen.
- **Entwickler:** Behalten Sie die beabsichtigte effektive Ebene explizit bei, wenn Sie eine Auswahl mit aktivierter Ebene aktualisieren.
- **Entwickler:** Behandeln Sie leere 202- und 204-Erfolgsantworten, ohne JSON-Ressourcen zu erwarten. Verwenden Sie ggf. die separate Voreinstellung &quot;Read-back&quot;.
- **Entwickler:** Verwenden Sie höchstens zehn Abfrage-IDs und halten Sie sich innerhalb der veröffentlichten Rate. Fügen Sie keine nicht unterstützten Seitenumbrüche, Sortierungen oder Include-Parameter hinzu.
- **Entwickler:** Ordnen Sie zugehörige Metadaten nach Typ und ID zu, nicht nach Arrayindex, Name oder numerischem Suffix. Keine optionalen Felder bearbeiten, ohne Werte zu erstellen.
- **Entwickler- und Integrationsadministrator:** Halten Sie Token und persönliche Daten aus Protokollen, freigegebenen Curl-Ausgaben, Screenshots und Support-Beispielen fern. Verwenden Sie den zugewiesenen regionalen Host des Kontos.
- **Teilnehmer und Entwickler:** Üben Sie die beabsichtigten Arbeitsabläufe zum Ersetzen, Aktualisieren, Entfernen und Ignorieren mit Testdaten aus, bevor Sie sie mit Teilnehmerdaten verwenden.

## Häufig gestellte Fragen

**Kann ein Admin-Token die Empfehlungsvoreinstellungen eines Teilnehmers lesen oder ändern?**
Anzahl Alle acht Vorgänge in dieser Familie sind nur für Teilnehmer verfügbar. Voreingestellte Lese- und Schreibvorgänge sind selbstständig. ignorieren Vorgänge den eigenen Teilnehmer des Tokens verwenden. Der Administratorzugriff auf andere API-Familien autorisiert diese Aufrufe nicht.

**Ist eine Empfehlungsrolle mit einer ALM-Kontorolle identisch?**
Anzahl Eine Empfehlungsrolle ist eine konfigurierte Interessenkategorie, z. B. Data Analyst. Teilnehmer-, Administrator-, Autor- oder Integrations-Admin-Berechtigungen werden nicht zugewiesen und es handelt sich nicht um eine OAuth-Finanzhilfe.

**Wo erhalte ich die Einstellungskennung für die erste POST?**
Rufen Sie die userId des Aufrufers von GET /user ab und rufen Sie dann GET /users/{userId}/recommendationPreferences auf. Kopieren Sie data.id aus dieser Antwort. Die Voreinstellungsressource kann auch dann zurückgegeben werden, wenn keine Optionen vorhanden sind.

**Soll ich POST oder PATCH verwenden?**
Verwenden Sie POST für einen absichtlichen vollständigen Austausch der Produkt- und Rollenauswahl. Verwenden Sie PATCH, um angegebene Auswahlmöglichkeiten hinzuzufügen oder zu aktualisieren, während Sie unerwähnte Auswahlmöglichkeiten beibehalten. Verwenden Sie DELETE mit Kriterium-IDs, um ausgewählte Auswahlmöglichkeiten zu entfernen.

**Warum entfernt ein leeres Rollen- oder Produkt-Array keine Auswahlmöglichkeiten auf dem PATCH?**
Ein ausgelassenes oder leeres Familienarray lässt die vorhandenen Auswahlen dieser Familie unverändert. Die Entfernung erfolgt mit Voreinstellungs-DELETE und expliziten Kriterium-IDs. Eine leere aktivierte Familie in der POST führt stattdessen keine Überprüfung der erforderlichen Auswahl durch.

**Warum wurde eine Stufe in &quot;ERWEITERT&quot; geändert?**
Eine angegebene Auswahl ohne Level in PATCH löscht den gespeicherten Level. Wenn für diese Familie Ebenen aktiviert sind, verwendet die gelesene Voreinstellung &quot;ERWEITERT&quot; für eine Auswahl ohne gespeicherte Ebene. Senden Sie die gewünschte Ebene explizit, um sie beizubehalten.

**Kann ein ausgewähltes Kriterium mehrere Ebenen haben?**
Anzahl Es wird höchstens eine Stufe pro bereitgestelltem Kriterium akzeptiert. Die zulässigen Werte sind BEGINNER, INTERMEDIATE und ADVANCED, wobei die exakte Groß-/Kleinschreibung hier angezeigt wird.

**Können Produkte und Rollen über Ebenen in derselben Nutzlast verfügen?**
Anzahl Das Konto verknüpft Ebenen mit Produkten oder Rollen. Ebenen nur für die zugehörige Familie senden; Verwenden Sie die Konfiguration des Administrators, um die richtige Bodyvariante auszuwählen.

**Warum fehlt bei einer Suche ein Kriterium?**
Die zurückgegebene Liste hängt von aktiven Werten ab und bei der Standarderkennung von den Filterungen der Teilnehmer und dem Katalogkontext. Bei der Suche nach einer fokussierten ID werden fehlende, inaktive oder kontoübergreifende IDs ausgelassen. Der Administrator überprüft Recommendations und aktive Werte. der Autor die entsprechenden Schulungszuordnungen überprüft.

**Warum unterscheidet sich eine explizite ID-Suche von einer sauberen Liste?**
Explizite IDs wählen die angeforderten Kriterien für aktive Konten direkt aus, anstatt die standardmäßige Erkennung sichtbarer IDs zu verwenden. Der Parameter &quot;Alles einblenden&quot; wird bei IDs ignoriert. Verwenden Sie eine klare Liste, um die aktivierte Familie und die standardmäßigen Ergebnisse zu überprüfen, die für Teilnehmer sichtbar sind.

**Kann ein Teilnehmer Kriterien außerhalb der gefilterten Standardliste auswählen?**
Voreinstellungsschreibvorgänge verwenden aktive Kontokriterien. Die dokumentierte Option &quot;Alles anzeigen&quot; ohne IDs kann aktive Kontokriterien anstatt des standardmäßigen kataloggefilterten Satzes abrufen. Eine Kriterienauswahl gewährt nicht Zugriff auf jede zugehörige Schulung.

**In der Administrator-Benutzeroberfläche ist ein Wert vorhanden. Warum steht sie nicht zur Auswahl?**
Überprüfen Sie seinen aktiven Status, nicht nur seine Existenz. Neue Kriterienwerte nach Go-Live Start inaktiv hinzugefügt. Der Administrator verwaltet ihre Verfügbarkeit. Eine POST mit Voreinstellungen erstellt oder aktiviert keine globalen Werte.

**Warum wird &quot;Einschließen&quot; nicht unterstützt, wenn das Modell Beziehungen anzeigt?**
Include ist eine Endpunktfunktion und keine automatische Folge eines Modells mit Beziehungen. Keine dieser acht erweiterten Operationen enthält Pfade. Produkte und Rollen sind eingebettete Attribute in den Voreinstellungen. optionale Seiten sind Verknüpfungen in Suchantworten. Verwenden Sie separate Kriterienlesevorgänge für zusätzliche Metadaten.

**Kann ich einen Paginat für ein Produkt oder eine Rollenliste erstellen?**
Bei diesen Vorgängen werden keine Seitenumbruch- oder Sortierparameter unterstützt. Die 10-ID-Grenze gilt für fokussierte Abfragestapel, nicht für eine Seite der ungefilterten Auflistung. Importieren Sie kein Seitenverhalten aus einer anderen API-Familie.

**Zeigen die GET-Voreinstellungen ignorierte Trainings- oder Empfehlungsergebnisse an?**
Anzahl Es gibt die Auswahl von Produkten und Rollen mit den entsprechenden Ebenen zurück. Die Ignoriervorgänge geben keine Ignorierlistenressource zurück. Überprüfen Sie die Teilnehmerempfehlung separat, wenn Sie diesen Arbeitsablauf bewerten.

**Kann ich eine Arbeitshilfe mit diesen Endpunkten ignorieren?**
Anzahl Sie akzeptieren die Kurs-, Lernprogramm- und Zertifizierungs-IDs. Arbeitshilfen werden abgelehnt, und keine Admin/Autor-Einstellung macht jobAid hier zu einem akzeptierten Typ.

**Kann ich Produkte in Themen in meiner Benutzeroberfläche umbenennen?**
Ja, die Kriterienbeschriftungen des Kontos können in der Admin-Benutzeroberfläche umbenannt werden. Lassen Sie die API-Schlüssel &quot;Produkte/Rollen&quot;, die Ressourcentypen &quot;recommendationProduct/recommendationRole&quot; und die zurückgegebenen ID-Zeichenfolgen unverändert.

**Kann das DELETE &quot;Voreinstellungen&quot; rückgängig gemacht werden?**
Anzahl &quot;Go Live&quot; ist von Dauer. Das DELETE &quot;Voreinstellungen&quot; entfernt ausgewählte Teilnehmeroptionen. die Konfiguration der Kontoempfehlungen wird nicht zurückgesetzt.

**Warum verweist die API-Referenzliste auf 200, während ein Write 202 oder 204 zurückgibt?**
Verarbeiten Sie den erfolgreichen Status, der für den Vorgang in diesem Handbuch aufgeführt ist: Voreinstellungen POST/PATCH und beide Ignorieren-Aktionen geben leer zurück 202 Akzeptiert; preferences DELETE gibt leer zurück 204 Kein Inhalt. Lesen Sie die Voreinstellungen über GET zurück, anstatt eine JSON-Ressource in der Schreibantwort zu erwarten.

## Weitere Informationsquellen

| Ressource | Inhalt |
| --- | --- |
| [Adobe Learning Manager-Entwicklerhandbuch](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual) | Anwendungsregistrierung, OAuth-Berechtigungen, API-Konventionen und allgemeine Entwickler-Workflows |
| [Recommendations in Adobe Learning Manager](https://experienceleague.adobe.com/de/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | Einrichtung des Administrators, Datenvorbereitung, &quot;Go Live&quot;, Autorenzuordnungen und Workflows mit Teilnehmerempfehlungen |
| [Überblick über AI-basierte Empfehlungen](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/ai-based-recommendations) | Hintergrundinformationen zur Erfahrung mit AI-Empfehlungen; Verwenden Sie die entsprechende Kontokonfiguration für die kriterienbasierten Workflows in diesem Handbuch. |
| [US Swagger API-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/) | Wählen Sie Teilnehmer für diese acht Vorgänge aus. den Host in den USA nur für ein Konto verwenden, das dieser Region zugewiesen ist |
| [API-Verweis für EU-Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Regionale Rollenauswahl und Endpunktreferenz für ein EU-Konto |
| [API-Verweis für APAC-Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Regionale Rollenauswahl und Endpunktreferenz für ein APAC-Konto |
| [API-Referenz für France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Regionale Rollenauswahl und Endpunktreferenz für ein Frankreich-Konto |

Verwenden Sie immer den zugewiesenen regionalen Host des Kontos für Autorisierungen und Anfragen. Überprüfen Sie die Voraussetzungen für die aktivierten Familien, bevor Sie einen JSON-Body aus einer anderen Kontokonfiguration verwenden.
