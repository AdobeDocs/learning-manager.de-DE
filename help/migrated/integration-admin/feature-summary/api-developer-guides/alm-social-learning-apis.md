---
title: Adobe Learning Manager-APIs für soziales Lernen - Entwicklerhandbuch
description: Entwickeln Sie angemeldete Social-Learning-Erlebnisse mit Profilen, Foren, Beiträgen, Kommentaren und Antworten.
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 5%
---

# Adobe Learning Manager Social-Learning-APIs

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Antworten und Grenzwerte, die für jeden Vorgang in diesem Handbuch gelten**

- **Fehlerformat.** Eine API-Fehlerantwort enthält den HTTP-Status, eine `title` auf Englisch und eine `source.info`-Meldung mit den Details. Ein `code`-Feld wird nur für Fehler &quot;Objekt ist nicht vorhanden&quot; zurückgegeben. Übereinstimmung mit dem Status und `title`.
- **Unerwartete Fehler.** Ein unerwarteter serverseitiger Fehler gibt HTTP 400 mit dem Titel `Generic Error. Check your input.` zurück.
- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie die API erreicht.
- **Zu viele Anforderungen.** Die in der API-Referenz angezeigten Anforderungsraten sind informative Labels. Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Vorgänge ohne eigene Rate können ein Anforderungsbudget für jeden Benutzer und jede HTTP-Methode gemeinsam nutzen. Eine Anforderung, die den Grenzwert überschreitet, wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt, der nicht dem oben angegebenen Fehlerformat entspricht. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Verknüpfen Sie Teilnehmer und Diskussionen mit Adobe Learning Manager-APIs für soziales Lernen. Verwende Social-Profile, Boards, Beiträge, Kommentare und Antworten, um ein autorisiertes, angemeldetes Erlebnis aufzubauen.

Dieser Leitfaden deckt 46 Vorgänge ab. Beispiel für Anforderungs-IDs und -werte: vor dem Senden eines Schreibvorgangs durch Datensätze aus einem Testkonto ersetzen. Antwort-JSON wird abgekürzt, um die relevanten Schlüssel anzuzeigen, und ist keine Garantie dafür, dass jedes Attribut für jeden Aufrufer zurückgegeben wird.

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope)
2. [Vorgangsmatrix und Rollenmatrix](#matrix)
3. [Konto- und Integrationseinrichtung](#setup)
4. [Authentifizierung und regionale API-Referenz](#authentication)
5. [IDs, Nutzdaten, Seitenumbruch und Einschränkungen](#conventions)
6. [Ressourcenfeldreferenz](#fields)
7. [Exemplarische Vorgehensweisen](#includes)
- [Soziales Profil](#social-profile)
- [Board](#board)
- [Veröffentlichen](#post)
- [Kommentar](#comment)
- [Antwort](#reply)
- [Fehlerbehebung](#errors)
- [Workflows und FAQ](#workflows)

<a id="scope"></a>

## Umfang und Ressourcen-Map

Verwenden Sie diese APIs, um Teilnehmerprofile und Diskussionen in einem angemeldeten Social-Learning-Erlebnis zu verbinden. Der Leitfaden folgt dieser Reihenfolge: **Sozialprofil, Board, Beitrag, Kommentar, Antwort**. Ein Beitrag gehört einem Board, ein Kommentar gehört einem Beitrag und eine Antwort gehört einem Kommentar. Das Lesen eines sozialen Profils ist nützlich, um einen Teilnehmer zu präsentieren, aber es ist kein obligatorischer erster Aufruf für jeden Schreiben.

| API-Gruppe | Betrieb | Primäre Ressource | Typische Aufgabe |
| --- | --- | --- | --- |
| Sozialprofil | 6 | socialProfile | Aktivitätsstatistiken lesen und Personen folgen. |
| Steckplatte | 14 | Board, Benutzer, searchResult | Entdecken Sie Boards, verwalten Sie unterstützte Board-Details und finden Sie Personen in einem Board-Kontext. |
| Beitrag | 10 | Beitrag | Diskussionsinhalte, Fragen und Umfragen zu Publish. |
| Kommentar | 8 | Kommentar | Diskutieren Sie einen Beitrag und markieren Sie eine Frageantwort, wenn dies zulässig ist. |
| erwidern | 8 | erwidern | Setzen Sie einen Kommentar-Thread fort. |

Alle 46 Vorgänge sind APIs für den Teilnehmerkontext. Mit den Funktionen der administrativen Benutzeroberfläche werden sie nicht zu APIs im Administratorkontext. Bei den Ressourcentypen und Parameternamen wird zwischen Groß- und Kleinschreibung unterschieden.

<a id="matrix"></a>

## Vorgangsmatrix und Rollenmatrix

Jede folgende Zeile ist im Administratorkontext nicht verfügbar. Preise sind Anfragen pro Minute. OAuth-Finanzhilfen, die zusammen aufgeführt sind, werden für die Operation zusammen deklariert.

| # | Vorgang | Teilnehmer-OAuth-Zuschüsse | Admin-Kontext | Rate |
| --- | --- | --- | --- | --- |
| 1 | [GET /socialProfiles](#endpoint-1) | `learner:read` | Nicht verfügbar | 15 |
| 2 | [GET /socialProfiles/{id}](#endpoint-2) | `learner:read` | Nicht verfügbar | 15 |
| 3 | [GET /socialProfiles/{id}/follow](#endpoint-3) | `learner:read` | Nicht verfügbar | 15 |
| 4 | [GET /socialProfiles/{id}/followers](#endpoint-4) | `learner:read` | Nicht verfügbar | 15 |
| 5 | [POST /socialProfiles/{id}/followers](#endpoint-5) | `learner:write` | Nicht verfügbar | 15 |
| 6 | [DELETE /socialProfiles/{id}/followers](#endpoint-6) | `learner:write` | Nicht verfügbar | 15 |
| 7 | [GET /boards](#endpoint-7) | `learner:read` | Nicht verfügbar | 10 |
| 8 | [GET /boards/{id}](#endpoint-8) | `learner:read` | Nicht verfügbar | 15 |
| 9 | [POST /Boards](#endpoint-9) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 10 | [PATCH /boards/{id}](#endpoint-10) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 11 | [DELETE /boards/{id}](#endpoint-11) | `learner:write` | Nicht verfügbar | 15 |
| 12 | [POST /boards/{id}/favorite](#endpoint-12) | `learner:write` | Nicht verfügbar | 15 |
| 13 | [DELETE /boards/{id}/favorite](#endpoint-13) | `learner:write` | Nicht verfügbar | 15 |
| 14 | [GET /boards/{id}/moderators](#endpoint-14) | `learner:read` | Nicht verfügbar | 15 |
| 15 | [POST /boards/{id}/moderators](#endpoint-15) | `learner:write` | Nicht verfügbar | 15 |
| 16 | [GET /boards/{id}/users](#endpoint-16) | `learner:read` | Nicht verfügbar | 15 |
| 17 | [POST /boards/{id}/users](#endpoint-17) | `learner:write` | Nicht verfügbar | 15 |
| 18 | [POST /boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | Nicht verfügbar | 15 |
| 19 | [POST /boards/{id}/views](#endpoint-19) | `learner:write` | Nicht verfügbar | 15 |
| 20 | [GET /social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | Nicht verfügbar | 15 |
| 21 | [GET /boards/{id}/posts](#endpoint-21) | `learner:read` | Nicht verfügbar | 15 |
| 22 | [POST /boards/{id}/posts](#endpoint-22) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 23 | [GET /posts](#endpoint-23) | `learner:read` | Nicht verfügbar | 15 |
| 24 | [GET /posts/{id}](#endpoint-24) | `learner:read` | Nicht verfügbar | 15 |
| 25 | [PATCH /posts/{id}](#endpoint-25) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 26 | [DELETE /posts/{id}](#endpoint-26) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 27 | [POST /posts/{id}/pollvote](#endpoint-27) | `learner:write` | Nicht verfügbar | 15 |
| 28 | [POST /posts/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 29 | [POST /posts/{id}/vote](#endpoint-29) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 30 | [DELETE /posts/{id}/vote](#endpoint-30) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 31 | [GET /posts/{id}/comments](#endpoint-31) | `learner:read` | Nicht verfügbar | 15 |
| 32 | [POST /posts/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 33 | [GET /comments/{id}](#endpoint-33) | `learner:read` | Nicht verfügbar | 15 |
| 34 | [PATCH /comments/{id}](#endpoint-34) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 35 | [DELETE /comments/{id}](#endpoint-35) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 36 | [POST /comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 37 | [POST /comments/{id}/vote](#endpoint-37) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 38 | [DELETE /comments/{id}/vote](#endpoint-38) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 39 | [GET /comments/{id}/replies](#endpoint-39) | `learner:read` | Nicht verfügbar | 15 |
| 40 | [POST /comments/{id}/replies](#endpoint-40) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 41 | [GET /replies/{id}](#endpoint-41) | `learner:read` | Nicht verfügbar | 15 |
| 42 | [PATCH /replies/{id}](#endpoint-42) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 43 | [DELETE /replies/{id}](#endpoint-43) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 44 | [POST /replies/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 45 | [POST /replies/{id}/vote](#endpoint-45) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |
| 46 | [DELETE /replies/{id}/vote](#endpoint-46) | `learner:read`, `learner:write` | Nicht verfügbar | 15 |

### Berechtigungen auf Objektebene

Die OAuth-Zuwendungen in der obigen Tabelle entscheiden, ob Ihre Anwendung einen Vorgang aufrufen kann. Soziales Lernen überprüft dann den angemeldeten Teilnehmer mit dem Board, stellt die Anfrage, kommentiert sie oder antwortet darauf. Ein Teilnehmer, dessen Token über die richtige Grant-Berechtigung verfügt, kann weiterhin abgelehnt werden.

Ein Board ist für einen Teilnehmer sichtbar, wenn es aktiv ist und entweder der Teilnehmer sich in seiner Zielgruppe befindet oder der Teilnehmer Mitglied des privaten Boards ist. Einstellungen für spezielle Benutzer gewähren keine Private-Board-Mitgliedschaft.

| Objekt | Aktion und Betrieb | Wer ist zugelassen? | Hinweise |
| --- | --- | --- | --- |
| Board | Erstellen: [POST /Boards](#endpoint-9) | Ein Teilnehmer mit der Berechtigung zum Erstellen eines Boards | Das Konto legt dies unter **Berechtigungen zur Board-Erstellung** fest: alle Teilnehmer oder eine genehmigte Teilnehmergruppe. Der Ersteller ist der Anrufer. |
| Board | Gelesen: [GET /boards](#endpoint-7), [GET /boards/{id}](#endpoint-8) | Ein Teilnehmer, der das Board sehen kann | In Listen werden nur Boards zurückgegeben, die der Teilnehmer sehen kann. |
| Board | Bearbeiten oder löschen: [PATCH /boards/{id}](#endpoint-10), [DELETE /boards/{id}](#endpoint-11) | Ein Moderator des Boards | Ein normales Mitglied oder Zuschauer wird abgelehnt. |
| Board | Moderatoren hinzufügen: [POST /boards/{id}/moderators](#endpoint-15) | Ein Moderator des Boards | |
| Board | Benutzer hinzufügen: [POST /boards/{id}/users](#endpoint-17) | Ein Moderator des Boards, auf einem PRIVATE Board | Öffentliche und eingeschränkte Boards geben HTTP 400 zurück. |
| Board | Favoriten, Anzeigen und Berichten: [POST /boards/{id}/favorite](#endpoint-12), [DELETE /boards/{id}/favorite](#endpoint-13), [POST /boards/{id}/views](#endpoint-19), [POST /boards/{id}/reportAbuse](#endpoint-18) | Ein Teilnehmer, der das Board sehen kann | |
| Veröffentlichen | Gelesen: [GET /boards/{id}/posts](#endpoint-21), [GET /posts](#endpoint-23), [GET /posts/{id}](#endpoint-24) | Ein Teilnehmer, der das Board sehen kann | Ein einzelner Lesevorgang kann jedem dieser Teilnehmer einen aktiven, geplanten oder eingestellten Beitrag zurückgeben. Ein gelöschter Beitrag gibt HTTP 400 zurück. |
| Veröffentlichen | Erstellen: [POST /boards/{id}/posts](#endpoint-22) | Ein Teilnehmer, der Beiträge im Board veröffentlichen darf | Das `postingAllowed`-Attribut der Board-Ressource gibt einen Hinweis auf den Aufruferkontext. Der Eigentümer ist immer der Anrufer. |
| Veröffentlichen | Inhalte bearbeiten: [PATCH /posts/{id}](#endpoint-25) | Nur der Eigentümer des Beitrags | Ein Board-Moderator oder ein Administrator wird abgelehnt. |
| Veröffentlichen | Ändern Sie die Nadel: [PATCH /posts/{id}](#endpoint-25) mit einem anderen `isPinned`-Wert | Der Beitragsbesitzer, der auch Moderator des Boards oder Administrator ist | Nur die Nadel ändert sich in dieser Anforderung. |
| Veröffentlichen | Löschen: [DELETE /posts/{id}](#endpoint-26) | Der Eigentümer des Beitrags oder ein Moderator des Boards | |
| Veröffentlichen | Abstimmung, Bericht und Abstimmung: [POST /posts/{id}/vote](#endpoint-29), [DELETE /posts/{id}/vote](#endpoint-30), [POST /posts/{id}/reportAbuse](#endpoint-28), [POST /posts/{id}/pollvote](#endpoint-27) | Ein Teilnehmer, der das Board sehen kann | Eine Abstimmung oder ein Bericht benötigt einen aktiven Beitrag in einem aktiven Board. Für eine Abstimmungsabstimmung ist eine `optionId` erforderlich, die zur Abstimmung gehört. |
| Kommentar | Gelesen: [GET /posts/{id}/comments](#endpoint-31), [GET /comments/{id}](#endpoint-33) | Ein Teilnehmer, der das Board sehen kann | |
| Kommentar | Erstellen: [POST /posts/{id}/comments](#endpoint-32) | Ein Teilnehmer, der das Board sehen kann | Der Beitrag muss aktiv sein. |
| Kommentar | Text bearbeiten: [PATCH /comments/{id}](#endpoint-34) | Nur der Kommentarbesitzer | Ein Moderator, ein Administrator und der Eigentümer des Beitrags werden für eine Textbearbeitung abgelehnt. |
| Kommentar | Markieren Sie eine richtige Antwort oder heben Sie die Markierung auf: [PATCH /comments/{id}](#endpoint-34) mit `isCorrectAnswer` | Nur der Eigentümer des Fragenpostens | Ein Kommentator, der den Beitrag nicht besitzt, wird abgelehnt. Ein Beitrag eines anderen Typs gibt HTTP 400 `Post is not of type QUESTION` zurück. |
| Kommentar | Löschen: [DELETE /comments/{id}](#endpoint-35) | Der Kommentarbesitzer oder ein Moderator des Boards | |
| Kommentar | Abstimmung und Bericht: [POST /comments/{id}/vote](#endpoint-37), [DELETE /comments/{id}/vote](#endpoint-38), [POST /comments/{id}/reportAbuse](#endpoint-36) | Ein Teilnehmer, der das Board sehen kann | Der Kommentar, sein Beitrag und das Board müssen aktiv sein. |
| Antwort | Gelesen: [GET /comments/{id}/replies](#endpoint-39), [GET /replies/{id}](#endpoint-41) | Ein Teilnehmer, der das Board sehen kann | |
| Antwort | Erstellen: [POST /comments/{id}/replies](#endpoint-40) | Ein Teilnehmer, der das Board sehen kann | Der Kommentar muss aktiv sein. |
| Antwort | Bearbeiten: [PATCH /replies/{id}](#endpoint-42) | Nur der Antworteigentümer | Der Eigentümer des Beitrags, der Eigentümer des Kommentars, ein Moderator und ein Administrator werden abgelehnt. |
| Antwort | Löschen: [DELETE /replies/{id}](#endpoint-43) | Der Antworteigentümer oder ein Moderator des Boards | |
| Antwort | Abstimmung und Bericht: [POST /replies/{id}/vote](#endpoint-45), [DELETE /replies/{id}/vote](#endpoint-46), [POST /replies/{id}/reportAbuse](#endpoint-44) | Ein Teilnehmer, der das Board sehen kann | Die Antwort, ihr Beitrag und das Board müssen aktiv sein. |

Bei einer fehlgeschlagenen Eigentums-, Moderator- oder Sichtbarkeitsüberprüfung wird HTTP 401 mit dem Titel &quot;`Unauthorized Access`&quot; und nicht &quot;`source.info`&quot; zurückgegeben. Ein fehlendes oder inaktives Objekt gibt HTTP 400 mit einem Titel und `source.info` zurück. Siehe [Fehlerbehebung](#errors). Bearbeitungen sind nur der Eigentümer, sodass eine Inhaltsbearbeitung, die mit 401 fehlschlägt, nicht von einem Moderator- oder Administrator-Token behoben wird.

<a id="setup"></a>

## Konto- und Integrationseinrichtung

### Integrationsadministrator

1. Registrieren Sie eine Anwendung in der Integrationsadministrator-App mit den OAuth-Zuschüssen für Teilnehmer, die für ihre Vorgänge erforderlich sind.
2. Rufen Sie ein individuelles Zugriffstoken für den Teilnehmerkontext für den angemeldeten Benutzer ab. Verwenden Sie &quot;`learner:read`&quot; für Lesezugriffe und die Schreibzugriffe, die in jedem Vorgang aufgeführt sind.
3. Anwendungsgeheimnisse und administrative Anmeldedaten auf einem vertrauenswürdigen Backend aufbewahren. Ein `learner:write`-Vorgang benötigt möglicherweise auch `learner:read`, wenn die Anwendung eine Bestätigungs-GET ausführt.
4. Bestätigen Sie die Kontoregion und die genehmigte Zielgruppe, bevor Sie Profil-, Board- oder Benutzerdaten präsentieren.

### Administrator

1. Öffnen Sie **Soziales Lernen > Einstellungen** und aktivieren Sie Soziales Lernen für die gewünschte Grundgesamtheit. Für die erstmalige Einrichtung ist das Steuerelement &quot;Aktivieren&quot; auch auf der Seite Aktivität verfügbar.
2. Konfigurieren Sie den Umfang für interne Teilnehmer mithilfe der entsprechenden Benutzereigenschaft oder des aktiven Felds. Konfigurieren Sie den Umfang für externe Teilnehmer mithilfe des beabsichtigten externen Profils.
3. Überprüfen Sie **Board-Erstellungsberechtigungen**, bevor ein Teilnehmer ein Board erstellt. Wählen Sie alle Teilnehmer oder eine genehmigte Teilnehmergruppe gemäß der Kontorichtlinie aus.
4. Wählen Sie den entsprechenden Modus für die Kuration von Inhalten aus, und konfigurieren Sie Kenntnisse und SMEs für den unterstützten Workflow für die Kuration.
5. Konfigurieren Sie spezielle Benutzergruppen nur dann, wenn eine bereichsübergreifende Teilnahme vorgesehen ist. Einstellungen für spezielle Benutzer sind keine OAuth-Stipendien und gewähren keine Private-Board-Mitgliedschaft.
6. Bestätigen Sie, dass die von Boards verwendeten Kenntnisse aktiv sind und zum Konto gehören.

Die Admin-Hilfe beschreibt einen Propagierungszeitraum von bis zu 60 Minuten für relevante Änderungen des Umfangs, der Board-Erstellung und der Einstellungen für spezielle Benutzer. Verwenden Sie diese UI-Richtlinien nicht als garantierte Antwort oder Verarbeitungszeit für eine einzelne API-Anforderung.

API-Aufrufe für soziales Lernen überprüfen, ob Soziales Lernen für das Konto und den Anrufer aktiviert ist, bevor die Anforderungsparameter validiert werden. Wenn er nicht aktiviert ist, wird der Aufruf mit HTTP 401 und dem Titel &quot;`Unauthorized Access`&quot; ohne &quot;`source.info`&quot; abgelehnt. Die API behält ein aktiviertes Ergebnis für bis zu 30 Minuten pro Benutzer bei, sodass Aufrufe bis zu 30 Minuten weiterarbeiten können, nachdem Soziales Lernen deaktiviert wurde.

### Board-Teilnehmer und Autoren

Verwenden Sie die Social-Learning-Benutzeroberfläche, um das ausgewählte Board und seine aktuelle Zielgruppe zu überprüfen, bevor Sie es ändern. Die Freigabe von privaten Board-Benutzergruppen ist ein separater Arbeitsablauf für die administrative Benutzeroberfläche. Die Mitgliedschaftsstellen in diesem Leitfaden identifizieren einzelne Benutzer. Eine Autorenrolle allein gewährt kein Teilnehmertoken, keine Verwaltungsberechtigung oder keine Berechtigung zum Bearbeiten des Beitrags einer anderen Person.

Unterscheiden Sie bei Frageantworten den **Beitragsbesitzer** vom **Kommentarbesitzer**. Der Beitragsbesitzer steuert die Marke für die richtige Antwort. der Eigentümer des Kommentars steuert den Kommentarinhalt. Ein Board-Moderator oder ein Administrator ist kein Ersatz für diese Eigentümerprüfungen bei Inhalts-PATCH-Vorgängen.

<a id="authentication"></a>

## Authentifizierung, Regionen und Schreibsicherheit

Für diese Vorgänge sind ein angemeldeter Teilnehmer und ein OAuth-Token im Teilnehmerkontext erforderlich. **Bereiche sind OAuth-Zuwendungen, keine Kontorollen.** Ein `admin:read`- oder `admin:write`-Zuschuss ist keine Obermenge des Teilnehmerzugriffs. Wenn Sie eine Rolle in der API-Referenz auswählen, werden die angezeigten Vorgänge und nicht die Berechtigungen eines vorhandenen Tokens geändert.

<a id="api-reference"></a>

### Testen in der API-Referenz

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| EU | [Offener EU-Verweis](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [APAC-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| Frankreich | [Frankreich-Referenz öffnen](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Öffnen Sie die Referenz für die Region, die dem Konto zugewiesen ist. Verwenden Sie für Autorisierung und Anforderungen denselben Host.
2. Wählen Sie in **Rolle auswählen** **Teilnehmer** aus. Wenn Sie **Admin** auswählen, werden die hier beschriebenen Social-Learning-Vorgänge nicht bereitgestellt.
3. Wählen Sie **Autorisieren** und autorisieren Sie die Anwendung für den richtigen Teilnehmer und das richtige Konto.
4. Erweitern Sie die API-Gruppe und den Vorgang. Ersetzen Sie Beispiel-Pfad-IDs und Abfragewerte durch IDs aus dem Testkonto. Fügen Sie für einen JSON-Texteintrag sein separates JSON-Beispiel in das Textfeld ein.
5. Wählen Sie **Testen!**. Überprüfen Sie **Anforderungs-URL**, den generierten **Curl**-Wert sowie den Antwortstatus und den Text.
6. Schwärzen Sie Zugriffstoken, persönliche Daten, URLs signierter Medien und Anwendungsgeheimnisse, bevor Sie eine Ausgabe freigeben.

**Testen! Eine echte Anforderung wird gesendet.** Verwenden Sie ein Testkonto für die Board-Erstellung, Mitgliedschaftsänderungen, Beiträge, Kommentare, Antworten, Abstimmungen und Löschungen. Testen Sie nicht destruktive Änderungen an den Inhalten der Teilnehmerproduktion.

### Anforderungsheader

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Senden Sie bei einer Anfrage mit einer JSON-Instanz auch Folgendes:

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Alle unten aufgeführten Anforderungspfade beginnen mit /primeapi/v2. Stellen Sie ihnen den zugewiesenen API-Host des Kontos als Präfix voran. POST- und DELETE-Aktionen ohne Text dürfen nicht als nicht dokumentierte JSON-Body-Anforderungen umgeschrieben werden.

### Datenschutz und Recovery.

Verwenden Sie einen autorisierten Teilnehmerkontext pro angemeldeten Benutzer. Diese APIs sind kein anonymer oder gemeinsam genutzter Daten-Feed. Minimieren Sie die in der Anwendung angezeigten Profil- und Erwähnungsdaten und wandeln Sie kontoweite Social-Media-Rankings nicht in ein uneingeschränktes Benutzerverzeichnis um.

Bewahren Sie den beabsichtigten Vorgang und das Ziel vor einem Schreibvorgang auf. Überprüfen Sie nach einem Timeout oder einem Fehler das aktuelle Objekt oder die aktuelle Liste, bevor Sie es erneut versuchen. Insbesondere kann eine fehlgeschlagene Board-Erstellungsanforderung ein Board ohne die beabsichtigte Qualifikationszuordnung verlassen. Gehen Sie nicht von einem Rollback, einer Vermeidung von Duplikaten oder einem genau einmaligen Ergebnis aus.

<a id="conventions"></a>

## IDs, Nutzdaten, Seitenumbruch und Einschränkungen

<a id="ids"></a>

### Abrufen der richtigen IDs

| ID oder Wert | Herunterladen von | Verwenden Sie es für |
| --- | --- | --- |
| Aktuelle Benutzer-ID | `GET /user`: `data.id` | Selbstständige Anrufe in Social Media und Anruferidentifizierung. |
| Andere Benutzer-ID | `GET /users` oder `GET /users/{id}`: Benutzer `data.id` zurückgegeben | Befolge Ziele, Board-Mitglieder, Moderatoren und unterstützte Benutzerfilter. Die Teilnehmererkennung unterliegt weiterhin ihrer eigenen Sichtbarkeit. |
| Profilkennung für soziale Medien | `GET /socialProfiles` `data[].id` Es entspricht der Benutzer-ID. | `GET /socialProfiles/{id}`- und Folgelistenpfade. Ein Kontobenutzer verfügt nicht unbedingt über einen Sozialstatistikdatensatz. |
| Board-ID | `GET /boards` `data[].id` oder `POST /boards`: 3`data.id` | Board-Details, Mitgliedschaft, Beiträge, Favoriten, Berichte, Ansichten und Board-User-Suche. |
| Beitrags-ID | `GET /boards/{id}/posts` oder `GET /posts`: `data[].id` Erstellungsantwort `data.id` | Veröffentlichen Sie Details, Kommentare, Abstimmungen, Abstimmungen und Berichte. |
| Kommentar-ID | `GET /posts/{id}/comments` `data[].id` Erstellungsantwort `data.id` | Kommentar-Detail, Antworten, Kommentar-Stimmen und Kommentar-Berichte. |
| Antwort-ID | `GET /comments/{id}/replies` `data[].id` Erstellungsantwort `data.id` | Details beantworten, Abstimmungen beantworten und Berichte beantworten. Ersetzen Sie keine Kommentar-ID. |
| Kenntnisdefinitions-ID | `GET /skills` oder `GET /skills/{id}`: zurückgegebene Kenntnisse `data.id` | Board-Kompetenzverbände und filter.board.skills. Verwenden Sie aktive numerische IDs, nicht IDs auf Kenntnisebene oder zusammengesetzte Beispiel-IDs. |
| UmfrageoptionId | `GET /posts/{id}` Optionen in der JSON-Zeichenfolge unter `data.attributes.otherData` | `POST /posts/{id}/pollvote`. Verwenden Sie eine Option, die tatsächlich für diese Umfrage zurückgegeben wurde. |

`GET /user`, /users und /skills sind ID-Discovery-APIs außerhalb dieser fünf Gruppen. Ihre Leseberechtigung beträgt `learner:read` im Teilnehmerkontext oder `admin:read` im Administratorkontext. Ein Admin Discovery-Aufruf autorisiert keinen Social-Learning-Schreibvorgang. Verwenden Sie für die Erkennung und den nachfolgenden Vorgang dasselbe Konto und dieselbe Region.

Bewahren Sie IDs als Zeichenfolgen auf, genau wie zurückgegeben. Benutzer-, Board-, POST-, Kommentar- und Antwort-IDs identifizieren verschiedene Ressourcen, selbst wenn die Werte ähnlich aussehen. Teilen Sie keine ID, pluralisieren Sie keinen Typ, um einen Endpunkt zu erfinden, oder ersetzen Sie eine numerische ID durch eine UUID. In den Beispielen werden Platzhalter-IDs und -Namen verwendet. Sie müssen ersetzt werden, und es ist keine Beispiel-ID erforderlich, die den Erfolg garantiert.

### Nutzlastfamilien

Bei normalen Ressourcenschreibvorgängen wird ein Datenobjekt mit Typ, Attributen und unterstützten Beziehungen verwendet. Für Board-Mitglieder und Moderatoren wird stattdessen ein Datenarray von Identifizierungen verwendet. Die lesbaren Felder einer Ressource können nicht automatisch geschrieben werden.

Verwende minimale Körper. Zählungen, Zeitstempel, berechneter Abstimmungsstatus und mehrere andere Antwortfelder werden nicht bearbeitet. Auch wenn ein Feld ignoriert wird, spielt der richtige Typ immer noch eine Rolle. Eine Arbeits-ID wird bei der Erstellung nicht angegeben und muss mit dem Pfad auf dem PATCH übereinstimmen. Der URI bestimmt das übergeordnete Board, den Beitrag oder den Kommentar für eine untergeordnete Erstellung.

### Paginierung

Offset-Paged-Listen beginnen bei Seite[Offset]=0 und verwenden normalerweise Seite[Limit]=10. Das normale Maximum beträgt 10, sowohl mit als auch ohne Include. Verwenden eines positiven Seitenformats Eine Seite mit einem Format von null kann zu einer Fortsetzung führen, die nicht fortgesetzt wird.

Nur die Board-Benutzer-Suche verwendet in diesem Handbuch Seite[Cursor]. Verwenden Sie die zurückgegebenen Links.next Fortsetzung für dasselbe Konto, denselben Teilnehmer, dieselben Filter, denselben Inhalt und dieselbe Reihenfolge. Ein Cursor ist kein dauerhafter Synchronisations-Checkpoint, kein stabiler Snapshot oder kein genau einmal eingegebener Feed. Starten Sie einen neuen Scan, um eine spätere Synchronisierung durchzuführen, und schützen Sie sich vor wiederholten Fortsetzungen.

Das Ändern von Listen kann Duplikate, Auslassungen oder teilweise verfügbare zugehörige Daten ergeben. Verfolgt Ressourcen nach Typ und ID, nicht nach Arrayposition. Eine kurze Seite oder eine fehlende Beziehung ist kein universelles Löschsignal.

### Abfrage-ID-Stapel und -Raten

Die ID-Abfrage wird auf `GET /boards`, `GET /boards/{id}/posts`, `GET /posts/{id}/comments` und `GET /comments/{id}/replies` veröffentlicht. Senden Sie eine durch Kommas getrennte Liste mit höchstens 10 IDs. Der IDs-Modus kann die normale Verarbeitung der Seitengröße umgehen, umgeht jedoch nicht die Einschränkungen für das Konto oder den übergeordneten Pfad. Die 10-ID-Abfrageobergrenze definiert kein JSON-Mitgliedschafts-/Body-Limit.

`GET /boards` veröffentlicht 10 Anforderungen pro Minute. Jeder zweite Vorgang hier veröffentlicht 15 Anfragen pro Minute. Beschleunige Anrufe und vermeide Bursts. Verwenden Sie die für den Vorgang angegebene Rate, anstatt ein Limit aus einer anderen API-Familie zu kopieren.

### Beispiele für Paginierungsanforderungen und -antworten

#### Beispiel für Offset

Verwenden Sie absichtlich ein kleines Seitenformat von 2. Diese Dummy-Datensätze zeigen, wie eine Offset-Fortsetzung funktioniert, wenn eine ganze Seite zurückgegeben wird.

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

Folgen Sie links.next, ohne die Sortierung, den Filter, die Seitengröße, das Konto oder den Teilnehmerkontext zu ändern. Die angegebene URL gilt für ein US-Konto. den Host verwenden, der dem tatsächlichen Konto zugewiesen ist. Schützen Sie sich vor einer wiederholten Fortsetzung und verwenden Sie eine Versatzliste nicht erneut als dauerhaften inkrementellen Prüfpunkt.

#### Cursor-Beispiel

Für die Board-User-Suche starte ohne Cursor. Wenn die Antwort &quot;links.next&quot; bereitstellt, folgen Sie der zurückgegebenen URL oder verwenden Sie den Wert &quot;page[cursor]&quot; für denselben Abfragekontext erneut.

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-returns-cursor ist ein Platzhalter für eine undurchsichtige Fortsetzung, die vom Dienst zurückgegeben wird, kein gültiger Cursor zum Einfügen in eine Live-Anforderung. Leiten Sie keinen Cursor von einer Benutzer-ID ab, und decodieren Sie ihn auch nicht, um einen Synchronisierungs-Checkpoint zu erstellen. Starten Sie eine neue Suchsequenz, wenn sich der Abfrage-, Include- oder Teilnehmerkontext ändert.

<a id="fields"></a>

## Ressourcenfeld und Beziehungsreferenz

Listet Daten als Array auf. -Details ein Datenobjekt verwenden. Jede Ressource der obersten Ebene hat Typ und ID. Lesen Sie normale Werte aus Attributen. Die Beziehungsverknüpfung enthält nur den verknüpften Typ und die verknüpfte ID. eine autorisierte Einfügung oder ein Detail zu verwenden, das für das gesamte zugehörige Objekt gelesen wird. Die Attributpräsenz kann je nach Aufruferkontext und Datenverfügbarkeit unterschiedlich sein.

### Soziales Profil

| Exakte JSON-Taste | Typ | Verwenden/Schreibregel |
| --- | --- | --- |
| `data.id` | Zeichenfolge | Die Benutzer-ID. Verwenden Sie `GET /user`, `GET /users` oder `GET /socialProfiles` für die entsprechende ID. |
| `data.type` | Zeichenfolge | socialProfile. |
| `data.attributes.postCount` | Ganzzahl | Anzahl der zurückgegebenen Beiträge; nicht in diese Vorgänge schreibbar. |
| `data.attributes.commentCount` | Ganzzahl | Anzahl der zurückgegebenen Kommentare nicht schreibbar. |
| `data.attributes.followerCount` | Ganzzahl | Anzahl der zurückgegebenen Follower; follow/unfollow sind separate Aktionen. |
| `data.attributes.socialPoints` | Ganzzahl | Zurückgegebene soziale Punkte; filter.window konvertiert dies nicht in eine reine Fenstersumme. |
| `data.attributes.windowedStats.postCount` | Ganzzahl | Eingebettete Anzahl von Beiträgen für das ausgewählte allTime/7/14/30-Fenster der Liste. |
| `data.attributes.user` | Objekt | Eingebettete Benutzerattribute, nicht `relationships.user`. Im eingebetteten Objekt wird id nicht angegeben. `data.id` verwenden. |

### Board

| Exakte JSON-Taste | Typ | Verwenden/Schreibregel |
| --- | --- | --- |
| `data.attributes.name` | Zeichenfolge | Erforderlicher nicht leerer Name beim Erstellen und PATCH. |
| `data.attributes.description` | Zeichenfolge | einfache Beschreibung; einem unterstützten Schreibfeld. |
| `data.attributes.richTextdescription` | Zeichenfolge | Exakte veröffentlichte Rechtschreibung. Nicht leerer Rich-Text hat Vorrang für einen Beschreibungsschreibvorgang. |
| `data.attributes.visibility` | Zeichenfolge | ÖFFENTLICH, PRIVAT oder EINGESCHRÄNKT; zum Erstellen und PATCH erforderlich. |
| `data.attributes.state` | Zeichenfolge | Lifecycle-Status lesen. Verwenden Sie ACTIVE in Beispielen und DELETE zum Löschen. PATCH nicht DELETED/RETIRED. |
| `data.attributes.url` | Zeichenfolge | URL des zurückgegebenen Boards; sie nicht als ID- oder OAuth-Endpunkt verwenden. |
| `data.attributes.activityLevel` | Zeichenfolge | Rückgegebene Aktivitätsklassifizierung, keine beschreibbare Aktivitätsbewertung. |
| `data.attributes.dateCreated / dateUpdated` | Zeichenfolge | Angaben zum Rückgabedatum; keine beschreibbaren Zeitstempel. |
| `data.attributes.postCount / viewsCount / userCount` | Ganzzahl | zurückgegebene Zähler; keine direkten Bearbeitungen. &quot;Registrierung anzeigen&quot; ist eine separate Aktion. |
| `data.attributes.isFavorite` | Boolesche Wert | Favoritenmarkierung des Anrufers; Verwenden Sie statt PATCH die bevorzugte POST/das bevorzugte DELETE. |
| `data.attributes.postingAllowed` | Boolesche Wert | Zurückgegebene Anzeige des Aufruferkontexts, keine OAuth-Erlaubnis oder Inhaltseigentümerberechtigung. |
| `data.relationships.createdBy.data` | Bezeichner | type=user und creator id. Die Erstellung verwendet den Aufrufer. Hierbei handelt es sich nicht um ein Create-as-user-Steuerelement. |
| `data.relationships.skills.data[]` | Identifizierungen-Array | type=skill mit Kenntnisdefinitions-IDs von `GET /skills`. Unterstützte nicht leere Qualifikationsverknüpfung. |

### Veröffentlichen

| Exakte JSON-Taste | Typ | Verwenden/Schreibregel |
| --- | --- | --- |
| `data.attributes.text / richText` | Zeichenfolge | Content. Non-empty richText hat Vorrang; Nach dem PATCH mit ausgelassenem Text kann dieser gelöscht werden. |
| `data.attributes.postingType` | Zeichenfolge | STANDARD, FRAGE oder POLL für bereitgestellte Post Writes. |
| `data.attributes.state` | Zeichenfolge | Lifecycle-Status lesen; Der angegebene Status nach dem Schreiben akzeptiert ACTIVE. DELETE zum Löschen verwenden. |
| `data.attributes.otherData` | Zeichenfolge | Für POLL eine JSON-Zeichenfolge mit dem Optionen-Array. Kein direktes JSON-Attributarray. |
| `data.attributes.thumbnailUrl` | Zeichenfolge | Optionaler eingegebener Miniaturbildwert, wenn verwendet. |
| `data.attributes.isPinned` | Zeichenfolge | Zeichenfolgenform wie &quot;true&quot; oder &quot;false&quot;, kein JSON-boolescher Wert. |
| `data.attributes.isAnswered` | Boolesche Wert | Marke für zurückgegebene Antworten. false kann es auf der Eigentümer-PATCH löschen; true wählt keinen Antwortkommentar aus. |
| `data.attributes.isCurated` | Boolesche Wert | Zurückgegebene Kurationsinformationen, sofern vorhanden; keine direkte Bearbeitung. |
| `data.attributes.dateCreated / dateUpdated` | Zeichenfolge | Rückgabedaten; dateUpdated kann Aktivitäten enthalten. Zeitstempel sind nicht schreibbar. |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | Ganzzahl | zurückgegebene Zähler; Verwenden Sie die separaten unterstützten Aktionen. |
| `data.attributes.myVoteStatus` | Zeichenfolge | Informationen über die zurückgegebene Anruferabstimmung; kein Abstimmungsabfragewert oder beschreibbarer Abstimmungsbefehl. |
| `data.attributes.pollStats` | Zeichenfolge | zurückgegebene Umfragestatistiken, sofern vorhanden; nicht schreibbar. |
| `data.attributes.myPoll.optionId` | Ganzzahl | Eingebettete Anruferauswahl, sofern vorhanden; verwenden pollvote, um eine tatsächliche Option-ID einzureichen. |
| `data.attributes.myPoll.dateCreated` | Zeichenfolge | Zeitstempel der zurückgegebenen Auswahl; Hier wird keine eigenständige Abstimmungs-ID gelegt. |
| `data.attributes.resource` | Objekt | Eingebettete Ressourcenattribute. Es handelt sich nicht um eine `relationships.resource`-Verknüpfung. |
| `data.relationships.createdBy.data` | Bezeichner | Beitragsbesitzer: type=user und id. Die Inhalts-PATCH verwendet den Teilnehmerkontext dieses Eigentümers. |
| `data.relationships.parent.data` | Bezeichner | type=board und die eigentliche übergeordnete Board-ID. |
| `data.relationships.userMentions.data[]` | Identifizierungen-Array | Benutzerverknüpfung für Erwähnungen zurückgegeben. Nicht weitergeleitet als garantierte Erwähnung, die von diesen Stellen erstellt/bearbeitet wird. |

### Kommentar

| Exakte JSON-Taste | Typ | Verwenden/Schreibregel |
| --- | --- | --- |
| `data.attributes.text / richText` | Zeichenfolge | Inhalte kommentieren; non-empty richText hat Vorrang. Für die Inhaltsbearbeitung ist der Eigentümer des Kommentars erforderlich. |
| `data.attributes.otherData` | Zeichenfolge | Optionale zusätzliche Daten bei Verwendung. |
| `data.attributes.commentMarker` | Zeichenfolge | bei Verwendung der Inhaltspositionsmarke; keine Beitrag-/Kommentar-ID. |
| `data.attributes.isPinned` | Zeichenfolge | Wert der String-Nadel, kein JSON-boolean. |
| `data.attributes.isCorrectAnswer` | Boolesche Wert | Die Änderung erfordert den übergeordneten Besitzer des FRAGENPOSTS. |
| `data.attributes.state` | Zeichenfolge | Status des zurückgegebenen Lebenszyklus; nicht als Content-Write-Übergang weitergeleitet. |
| `data.attributes.dateCreated / dateUpdated` | Zeichenfolge | Zurückgegebene Zeitstempel; nicht schreibbar. |
| `data.attributes.upVote / downVote / replyCount` | Ganzzahl | zurückgegebene Zähler; keine direkten Bearbeitungen. |
| `data.attributes.myVoteStatus` | Zeichenfolge | Informationen über die zurückgegebene Anruferabstimmung; kein beschreibbares Abstimmungsattribut. |
| `data.attributes.resource` | Objekt | Eingebettete Ressourcenattribute, sofern vorhanden. |
| `data.relationships.createdBy.data` | Bezeichner | type=user und die Eigentümer-ID des Kommentars. |
| `data.relationships.parent.data` | Bezeichner | type=post und die übergeordnete POST-ID. |
| `data.relationships.userMentions.data[]` | Identifizierungen-Array | Link für zurückgegebene Benutzerhinweise; gewährt selbst keine Schreib-/Tag-Berechtigung. |

### Antwort

| Exakte JSON-Taste | Typ | Verwenden/Schreibregel |
| --- | --- | --- |
| `data.attributes.text / richText` | Zeichenfolge | Inhalte beantworten; non-empty richText hat Vorrang. Für das PATCH von Inhalten ist der Antworteigentümer erforderlich. |
| `data.attributes.otherData` | Zeichenfolge | Optionale zusätzliche Daten bei Verwendung. |
| `data.attributes.isPinned` | Zeichenfolge | Wert der String-Nadel, kein JSON-boolean. |
| `data.attributes.state` | Zeichenfolge | Status des zurückgegebenen Lebenszyklus; nicht als Content-Write-Übergang weitergeleitet. |
| `data.attributes.dateCreated / dateUpdated` | Zeichenfolge | Zurückgegebene Zeitstempel; nicht schreibbar. |
| `data.attributes.upVote / downVote` | Ganzzahl | zurückgegebene Zähler; Abstimmungsaktionen anstelle von Zählerauszügen verwenden. |
| `data.attributes.myVoteStatus` | Zeichenfolge | Informationen über die zurückgegebene Anruferabstimmung; kein Eingabebefehl. |
| `data.attributes.resource` | Objekt | Eingebettete Ressourcenattribute, sofern vorhanden. |
| `data.relationships.createdBy.data` | Bezeichner | type=user und die Antworteigentümer-ID. |
| `data.relationships.parent.data` | Bezeichner | type=comment und die übergeordnete Kommentar-ID. |
| `data.relationships.userMentions.data[]` | Identifizierungen-Array | Link für zurückgegebene Benutzerhinweise; keine garantierte Schreib-/Tag-Aktion. |

### Eingebettete Daten zu sozialen Ressourcen und Umfragen

| Exakte JSON-Taste | Typ | Verwenden/Schreibregel |
| --- | --- | --- |
| `attributes.resource.contentType` | Zeichenfolge | Ressourcentyp wurde zurückgegeben. Verwenden Sie den vom Konto unterstützten Arbeitsablauf für Inhalt/Upload, der für das Schreiben von Ressourcen vorgesehen ist. |
| `attributes.resource.data` | Zeichenfolge | Ressourcendaten oder URL. Eine angegebene Kommentar-/Antworterstellungsressource benötigt nicht leere Daten. |
| `attributes.resource.sourceUrl` | Zeichenfolge | Zurückgegebene Quell-URL, sofern vorhanden; nicht als normale Bearbeitung zur Ressourcenerstellung in diesen Content-Textkörpern weitergeleitet. |
| `attributes.resource.state` | Zeichenfolge | Der zurückgegebene Status kann die Verarbeitung/den Erfolg/den Fehler beschreiben. Es ist keine Garantie für die Bearbeitungszeit. |
| `attributes.resource.duration` | Ganzzahl | Zurückgegebene Dauer in Sekunden; nicht als Bearbeitung der Textkörperdauer weitergeleitet. |
| `attributes.resource.id` | Nicht vorhanden | Diese eingebetteten Antworten liefern keine Ressourcen-ID. Erfinden Sie keinen Ressourcen-ID-Filter aus diesem Objekt. |
| `attributes.myPoll` | Objekt | Eingebettete OptionId und dateCreated. Es ist kein ID/Typ-Wrapper oder `relationships.myPoll`-Verknüpfung erforderlich. |

### Erweiterungen für Benutzer, Kenntnisse und Stufen der Kenntnisse

Ein eingeschlossener Benutzer ist eine oberste type=user-Ressource mit eigener ID, eigenen Attributen und zulässigen Beziehungen. `attributes.user` eines sozialen Profils ist ein eingebettetes Attributobjekt, nicht derselbe Wrapper der obersten Ebene. Peer- und Selbstfelder können sich unterscheiden. Verwenden Sie die Namen-/Avatarfelder, die von der Anwendung benötigt werden, und geben Sie keine privaten Benutzerdetails an, nur weil sie in einer Liste freigegebener Felder angezeigt werden.

| Zugehörige Ressource | Zu lesende Feldtasten | Beziehungsschlüssel |
| --- | --- | --- |
| Benutzer | `attributes.name`, avatarUrl, bio, contentLocale, email, enrollOnClick, fields, gamificationEnabled, lastLoginDate, metadata, pointsEarned, pointsRefted, recommendedResolution, profile, roles, state, timeZoneCode, uiLocale, userType, userUniqueId; UUID-Feld binUserId wurde zurückgegeben | `relationships.account.data` und `relationships.manager.data` sind zulässig. Nicht jedes Feld oder jeder Manager-Link ist verfügbar. |
| skill | `attributes.name`, Beschreibung, Status | `relationships.levels.data[]` mit type=skillLevel und eigenen IDs. |
| skillLevel | `attributes.name`, Ebene (Zeichenfolge), maxCredits (Zahl), Typ vorhanden | `relationships.skill.data` optional `relationships.badge.data`, wenn zurückgegeben. |

Rufen Sie eine Manager-ID von `relationships.manager.data` oder `GET /user?include=manager` eines zurückgegebenen Benutzers ab, sofern zulässig, und verwenden Sie dann ein separat autorisiertes `GET /users/{id}`. Abrufen einer Konto-ID von `GET /user?include=account` oder Zurückgeben von `relationships.account.data`; es ist kein Ersatz für den regionalen Gastgeber oder ein Körperfeld bei diesen Operationen. Rufen Sie IDs der Kenntnisstufe von `GET /skills/{skillId}?include=levels` oder den Link der zurückgegebenen Kenntnisstufen ab. Wenn eine optionale Abzeichenverknüpfung für die Anzeige verwendet wird, rufen Sie ihre Abzeichen-ID von der zurückgegebenen Kenntnisstufe &quot;`relationships.badge.data`&quot; ab (z. B. über &quot;`GET /skills/{skillId}?include=levels`&quot;). Verwenden Sie dann eine separat autorisierte &quot;`GET /badges/{id}`&quot;. Ersetzen Sie keine Abzeichen-ID durch eine ID zur Definition von Board-Kenntnissen.

### Suchergebnis für Board-Benutzer

| Exakter Schlüssel | Bedeutung |
| --- | --- |
| `data[].type` / ID | Primäre searchResult-Ressourcenidentität. |
| `data[].attributes.name`, modelType, modelSubType, state, description | Zurückgegebene Such-/Anzeigeinformationen, wenn ausgefüllt. Diese Board-Benutzer-Suche ist keine Katalog- oder Kurssuche. |
| `data[].attributes.snippets[].snippet` / snippetType | Eingebetteter Snippettext und Anzeige des passenden Felds. Snippet-Text kann das Hervorheben von Markup beinhalten. |
| `data[].attributes.email` | Nicht als Suchergebnisattribut für Teilnehmer der obersten Ebene bei diesem Vorgang ausgefüllt. Ein Snippet ist kein uneingeschränkter E-Mail-Export. |
| `data[].relationships.model.data` | Der tatsächlich zugehörige Typ/die zugehörige ID. Die freigegebene Beziehung ist polymorph. Die unterstützte Erweiterung dieses Vorgangs richtet sich an Benutzer. |
| enthalten[] | damit zusammenhängende vollständige Ressourcen, sofern erforderlich und verfügbar; nach Typ und ID verknüpfen, nicht nach Suchergebnisposition. |

### Berichtstext und Fehlerinformationen

Berichtskörper für Beiträge, Kommentare und Antworten verwenden `data.type`=reportAbuse und `data.attributes.reason` als Zeichenfolge. Erfolgreiche Berichte geben keine Berichtsressource zurück. Das Board-Reporting ist eine körperlose Handlung. Lesen Sie für behandelte Anforderungsfehler die in [Fehlerbehebung](#errors) beschriebenen Standardstatus-/Titel-/Quelleninformationen und überprüfen Sie Code-/Fehler-ID nur, wenn diese vorhanden ist.

Unbekannte Attribute können ignoriert werden, während falsche Typen in erkannten Feldern weiterhin fehlschlagen können. Verwenden Sie die minimalen Endpunktkörper und bestätigen Sie die gewünschten Werte nach jedem Schreiben. fügen Sie keine vollständige Antwort in PATCH ein.

<a id="includes"></a>

## Mit include können Sie zugehörige Informationen abrufen.

### Anders lesen von Verknüpfungen und eingebetteten Attributen

Verwenden Sie &quot;Nur einschließen&quot;, wenn der Vorgang ihn veröffentlicht und verwendet. Eine saubere Anforderung ist eine Anforderung ohne Include-Abfrage. Eine saubere Antwort kann weiterhin Beziehungsverknüpfungen, eingebettete Objekte oder automatisch eingeschlossene Erwähnungsbenutzer enthalten. In den folgenden kurzen Beispielen werden die Tasten für die Navigation veranschaulicht. Sie garantieren nicht, dass jedes verknüpfte Objekt oder Peer-Attribut zurückgegeben wird.

| Antwortposition | Anleitung zur Verwendung |
| --- | --- |
| Daten oder Daten[] | Primärressourcen; Typ und ID beibehalten. |
| `data.attributes` | Ordentliche lesbare Attribute und eingebettete Objekte. |
| `data.relationships.<name>.data` | Verknüpfungen zu Typ und ID. Eine Linkage-Identifizierung ist nicht das gesamte verwandte Objekt. |
| enthalten[] | Vollständige einschlägige Ressourcen, soweit verfügbar; Übereinstimmung durch das Paar (Typ, ID). |
| `attributes.user` / windowedStats on a socialProfile | Eingebettete Attribute, nicht `relationships.user` oder ein eingeschlossener Benutzerwrapper. Verwenden Sie das Profil &quot;`data.id`&quot; für die Benutzer-ID. |
| `attributes.resource` / myPoll zum Inhalt | Eingebettete Werte, keine ID-Verknüpfung zu einer separaten enthaltenen Ressource. |
| `meta.errors[]`, sofern vorhanden | Eine erfolgreiche HTTP-Antwort kann Informationen zum teilweisen Laden enthalten. Verknüpfungen zu verwandten Themen können ebenfalls weggelassen werden, wenn sie nicht aufgelöst werden können. |

Ordnen Sie bei jedem Schritt die verknüpften **Typen und die ID zusammen** einem eingeschlossenen Objekt zu. Keine Übereinstimmung bei ID allein oder Arrayposition. Ein Folge-URI darf nicht durch Pluralisieren eines Ressourcentyps abgeleitet werden. Verwenden Sie die in diesem Handbuch beschriebenen unterstützten Detailinformationen oder ID-Discovery-Endpunkte.

Komma fordert normalerweise gleichrangige Beziehungspfade an, z. B. createdBy, Fertigkeiten bei einem Board-Lesevorgang. Der Punkt folgt einer Kette, z. B. skills.levels. **Die Board-Benutzer-Suche ist eine Ausnahme:** verwendet einen durch Punkte getrennten Pfad pro Anforderung; ihre Modellerweiterungen nicht mit Kommas kombinieren.

| Beispiel: Einschließen | Bedeutung |
| --- | --- |
| createdBy,skills | Board-Ersteller und zugehörige Kenntnisse. |
| skills.levels | Board-Kenntnisse, dann die verknüpften Kenntnisstufen. |
| parent.parent | Kommentar: seinen Posten, dann den Vorstand des Postens. Antwort: seinen Kommentar, dann der Kommentar-Post. |
| parent.parent.parent | Antwort: Kommentar, Beitrag, dann Board. |
| model.manager | Für die Board-Benutzer-Suche: den verknüpften Benutzer, dann den Manager dieses Benutzers, wenn dies zulässig ist. |
| `data.relationships.parent` | Falsch: Antwort-Containerschlüssel sind keine Include-Path-Segmente. |
| `attributes.resource` | Falsche Include-Syntax: resource ist ein eingebettetes Attribut zum Lesen und kein zu sendender Antwortpfadausdruck. |

Behalten Sie beim Hinzufügen eines Includes die ursprünglichen Filter, die Reihenfolge und die Seitengröße bei. Beginnen Sie mit der ersten Seite, wenn sich der Einfügekontext ändert, und behalten Sie den gleichen Kontext bei, während Sie den Fortsetzungen folgen. Das normale Seitenmaximum bleibt 10. Bei der Board-User-Suche kann jeder Include-Pfad maximal sieben durch Punkte getrennte Segmente enthalten.

### Unterstützung nach Vorgang und Rolle einbeziehen

| # | Vorgang | Teilnehmer einbeziehen | Admin Include | Erweiterung / Alternative | Der Schlüssel zu Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | Nicht veröffentlicht/belegt | Nicht verfügbar | Lesen Sie user und windowedStats direkt aus Attributen, die zurückgegeben wurden. | `data[].attributes.user` / windowedStats |
| 2 | `GET /socialProfiles/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Lesen Sie user und windowedStats direkt aus Attributen, die zurückgegeben wurden. | `data.attributes.user` / windowedStats |
| 3 | `GET /socialProfiles/{id}/followed` | Nicht veröffentlicht/belegt | Nicht verfügbar | Lesen Sie user und windowedStats direkt aus Attributen, die zurückgegeben wurden. | `data[].attributes.user` / windowedStats |
| 4 | `GET /socialProfiles/{id}/followers` | Nicht veröffentlicht/belegt | Nicht verfügbar | Lesen Sie user und windowedStats direkt aus Attributen, die zurückgegeben wurden. | `data[].attributes.user` / windowedStats |
| 5 | `POST /socialProfiles/{id}/followers` | Nicht veröffentlicht/belegt | Nicht verfügbar | Lesen Sie user und windowedStats direkt aus Attributen, die zurückgegeben wurden. | Es wurde kein Ressourcentext zurückgegeben. |
| 6 | `DELETE /socialProfiles/{id}/followers` | Nicht veröffentlicht/belegt | Nicht verfügbar | Lesen Sie user und windowedStats direkt aus Attributen, die zurückgegeben wurden. | Es wurde kein Ressourcentext zurückgegeben. |
| 7 | `GET /boards` | Veröffentlicht | Nicht verfügbar | createdBy; Qualifikationen; then skills.levels | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | Veröffentlicht | Nicht verfügbar | createdBy; Qualifikationen; then skills.levels | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 10 | `PATCH /boards/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 11 | `DELETE /boards/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 12 | `POST /boards/{id}/favorite` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 13 | `DELETE /boards/{id}/favorite` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 14 | `GET /boards/{id}/moderators` | Veröffentlicht | Nicht verfügbar | Konto zulässiger Manager oder manager.manager | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Es wurde kein Ressourcentext zurückgegeben. |
| 16 | `GET /boards/{id}/users` | Veröffentlicht | Nicht verfügbar | Konto zulässiger Manager oder manager.manager | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Es wurde kein Ressourcentext zurückgegeben. |
| 18 | `POST /boards/{id}/reportAbuse` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 19 | `POST /boards/{id}/views` | Veröffentlicht, aber ignoriert | Nicht verfügbar | Verwenden Sie `GET /boards/{id}` separat für zugehörige Board-Daten. | Es wird keine Leiche zurückgegeben. |
| 20 | `GET /social/board/{boardId}/user/search` | Veröffentlicht | Nicht verfügbar | Ein Pfad pro Aufruf: model, dann model.manager, sofern zulässig | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; parent.skills oder parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 23 | `GET /posts` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; parent.skills oder parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; parent.skills oder parent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 26 | `DELETE /posts/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 27 | `POST /posts/{id}/pollvote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 28 | `POST /posts/{id}/reportAbuse` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Es wurde kein Ressourcentext zurückgegeben. |
| 29 | `POST /posts/{id}/vote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 30 | `DELETE /posts/{id}/vote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 31 | `GET /posts/{id}/comments` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; then parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 33 | `GET /comments/{id}` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; then parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 35 | `DELETE /comments/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 36 | `POST /comments/{id}/reportAbuse` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Es wurde kein Ressourcentext zurückgegeben. |
| 37 | `POST /comments/{id}/vote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 38 | `DELETE /comments/{id}/vote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 39 | `GET /comments/{id}/replies` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 41 | `GET /replies/{id}` | Veröffentlicht | Nicht verfügbar | übergeordnetes Element createdBy; parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Die zurückgegebene Ressourcenverknüpfung fügt diesem Schreibvorgang keine Include-Abfrage hinzu. |
| 43 | `DELETE /replies/{id}` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 44 | `POST /replies/{id}/reportAbuse` | Nicht veröffentlicht/belegt | Nicht verfügbar | Kein Einbeziehen in diesen Schreibvorgang; gegebenenfalls seine GET zur Bestätigung verwenden. | Es wurde kein Ressourcentext zurückgegeben. |
| 45 | `POST /replies/{id}/vote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |
| 46 | `DELETE /replies/{id}/vote` | Nicht veröffentlicht/belegt | Nicht verfügbar | Verwenden Sie den Clean-Vorgang. keine Erweiterung für verwandte Ressourcen angegeben wird. | Es wird keine Include-Antwort versprochen. |

### Board: Ersteller, Kenntnisse und Kenntnisstufen

Verwenden Sie `learner:read` und geben Sie eine Board-ID zurück, die von `GET /boards` zurückgegeben wird. Dieselben Felder werden unter &quot;data[]&quot; für die Board-Liste angezeigt. Ersetzen Sie jede Beispiel-ID durch Werte aus dem Testkonto.

#### Mit einem reinen Board-Call beginnen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

Lesen Sie `data.attributes.name` und die verfügbare Verknüpfung. `data.relationships.createdBy.data` ist eine Benutzer-Identifizierung. `data.relationships.skills.data[]` enthält Identifizierungen für Kenntnisse. Das Beispiel funktioniert nur mit Verknüpfungen und bietet keine Garantie dafür, dass saubere Antworten niemals eingeschlossene Objekte enthalten.

#### Hinzufügen des Erstellers

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

Folgen Sie &quot;createdBy.data&quot; mit &quot;type=user/id=48213&quot;, suchen Sie nach diesem Paar, und lesen Sie die `attributes.name` des übereinstimmenden Benutzers. Lesen Sie keinen vollständigen Benutzer unter &quot;`relationships.createdBy.data.attributes`&quot;.

#### Kenntnisse neben dem Ersteller hinzufügen

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Führen Sie die Identifizierungen skills.data[] mit type=skill aus. Lesen Sie den `attributes.name`/Status der übereinstimmenden Kenntnis und deren Ebenenverknüpfung. Qualifikationsdefinitions-IDs stammen von `GET /skills`; IDs auf Kenntnisebene stammen aus der zurückgegebenen Ebenenverknüpfung oder `GET /skills/{skillId}?include=levels`.

#### Von Kenntnissen zu Stufen

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

Zuerst wird &quot;Dashboard -> Skill&quot; nach Typ/ID abgeglichen, dann folgen Sie den `relationships.levels.data[]` dieser Skill-Fähigkeit zu type=skillLevel/id=5107_1. Leseebene.`attributes.level` als Zeichenfolge und maxCredits als Zahl. Die ID der Beispielebene ist ein illustrativer Rückgabewert. nicht aus der Kenntnis-ID konstruieren.

### Beitrag: Eltern-Board- und Board-Skills

Verwenden Sie eine Beitrags-ID von `GET /boards/{id}/posts` oder `GET /posts`. Behalten Sie den expliziten Sortier- und Statusfilter der Liste bei, wenn Sie eine Listenantwort erweitern.

#### Lesen Sie einen Beitrag ohne Einschließen

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

Lesen Sie `data.type`=post und `data.relationships.parent.data`. Das übergeordnete Element hat type=board, nicht type=post. Diese Verknüpfung stellt die Board-ID für nachfolgende Board-Lesevorgänge bereit.

#### Übergeordnetes Board auflösen

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Match parent.data type=board/id=72101 im Lieferumfang enthalten. Lesen Sie die `attributes.name` dieses Boards und die Verknüpfung für Ersteller/Kenntnisse.

#### Erweitern der Board-Kenntnisse

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Der zweite Pfad wird von den `relationships.skills.data[]` des Boards aus fortgesetzt, nicht von den Attributen des Beitrags. Entspricht type=skill/id=5107 und liest seinen Namen. parent.skills.levels kann, wo verfügbar, über dieselbe zurückgegebene Beziehung zu Kenntnisstufen fortgesetzt werden.

### Kommentar: post, dann board

#### Mit einem sauberen Kommentar beginnen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

Die übergeordnete Verknüpfung des Kommentars ist type=post/id=93101. Die Verknüpfung &quot;createdBy&quot; identifiziert den Kommentarbesitzer und nicht den Besitzer des Fragenbeitrags.

#### Beitrag beheben

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Finde type=post/id=93101 in included. Lesen Sie postingType und den eigenen Ersteller- und übergeordneten Link für den Beitrag. Diese Schlüssel sind für den separat autorisierten Frage-Antwort-Workflow nützlich.

#### Zum Dashboard wechseln

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Befolgen Sie die `relationships.parent.data` des enthaltenen Beitrags zu type=board/id=72101. Finden Sie das Paar im Lieferumfang und lesen Sie seinen Namen. Behandeln Sie parent.parent nicht als ein zweites übergeordnetes Attribut für den primären Kommentar.

### Antwort: Kommentieren, Veröffentlichen und Board

#### Mit einer klaren Antwort beginnen

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

Die übergeordnete Verknüpfung der Antwort ist type=comment/id=112101. Es ist keine Post- oder Board-Identifizierung.

#### Kommentar schließen

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

Entspricht dem übergeordneten Kommentar im Lieferumfang. Lesen Sie seinen Text und seinen eigenen Link. Verwenden Sie die primäre Antwort-ID nicht erneut als Kommentar-ID.

#### Übergeordneten Beitrag hinzufügen

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Befolgen Sie die parent.data des eingeschlossenen Kommentars, um type=post/id=93101 zu ändern. Lesen Sie den Text des Beitrags, den PostingType und die Dashboard-Verknüpfung.

#### Zum Dashboard wechseln

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Antwort durchlaufen -> Kommentar -> Beitrag -> Board, passender Typ und ID bei jedem Schritt. Die entsprechenden Ressourcen können in beliebiger Reihenfolge im Lieferumfang enthalten sein. Der Pfad besteht aus drei Beziehungssegmenten, nicht aus drei JSON-Containernamen.

### Board-Benutzer- und Moderatorenlisten

Beide Listen geben Benutzerressourcen zurück, stellen aber unterschiedliche Mitgliedschaftsrollen dar. Verwenden der zulässigen Beziehungen des Benutzers für eine Include-Angabe; don&#39;t request include=board. Dasselbe Expansionsmuster gilt für /Moderatoren.

#### Benutzerliste lesen

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Lesen Sie die einzelnen Benutzer &quot;`data[].id`&quot; und die erforderlichen Anzeigeattribute. Eine leere Liste allein validiert nicht das Vorhandensein eines Boards oder belegt nicht, dass keine anderen Teilnehmerrollen vorhanden sind.

#### Zulässige Kontobeziehung hinzufügen

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

Wenn die Kontobeziehung verfügbar ist, wird die Übereinstimmungsart = Konto/ID = 9011 eingeschlossen. Rufen Sie Konto-IDs von der zurückgegebenen Benutzerkontenverknüpfung oder `GET /user?include=account` ab, nicht von einem eingebetteten Benutzerobjekt in einem sozialen Profil. Eine zulässige Manager-Erweiterung folgt demselben Benutzerverknüpfungsmuster. Eine private Peer-Manager-Kette kann fehlen.

### Board-User-Suche und das polymorphe Modell

Die freigegebene searchResult-Ressource hat eine polymorphe Modellbeziehung. Lesen Sie die eigentliche `relationships.model.data.type`/id, bevor Sie auswählen, wie Sie durch das eingeschlossene Objekt navigieren möchten. Dieser Vorgang zum Erweitern von Benutzern durch Board-Benutzer Das Ändern der Einschließung ist keine Möglichkeit, nach einem Kurs, einem Katalog oder einer anderen Modellfamilie zu suchen.

#### Beginnen Sie mit einer sauberen Board-Benutzer-Suche

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Der primäre Typ ist searchResult, während die Modellverknüpfung type=user aufweist. Finden Sie mithilfe der Modellverknüpfung eine Übereinstimmung, und nicht indem Sie annehmen, dass jede primäre ID zu einem beliebigen Benutzer-/Ressourcentyp gehört.

#### Verknüpften Benutzer anfordern

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Entsprechen Sie model.data type=user/id=48214, und lesen Sie die `attributes.name` des enthaltenen Benutzers. Ein E-Mail-Attribut mit den Suchergebnissen eines Teilnehmers der obersten Ebene wird von diesem Vorgang nicht ausgefüllt.

#### Erweitern um einen Managerpfad, sofern zulässig

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

Wenn eine zulässige Verknüpfung zurückgegeben wird, müssen Sie zuerst den Modellbenutzer abgleichen, dann die `relationships.manager.data` dieses Benutzers mit type=user/id=48216. Die Manager-ID stammt aus dem zurückgegebenen Link oder einem separat autorisierten Benutzer. Dies ist ein Beispiel für eine bedingte Form. Kein Manager wird erstellt, wenn keine Verknüpfung vorhanden ist. Verwenden Sie einen Pfad, model.manager, anstatt include=model,model.manager.

### Eingebetteten Content lesen, ohne eine Beziehung zu definieren

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

In dieser abgekürzten Form sind myPoll und resource eingebettete Attribute. Lesen Sie myPoll.optionId als zurückgegebene Auswahl und resource.data als Ressourcenwert/URL. Keines der beiden Objekte stellt eine ID bereit, die als separater Ressourcenfilter in diesen fünf Gruppen verwendet werden kann. Die Optionen-IDs stammen aus den Optionen, die durch die Zeichenfolge otherData des Beitrags dargestellt werden. eine dieser Optionen-IDs in der Abstimmung zu verwenden. Bei den Beispiel-URLs handelt es sich um Dummy-Werte, nicht um gebrauchsfertige hochgeladene Elemente.

### Behandeln fehlender und teilweiser verwandter Daten

1. Unterscheiden Sie einen fehlenden Beziehungsschlüssel, eine explizite Null-/Leer-Verknüpfung, eine Identifizierung ohne ihr gesamtes Objekt und ein verfügbares eingeschlossenes Objekt. Definieren Sie keine fehlenden Attribute.
2. Wenn eine Verknüpfung vorhanden ist, suchen Sie nach Typ und ID. Wenn keine Übereinstimmung verfügbar ist, lassen Sie die Beziehung ungelöst, anstatt zu behaupten, dass das verknüpfte Objekt nicht vorhanden ist.
3. Inspect `meta.errors`, wenn zurückgegeben, und denken Sie daran, dass eine ungelöste Verknüpfung ebenfalls ausgelassen werden kann. Eine Antwort von 200 ist kein Beweis dafür, dass jede angeforderte Erweiterung abgeschlossen ist.
4. Verwenden Sie den richtigen autorisierten Endpunkt für Details, um die erforderlichen Daten separat aufzulösen. Behalten Sie das gleiche Konto/die gleiche Region bei, und senden Sie kein Inhabertoken an einen nicht genehmigten zurückgegebenen Ursprung.
5. Administrator oder Board-Teilnehmer: Überprüfen Sie das zugrunde liegende Objekt und die Zielgruppe in der Benutzeroberfläche auf ein echtes Zugriffs-/Datenproblem. Die Integration korrigiert einen ungültigen Pfad. Ein Autor kann die Peersichtbarkeit oder den Tokenbereich nicht überschreiben.

<a id="social-profile"></a>

## APIs für soziale Profile

Lies soziale Statistiken und folge den Menschen. Eine Profilkennung für soziale Medien ist gleich der Benutzerkennung, aber ein Profilergebnis für soziale Medien hängt davon ab, ob Sozialstatistiken verfügbar sind.

<a id="endpoint-1"></a>

### Endpunkt 1

**GET /socialProfiles**

Lest Social-Media-Profile, die nach Social-Media-Punkten oder Beiträgen sortiert sind, mit einem optionalen Zeitfenster nach der Zählung.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie ein Teilnehmer-Token für das beabsichtigte Konto. Behandeln Sie diese Rangliste als kontoweite Ansicht für soziale Aktivitäten, nicht als Kopie der Rangliste mit dem Umfang der Benutzeroberfläche oder als uneingeschränktes Verzeichnis.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; default-socialPoints | Zulässige Werte: socialPoints, -socialPoints, postCount, -postCount. |
| filter.window | Abfrage | Nein | Zeichenfolge; default allTime | Zulässige Werte: allTime, 7, 14, 30. Gilt für die gefensterte Nachzählung, nicht für lebenslange SocialPoints. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK. Abgekürzte Antwort; Die sichtbaren Attribute hängen vom zurückgegebenen Datensatz ab.

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz Standardoffset 0 und Grenzwert 10; Normalwert höchstens 10. |
| Paginierung | Verwenden Sie die vier zulässigen Sortierwerte. Ein führendes Minus wählt die entsprechende absteigende Reihenfolge aus. |
| Teilnehmer einschließen | Nicht veröffentlicht oder belegt. Benutzerdetails und windowedStats sind eingebettete Attribute, keine Include-Erweiterung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Feldtyp falsch | Verwenden Sie einen unterstützten sort- und filter.window-Wert. | [Geordnete Schritte](#error-query-values) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data[].id` und `data[].attributes`. Der Benutzername lautet &quot;`attributes.user.name`&quot;. Lesen Sie `attributes.windowedStats.postCount` für das angeforderte Fenster und `attributes.socialPoints` für die zurückgegebenen Social-Media-Punkte.

**Hinweise zur Nutzung**

- `attributes.user.id` nicht lesen: Das eingebettete Benutzerobjekt lässt seine ID weg. Das Profil `data.id` ist die Benutzer-ID.
- Das Fenster ändert die Statistik nach der Zählung, nicht die Gesamtzahl der Lebenszeit-Sozialpunkte. Starten Sie eine neue Seitensequenz, wenn sich die Sortierung oder das Fenster ändert.

<a id="endpoint-2"></a>

### Endpunkt 2

**GET /socialProfiles/{id}**

Lies die Social-Media-Statistiken und eingebetteten Benutzerdetails für einen Benutzer.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie die Benutzer-ID von `GET /user`, `GET /users` oder der Profilliste ab. Ein Kontobenutzerdatensatz allein garantiert keinen Sozialstatistikdatensatz.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Benutzer-ID von `GET /user`, `GET /users` oder `GET /socialProfiles`. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer SocialProfile-Ressource. Abgekürzte Erfolgsform:

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Nicht veröffentlicht oder belegt. Benutzerdetails und windowedStats sind eingebettete Attribute, keine Include-Erweiterung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Das angeforderte Ergebnis für das soziale Profil ist nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Allgemeiner Fehler. Überprüfe deine Eingaben. | Korrigieren Sie eine fehlerhafte numerische Benutzer-ID. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data.id` als Benutzer-ID. Statistiken unter `data.attributes` und Benutzerdetails unter `data.attributes.user` lesen. Zum Lesen des eingebetteten Benutzers ist keine `data.relationships.user`-Verknüpfung erforderlich.

**Hinweise zur Nutzung**

- Hier wird kein filter.window-Parameter veröffentlicht. den Listenendpunkt für ein ausgewähltes Nachzählfenster verwenden.
- Dies ist keine API zum Bearbeiten des Namens, der E-Mail-Adresse oder der Biografie eines Kontobenutzers.

<a id="endpoint-3"></a>

### Endpunkt 3

**GET /socialProfiles/{id}/follow**

Listen Sie die Personen auf, denen der authentifizierte Teilnehmer folgt.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie `GET /user` mit demselben Teilnehmertoken auf und verwenden Sie dessen `data.id` im Pfad. Dieser Vorgang ist eigenständig.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Erforderliche aktuelle Benutzer-ID von `GET /user` mit demselben Token. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; default dateCreated | Zulässige Werte: dateCreated, -dateCreated. Ordnet das Erstellungsdatum der folgenden Beziehung an. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Liste von sozialen Profilen. Ein leeres Datenarray kann bedeuten, dass der Teilnehmer keinen entsprechenden Personen folgt.

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalwert höchstens 10. |
| Paginierung | dateCreated oder -dateCreated; default dateCreated. |
| Teilnehmer einschließen | Nicht veröffentlicht oder belegt. Benutzerdetails und windowedStats sind eingebettete Attribute, keine Include-Erweiterung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Benutzerkonflikt | Benutzer in der Pfadvariablen stimmen nicht mit dem aktuellen Benutzer überein | [Geordnete Schritte](#error-self) |
| 400 | Feldtyp falsch | Verwenden Sie einen unterstützten Sortierwert. | [Geordnete Schritte](#error-query-values) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Jede `data[].id` ist ein Benutzer, dem der Aufrufer folgt. Verwenden Sie diese ID für das Social-Media-Profil oder zum Lesen durch einen separat autorisierten Benutzer.

**Hinweise zur Nutzung**

- In der API-Referenzbeschreibung kann die entgegengesetzte Richtung angegeben werden. Dieser Pfad gibt Personen zurück, denen der Anrufer folgt.
- Ersetzen Sie nicht die ID einer anderen Person, auch wenn diese Person in der Benutzeroberfläche sichtbar ist.

<a id="endpoint-4"></a>

### Endpunkt 4

**GET /socialProfiles/{id}/followers**

Listet Personen auf, die dem im Pfad angegebenen Benutzer folgen.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die von `GET /users`, `GET /user` oder `GET /socialProfiles` zurückgegebene Zielbenutzer-ID im selben Konto.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Benutzer-ID von `GET /user`, `GET /users` oder `GET /socialProfiles`. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; default dateCreated | Zulässige Werte: dateCreated, -dateCreated. Ordnet das Erstellungsdatum der folgenden Beziehung an. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Liste von sozialen Profilen. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalwert höchstens 10. |
| Paginierung | dateCreated oder -dateCreated; default dateCreated. |
| Teilnehmer einschließen | Nicht veröffentlicht oder belegt. Benutzerdetails und windowedStats sind eingebettete Attribute, keine Include-Erweiterung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Feldtyp falsch | Verwenden Sie einen unterstützten Sortierwert. | [Geordnete Schritte](#error-query-values) |
| 400 | Allgemeiner Fehler. Überprüfe deine Eingaben. | Korrigieren Sie eine fehlerhafte numerische Benutzer-ID. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Jede `data[].id` identifiziert einen Nachfolger des Pfadbenutzers. Eine leere Liste stellt nicht fest, dass der Kontobenutzer nicht vorhanden ist.

**Hinweise zur Nutzung**

- In der API-Referenzbeschreibung kann die entgegengesetzte Richtung angegeben werden. Dieser Pfad gibt die Follower des Ziels zurück, nicht die folgende Liste des Ziels.

<a id="endpoint-5"></a>

### Endpunkt 5

**POST /socialProfiles/{id}/followers**

Folgen Sie einem aktiven Benutzer im aktuellen Konto als authentifiziertem Teilnehmer.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Wählen Sie einen anderen Testbenutzer. Rufen Sie die Ziel-ID von `GET /users` oder `GET /users/{id}` ab, und überprüfen Sie das beabsichtigte Konto und den aktiven Benutzer. Für eine Bestätigungs-GET ist außerdem `learner:read` erforderlich.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Zielbenutzer-ID von `GET /users` oder `GET /users/{id}`. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

201 Erstellt ohne Antwortkörper. Erwarten Sie keine zurückgegebene Profil- oder Follow-Record-ID.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Nicht veröffentlicht oder belegt. Benutzerdetails und windowedStats sind eingebettete Attribute, keine Include-Erweiterung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Das Ziel ist kein aktiver Benutzer, der in diesem Konto verfügbar ist. | [Geordnete Schritte](#error-object) |
| 400 | Allgemeiner Fehler. Überprüfe deine Eingaben. | Korrigieren Sie eine falsch formatierte Zielbenutzer-ID. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Rufen Sie mit `learner:read` `GET /socialProfiles/48213/followed` mit der Anrufer-ID von `GET /user` an. Suchen Sie das nachfolgende Ziel anhand des Profils &quot;`data.id`&quot; und folgen Sie den Offset-Seiten nach Bedarf.

**Hinweise zur Nutzung**

- Die Erfolgsantwort lautet 201 und nicht die generische 200-Deklaration der API-Referenz.
- Fügen Sie keinen nicht dokumentierten Anforderungstext hinzu, und gehen Sie nicht davon aus, dass das Wiederholen eines Follow-Vorgangs ein unsinniger Wiederholungsversuch ist. Lesen Sie zuerst die folgende Liste nach einem unsicheren Ergebnis.

<a id="endpoint-6"></a>

### Endpunkt 6

**DELETE /socialProfiles/{id}/followers**

Beenden Sie die Verfolgung des Zielbenutzers als authentifizierter Teilnehmer.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die Zielbenutzer-ID, nicht die Anrufer-ID oder eine konstruierte Folgesatz-ID. Lesen Sie zuerst die folgende Liste des Anrufers, wenn Sie eine unsichere vorherige Anforderung abstimmen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Zielbenutzer-ID, die aus `GET /users` oder der Liste `GET /socialProfiles/{id}/followed` des Anrufers entfernt werden soll. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

204 Kein Inhalt. Es gibt kein JSON-Reaktionsorgan.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Nicht veröffentlicht oder belegt. Benutzerdetails und windowedStats sind eingebettete Attribute, keine Include-Erweiterung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Der Zielbenutzer ist im aktuellen Konto nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Allgemeiner Fehler. Überprüfe deine Eingaben. | Korrigieren Sie die Zielbenutzer-ID oder die fehlerhafte Anforderung. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Rufen Sie mit `learner:read` die `GET /socialProfiles/{id}/followed` des Aufrufers auf, und überprüfen Sie, ob sich das Ziel nicht mehr in der zurückgegebenen folgenden Sequenz befindet.

**Hinweise zur Nutzung**

- Die Erfolgsantwort lautet 204 und nicht die generische 200, die in der API-Referenz angezeigt wird.
- `DELETE /socialProfiles/{id}` nicht verwenden; Das ist keine Operation in dieser Familie.

<a id="board"></a>

## Board-APIs

Entdecken Sie Boards und verwenden Sie unterstützte Board-Details, Favoriten, Benutzermitgliedschaft, Moderatoren, Ansichten und Board-Benutzer-Suche. Die Listen der Benutzer und Moderatoren stellen unterschiedliche Teilnehmerrollen dar, nicht eine vollständige Teilnehmerliste.

<a id="endpoint-7"></a>

### Endpunkt 7

**GET /boards**

Listen Sie Boards im aktuellen Konto- und Anruferkontext auf, indem Sie unterstützte Filter und die Reihenfolge verwenden.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 10 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie den beabsichtigten Teilnehmerkontext. Rufen Sie die Ersteller-IDs von `GET /user` oder `GET /users` und die Kenntnisdefinitions-IDs von `GET /skills` ab, bevor Sie diese Filter anwenden.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Verwandte Pfade wie &quot;createdBy&quot; und &quot;skills&quot;. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; Standardname | Zulässig: name, -name, dateCreated, dateUpdated, relevance, -relevance, -dateCreated, -dateUpdated, activityDate, -activityDate. |
| filter.boardType | Abfrage | Nein | Zeichenfolge | Zulässig: MyBoards, FavoriteBoards. Überspringen für die normale Liste der sichtbaren Boards. |
| IDs | Abfrage | Nein | durch Kommas getrennte IDs; max. 10 | Von `GET /boards` zurückgegebene Board-IDs; Konto- und Sichtbarkeitseinschränkungen gelten weiterhin. |
| filter.createdBy | Abfrage | Nein | Benutzer-ID-Zeichenfolge | Ersteller-ID aus `GET /user` oder `GET /users`. |
| filter.state | Abfrage | Nein | Zeichenfolge | Zulässig: AKTIV, GELÖSCHT. Wählen Sie für die aktive Board-Ansicht absichtlich die Option AKTIV aus. |
| filter.board.skills | Abfrage | Nein | Kommagetrennte Kenntnisse-IDs | IDs für aktive Kenntnisdefinitionen von `GET /skills`. Validieren Sie sie vor der Filterung. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Board-Liste. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalkappe 10. Veröffentlichte ID-Stapel enthalten höchstens 10 IDs und können das normale Paging umgehen. |
| Paginierung | Verwenden Sie die aufgelisteten Sortierwerte. Standardname. Wählen Sie activityDate oder -activityDate für die Aktivitätsbestellung aus. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit createdBy oder skills; kombinieren Sie gleichrangige Pfade in diesen Lesevorgängen und erweitern Sie &quot;skills.levels&quot;, in denen die entsprechenden Kenntnisstufen zurückgegeben werden. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Mehr als 10 ID-Abfrageeinträge. | [Geordnete Schritte](#error-ids) |
| 400 | Feldtyp falsch | Nicht unterstützter Filter oder Sortierwert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data[].id` für nachfolgende Board-Vorgänge. Überprüfen Sie Sichtbarkeit, Status, PostingAllowed und die zurückgegebenen Beziehungen, bevor Sie Aktionen präsentieren.

**Hinweise zur Nutzung**

- &quot;MyBoards&quot; umfasst Boards, an denen der Teilnehmer teilgenommen hat, sowie ein entsprechendes privates Abonnement. FavoriteBoards ist die Tastaturbefehl-/Favoritenansicht. Dies gilt auch nicht für den uneingeschränkten Kontoexport.
- MyBoards und FavoriteBoards wählen aktive Boards aus. Wenn Sie eine der Kategorien mit filter.state=DELETED kombinieren, wird ein leeres Ergebnis erzeugt.
- Wenn nicht alle Board-Qualifikationsfilter-IDs vorhanden sind, kann der Filter ineffektiv werden und ungefilterte Boards zurückgeben. Überprüfen Sie die Kenntnisse-IDs, bevor Sie sie als Zielgruppe oder Inhaltsfilter verwenden.

<a id="endpoint-8"></a>

### Endpunkt 8

**GET /boards/{id}**

Lesen Sie das ausgewählte Board und den zugehörigen Ersteller- und Kenntnislink.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine zurückgegebene Board-ID, keine Post-ID oder eine Favoriten-Tastaturbefehl-ID. Verwenden Sie den Teilnehmerkontext, in dem dieses Board angezeigt werden soll.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Beginnen Sie mit createdBy oder skills; verwenden Sie dann eine unterstützte verschachtelte Beziehung. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Boardressource. Abgekürzte Form:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit createdBy oder skills; kombinieren Sie gleichrangige Pfade in diesen Lesevorgängen und erweitern Sie &quot;skills.levels&quot;, in denen die entsprechenden Kenntnisstufen zurückgegeben werden. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 401 | Unberechtigter Zugriff | Das Board ist für diesen Aufrufer nicht verfügbar oder die Sichtbar-Board-Suche stimmt nicht überein. | [Geordnete Schritte](#error-board-missing) |
| 400 | Objekt ist nicht vorhanden | Ein angefordertes Board-Ergebnis oder ein verwandtes Objekt konnte nicht zurückgegeben werden. | [Geordnete Schritte](#error-object) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data.id` als Board-ID. Verwenden Sie `relationships.createdBy.data` für die Erstellerverknüpfung und `relationships.skills.data[]` für die Kenntnisdefinitionsverknüpfung. Vollständige verwandte Objekte sind in der Liste enthalten, wenn sie angefordert werden und verfügbar sind.

**Hinweise zur Nutzung**

- Behandeln Sie postingAllowed nicht als OAuth-Stipendium oder als Berechtigung zum Bearbeiten von Inhalten einer anderen Person.
- Privater Board-Zugriff wird nicht durch Bevorzugung des Boards erstellt.

<a id="endpoint-9"></a>

### Endpunkt 9

**POST /Boards**

Erstellen Sie ein Board mit einem Namen, einer Zielgruppensichtbarkeit und einer Qualifikationszuordnung.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Administrator: Aktivieren Sie Soziales Lernen, bestätigen Sie die Berechtigung zum Erstellen von Boards für den Anrufer und bestätigen Sie die aktiven Kenntnisse. Entwickler: Ersetzen der Kenntnis-ID 5107 durch eine aktive numerische Kenntnisdefinitions-ID von `GET /skills`. Verwenden Sie ein Testkonto und geben Sie keine Erstellungs-ID an.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| body | Text | Ja | JSON-Datenobjekt | type=board; erforderlicher Name, Sichtbarkeit und nicht leere Verknüpfungen zu Qualifikationen. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | -Board. |
| `data.id` | Nicht erstellen. |
| `data.attributes.name` | Erforderlich; nicht leer nach dem Zuschneiden. |
| `data.attributes.visibility` | Erforderlich: ÖFFENTLICH, PRIVAT oder EINGESCHRÄNKT. |
| `data.relationships.skills.data[]` | Erforderliche nicht leere Qualifikationsverknüpfung IDs von `GET /skills` mit type=skill. |
| `data.attributes.description` / richTextDescription | Optional. Nonempty richTextDescription&quot; hat Vorrang. behält den Kleinbuchstaben d im veröffentlichten Namen bei. |
| `data.attributes.state` | Im Beispiel wird absichtlich ACTIVE gesendet. Senden Sie keine LÖSCHUNG oder EINGESTELLT. |
| createdBy / owner fields | Der Aufrufer wird für die Erstellung verwendet. Verwenden Sie diese Felder nicht, um ein Board als einen anderen Benutzer zu erstellen. |

**Antwort**

200 OK mit dem erstellten Board. Abgekürzte Erfolgsform:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feld fehlt/Falscher Feldwert/Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie Namen, Sichtbarkeit, Arbeits-ID und eingegebene Felder. | [Geordnete Schritte](#error-board-body) |
| 400 | Feldtyp falsch | Verwenden Sie die veröffentlichten Feldtypen und Beziehungstypen. | [Geordnete Schritte](#error-body) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Erstellungs-IDs oder fehlende, fehlgeformte oder nicht verfügbare Kenntnisse-IDs. | [Geordnete Schritte](#error-board-create) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Lesen hat `data.id` zurückgegeben, dann `GET /boards/{id}`. Überprüfen Sie Name, Sichtbarkeit, Status und `relationships.skills`. Wenn die POST fehlgeschlagen ist oder eine Zeitüberschreitung aufgetreten ist, überprüfen Sie die zuletzt von den Anrufern erstellten Boards, bevor Sie es erneut versuchen.

**Hinweise zur Nutzung**

- Name, Sichtbarkeit und eine gültige Qualifikationszuordnung sind erforderlich. der Text der Referenz ist unvollständig.
- Eine fehlgeschlagene Anforderung kann ein Board ohne die beabsichtigte Qualifikationszuordnung verlassen. Überprüfen Sie die vorhandenen Ergebnisse und verwenden Sie gegebenenfalls eine zulässige PATCH, anstatt die POST blind zu wiederholen.
- Verwenden Sie in dieser Kenntnisdefinitionsverknüpfung keine zusammengesetzten Beispiele-IDs auf Kenntnisebene.

<a id="endpoint-10"></a>

### Endpunkt 10

**PATCH /boards/{id}**

Aktualisieren Sie die unterstützten Details und ersetzen Sie die Kenntniszuordnungsliste des Boards, sofern angegeben.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie zuerst das aktuelle Board. Verwenden Sie die `data.id` sowohl im Pfad als auch im Haupttext. einen nicht leeren Namen und die beabsichtigte Sichtbarkeit beibehalten. Abrufen jeder Qualifikations-ID für die Ersetzung von `GET /skills`.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| body | Text | Ja | JSON-Datenobjekt | type=board; `data.id`; Name und Sichtbarkeit sind für diese PATCH erforderlich. |

**Anforderung**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.id` | Erforderlich und muss der Board-ID im Pfad entsprechen. |
| `data.type` | -Board. |
| `data.attributes.name` | Erforderlicher nicht leerer Name; Diese PATCH ist keine namensfreie Bearbeitung. |
| `data.attributes.visibility` | Erforderlich PUBLIC, PRIVATE oder RESTRICTED. |
| `data.relationships.skills.data[]` | Optionale, nicht leere Ersetzungsliste gültiger Kenntnisdefinitions-IDs. Lassen Sie die Beziehung aus, um die Qualifikationszuordnungen unverändert zu lassen. |
| description / richTextDescription | Optional. non-empty richTextDescription hat Vorrang. |
| state | Schreiben Sie nicht DELETED oder RETIRED. DELETE zum Löschen verwenden. |

**Antwort**

200 OK mit der resultierenden Platine. Abgekürzte Form:

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feld fehlt/Falscher Feldwert/Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie Namen, Sichtbarkeit, Arbeits-ID und eingegebene Felder. | [Geordnete Schritte](#error-board-body) |
| 400 | Feldtyp falsch | Verwenden Sie die veröffentlichten Feldtypen und Beziehungstypen. | [Geordnete Schritte](#error-body) |
| 400 | Objekt ist nicht vorhanden | Eine numerische Kenntnisse-ID ist nicht vorhanden, inaktiv oder nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Das Board ist kein aktives Board für diese Bearbeitung. | [Geordnete Schritte](#error-board-missing) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

`GET /boards/72101` und vergleichen Sie die beabsichtigten Attribute und die Kenntnisverknüpfung nach Typ und ID. Lesen Sie alle angeforderten Änderungen zurück. Eine Antwort von 200 allein ist kein Beweis dafür, dass sich alle angegebenen Felder geändert haben.

**Hinweise zur Nutzung**

- Das Angeben einer gültigen Kenntnisverknüpfung ersetzt den Zuordnungssatz, anstatt einfach eine Kenntnis anzufügen. Ein leeres Qualifikationsdatenarray wird abgelehnt. wird der aktuelle Satz beibehalten.
- Nicht-numerische Kenntnisse-IDs können Zuordnungsupdates im Hintergrund überspringen. Validieren Sie alle Kenntnisse-IDs und überprüfen Sie die zurückgegebenen Zuordnungen.
- Lesbare Zähler, Datumsangaben, isFavorite und postingAllowed sind keine Bearbeitungen über diese PATCH.

<a id="endpoint-11"></a>

### Endpunkt 11

**DELETE /boards/{id}**

Löschen Sie das ausgewählte Board durch den unterstützten Löschvorgang.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen und bestätigen Sie die Zielplatine und die beabsichtigte destruktive Aktion in einem Testkonto. Behalten Sie vor dem Löschen die zurückgegebene Board-ID und den Namen bei.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

204 Kein Inhalt, kein Board-JSON-Körper.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Die Board-ID ist im aktuellen Konto nicht vorhanden. | [Geordnete Schritte](#error-object) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | Board nicht gefunden :: `<boardId>`, einschließlich eines bereits gelöschten Boards. | [Geordnete Schritte](#error-delete) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Verwenden Sie ein separat autorisiertes Board-Detail oder eine gelesene Board-Liste, um den Status abzustimmen. Wenn ein gelöschtes Board zurückgegeben wird, wo es sichtbar ist, überprüfen Sie `attributes.state`. Verwenden Sie keine 400 oder 401, die nichts mit dem Löschvorgang zu tun haben, als Nachweis für eine erfolgreiche Löschung.

**Hinweise zur Nutzung**

- Erwarten Sie nicht, dass das Board-Antwortmodell unter der generischen 200-Antwort der API-Referenz angezeigt wird.
- Das Entfernen eines Favoriten ist eine andere Aktion und löscht kein Board.

<a id="endpoint-12"></a>

### Endpunkt 12

**POST /boards/{id}/favorite**

Fügen Sie das ausgewählte Board den bevorzugten Tastaturbefehlen des Anrufers hinzu.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie eine aktive Board-ID von `GET /boards` ab, und verwenden Sie sie im Pfad. Für eine Bestätigungs-GET ist `learner:read` erforderlich.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

201 Erstellt ohne Antwortkörper.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Board nicht gefunden::`<boardId>`; ein aktives Board auswählen. | [Geordnete Schritte](#error-board-missing) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `GET /boards?filter.boardType=FavoriteBoards` oder `GET /boards/{id}` mit `learner:read` und überprüfen Sie die Favoritenansicht für `attributes.isFavorite`.

**Hinweise zur Nutzung**

- Dadurch wird ein Favorit/Tastaturbefehl erstellt, kein Zugriff auf private Boards oder eine Stelle nach dem Abonnement.
- Von dieser Aktion wird keine Tastaturbefehl-ID zurückgegeben, und für den Entfernungspfad wird keine benötigt.

<a id="endpoint-13"></a>

### Endpunkt 13

**DELETE /boards/{id}/favorite**

Entfernen Sie die ausgewählte Platine aus den bevorzugten Tastaturbefehlen des Anrufers.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die von `GET /boards` zurückgegebene BOARD-ID oder die FavoriteBoards-Ansicht. Erstellen oder übergeben Sie keine Tastaturbefehl-ID.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder `GET /boards?filter.boardType=FavoriteBoards`; keine Tastaturbefehl-ID. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

201 Erstellt ohne Antwortkörper. Dieser Vorgang verwendet 201 für eine erfolgreiche Entfernung.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Board nicht gefunden::`<boardId>`; Die Aktion überprüft ein aktives Board. | [Geordnete Schritte](#error-board-missing) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie die FavoriteBoards-Ansicht oder das Board-Detail mit `learner:read` und überprüfen Sie den resultierenden Favoritenstatus.

**Hinweise zur Nutzung**

- In der Parameterbeschreibung in der API-Referenz wird eine Tastaturbefehl-ID angegeben. Dieser Pfad verwendet die Board-ID.
- Normalisieren Sie diesen Erfolg nicht auf 204 oder erwarten Sie keine zurückgegebene Ressource.

<a id="endpoint-14"></a>

### Endpunkt 14

**GET /boards/{id}/moderators**

Listen Sie die als Moderatoren für das ausgewählte Board aufgezeichneten Benutzer auf.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Board-ID von `GET /boards`. Überprüfen Sie das Board separat, wenn ein leeres Moderatorergebnis interpretiert werden muss.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Benutzerbeziehungen wie Konto oder zulässiger Manager. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Benutzerliste, nicht Board-Ressourcen. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalkappe 10. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Veröffentlicht auf dieser Benutzerliste gelesen. Verwenden Sie Konto- oder Manager- und zulässige verschachtelte Benutzerbeziehungen. Dies ist nicht include=board. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie jeden Benutzer &quot;`data.id`&quot;. Diese Liste ist die Moderatorenliste. Verwenden Sie die separate Benutzerliste für die USER-Mitgliedschaft und den Link createdBy für den Ersteller.

**Hinweise zur Nutzung**

- Eine leere 200-Liste kann für eine Board-ID ohne übereinstimmende Zeilen auftreten, einschließlich eines nicht vorhandenen Boards. Das Vorhandensein eines Boards wird nicht überprüft.
- Bei diesem Listenvorgang wird kein Sortierparameter veröffentlicht.
- Ein ungültiger `include`-Wert gibt keinen Fehler für diesen Vorgang zurück. Der Aufruf gibt 200 mit einem leeren `data`-Array zurück, die gleiche Antwort wie eine Liste ohne übereinstimmende Benutzer. Wenn eine Anforderung, die `include` verwendet, eine leere Liste zurückgibt, wiederholen Sie diese ohne `include`, bevor Sie den Schluss ziehen, dass die Liste leer ist.

<a id="endpoint-15"></a>

### Endpunkt 15

**POST /boards/{id}/moderators**

Senden Sie individuelle Identifizierungen für einen Moderator zusätzlich zum ausgewählten Board.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie ein Board, das der Anrufer verwalten darf. Rufen Sie die Board-ID von `GET /boards` und die vorgeschlagenen Moderator-IDs von `GET /users` ab. Bestätigen Sie die gewünschten Personen und Board in Soziales Lernen, bevor ein Testkonto schreiben.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| body | Text | Ja | JSON-Datenarray | Jede Identifizierung verwendet type=user und eine String-Benutzer-ID. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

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

| Textfeld | Anforderung |
| --- | --- |
| data | Array individueller Benutzer-Identifizierungen, kein Board-Objekt. |
| `data[].type` | -Benutzer. |
| `data[].id` | Erforderliche Zeichenfolgenbenutzer-ID von `GET /users` oder `GET /users/{id}`. |

**Antwort**

204 Kein Inhalt ohne Antworttext.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Datenobjekt fehlt/Feldtyp falsch/Entweder Typ oder ID fehlt. Überprüfe deine Eingaben. | Ungültiger Identifizierung-Array-Hauptteil. | [Geordnete Schritte](#error-members) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Suchen Sie mit `learner:read`, `GET /boards/72101/moderators` die übermittelten Benutzer-IDs in der Moderatorliste und folgen Sie den Offset-Seiten nach Bedarf.

**Hinweise zur Nutzung**

- Die API-Referenz zeigt ein board-förmiges Textkörperschema und eine generische 200-Antwort an. Dieser Vorgang verwendet ein Array der Benutzer-Identifizierung und gibt 204 zurück.
- Ein leeres Datenarray ist ein No-op-Array und weist nicht nach, dass das Board validiert wurde. Verwenden Sie die eigentliche Moderatorenliste zur Bestätigung.

<a id="endpoint-16"></a>

### Endpunkt 16

**GET /boards/{id}/users**

Listen Sie die Benutzer auf, die in der Benutzermitgliedschaftsrolle des Boards aufgezeichnet wurden.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die Board-ID von `GET /boards`. Bei einem Private-Board-Arbeitsablauf sollten Sie das beabsichtigte Board separat lesen und bestätigen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Benutzerbeziehungen wie Konto oder zulässiger Manager. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Benutzerliste. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalkappe 10. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Veröffentlicht auf dieser Benutzerliste gelesen. Verwenden Sie Konto- oder Manager- und zulässige verschachtelte Benutzerbeziehungen. Dies ist nicht include=board. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data[].id` als Benutzer-IDs. Überprüfen Sie `GET /boards/{id}/moderators` separat, wenn Sie jemanden bestätigen, der möglicherweise bereits Moderator ist. Die beiden Listen sind keine austauschbaren Teilnehmerlisten. Wenn Benutzer nicht auf der Liste aufgeführt sind, bedeutet dies nicht, dass die Person keine Board-Rolle hat. Verwenden Sie die entsprechenden Seiten beider Listen und bestätigen Sie das Board separat.

**Hinweise zur Nutzung**

- Bei diesem Vorgang wird die Sortierung nicht veröffentlicht.
- Ein ungültiger `include`-Wert gibt keinen Fehler für diesen Vorgang zurück. Der Aufruf gibt 200 mit einem leeren `data`-Array zurück, die gleiche Antwort wie eine Liste ohne übereinstimmende Benutzer. Wenn eine Anforderung, die `include` verwendet, eine leere Liste zurückgibt, wiederholen Sie diese ohne `include`, bevor Sie den Schluss ziehen, dass die Liste leer ist.
- Ein leeres 200-Ergebnis ist kein Beweis dafür, dass das Board vorhanden ist, zugänglich ist oder keine anderen Teilnehmerrollen hat.

<a id="endpoint-17"></a>

### Endpunkt 17

**POST /boards/{id}/users**

Senden Sie einzelne Benutzer für eine Mitgliedschaft in einem privaten Board ein.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie ein PRIVATE Board, das der Anrufer verwalten darf. Ersetzen Sie 72102 durch seine ID und 48214 durch eine beabsichtigte Benutzer-ID des Kontos von `GET /users`. Testkonto verwenden und Zielgruppe bestätigen. Bevor Sie einen Benutzer hinzufügen, überprüfen Sie die bestehenden Listen USER und MODERATOR für dieses Board und zeichnen Sie jede vorhandene Rolle auf. Die Anforderung ist kein garantierter Vorgang zur Rollenkonvertierung.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| body | Text | Ja | JSON-Datenarray | Einzelne Benutzer-Identifizierungen, jede mit type=user und einer String-ID. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| Textfeld | Anforderung |
| --- | --- |
| data | Array von Identifizierungen. |
| `data[].type` | user, nicht userGroup oder board. |
| `data[].id` | Erforderliche Benutzer-ID von `GET /users` oder `GET /users/{id}`. |

**Antwort**

204 Kein Inhalt ohne Antworttext.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Datenobjekt fehlt/Feldtyp falsch/Entweder Typ oder ID fehlt. Überprüfe deine Eingaben. | Falsche Identifizierung. | [Geordnete Schritte](#error-members) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Öffentliche oder eingeschränkte Board-Sichtbarkeit verhindert diesen Pfad für das Hinzufügen von Benutzern. | [Geordnete Schritte](#error-member-visibility) |
| 400 | Objekt ist nicht vorhanden | Das ausgewählte Board konnte für diesen Vorgang nicht gefunden werden. | [Geordnete Schritte](#error-board-missing) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

1. Lesen Sie mit `learner:read` `GET /boards/72102/users` und vergleichen Sie die übermittelten Benutzer-IDs mit `data[].id` auf den entsprechenden Seiten. Diese Liste enthält Zeilen für die USER-Mitgliedschaft.
2. Wenn eine ID fehlt oder die Person bereits Moderator ist, lesen Sie ebenfalls &quot;`GET /boards/72102/moderators`&quot; und stimmen Sie mit derselben Benutzer-ID überein. Ein vorhandener Moderator kann nur in dieser Liste erscheinen, selbst wenn die Anfrage &quot;users-path&quot; HTTP 204 zurückgibt.
3. Notieren Sie, ob die Person als USER-Mitglied oder MODERATOR bestätigt ist. HTTP 204 ist kein Beweis dafür, dass eine neue USER-Zeile erstellt wurde oder dass ein vorhandener Moderator in ein normales Mitglied konvertiert wurde.
4. Bestätigen Sie die ausgewählten privaten Board-Mitglieder und die gewünschten Personen mit dem autorisierten Board-Eigentümer oder Moderator in der Benutzeroberfläche. Verkleinern Sie einen Moderator nicht und ändern Sie nicht die Board-Sichtbarkeit, nur um eine ID in der USER-Liste erscheinen zu lassen.

**Hinweise zur Nutzung**

- Das BODY-Element ist ein Array der Benutzer-Identifizierung, trotz des brettförmigen Referenzschemas.
- Dies ist nicht der Arbeitsablauf für die Freigabe von Benutzergruppen auf dem privaten Board und akzeptiert keine userGroup-Identifizierungen.
- Ein leeres Datenarray ist ein 204-No-op vor der Board-Validierung. sie nicht als Zugriffs- oder Existenztest verwenden.

<a id="endpoint-18"></a>

### Endpunkt 18

**POST /boards/{id}/reportAbuse**

Melden Sie das ausgewählte Board für den unterstützten Moderationsarbeitsablauf.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine aktive Board-ID von `GET /boards`, und überprüfen Sie, ob es sich um das Board handelt, das der Teilnehmer melden möchte. Senden Sie keinen Beitrag, keinen Kommentar oder keine Antwort-ID.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

201 Erstellt ohne Antwortkörper.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Board nicht gefunden::`<boardId>`; Das Board muss für diese Aktion aktiv sein. | [Geordnete Schritte](#error-board-missing) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Prüfe das 201-Ergebnis für die beabsichtigte Board-Aktion. Dieser Vorgang gibt keine Berichts-ID zurück und stellt keinen Leseendpunkt für den Berichtsstatus in diesen fünf Gruppen bereit.

**Hinweise zur Nutzung**

- Für die Board-Berichterstattung wird kein JSON-Grundkörper veröffentlicht. Berichte zum Veröffentlichen/Kommentieren/Beantworten von Inhalten verwenden unterschiedliche JSON-Textvorgänge.
- Fügen Sie keinen nicht dokumentierten Berichtstext hinzu oder versprechen Sie, dass die Moderation allein von dieser Antwort aus abgeschlossen wird.

<a id="endpoint-19"></a>

### Endpunkt 19

**POST /boards/{id}/views**

Registrieren Sie eine Ansichtsaktion für das ausgewählte Board.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die zurückgegebene Board-ID und den Teilnehmerkontext, der sie anzeigen darf. Ein zur Bestätigung gelesenes Detail benötigt `learner:read`.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort `data.id`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Veröffentlicht, aber ignoriert von dieser Nicht-Body-Antwort-Operation. Lassen Sie es aus. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antwortkörper.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Der Verweis veröffentlicht include, aber dieser Vorgang ignoriert es und gibt keinen verknüpften Ressourcentext zurück. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 401 | Unberechtigter Zugriff | Das Board ist für den Aufrufer für diese Aktion nicht sichtbar. | [Geordnete Schritte](#error-board-missing) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `GET /boards/72101` mit `learner:read`, und überprüfen Sie `attributes.viewsCount`, wo es zurückgegeben wurde. Andere Aktivitäten können auch den Zähler wechseln. Der Leistungsindikator ist keine Identifizierung für Schreibvorgänge.

**Hinweise zur Nutzung**

- Ein körperloses 200-Bit ist ein Erfolg, kein JSON-Analysefehler.
- Verwenden Sie keine wiederholten Aufrufe als Strategie zum erneuten Schreiben mit unsicherem Schreiben, oder gehen Sie davon aus, dass ein zurückgegebenes Board mit include erweitert wird.

<a id="endpoint-20"></a>

### Endpunkt 20

**GET /social/board/{boardId}/user/search**

Suchen Sie in einem Board-Kontext nach Benutzerergebnissen, einschließlich Name/E-Mail-Snippet-Übereinstimmung.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Board-ID von `GET /boards` und einen Suchbegriff für die gewünschten Kontobenutzer. Bei einer unterstützten Erweiterung fordern Sie jeweils einen Modellpfad an.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| boardId | Pfad | Ja | Zeichenfolge | Board-ID von `GET /boards` oder eine Board-Erstellungsantwort. |
| Abfrage | Abfrage | Ja | Zeichenfolge | Suchbegriff. Diese Parametertabelle gibt keine Mindestzeichenlänge an. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Ein Pfad, z. B. model oder model.manager; höchstens sieben durch Punkte getrennte Segmente. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. |
| page[cursor] | Abfrage | Nein | Zeichenfolge | Verwenden Sie die in links.next zurückgegebene Fortsetzung, die innerhalb derselben Anfragesequenz unverändert bleibt. |
| filter.snippetTypes | Abfrage | Nein | Zeichenfolge; Standardname, E-Mail | Für Suchausschnitte verwendete Felder. Verwenden Sie die veröffentlichte Standardeinstellung, es sei denn, der Konto-Workflow benötigt eine weitere unterstützte Anforderung. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit searchResult-Ressourcen. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Cursor limit default/cap 10. Folgen Sie links.next und erstellen Sie keinen Cursor aus einer Benutzer-ID. |
| Paginierung | Bei diesem Vorgang wird kein Sortierparameter veröffentlicht. |
| Teilnehmer einschließen | Veröffentlicht. Verwenden Sie einen Pfad, z. B. model, und dann, sofern zulässig, eine separate Anforderung für model.manager. Durch Kommas kombinierte Erweiterungen werden hier nicht als allgemeine Mehrpfadabfrage behandelt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Verwenden Sie eine Seitenbegrenzung von nicht mehr als 10. | [Geordnete Schritte](#error-page) |
| 400 | Modellpfad ist nicht vorhanden/Modellpfad ist zu lang | Falscher Include-Pfad oder mehr als sieben Pfadsegmente. | [Geordnete Schritte](#error-include) |
| 400 | Fehlender Parameter | Die erforderliche Abfrage fehlt. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie &quot;`data[].relationships.model.data.type`&quot; und &quot;id&quot;. Beheben Sie bei dieser Board-User-Suche die Benutzerverknüpfung, anstatt die searchResult-ID als universelles Benutzer-ID-Format zu behandeln. Mit include=model, match type=user und der verknüpften ID im Lieferumfang enthalten.

**Hinweise zur Nutzung**

- Das freigegebene searchResult-Modell weist eine polymorphe Modellbeziehung auf. Die Erweiterung dieses Vorgangs richtet sich an Benutzer, nicht an einen beliebigen Kurs oder Katalog aus einer anderen Suchfamilie.
- Snippets können Markierungsmarkierungen enthalten. Rendern Sie nur den gewünschten sicheren Anzeigeinhalt.
- Dieser Text erstellt keine Benutzerhinweise oder garantiert keine Benachrichtigung.

<a id="post"></a>

## APIs nach der Veröffentlichung

Erstellen und lesen Sie Dashboard-Inhalte, aktualisieren Sie eigene aktive Beiträge, senden Sie Umfrageauswahlen und verwenden Sie die separaten Abstimmungs- und Berichtsaktionen. Eine Beitrag-ID ist nicht ihre Board-ID und die lesbaren Zähler sind keine schreibbaren Fortschrittsfelder.

<a id="endpoint-21"></a>

### Endpunkt 21

**GET /boards/{id}/posts**

Listen Sie Beiträge unter dem ausgewählten Board auf, wobei Status und Datumsreihenfolge bei Bedarf explizit angegeben werden.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie die Board-ID von `GET /boards` oder `GET /boards/{id}` ab. Verwenden Sie den Teilnehmerkontext, der zum Lesen dieses Boards zulässig ist.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Übergeordnete Board-ID von `GET /boards`; keine POST-ID. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Verwandte Pfade für Beiträge, z. B. übergeordnete und erstellte Pfade. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge | Zulässig: dateCreated, dateUpdated, -dateCreated, -dateUpdated. Senden eines expliziten Werts; finden Sie in der Notiz zur Standardreihenfolge. |
| IDs | Abfrage | Nein | durch Kommas getrennte Postleitzahlen; max. 10 | Beitrags-IDs aus der Beitragsliste dieses Boards oder eine Beitragsdetailantwort; bleibt die übergeordnete Einschränkung bestehen. |
| filter.state | Abfrage | Nein | Zeichenfolge | Zulässige Filterwerte: AKTIV, GELÖSCHT. Legen Sie ACTIVE explizit für die aktive Beitragsansicht fest. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit Post-Ressourcen. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz Standard 0/10, normaler Abschluss 10. Höchstens 10 ID-Abfrageeinträge. |
| Paginierung | Senden Sie eine der vier unterstützten Datumssortierungen explizit. dateUpdated bezieht sich auf die Informationen zur letzten Aktivität/Aktualisierung. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy; parent.createdBy oder parent.skills für den Board-Kontext zu erweitern. userMentions wird als Benutzerverknüpfung zurückgegeben und kann eingeschlossene Benutzer zugeordnet haben. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 401 | Unberechtigter Zugriff | Das übergeordnete Board steht dem Anrufer nicht zur Verfügung. | [Geordnete Schritte](#error-post-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Mehr als zehn Abfrage-ID-Einträge. | [Geordnete Schritte](#error-ids) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Feldtyp falsch | Nicht unterstützter Status- oder Sortierabfragewert. | [Geordnete Schritte](#error-query-values) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data[].id` als POST-IDs. Verwenden Sie `relationships.parent.data` für jeden Beitrag, um seinen Board-Kontext beizubehalten. die Board-ID nicht aus der Post-ID rekonstruieren.

**Hinweise zur Nutzung**

- Wenn die Sortierung weggelassen wird, verwendet die Seitenauswahl die Aktivitätsreihenfolge der letzten Aktualisierung, während die zurückgegebene Seite nach dem Erstellungsdatum angeordnet ist. Verwenden Sie eine explizite Sortierung wie &quot;-dateCreated&quot;, um zu vermeiden, dass Sie sich auf diesen gemischten Standard verlassen.
- Verwenden Sie filter.state=ACTIVE für den beabsichtigten aktiven Feed. Die Filterung des fehlenden Status ist kein Versprechen einer reinen Active-Only-Auflistung.
- Ein Beitrag aus einem anderen Board wird hier nicht lesbar, nur weil er in einem ID-Stapel angezeigt wird.

<a id="endpoint-22"></a>

### Endpunkt 22

**POST /boards/{id}/posts**

Erstellen Sie einen Beitrag in einem Board als normalen Inhalt, eine Frage oder eine Umfrage.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie ein Board, das der Anrufer verwenden darf, und ersetzen Sie 72101 durch seine zurückgegebene ID. Überprüfen Sie die Aktivierung von Soziales Lernen, die Sichtbarkeit des Boards, die Veröffentlichungsberechtigung und den gewünschten Kurations-Workflow im Testkonto.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Übergeordnete Board-ID von `GET /boards` oder `GET /boards/{id}`. |
| body | Text | Ja | JSON-Datenobjekt | type=post; vorgesehener Text oder RichText und unterstützter postingtype/state. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | veröffentlichen. |
| `data.id` | Nicht erstellen. |
| `data.attributes.text` / RichText | Versendet den gewünschten Inhalt. Nicht leerer RichText hat Vorrang vor Text. |
| `data.attributes.postingType` | STANDARD, FRAGE oder UMFRAGE. Im Beispiel wird bewusst &quot;FRAGE&quot; gewählt. |
| `data.attributes.state` | Verwenden Sie ACTIVE, falls angegeben. ENTWURF, EINGESTELLT und GELÖSCHT werden hier nicht als Schreibwerte akzeptiert. |
| `data.attributes.otherData` | Erforderlich für POLL; eine JSON-Zeichenfolge, die Optionen enthält, kein Attributarray. |
| parent / createdBy | Der URI wählt das Board aus, und der Aufrufer stellt den Erstellungskontext bereit. Verwenden Sie diese Felder nicht, um Beiträge als einen anderen Teilnehmer oder an ein anderes übergeordnetes Element zu senden. |
| userMentions, counter, dates, myPoll, pollStats, myVoteStatus, isCurated | Verwenden Sie keine lesbaren Felder als Bearbeitungen. userMentions -Verknüpfungen werden durch diesen Text nicht weitergeleitet. |

**Antwort**

200 OK mit dem resultierenden Beitrag. Abgekürzte Form:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 401 | Unberechtigter Zugriff | Der Anrufer kann das ausgewählte Board nicht verwenden. | [Geordnete Schritte](#error-post-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Es wurde eine Erstellungs-ID angegeben. | [Geordnete Schritte](#error-content-id) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger bereitgestellter Status oder PostingType. | [Geordnete Schritte](#error-post-state) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | POLL ohne otherData. | [Geordnete Schritte](#error-poll-body) |
| 400 | Feldtyp falsch | Falsches Textfeld oder falscher Beziehungstyp. | [Geordnete Schritte](#error-body) |
| 403 | BAD_WORD_FOUND | In der Anforderung wurde ein nicht akzeptables Wort angegeben. | [Geordnete Schritte](#error-profanity) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Lesen hat `data.id` zurückgegeben, dann `GET /posts/{id}`. Überprüfen Sie Text, postingType, Status, übergeordnete Verknüpfung und alle zurückgegebenen angehängten Ressourcen. Eine ACTIVE-Anforderung ersetzt nicht die Konto- und Inhaltseinstellungen des Boards.

**Hinweise zur Nutzung**

- Die Erstellung gibt 200 mit einem Beitrag zurück, nicht einen leeren 201.
- Verwenden Sie für normalen Text postingType=DEFAULT mit demselben Anforderungsformat. Verwenden Sie für eine Frage &quot;FRAGE&quot;. Verwenden Sie für eine Umfrage das separate Beispiel unten.
- Versprechen Sie nicht, dass durch die Einstellung der Verknüpfung &quot;userMentions&quot; Tags oder Benachrichtigungen erstellt werden; dass die Verknüpfung nicht als Teil dieses Schreibtexts gesendet wird.

#### Erstellen einer Umfrage mit demselben Vorgang

Verwenden Sie die gleichen `learner:read` und `learner:write` Zuschüsse und eine zurückgegebene Board-ID. Dieses alternative Gremium ersetzt den oben genannten Fragenkörper. Die angezeigten Optionen-IDs sind Beispieldateien für Identifizierungen in den neuen Umfrageoptionen. Lesen Sie nach der Erstellung den zurückgegebenen Beitrag und verwenden Sie seine aktuellen Option-IDs für Umfragen.

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

Im Beispiel bleibt resourceId null und es wird keine Ressource an eine Option angefügt. Geben Sie nicht myPoll, um eine Stimme zu erstellen. Lesen Sie `GET /posts/{returnedPostId}`, und bestätigen Sie postingType und die zurückgegebenen otherData vor der Abstimmung.

<a id="endpoint-23"></a>

### Endpunkt 23

**GET /posts**

Lesen Sie einen Beitrag-Feed mit der ausgewählten Board-Kategorie, dem Board-Status und den Post-Filtern.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie das beabsichtigte Konto/den Kontext des Teilnehmers. Wenn Sie einen Feed über sichtbare Boards hinweg anzeigen möchten, wählen Sie explizit filter.board.category=allBoards aus. Abrufen einer ausgeschlossenen Ersteller-ID von `GET /users` oder `GET /user`.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Verwandte Pfade für Beiträge, z. B. übergeordnete und erstellte Pfade. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; default-dateCreated | Zulässig: dateCreated, dateUpdated, -dateCreated, -dateUpdated, relevance, -relevance. |
| filter.state | Abfrage | Nein | Zeichenfolge | Zulässige Filterwerte: AKTIV, GELÖSCHT. Legen Sie ACTIVE explizit für die aktive Beitragsansicht fest. |
| filter.board.state | Abfrage | Nein | Zeichenfolge; default ACTIVE | Zulässig: AKTIV, GELÖSCHT. |
| filter.board.category | Abfrage | Nein | Zeichenfolge | Zulässig: allBoards, myBoards. Omission wählt den Zweig MyBoards aus. |
| excludePostBy | Abfrage | Nein | Benutzer-ID-Zeichenfolge | Ersteller-ID von `GET /users` oder `GET /user`, deren Beiträge ausgeschlossen werden sollen. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Liste. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalkappe 10. Bei diesem Feed-Vorgang wird keine ID-Abfrage veröffentlicht. |
| Paginierung | Unterstützte Datumssortierungen sowie Relevanz und Relevanz Standarderstellungsdatum absteigend. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy; parent.createdBy oder parent.skills für den Board-Kontext zu erweitern. userMentions wird als Benutzerverknüpfung zurückgegeben und kann eingeschlossene Benutzer zugeordnet haben. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Feldtyp falsch | Nicht unterstützter Filter oder Sortierwert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Allgemeiner Fehler. Überprüfe deine Eingaben. | Ungültige, ausgeschlossene Ersteller-ID. | [Geordnete Schritte](#error-format) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie &quot;`data[].id`&quot; und die Verknüpfungen aller übergeordneten Boards. Verwenden Sie zurückgegebene POST-IDs, um Details, Kommentare, Abstimmungen und Berichte im selben Kontokontext zu erhalten.

**Hinweise zur Nutzung**

- Das Auslassen von filter.board.category fordert nicht den allBoards-Feed an. Verwenden Sie die Kategorie explizit.
- allBoards respektiert weiterhin den Anrufer-/Account-Kontext des Feeds; Es handelt sich nicht um einen anonymen Export.
- dateUpdated kann Post-Aktivitäten widerspiegeln, nicht nur eine Textbearbeitung.

<a id="endpoint-24"></a>

### Endpunkt 24

**GET /posts/{id}**

Lesen Sie einen ausgewählten Beitrag, seine Inhaltsattribute und die zugehörigen Informationen zu übergeordneten oder Erstellern.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie die POST-ID von `GET /boards/{id}/posts`, `GET /posts` oder ihre Erstellungsantwort ab. Bewahren Sie die Verknüpfung des übergeordneten Boards für spätere Aktionen auf.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Beginnen Sie mit parent oder createdBy und fügen Sie dann unterstützte verschachtelte Pfade hinzu. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Post-Ressource. Abgekürzte Form:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy; parent.createdBy oder parent.skills für den Board-Kontext zu erweitern. userMentions wird als Benutzerverknüpfung zurückgegeben und kann eingeschlossene Benutzer zugeordnet haben. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Beitrag für die angegebene Ressource nicht gefunden. | [Geordnete Schritte](#error-post-access) |
| 400 | Objekt ist nicht vorhanden | Das übergeordnete Board des Beitrags ist nicht verfügbar. | [Geordnete Schritte](#error-post-access) |
| 401 | Unberechtigter Zugriff | Auf das Board kann der Anrufer nicht zugreifen. | [Geordnete Schritte](#error-post-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `attributes.text`/richText, postingType, state und parent-Verknüpfung. Lesen Sie für eine Umfrage die JSON-Zeichenfolge unter `attributes.otherData`, um die tatsächlichen Optionen-IDs abzurufen, bevor Sie &quot;pollvote&quot; verwenden.

**Hinweise zur Nutzung**

- Sofern verfügbar, kann dieser Detailpfad aktive, Entwurfs- oder eingestellte Beiträge lesen. Dies ist nicht der Pfad zur gelöschten Liste nach der Veröffentlichung.
- resource und myPoll sind unter Attributen eingebettet; Sie sind keine `relationships.resource`- oder `relationships.myPoll`-Verknüpfung.
- Benannte Benutzer können ohne explizite Include-Abfrage im Include angezeigt werden. Übereinstimmung nach Typ und ID.

<a id="endpoint-25"></a>

### Endpunkt 25

**PATCH /posts/{id}**

Aktualisieren Sie einen aktiven Beitrag, der dem authentifizierten Teilnehmer gehört.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

GET Sie den aktuellen Beitrag und bestätigen Sie, dass der Anrufer der Eigentümer des Inhalts ist. Verwenden Sie die `data.id` sowohl im Pfad als auch im Haupttext. Senden Sie den gewünschten Volltextwert, auch wenn Sie ein anderes unterstütztes Attribut ändern.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |
| body | Text | Ja | JSON-Datenobjekt | type=post mit einer passenden ID und dem gewünschten Inhalt. |

**Anforderung**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.id` | Erforderlich. Die Beitrags-ID im Pfad wird zugeordnet. |
| `data.type` | veröffentlichen. |
| `data.attributes.text` / RichText | Immer den gewünschten Inhalt senden. Der ausgelassene Text wird zu einer leeren Zeichenfolge. non-empty richText hat Vorrang. |
| postingType / state | Falls angegeben, verwenden Sie DEFAULT, FRAGE oder POLL and ACTIVE. POLL erfordert otherData. |
| isPinned | Zeichenfolge wie &quot;true&quot; oder &quot;false&quot;, kein JSON-boolescher Wert. Das Ändern der Nadel erfordert eine besondere Berechtigung. finden Sie die Nadel-Regeln in den Verwendungshinweisen unten. |
| isAnswered | false kann eine Antwortmarkierung löschen. Beim Festlegen von &quot;true&quot; wird kein Kommentar als Antwort ausgewählt. Verwenden der Kommentar-PATCH isCorrectAnswer. |
| myPoll | Ignoriert; die separate Abstimmungsoperation verwenden. |
| userMentions, dates, counters, pollStats, myVoteStatus, isCurated | Keine gewöhnlichen Bearbeitungen durch diese PATCH. |

**Antwort**

200 OK mit dem resultierenden Beitrag. Abgekürzte Form:

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 401 | Unberechtigter Zugriff | Der Anrufer ist nicht der Eigentümer des Inhalts oder kann nicht auf das Board zugreifen. | [Geordnete Schritte](#error-auth) |
| 400 | Feld fehlt/Falscher Feldwert | Fehlende Body ID oder ID stimmen in der Anforderungs-Payload nicht überein. | [Geordnete Schritte](#error-content-id) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Inaktiver/nicht verfügbarer Beitrag oder ungültiger angegebener Status/PostingType. | [Geordnete Schritte](#error-post-state) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | POLL ohne otherData. | [Geordnete Schritte](#error-poll-body) |
| 400 | Feldtyp falsch | Falscher Feldtyp, einschließlich eines booleschen isPinned. | [Geordnete Schritte](#error-body) |
| 403 | BAD_WORD_FOUND | In der Anforderung wurde ein nicht akzeptables Wort angegeben. | [Geordnete Schritte](#error-profanity) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

`GET /posts/93101` und vergleichen Sie den beabsichtigten Text, den PostingType, den Status, die Nadel, die Antwortmarke und alle angeforderten Ressourcenänderungen. Überprüfen Sie zurückgegebene Werte, anstatt anzunehmen, dass jedes akzeptierte Feld geändert wurde.

**Hinweise zur Nutzung**

- Das Auslassen von Text ist keine Aktualisierung des beibehaltenen Texts. Lesen und senden Sie den gewünschten Inhalt vor dieser PATCH.
- Ein Board-Moderator oder ein Administrator ersetzt nicht die Post-Eigentümer-Anforderung für diese Inhaltsbearbeitung.
- **Nadel-Regeln.** Dieser Vorgang erfordert, dass der Aufrufer der Eigentümer des Beitrags ist. Um die Nadel zu ändern (senden Sie einen `isPinned`-Wert, der vom gespeicherten Wert abweicht), muss der Aufrufer auch ein Moderator des Boards oder ein Administrator sein. Wenn sich die Nadel ändert, ändert sich in der Anforderung nur die Nadel: Die anderen Attribute in derselben Anforderung, einschließlich `text`, werden nicht angewendet, und die gespeicherten Werte werden beibehalten. Sie können die Nadel in einer separaten Anforderung einer Inhaltsbearbeitung ändern. Das Senden der unveränderten Nadel oder das Weglassen von `isPinned` wird als normale Inhaltsbearbeitung behandelt. Durch das Anheften eines Beitrags werden die anderen angehefteten Beiträge des Boards aufgehoben.
- Eine Inhaltsbearbeitung eines POLL-Beitrags, der bereits Stimmen hat, wird mit einem Fehler abgelehnt. Lesen Sie die Antwort `title` und `source.info`.
- Bearbeiten Sie keine Optionsauswahl über myPoll; POST pollvote verwendet die eigentliche Abstimmungsoption-ID.

<a id="endpoint-26"></a>

### Endpunkt 26

**DELETE /posts/{id}**

Löschen Sie einen Beitrag über die unterstützte Löschaktion.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie den Zielbeitrag und behalten Sie seine ID, seinen Namen/Inhalt und die Board-ID von `relationships.parent.data` bei. Bestätigen Sie die zulässige destruktive Aktion in einem Testkonto.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

204 Kein Inhalt ohne JSON-Textkörper.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Die Beitrags-ID ist in diesem Konto nicht vorhanden. | [Geordnete Schritte](#error-object) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | post not found :: `<postId>`, einschließlich eines bereits gelöschten Ziels. | [Geordnete Schritte](#error-delete) |
| 401 | Unberechtigter Zugriff | Das ausgewählte übergeordnete Board oder die ausgewählte übergeordnete Aktion steht dem Anrufer nicht zur Verfügung. | [Geordnete Schritte](#error-post-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Abstimmung über die Beitragsliste des beibehaltenen übergeordneten Boards, z. B. `GET /boards/72101/posts?ids=93101&filter.state=DELETED`, sofern zulässig. Inspect hat den Status zurückgegeben, wenn ein gelöschter Datensatz angezeigt wird. Ein allein gelesenes fehlgeschlagenes Detail ist kein Beweis für das Löschen.

**Hinweise zur Nutzung**

- Die tatsächliche Erfolgsreaktion lautet 204, nicht das allgemeine 200-Post-Modell der Referenz.
- Das Löschen eines Beitrags ist nicht dasselbe wie das Entfernen der Stimme des Anrufers oder das Melden des Beitrags.

<a id="endpoint-27"></a>

### Endpunkt 27

**POST /posts/{id}/pollvote**

Senden Sie die ausgewählte Option des Anrufers für einen Umfragebeitrag.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Mit `learner:read` den Zielbeitrag GET, postingType=POLL zu überprüfen und die Optionen aus `attributes.otherData` zu lesen. Ersetzen Sie die Beitrags- und Option-IDs durch die Werte, die tatsächlich für diese Umfrage zurückgegeben wurden.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |
| optionId | Abfrage | Ja | Zeichenfolge | ID einer Option, die im Optionsarray &quot;`attributes.otherData`&quot; dieser Abstimmung zurückgegeben wird. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antwortkörper.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Die ausgewählte Option wurde nicht gefunden. Prüfen Sie den Beitrag, den Abstimmungstyp und die Option erneut. | [Geordnete Schritte](#error-poll-option) |
| 400 | Fehlender Parameter | Erforderliche optionId fehlt. | [Geordnete Schritte](#error-format) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Der Anrufer hat bereits über diese Umfrage abgestimmt. Es wird kein `source.info` zurückgegeben. | [Geordnete Schritte](#error-format) |
| 401 | Unberechtigter Zugriff | Das übergeordnete Board steht dem Anrufer nicht zur Verfügung. | [Geordnete Schritte](#error-post-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Mit `learner:read`, `GET /posts/93102` und überprüfen Sie `attributes.myPoll.optionId`, wenn sie zurückgegeben werden. Die Auswahl der Umfrageoptionen und die Abstimmung mit NACH OBEN/NACH UNTEN sind unterschiedliche Aktionen.

**Hinweise zur Nutzung**

- Keine Leiche. Reichen Sie myPoll JSON nicht ein und verwenden Sie keine POST-ID als optionId.
- Verwenden Sie eine Option aus der zurückgegebenen Umfrage, keine Beispieloption aus einem anderen Beitrag.
- Überprüfen Sie `attributes.myPoll.optionId` vor dem Senden. Ein Anrufer, der bereits über die Umfrage abgestimmt hat, erhält eine 400 mit dem generischen Titel und ohne Details, keine &quot;bereits gewählte&quot; Nachricht.
- Die Antwort gibt keine Ressourcenkennung für die Auswahl von Abfragen zurück.

<a id="endpoint-28"></a>

### Endpunkt 28

**POST /posts/{id}/reportAbuse**

Melden Sie den ausgewählten Beitrag mit einem erläuternden Grund.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

GET Sie den Beitrag und bestätigen Sie, dass der Teilnehmer beabsichtigt, diesen bestimmten Inhalt zu melden. Verwenden Sie die zurückgegebene POST-ID und einen eindeutigen Testkontogrund.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |
| body | Text | Ja | JSON-Datenobjekt | type=reportAbuse; den Grund unter &quot;Attribute&quot; angeben. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | reportAbuse |
| `data.attributes.reason` | Eine erklärende Zeichenfolge für den gewünschten Bericht. |
| `data.id` | Erstellen Sie keine Berichts-Identifizierung. Die Aktion wählt ihr Ziel aus dem Pfad aus. |

**Antwort**

201 Erstellt ohne Antwortkörper. Es wird keine Ressourcen- oder Berichts-ID &quot;reportAbuse&quot; zurückgegeben.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der Beitrag oder das übergeordnete Board ist nicht verfügbar. | [Geordnete Schritte](#error-post-access) |
| 401 | Unberechtigter Zugriff | Das übergeordnete Board steht dem Anrufer nicht zur Verfügung. | [Geordnete Schritte](#error-post-access) |
| 400 | Datenobjekt fehlt/Feldtyp falsch/Allgemeiner Fehler. Überprüfe deine Eingaben. | Fehlgeformter Berichtskörper. | [Geordnete Schritte](#error-body) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Prüfen Sie die 201-Antwort für das ausgewählte Ziel. Die fünf API-Gruppen bieten keine Berichtsstatus-GET für diese Aktion. Verwenden Sie den entsprechenden Social-Learning-Moderations-Workflow für das Follow-up.

**Hinweise zur Nutzung**

- Im Gegensatz zur Board-Berichterstattung akzeptiert dieser Inhaltsbericht einen separaten JSON-Text.
- Die Erfolgsantwort lautet 201 ohne den in der generischen 200-Deklaration des Verweises gezeigten Berichtsressourcentext.

<a id="endpoint-29"></a>

### Endpunkt 29

**POST /posts/{id}/vote**

Senden Sie eine UP- oder DOWN-Abstimmung über den ausgewählten aktiven Beitrag als authentifizierten Teilnehmer ein.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Geben Sie den Beitrag als GET ein und verwenden Sie die zurückgegebene ID. Sendet die Richtung explizit, anstatt euch auf eine UI-Beschriftung oder eine zurückgegebene Statusmarke zu verlassen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |
| Verfahren | Abfrage | Nein; explizit senden | Zeichenfolge; default UP | Zulässig: NACH OBEN, UNTEN. Die Referenzzeichen sind zwar erforderlich, aber es wird auf UP verzichtet. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antworttext, keine Nachbearbeitungsressource.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feldtyp falsch | Ein nicht unterstützter Aktionswert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der aktive Beitrag oder das übergeordnete Board ist nicht verfügbar. | [Geordnete Schritte](#error-post-access) |
| 401 | Unberechtigter Zugriff | Das übergeordnete Board steht diesem Anrufer nicht zur Verfügung. | [Geordnete Schritte](#error-post-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

`GET /posts/93101` und überprüfen zurückgegebene Abstimmungsinformationen und Zähler. Die Aktivität anderer Teilnehmer kann sich auch auf die Zähler auswirken, sodass es sich nicht um eine Anforderungstransaktions-ID handelt.

**Hinweise zur Nutzung**

- Keine Leiche. Das Schreiben von upVote-, downVote- oder myVoteStatus-Attributen ist nicht diese Aktion.
- Eine Abstimmung nach oben/unten unterscheidet sich von einer Auswahl der Umfrageoptionen.
- Verwenden Sie action=UP oder action=DOWN explizit.

<a id="endpoint-30"></a>

### Endpunkt 30

**DELETE /posts/{id}/vote**

Entfernen Sie die ausgewählte UP- oder DOWN-Abstimmungsaktion des Anrufers für den Beitrag.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die Zielpost-ID und die Richtung, die der Anrufer entfernen möchte. Überprüfen Sie zuerst den aktuellen Status, wenn Sie eine unsichere frühere Anforderung abstimmen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des Beitrags von `GET /boards/{id}/posts`, `GET /posts` oder eine Antwort nach der Erstellung `data.id`. |
| Verfahren | Abfrage | Nein; explizit senden | Zeichenfolge; default UP | Zulässig: NACH OBEN, UNTEN. Verwenden Sie die Richtung, die zum Entfernen vorgesehen ist. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antwortkörper.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | Der Beitrag ist noch nicht gewählt, wenn keine aufgezeichnete Abstimmung durch die Umzugskontrolle gefunden wird. | [Geordnete Schritte](#error-no-vote) |
| 400 | Feldtyp falsch | Ein nicht unterstützter Aktionswert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Nicht verfügbar: aktiver Beitrag oder übergeordnetes Board. | [Geordnete Schritte](#error-post-access) |
| 401 | Unberechtigter Zugriff | Das Board oder das Entfernen ist für diesen Anrufer nicht verfügbar. | [Geordnete Schritte](#error-post-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

`GET /posts/93101`&quot; mit demselben Teilnehmerkontext und stimmen die zurückgegebenen Abstimmungsinformationen ab. Gehen Sie nicht davon aus, dass der Anrufer eine Stimme nur deshalb entfernen kann, weil ein anderer Teilnehmer gewählt hat.

**Hinweise zur Nutzung**

- Dadurch wird eine Abstimmungsaktion entfernt, nicht der Posten.
- Es wird keine Leiche zurückgegeben. Analysieren Sie nicht die angekündigte Antwort des Verweises nach Abschluss dieser Aktion.
- Unterlassene Handlung gilt für UP; senden Sie die beabsichtigte Richtung explizit.

<a id="comment"></a>

## Kommentar-APIs

Lesen und erstellen Sie Kommentare unter einem Beitrag, aktualisieren Sie eigene Inhalte und verwenden Sie den Kontext des Fragenpfostens-Eigentümers für eine richtige Antwortmarke. Eine Kommentar-ID stammt aus der Kommentarliste des Beitrags und nicht aus der Antwortliste.

<a id="endpoint-31"></a>

### Endpunkt 31

**GET /posts/{id}/comments**

Listet Kommentare unter dem ausgewählten Beitrag mit unterstützten Status- und Datumsfiltern auf.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie die Beitrags-ID von `GET /posts` oder `GET /boards/{id}/posts` ab. Verwenden Sie den beabsichtigten Teilnehmerkontext und behalten Sie den Board-Link des Beitrags bei.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des übergeordneten Beitrags von `GET /posts` oder `GET /boards/{id}/posts`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Verwandte Kommentarpfade, z. B. &quot;parent&quot; und &quot;createdBy&quot;. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; default-dateUpdated | Zulässig: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| IDs | Abfrage | Nein | Kommagetrennte Kommentar-IDs; max. 10 | Kommentar-IDs, die für diesen Beitrag zurückgegeben wurden; Konto- und übergeordnete Einschränkungen bleiben erhalten. |
| filter.state | Abfrage | Nein | Zeichenfolge | Zulässig: AKTIV, GELÖSCHT. Senden Sie ACTIVE explizit für eine Ansicht mit aktivem Kommentar. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit Kommentar-Ressourcen. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalkappe 10. Höchstens 10 ID-Abfrageeinträge. |
| Paginierung | Vier unterstützte Datumssortierungen; default -dateUpdated |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy. Erweitern Sie parent.parent für das Board des Beitrags oder parent.parent.createdBy für den Ersteller, wenn er zurückgegeben wird. userMentions ist eine Benutzerverknüpfung, keine Editieranweisung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der Beitrag oder das übergeordnete Board ist nicht verfügbar. | [Geordnete Schritte](#error-comment-access) |
| 401 | Unberechtigter Zugriff | Die angegebene PostId ist für den Benutzer nicht zugänglich. | [Geordnete Schritte](#error-comment-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Mehr als zehn Abfrage-ID-Einträge. | [Geordnete Schritte](#error-ids) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Feldtyp falsch | Nicht unterstützter Status oder Sortierwert. | [Geordnete Schritte](#error-query-values) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data[].id` als Kommentar-IDs. Übergeordnete Verknüpfung für den Beitrag lesen und durch Verknüpfung für den Kommentareigentümer erstellen Befolgen Sie die Versatzseiten nach Bedarf.

**Hinweise zur Nutzung**

- Diese Liste gibt Kommentarressourcen zurück, nicht Antworten. Verwenden Sie `GET /comments/{id}/replies` für Antworten.
- Erwähnte Benutzer können zu Include hinzugefügt werden, selbst wenn include nicht vorhanden ist.
- Fehlende oder leere Kommentardaten sind kein uneingeschränktes Signal zum Löschen zwischengespeicherter übergeordneter Inhalte.

<a id="endpoint-32"></a>

### Endpunkt 32

**POST /posts/{id}/comments**

Erstellen Sie einen Kommentar unter dem ausgewählten aktiven Beitrag.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine zurückgegebene aktive Beitrags-ID in einem barrierefreien Board. Das Teilnehmertoken identifiziert den Kommentatersteller. die Beispiel-POST-ID durch das tatsächliche Ziel ersetzen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | ID des übergeordneten Beitrags von `GET /posts` oder `GET /boards/{id}/posts`. |
| body | Text | Ja | JSON-Datenobjekt | type=comment mit dem gewünschten Text oder RichText. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | zu kommentieren. |
| `data.id` | Nicht erstellen. |
| text / richText | Versenden Sie den gewünschten Inhalt. non-empty richText hat Vorrang. |
| otherData / isPinned / commentMarker | Optional eingegebene Felder. isPinned ist eine Zeichenfolge; commentMarker ist eine kontextspezifische Zeichenfolgenpositionsmarke, keine übergeordnete ID. |
| resource | Optionales `attributes.resource`-Objekt. Bei der Erstellung muss resource.data nicht leer sein. |
| Status, Datumsangaben, Zähler, createdBy, userMentions | Diese lesbaren Werte werden nicht als gewöhnliche Bearbeitungen bei der Inhaltserstellung weitergeleitet. Verwenden Sie den URI für das übergeordnete Element. |

**Antwort**

200 OK mit dem resultierenden Kommentar. Abgekürzte Form:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der aktive Beitrag oder der übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-comment-access) |
| 401 | Unberechtigter Zugriff | Das übergeordnete Board ist für den Teilnehmer nicht verfügbar. | [Geordnete Schritte](#error-comment-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Es wurde eine Erstellungs-ID angegeben. | [Geordnete Schritte](#error-content-id) |
| 400 | Feldtyp falsch/Datenobjekt fehlt/Allgemeiner Fehler. Überprüfe deine Eingaben. | Falsche Körperform oder eingegebene Felder. | [Geordnete Schritte](#error-body) |
| 400 | Feld fehlt | Das Datenfeld ist in der Ressource leer, wenn eine Ressource angegeben wird. | [Geordnete Schritte](#error-resource-data) |
| 403 | BAD_WORD_FOUND | In der Anforderung wurde ein nicht akzeptables Wort angegeben. | [Geordnete Schritte](#error-profanity) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Lesen hat `data.id` zurückgegeben, dann `GET /comments/{id}`. Überprüfen Sie Text, die Verknüpfung des übergeordneten Beitrags, die Verknüpfung des Erstellers und die beabsichtigte Ressource, sofern vorhanden.

**Hinweise zur Nutzung**

- Fügen Sie keine Erstellungs-ID hinzu und versuchen Sie nicht, einen anderen Ersteller mit &quot;createdBy&quot; auszuwählen.
- Das lesbare Statusfeld ist kein veröffentlichtes Statusübergangssteuerelement für diesen Kommentartext.
- Durch diesen Vorgang wird die Verknüpfung von userMentions nicht zu einer garantierten Tag- oder Benachrichtigungsaktion.

<a id="endpoint-33"></a>

### Endpunkt 33

**GET /comments/{id}**

Lesen Sie einen Kommentar und unterstützte zugehörige Beiträge oder Informationen zum Ersteller.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Kommentar-ID von `GET /posts/{id}/comments` oder eine Antwort auf die Kommentarerstellung. Verwenden Sie das Teilnehmer-Token des gewünschten Anrufers.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Kommentar-ID von `GET /posts/{id}/comments` oder die Erstellungsantwort `data.id`. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Beginnen Sie mit übergeordneten oder erstellten Beziehungen und erweitern Sie unterstützte Beziehungen. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Kommentar-Ressource. Abgekürzte Form:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy. Erweitern Sie parent.parent für das Board des Beitrags oder parent.parent.createdBy für den Ersteller, wenn er zurückgegeben wird. userMentions ist eine Benutzerverknüpfung, keine Editieranweisung. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 401 | Unberechtigter Zugriff | Die angegebene CommentId ist für den Benutzer nicht zugänglich. | [Geordnete Schritte](#error-comment-access) |
| 400 | Objekt ist nicht vorhanden | Ein Kommentarergebnis oder ein angefordertes verwandtes Ergebnis ist nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data.id`, `attributes.text`/richText, isCorrectAnswer und die Verknüpfung zum übergeordneten Beitrag. Eingebettete Ressourcenfelder unter `attributes.resource` lesen, nicht `relationships.resource`.

**Hinweise zur Nutzung**

- Ein Kommentareigentümer ist der verknüpfte &quot;createdBy&quot;-Benutzer. Der Eigentümer der Fragenpost ist eine andere Eigentümerprüfung für die Antwortmarkierung.
- Erwähnte Benutzer können auch in einem reinen Detailaufruf eingeschlossen zurückgegeben werden.

<a id="endpoint-34"></a>

### Endpunkt 34

**PATCH /comments/{id}**

Bearbeiten Sie den Inhalt des Kommentars als Eigentümer oder ändern Sie eine Marke für die richtige Antwort als Eigentümer des Fragenbeitrags.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie für das Beispiel mit dem Hauptinhalt das Teilnehmer-Token des Kommentarbesitzers. Lesen Sie den Kommentar und verwenden Sie die `data.id` sowohl im Pfad als auch im Text. Verwenden Sie für die Antwortmarkierung das unten stehende separate Beispiel für den Frageneigentümer.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Kommentar-ID von `GET /posts/{id}/comments` oder die Erstellungsantwort `data.id`. |
| body | Text | Ja | JSON-Datenobjekt | type=comment; Matching-ID unterstützte Inhaltsfelder oder eine Änderung der Antwortmarke. |

**Anforderung**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.id` / `data.type` | Kommentarkennung und type=comment werden zugeordnet. |
| text / richText | Inhaltsbearbeitungen erfordern den Eigentümer des Kommentars. Nicht leerer RichText hat Vorrang. |
| isCorrectAnswer | Boolesche Wert Um sie zu ändern, benötigen Sie den Eigentümer eines übergeordneten FRAGEPOSTS. |
| isPinned / otherData / commentMarker | Optional eingegebene Inhaltsfelder, sofern verwendet; isPinned ist eine Zeichenfolge. |
| resource | Verwenden Sie nur die beabsichtigte Ressourcenersetzung. Lesen Sie zuerst den aktuellen Inhalt. Ein leerer Ersatz darf nicht versehentlich versendet werden. |
| Status, Zähler, Datumsangaben, createdBy, userMentions | Nicht als normale Bearbeitung weitergeleitet. Ein Beitragsbesitzer, der nicht der Kommentareigentümer ist, erhält keine Inhaltsbearbeitungs-Berechtigung durch Antwortmarkierung. |

**Antwort**

200 OK mit dem resultierenden Kommentar. Abgekürzte Form zum Bearbeiten von Inhalten:

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feld fehlt/Falscher Feldwert | Fehlende Body ID oder ID stimmen in der Anforderungs-Payload nicht überein. | [Geordnete Schritte](#error-content-id) |
| 401 | Unberechtigter Zugriff | Dem Anrufer fehlt der Inhalt oder das Eigentum an der Antwortmarke. | [Geordnete Schritte](#error-answer) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Der Beitrag ist nicht vom Typ &quot;FRAGE&quot; für eine Antwortmarkierungsanforderung. | [Geordnete Schritte](#error-answer) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der aktive Kommentar- oder übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-comment-access) |
| 400 | Feldtyp falsch | Falsches Textkörperfeld. | [Geordnete Schritte](#error-body) |
| 403 | BAD_WORD_FOUND | In der Anforderung wurde ein nicht akzeptables Wort angegeben. | [Geordnete Schritte](#error-profanity) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

`GET /comments/112101` und vergleichen Sie den angeforderten Inhalt oder isCorrectAnswer. Wenn Sie Änderungen an den Antworten vornehmen, wird auch der übergeordnete Beitrag GET und inspect isAnswered angezeigt. Bestätigen Sie das Attribut, das tatsächlich zum zulässigen Vorgang dieses Aufrufers gehört.

**Hinweise zur Nutzung**

- Ein Frageposteigentümer, der nicht der Eigentümer des Kommentars ist, kann die Antwortmarke ändern, aber andere Kommentarattribute sind keine Inhaltsbearbeitungen in diesem Kontext.
- Die Änderung des Status in DELETED durch diesen Textkörper ist kein Löschen. `DELETE /comments/{id}` verwenden.
- Ein Ressourcenersatz kann sich auf die vorherige Anlage auswirken. Sendet bewusste Werte und liest das Ergebnis zurück.

#### Markieren einer Frageantwort

Dieser separate Text verwendet das Teilnehmertoken des **Fragepostbesitzers** mit `learner:read` und `learner:write`. Der Beitrag muss postingType=FRAGE aufweisen, und 112101 muss ein von `GET /posts/93101/comments` zurückgegebener Kommentar sein. Der Eigentümer des Kommentars kann ein anderer Teilnehmer sein.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

Verwenden Sie &quot;false&quot; anstelle von &quot;true&quot;, um die Markierung der Antwort aufzuheben. Wenn der Eigentümer des Beitrags nicht der Eigentümer des Kommentars ist, werden andere Kommentarfelder nicht zu Inhaltsbearbeitungen. Bestätigen Sie den zurückgegebenen Kommentar isCorrectAnswer und den Beitrag isAnswered über die unterstützten GETs.

<a id="endpoint-35"></a>

### Endpunkt 35

**DELETE /comments/{id}**

Löschen Sie den ausgewählten Kommentar über die unterstützte Löschaktion.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie den Kommentar und behalten Sie die zurückgegebene Kommentar-ID, die ID des übergeordneten Beitrags und den gewünschten Inhalt vor, bevor Sie ein zulässiges Testkonto löschen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Kommentar-ID von `GET /posts/{id}/comments` oder die Erstellungsantwort `data.id`. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

204 Kein Inhalt ohne Kommentar JSON body.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Die Kommentar-ID ist in diesem Konto-/Typkontext nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | Kommentar nicht gefunden :: `<commentId>`, einschließlich eines bereits gelöschten Ziels. | [Geordnete Schritte](#error-delete) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der aktive Kommentar-, Beitrag- oder Board-Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-comment-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Verwenden Sie ein separat autorisiertes Kommentardetail oder eine gelesene übergeordnete Kommentarliste, um den Status abzugleichen. Verwenden Sie z. B. `GET /posts/93101/comments?ids=112101&filter.state=DELETED`, wenn zulässig, und inspect hat `attributes.state` zurückgegeben.

**Hinweise zur Nutzung**

- Die tatsächliche Erfolgsantwort lautet 204 und nicht die generische 200-Kommentar-Antwort der Referenz.
- Ziehen Sie das Löschen nicht nur aus einem Rollen-/Zugriffsfehler hervor. Streichung und Streichung der Abstimmung sind getrennte Aktionen.

<a id="endpoint-36"></a>

### Endpunkt 36

**POST /comments/{id}/reportAbuse**

Melden Sie den ausgewählten Kommentar mit einem erläuternden Grund.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Kommentar-ID, die von der Kommentarliste des ausgewählten Beitrags zurückgegeben wird. Bestätigen Sie den gewünschten Kommentar und den aktiven übergeordneten Kontext, bevor Sie Berichte erstellen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Kommentar-ID von `GET /posts/{id}/comments` oder die Erstellungsantwort `data.id`. |
| body | Text | Ja | JSON-Datenobjekt | type=reportAbuse mit einer Begründung. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | reportAbuse |
| `data.attributes.reason` | Der beabsichtigte Berichtsgrund als Zeichenfolge. |
| `data.id` | Erstellen Sie keine Berichts-ID. Der URI identifiziert das Ziel. |

**Antwort**

201 Erstellt ohne Antwortkörper. Es wird keine Berichtsressourcen-ID zurückgegeben.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der Kommentar oder der aktive übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-comment-access) |
| 400 | Datenobjekt fehlt/Feldtyp falsch/Allgemeiner Fehler. Überprüfe deine Eingaben. | Fehlgeformter Berichtskörper. | [Geordnete Schritte](#error-body) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Prüfen Sie die 201-Antwort auf das beabsichtigte Ziel. Verwenden Sie den entsprechenden Social-Learning-Moderations-Workflow für das Follow-up; Diese Gruppe stellt keine GET zum Berichtsstatus bereit.

**Hinweise zur Nutzung**

- Die Erfolgsantwort lautet 201 ohne JSON-Berichtsressource, nicht das generische 200-Modell, das in der API-Referenz angezeigt wird.
- Verwenden Sie die Kommentar-ID, nicht die übergeordnete Beitrag-ID oder eine Antwort-ID.

<a id="endpoint-37"></a>

### Endpunkt 37

**POST /comments/{id}/vote**

Senden Sie die NACH-OBEN- oder NACH-UNTEN-Abstimmung des Teilnehmers zu einem aktiven Kommentar.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie den Zielkommentar und bestätigen Sie den beabsichtigten aktiven Post-/Board-Kontext. Verwenden Sie die Kommentar-ID und senden Sie die Abstimmungsrichtung explizit.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Kommentar-ID von `GET /posts/{id}/comments` oder die Erstellungsantwort `data.id`. |
| Verfahren | Abfrage | Nein; explizit senden | Zeichenfolge; default UP | Zulässige Werte: NACH OBEN, UNTEN. Die Auslassung gilt nach oben. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antworttext, keine zurückgegebene Kommentarressource.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feldtyp falsch | Nicht unterstützter Aktionswert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Nicht verfügbarer aktiver Kommentar oder übergeordneter Kontext. | [Geordnete Schritte](#error-comment-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

`GET /comments/112101` mit demselben Teilnehmerkontext und zurückgegebenen Abstimmungsinformationen und Zählern abstimmen. Verwenden Sie die Zähler nicht als Anforderungs-ID.

**Hinweise zur Nutzung**

- Keine Leiche. Die Antwortfelder upVote, downVote und myVoteStatus sind keine Eingabebestimmungsbefehle.
- Senden Sie die beabsichtigte Aktion explizit. sind nicht von der erforderlichen/Standardkombination der Referenz abhängig.

<a id="endpoint-38"></a>

### Endpunkt 38

**DELETE /comments/{id}/vote**

Entfernen Sie die beabsichtigte Aktion &quot;NACH OBEN&quot; oder &quot;NACH UNTEN&quot; des Anrufers aus dem Kommentar.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen Sie den Zielkommentar und stimmen Sie die Richtung ab, die dieser Teilnehmer entfernen möchte. Schließen Sie die Aktion des Anrufers nicht von der Abstimmung eines anderen Teilnehmers ab.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Kommentar-ID von `GET /posts/{id}/comments` oder die Erstellungsantwort `data.id`. |
| Verfahren | Abfrage | Nein; explizit senden | Zeichenfolge; default UP | Zulässige Werte: NACH OBEN, UNTEN. Passen Sie die beabsichtigte Entfernungsrichtung an. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antwortkörper.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | Der Kommentar wird noch nicht abgestimmt, wenn keine aufgezeichnete Abstimmung durch die Umzugskontrolle gefunden wird. | [Geordnete Schritte](#error-no-vote) |
| 400 | Feldtyp falsch | Nicht unterstützter Aktionswert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Nicht verfügbarer aktiver Kommentar oder übergeordneter Kontext. | [Geordnete Schritte](#error-comment-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

`GET /comments/112101` mit demselben Teilnehmerkontext und zurückgegebenen Abstimmungsinformationen abstimmen. Bewahren Sie den Kommentar selbst auf. Durch diese Aktion wird sie nicht gelöscht.

**Hinweise zur Nutzung**

- Unterlassene Handlung gilt für UP; senden Sie die beabsichtigte Richtung explizit.
- Erwarten Sie trotz des beworbenen Referenz-Antwortmodells keinen Kommentar-JSON-Körper.

<a id="reply"></a>

## APIs antworten

Setzen Sie einen Kommentar-Thread mit Antwort-IDs fort, die von der Antwortliste des Kommentars zurückgegeben werden. Inhaltsbearbeitungen zum Beantworten erfordern den Antworteigentümer. ein Kommentar- oder Beitragsbesitzer nicht automatisch der Antworteigentümer ist.

<a id="endpoint-39"></a>

### Endpunkt 39

**GET /comments/{id}/replies**

Listen Sie Antworten unter dem ausgewählten Kommentar mit unterstützten Status- und Datumsfiltern auf.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie die Kommentar-ID von `GET /posts/{id}/comments` ab und verwenden Sie den Teilnehmerkontext, der zum Lesen des Threads vorgesehen ist.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Übergeordnete Kommentar-ID von `GET /posts/{id}/comments`; keine Antwort-ID. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Verwandte Pfade wie parent und createdBy. |
| page[offset] | Abfrage | Nein | Ganzzahl; default 0 | Anzahl der zu überspringenden Datensätze. Verwenden Sie einen nicht negativen Wert. |
| page[limit] | Abfrage | Nein | Ganzzahl; default 10 | Normal maximal 10, mit oder ohne Include. Verwende ein positives Seitenformat. |
| sort | Abfrage | Nein | Zeichenfolge; default-dateUpdated | Zulässig: dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| IDs | Abfrage | Nein | durch Kommas getrennte Antwort-IDs; max. 10 | Antwort-IDs, die für diesen Kommentar zurückgegeben wurden; Konto- und übergeordnete Einschränkungen bleiben erhalten. |
| filter.state | Abfrage | Nein | Zeichenfolge | Zulässig: AKTIV, GELÖSCHT. Verwenden Sie AKTIV für die beabsichtigte Ansicht der aktiven Antwort. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit Ressourcen für Antworten. Abgekürzte Form:

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Versatz default 0/10; Normalkappe 10. Höchstens 10 ID-Abfrageeinträge. |
| Paginierung | Vier unterstützte Datumssortierungen; default -dateUpdated |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy. Erweitern Sie parent.parent für den Beitrag, dann parent.parent.parent für das Board. Lösen Sie jede zurückgegebene Beziehung nach Typ und ID auf. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Seitenlimit überschritten | Das Maximum für die normale Seite beträgt 10. | [Geordnete Schritte](#error-page) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Korrigieren Sie negative Seitenwerte und ungültige Abfragewerte. | [Geordnete Schritte](#error-format) |
| 401 | Unberechtigter Zugriff | Der Kommentar-/Board-Kontext ist für den Anrufer nicht zugänglich. | [Geordnete Schritte](#error-reply-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Mehr als zehn Abfrage-ID-Einträge. | [Geordnete Schritte](#error-ids) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Feldtyp falsch | Nicht unterstützter Status oder Sortierwert. | [Geordnete Schritte](#error-query-values) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data[].id` als Antwort-IDs. Lesen Sie die `relationships.parent.data` jeder Antwort für den übergeordneten Kommentar, und verwenden Sie dann den übergeordneten Link des Kommentars für den Beitrag.

**Hinweise zur Nutzung**

- Diese Liste gibt Antworten zurück, nicht die Kommentare der obersten Ebene des ausgewählten Beitrags.
- Benannte Benutzer können ohne explizite Include-Abfrage im Include angezeigt werden.
- Eine leere Seite ist kein universelles übergeordnetes Löschsignal.

<a id="endpoint-40"></a>

### Endpunkt 40

**POST /comments/{id}/replies**

Erstellen Sie eine Antwort auf den ausgewählten aktiven Kommentar.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Kommentar-ID aus der Kommentarliste des ausgewählten Beitrags. Überprüfen Sie den aktiven Kommentar und den verfügbaren Beitrag-/Board-Kontext. Das Teilnehmertoken identifiziert den Ersteller der Antwort.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Übergeordnete Kommentar-ID von `GET /posts/{id}/comments`. |
| body | Text | Ja | JSON-Datenobjekt | type=Antwort mit dem gewünschten Text oder RichText. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | antworten. |
| `data.id` | Nicht erstellen. |
| text / richText | den gewünschten Antwortinhalt senden; non-empty richText hat Vorrang. |
| otherData / isPinned | Optional eingegebene Felder. isPinned ist eine Zeichenfolge, kein JSON-boolean. |
| resource | Optionales flaches `attributes.resource`-Objekt; resource.data muss bei der Erstellung nicht leer sein. |
| Status, Zähler, Datumsangaben, createdBy, userMentions | Lesbare Werte werden nicht als normale Bearbeitungen zur Antworterstellung weitergeleitet. Der URI wählt den übergeordneten Kommentar aus. |

**Antwort**

200 OK mit der resultierenden Antwort. Abgekürzte Form:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Der aktive Kommentar- oder übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-reply-access) |
| 401 | Unberechtigter Zugriff | Das übergeordnete Board steht dem Anrufer nicht zur Verfügung. | [Geordnete Schritte](#error-reply-access) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Es wurde eine Erstellungs-ID angegeben. | [Geordnete Schritte](#error-content-id) |
| 400 | Feldtyp falsch/Datenobjekt fehlt/Allgemeiner Fehler. Überprüfe deine Eingaben. | Falsche Körperform oder eingegebene Felder. | [Geordnete Schritte](#error-body) |
| 400 | Feld fehlt | Das Datenfeld ist in der Ressource leer, wenn eine Ressource angegeben wird. | [Geordnete Schritte](#error-resource-data) |
| 403 | BAD_WORD_FOUND | In der Anforderung wurde ein nicht akzeptables Wort angegeben. | [Geordnete Schritte](#error-profanity) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Lesen hat `data.id` zurückgegeben, dann `GET /replies/{id}`. Überprüfen Sie Text, Ersteller, die Verknüpfungen zu übergeordneten Kommentaren und beabsichtigte Ressourcen.

**Hinweise zur Nutzung**

- Geben Sie bei der Erstellung keine Antwort-ID an oder verwenden Sie &quot;createdBy&quot;, um einen anderen Ersteller auszuwählen.
- Verwenden Sie das Shape public type=reply request . Lesbarer Status, Zähler und userMentions sind keine Erstellungssteuerelemente.

<a id="endpoint-41"></a>

### Endpunkt 41

**GET /replies/{id}**

Lesen Sie eine Antwort und den unterstützten zugehörigen Kommentar oder Erstellungskontext.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Antwort-ID von `GET /comments/{id}/replies` oder die Erstellungsantwort, keine Kommentar-ID der obersten Ebene.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Antwort-ID von `GET /comments/{id}/replies` oder Antwort `data.id` zum Erstellen einer Antwort. |
| mitrechnen | Abfrage | Nein | Zeichenfolge | Beginnen Sie mit parent oder createdBy, und erweitern Sie dann unterstützte Beziehungen. |

**Anforderung**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK mit einer Antwortressource. Abgekürzte Form:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Veröffentlicht. Beginnen Sie mit parent oder createdBy. Erweitern Sie parent.parent für den Beitrag, dann parent.parent.parent für das Board. Lösen Sie jede zurückgegebene Beziehung nach Typ und ID auf. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 401 | Unberechtigter Zugriff | Da CommentId für den Benutzer nicht zugänglich ist, kann sie für diesen Antwortkontext zurückgegeben werden. | [Geordnete Schritte](#error-reply-access) |
| 400 | Objekt ist nicht vorhanden | Ein Antwortergebnis oder ein zugehöriges Ergebnis ist nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen | Ungültiger Include-Pfad. | [Geordnete Schritte](#error-include) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Lesen Sie `data.id` als Antwort-ID und `relationships.parent.data` als übergeordneten Kommentar. Lesen Sie `attributes.resource` direkt, falls vorhanden. Es handelt sich um ein eingebettetes Objekt und nicht um eine Beziehungs-Identifizierung.

**Hinweise zur Nutzung**

- Der Antworteigentümer ist der verknüpfte &quot;createdBy&quot;-Benutzer, nicht unbedingt der Beitrag- oder Kommentareigentümer.
- Erwähnte Benutzer können bei einem sauberen Lesevorgang in der eingeschlossen angezeigt werden.

<a id="endpoint-42"></a>

### Endpunkt 42

**PATCH /replies/{id}**

Bearbeiten Sie den Antwortinhalt als authentifizierten Antworteigentümer.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

GET Sie die aktuelle Antwort und verwenden Sie das Teilnehmer-Token des Antworteigentümers. Kopieren Sie die `data.id`-Datei sowohl in den Pfad als auch in den Haupttext und senden Sie die gewünschten Inhaltsänderungen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Antwort-ID von `GET /comments/{id}/replies` oder Antwort `data.id` zum Erstellen einer Antwort. |
| body | Text | Ja | JSON-Datenobjekt | type=reply mit passender ID und unterstützten Inhaltsfeldern. |

**Anforderung**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.id` / `data.type` | Zuordnungsantwort-ID und öffentlicher Typ=Antwort. |
| text / richText | Inhaltsbearbeitungen erfordern den Antwortbesitzer. Nicht leerer RichText hat Vorrang. |
| otherData / isPinned | Optional eingegebene Inhaltsfelder isPinned ist eine Zeichenfolge. |
| resource | Nur eine absichtliche Ersetzung von Ressourcen. Lesen Sie den aktuellen Anhang/Inhalt, bevor Sie ihn ändern. |
| Status, Zähler, Datumsangaben, createdBy, userMentions | Nicht als normale Bearbeitung weitergeleitet. Verwenden Sie diesen Text nicht für einen Lebenszyklus-Übergang oder eine garantierte Erwähnungsaktion. |

**Antwort**

200 OK mit der resultierenden Antwort. Abgekürzte Form:

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feld fehlt/Falscher Feldwert | Fehlende Body ID oder ID stimmen in der Anforderungs-Payload nicht überein. | [Geordnete Schritte](#error-content-id) |
| 401 | Unberechtigter Zugriff | Der Anrufer ist nicht der Antworteigentümer. | [Geordnete Schritte](#error-reply-access) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Die aktive Antwort oder der übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-reply-access) |
| 400 | Feldtyp falsch | Falsches eingegebenes Feld. | [Geordnete Schritte](#error-body) |
| 403 | BAD_WORD_FOUND | In der Anforderung wurde ein nicht akzeptables Wort angegeben. | [Geordnete Schritte](#error-profanity) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

`GET /replies/121101` mit dem beabsichtigten Teilnehmerkontext und vergleichen Sie die angeforderten tatsächlichen Inhalte, Nadeln und Ressourcenfelder. Lest die Werte zurück, anstatt anzunehmen, dass alle akzeptierten Felder geändert wurden.

**Hinweise zur Nutzung**

- Ein Beitragsbesitzer, Kommentareigentümer, Board-Moderator oder Administrator ist kein Ersatz für den Antworteigentümer auf dieser Inhalts-PATCH.
- `DELETE /replies/{id}` zum Löschen verwenden; -Status in diesem Inhaltstext nicht als Lebenszyklusbearbeitung weitergeleitet wird.
- Ein Austausch einer leeren Ressource kann sich auf die vorherige Anlage auswirken. Senden Sie absichtliche Werte und überprüfen Sie das Ergebnis.

<a id="endpoint-43"></a>

### Endpunkt 43

**DELETE /replies/{id}**

Löschen Sie die ausgewählte Antwort über die unterstützte Löschaktion.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Lesen und bestätigen Sie die Antwort und behalten Sie die tatsächliche übergeordnete Kommentar-ID aus der Verknüpfung vor, bevor Sie ein zulässiges Testkonto löschen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Antwort-ID von `GET /comments/{id}/replies` oder Antwort `data.id` zum Erstellen einer Antwort. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

204 Kein Inhalt ohne Antwort JSON body.

```http
HTTP/1.1 204 No Content
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Objekt ist nicht vorhanden | Die Antwort-ID ist in diesem Konto-/Typkontext nicht verfügbar. | [Geordnete Schritte](#error-object) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | Antwort nicht gefunden :: `<replyId>`, einschließlich eines bereits gelöschten Ziels. | [Geordnete Schritte](#error-delete) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Die aktive Antwort oder der übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-reply-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

Verwenden Sie ein separat autorisiertes Antwortdetail oder eine übergeordnete Antwortliste, die gelesen wird, um den Abgleichstatus zu erreichen. Verwenden Sie z. B. `GET /comments/112101/replies?ids=121101&filter.state=DELETED`, wenn zulässig, und inspect hat `attributes.state` zurückgegeben.

**Hinweise zur Nutzung**

- Die tatsächliche Antwort lautet 204, nicht das allgemeine 200-Antworten-Modell der Referenz.
- Ersetzen Sie nicht die übergeordnete Kommentar-ID oder leiten Sie das Löschen nur von einem Zugriffsfehler ab.

<a id="endpoint-44"></a>

### Endpunkt 44

**POST /replies/{id}/reportAbuse**

Geben Sie einen erläuternden Grund für die ausgewählte Antwort an.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie eine Antwort-ID, die von der Antwortliste des ausgewählten Kommentars zurückgegeben wird. Bestätigen Sie den Ziel- und den aktiven übergeordneten Kontext, bevor Sie ihn melden.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Antwort-ID von `GET /comments/{id}/replies` oder Antwort `data.id` zum Erstellen einer Antwort. |
| body | Text | Ja | JSON-Datenobjekt | type=reportAbuse mit einer Begründung. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**Anforderungstext**

Ersetzen Sie die Beispielwerte durch Werte für das Testkonto. Fügen Sie diese JSON-Datei als separaten Textkörper ein:

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| Textfeld | Anforderung |
| --- | --- |
| `data.type` | reportAbuse |
| `data.attributes.reason` | Der beabsichtigte Grund als Zeichenfolge. |
| `data.id` | Erstellen Sie keine Berichts-Identifizierung. Der Pfad wählt die Zielantwort aus. |

**Antwort**

201 Erstellt ohne Antwortkörper. Es wird keine Berichtsressourcen-ID zurückgegeben.

```http
HTTP/1.1 201 Created
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Die Antwort oder der aktive übergeordnete Kontext ist nicht verfügbar. | [Geordnete Schritte](#error-reply-access) |
| 400 | Datenobjekt fehlt/Feldtyp falsch/Allgemeiner Fehler. Überprüfe deine Eingaben. | Fehlgeformter Berichtskörper. | [Geordnete Schritte](#error-body) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |
| 400 | Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast. | Fehlerhaftes JSON oder unlesbarer Anforderungstext. | [Geordnete Schritte](#error-json-format) |

**Ergebnis bestätigen**

Prüfe das 201-Ergebnis für das beabsichtigte Ziel. Verwenden Sie den Moderations-Workflow für Soziales Lernen für das Follow-up; Für diese Gruppen wird keine Berichtsstatus-GET für diese Aktion gelegt.

**Hinweise zur Nutzung**

- Dieser JSON-Textvorgang meldet eine Antwort, nicht den übergeordneten Kommentar.
- Erwarten Sie nicht, dass der von der generischen 200-Antwort des Verweises beworbene Berichtsressourcentext vorhanden ist.

<a id="endpoint-45"></a>

### Endpunkt 45

**POST /replies/{id}/vote**

Senden Sie die Aktion &quot;NACH OBEN&quot; oder &quot;NACH UNTEN&quot; des Teilnehmers für die ausgewählte aktive Antwort.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Rufen Sie die Antwort-ID aus der Antwortliste des übergeordneten Kommentars ab und überprüfen Sie den beabsichtigten aktiven Kontext. Schicke die Richtung explizit.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Antwort-ID von `GET /comments/{id}/replies` oder Antwort `data.id` zum Erstellen einer Antwort. |
| Verfahren | Abfrage | Nein; explizit senden | Zeichenfolge; default UP | Zulässige Werte: NACH OBEN, UNTEN. Die Auslassung gilt nach oben. |

**Anforderung**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antworttext, keine Antwortressource.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Feldtyp falsch | Nicht unterstützter Aktionswert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Aktive Antwort oder übergeordneter Kontext nicht verfügbar. | [Geordnete Schritte](#error-reply-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

`GET /replies/121101` mit demselben Teilnehmerkontext und zurückgegebenen Abstimmungsinformationen und Zählern abstimmen. Die zurückgegebenen Zähler sind keine Anforderungstransaktions-ID.

**Hinweise zur Nutzung**

- Keine Leiche. Reichen Sie nicht die Attribute upVote, downVote oder myVoteStatus als Abstimmung ein.
- Senden Sie die Aktion explizit, anstatt sich auf die erforderliche/Standardkombination der Referenz zu verlassen.

<a id="endpoint-46"></a>

### Endpunkt 46

**DELETE /replies/{id}/vote**

Entfernen Sie die beabsichtigte Aktion &quot;NACH OBEN&quot; oder &quot;NACH UNTEN&quot; des Anrufers aus der Antwort.

**Zugriff und Rate**

| Element | Anforderung |
| --- | --- |
| Teilnehmerkontext | Verfügbar mit `learner:read`, `learner:write` |
| Admin-Kontext | Nicht verfügbar. Admin OAuth-Finanzhilfen autorisieren diesen Vorgang nicht. |
| Veröffentlichte Rate | 15 Anfragen pro Minute |

**Bevor Sie** anrufen

Verwenden Sie die Antwort-ID und die Richtung, die der Teilnehmer entfernen möchte. Überprüfen Sie den aktuellen Status, wenn Sie eine zuvor nicht eindeutige Anforderung abstimmen.

**Parameter**

| Name | Standort | Erforderlich | Typ/Standard | Verwendung und ID-Quelle |
| --- | --- | --- | --- | --- |
| id | Pfad | Ja | Zeichenfolge | Antwort-ID von `GET /comments/{id}/replies` oder Antwort `data.id` zum Erstellen einer Antwort. |
| Verfahren | Abfrage | Nein; explizit senden | Zeichenfolge; default UP | Zulässige Werte: NACH OBEN, UNTEN. Verwenden Sie die beabsichtigte Entnahmerichtung. |

**Anforderung**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Anforderungstext**

**Kein Text.** Verwenden Sie die angezeigten Pfad- und Abfrageparameter.

**Antwort**

200 OK ohne Antwortkörper.

```http
HTTP/1.1 200 OK
```

**Seitenumbruch, Sortierung und Einschließen**

| Funktion | Support |
| --- | --- |
| Paginierung | Nicht zutreffend. |
| Paginierung | Nicht zutreffend. |
| Teilnehmer einschließen | Für diesen Vorgang nicht veröffentlicht oder belegt. |
| Admin Include | Nicht verfügbar; Der Vorgang ist im Administratorkontext nicht verfügbar. |

**Fehler und nächste Schritte**

| HTTP | Antworttitel | Bedingung/Details | Fehlerbehebung |
| --- | --- | --- | --- |
| 401 | Unberechtigter Zugriff | Überprüfen Sie die Autorisierung der Teilnehmer und den zulässigen Zugriff. | [Geordnete Schritte](#error-auth) |
| 400 | Löschen fehlgeschlagen. Überprüfen Sie die Eingaben. | Die Antwort wird noch nicht abgestimmt, wenn bei der Umzugskontrolle keine registrierte Abstimmung gefunden wird. | [Geordnete Schritte](#error-no-vote) |
| 400 | Feldtyp falsch | Nicht unterstützter Aktionswert. | [Geordnete Schritte](#error-query-values) |
| 400 | Fehlerhafte Anforderung. URL überprüfen, Parameter und Kopfzeilen/Objekt ist nicht vorhanden | Aktive Antwort oder übergeordneter Kontext nicht verfügbar. | [Geordnete Schritte](#error-reply-access) |
| 400 | Nicht unterstützte Medientypen | Richtiges Akzeptieren und für JSON-Writes Inhaltstyp. | [Geordnete Schritte](#error-media) |

**Ergebnis bestätigen**

`GET /replies/121101` mit demselben Teilnehmerkontext und zurückgegebenen Abstimmungsinformationen abstimmen. Die Antwort bleibt bestehen. dies ist nicht der Löschvorgang.

**Hinweise zur Nutzung**

- Fehlgeschlagene Aktion gilt für UP. Verwenden Sie die Richtung, die eigentlich für das Entfernen vorgesehen ist.
- Erwarten Sie trotz des beworbenen Modells der Referenz keinen Kommentar oder eine Antwort auf JSON-Ressource.

<a id="errors"></a>

## Fehlerbehebung

Lesen Sie den HTTP-Status, den Titel und `source.info`, sofern vorhanden. Behandelte Anforderungsfehler können ein flaches Fehlerobjekt anstelle der kompakten Meta-Fehlerform verwenden, die in der API-Referenz angezeigt wird. Verwenden Sie nur Code oder errorId, wenn sie zurückgegeben werden. nicht jeder Fehler liefert sie. Erfolgreiche Antworten können auch `meta.errors` enthalten oder zugehörige Daten auslassen, die nicht aufgelöst werden konnten. Befolgen Sie die nummerierte Prozedur, die mit der Fehlertabelle des Vorgangs verknüpft ist.

<a id="error-auth"></a>

### 401: Unberechtigter Zugriff

**Zurückgegebene Informationen:** Der Teilnehmerkontext oder der zulässige Zugriff ist nicht ausreichend, oder Social Learning ist für das Konto oder den Anrufer nicht aktiviert. Alle geben den Titel &quot;`Unauthorized Access`&quot; ohne &quot;`source.info`&quot; zurück. Verwenden Sie daher die folgenden Schritte, um sie voneinander zu unterscheiden.

1. Integrationsadministrator: Überprüfen Sie die Teilnehmer-OAuth-Grants der Anwendung sowie die Region/das Konto, die/das für die Autorisierung verwendet wird. Erhalten Sie ein Teilnehmer-Kontext-Token anstelle eines Admin-Kontext-Tokens.
2. Entwickler: bestätigen Sie, dass der Autorisierungsheader vorhanden ist und das beabsichtigte Teilnehmer-Token verwendet. Protokollieren Sie das Token nicht.
3. Administrator oder Board-Teilnehmer: für einen Objektzugriffsfehler überprüfen Sie die Aktivierung von Soziales Lernen, die Zielgruppe des Boards, die Private-Board-Mitgliedschaft und den tatsächlichen Inhaltseigentümer in der Benutzeroberfläche.
4. Wenn es sich bei dem Fehler um ein Tokenformat- oder abgelaufenes Token-Problem handelt, korrigieren Sie die Autorisierung in der Integration. Ein Autor oder Board-Moderator kann ein Token nicht reparieren oder die Eigentümerschaft an Inhalten überschreiben.

<a id="error-page"></a>

### 400: Seitenlimit überschritten

**Zurückgegebene Informationen:** `source.info` können 10 enthalten.

1. Entwickler: Setzen Sie page[limit] auf einen positiven Wert von nicht mehr als 10 und starten Sie die beabsichtigte Seitensequenz erneut.
2. Behalten Sie die Filter, die Sortierung und den Include-Wert bei, während Sie der Sequenz folgen. Eine Offset-Liste nicht auf Cursor-Paging umschalten.
3. Keine Einstellung der Benutzeroberfläche des Administrators oder Autors ändert einen falsch formatierten Seitenwert; die Integration ist Eigentümer dieser Korrektur.

<a id="error-format"></a>

### 400: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen

**Zurückgegebene Informationen:** Die Anforderung kann einen ungültigen Seitenwert, Abfragewert, ID-Format oder eine ungültige Kombination aufweisen.

1. Entwickler: die genaue Methode, den Pfad /primeapi/v2, die Parameterschreibweise und die zulässigen Werte in der Operationstabelle überprüfen. Verwenden Sie Zeichenfolgen-IDs, die vom entsprechenden Erkennungsendpunkt zurückgegeben werden.
2. Entfernen Sie nicht unterstützte Abfrageparameter und korrigieren Sie negative Seitenwerte. Behalten Sie den erforderlichen Pfad als übergeordnetes Element und die Filter unverändert bei.
3. Wenn Sie ein Problem mit dem Zieldatensatz haben, bitten Sie den Administrator oder den Board-Teilnehmer, das Board/den Inhalt im Sozialen Lernen zu überprüfen. Bei einem Formatierungsproblem gibt es keine Korrektur der Benutzeroberfläche für Administratoren oder Autoren. die Integration muss die Anforderung korrigieren.

<a id="error-self"></a>

### 400: Benutzerkonflikt

**Zurückgegebene Informationen:** Benutzer in der Pfadvariablen stimmen nicht mit dem aktuellen Benutzer überein

1. Entwickler: `GET /user` mit demselben Teilnehmertoken aufrufen und `data.id` kopieren.
2. Verwenden Sie diese ID in `GET /socialProfiles/{id}/followed`. Verwenden Sie nicht die ID einer anderen Person oder eine ID, die von einem anderen Konto/Token stammt.
3. Integrationsadministrator: Korrigieren Sie den Autorisierungskontext, wenn die Anwendung als falscher Teilnehmer agiert. Eine Rolle in der Benutzeroberfläche eines Administrators oder Autors überschreibt nicht die Nur-Selbst-Regel.

<a id="error-object"></a>

### 400: Objekt ist nicht vorhanden

**Zurückgegebene Informationen:** Code kann OBJECT_DOESNT_EXIST sein; `source.info` identifiziert das nicht verfügbare Objekt oder den Wert.

1. Entwickler: die ID erneut vom Discovery-Endpunkt für diesen Ressourcentyp im selben Konto und in derselben Region abrufen.
2. Administrator oder Board-Teilnehmer: Überprüfen Sie, ob das beabsichtigte Board, der Inhalt, die Kenntnisse oder der Benutzer in der entsprechenden Benutzeroberfläche vorhanden und zugänglich sind. Bei Kenntnissen überprüft der Administrator die Definition der aktiven Kenntnisse.
3. Unterscheiden Sie bei einem sozialen Profil den Kontobenutzer von einem Benutzer mit Sozialstatistiken. Überprüfen Sie das Profil des Teilnehmers für soziales Lernen, anstatt davon auszugehen, dass jeder `GET /users`-Datensatz eine Antwort auf das soziale Profil garantiert.
4. Erstellen oder löschen Sie keinen Benutzer, um eine falsche ID zu korrigieren, und behandeln Sie nicht alle 400 oder 401 als Nachweis dafür, dass ein Objekt gelöscht wurde.

<a id="error-body"></a>

### 400: Datenobjekt fehlt/Feld fehlt/Feldtyp falsch

**Zurückgegebene Informationen:** Der Antworttitel identifiziert einen fehlenden Datenwrapper, ein Feld oder einen falschen Typ. Einige missgebildete Körper verursachen einen generischen Fehler. Überprüfe deine Eingaben.

1. Entwickler: mit dem separaten JSON-Beispiel des Vorgangs beginnen. Bei Ressourcenschreibvorgängen wird ein Datenobjekt verwendet. Mitgliedschaftsschreibvorgänge verwenden ein Datenarray von Identifizierungen.
2. Verwenden Sie JSON-Zeichenfolgen für IDs und den angegebenen Typ. Erforderliche Attribute beibehalten und PATCH-Textkörper-ID an den Pfad anpassen. JSON-boolesche Werte nur für boolesche Felder verwenden isPinned ist eine Zeichenfolge.
3. Fügen Sie kein Antwortobjekt mit Zählern und Datumsangaben als Schreibtext ein. Korrigieren Sie die JSON-Syntax und den Inhaltstyp.
4. Keine Aktion des Administrators oder der Benutzeroberfläche des Autors repariert fehlerhaftes JSON oder einen Typkonflikt. die Integration ist Eigentümer der Korrektur.

<a id="error-query-values"></a>

### 400: Feldtyp falsch

**Zurückgegebene Informationen:** `source.info` kann einen Abfrageparameter und seine zulässigen Werte benennen.

1. Entwickler: einen der genau zulässigen Werte in der Parametertabelle verwenden, einschließlich Groß-/Kleinschreibung.
2. Senden Sie bei Abstimmungen Aktion=NACH OBEN oder Aktion=NACH UNTEN explizit. Verwenden Sie für Sozialstatistiken allTime, 7, 14 oder 30 für filter.window.
3. Keine Einstellung der Administrator- oder Autoren-Benutzeroberfläche ändert einen Abfrageformatfehler; in der Integration korrigieren.

<a id="error-ids"></a>

### 400: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen

**Zurückgegebene Informationen:** Die maximale Anzahl von IDs, die gleichzeitig übergeben werden können, beträgt 10.

1. Entwickler: die ID-Abfrage in Listen mit maximal 10 durch Kommas getrennten IDs aufteilen. Verwenden Sie die Liste der unterstützten Ressourcen unter dem richtigen übergeordneten Element.
2. Bewahren Sie IDs als zurückgegebene Zeichenfolgen auf, und behalten Sie Konto, Region, Filter und Berechtigungen bei. Gehen Sie nicht davon aus, dass eine größere Seite ohne Einbeziehung die ID-Obergrenze erhöht.
3. Keine Benutzeroberflächenaktion des Administrators oder Autors ändert eine übergroße Abfrage. Durch die Integration muss der Batch reduziert werden.

<a id="error-board-body"></a>

### 400: Board-Anfragefelder

**Zurückgegebene Informationen:** Titel beinhalten eine fehlerhafte Anforderung. Überprüfen Sie URL, Parameter und Kopfzeilen, Falscher Feldwert und Feld fehlt. Beispiele für `source.info`: Sichtbarkeitstyp nicht erkannt; name darf nicht leer gelassen werden; Fehlende Board-ID.

1. Entwickler: einen nicht leeren Namen und eine erkannte Sichtbarkeit (PUBLIC, PRIVATE oder RESTRICTED) einschließen. Schließen Sie auf dem PATCH `data.id` ein, der dem Pfad entspricht.
2. Lassen Sie zum Erstellen `data.id` weg und geben Sie eine nicht leere Kenntnisverknüpfungsliste an, indem Sie aktive numerische Kenntnisse-IDs von `GET /skills` verwenden.
3. Administrator: Überprüfen Sie die ausgewählten Kenntnisse und die Berechtigungen zum Erstellen von Boards in den Einstellungen für Soziales Lernen. Eine gültige Körperschaft erteilt keine Berechtigung für die Board-Verwaltung.
4. Senden Sie state=DELETED oder state=RETIRED nicht als Board-Edit. Verwenden Sie den dokumentierten DELETE-Vorgang zum Löschen. Ein Autor kann einen Eigentums- oder Zugriffsfehler nicht überschreiben.

<a id="error-board-create"></a>

### 400: Board-Erstellung und Kompetenzzuordnung

**Zurückgegebene Informationen:** Beispiele: Kenntnisse müssen dem Board zugeordnet werden, ungültige Kenntnisse-IDs und eine Antwort auf ein nicht verfügbares Kenntnisobjekt ist nicht vorhanden.

1. Entwickler: `GET /boards` lesen, wobei filter.createdBy auf die Aufrufer-ID von `GET /user` festgelegt ist, und sort=-dateCreated. Prüfen Sie, ob ein Board mit der gewünschten Erstellung übereinstimmt, bevor Sie es erneut versuchen.
2. Administrator oder Board-Teilnehmer: Überprüfen Sie die neuesten Boards in Soziales Lernen und bestätigen Sie, ob ein Board ohne die beabsichtigte Qualifikationszuordnung erstellt wurde.
3. Entwickler und Administrator: Abrufen der IDs der aktiven Kenntnisdefinition von `GET /skills` und Korrigieren der Kenntnisverknüpfung. Verwenden Sie keine zusammengesetzten IDs für Kenntnisstufen.
4. Wenn das gewünschte Board vorhanden ist, verwenden Sie seine zurückgegebene ID auf einer zulässigen PATCH mit Namen, Sichtbarkeit und der gewünschten gültigen Kenntnisliste. Senden Sie keine weitere POST blind.

<a id="error-board-missing"></a>

### 400 / 401: Board nicht verfügbar

**Zurückgegebene Informationen:** Eine Active-Board-Aktion kann Board nicht zurückgeben::<id>; eine Detail-/Zugriffsprüfung kann &quot;Unberechtigter Zugriff&quot; zurückgeben.

1. Entwickler: Rufen Sie die Board-ID erneut von `GET /boards` im selben Konto und Teilnehmerkontext ab. Verwenden Sie keine Tastaturbefehl-ID oder POST-ID.
2. Administrator oder Board-Teilnehmer: Überprüfen Sie den aktuellen Status des Boards und die Zielgruppe im Sozialen Lernen. Bei einem privaten Board überprüfen Sie die tatsächliche Mitgliedschaft des Anrufers.
3. Verwenden Sie den für diesen Status und diese Berechtigung geeigneten Vorgang. Ein fehlender Listeneintrag oder Autorisierungsfehler allein ist kein Beweis für die Löschung.
4. Eine Autorenrolle oder ein Admin-Kontext-Token umgeht diese Vorgänge im Teilnehmerkontext nicht.

<a id="error-members"></a>

### 400: Board-Benutzer-Identifizierung

**Zurückgegebene Informationen:** Beispiele: Datenobjekt fehlt, Datenliste wird erwartet und Typ oder ID fehlt. Überprüfe deine Eingaben.

1. Entwickler: Geben Sie ein Datenarray an, dessen Einträge jeweils type=user und eine String-ID enthalten. Fügen Sie keine Board-Ressource oder userGroup-Identifizierungen ein.
2. Rufen Sie Benutzer-IDs von `GET /users` oder `GET /users/{id}` im Zielkonto ab, und korrigieren Sie fehlende oder falsche Identifizierungen.
3. Administrator oder Board-Teilnehmer: Überprüfen Sie das ausgewählte Board und die Personen in Soziales Lernen. Für Benutzer-Ergänzungen wählen Sie das beabsichtigte PRIVATE Board, kein öffentliches oder eingeschränktes Board.
4. Die Integration besitzt JSON-Formatierung. Änderungen der Administrator-/Autoren-Benutzeroberfläche können ein fehlerhaft formatiertes Datenarray nicht reparieren.

<a id="error-member-visibility"></a>

### 400: Benutzer können diesem Board-Typ nicht hinzugefügt werden.

**Zurückgegebene Informationen:** Benutzer können nicht hinzugefügt werden, da die Board-Sichtbarkeit öffentlich ist; oder Benutzer können nicht hinzugefügt werden, da die Board-Sichtbarkeit eingeschränkt ist.

1. Entwickler: `GET /boards/{id}` lesen und `data.attributes.visibility` überprüfen. `POST /boards/{id}/users` ist für die Mitgliedschaft als Benutzer eines privaten Boards vorgesehen.
2. Administrator oder Board-Teilnehmer: bestätigen, dass ein privates Board die beabsichtigte Zielgruppengrenze ist. Ändern Sie die Sichtbarkeit nicht, nur um einen Fehler ohne Genehmigung zu vermeiden.
3. Verwenden Sie `POST /boards/{id}/moderators` für einen zulässigen Moderator-Zusatz oder den Arbeitsablauf der administrativen Benutzeroberfläche für private Board-Benutzergruppen. nicht eine Gruppenmitgliedschaft für diese API erfinden.

<a id="error-delete"></a>

### 400: Löschen fehlgeschlagen. Überprüfen Sie die Eingaben.

**Zurückgegebene Informationen:** Ein bereits gelöschtes Ziel oder ein ungültiger Entfernungsstatus kann ein objektspezifisches, nicht gefundenes Detail erzeugen.

1. Entwickler: das Objekt oder die unterstützte übergeordnete Liste lesen, bevor ein weiterer Lösch-/Entfernungsversuch unternommen wird. Verwenden Sie die für diesen Ressourcentyp zurückgegebene ID.
2. Administrator oder Teilnehmer am Inhalt: Überprüfen Sie das Ziel im Sozialen Lernen und bestätigen Sie seinen aktuellen Status und die Eigentümerschaft.
3. Wenn die beabsichtigte Aktion bereits abgeschlossen ist, stimmen Sie den Anwendungsstatus ab, anstatt ihn wiederholt zu löschen. Wenn die Autorisierung fehlgeschlagen ist, verwenden Sie den autorisierten Inhaltseigentümer oder den Workflow für das Board; Ein Autor kann sie nicht überschreiben.

<a id="error-include"></a>

### 400: Ungültiger Include-Pfad

**Zurückgegebene Informationen:** Nativer Lesetitel: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen `source.info` Ungültiger Modellpfad: `<path>`. Titel der Board-Benutzer-Suche: Der Modellpfad ist nicht vorhanden oder der Modellpfad ist zu lang. Die Listen &#39;`moderators`&#39; und &#39;`users`&#39; sind eine Ausnahme: Ein ungültiges `include` für diese beiden Vorgänge gibt 200 mit einem leeren `data`-Array anstelle dieses Fehlers zurück.

1. Entwickler: kehren Sie zur sauberen Anforderung des Vorgangs zurück und fügen Sie dann eine aufgeführte Beziehung hinzu, z. B. &quot;createdBy&quot;, &quot;skills&quot;, &quot;parent&quot; oder &quot;model&quot;. Fügen Sie keine Daten, Beziehungen, eingeschlossen, Attribute oder eine ID in einen Include-Pfad ein.
2. Verwenden Sie für die Board-User-Suche einen durch Punkte getrennten Pfad pro Anfrage und nicht mehr als sieben Segmente. Kombinieren Sie die Erweiterungen nicht mit Kommas.
3. Belassen Sie Seite[Grenzwert] auf 10 oder niedriger und behalten Sie beim Lesen von Seiten die gleichen Filter, Sortierungs- und Kontokontexte bei.
4. Administrator oder Teilnehmer am Inhalt: Wenn eine gültige Beziehung ohne ein vollständiges Objekt aufgelöst wird, überprüfen Sie den Zugriff und das zugrunde liegende Objekt in der Benutzeroberfläche. Berechtigungen machen einen ungültigen Pfad nicht gültig und es gibt keine Korrektur der Benutzeroberfläche für Administratoren oder Autoren für einen falsch geschriebenen Include.

<a id="error-post-access"></a>

### 400 / 401: Beitrag oder übergeordnetes Board nicht verfügbar

**Zurückgegebene Informationen:** Beispiele: &quot;Beitrag nicht gefunden&quot; für die angegebene Ressource, &quot;Board nicht gefunden&quot; für die angegebene Ressource und &quot;Unberechtigter Zugriff&quot;.

1. Entwickler: Rufen Sie die Beitrags-ID von `GET /boards/{id}/posts` oder `GET /posts` im selben Teilnehmer-/Kontokontext ab. Behalten Sie die Board-ID von `relationships.parent.data` bei, anstatt die Post-ID aufzuteilen.
2. Administrator oder Teilnehmer am Inhalt: Überprüfen Sie den Beitrag und das übergeordnete Board in Soziales Lernen. Überprüfen Sie ihren aktuellen Status und die Zielgruppe des Anrufers oder das private Abonnement.
3. Verwenden Sie einen aktiven Beitrag für Abstimmungs-, Berichterstellungs-, Kommentarerstellung- und Content-PATCH-Workflows. Ein einzelner Lesevorgang nach dem Detail kann aktiven, entworfenen oder eingestellten Inhalt zurückgeben, wenn er verfügbar ist, aber nicht den Vorgang zum Löschen der Liste nach dem Auflisten.
4. Wenn das Problem auf den Zugriff oder das Eigentum an den Inhalten zurückzuführen ist, verwenden Sie den Arbeitsablauf der autorisierten Teilnehmer. Ein Autoren- oder Admin-Kontext-Token kann die Eigentümer von Inhalten im Teilnehmerkontext nicht überschreiben.

<a id="error-content-id"></a>

### 400: Content Write ID

**Zurückgegebene Informationen:** Erstellungstitel: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen mit der ID sollten beim Erstellen der Ressource nicht ausgefüllt werden. PATCH-Titel: Feld Fehlender oder falscher Feldwert, wobei die ID in der Anforderungs-Payload nicht gefunden wurde oder die ID in der Anforderungs-Payload nicht übereinstimmt.

1. Entwickler: &quot;`data.id`&quot; beim Erstellen eines Beitrags, eines Kommentars oder einer Antwort weglassen. Verwenden der übergeordneten ID im URI.
2. Kopieren Sie beim PATCH die zurückgegebenen `data.id`-Werte des Ziels in den Pfad und den Haupttext, wobei type=post, comment oder reply wie gewünscht beibehalten wird.
3. Ersetzen Sie keine übergeordnete ID, keinen anderen Ressourcentyp oder keine ID aus einem anderen Konto. Ein übergeordnetes Textelement ersetzt nicht das übergeordnete Pfadelement.
4. Keine Benutzeroberflächenaktion des Administrators oder Autors behebt eine Diskrepanz zwischen Pfad- und Körper-ID; die Integrationsanforderung zu korrigieren.

<a id="error-post-state"></a>

### 400: Beitragsstatus oder Ausschreibungstyp

**Zurückgegebene Informationen:** Titel: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen. Beispiele für `source.info`: Zulässige Zustände sind::ACTIVE oder das Details &quot;allowed-postTypes&quot;.

1. Entwickler: Verwenden Sie ACTIVE, wenn Sie den Status für einen Post-Write angeben. Verwenden Sie postingType DEFAULT, FRAGE oder POLL.
2. Verwenden Sie PATCH state=DELETED nicht als Löschanforderung. `DELETE /posts/{id}` verwenden.
3. Fügen Sie für eine Abfrage die erforderliche andere Daten-JSON-Zeichenfolge mit Optionen hinzu. Verwenden Sie für normalen Text oder eine Frage explizit den gewünschten postingType.
4. Administrator oder Teilnehmer am Inhalt: Überprüfen Sie die Board- und Kurationseinstellungen auf Veröffentlichungsaspekte. Die Integration muss weiterhin ungültige Status-/Typwerte korrigieren. Eine Autorenrolle kann einen Fehler bei der Textkörpervalidierung nicht überschreiben.

<a id="error-poll-body"></a>

### 400: Umfrageoptionskörper

**Zurückgegebene Informationen:** otherData ist erforderlich, wenn der Postentyp &quot;POLL&quot; lautet

1. Entwickler: Geben Sie otherData als JSON-Zeichenfolge an, die das Array der Abfrageoptionen enthält, und nicht als JSON-Array ohne Anführungszeichen in Attributen.
2. Verwenden Sie das Beispiel zur Erstellung von Umfragen, und behalten Sie die Identifizierungen numerischer Optionen innerhalb dieser Optionsdarstellung bei. Nachdem Sie den Beitrag erstellt haben, lesen Sie ihn zurück und verwenden Sie die Optionen, die tatsächlich zur Abstimmung zurückgegeben wurden.
3. Der Inhaltseigentümer überprüft die beabsichtigte Frage und die Optionen in der Benutzeroberfläche für soziales Lernen. Weder eine Änderung der Administrator- noch der Autoren-Benutzeroberfläche repariert eine falsch eingegebene JSON-Payload.

<a id="error-poll-option"></a>

### 400: Objekt ist nicht vorhanden

**Zurückgegebene Informationen: Die ausgewählte Option &quot;**&quot; wurde nicht gefunden.

1. Entwickler: `GET /posts/{id}` und überprüfen Sie postingType=POLL und die in `attributes.otherData` codierten Optionen.
2. Verwenden Sie die ID einer Option, die für die exakte Abstimmung in der Abfrage &quot;optionId&quot; zurückgegeben wird. Verwenden Sie keine POST-ID, keine Abstimmungs-ID oder keine Option aus einer anderen Umfrage.
3. Inhaltseigentümer oder Board-Teilnehmer: Überprüfen Sie, ob die beabsichtigte Umfrage im Sozialen Lernen vorhanden und zugänglich ist. Derselbe Fehler kann auftreten, wenn das Ziel keine brauchbare Umfrage ist. Überprüfen Sie daher den Beitrag erneut, anstatt davon auszugehen, dass nur die Option falsch ist.
4. Versuchen Sie nicht, über eine PATCH myPoll-Stelle abzustimmen. Verwenden Sie den Abstimmungsvorgang ohne Körper.

<a id="error-no-vote"></a>

### 400: Löschen fehlgeschlagen. Überprüfen Sie die Eingaben.

**Zurückgegebene Informationen:** Beispiele: post ist noch nicht abgestimmt, Kommentar ist noch nicht abgestimmt, Antwort ist noch nicht abgestimmt.

1. Entwickler: das beabsichtigte Ziel mit demselben Teilnehmertoken zu lesen und die von diesem Teilnehmer aufgezeichnete Abstimmungsaktion abzustimmen.
2. Senden Sie action=UP oder action=DOWN explizit für die Stimme, die Sie entfernen möchten. Kopieren Sie eine zurückgegebene Abstimmungsstatusmarke nicht blind in die Aktionsabfrage.
3. Teilnehmer oder Teilnehmer am Inhalt: Überprüfen Sie das ausgewählte Ziel und die Abstimmungsrichtung in der Benutzeroberfläche für Soziales Lernen. Die Stimme eines anderen Benutzers bedeutet nicht, dass dieser Teilnehmer eine Stimme entfernen kann.
4. Wenn keine Entfernung erforderlich ist, aktualisieren Sie den Anwendungsstatus, anstatt das DELETE erneut zu versuchen. Benutzeroberflächenberechtigungen für Administratoren/Autoren ersetzen nicht die Abstimmungsaktion des Anrufers.

<a id="error-profanity"></a>

### 403: BAD_WORD_FOUND

**Zurückgegebene Informationen:** In der Anforderung wurde ein nicht akzeptables Wort angegeben.

1. Inhaltseigentümer: Überprüfen Sie den eingereichten Text oder den Rich Text und ersetzen Sie unzulässige Formulierungen. Behalten Sie den beabsichtigten Diskussionskontext bei.
2. Entwickler: den korrigierten Textkörper mit der richtigen Ziel-ID und dem richtigen Typ senden. Versuchen Sie nicht, den unveränderten Text zu wiederholen, oder versuchen Sie nicht, die Prüfung mit einer anderen Rolle zu vermeiden.
3. Administrator oder Teilnehmer am Inhalt: Überprüfen Sie die entsprechende Richtlinie für Inhalte für Soziales Lernen im UI-Arbeitsablauf. Ein Autor kann diese Ablehnung nicht überschreiben oder den Inhalt einer anderen Person über eine Teilnehmer-PATCH bearbeiten.

<a id="error-comment-access"></a>

### 400 / 401: Kommentar oder übergeordneter Kontext nicht verfügbar

**Zurückgegebene Informationen:** Beispiele: &quot;Angegebene CommentId ist für Benutzer nicht zugänglich&quot;, &quot;Angegebene PostId&quot; ist für Benutzer nicht zugänglich, &quot;Ungültige commentId&quot; und &quot;Über-Objekt nicht gefunden&quot; Details.

1. Entwickler: Abrufen einer Kommentar-ID aus `GET /posts/{id}/comments` und Beibehalten der POST-ID aus der übergeordneten Verknüpfung. Verwenden Sie keine Antwort-ID als Kommentar-ID.
2. Administrator oder Teilnehmer am Inhalt: Überprüfen Sie den Beitrag, den Kommentar und das übergeordnete Board in Soziales Lernen. Überprüfen Sie ihren aktuellen Status und den Board-Zugriff des gewünschten Teilnehmers.
3. Verwenden Sie einen aktiven Kommentar in einem aktiven Beitrag-/Board-Kontext für Kommentaraktionen und die Antworterstellung. Verwenden Sie beim PATCH von Inhalten das Teilnehmer-Token des Kommentarbesitzers. für eine Änderung der Antwortmarkierung verwenden Sie das Teilnehmer-Token des Eigentümers des Fragenbeitrags.
4. Ein Fehler aufgrund eines fehlenden/nicht zugreifbaren Objekts wird nicht behoben, indem zu einem Admin-Kontext-Token gewechselt wird. Autoren können die Inhalte eines anderen Teilnehmers nicht außer Kraft setzen.

<a id="error-answer"></a>

### 400 / 401: Frageantwortmarkierung

**Zurückgegebene Informationen:** Titel: Fehlerhafte Anforderung. URL, Parameter und Kopfzeilen überprüfen, wobei &quot;Beitrag&quot; nicht vom Typ &quot;FRAGE&quot; (400) ist; Nicht autorisierter Zugriff (401) wegen unzureichendem Eigentum.

1. Entwickler: GET des übergeordneten Beitrags und bestätigen Sie `attributes.postingType`=FRAGE. Rufen Sie die Kommentar-ID aus der Kommentarliste dieses Beitrags ab.
2. Beitragsbesitzer: Verwenden Sie das Teilnehmertoken für den tatsächlichen Besitzer des Fragenbeitrags, der durch `relationships.createdBy.data` im gelesenen Beitrag identifiziert wird. Ersetzen Sie keinen Board-Moderator oder Administrator für den Eigentümer.
3. Senden Sie eine Kommentar-PATCH mit der Entsprechung `data.id`, type=comment, und dem booleschen Wert isCorrectAnswer. Wenn der Anrufer nicht der Eigentümer des Kommentars ist, senden Sie nur die beabsichtigte Änderung der Antwortmarke, nicht jedoch die Inhaltsbearbeitungen.
4. Bestätigen Sie, dass der zurückgegebene Kommentar isCorrectAnswer ist und der zurückgegebene Beitrag isAnswered ist. Eine Benutzeroberflächenrolle des Autors kann diese Besitzerprüfungen/Typprüfungen nicht außer Kraft setzen.

<a id="error-resource-data"></a>

### 400: Feld fehlt

**Zurückgegebene Informationen:** Datenfeld ist in der Ressource leer.

1. Entwickler: Wenn eine Kommentar-/Antworterstellung `attributes.resource` enthält, geben Sie eine nicht leere Zeichenfolge resource.data und die gewünschten typisierten Ressourcenfelder an. Senden Sie kein leeres Objekt als Anlage.
2. Verwenden Sie einen gültigen Ressourcenwert für das Testkonto und den unterstützten Upload-/Inhalts-Workflow. URLs von Platzhaltern werden bei Live-Schreibvorgängen nicht berücksichtigt.
3. Inhaltseigentümer oder Board-Teilnehmer: Überprüfen Sie, ob der beabsichtigte Anhang/Inhalt in der Benutzeroberfläche für soziales Lernen verfügbar ist.
4. Die Integration muss den fehlenden Datenwert korrigieren. Eine Änderung der Benutzeroberfläche eines Administrators oder Autors repariert nicht den JSON-Text.

<a id="error-json-format"></a>

### 400: Ungültiges Format für Attribute/Text angegeben. Überprüfen Sie die Nutzlast.

**Zurückgegebene Informationen:** Falsch formatierte JSON-Datei, unlesbarer Text oder falsche Feldformatierung.

1. Entwickler: beginnen Sie mit dem separaten JSON-Beispiel des Vorgangs und überprüfen Sie Anführungszeichen, Kommas, geschweifte Klammern und Feldtypen.
2. Senden Sie den dokumentierten JSON-Medientyp. Bewahren Sie IDs als Zeichenfolgen auf, booleans nur als booleans, wenn angegeben, und isPinned als Zeichenfolge.
3. Bestätigen Sie, dass eine PATCH `data.id` mit dem Pfad übereinstimmt und dass der Ressourcentyp korrekt ist.
4. Keine JSON-Fehlerkorrekturen durch den Benutzeroberflächenvorgang des Administrators oder Autors die Integration ist Eigentümer dieser Korrektur.

<a id="error-reply-access"></a>

### 400 / 401: Antwort oder übergeordneter Kontext nicht verfügbar

**Zurückgegebene Informationen:** Beispiele: &quot;Angegebene CommentId ist für Benutzer nicht zugänglich&quot;, &quot;Ungültige commentId&quot; und &quot;übergeordnetes Objekt nicht gefunden&quot; in einem Antwortkontext.

1. Entwickler: Abrufen der Antwort-ID von `GET /comments/{id}/replies`. Rufen Sie die übergeordnete Kommentar-ID aus dem übergeordneten Link der Antwort oder der Kommentarliste des ausgewählten Beitrags ab. Verwenden Sie keine Kommentar-ID als Antwort-ID.
2. Administrator oder Teilnehmer am Inhalt: Überprüfen Sie die Antwort, den Kommentar der übergeordneten Elemente, den Beitrag und das Board in Soziales Lernen. Bestätigen Sie den Zugriff des gewünschten Teilnehmers und den aktuellen übergeordneten Kontext.
3. Verwenden Sie für das PATCH von Antwortinhalten das Teilnehmertoken des Antworteigentümers. Verwenden Sie zum Erstellen einen aktiven übergeordneten Kommentar in einem verfügbaren Beitrag-/Board-Kontext.
4. In einer Fehlermeldung kann CommentId für einen Antwortpfad erwähnt werden. überprüfen Sie den Ressourcentyp und die übergeordneten IDs erneut. Autoren und Admin-Kontext-Token überschreiben die Prüfung des Antworteigentümers nicht.

<a id="error-media"></a>

### 400: Nicht unterstützte Medientypen

**Zurückgegebene Informationen:** Der unterstützte Anforderungs-/Antwortmedientyp stimmt nicht mit den Anforderungsheadern überein.

1. Entwickler: Akzeptieren senden: application/vnd.api+json;charset=UTF-8 für diese Vorgänge.
2. Senden Sie bei JSON-Textschreibvorgängen auch Content-Type: application/vnd.api+json;charset=UTF-8 und gültiges JSON. Fügen Sie keinen nicht dokumentierten Textkörper zu einer Nicht-Text-Aktion hinzu.
3. Bestätigen Sie die Methode und den regionalen /primeapi/v2-Endpunkt. Inspect stellt die eigentliche Antwort dar, anstatt davon auszugehen, dass jedes Medientypproblem den Status 406 aufweist.
4. Keine Einstellung der Administrator- oder Autoren-Benutzeroberfläche repariert einen Fehler im Anforderungsheader; die Integration ist Eigentümer dieser Korrektur.

<a id="workflows"></a>

## Workflows und FAQ

### Erstellen eines angemeldeten Social-Media-Threads

1. Rufen Sie das beabsichtigte Teilnehmer-Kontext-Token ab, und rufen Sie `GET /user` an, um die Anrufer-ID zu bestätigen.
2. Lesen Sie das soziale Profil des Teilnehmers oder die folgende Liste, wenn die Anwendung diese Ansichten benötigt. Diese Lesezugriffe sind nicht zwingend erforderlich für jede Board-Aktion.
3. Entdecken Sie aktive Boards mit `GET /boards`, indem Sie einen expliziten Status verwenden und sortieren. Überprüfen Sie die Sichtbarkeit des ausgewählten Boards und die Veröffentlichung von &quot;Zulässig&quot;, bevor Sie Schreibaktionen anzeigen.
4. Lesen Sie `GET /boards/{id}/posts` mit dem expliziten sort=-dateCreated-Wert und filter.state=ACTIVE. Verwenden Sie die zurückgegebenen POST-IDs.
5. Lesen Sie `GET /posts/{id}/comments`, dann `GET /comments/{id}/replies` mithilfe der zurückgegebenen Kommentar-IDs. Verwenden Sie eine übergeordnete Verknüpfung, um den gesamten Thread beizubehalten.
6. Erstellen Sie Inhalt mit der minimalen POST für die ausgewählte Ebene. Liest das resultierende Objekt mit seiner zurückgegebenen ID.
7. Bearbeiten von Inhalten, Markieren von Fragen und Antworten, Abstimmung, Auswahl von Umfragen, Favoriten und Berichterstellung als separate Vorgänge mit ihren eigenen Grants und Eigentümern.

### Board erstellen und wiederherstellen

1. Administrator: Soziales Lernen, Berechtigungen zum Erstellen von Boards, Zielgruppeneinstellungen und aktive Kenntnisse bestätigen.
2. Entwickler: Rufen Sie die Anrufer-ID von `GET /user` und die Kenntnisdefinitions-IDs von `GET /skills` ab. Verwenden von Name, Sichtbarkeit und einer nicht leeren gültigen Kenntnisverknüpfung in `POST /boards`; `data.id` weglassen.
3. Nach erfolgreichem Abschluss bewahren Sie die zurückgegebene Board-ID auf und lesen Sie sie zurück, um Attribute und Kenntnisse zu überprüfen.
4. Nach einem Fehler oder einer Zeitüberschreitung sollten Sie die vom Anrufer erstellten Boards überprüfen, bevor Sie die POST wiederholen. Ein Board kann ohne die beabsichtigte Qualifikationszuordnung existieren.
5. Wenn das gewünschte Board vorhanden ist, verwenden Sie eine zulässige PATCH mit entsprechender ID, dem Namen, der Sichtbarkeit und der korrigierten Kenntnisliste. Lesen Sie es zurück und bestätigen Sie den Zuordnungssatz.
6. Ändern Sie nicht die Zielgruppe oder löschen Sie ein teilweise erstelltes Board ohne den genehmigten Arbeitsablauf &quot;Board-Eigentümer/Administrator&quot;.

### Verwalten einer privaten Zielgruppe

1. Wählen Sie ein PRIVATES Board aus und bestätigen Sie, dass der Teilnehmer das beabsichtigte Abonnement verwalten darf.
2. Einzelne Benutzer-IDs von `GET /users` oder `GET /users/{id}` abrufen; userGroup-Identifizierungen nicht übergeben.
3. Senden Sie das Datenarray an `POST /boards/{id}/users`, und erwarten Sie einen bodyless 204.
4. Bestätigen Sie mit `learner:read` die USER-Mitgliedschaft über `GET /boards/{id}/users`. Überprüfen Sie die Moderatorenliste separat.
5. Verwenden Sie den Arbeitsablauf für die administrative Benutzeroberfläche für die Freigabe für private Board-Benutzergruppen. Ein Datenarray mit leeren Mitgliedschaften ist kein Existenz- oder Berechtigungstest.

### Frageantwort markieren und Markierung aufheben

1. Lesen Sie einen Fragenbeitrag und behalten Sie die Benutzer-ID des Beitragseigentümers aus der Verknüpfung createdBy bei.
2. Lesen Sie die Kommentare dieses Beitrags und wählen Sie die zurückgegebene Kommentar-ID aus.
3. Verwenden Sie den Kontext &quot;`learner:read`&quot; und &quot;`learner:write`&quot; des Fragenpost-Besitzers für eine Kommentar-PATCH mit isCorrectAnswer=true oder false.
4. Wenn der Beitragsbesitzer nicht der Kommentarbesitzer ist, behalten Sie die Anforderung bei der Änderung der Antwortmarke; Andere Inhaltsfelder werden in diesem Kontext nicht bearbeitet.
5. Lesen Sie den Kommentar isCorrectAnswer und der Beitrag isAnswered. Ersetzen Sie den Status &quot;Board-Moderator&quot; oder &quot;Administrator&quot; nicht durch den Status nach der Eigentümerschaft.

### Umfrageauswahl senden

1. Erstellen Sie den POLL-Beitrag mit einem anderen Datenoptionsarray mit Zeichenfolgenwert oder lesen Sie eine vorhandene barrierefreie Umfrage.
2. `GET /posts/{id}` und verwenden Sie eine Option, die für diese Abstimmung zurückgegeben wurde.
3. Senden Sie `POST /posts/{id}/pollvote?optionId=<actual-option-id>` ohne Text und `learner:write`.
4. Lesen Sie mit `learner:read` myPoll.optionId zurück, wo es zurückgegeben wurde. Die UPDATES und die UPDATES werden getrennt von den Abstimmungen ausgewählt. PATCH myPoll ist nicht der Auswahlvorgang.

### Fehlerbehebung bei leeren oder unvollständigen Ansichten

1. Integrationsadministrator: die Autorisierung des Teilnehmers, die Stipendien, die Kontoregion und die tatsächliche Anrufer-ID bestätigen.
2. Entwickler: den genauen Ressourcentyp und den ID-Discovery-Endpunkt überprüfen; Board-IDs sowie Kommentar-, Kommentar- und Antwort-IDs dürfen nicht vermischt werden.
3. Administrator oder Board-Teilnehmer: Überprüfen Sie die Aktivierung von Soziales Lernen, den Umfang/die Zielgruppe, den Board-Status und die private Mitgliedschaft in der Benutzeroberfläche.
4. Entwickler: einen expliziten Status, eine Sortierung und eine Feed-Kategorie verwenden. MyBoards/FavoriteBoards sind Active-Board-Ansichten. Durch Weglassen von /posts board.category wird die MyBoards-Verzweigung ausgewählt.
5. Inspect und separat erhältlich. Eine fehlende Beziehung oder partielle Erweiterung ist kein Beweis dafür, dass ein Objekt gelöscht wurde.
6. Verwenden Sie die verknüpfte geordnete Fehlerprozedur. Korrekte Anforderungsformate in der Integration versuchen Sie nicht, Token- oder JSON-Fehler über eine Rolle in der Benutzeroberfläche des Autors zu beheben.

### Häufig gestellte Fragen

**Kann ein Admin-Token diese Social-Learning-Vorgänge aufrufen?**
Anzahl Alle 46 Vorgänge sind Vorgänge, die Teilnehmer im Kontext betrachten. Admin-Stipendien sind keine Übermenge der Stipendien für Teilnehmer. Die Befugnisse der administrativen Benutzeroberfläche und der OAuth-Kontext der Anwendung sind verschiedene Steuerelemente.

**Sind Follower und Follower austauschbar?**
Anzahl /follow listet die Personen auf, denen der authentifizierte Benutzer folgt, und ist &quot;self-only&quot;. /followers listet Personen auf, die dem Pfad &quot;Benutzer&quot; folgen. Verwenden Sie diese Anweisungen auch dann, wenn eine kurze Referenzbeschreibung anders lautet.

**Kann ich eine Seitengröße von 100 ohne Include verwenden?**
Anzahl Das normale Seitenmaximum für diese Vorgänge ist 10, mit oder ohne Include. Übernehmen Sie keine Seitenlimits von einer anderen API-Familie.

**Nimmt jede POST eine Leiche?**
Anzahl Folgen, Board-Favoriten, Board-Berichte, Board-Ansichten, Umfrageauswahl und UP/DOWN-Abstimmungen sind Aktionen ohne POST. Bei den Vorgängen zum Erstellen von Ressourcen, Inhaltsbericht, Abonnement und PATCH werden die einzelnen Textkörper in den jeweiligen Abschnitten angezeigt.

**Gibt jeder erfolgreiche Schreibvorgang JSON zurück?**
Anzahl Löschungen und Mitgliedschaften/Moderatoren können 204 ohne einen Körper zurückgeben. Die Stimmen geben körperlose 200 zurück. Inhaltsberichte und nach Rückgabe von 201 ohne Text. Beim Entfernen der Favoriten wird ebenfalls 201 verwendet. Überprüfen Sie den vorgangsspezifischen Status.

**Kann ich ein Board ohne seinen Namen und seine Sichtbarkeit PATCH?**
Anzahl Senden Sie einen nicht leeren Namen, eine erkannte Sichtbarkeit und eine dem Pfad entsprechende Textkörper-ID. Wenn Sie eine Kenntnisbeziehung auslassen, werden die aktuellen Kenntniszuordnungen beibehalten. eine angegebene gültige Liste ersetzt die Gruppe.

**Warum wurde der Text von einem Post-PATCH entfernt?**
Ausgelassener Posttext kann eine leere Zeichenfolge werden. Lesen Sie den aktuellen Beitrag und senden Sie den gewünschten Text oder RichText, bevor Sie ein anderes unterstütztes Attribut ändern.

**Kann ich einen Kommentar oder eine Antwort löschen, indem ich den Status auf dem PATCH festlege?**
Anzahl Ihre Zuordnungen zum Schreiben von Inhalten gelten nicht für den Status als Lebenszyklusbearbeitung. Verwenden Sie den dokumentierten DELETE-Vorgang mit der richtigen Ressourcen-ID und dem zulässigen Kontext.

**Warum ist ein genannter Benutzer in einer sauberen Antwort enthalten?**
Die Benutzer können automatisch hinzugefügt werden. Behandeln Sie die enthaltenen Ressourcen als verwandte Ressourcen und suchen Sie nach Typ und ID. gehen nicht davon aus, dass bei einer sauberen Anforderung immer die enthaltenen Daten fehlen. Die Verknüpfung &quot;userMentions anfordern&quot; alleine stellt keine garantierte Erwähnung/Benachrichtigungsschrift her.

**Validiert ein leerer Board-Benutzer oder eine Moderatorenliste das Board?**
Anzahl Diese Lesevorgänge in der Liste können leere 200 zurückgeben, wenn keine übereinstimmenden Mitgliedschaftszeilen gefunden werden, einschließlich eines nicht vorhandenen Boards. Lesen und prüfen Sie das Board separat.

**Ist ein Sozialprofilergebnis ein Ersatz für`GET /users?`**
Nein. Ein Benutzer verfügt möglicherweise nicht über einen Datensatz für Sozialstatistiken, und der Social-Ranking-Pfad unterscheidet sich vom UI-Leaderboard mit dem Umfang. Verwenden Sie die Benutzer-APIs für die Benutzererkennung und das Social-Media-Profil für die entsprechende Ansicht der Sozialstatistik.

**Kann ich einen Cursor als permanenten Synchronisierungs-Checkpoint speichern?**
Anzahl Verwenden Sie es nur als Fortsetzung für denselben Anforderungskontext. Es ist kein dauerhafter Checkpoint oder ein exakt einmaliger Feed.

**Warum enthält ein Fehler nicht den erwarteten symbolischen Namen?**
Behandelte Fehler können einen lesbaren Titel und `source.info` liefern. code und errorId werden nicht einheitlich zurückgegeben. Verwenden Sie den HTTP-Status und die verfügbaren Felder. Fehler, die nicht gefunden wurden, können 400 und Zugriffsfehler 401 sein. Ich nehme nicht an, dass jeder Fall eines fehlenden Objekts 404 ist.

**Wer behebt ein Token, einen fehlerhaften Körper oder ein Besitzproblem?**
Der Integrationsadministrator verwaltet die Anwendungserteilung und -autorisierung und der Entwickler behebt Header/JSON/IDs. Der eigentliche Inhaltseigentümer führt eine Nur-Eigentümer-Bearbeitung durch. Eine Autorenrolle repariert kein Token und überschreibt nicht das Eigentum.

<a id="resources"></a>

## Weitere Informationsquellen

- [Entwicklerhandbuch](https://experienceleague.adobe.com/de/docs/learning-manager/using/integration/developer-manual)
- [Einstellungen und Moderation für Soziales Lernen in Admin](https://experienceleague.adobe.com/de/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [Lernerlebnis mit Social Learning](https://experienceleague.adobe.com/de/docs/learning-manager/using/learner/social-learning-web-user)
- [API-Referenz für die Kontoregion auswählen](#api-reference)
