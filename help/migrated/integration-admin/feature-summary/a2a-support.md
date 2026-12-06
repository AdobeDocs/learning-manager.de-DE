---
description: Verbinden Sie Ihre eigenen KI-Assistenten und Agententools direkt mit den Teilnehmerassistentenfunktionen von Adobe Learning Manager mithilfe des offenen Agent2Agent (A2A)-Protokolls.
jcr-language: en_us
title: A2A-Unterstützung
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Agent2Agent (A2A)-Unterstützung für Adobe Learning Manager

Adobe Learning Manager legt einen Teilnehmerassistenten-Agent, `almLearnerAssistant`, über das offene A2A-Protokoll. Jeder A2A-kompatible Client (einschließlich Ihrer eigenen benutzerdefinierten Agenten oder unterstützter KI-Assistenten von Drittanbietern) kann seine Funktionen erkennen und direkt mit den bestehenden Adobe Learning Manager OAuth-Anmeldedaten Ihres Unternehmens anrufen.

Der Agent kann Lernfragen beantworten, die auf dem Katalog Ihres Unternehmens basieren, personalisierte Lernpfade mit mehreren Kursen erstellen und die Teilnehmer mithilfe von Adobe Learning Manager durch die Arbeit führen - und das alles über eine standardmäßige, auffindbare Oberfläche.

## Was ist A2A, und warum spielt es hier eine Rolle?

Agent2Agent (A2A) ist ein offenes, herstellerneutrales Protokoll, mit dem unabhängige KI-Agenten die Fähigkeiten der anderen erkennen und direkt kommunizieren können, ohne dass eine benutzerdefinierte Punkt-zu-Punkt-Integration erforderlich ist. Anstatt eine maßgeschneiderte Verbindung für jeden KI-Assistenten zu erstellen, den euer Unternehmen einsetzt, muss die Integration nur einmal mit dem A2A-Protokoll durchgeführt werden. Jeder A2A-kompatible Client kann dann mit dem Lernassistenten von Adobe Learning Manager sprechen.

Das bedeutet, dass eure eigenen KI-Initiativen - interne Assistenten, Agent-Orchestrierungsplattformen oder unterstützte Tools von Drittanbietern - euren Mitarbeitern lernbezogene Hilfe anbieten können, ohne die Tools zu verlassen, die sie bereits verwenden.

## Deine Möglichkeiten mit der Integration

Die Karte der öffentlichen Makler von Adobe Learning Manager wirbt mit drei unterschiedlichen Qualifikationen. Jede Funktion ist einer speziellen Funktion hinter den Szenen zugeordnet, wird Ihnen jedoch als ein einziger, konsistenter Agent gelegt.


### Fragen und Antworten zum Lernen

**answer_assistant**

Beantwortet sachliche, konzeptionelle und inhaltsspezifische Lernfragen, die auf dem Adobe Learning Manager-Katalog Ihres Unternehmens basieren - Kurse, Zertifizierungen, Lernpläne und Arbeitshilfen. Kann ein bestimmtes Element zusammenfassen oder zwei nebeneinander vergleichen.

&quot;Was ist der Unterschied zwischen dem Kurs &quot;Agile Foundations&quot; und der Scrum Master-Zertifizierung?&quot;

### Personalisierte Lernpfade

**learning_path_assistant**

Führt eine geführte Unterhaltung durch, um das Ziel, die Zielrolle oder die Qualifikationslücke eines Teilnehmers zu verstehen, und erstellt einen gespeicherten, strukturierten, mehrgängigen Lernpfad - nicht nur eine einmalige Antwort.

&quot;Bereiten Sie mich auf eine Produktmanager-Rolle vor&quot;

### Anleitungen

**Knowledge_Assistant**

Schritt-für-Schritt-Anleitung zur Verwendung von Adobe Learning Manager als Teilnehmer: Registrierung für Kurse, Fortschrittsverfolgung, Abzeichen und Zertifikate. Aus der offiziellen Experience League-Dokumentation.

&quot;Wie registriere ich mich für einen Kurs in Adobe Learning Manager?&quot;

## Erste Schritte

1. Agentenkarte entdecken

   Rufen Sie die öffentliche, nicht authentifizierte Agentenkarte aus dem bekannten Erkennungspfad Ihrer Adobe Learning Manager-Domäne ab. Er teilt Ihrem A2A-Client den Namen, die Kenntnisse, die unterstützten Protokollversionen, den Endpunkt und die Art der Authentifizierung mit.

   `<your-alm-domain>` ist der Adobe Learning Manager-Host, bei dem sich Ihr Unternehmen anmeldet, z. B. `learningmanager.adobe.com` oder ein regionaler Host wie `learningmanagereu.adobe.com`. Verwenden Sie denselben Host für die Such-API und nehmen Sie den A2A-Endpunkt von der Karte, anstatt ihn selbst zu erstellen.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Authentifizieren mit Ihrem Adobe Learning Manager OAuth-Token

   Für jeden Aufruf nach der Erkennung ist ein gültiges Adobe Learning Manager-Zugriffstoken im Header &quot;`Authorization`&quot; erforderlich. Das Token muss *für den Teilnehmer* ausgestellt werden, für den der Agent eine Aktion ausführt. Wenn Ihr Unternehmen noch nicht über eine Token ausstellende Integration verfügt, finden Sie weitere Informationen unter [Abrufen eines Teilnehmerzugriffstokens](#obtain-token).

   ```
   Authorization: oauth <your-access-token>
   ```

3. Eine Nachricht senden

   POST einer JSON-RPC-Anforderung an die URL in `supportedInterfaces` der Agentenkarte. Im folgenden Beispiel wird A2A 1.0 (`SendMessage`) verwendet. Verwenden Sie `SendStreamingMessage` mit `Accept: text/event-stream`, um die Antwort inkrementell zu erhalten. Ältere A2A 0.3-Clients können weiterhin `message/send` / `message/stream` verwenden.

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. Lies die Antwort und halte das Gespräch am Laufen

   Fügen Sie dem Text des Agenten in der richtigen Reihenfolge bei, zeigen Sie Zitate an und senden Sie Nachfassungen mit den zurückgegebenen `contextId` (und `taskId`, wenn der Agent auf die Eingabe wartet).

## Agentenkarte, Qualifikationen und erweiterte Karte

Die Agentenkarte bei `/.well-known/agent-card.json` ist öffentlich und erfordert kein Token. Sie können sie zwischenspeichern, aber regelmäßig aktualisieren oder wenn ein angekündigter Endpunkt nicht mehr funktioniert, sodass Endpunkt- und Funktionsänderungen keine Clientversion erfordern. Ignoriere Felder, die du nicht kennst.

| Feld | Inhalt |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | Ein Eintrag pro Protokollversion, jeweils mit `url`, `protocolBinding` (`JSONRPC`) und `protocolVersion` (`1.0` und `0.3`). Beide Einträge verweisen derzeit auf dieselbe URL. Wählen Sie die Version aus, die der Version Ihres Kunden entspricht. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. Push-Benachrichtigungen werden nicht angekündigt. |
| `defaultInputModes` | `text/plain`, `application/json` (JSON wird für [Lernobjektverweise verwendet](#entities)) |
| `defaultOutputModes` | `text/plain` (strukturierte Daten wie Zitate werden als JSON-Datenteile bereitgestellt) |
| `securitySchemes` / `securityRequirements` | HTTP `bearer`-Authentifizierung mit dem Adobe Learning Manager-Zugriffstoken - siehe [Authentifizierung](#auth). Das Schema enthält derzeit auch `bearerFormat: "JWT"`; Adobe Learning Manager-Zugriffstoken sind **undurchsichtige Zeichenfolgen, keine JWTs**. Dekodieren oder validieren Sie sie daher nicht als JWTs. |
| `skills[]` | Die drei folgenden Qualifikationen mit jeweils `id`, `name`, `description`, `tags` und `examples`. Auf der erweiterten Karte werden die Kenntnisse aufgelistet, die für das Konto des angemeldeten Teilnehmers aktiviert sind. |

| Kenntnisse-ID | Name | Verwenden Sie es für |
| --- | --- | --- |
| `answer_assistant` | Antwortassistent | auf dem Katalog basierende Lernfragen Auffinden von Inhalten nach Thema, Kenntnissen oder Rolle Zusammenfassung eines Lernobjekts oder Vergleich von zwei oder mehr Lernobjekten. |
| `learning_path_assistant` | Learning Path Assistant | Multi-Turn-Konversation, die einen personalisierten, mehrgängigen Lernpfad hin zu einem Ziel oder einer Rolle aufbaut. |
| `knowledge_assistant` | Wissensassistent | Verwenden von Adobe Learning Manager *als Teilnehmer* (Registrierung, Fortschritt, Abzeichen, Zertifikate, Navigation), der von Experience League stammt. Nicht für Aufgaben als Administrator, Autor oder Manager vorgesehen. |

**Sie wählen die Kenntnisse nicht aus.** Jede Anforderung geht an denselben Endpunkt. Der Agent liest die neueste Nachricht des Teilnehmers und den Gesprächsverlauf und leitet sie an die richtige Funktion weiter. Leiten Sie die Wörter des Teilnehmers genau wie eingegeben weiter - fügen Sie keine Routinganweisungen wie &quot;Senden Sie dies an den Lernpfadassistenten&quot; hinzu.

### Öffentliche Karte und erweiterte (authentifizierte) Karte

Da `capabilities.extendedAgentCard` `true` ist, kann ein authentifizierter Client `GetExtendedAgentCard` (A2A 1.0) auf dem Agent-Endpunkt mit dem Token des Teilnehmers aufrufen:

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | Öffentliche Karte | Erweiterte Karte |
| --- | --- | --- |
| Anleitung | `GET /.well-known/agent-card.json`, kein Token | `GetExtendedAgentCard` mit dem Teilnehmerzugriffstoken |
| Aufgeführte Kenntnisse | Eine allgemeine Beschreibung der Möglichkeiten des Teilnehmerassistenten | Nur die für das Konto des Teilnehmers aktivierten Funktionen |
| Verwenden Sie es für | Erkennung vor der Anmeldung | Entscheidung, welche Funktionen angeboten werden sollen, sobald sich der Teilnehmer angemeldet hat |

Die Kenntnisse &quot;`id`&quot;, &quot;`name`&quot;, &quot;`description`&quot;, &quot;`tags`&quot; und &quot;`examples`&quot; in der erweiterten Karte können sich von der öffentlichen Karte unterscheiden und sich auch von Konto zu Konto unterscheiden. Dies wird erwartet. Verwenden Sie nach der Authentifizierung die erweiterte Karte und programmieren Sie keine Kenntnisse/IDs von der öffentlichen Karte. Kenntnisse sind in beide Richtungen informativ: -Anforderungen immer an denselben Endpunkt senden, und der Agent übernimmt das Routing.

## Authentifizierung {#auth}

| Eigenschaft | Wert |
| --- | --- |
| Kopfzeile | `Authorization: oauth <access-token>` (empfohlen). `Authorization: Bearer <access-token>` wird ebenfalls akzeptiert und entspricht dem auf der Agentenkarte angegebenen HTTP-Bearer-Schema. |
| Token-Typ | Ein **Teilnehmer** (Benutzerkontext)-Zugriffstoken für die Person, die den Assistenten verwendet. Der Agent antwortet wie dieser Teilnehmer mithilfe seiner Katalogsichtbarkeit, Registrierungen und gespeicherten Lernpfade. |
| Token-Format | Undurchsichtige Zeichenfolge. Behandeln Sie es als Geheimnis, und versuchen Sie nicht, es zu analysieren (der `bearerFormat: "JWT"`-Hinweis der Agentenkarte gilt nicht). |
| Tokenquelle | Eine Adobe Learning Manager OAuth-Anwendung in Ihrem Konto - siehe [Abrufen eines Teilnehmerzugriffstokens](#obtain-token) |
| Wer ist der Anrufer? | Das Konto und der Teilnehmer werden **nur** vom Zugriffstoken genommen. In Kopfzeilen oder im Anfragetext sind keine Identifizierungen für Konten oder Benutzer erforderlich, und gesendete Nachrichten werden ignoriert. |
| Erkennung | `/.well-known/agent-card.json` benötigt kein Token. |

**Behandeln abgelaufener Token.** Authentifizierungsfehler geben **HTTP 401** zurück, keinen JSON-RPC-Fehler. Der Antworttext hängt davon ab, warum das Token abgelehnt wurde:

| Situation | 401 body |
| --- | --- |
| Kein `Authorization`-Header oder kein wohlgeformtes Token | HTML-Fehlerseite (`Content-Type: text/html`) |
| Gut geformtes Token, das abgelaufen, widerrufen oder unbekannt ist | JSON (`Content-Type: application/json`), zum Beispiel `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

Dasselbe gilt für Streaming-Anforderungen: 401 wird als normale HTTP-Antwort zurückgegeben, nicht als Stream-Ereignis. Basieren Sie Ihre Logik allein auf dem Statuscode: unter einem beliebigen 401-Attribut das Token aktualisieren oder erneut abrufen und die Anforderung dann einmal wiederholen. Wenn der Wiederholungsversuch auch 401 zurückgibt, stoppen Sie und bitten Sie den Teilnehmer, sich erneut anzumelden. Ein 401, der durch einen fehlenden oder fehlgeformten Header verursacht wird, wird nicht durch Aktualisieren behoben. Überprüfen Sie daher, wie der Header aufgebaut ist. Analysieren Sie den Text nicht, oder hängen Sie von seinen Feldern ab, und verlassen Sie sich nicht darauf, dass ein `WWW-Authenticate`-Header vorhanden ist.

Kopieren Sie keine Browser-Cookies, Browser-Sitzungsinformationen oder andere vom Browser generierte Header in eine A2A-Integration, schreiben Sie keine Token fest und schreiben Sie keine Token in Protokolle oder fügen Sie sie in URLs ein. Wenn sich ein Teilnehmer abmeldet oder das Konto wechselt, löschen Sie alle zwischengespeicherten erweiterten Karten und den Konversationsstatus für ihn.

### Abrufen eines Teilnehmerzugriffstokens {#obtain-token}

Der A2A-Endpunkt verwendet den standardmäßigen Adobe Learning Manager OAuth 2.0-Autorisierungscodefluss. Alle OAuth-URLs verwenden dieselbe `<your-alm-domain>` wie die Agentenkarte. Ausführliche Informationen finden Sie im [Entwicklerhandbuch](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).

1. **Registrieren einer Anwendung.** Ein Integrations-Admin erstellt eine Anwendung in Adobe Learning Manager (*Integrations-Admin →-Anwendungen → Register*) mit Ihrer Umleitungs-URL und den Bereichen `learner:read` und `learner:write`. `learner:write` ist für Aktionen erforderlich, die die Daten des Teilnehmers ändern, z. B. für das Speichern eines personalisierten Lernpfads. Notieren Sie die `client_id` und `client_secret`.
2. **Teilnehmer senden, um sich anzumelden.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   Nach der Anmeldung wird der Teilnehmer mit einer `code` zu `redirect_uri` umgeleitet. Überprüfen Sie, ob `state` übereinstimmt.
3. **Code für Token austauschen** (Server-seitig):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   Die Antwort enthält `access_token`, `refresh_token` und `expires_in` (Sekunden). Speichern Sie das Aktualisierungstoken für diesen Teilnehmer sicher.
4. **Aktualisieren vor oder nach Ablauf** (und auf HTTP 401 vom Agent):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   Verwenden Sie `expires_in` aus der Antwort, um die nächste Aktualisierung zu planen, anstatt eine feste Lebensdauer anzunehmen. Wenn die Aktualisierung fehlschlägt, senden Sie den Teilnehmer über die erneute Anmeldung.

`client_secret` beibehalten und Token auf dem Server aktualisieren. Nur zum schnellen Testen kann ein Integrationsadministrator ein kurzlebiges Teilnehmertoken aus *Entwicklerressourcen → Zugriffstoken für Tests und Entwicklung* generieren. Verwenden Sie diese Token nicht in der Produktion.

## Protokollversionen (1.0 und 0.3)

Der gleiche Endpunkt dient beiden Versionen. Die Version wird vom Anforderungsheader &quot;`A2A-Version`&quot; ausgewählt: `A2A-Version: 1.0` für A2A 1.0 senden; Anforderungen ohne Header oder mit `A2A-Version: 0.3` werden als A2A 0.3 behandelt. Innerhalb einer Unterhaltung immer nur eine Version verwenden. Für neue Integrationen sollte 1.0 verwendet werden. Die Unterstützung für 0.3 wird aus Kompatibilitätsgründen bereitgestellt und kann in einer zukünftigen Version widerrufen werden.

| Konzept | A2A 1.0 empfohlen | A2A 0.3 (veraltet) |
| --- | --- | --- |
| Versionsüberschrift | `A2A-Version: 1.0` | weglassen |
| Senden (Sperren) | `SendMessage` | `message/send` |
| Senden (Streaming) | `SendStreamingMessage` | `message/stream` |
| Aufgabe abrufen/abbrechen | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| Benutzerrolle | `"role": "ROLE_USER"` | `"role": "user"` |
| Textteil | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| JSON-Datenteil | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| Stream-Ereigniswrapper | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| Aufgabenstatus | 0, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, ...`TASK_STATE_WORKING` | 0, `input-required`, `completed`, ...`working` |
| Antwort ohne Streaming | Aufgabe in `result.task` | Aufgabe direkt in `result`, mit `"kind": "task"`; Nachrichten tragen `"kind": "message"` |
| Erweiterte Agentenkarte | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| Ende des Zuges | Eine Statusaktualisierung mit dem Status &quot;`TASK_STATE_COMPLETED`&quot;, &quot;`TASK_STATE_INPUT_REQUIRED`&quot;, &quot;`TASK_STATE_FAILED`&quot;, &quot;`TASK_STATE_CANCELED`&quot; oder &quot;`TASK_STATE_REJECTED`&quot;; dann wird der Strom geschlossen | Statusaktualisierung mit `"final": true` |

Der Rest dieser Seite enthält A2A 1.0-Beispiele. wenden Sie die obige Zuordnung für 0,3 an.

## Senden von Anfragen

### Streaming-Anfrage

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### Nicht-Streaming-Anfrage

Verwenden Sie `"method": "SendMessage"` und `Accept: application/json`. Der Ruf kehrt zurück, sobald der Zug beendet ist. Antworten dauern in der Regel 5 bis 30 Sekunden. Legen Sie daher eine Clientzeitüberschreitung von mindestens 120 Sekunden fest.

### Anforderungsfelder

| Feld | Erforderlich | Hinweise |
| --- | --- | --- |
| `id` | Ja | JSON-RPC-Anforderungs-ID. Neuer Wert für jede Anforderung. |
| `message.messageId` | Ja | Neuer, einzigartiger Wert für jeden Zug. |
| `message.role` | Ja | `ROLE_USER` |
| `message.parts` | Ja | Ein Textteil mit der Teilnehmernachricht sowie ein optionaler JSON-Datenteil für Lernobjektverweise. Andere Teilearten (Dateien, Bilder, unformatierte Bytes) werden abgelehnt. |
| `message.contextId` | Nein | Beim ersten Zug auslassen - der Agent erstellt einen Zug und gibt ihn zurück. Senden Sie es bei jedem Follow-up. |
| `message.taskId` | Nein | Senden Sie sie, um eine Aufgabe zu beantworten, die auf die Eingabe wartet (`INPUT_REQUIRED`). Senden Sie niemals die ID einer abgeschlossenen Aufgabe. |
| `configuration` | Nein | Optionale A2A 1.0-Anforderungskonfiguration. `historyLength` schränkt die zurückgegebenen `history` ein (`0` gibt keine zurück). `returnImmediately: true` veranlasst `SendMessage`, sofort mit einer `TASK_STATE_WORKING`-Aufgabe zurückzukehren, die Sie dann mit `GetTask` abfragen. `acceptedOutputModes` wird ignoriert (Ausgabe ist immer Text plus JSON-Datenteile). Das 0.3-Feld &quot;`blocking`&quot; hat keine Auswirkungen auf 1.0-Anforderungen. |

## Unterhaltungen, Aufgaben und Aufgabenstatus

Die Arbeit wird als **Aufgaben** (`taskId`) in einer **Unterhaltung** (`contextId`) verarbeitet. Eine Unterhaltung kann viele Aufgaben enthalten, und eine Aufgabe kann sich über mehrere Runden erstrecken, während sie auf Eingabe wartet. Beide IDs werden im ersten Ereignis einer Streamingantwort und in `result.task` für eine Nicht-Streamingantwort zurückgegeben.

| Status | Bedeutung | Was der Kunde tun sollte |
| --- | --- | --- |
| `TASK_STATE_WORKING` | Die Antwort wird generiert. | Lesen Sie den Stream weiter. |
| `TASK_STATE_COMPLETED` | Die Wende ist getan. | Zeigen Sie die Antwort. Senden Sie eine neue Nachricht mit dem gleichen `contextId` und **Nr** `taskId`, um eine Nachverfolgung zu erhalten. |
| `TASK_STATE_INPUT_REQUIRED` | Der Agent hat den Teilnehmer etwas gefragt und wartet (typisch für Lernpfadgespräche). | Zeigen Sie die Frage. Senden Sie die Antwort des Teilnehmers mit dem gleichen `contextId` **und** dem gleichen `taskId`. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | Der Zug endete ohne Antwort. | Zeigen Sie einen Fehler an und lassen Sie den Teilnehmer es erneut versuchen. |
| Andere Zustände (z. B. `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | Wird derzeit von diesem Agenten nicht verwendet. | Falls empfangen, behandeln Sie es als das Ende des Zuges und zeigen Sie einen Fehler. |

Bei Nachfassungen, die nur die `contextId` enthalten, wird der Konversationsverlauf beibehalten, aber eine neue Aufgabe wird gestartet. `TASK_STATE_COMPLETED` ist das Ende eines Zuges, nicht unbedingt das Ende einer mehrgängigen Konversation.

Sie können eine Aufgabe später mit `GetTask` (`{"id": "<taskId>"}`) abrufen, wodurch die Aufgabe mit den vollständigen `history` und `artifacts` zurückgegeben wird. Fügen Sie `"historyLength": 0` hinzu, wenn Sie nur den aktuellen Status benötigen: `history` ist dann leer oder nicht vorhanden. Abbrechen einer ausgeführten Aufgabe mit `CancelTask` (`{"id": "<taskId>"}`); Die Aufgabe wird mit `TASK_STATE_CANCELED` zurückgegeben.

**Die Antwortform unterscheidet sich je nach Methode.** `GetTask` und `CancelTask` geben die Aufgabe *direkt* in `result` zurück. `SendMessage` schließt es in `result.task` ein:

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

Informationen zum Erstellen der Antwort aus einem `GetTask`-Ergebnis (z. B. nach `returnImmediately: true`) finden Sie unter Lesen von Nicht-Streaming-Antworten.

## Lesen von Streaming-Antworten

Die Antwort lautet Server-Sent Events. Jedes Ereignis ist eine Zeile, die mit `data:` beginnt und eine JSON-RPC-Antwort enthält. Ereignisse werden durch eine Leerzeile getrennt. Ereignisse können `\r\n` Zeilenenden verwenden - behandeln sowohl `\n\n` als auch `\r\n\r\n` als Trennzeichen. Netzwerk-Lesezugriffe können Ereignisse aufteilen oder kombinieren, sodass der Puffer bis zum Eintreffen eines vollständigen Ereignisses geteilt wird und dann seine JSON-Datei analysiert wird.

Im folgenden verkürzten Beispiel werden lange Ereignisse eingeschlossen, und `…` markiert ausgelassenen Inhalt zur Lesbarkeit. Auf der Verdrahtung ist jedes Ereignis eine einzelne `data:`-Zeile mit vollständiger JSON.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### Erstellen des Antworttexts

1. Jede `statusUpdate`-Nachricht enthält ein kleines **Stück** der Antwort (einige Wörter). Fügen Sie die `text` Teile in der Ankunftsreihenfolge hinzu.
2. **Überspringen von Text und strukturierten Rahmen in Nachrichten, deren `metadata.isFullResponse` `true` ist.** Am Ende eines Zuges sendet der Agent erneut eine konsolidierte Kopie der Antwort; wird die Antwort zweimal angezeigt. (Die Kopie kann auch leer sein.)
3. **Führen Sie `citations` Artefakte immer zusammen, einschließlich der Artefakte mit `isFullResponse: true`,**, die durch die Markennummer gekennzeichnet sind. Die konsolidierte Kopie wiederholt Zitate, die Sie möglicherweise bereits haben, und beim Zusammenführen nach Schlüssel werden die Duplikate entfernt. Einige Antworten liefern Zitate *nur* in der konsolidierten Kopie, sodass sie beim Überspringen verloren gehen. Siehe [Zitate](#structured).
4. Bei einigen Statusaktualisierungen ist &quot;`message`&quot; leer. Sie werden ignoriert.
5. Datenteile mit `"type": "reasoning"` sind Fortschrittshinweise zu den Aktivitäten des Agenten. `text` als Fortschrittsanzeige anzeigen oder ignorieren; sie sind nicht Teil der Antwort. Beispiel: `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}` `reasoningType` ist informativ und es werden möglicherweise neue Werte angezeigt.
6. Die Runde endet mit einer Statusaktualisierung in einem der in den Protokollversionen aufgeführten Rundenende-Zustände. der Strom wird dann geschlossen.

## Lesen von Nicht-Streaming-Antworten

`SendMessage` gibt `result.task` zurück, sobald der Zug abgeschlossen ist (abgekürzt; Felder wie `messageId` und `artifactId` werden ausgelassen, und `…` kennzeichnet ausgelassenen Inhalt):

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

Die Antwort lautet **nicht** in `status.message`. Design auf die gleiche Weise wie beim Streaming: verbinden Sie die `text` Teile der `ROLE_AGENT` Einträge in `history` der Reihe nach, wobei Einträge mit `metadata.isFullResponse: true` und leeren Einträgen übersprungen werden (`history` kann leere `{}` Objekte ohne `role` oder `parts` enthalten). Lesen Sie Zitate aus **allen** `citations` Artefakten, die nach Zitatnummer zusammengeführt werden. In Nicht-Streaming-Antworten enthalten die Zitat-Artefakte in der Regel alle `isFullResponse: true`, daher überspringen **sie nicht**, oder die Antwort enthält keine Quellen.

**Multiturn-Aufgaben.** Wenn Sie auf eine Aufgabe antworten, die auf eine Eingabe wartet (identisch mit `taskId`), enthält die zurückgegebene `history` weiterhin die Agentenmeldungen aus früheren Versionen dieser Aufgabe. Die eigenen Nachrichten des Teilnehmers sind nicht enthalten. Um nur die neue Antwort anzuzeigen, denken Sie daran, wie viele `history` Einträge die vorherige Antwort für diese Aufgabe hatte, und verarbeiten Sie nur die Einträge nach dieser Position.

## Zitate und strukturierte Daten

### Zitate

Der Antworttext enthält Marken wie `[^1]` oder `[^8][^9]`. Jede Marke wird durch ein Artefakt mit dem Namen &quot;`citations`&quot; aufgelöst. Sein Datenteil ordnet die Markennummer einem **Array** von Quellen zu (eine Marke kann auf mehrere Quellen verweisen). Beim Streaming kommt eine Erwähnung normalerweise zweimal an: einmal als Antwort-Streams und erneut in der konsolidierten Kopie (`isFullResponse: true`). In Nicht-Streaming-Antworten kann es *nur* in der konsolidierten Kopie angezeigt werden. Jedes `citations`-Artefakt wird immer verarbeitet, unabhängig von `isFullResponse`, wobei der Schlüssel von der Markennummer stammt. Duplikate werden also ausgeblendet und nichts geht verloren.

Die Quellfelder hängen davon ab, worauf die Antwort basiert:

| Antworttyp | Quellfelder | Anzeige |
| --- | --- | --- |
| Kataloginhalt (Kurse, Lernprogramme, Zertifizierungen, Arbeitshilfen) | `lo_id`, `lo_type`, `lo_name` | `lo_name` anzeigen. Weitere Informationen erhalten Sie unter `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` (z. B. `course:1234567`). Beachten Sie, dass `lo_id` eine numerische Zeichenfolge ist (z. B. `"1234567"`), während Entitätsverweise das Präfix verwenden. |
| Anleitungen (Experience League) | `document_name`, `document_url`, `url`, `document_id` | `document_name` anzeigen; Link zu `document_url` (Fallback `url`). Beide können `null` sein - zeigen Sie den Namen ohne Link an. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

Zitatdatenteile dürfen `"mediaType": "application/json"` enthalten oder nicht. Sie werden durch den Artefaktnamen &quot;`citations`&quot; und nicht durch &quot;`mediaType`&quot; identifiziert. Behandeln Sie alle anderen Felder in einem Zitat als intern und zeigen Sie sie nicht an.

### Strukturierte Rahmen

Neben Text und Zitaten kann der Agent strukturierte Rahmen als JSON-Datenteile innerhalb einer Statusmeldung oder als benannte Artefakte senden. Versenden Sie das Artefakt &quot;`name`&quot; oder &quot;`data.type`&quot;, und behalten Sie Text und Rahmen in der Reihenfolge, in der sie eintreffen. Ignoriere Typen, die du nicht erkennst. Rahmen werden auch in der konsolidierten `isFullResponse: true`-Kopie am Ende eines Zuges wiederholt. Wenn du diese Kopie (wie bei Text) überspringst, werden sie nicht mehr zweimal angezeigt. (Zitate sind die Ausnahme — siehe oben.)

| Typ | Wobei | Zweck |
| --- | --- | --- |
| `citations` | Artefaktname | Quellen für Antwortmarkierungen (oben) |
| `reasoning` | Datenteil in Statusmeldung | Fortschrittshinweise (optional): `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | Datenteil in Statusmeldung | Vorgeschlagene Themen für einen Lernpfad, die der Teilnehmer bestätigen oder ändern kann |
| `LEARNING_PATH` | Datenteil in Statusmeldung | Der generierte Lernpfad |
| `PERSONALIZED_PATH_SAVED` | Datenteil in Statusmeldung | Bestätigung, dass ein Pfad gespeichert wurde |

## Fragen zu einem bestimmten Lernobjekt

Um bestimmte Lernobjekte zusammenzufassen, zu fragen oder zu vergleichen, identifizieren Sie sie zuerst mit der Adobe Learning Manager-Such-API und verweisen Sie dann in der Nachricht mit den Platzhaltern `{1}`, `{2}`, ... und einem JSON-Datenteil, der jeden Platzhalter definiert.

### &#x200B;1. Lernobjekt suchen

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

Nur `query` ist erforderlich, und `include=model.instances` ist erforderlich, um `instanceId` abzurufen. Die anderen Parameter sind vorgeschlagene Einstellungen für eine teilnehmerseitige Auswahl: `filter.loTypes`/`filter.snippetTypes` beschränkt die Ergebnisse auf die unterstützten Lernobjekttypen und deren Namen, `autoCompleteMode` und `matchType=phrase` stimmen den Abgleich für Type-Ahead ab, und `persistSearchHistory=false` entfernt diese Nachschlagemöglichkeiten aus dem Suchverlauf des Teilnehmers.

| Entitätsfeld | Entnehmen Sie sie der Suchantwort. | Beispiel |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` (Fallback `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Einführung in Data Analytics |
| `instanceId` | Suchen Sie den `included[]`-Eintrag mit `type: "learningObject"` und `id` mit `loId`. Die `relationships.instances.data[].id`-Werte identifizieren die Instanzen. Durchsuchen Sie diese IDs in den `included[]`-Einträgen mit `type: "learningObjectInstance"`, und bevorzugen Sie die ID mit `isDefault: true` und `state: "Active"`. Empfohlen, aber optional: Wenn keine aktive Standardinstanz vorhanden ist, verwenden Sie eine aktive Instanz, oder lassen Sie `instanceId` aus. der Agent antwortet immer noch vom Lernobjekt. | `course:1234567_7654321` |

### &#x200B;2. Verweisen Sie in der Meldung darauf.

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

Jeder Platzhalter im Text muss einen entsprechenden Schlüssel in &quot;`entities`&quot; aufweisen. Weitere Beispiele: &quot;Was sind die Voraussetzungen für {1}?&quot;, &quot;Was werde ich nach Abschluss von {1} lernen?&quot;, &quot;Thema aus {1} erläutern.&quot;, &quot;Erstellen eines Revisionsplans auf der Grundlage von {1}.&quot;

### &#x200B;3. Vergleichen zweier Lernobjekte

Verwenden Sie eine Taste pro Lernobjekt im selben Datenteil:

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## Personalisierte Lernpfadgespräche

Beginnen Sie mit einer normalen Botschaft wie &quot;Erstellen Sie einen personalisierten Lernpfad, um aus mir ein Data Engineer zu werden.&quot; Es ist kein spezieller Parameter erforderlich. Das Gespräch dauert dann mehrere Runden:

1. **Zielermittlung** - Der Agent fragt nach Rolle, Ziel, Zeitraum, Wochenzeit und vorheriger Erfahrung des Teilnehmers. Der Zug endet in `INPUT_REQUIRED`.
2. **Themenbestätigung** — Der Agent sendet ein `TOPIC_TREE_CARD`; der Teilnehmer bestätigt es oder bittet um Änderungen.
3. **Überprüfung der Kenntnisse** - der Teilnehmer kann ein kurzes Quiz absolvieren, eine frühere Erfahrung beschreiben oder es überspringen.
4. **Pfadüberprüfung** — Der Agent sendet eine `LEARNING_PATH`, normalerweise zwischen einem Einführungstext und einer Aufforderung zum Speichern/Anpassen. Der Teilnehmer kann Fragen stellen, Kurse hinzufügen/entfernen/ersetzen/neu anordnen oder das Ziel ändern.
5. **Speichern** — &quot;Speichern Sie diesen Lernpfad.&quot; gibt `PERSONALIZED_PATH_SAVED` zurück. Wenn das Speichern fehlschlägt (kein verwendbarer Inhalt, Speicherpfadlimit erreicht, Dienst nicht verfügbar), erklärt der Agent den Grund im Text - zeigen Sie ihn an.

Für jede Teilnehmerantwort: Senden Sie es an denselben Endpunkt, verwenden Sie die `contextId` (und die `taskId`, während der Status `INPUT_REQUIRED` ist) erneut, verwenden Sie neue `id`/`messageId`-Werte und leiten Sie die Wörter des Teilnehmers weiter, ohne sie neu zu schreiben.

Typische Teilnehmer antworten während der Konversation: &quot;Ich bin derzeit Software-Ingenieur und kann fünf Stunden pro Woche verbringen.&quot;, &quot;Ich kenne bereits grundlegende Python- und SQL-Funktionen.&quot;, &quot;Diese Themen sehen gut aus. Fahren Sie fort.&quot;, &quot;Ersetzen Sie den zweiten Kurs durch etwas, das sich auf Apache Spark konzentriert.&quot;, &quot;Speichern Sie diesen Lernpfad.&quot;

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

Kurse außerhalb des Katalogs können `null` `courseID` enthalten und `externalUrl`, `externalProvider` und `channel` enthalten.

## Diagnose: `respondingEntity`

Agent-Nachrichten und Artefakte enthalten `metadata.respondingEntity`, ein Array, das die interne Funktion benennt, die die Antwort erzeugt hat. Bei Integrationstests und Telemetrie ist es nützlich, zu bestätigen, dass eine Frage wie erwartet weitergeleitet wurde.

| Wert, der möglicherweise angezeigt wird | Typische Anforderung |
| --- | --- |
| `yukonGenAiAgent` (Zitat-Artefakte zeigen möglicherweise `yukon_genai_agent`) | Fragen zu Lerninhalten Ermitteln von Kursen, Zertifizierungen, Lernplänen oder Arbeitshilfen nach Thema, Qualifikation oder Rolle; Zusammenfassung oder Vergleich von Lernobjekten; Mit `entities` gesendete Fragen |
| `knowledgeAgent` | Gewusst-wie-Fragen zur Verwendung von Adobe Learning Manager |
| `plpAgent` | Konversationen mit Lernpfaden |
| `orchestratoragent` | Grüße und allgemeine &quot;Was können Sie tun&quot; Fragen direkt beantwortet |

Behandeln Sie es nur als diagnostisch: Werte können sich ändern, und ihre Schreibweise kann zwischen Ereignissen in derselben Antwort variieren (z. B. `yukonGenAiAgent` für Nachrichten, aber `yukon_genai_agent` für Zitatartefakte oder `knowledgeAgent` und `knowledgeagent`). Normalisieren Sie diese daher vor dem Vergleich (Kleinbuchstaben und entfernen Sie `_`). Es kann abwesend sein (lehnen Sie keine anderweitige gültige Antwort daher ab), und es darf nie zur Autorisierung oder zum Routing von Anfragen auf der Clientseite verwendet werden.

## Fehler {#errors}

Protokollfehler werden als JSON-RPC `error`-Objekt mit **HTTP 200** zurückgegeben. Wenn `error.data` einen `google.rpc.ErrorInfo`-Eintrag enthält, ist der `reason`-Eintrag ein stabiler, maschinenlesbarer Code. Sie sollten ihn dem Nachrichtentext vorziehen.

Dies gilt auch für `SendStreamingMessage`: Wenn die Anforderung abgelehnt wird (z. B. ungültige Parameter oder eine an eine fertig gestellte Aufgabe gesendete Nachricht), ist die Antwort ein einzelner JSON-RPC-Fehler mit `Content-Type: application/json` und kein Ereignisstream. Überprüfen Sie die Antwort `Content-Type`, bevor Sie sie als vom Server gesendete Ereignisse analysieren.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| Code | Ursache | Wenn |
| --- | --- | --- |
| HTTP 401 | – | Fehlendes, fehlerhaft, abgelaufenes oder unbekanntes Token. Der Textkörper wird für ein fehlendes oder fehlgeformtes Token und JSON für ein abgelaufenes oder unbekanntes Token HTML (siehe [Authentifizierung](#auth)). Verwenden Sie nur den Statuscode: Überprüfen Sie, ob die Kopfzeile vorhanden und ordnungsgemäß formatiert ist, aktualisieren Sie das Token und wiederholen Sie den Vorgang einmal. Wenn dies erneut fehlschlägt, bitten Sie den Teilnehmer, sich anzumelden. |
| HTTP 429 | – | Zu viele Anforderungen. Wenn ein `Retry-After`-Header vorhanden ist, warten Sie so lange. ansonsten exponentiell zurück. Versucht es nicht in einem engen Kreislauf. |
| `-32601` | – | Unbekannter Methodenname (überprüfen Sie die Methodennamen Ihrer Protokollversion). |
| `-32602` | `INVALID_PARAMS` | Ungültige Anforderung, z. B. fehlendes `message`. Felddetails sind in `error.data`. |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` für eine unbekannte Aufgabe. |
| `-32002` | `TASK_NOT_CANCELABLE` | Abbrechen eines bereits abgeschlossenen Vorgangs. |
| `-32004` | `UNSUPPORTED_OPERATION` | Eine Nachricht wird an eine fertig gestellte Aufgabe gesendet (z. B. Wiederverwendung von `taskId` einer abgeschlossenen Runde). Senden Sie die Nachverfolgung nur mit `contextId`. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | Nicht unterstützter Teiletyp, z.B. eine Datei oder ein Bildteil. |
| `-32009` | `VERSION_NOT_SUPPORTED` | Der `A2A-Version`-Header wurde auf eine andere Version als `1.0` oder `0.3` oder auf eine reine 1.0-Methode (z. B. `GetExtendedAgentCard`) mit dem Namen 0.3 festgelegt. |

Die obigen Codes gelten für A2A 1.0-Anforderungen. A2A 0.3-Anforderungen können für einige dieser Fälle ein generisches `-32603` erhalten (z. B. Abbrechen einer abgeschlossenen Aufgabe).

Wenn der Agent selbst keine Antwort abschließen kann (z. B. wenn ein abhängiger Dienst vorübergehend nicht verfügbar ist), antwortet er in der Regel mit einer erläuternden Textnachricht und nicht mit einem Fehler. Zeigen Sie diese dem Teilnehmer an.

## Einschränkungen und nicht unterstützte Funktionen

| Thema | Details |
| --- | --- |
| Ratenbegrenzung | Die Anzahl der Anfragen ist pro Teilnehmer begrenzt. Die genauen Grenzwerte werden nicht veröffentlicht und können sich ändern. Design für einen einzelnen interaktiven Teilnehmer (jeweils eine Anforderung, die auf jede Antwort wartet) und HTTP 429 wie in [Fehler](#errors) beschrieben behandeln. |
| Reaktionszeit | in der Regel 5-30 Sekunden; Schritte auf dem Lernpfad können länger dauern. Verwenden Sie ein Clienttimeout von mindestens 120 Sekunden. |
| Eingabe | Text, plus JSON-Datenteile für Lernobjektreferenzen. Datei-, Bild- und Rohbyte-Teile werden nicht unterstützt. |
| Transport | JSON-RPC nur über HTTPS. REST- und gRPC-Bindungen werden nicht angeboten. |
| Push-Benachrichtigungen | Nicht unterstützt. Verwenden Sie Streaming oder `GetTask`, um eine Aufgabe später zu überprüfen. |
| Umfang | Nur Anwendungsfälle für Teilnehmer. Anleitungen zur Verwendung von Adobe Learning Manager als Teilnehmer, nicht als Administrator, Autor oder Manageraufgaben. |

## Protokoll und technische Referenz

| Fähigkeit | Details |
| --- | --- |
| Öffentlicher Vertreter | `almLearnerAssistant` |
| Protokollversionen | A2A 1.0 (aktuell, `A2A-Version: 1.0`). Anrufe im 0.3-Stil werden ebenfalls akzeptiert, um die Kompatibilität mit älteren A2A-Clients zu gewährleisten. |
| Transport | JSON-RPC 2.0 über HTTPS |
| Methoden (1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| Streaming | Unterstützt über `SendStreamingMessage` (1.0) oder `message/stream` (0.3) — Antworten werden inkrementell bereitgestellt, während sie generiert werden. |
| Eingabeformat | `text/plain`, `application/json` |
| Ausgabeformat | `text/plain`, mit strukturierten Daten in JSON-Datenteilen und Artefakten |
| Authentifizierung | Adobe Learning Manager OAuth-Zugriffstoken (`Authorization: oauth <token>`) |
| Anbieter | Adobe |

## Checkliste für die Client-Implementierung

1. `/.well-known/agent-card.json` abrufen und den Endpunkt in `supportedInterfaces` für Ihre Protokollversion verwenden; nicht fest programmieren. Rufen Sie nach der Anmeldung `GetExtendedAgentCard` an, um die für das Konto des Teilnehmers aktivierten Funktionen anzuzeigen.
2. `Authorization: oauth <token>`; senden bei HTTP 401 das Token aktualisieren und es einmal wiederholen, dann den Teilnehmer bitten, sich anzumelden. Token niemals hartcodieren oder protokollieren, in URLs einfügen oder Browser-Cookies kopieren.
3. Senden Sie `A2A-Version: 1.0`, und verwenden Sie 1.0-Methodennamen und Nachrichtenformat (oder 0.3 konsistent).
4. Generieren Sie für jede Anforderung eine neue `id` und eine neue `messageId`.
5. `contextId` im ersten Zug auslassen; die zurückgegebene Datei für Folgemaßnahmen wiederverwenden. Fügen Sie `taskId` nur hinzu, wenn Sie auf `INPUT_REQUIRED` antworten.
6. Jedes SSE `data:`-Ereignis wird unabhängig analysiert. akzeptieren Sie `\r\n` Zeilenenden.
7. Fügen Sie die Antworttextelemente der Reihe nach an und überspringen Sie Text und Rahmen mit `isFullResponse: true`.
8. Auflösen von `[^n]` Marken durch **alle** `citations` Artefakte (einschließlich `isFullResponse: true`), nach Markennummer sortiert; sowohl Lernobjekt- als auch Dokumentzitate unterstützen.
9. Verwenden Sie ein Teilnehmerzugriffstoken aus Ihrer OAuth-Anwendung, aktualisieren Sie es mit dem Aktualisierungstoken und behandeln Sie es als undurchsichtig (nicht als JWT).
10. Lesen Sie die Aufgabe von `result.task` für `SendMessage`, aber direkt von `result` für `GetTask`/`CancelTask`.
11. Versenden strukturierter Rahmen nach Artefaktnamen oder `data.type`; ihre Ordnung aufrecht zu erhalten; unbekannte Typen ignorieren.
12. Behandeln Sie `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` und `TASK_STATE_REJECTED` als das Ende eines Zuges (0.3: `"final": true`).
13. Behandeln von Fehlern durch ErrorInfo `reason`, sofern vorhanden, andernfalls durch `error.code`; zurück auf HTTP 429; eine Zeitüberschreitung von mindestens 120 Sekunden verwenden.
14. Leiten Sie die Wörter des Teilnehmers unverändert weiter; Fügen Sie keine Routing-Anweisungen oder clientseitiges Routing hinzu.
15. Verwenden Sie `respondingEntity` nur für die Diagnose.

## Browser-basierte Clients

Der A2A-Endpunkt unterstützt keine Cross-Origin-Anfragen (CORS) von Webseiten. Rufen Sie es von Ihrem Server oder einer anderen Back-End-Komponente auf und behalten Sie Zugriffstoken auf der Serverseite anstatt im Browsercode bei.

Bei Fragen zu deiner Integration wende dich an dein Adobe Learning Manager-Account-Team.
