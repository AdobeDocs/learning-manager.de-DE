---
title: Adobe Learning Manager-Lernobjekt-APIs - Entwicklerhandbuch
description: Verknüpfen Sie Lernerkennung, Registrierungen, Feedback und adaptives Lernen mit Ihren Anwendungen.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# Adobe Learning Manager-Lernobjekt-APIs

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
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Nutzen Sie Lernerkennungs-, Registrierungs- und Teilnehmeraktionen in Ihren Anwendungen. Mit Adobe Learning Manager-Lernobjekt-APIs können Sie Kurse, Lernpfade, Zertifizierungen und Arbeitshilfen präsentieren, mit ihren Instanzen arbeiten und unterstützte Teilnehmer- und Administrator-Workflows verbinden.

Dieser Leitfaden deckt 31 Vorgänge in der Lernobjekt-API-Familie ab. Verwenden Sie die Rollentabellen, um die erforderliche OAuth-Identifizierung, die Kontoreferenz zum Abrufen echter Konto-IDs und die Anforderungsbeispiele zum Erstellen jedes Workflows auszuwählen.

**Bevor Sie beginnen:** Registrieren Sie Ihre Anwendung und erhalten Sie die erforderlichen Berechtigungen. Verwenden Sie ein Testkonto für Registrierungsänderungen, Instanzwechsel, Dateiübermittlung, Feedback, Bewertungen, Lesezeichen und Abschlussupdates. Ersetzen Sie alle Beispiel-IDs und URLs, bevor Sie eine Anforderung senden.

[Öffnen Sie die Swagger-API-Referenz für Ihre Kontoregion](#test-in-the-swagger-api-reference).

## Inhaltsverzeichnis

1. [Umfang und Ressourcen-Map](#scope-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [Autor des Administrators und Einrichtung der Integration](#admin-author-and-integration-setup)
4. [Authentifizierungsbereiche und Schreibsicherheit](#authentication-regions-and-write-safety)
5. [Fordert Seitenumbrüche für Antworten an und umfasst](#requests-responses-pagination-and-includes)
6. [Identifizierungen - Ressourcenfelder und Beziehungen](#identifiers-resource-fields-and-relationships)
7. [Endpunkt 1: GET /learningObjects](#endpoint-1)
8. [Endpunkt 2: GET /learningObjects/{id}](#endpoint-2)
9. [Endpunkt 3: POST /learningObjects/query](#endpoint-3)
10. [Endpunkt 4: GET /learningObjects/isMemberOfVisibleCatalogs](#endpoint-4)
11. [Endpunkt 5: GET /learningObjects/{id}/relatedLOs](#endpoint-5)
12. [Endpunkt 6: GET /learningObjects/{loId}/applicableCertification](#endpoint-6)
13. [Endpunkt 7: GET /learningObjects/{loId}/instances/{loInstanceId}](#endpoint-7)
14. [Endpunkt 8: GET /learningObjects/{loId}/instances/{loInstanceId}/conflictSessions](#endpoint-8)
15. [Endpunkt 9: GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback](#endpoint-9)
16. [Endpunkt 10: POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [Endpunkt 11 GET /learningObjects/{loId}/instances/{loInstanceId}/summary](#endpoint-11)
18. [Endpunkt 12: GET /preview/learningObjects](#endpoint-12)
19. [Endpunkt 13: GET /preview/learningObjects/{id}](#endpoint-13)
20. [Endpunkt 14: GET/Empfehlungen](#endpoint-14)
21. [Endpunkt 15: POST /learningObjects/{id}/bookmark](#endpoint-15)
22. [Endpunkt 16: DELETE /learningObjects/{id}/bookmark](#endpoint-16)
23. [Endpunkt 17: PATCH /learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [Endpunkt 18: GET /enrollments](#endpoint-18)
25. [Endpunkt 19: POST /Registrierungen](#endpoint-19)
26. [Endpunkt 20: PATCH /enrollments](#endpoint-20)
27. [Endpunkt 21: GET /enrollments/{id}](#endpoint-21)
28. [Endpunkt 22 PATCH /enrollments/{id}](#endpoint-22)
29. [Endpunkt 23: DELETE /enrollments/{id}](#endpoint-23)
30. [Endpunkt 24: POST /enrollments/{id}/l1Feedback](#endpoint-24)
31. [Endpunkt 25: PATCH /enrollments/{id}/rate](#endpoint-25)
32. [Endpunkt 26: GET /enrollments/{id}/waitlistPosition](#endpoint-26)
33. [Endpunkt 27: GET /users/{id}/enrollments](#endpoint-27)
34. [Endpunkt 28: POST /users/{id}/enrollments](#endpoint-28)
35. [Endpunkt 29: GET /users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [Endpunkt 30: PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [Endpunkt 31: DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [Mehrfachregistrierung](#multi-enrollment)
39. [Fehlerbehebung](#troubleshoot-errors)
40. [Wichtige Hinweise zur Verwendung](#important-usage-notes)
41. [Häufige Workflows erstellen](#build-common-workflows)
42. [Vorbereitung für den Start](#prepare-for-launch)
43. [Häufig gestellte Fragen](#faq)
44. [Weitere Informationsquellen](#additional-resources)

## Umfang und Ressourcen-Map

Verwenden Sie diese APIs, um das Lernen zu erkennen, Inhalte und Instanzen zu überprüfen, mit Registrierungen zu arbeiten und die Teilnehmeraktionen zu unterstützen, die in der Endpunktreferenz beschrieben sind. Diese Familie bietet keine allgemeine Benutzeroberfläche für das Erstellen oder Löschen von Lernobjekten.

| Bereich | Was die Vorgänge tun | Separat halten |
| --- | --- | --- |
| Lernforschung | Listen Sie LOs auf, fragen Sie sie ab, rufen Sie Details ab, lösen Sie verwandte Lern- und Zertifizierungsversionen auf. | Die Erkennung ist keine Registrierungsberechtigung oder ein kostenpflichtiger Zugriff. |
| Instanzen und Sitzungen | Instanz, Konflikte, Feedbackformular und Zusammenfassung lesen | Eine Instanz ist keine Registrierung. |
| Personalisierung | Recommendations- und LO-Lesezeichen | Ein Lesezeichen ist keine Registrierung oder ein Lesezeichen für ein Player-Thema |
| Registrierungen | Selbstregistrierung von Teilnehmern und unterstützte Administratorzuweisung/Lese-/Aktualisierungs-/Entfernung | Teilnehmer- und Administratorpfade sind verschiedene APIs |
| Teilnehmereinreichungen | Übermittlungen von Verknüpfungsaktivitäten und Nachweis der externen Zertifizierung | Eine gesendete URL wird nicht in Dateibytes oder Genehmigung hochgeladen. |
| Feedback und Bewertung | Konfigurieren Sie L1-Feedback und eine Bewertung von 1:5. | Die Bewertung ist getrennt von der L1-Feedback-Punktzahl und der Quizpunktzahl. |
| Adaptive Vervollständigungsaktualisierung | Aktualisieren berechtigter abgeschlossener adaptiver Kurse oder Lernprogramme | Dadurch wird der Abschluss/Fortschritt geändert. Es handelt sich nicht um eine Cache-Aktualisierung |

### Terminologie

- **Lernobjekt (LO):** einen Kurs, ein Lernprogramm, eine Zertifizierung oder eine Arbeitshilfe. Die Lernpfade behalten den API-Namen &quot;`learningProgram`&quot; bei. Der JSON-Ressourcentyp ist `learningObject`. Der spezifische Typ ist `attributes.loType`.
- **Instanz:** einen bestimmten Zeitplan oder eine bestimmte Konfiguration eines LO, dargestellt durch `learningObjectInstance`.
- **Registrierung:** die Zuweisung eines Teilnehmers zu einer Instanz, dargestellt durch `learningObjectInstanceEnrollment`. Behalten Sie jede zurückgegebene Registrierungs-ID bei, auch nach einem Instanzwechsel. Wenn ein Kurs die Mehrfacheinschreibung zulässt, kann ein Teilnehmer eine **primäre Einschreibung** und **zusätzliche Einschreibung** in anderen Instanzen desselben Kurses halten. Siehe [Mehrfacheinschreibung](#multi-enrollment).
- **Das Modul/die LO-Ressource:** `learningObjectResource` beschreibt ein Kursmodul. Die `resources`-Beziehung ist mit Inhalten oder Übermittlungsressourcen verknüpft, die durch `resource` dargestellt werden. Die IDs können nicht ausgetauscht werden.
- **Die** `learningObjectResourceGrade` beschreibt den Teilnehmerfortschritt oder die Ergebnisse für ein Modul/einen Ressourcenkontext. Es ist nicht die Moduldefinition.
- **Konfiguriertes Abzeichen/erworbenes Abzeichen:** `badge` ist eine Definition; `userBadge` ist eine Auszeichnung. Ein Instanzabzeichen beweist nicht, dass der Teilnehmer es verdient hat.
- **Rolle/Umfang:** Teilnehmer und Administrator sind effektive API-Kontexte. `learner:read`, `learner:write`, `admin:read` und `admin:write` sind OAuth-Zuwendungen, nicht nur die Benutzeroberflächenrollen.

### Wählen Sie den richtigen Arbeitsablauf aus

1. Entdecken Sie das LO mithilfe eines Tokens für das beabsichtigte Konto und die gewünschte Rolle.
2. Rufen Sie die Instanzen und die relevante Konfiguration ab, bevor Sie einen Zeitplan auswählen.
3. Verwenden Sie für Teilnehmeraktionen den autorisierten Kontext dieses Teilnehmers. Verwenden Sie für unterstützte Administratoraktionen den separaten Administratorpfad.
4. Lesen Sie nach einer Änderung die betreffende Registrierung oder das LO erneut und bestätigen Sie das gewünschte Ergebnis. Eine erfolgreiche Antwort ist keine Zusage der Registrierung, des Abschlusses, der Genehmigung oder einer neuen Aufgabe, es sei denn, der zurückgegebene Status legt sie fest.

## Kurzreferenz und Rollenmatrix

Alle Pfade sind relativ zum regionalen Host des Kontos, gefolgt von `/primeapi/v2`. Bei Pfaden, Parameternamen und JSON-Schlüsseln wird zwischen Groß- und Kleinschreibung unterschieden. Nicht unterstützt bedeutet, dass der Vorgang in der API-Referenz dieser Rolle nicht verfügbar ist. Ein Administratortoken ist kein Ersatz für ein Teilnehmertoken.

| # | Vorgang | Teilnehmerförderung | Admin Grant | Zweck |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | Lernobjekte auflisten |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | Abrufen eines Lernobjekts |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | Nicht unterstützt | Abfragen von Lernobjekten |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | Nicht unterstützt | Mitgliedschaft für visible-catalog überprüfen |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | Nicht unterstützt | Zugehörige Lerninhalte abrufen |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | Nicht unterstützt | Lösen einer entsprechenden Zertifizierung |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | Instanz abrufen |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | Nicht unterstützt | In Konflikt stehende Sitzungen abrufen |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | Nicht unterstützt | L1-Feedbackformular abrufen |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | Nicht unterstützt | Adaptive Vervollständigung aktualisieren |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | Abrufen einer Instanzzusammenfassung |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | Nicht unterstützt | Abrufen von Vorschau-Metadaten in einem Stapel |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | Vorschau-Metadaten abrufen |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | Nicht unterstützt | Abrufen von Teilnehmerempfehlungen |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | Nicht unterstützt | LO-Lesezeichen hinzufügen |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | Nicht unterstützt | LO-Lesezeichen entfernen |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | Nicht unterstützt | URL für Aktivitätsübermittlung verknüpfen |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | Nicht unterstützt | Teilnehmerregistrierungen auflisten |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | Nicht unterstützt | Registrieren Sie den aktuellen Teilnehmer |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | Nicht unterstützt | Wechseln einer Kursinstanz oder Aktualisieren eines flexiblen Lernprogramms |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | Nicht unterstützt | Teilnehmerregistrierung abrufen |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | Nicht unterstützt | Externen Zertifizierungsnachweis einreichen |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | Nicht unterstützt | Registrierung des aktuellen Teilnehmers aufheben |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | Nicht unterstützt | L1-Feedback senden |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | Nicht unterstützt | Eine Sternebewertung senden |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | Nicht unterstützt | Abrufen einer Wartelistenposition |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | Nicht unterstützt | `admin:read` | Auflisten von Registrierungen für einen vom Administrator ausgewählten Teilnehmer |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | Nicht unterstützt | `admin:write` | Registrieren Sie einen Teilnehmer als Administrator |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | Nicht unterstützt | `admin:read` | Abrufen einer vom Administrator ausgewählten Registrierung |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | Nicht unterstützt | `admin:write` | Enddatum des Kurses &quot;content-access&quot; aktualisieren |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | Nicht unterstützt | `admin:write` | Registrierung eines Teilnehmers als Administrator aufheben |

### Wichtige Berechtigungsunterschiede

- Beide Lesezeichenvorgänge ändern Daten, veröffentlichen jedoch `learner:read`. Behalten Sie diese bewussten Benutzeraktionen bei, obwohl die Erlaubnis &quot;gelesen&quot; enthält.
- `POST /learningObjects/query` ist eine schreibgeschützte Abfrage unter `learner:read`, nicht die LO-Erstellung.
- Aktionen für Teilnehmer `/enrollments` funktionieren im Kontext des angemeldeten Teilnehmers. Administrator `/users/{id}/enrollments`-Vorgänge sind separate Pfade mit separaten Berechtigungen und Verhalten.
- Das Erstellen einer zusätzlichen Registrierung in einer anderen Instanz eines Kurses (`POST /enrollments` oder `POST /users/{id}/enrollments`) ist kein Instanzschalter (`PATCH /enrollments`). Siehe [Mehrfacheinschreibung](#multi-enrollment).
- Die Abschlusserneuerung ist nur für Teilnehmer verfügbar, erfordert `learner:write` und ändert den Abschluss/Fortschritt einer berechtigten adaptiven Registrierung.
- Bei Admin-LO-Modellen wird die persönliche `enrollment`-Beziehung des Teilnehmers nicht gelegt. Mit dem administrativen Lesezugriff können keine Felder oder Aktionen hinzugefügt werden, die nur Teilnehmer sind.

Die Preise sind pro Endpunkt aufgelistet. **U/min** bedeutet Anforderungen pro Minute; **rph** bedeutet Anfragen pro Stunde. Die aufgelisteten Werte sind informative Beschriftungen aus der API-Referenz, nicht die erzwungenen Grenzwerte (siehe Hinweis zu Anforderungsgrenzen oben in diesem Handbuch). Eine fehlende veröffentlichte Nummer ist nicht unbegrenzt verwendbar. Berücksichtigen Sie bei der Angabe Drosselungsantworten und `Retry-After`.

## Autor des Administrators und Einrichtung der Integration

### Integrationsadministrator

1. Öffnen Sie **Anwendungen** in der Integrationsadministratoranwendung, und registrieren Sie die Integration.
2. Wählen Sie die Lese-/Schreibberechtigungen für Teilnehmer mit den geringsten Berechtigungen aus, die für den Endpunkt erforderlich sind. Administratoranmeldeinformationen auf einem vertrauenswürdigen Backend beibehalten.
3. Bestätigen Sie den Kontobereich und den autorisierten Benutzerkontext. Wenn Sie in der API-Referenz den Administrator auswählen, werden die Berechtigungen eines vorhandenen Tokens nicht geändert.
4. Halten Sie gemeinsame Anforderungen und Screenshots von Testanmeldeinformationen und persönlichen Informationen fern.

### Autoren- und Administratorabhängigkeiten

| Eigentümer | UI-Bereich oder -Konfiguration | API-Auswirkungen |
| --- | --- | --- |
| Autor | Kurse und andere Lerninhalte; Speichern, Publish, erneut veröffentlichen | Die Teilnehmererkennung ist keine Vorschau des Entwurfsinhalts. Publikation und Lebenszyklus beeinflussen den Zugriff |
| Administration | Katalog: Inhalt, aktivierter Status, interne Freigabe und Benutzergruppen | Ein bekanntes LO oder eine bekannte Katalog-ID gewährt dem Teilnehmer keinen Zugriff |
| Administration | Benutzer und Benutzergruppenmitgliedschaft | Bestimmt den Zielteilnehmer und die Zielgruppe; den Kontext des gewünschten Teilnehmers verwenden |
| Autor/Administrator | Instanzen von Kursen oder Lernprogrammen | Überprüfen Sie den Instanzstatus, das Startdatum, die Anmelde-/Abschlussfristen/Abmeldefristen, die Sitzungsbeschränkungen und Sitzungen |
| Autor/Administrator | Registrierungstyp | Workflows für Selbstregistrierung, Genehmigung und Nominierung führen zu unterschiedlichen Ergebnissen |
| Autor | Kurseinstellungen: Voraussetzungen, Bestellung und obligatorische Module | Die Erkennung verzichtet nicht auf Abschluss- oder Startanforderungen |
| Autor/Administrator | Einstellungen für Instanzwechsel und Mehrfacheinschreibung | Das Wechseln einer Instanz unterscheidet sich vom Hinzufügen einer anderen Registrierung. Die Kurseinstellung (`multienrollmentEnabled` bei LO-Lesevorgängen für Teilnehmer) und die Kontoeinstellung entscheiden, ob eine zusätzliche Registrierung erstellt werden kann. Siehe [Mehrfacheinschreibung](#multi-enrollment) |
| Administration | Kursteilnehmer und Warteliste | Überprüfen der Zuweisung, des Genehmigungs-/Wartezustands, der ausgewählten Instanz und der Kapazität |
| Autor | Aktivitätsmodul- und Sitzungskonfiguration | Für die Dateiübermittlung ist das gewünschte registrierte Modul/die gewünschte Sitzung und die Übermittlungsberechtigung erforderlich. |
| Administration | Zertifizierungen externer Emittent und Konfiguration des Abschlussdatums | Die Proof-Übermittlung ist für externe Zertifizierungen und nicht für die Genehmigung vorgesehen. |
| Administration | Feedback-Formulare und Kurs-/Instanz-Teilnehmerfeedback; oder Einstellungen > Feedback in der vorhandenen Feedback-Benutzeroberfläche | Verwenden Sie das eigentliche Instanzformular und die Fragen. Die Kontostandardwerte ersetzen nicht jede vorhandene Instanzeinstellung. |
| Administration | Bewertungssterne | Die Ratingdarstellung hängt von der Kontoeinstellung ab. Bewertung unterscheidet sich von L1-Feedback |
| Autor/Administrator | Adaptive Inhalte und Lernzielgruppe | Bestimmt barrierefreie Module und die Berechtigung zur Aktualisierung des adaptiven Abschlusses |
| Autor/Administrator | Kenntnisse, Tags, Katalogbeschriftungen, Übersetzungen und Empfehlungskriterien | Filter müssen echte konfigurierte Werte verwenden. Das Anfordern eines Gebietsschemas erstellt keine Übersetzungen. |

### Testdatensatz vorbereiten

1. **Autor:** veröffentlicht einen Testkurs mit einem bekannten Modul und zeichnet die beabsichtigte Instanzkonfiguration auf.
2. **Admin:** platzieren Sie es in einem aktivierten Katalog, der für die Gruppe des Testteilnehmers freigegeben ist; Bestätigen Sie die Mitgliedschaft des Teilnehmers und die Registrierungsrichtlinie.
3. **Entwickler:** erkennt die Kurs- und Instanz-IDs mithilfe der Endpunkte in Abschnitt 6. Kopieren Sie keine IDs von einem anderen Konto.
4. **Administrator:** überprüfen **Kurse > ausgewählter Kurs > Teilnehmer** und die ausgewählte Instanz beim Testen von Registrierungsänderungen.
5. Für Feedback bestätigt **Admin** das Formular, das dieser bestimmten Instanz zugewiesen ist, und seinen aktivierten Status. Bei einer Übermittlung bestätigt **Autor** den Modultyp und die Einstellungen für den Beginn/die Übermittlung der Sitzung.
6. Verwenden Sie separate genehmigte adaptive Inhalte für Abschlusstests zur Aktualisierung. Testen Sie diese Aktion nicht an einem normalen abgeschlossenen Kurs oder einem Produktionsprotokoll.

### UI- und API-Grenzen

Die Benutzeroberfläche kann über diese Vorgänge hinaus Authoring, Massenregistrierung, Anwesenheit, Benotung, Berichterstellung, Nominierung, Feedback-Verwaltung und Funktionen für die Inhaltsvorschau bieten. Wandeln Sie eine UI-Funktion nicht in eine nicht dokumentierte API-Anforderung um. Eine einfache Vorschauressource in diesem Handbuch sind Metadaten, nicht Inhalte der Player-Vorschau.

## Authentifizierungsbereiche und Schreibsicherheit

Verwenden Sie ein gültiges OAuth-Bearer-Token, das für die Kontoregion und den Endpunkt-Grant ausgestellt wurde. Der OAuth-Grant einer Anwendung, die effektive API-Rolle des Aufrufers und die Benutzeroberflächenrollen der Person sind unterschiedlich. Gewähren Sie nur den Zugriff, der von Ihrem Arbeitsablauf benötigt wird.

<a id="test-in-the-swagger-api-reference"></a>

### Testen in der Swagger-API-Referenz

| Kontobereich | Swagger-API-Referenz | API-Host |
| --- | --- | --- |
| USA | [US Swagger-API-Referenz öffnen](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| EU | [Öffnen Sie die EU Swagger-API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/). | `https://learningmanagereu.adobe.com` |
| APAC | [APAC Swagger-API-Referenz öffnen](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| Frankreich | [Öffnen Sie die Frankreich-Swagger-API-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/). | `https://learningmanagerfr.adobe.com` |

Verwenden Sie die Referenz und den Host, die Ihrem Konto zugewiesen sind. Die obigen Links enthalten eine regionale Referenz. sie kein Konto verschieben oder regionsübergreifende Anfragen genehmigen.

1. Wählen Sie in **Rolle auswählen** **Teilnehmer** oder **Administrator** für den Vorgang aus. Wählen Sie **Autorisieren** und autorisieren Sie das entsprechende Konto/den entsprechenden Benutzer. Der Selektor ändert die angezeigten Endpunkte, nicht die Berechtigungen eines vorhandenen Tokens.
2. Erweitern Sie **Lernobjekt**, öffnen Sie die Methode und den Pfad, und geben Sie die erforderlichen IDs und Abfragewerte ein. Erhalten Sie IDs über die Ermittlungsendpunkte in Abschnitt 6.
3. Bei einem Vorgang mit einem JSON-Textkörper fügen Sie nur das separate JSON-Beispiel in das Textfeld ein, nachdem Sie die Beispielwerte ersetzt haben. Lassen Sie den Text leer, wenn der Text nur eine Abfrage oder eine körperlose Anforderung ist.
4. Wählen Sie **Testen!**. Das ist eine echte Bitte. Verwenden Sie ein Testkonto und testen Sie den Teilnehmer auf Änderungen.
5. Inspect **Anforderungs-URL**, generierter **Curl**-Wert, Antwortstatus und Antworttext. Bestätigen Sie den regionalen Host und die genaue Methode/den Pfad/die Abfrage.
6. Schwärzen Sie Zugriffstoken, signierte URLs, personenbezogene Daten und kontobezogene Informationen, bevor Sie URL, Curl, Screenshots oder Antworten freigeben. Ein Curl-Wert ist die Diagnoseausgabe, kein Snippet, das in dieser Anleitung erforderlich ist.

### Kopfzeilen

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Das obige Beispiel ist ein Lesevorgang. Legen Sie für eine JSON-Body-POST oder -PATCH auch &quot;`Content-Type: application/vnd.api+json;charset=UTF-8`&quot; fest, wie im Endpunktbeispiel gezeigt. Für die Erstellung von GET, DELETE, Lesezeichen, Kompletterneuerung und Administratorregistrierungen ist in diesen Workflows kein JSON-Body erforderlich.

### Datenschutz und minimale Rechte

- Verwenden Sie Teilnehmer-APIs für registrierte, angemeldete Teilnehmer. Geben Sie kein Teilnehmer-Token für andere Besucher frei, die nichts mit dem Thema zu tun haben, und behandeln Sie kein Entwicklerhandbuch als anonymen API-Zugriff.
- Speichern Sie Administratoranmeldeinformationen außerhalb von Browserpaketen, mobilen Paketen, URLs, Analysen und Client-sichtbaren Protokollen. Erzwingen Sie die Autorisierung, bevor Sie einen beliebigen Zielbenutzer oder eine LO-ID unter einem Admin-Token weiterleiten.
- Registrierung, Fortschritt, Noten, Feedback, Einreichungen, Abzeichen und enthaltene Benutzerdatensätze können personenbezogene Informationen sein. Nur genehmigte Daten zurückgeben und Speicher und Protokollierung minimieren.
- Behandeln Sie Inhalte, Download-, Einreichungs-, Nachweis- und Start-URLs als vertraulich. Veröffentlichen oder verwenden Sie sie nicht als permanente anonyme Links.
- `include` ändert die Antworterweiterung; es gewährt keinen Zugriff oder keine Zustimmung zur Freigabe von zugehörigen Benutzerdaten.

### Absichtlich bearbeiten.

1. Lesen Sie das LO, die Instanz und die vorhandene Registrierung vor einer Änderung. Zeichnen Sie das gewünschte Ziel und die gewünschte Aktion in der Anwendung auf.
2. Verwenden Sie nur die für diesen Endpunkt dokumentierten beschreibbaren Felder. Senden Sie keine vollständige GET-Antwort als PATCH zurück.
3. Senden Sie die Änderung einmal. Lesen Sie nach einem Timeout das Ziel, bevor Sie entscheiden, ob es wiederholt werden soll. keine Änderungen an Registrierung, Einreichung, Feedback, Bewertung oder Abschluss blind wiederholen.
4. Behandeln Sie erfolgreiche leere Körper, ohne zu versuchen, JSON zu analysieren. Bestätigen Sie den geänderten Status über die unterstützte Nachlese-Funktion, die für den Endpunkt beschrieben ist.
5. Nachdem Sie eine Kursinstanz gewechselt haben, behalten Sie die zurückgegebene Registrierungs-ID bei und verwenden Sie sie für nachfolgende Aktionen. Behalten Sie die frühere ID nur als historischen Kontext bei.
6. Reservieren Sie eine Aktualisierung des adaptiven Abschlusses für einen beabsichtigten Teilnehmerworkflow. Sie können den Status &quot;Abgeschlossen&quot; entfernen und den Fortschritt aktualisieren. es handelt sich nicht um eine GET zur Fortschrittsberichterstattung.

## Fordert Seitenumbrüche für Antworten an und umfasst

### Formen anfordern.

| Workflow | Form anfordern | Grundlegende Regel |
| --- | --- | --- |
| Schreibgeschützte LO-Abfrage | Flache JSON-Filterschlüssel und -Arrays | Kein `data.attributes`-Wrapper; URL-Steuerelemente umfassen Cursor, Seitengröße und Sortierung |
| Teilnehmerkurs/Zertifizierung/Registrierung für Arbeitshilfe | `loId` und `loInstanceId` in der Abfrage; **Kein Text** | Ein JSON-Textkörper ungleich null ist nicht anwendbar. Für einen Kurs ist `allowMultiEnrollment` optional und wird standardmäßig auf `true` festgelegt. |
| Flexible Lernprogrammregistrierung/Aktualisierung | Einfache `enroll`-Karte | Kurs-IDs werden ausgewählten Kursinstanzen-IDs zugeordnet. flexiblen Programm-Workflow nutzen |
| Schalter &quot;Kursinstanz&quot; | Flat `enroll` map on `PATCH /enrollments?enrollmentId=...` | Genau eine andere Zielinstanz für denselben Kurs |
| Externer Zertifizierungsnachweis | JSON:API-style `data.id`, `type`, `attributes.url` | `learningObjectInstanceEnrollment`; verwenden Dies ist keine PATCH zum Kursfortschritt |
| Aktivitätsübermittlung | JSON:API-style-Modul-ID/Typ und `attributes.submissionUrl` | `learningObjectResource` verwenden, keine `resource`-ID des Inhalts |
| L1-Feedback | JSON:API-style `feedback` mit `questions` und `score` Attributen | Verwenden Sie das aktuelle Instanzformular und eine abgeschlossene anrechenbare Registrierung |
| Sternebewertung | Einfache `rating`-Ganzzahl | 1 bis 5, keine verpackte Registrierungs- oder L1-Feedback-Payload |
| Erstellen der Administratorregistrierung | Abfrageparameter; **Kein Text** | `allowMultiEnrollment` explizit auswählen; default false |
| PATCH für die Administratorregistrierung | JSON:API-style-Registrierung bei `attributes.lastAccessDate` | Nur Enddatum für Kursinhalt-Zugriff |
| Lesezeichen, Registrierung aufheben, Aktualisierung abschließen | **Kein Text** | Verwenden Sie die exakte Methode/den Pfad und den nachfolgenden Lesevorgang. |

### Antwortformen

Die meisten Ressourcenlesevorgänge verwenden `data`, `attributes` und `relationships`. Eine Liste hat `data[]`; Ein Detail hat eine Ressource unter `data`. Erweiterte Ressourcen befinden sich in `included[]` auf oberster Ebene, nicht in vollständigen Objekten innerhalb der Verknüpfung. Beispiele sind verkürzte Illustrationen, nicht vollständige Feld- oder Staatsgarantien.

| Vorgang | Antwortinterpretation |
| --- | --- |
| LO/catalog-membership check | Direkte Objektzuordnung von öffentlicher Kurs-ID zu booleschem Wert Kein `data`-Wrapper |
| Wartelistenposition | Rohzahlentext; `-1` reicht nicht aus, um ein gültiges Wartelistenergebnis zu erstellen. |
| Bewertung | Kleines Objekt, optional mit `awardedPoints`; keine Registrierung |
| Lesezeichen | HTTP 201 mit einem leeren Textkörper |
| L1-Feedback | HTTP 204 mit einem leeren Textkörper |
| Aktivitätsübermittlung und Abschlussaktualisierung | HTTP 200 mit einem leeren Textkörper |
| Registrierung widerrufen | Erfolgreicher leerer Körper; keine JSON-Ressource erforderlich |

### Seitenumbruch und Sortierung

| Vorgang | Paging | Richtig fortfahren |
| --- | --- | --- |
| GET /learningObjects | Cursor | `page[cursor]` zuerst auslassen; Rolle, Filter, Sortieren und Einschließen beibehalten, wenn der Vorgang fortgesetzt wird |
| POST /learningObjects/query | Cursor | Wiederholen Sie die POST mit demselben Filterkörper und denselben Steuerelementen und fügen Sie den zurückgegebenen Cursor hinzu. ein nächster Link allein trägt den Körper nicht |
| Teilnehmer-/Administratorregistrierungslisten | Cursor | Die zurückgegebene Fortsetzung mit demselben Zielbenutzer und `filter.loTypes` verwenden |
| GET/Empfehlungen | Cursor | `filter.recType`, LO-Typen und `strip` unverändert lassen |
| GET conflictSessions | Versatz | Beginnen Sie bei `page[offset]=0`, verwenden Sie `page[limit]=10`, und folgen Sie dem angegebenen nächsten Link. |
| GET relatedLOs | Top-N `limit` | Standard 5; Empfehlungen/Modi für verwandte Programme: die Ergebnisse werden auf 10 begrenzt; Dies ist kein Cursor-Paging. |
| Vorschau, Mitgliedschaft und Detailvorgänge | Ohne | Fügen Sie kein Paging-Schema von einem anderen Endpunkt hinzu |

Starten Sie einen neuen Scan für einen neuen Synchronisierungslauf. **Ein Cursor ist kein dauerhafter Synchronisierungs-Checkpoint, kein stabiler Snapshot, kein exakt einmal eingegebener Feed- oder Löschstream.** Bearbeiten/decodieren Sie Cursor nicht und setzen Sie sie nach dem Ändern des Anforderungskontexts nicht fort. Überprüfen Sie die Fortsetzung und Diagnose zurückgegeben. Deduplizierung nach Ressourcentyp und ID und Beenden von Schleifen mit wiederholtem Cursor.

&quot;`GET /learningObjects`&quot; ist standardmäßig auf &quot;`filter.loTypes=course`&quot; und &quot;`sort=name`&quot; festgelegt. Die Sortierung des Fälligkeitsdatums oder des Registrierungsdatums des Teilnehmers erfordert eine explizite `filter.learnerState=enrolled,started,completed`-Teilmenge. Der implizite Satz enthält auch `notenrolled`. Der Administrator &quot;`dueDate`&quot; ist keine verwendbare Reihenfolge, obwohl er in der Liste der zulässigen Werte angezeigt wird. Verwenden Sie die Endpunktregeln, anstatt jedem Sortiertoken ein Minuszeichen hinzuzufügen.

### Einschränkungen

| Eingabe | Regel |
| --- | --- |
| Normale Anfangsseitengröße | 10 |
| Anmerkungen zu LO/Registrierungs-/Empfehlungslisten ohne Einbeziehung von | bis zu 100; 10 für tragbare Beispiele verwenden |
| Dieselben Listen mit nicht leeren Includes | Maximal 10 |
| widersprüchlicheSitzungen | Maximale Seitengröße 10, mit oder ohne Include; Der Offset muss nicht negativ sein |
| Standard-Batch mit expliziter ID | Höchstens 10 übermittelte Werte; Doppelte erhöhen die Obergrenze nicht. |
| Stapelvorschau | Maximal 100 übermittelte LO-IDs |
| Stapel sichtbarer Katalogmitgliedschaften | Maximal 10 eingereichte Kurs-IDs |
| Jeder gepunktete Include-Pfad | Maximal 7 Segmente |
| sortLanguage in der Teilnehmer-LO-Suche | Höchstens 4 Werte |
| Erweiterte Tag-/Beschriftungsausdrücke | Höchstens 10 UND-Zeilen und 20 ODER-Alternativen pro Zeile |

Eine größere No-Include-Seite erhöht keine `ids`-Obergrenze. Durch das Hinzufügen von include zu einer Anforderung mit 100 Datensätzen kann die Anforderung ungültig werden. Reduzieren Sie zuerst die Seite auf 10. Positive Seitenformate verwenden. Explizite ID-Lesevorgänge wählen eine direkte Suche aus, keine willkürliche Schnittmenge mit jedem Suchfilter.

<a id="use-include-to-retrieve-related-information"></a>

### Unterstützung nach Vorgang und Rolle einbeziehen

Verwenden Sie &quot;Nur einschließen&quot;, wenn es veröffentlicht wird. Eine Antwort, die Beziehungen enthält, fügt dem Schreiben keine Include-Unterstützung hinzu. &quot;Nicht veröffentlicht&quot; bedeutet, dass sie sich nicht auf diesen Parameter stützen; wird nicht behauptet, dass jeder nicht unterstützte Parameter auf die gleiche Weise abgelehnt wird.

| # | Vorgang | Teilnehmer | Administration | Erste und tiefere Erweiterung | Verknüpfung mit Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | Unterstützt | Unterstützt | `instances`, dann `instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | Unterstützt | Unterstützt | `instances`, dann `instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | Unterstützt | Nicht unterstützte Rolle | `instances`, dann `instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 5 | `GET /learningObjects/{id}/relatedLOs` | Unterstützt | Nicht unterstützte Rolle | `instances`, dann `instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | Unterstützt | Nicht unterstützte Rolle | `instances`, dann `subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | Unterstützt | Unterstützt | `loResources`, dann `loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | Unterstützt | Nicht unterstützte Rolle | `learningObjectResource`, dann `learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | Nicht veröffentlicht | Nicht veröffentlicht | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 12 | `GET /preview/learningObjects` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 13 | `GET /preview/learningObjects/{id}` | Nicht veröffentlicht | Nicht veröffentlicht | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 14 | `GET /recommendations` | Unterstützt | Nicht unterstützte Rolle | `learningObject`, dann `learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 16 | `DELETE /learningObjects/{id}/bookmark` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 18 | `GET /enrollments` | Unterstützt | Nicht unterstützte Rolle | `learningObject`, dann `loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 20 | `PATCH /enrollments` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 21 | `GET /enrollments/{id}` | Unterstützt | Nicht unterstützte Rolle | `loInstance`, dann `loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 23 | `DELETE /enrollments/{id}` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 24 | `POST /enrollments/{id}/l1Feedback` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 25 | `PATCH /enrollments/{id}/rate` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 26 | `GET /enrollments/{id}/waitlistPosition` | Nicht veröffentlicht | Nicht unterstützte Rolle | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 27 | `GET /users/{id}/enrollments` | Nicht unterstützte Rolle | Unterstützt | `learningObject`, dann `loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | Nicht unterstützte Rolle | Nicht veröffentlicht | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | Nicht unterstützte Rolle | Unterstützt | `loInstance`, dann `loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Nicht unterstützte Rolle | Nicht veröffentlicht | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Nicht unterstützte Rolle | Nicht veröffentlicht | Keine Berücksichtigung bei diesem Vorgang; die dokumentierte Nachlesung zu verwenden. | Lesen Sie die primäre Antwort oder den erfolgreichen leeren Körper wie angegeben. |

LO-Listen-/Abfragemodulpfade, die `loResources` enthalten, sind eingeschränkt. Verwenden Sie LO **detail** oder Instanzdetail für die Modul-/Inhaltserweiterung, wie unten dargestellt. Admin-LO/Instanzantworten erhalten die `enrollment`-Beziehung des Teilnehmers nicht nur durch Anforderung.

### JSON-Verknüpfung genau lesen

| Frage | JSON-Speicherort |
| --- | --- |
| Primäre Art und ID | `data.type` und `data.id`; jeden `data[index]` für eine Liste verwenden |
| Skalare/lokalisierte Felder | `data.attributes` oder die `attributes` der zugeordneten eingeschlossenen Ressource |
| Eine Beziehung | `data.relationships.<name>.data` als `{type,id}`-Objekt oder Null |
| Zu-viele-Beziehung | `data.relationships.<name>.data[]` Nicht vollständige verwandte Objekte |
| Erweitertes Objekt | `included[]` auf oberster Ebene entspricht **sowohl Typ als auch ID** |
| Modulinhalt | Instanz `relationships.loResources.data[]`, dann Modul `relationships.resources.data[]` |
| Ergebnis des Teilnehmermoduls | Registrierung `relationships.loResourceGrades.data[]`, dann Stufe `relationships.loResource.data` |
| Verdienungsressource des Abzeichens &quot;Verdient&quot; | `userBadge.relationships.model.data` und `attributes.modelType` |

### Mit einem klaren Detailanruf beginnen

Diese Teilnehmeranforderung enthält keinen Include und benötigt `learner:read`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lesen Sie `data.id` und `data.attributes.localizedMetadata[].name`. Im verkürzten Beispiel wird die Verknüpfung weggelassen. Diese Auslassung ist kein Beweis dafür, dass es keine Instanz oder Qualifikation gibt. Inspect verwendet das gleiche Rollenmodell und fordert die gewünschte unterstützte Beziehung an.

### Eine Beziehung hinzufügen

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

`data.relationships.instances.data[0]` lesen: sein Paar ist `(learningObjectInstance, course:77341_88001)`. Finden Sie dieses Paar an einer beliebigen Stelle in `included`. Verlassen Sie sich nicht auf `included[0]`, oder suchen Sie nach einer Instanz in `data.attributes`. Die zusätzliche Kenntnisverknüpfung in diesem verkürzten Beispiel ist kein eingeschlossener Kenntnisdatensatz.

### Modulinhalte und -kenntnisse erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. Die `instances`-Verknüpfung des LO muss mit der enthaltenen `learningObjectInstance` übereinstimmen.
2. Lösen Sie `relationships.loResources.data[]` von dieser Instanz auf `learningObjectResource` auf. Dies ist die Modul-ID, die für die Aktivitätsübermittlung verwendet werden soll.
3. Lösen Sie `relationships.resources.data[]` vom Modul auf `resource` auf. Lesen Sie den Namen, das Gebietsschema und die entsprechenden Felder für Inhalt/Bereitstellung dieser Ressource.
4. Lösen Sie die `skills`-Verknüpfung des LO separat auf `learningObjectSkill`, dann `skillLevel` und anschließend `skill` auf. Lesen Sie die `attributes.name` der entsprechenden Kenntnisse.
5. Halten Sie die primären und die enthaltenen Arrays getrennt. Auch eine tiefe Reaktion hat eine flache Top-Level-Include-Sammlung.

Der Admin-Detailaufruf kann diese Inhalts-/Kenntnispfade mit `admin:read` verwenden. Die veröffentlichten Felder unterscheiden sich vom Teilnehmerkontext. es stellt nicht die reine Teilnehmerregistrierungsbeziehung oder jedes Teilnehmerversuchsfeld zur Verfügung.

### Registrierungsfortschritt erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Beginnen Sie mit dem Clean Call, überprüfen Sie `data.relationships.loResourceGrades.data[]`, und lösen Sie dann jede Stufe um `(learningObjectResourceGrade,id)` auf. Lies die Felder &quot;`attributes.progressPercent`&quot;, &quot;`completed`&quot;, &quot;`hasPassed`&quot; und &quot;Ergebnis&quot;, sofern vorhanden. Befolgen Sie die `loResource`-Beziehung, um das Modul zu identifizieren. Ziehen Sie niemals den Abschluss nur aus dem konfigurierten Abzeichen, dem Modulnamen oder der Mitgliedschaft einer Instanz hervor.

### Polymorphe Badge-Modelle behandeln

Eine Registrierung kann mit `learnerBadge` verknüpft werden. Um die Gewinnressource eines Preises zu überprüfen, müssen Sie zuerst `include=learnerBadge` und dann `include=learnerBadge.model` anfordern.

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Zuerst Übereinstimmung mit der Abzeichenverknüpfung, dann mit der `relationships.model.data`. Ein `learningObject`-Modell kann LO-Beziehungen wie `instances` oder `skills` folgen. Ein `skillLevel`-Modell folgt stattdessen `skill` oder `badge`. `modelType` ist ein Attributhinweis, kein Includesegment und kein Ersatz für den exakten Verknüpfungstyp. Wenden Sie keine Verzweigung auf Qualifikationsniveau auf jedes erworbene Abzeichen an.

### Fehlende Verknüpfungen und ungültige Pfade

- Kein `included`-Schlüssel bei einem sauberen Aufruf ist normal. Fehlende Verknüpfungen sind kein Beweis dafür, dass das zugehörige Objekt nicht existiert.
- Wenn eine Verknüpfung vorhanden ist, das zugehörige Objekt jedoch nicht verfügbar ist, lassen Sie es ungelöst, anstatt Attribute zu erfinden.
- Verwenden Sie Beziehungsnamen, nicht JSON-Container: `instances.loResources` ist ein Pfad; `data.relationships.instances` und `included.instances` sind es nicht.
- `localizedMetadata`, `catalogs`, `questions` und normale Skalarfelder sind Attribute, keine Beziehungen, die hinzugefügt werden müssen.
- Ein gültiger Pfad überschreibt keine Kontoberechtigungen, keinen Lebenszyklus, die Sichtbarkeit adaptiver Module oder eine fehlende Konfiguration. Eine zugehörige Sammlung ist kein Versprechen eines unbegrenzten vollständigen Exports.
- Ändern Sie Include-Pfade in einer neuen Anforderung auf der ersten Seite und lassen Sie sie dann zur Fortsetzung unverändert. Behalten Sie den richtigen Text bei, wenn Sie eine Abfrage zur POST anfordern.
- Verwenden Sie die relevanten Schritte für `MODEL_PATH_DOESNT_EXIST`, `TOO_LONG_MODEL_PATH`, `BAD_REQUEST` und `PAGE_LIMIT_OVER_MAX` in Abschnitt 39.

## Identifizierungen - Ressourcenfelder und Beziehungen

### Abrufen von IDs vor dem Aufrufen eines anderen Endpunkts

Alle Beispiel-Identifizierungen sind fiktiv. Verwenden Sie die IDs, die in dem Konto zurückgegeben werden, dessen Token die Anforderung durchführt. Behandeln Sie sie als Zeichenfolgen, bewahren Sie sie genau auf und codieren Sie Pfad-/Abfragewerte. Sie dürfen ein Präfix nicht teilen, verketten oder ändern, um die ID einer anderen Ressource zu erstellen.

| Identifizierung oder Eingabe | Erkennungsendpunkt | Anleitung zur Verwendung |
| --- | --- | --- |
| Öffentliche LO-ID | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | Daten [].id; lesen Wählen Sie die gewünschten Attribute.loType aus. Über-/untergeordnete IDs können auch von SubLOs oder der prerequisiteLOs-Verknüpfung stammen. |
| Stammzertifizierungs-ID | `Learner GET /learningObjects/{certificationId}` | Lesen Sie data.attributes.rootCertificationId und übergeben Sie die exakte öffentliche ID an applicableCertification. Ziehen Sie den Stammordner nicht von der neuesten Versionsnummer ab. |
| Instanzen-ID | `GET /learningObjects/{id}?include=instances` | Auflösen von data.relations.instances.data[] für den enthaltenen Typ learningObjectInstance. Überprüfen Sie den gewünschten Zeitplan und Status. |
| Registrierungs-ID | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | Daten [].id lesen. Setzen Sie filter.loTypes absichtlich. Die Standardeinstellung ist &quot;course&quot;. Eine primäre LO-Registrierungsbeziehung besteht nicht aus jeder Mehrfacheinschreibung. Senden Sie für die zusätzlichen Registrierungen eines Teilnehmers `includeMultiInstanceEnrollments=true` an die Teilnehmerliste oder lassen Sie die ID zurückgeben, wenn die Registrierung erstellt wurde. |
| Zielbenutzer-ID | `GET /user for self; authorized Admin GET /users for another learner` | Verwenden Sie zurückgegebene Benutzer-IDs, keine E-Mails oder Anzeigenamen. Ein vom Administrator ausgewählter Pfad ändert den Tokeneigentümer nicht. |
| Modul-/LO-Ressourcen-ID | `LO detail with include=instances.loResources` | Folgen Sie der Verknüpfung loResources für die ausgewählte Instanz. Verwenden Sie die learningObjectResource-ID, nicht die Ressourcen-ID. |
| Inhaltsressourcen-ID | `LO detail with include=instances.loResources.resources` | Lösen Sie die Beziehung der Modulressourcen zur Ressource. Eine lokalisierte Ressource oder eine Übermittlungsressource unterscheidet sich von ihrem Modul. |
| Ressourcengrade-ID | `Learner GET /enrollments/{id}?include=loResourceGrades` | Lesen Sie die learningObjectResourceGrade-Verknüpfung. Befolgen Sie loResource, um das zugehörige Modul zu identifizieren, anstatt die Entgeltgruppen-ID zu teilen. |
| Konfigurierte Kennzeichen-ID | `LO detail with include=instances.badge; or skills.skillLevel.badge` | Typabzeichen auflösen. Das ist eine Definition, keine verdiente Auszeichnung. |
| Verdiente Abzeichen-ID | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | Lösen Sie den Typ userBadge auf. Die Modellbeziehung kann auf learningObject oder skillLevel abzielen. |
| IDs für Kenntnisse und Kenntnisstufen | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | Verwenden Sie Kenntnisse-IDs für Kenntnisse-APIs. Verwenden Sie für filter.skillName den Namen; für filter.skill.level verwenden den konfigurierten Level-Wert, keine zusammengesetzte ID auf Skill-Ebene. |
| Katalog-ID | `GET /catalogs in the matching authorized role` | Verwenden Sie zurückgegebene Katalog-IDs in filter.catalogIds; Durch das Auflisten einer ID wird die Katalogfreigabe nicht hinzugefügt. |
| Interne/externe Identifizierung des Autors | `Learner LO detail authorDetails and the authors relationship` | Verwenden Sie authorId mit seinem authorType für einen Abfrageautorenfilter. Eine Identifizierung eines externen Autors ist nicht automatisch eine Benutzer-ID. |
| Ankündigungsgruppen-ID | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | Verwenden Sie eine Gruppe, die dem Teilnehmer für die Filterung der Ankündigung zur Verfügung steht, keine willkürliche Administratorgruppe. |
| Identifizierung des Katalogbeschriftungswerts | `Learner GET /data/filters?type=catalogLabel` | Verwenden Sie die zurückgegebenen Identifizierungen für &quot;label-value&quot; in erweiterten Beschriftungsfiltern. Die Bezeichnung ist keine Katalog-ID. |
| Filterwert für die strukturierte Position | `Learner GET /data/filters?type=structuredLocations` | Verwenden Sie das zurückgegebene Land, Land\|Staat oder Land\|Staat\|Stadt als Hierarchiewert. es handelt sich nicht um einen Klassenzimmernamen oder eine Fantasienummer. |
| Filterwert für Ort, Tag und Kenntnisname | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | Verwenden Sie genau konfigurierte Zeichenfolgen. Diese Filter verwenden Namen, keine Objekt-IDs. |
| Empfehlungskriterien | `Learner GET /recommendationProducts and GET /recommendationRoles` | Verwenden Sie konfigurierte Kriteriennamen/-ebenen für die Abfrageobjekte. |
| ID der Feedbackfrage | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Lesen Sie data.attributes.questions[].questionId und den entsprechenden Typ sowie die obligatorischen und Bereich-/Texteinstellungen. |
| Raum-ID | `LO detail with include=instances.loResources.resources.room` | Lesen Sie den Link zum Ressourcenraum, wenn er zurückgegeben wird. keinen Raumendpunkt durch Pluralisierung des Ressourcentyps erstellen. |

### Öffentliche LO-Typen

| attributes.loType | Produktbezeichnung | Beispiel-LO-ID |
| --- | --- | --- |
| Kurs | Kurs | `course:77341` |
| learningProgram | Lernprogramm/Lernpfad | `learningProgram:9102` |
| certification | Zertifizierung | `certification:2201` |
| jobAid | Arbeitshilfe | `jobAid:8801` |

Für jede obige Zeile wird der JSON-Ressourcentyp &quot;`learningObject`&quot; verwendet. Eine Instanz, Registrierung, LO-Ressource und Inhaltsressource behalten ihre eigenen zurückgegebenen IDs und Typen bei. In den folgenden Beispielen wird kein ID-Generierungsformat festgelegt.

### Felder im Kontext lesen

- Ein Antwortattribut ist kein beschreibbares Anforderungsfeld. Verwenden Sie das separate Standardmuster des Endpunkts und die Schreibregeln.
- `duration` und `creditDuration` sind getrennte Felder. Einheiten für die Kreditlaufzeit folgen der konfigurierten Terminologie des Kontos. Benennen Sie nicht jede Dauer als verstrichene Zeit einer Live-Sitzung neu.
- `enrollment` in einem LO ist Teilnehmerkontext, keine Administratorliste. Verwenden Sie die Registrierungsendpunkte für den gewünschten Teilnehmer und die gewünschte Instanz.
- `products` und `roles` sind ältere Empfehlungsattribute. die Beziehungen &quot;`recommendationProducts`&quot; und &quot;`recommendationRoles`&quot; für neue Erweiterungen verwenden.
- Eine ausgelassene, leere oder Null-Beziehung muss anders behandelt werden als eine Verknüpfung, deren eingeschlossenes Objekt nicht verfügbar ist. Befolgen Sie die exemplarische Vorgehensweise in Abschnitt 5.
- URLs zum Starten/Herunterladen/Prüfen können eine Autorisierung oder einen Ablauftermin aufweisen. Sie dürfen sie nicht veröffentlichen oder davon ausgehen, dass sie dauerhaft gültig bleiben.

### Antwortfeldreferenz

### `learningObject`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

**Lesen der Tags und Präfixe in der Spalte &quot;Bedeutung&quot;.** `[enforced]` markiert ein Feld, das die API aus der Antwort auslässt, es sei denn, Sie fordern den Abfrageparameter `enforcedFields` an, z. B. `enforcedFields[learningObject]=catalogLabels` (eine durch Kommas getrennte Liste von Feldnamen für einen Ressourcentyp). Wenn ein Feld mit Tags zurückgegeben wird, ohne dass es angefordert wird, behandeln Sie es als optional. `[DEPRECATED]` markiert ein Feld, das aus Kompatibilitätsgründen beibehalten wurde. Verwenden Sie die in den Hinweisen genannte Ersetzung. Ein führender `name::`-Wert benennt den Ressourcen- oder Objekttyp eines verwandten oder verschachtelten Werts. Beispiel: `user::` bedeutet eine `user`-Ressource.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `adaptiveConfigs` | Array von Objekten | Administration | [erzwungen] adaptiveConfig:: Einfache Liste der adaptiven Regeln für den Kurs pro (Modul, Benutzergruppe). Jeder Eintrag bindet eine loResource an eine Benutzergruppe mit einem obligatorischen Flag. Nur Administrator. |
| `analysisLaunchUrl` | Zeichenfolge | Teilnehmer | Nur Arbeitshilfe und nur, wenn loSubType den Wert AI_COACH hat: die LTI-Relaunch-URL zum Anzeigen einer zuvor generierten AI Coach-Analyse oder eine leere Zeichenfolge, wenn noch keine vorhanden ist. |
| `authorDetails` | Array von Objekten | Teilnehmer | Verfasser: Details zu den Autoren des Lernobjekts |
| `authorNames` | Array von Zeichenfolgen | Teilnehmer/Administrator | Autorennamen des Lernobjekts. Enthält auch ältere Autoren |
| `bannerUrl` | Zeichenfolge | Teilnehmer/Administrator | Banner-URL für das Lernobjekt |
| `catalogLabels` | Array von Objekten | Teilnehmer/Administrator | [Erzwungen] catalogLabel:: Katalogbeschriftungen, die mit dem angegebenen Lernobjekt verknüpft sind |
| `catalogs` | Array von Zeichenfolgen | Teilnehmer/Administrator | Katalogmitgliedschaftsattribut. Keine Beziehung mit dem Namen &quot;Kataloge&quot; und kein Include-Pfad. |
| `completionDateSameAsApprovalDate` | boolesch | Teilnehmer/Administrator | Abschlussdatum des Lernobjekts |
| `creditDuration` | BigDecimal | Teilnehmer | Kreditdauer des Lernobjekts. Ein numerischer Rohwert, dessen Einheit durch die Kontonomenklatur definiert ist. |
| `dateCreated` | Zeichenfolge | Teilnehmer/Administrator | Erstellungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `datePublished` | Zeichenfolge | Teilnehmer/Administrator | Veröffentlichungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateUpdated` | Zeichenfolge | Teilnehmer/Administrator | Änderungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `downloadable` | boolesch | Teilnehmer/Administrator | Ob das Lernobjekt heruntergeladen werden kann. |
| `duration` | Ganzzahl | Teilnehmer | Dauer des Lernobjekts in Sekunden. Derzeit stellt dieses Feld die Gesamtdauer aller Module im Kurs zum Selbststudium dar. |
| `effectiveModifiedDate` | Zeichenfolge | Teilnehmer/Administrator | Letztes Datum, an dem das Lernobjekt geändert wird. |
| `effectivenessData` | Zeichenfolge | Teilnehmer/Administrator | [Erzwungen] Effektivitätsdaten des Lernobjekts |
| `effectivenessIndex` | Ganzzahl | Teilnehmer/Administrator | Effektivitätsindex eines Lernobjekts |
| `enrollmentType` | Zeichenfolge | Teilnehmer/Administrator | Registrierungstyp eines Lernobjekts. Selbstregistrierung, Vom Manager nominiert, Genehmigung durch Manager und automatische Registrierung |
| `extensionOverrides` | Array von Objekten | Teilnehmer/Administrator | [erzwungen] nativeExtension:: Modifikationen von Erweiterungen in LO |
| `externalSkillNames` | Array von Zeichenfolgen | Teilnehmer/Administrator | Namen externer Kenntnisse, die einem Lernobjekt zugeordnet sind |
| `gracePeriod` | Ganzzahl | Teilnehmer/Administrator | Nachfrist einer Zertifizierung |
| `gradebookAllModules` | boolesch | Teilnehmer/Administrator | Gibt an, ob das Schulungsmaterial für alle Module im Kurs gilt. |
| `gradebookEnabled` | boolesch | Teilnehmer/Administrator | Ob das Schulungsbuch für den Kurs aktiviert ist |
| `gradebookPassingScore` | Ganzzahl | Teilnehmer/Administrator | Bestehende Punktzahl für das Kurs-Schulungsbuch konfiguriert |
| `gradebookVisibleLearner` | boolesch | Teilnehmer/Administrator | Ob das Schulungsbuch für die Teilnehmer des Kurses sichtbar ist |
| `hasOptionalLoResources` | boolesch | Teilnehmer/Administrator | Ob loResource des angegebenen LO optionale Module enthält |
| `hasPreview` | boolesch | Teilnehmer/Administrator | Ob das Lernobjekt ein Vorschaumodul enthält |
| `imageUrl` | Zeichenfolge | Teilnehmer/Administrator | Miniatur-URL für das Lernobjekt |
| `instanceSwitchEnabled` | boolesch | Teilnehmer (nur Kurse) | Gibt an, ob der Kurs dem Teilnehmer ermöglicht, zu einer anderen Instanz zu wechseln. Die API-Referenz listet das Feld für beide Rollen auf, es ist in den Administratorantworten jedoch nicht enthalten. |
| `isAdaptive` | boolesch | Teilnehmer/Administrator | Ob das LO adaptiv ist |
| `isAlternateComplete` | boolesch | Teilnehmer | Ob das LO alternativ von einem anderen LO abgeschlossen wurde |
| `isBookmarked` | boolesch | Teilnehmer/Administrator | Gibt an, ob das Lernobjekt mit einem Lesezeichen versehen ist. |
| `isEnhancedLP` | boolesch | Teilnehmer/Administrator | Ob der Lernplan ein verbessertes Lernobjekt ist |
| `isExternal` | boolesch | Teilnehmer/Administrator | Ob das Lernobjekt intern oder extern ist |
| `isMqaEnabled` | boolesch | Teilnehmer/Administrator | Ob mehrere Quizversuche aktiviert sind |
| `isPrerequisiteEnforced` | boolesch | Teilnehmer/Administrator | Wird die Reihenfolge der erforderlichen Lernobjekte in einem Lernobjekt erzwungen oder nicht? |
| `isSubLoOrderEnforced` | boolesch | Teilnehmer/Administrator | Gibt an, ob die Reihenfolge der untergeordneten Lernobjekte in einem Lernobjekt erzwungen wird? |
| `loFormat` | Zeichenfolge | Teilnehmer/Administrator | Lieferart des LO z.B. ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | Ganzzahl | Teilnehmer/Administrator | Mindestanzahl von loResources, die zum Abschließen des Kurses verwendet werden müssen |
| `loSubType` | Zeichenfolge | Teilnehmer/Administrator | Typ des Lernobjekts wie ONLINE, F2F, BLENDED, VC oder ACTIVITY-basiert |
| `loType` | Zeichenfolge | Teilnehmer/Administrator | Typ des Lernobjekts wie Kurs, Lernprogramm, Zertifizierung, jobAid |
| `localizedMetadata` | Array von Objekten | Teilnehmer/Administrator | Lokalisierte Metadatenobjekte. Lesen Sie das gewünschte Gebietsschema und seinen Namen/seine Beschreibung. gehen nicht davon aus, dass der Arrayindex Null die gewünschte Sprache ist. |
| `moduleResetEnabled` | boolesch | Teilnehmer/Administrator | Zurücksetzen des Modulfortschritts für dieses Konto aktivieren |
| `modulesMandatory` | boolesch | Teilnehmer/Administrator | obligatorische Module für eine Zertifizierung |
| `multienrollmentEnabled` | boolesch | Teilnehmer (nur Kurse) | Ob der Kurs mehr als eine Registrierungsinstanz für den Teilnehmer zulässt. Die API-Referenz listet das Feld für beide Rollen auf, es ist in den Administratorantworten jedoch nicht enthalten. |
| `prequisiteConstraints` | Array von Objekten | Teilnehmer/Administrator | Voraussetzungen. Die Rechtschreibung prequisiteConstraints ist der öffentliche JSON-Schlüssel. |
| `price` | Tage | Teilnehmer/Administrator | Preis für Lernobjekte |
| `products` | Array von Objekten | Teilnehmer/Administrator | [VERALTET] [erzwungen] EmpfehlungProdukt: Empfehlungsprodukte für das LO |
| `rating` | Einspruch | Teilnehmer/Administrator | Bewertung: Bewertung eines Lernobjekts |
| `recurVersion` | Ganzzahl | Teilnehmer/Administrator | Wiederkehrende Version einer Zertifizierung |
| `recurred` | boolesch | Teilnehmer/Administrator | Gibt an, ob eine Zertifizierung wiederholt wurde |
| `recurringMonths` | Ganzzahl | Teilnehmer/Administrator | Wiederkehrende Monate einer Zertifizierung |
| `retireOn` | Zeichenfolge | Teilnehmer/Administrator | Datum, an dem das Lernobjekt eingestellt wurde. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `roles` | Array von Objekten | Teilnehmer/Administrator | [VERALTET] [erzwungen] WeiterempfehlungRolle:: Empfehlungsrollen für das LO |
| `rootCertificationId` | Zeichenfolge | Teilnehmer/Administrator | Öffentliche Stammzertifizierungs-ID für eine Zertifizierungskette Verwenden Sie das Detailergebnis des Teilnehmers für die entsprechende Zertifizierung. |
| `sections` | Array von Objekten | Teilnehmer/Administrator | [Erzwungene ] Abschnitte: Abschnitte in LP |
| `showAggregatedResources` | boolesch | Teilnehmer/Administrator | Auf Lernpfadebene aggregierte einzelne Kursressourcen anzeigen |
| `state` | Zeichenfolge | Teilnehmer/Administrator | Aktueller Status des Lernobjekts. Mögliche Werte sind Veröffentlicht und Abgelaufen . |
| `tags` | Array von Zeichenfolgen | Teilnehmer/Administrator | Mit einem Lernobjekt verknüpfte Tags |
| `unenrollmentAllowed` | boolesch | Teilnehmer/Administrator | Ob der Teilnehmer die Registrierung selbst aufheben darf |
| `uniqueId` | Zeichenfolge | Teilnehmer/Administrator | Eindeutige ID, die einem learningObject vom Autor/Administrator zugewiesen wurde |
| `whoShouldTake` | Array von Zeichenfolgen | Teilnehmer/Administrator | Beschreibung, auf wen sich das LO bezieht. Dies ist derzeit auf Kurse beschränkt. |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `alternateCompletions` | Teilnehmer | learningObject: LOs, mit denen dieses LO alternativ abgeschlossen wurde. Gibt nur das letzte LO zurück. |
| `authors` | Teilnehmer/Administrator | Benutzer: Autoren des Lernobjekts |
| `enrollment` | Teilnehmer | learningObjectInstanceEnrollment:: ID der primären Registrierung dieses Lernobjekts für den Benutzer. |
| `instances` | Teilnehmer/Administrator | [erzwungen] learningObjectInstance:: Instanzen, die mit einem Lernobjekt verknüpft sind |
| `prerequisiteLOs` | Teilnehmer/Administrator | [Erzwungen] learningObject:: Voraussetzungen für ein Lernobjekt |
| `recommendationProducts` | Teilnehmer/Administrator | recommendationProdukt:: Empfehlungsprodukte für das LO |
| `recommendationRoles` | Teilnehmer/Administrator | recommendationRole:: Empfehlungsprodukte für das LO |
| `skills` | Teilnehmer/Administrator | learningObjectSkill: Mit einem Lernobjekt verknüpfte Kenntnisse. Für das Lernprogramm und die Zertifizierung werden alle subLo-Kenntnisse vermittelt. |
| `subLOs` | Teilnehmer/Administrator | [Erzwungen] learningObject:: In diesem Lernobjekt enthaltene untergeordnete Lernobjekte. |
| `supplementaryLOs` | Teilnehmer/Administrator | [Erzwungen] learningObject:: Ergänzende Arbeitshilfeinhalte für die Darstellung eines Lernobjekts |
| `supplementaryResources` | Teilnehmer/Administrator | [Erzwungene ] Ressource:: Ergänzender Inhalt für die Darstellung eines Lernobjekts |

### `learningObjectInstance`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `completionDeadline` | Zeichenfolge | Teilnehmer/Administrator | Abschlussdatum der Lernobjektinstanz. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. Bei Zertifizierungsinstanzen beträgt die Anzahl der Tage ab dem Registrierungsdatum. |
| `dateCreated` | Zeichenfolge | Teilnehmer/Administrator | Erstellungsdatum der Lernobjektinstanz. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `enabledL1FeedbackForEachCourse` | boolesch | Teilnehmer/Administrator | Ob L1Feedback für jeden Kurs des Lernprogramms aktiviert ist, abhängig von den angewendeten Einstellungen auf Kursebene |
| `enrollmentDeadline` | Zeichenfolge | Teilnehmer/Administrator | Datum der Registrierungsfrist der Lernobjektinstanz. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `gamificationEnabled` | boolesch | Teilnehmer/Administrator | Ob Gamification für die Lernobjektinstanz aktiviert ist |
| `isAET` | boolesch | Teilnehmer | AET-Instanz |
| `isDefault` | boolesch | Teilnehmer/Administrator | Ist dies die standardmäßige Lernobjektinstanz? |
| `isFlexible` | boolesch | Teilnehmer/Administrator | Gibt an, ob Teilnehmer zwischen verfügbaren Sub-Lo-Instanzen wählen kann |
| `locale` | Zeichenfolge | Teilnehmer/Administrator | Mit der Instanz verknüpftes Gebietsschema |
| `localizedMetadata` | Array von Objekten | Teilnehmer/Administrator | Lokalisierte Metadatenobjekte. Lesen Sie das gewünschte Gebietsschema und seinen Namen/seine Beschreibung. gehen nicht davon aus, dass der Arrayindex Null die gewünschte Sprache ist. |
| `seatLimit` | Ganzzahl | Teilnehmer/Administrator | Maximale für das angegebene learningObject zugewiesene Lizenz. |
| `startDate` | Zeichenfolge | Teilnehmer/Administrator | Startdatum der Lernobjektinstanz. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `state` | Zeichenfolge | Teilnehmer/Administrator | Aktueller Status der Lernobjektinstanz. Mögliche Werte sind &quot;Aktiv&quot; und &quot;Eingestellt&quot; |
| `timeZoneCode` | Zeichenfolge | Teilnehmer | Zeitzonencode für die Lernobjektinstanz |
| `type` | Zeichenfolge | Teilnehmer/Administrator | type |
| `unenrollmentDeadline` | Zeichenfolge | Teilnehmer/Administrator | Datum der Abmeldefrist für die Lernobjektinstanz. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `validity` | Zeichenfolge | Teilnehmer/Administrator | Gültigkeitszeitraum des Lernobjekts. Wenn nicht vorhanden, dann ist die Gültigkeit für immer. Es hat das folgende Format: gefolgt von der Dauer. Beispiel:- 8d (bedeutet 8 Tage) oder 12m (bedeutet 12 Monate) oder 1y (bedeutet 1 Jahr) usw. |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `badge` | Teilnehmer/Administrator | Abzeichen: Mit der Lernobjektinstanz verknüpftes Abzeichen |
| `enrollment` | Teilnehmer | [erzwungen] learningObjectInstanceEnrollment:: Registrierungs-ID dieser Lernobjektinstanz für den Benutzer. Derzeit ist dieses Feld nur für Kurse verfügbar. |
| `l1FeedbackInfo` | Teilnehmer/Administrator | feedbackInfo:: L1-Feedback-Informationen |
| `learningObject` | Teilnehmer/Administrator | learningObject: Lernobjekt, das mit der Lernobjektinstanz verknüpft ist |
| `loResources` | Teilnehmer/Administrator | learningObjectResource: Lernobjektressourcen, die mit der Lernobjektinstanz verknüpft sind |
| `subLoInstances` | Teilnehmer/Administrator | learningObjectInstance:: Mit dieser Lernobjektinstanz verknüpfte untergeordnete Lernobjektinstanzen |

### `learningObjectInstanceEnrollment`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `completionDeadline` | Zeichenfolge | Teilnehmer/Administrator | Abschlussdatum der Lernobjektregistrierung |
| `dateCompleted` | Zeichenfolge | Teilnehmer/Administrator | Datum, an dem die Lernobjektregistrierung abgeschlossen ist. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateEnrolled` | Zeichenfolge | Teilnehmer/Administrator | Registrierungsdatum des Lernobjekts. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateStarted` | Zeichenfolge | Teilnehmer/Administrator | Startdatum der Lernobjektregistrierung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `enrollmentSource` | Zeichenfolge | Teilnehmer/Administrator | Quelle der Lernobjektregistrierung. Mögliche Werte sind SELF_ENROLL, ADMIN_ENROLL, MGR_ENROLL, MGR_APPROVAL, AUTO_ENROLL und LMS_MIGRATION. |
| `hasPassed` | boolesch | Teilnehmer/Administrator | [Erzwungen] Ob die Lernobjektregistrierung bestanden wurde |
| `lastAccessDate` | Zeichenfolge | Teilnehmer/Administrator | Enddatum des Inhaltszugriffs. nicht die Zeit, zu der der Teilnehmer den Inhalt zuletzt besucht hat; Administrator-Kurs-PATCH aktualisiert dieses Feld. |
| `previousExpiryDate` | Zeichenfolge | Teilnehmer/Administrator | [erzwungen] vorheriges Ablaufdatum der Zertifizierung |
| `previousState` | Zeichenfolge | Teilnehmer/Administrator | [Erzwungen] vorheriger Zertifizierungsstatus |
| `progressPercent` | Ganzzahl | Teilnehmer/Administrator | [Erzwungen] Prozentsatz des Fortschritts bei der Lernobjektregistrierung |
| `purchasedPrice` | Tage | Teilnehmer/Administrator | Erworbener Preis für ein Lernobjekt |
| `rating` | Tage | Teilnehmer/Administrator | [Erzwungen] Bewertung eines vom Teilnehmer bereitgestellten Lernobjekts |
| `score` | Zahl | Teilnehmer/Administrator | [Erzwungen] Bewertung in dieser Lernobjektregistrierung erreicht |
| `state` | Zeichenfolge | Teilnehmer/Administrator | Aktueller Status der Lernobjektregistrierung. Mögliche Werte sind STARTED, ENROLLED, WAITING, PENDING_APPROVAL, PENDING_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | Zeichenfolge | Teilnehmer/Administrator | URL für externe Zertifizierungsnachweise. Die Einreichung des Teilnehmernachweises verwendet diesen öffentlichen Schlüssel. |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `learner` | Teilnehmer/Administrator | Benutzer: Teilnehmer-ID der Lernobjektregistrierung |
| `learnerBadge` | Teilnehmer/Administrator | userBadge:: Abzeichen, das mit der Lernobjektregistrierung verknüpft ist |
| `learningObject` | Teilnehmer/Administrator | learningObject: Lernobjekt-ID der Lernobjektregistrierung |
| `loInstance` | Teilnehmer/Administrator | learningObjectInstance:: Lernobjektinstanz für die Lernobjektregistrierung |
| `loResourceGrades` | Teilnehmer/Administrator | [erzwungen] learningObjectResourceGrade:: Ressourcen-IDs für Lernobjekte sind für dieses Lernobjekt gültig. Ist nur für Kurse verfügbar. |

### `learningObjectResource`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | Zeichenfolge | Teilnehmer | Nur Arbeitshilfe und nur, wenn loSubType den Wert AI_COACH hat: die LTI-Relaunch-URL zum Anzeigen einer zuvor generierten AI Coach-Analyse oder eine leere Zeichenfolge, wenn noch keine vorhanden ist. |
| `checklistComment` | Zeichenfolge | Teilnehmer | Kommentar des Reviewers zur Checklistenauswertung |
| `checklistEvaluationStatus` | Zeichenfolge | Teilnehmer/Administrator | Status der Checklistenbewertung viz. AUSSTEHEND, BESTANDEN, FEHLGESCHLAGEN |
| `creditDuration` | BigDecimal | Teilnehmer/Administrator | Kreditdauer des Moduls oder der Sitzung. Ein numerischer Rohwert, dessen Einheit durch die Kontonomenklatur definiert ist. |
| `externalReporting` | boolesch | Teilnehmer/Administrator | Wenn dieser Wert wahr ist, sollte das Modul keine Berichtsinformationen senden, wenn es in Prime abgespielt wird |
| `hasContentDrivenAttemptTracking` | boolesch | Teilnehmer/Administrator | Ob für die Ressource die inhaltsgesteuerte Nachverfolgung von Versuchen aktiviert ist |
| `isChecklistMandatory` | boolesch | Teilnehmer/Administrator | Wenn der Ressourcentyp ACTIVITY und der Ressourcen-SubType CHECKLIST ist, kann der Checklistentyp entweder obligatorisch oder nicht obligatorisch sein. |
| `isExpiredSubmission` | boolesch | Teilnehmer | Wenn die Einreichung abgelaufen ist |
| `launchMode` | Zeichenfolge | Teilnehmer/Administrator | Modulstartmodus: EMBED wird im Player gestartet; POPUP wird in einem neuen Fenster gestartet |
| `learnerAttemptInfo` | Einspruch | Teilnehmer | learnerVersuchInfo: Informationen des Teilnehmers in der angegebenen loResource versuchen |
| `loResourceType` | Zeichenfolge | Teilnehmer/Administrator | Typ der Lernobjektressource. Mögliche Werte sind &quot;Inhalt&quot;, &quot;Vorarbeit&quot;, &quot;Vortest&quot;, &quot;Testout&quot;. |
| `localizedMetadata` | Array von Objekten | Teilnehmer/Administrator | Lokalisierte Metadatenobjekte. Lesen Sie das gewünschte Gebietsschema und seinen Namen/seine Beschreibung. gehen nicht davon aus, dass der Arrayindex Null die gewünschte Sprache ist. |
| `mandatory` | boolesch | Teilnehmer | Ob LOResource obligatorisch ist oder nicht |
| `multipleAttempt` | Einspruch | Teilnehmer/Administrator | multipleAttempt: Mehrfachversuchsinformation des Moduls |
| `multipleAttemptEnabled` | boolesch | Teilnehmer/Administrator | Gibt an, ob auf Modulebene mehrere Versuche aktiviert werden. |
| `previewEnabled` | boolesch | Teilnehmer/Administrator | Ob es sich um ein Vorschaumodul handelt |
| `resourceSessionState` | Zeichenfolge | Teilnehmer | Nur vorhanden, wenn der Teilnehmer sich in der WARTELISTE für die Ressourcensitzung befindet |
| `resourceSubType` | Zeichenfolge | Teilnehmer/Administrator | Art der Aktivität. Mögliche Werte sind Keine, Übermittlung |
| `resourceType` | Zeichenfolge | Teilnehmer/Administrator | Typ der Ressource. Mögliche Werte sind ELEARNING, ACTIVITY, F2F, VC |
| `sessionRecordingInfo` | Array von Objekten | Teilnehmer/Administrator | sessionRecordingInfo: Details zur Sitzungsaufzeichnung. |
| `showChecklistComment` | boolesch | Teilnehmer | Ob der Kommentar des Überprüfers für den Teilnehmer sichtbar ist |
| `showReviewerNameToLearner` | boolesch | Teilnehmer | Ob der Name des Überprüfers für den Teilnehmer sichtbar ist |
| `submissionDate` | Zeichenfolge | Teilnehmer/Administrator | Datum der Einreichung |
| `submissionEnabled` | boolesch | Teilnehmer/Administrator | Ob die Dateiübermittlung für die Aktivität aktiviert ist oder nicht |
| `submissionState` | Zeichenfolge | Teilnehmer/Administrator | Status der Einreichung viz. PENDING_SUBMISSION, PENDING_APPROVAL, APPROVED |
| `submissionUrl` | Zeichenfolge | Teilnehmer/Administrator | Dateiübermittlungs-URL für Aktivität loResource von resourceSubType SUBMISSION |
| `timeSlot` | Einspruch | Teilnehmer/Administrator | timeSlot:: Zeitfenster, das Konflikte verursacht |
| `vcHostingSystem` | Zeichenfolge | Teilnehmer/Administrator | VC-Hosting-System - Adobe Connect, BJ, Verbindung usw. |
| `version` | Ganzzahl | Teilnehmer/Administrator | Version der Lernobjektressource |
| `weight` | Tage | Teilnehmer/Administrator | Gewicht der LO-Ressource in Prozent (0-100) |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `checklistReviewedBy` | Teilnehmer | Benutzer: Benutzer, der die Checkliste ausgewertet hat |
| `learningObject` | Teilnehmer/Administrator | learningObject: Lernobjekt-ID (Kurs/JobAid) der Lernobjektressource |
| `loInstance` | Teilnehmer/Administrator | learningObjectInstance:: Lernobjektinstanz der Lernobjektressource |
| `resources` | Teilnehmer/Administrator | Ressource: Gebietsschemabasierte Ressourcen für dieses Modul |

### `resource`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `CCCriteria` | Zeichenfolge | Teilnehmer/Administrator | URL für den Ressourceninhalt. Sie müssen den integrierbaren Player verwenden, um dies zu spielen. Bei F2F ist dies der Ort des Klassenzimmers. |
| `authorDesiredDuration` | Ganzzahl | Teilnehmer/Administrator | Dauer des Lernobjekts, wie vom Autor festgelegt |
| `avatarUrls` | Array von Zeichenfolgen | Administration | Avatar-URL der Kursleiter |
| `captionData` | Array von Zeichenfolgen | Teilnehmer/Administrator | Beschriftungsdaten für VIDEO-Ressourcen, einschließlich Sprache, URLs und Metadaten |
| `captionSourceUrl` | Zeichenfolge | Teilnehmer/Administrator | Beschriftungsquell-URL |
| `clearStateOnCmiExitNormal` | boolesch | Teilnehmer/Administrator | [Erzwungen] Löschen von Statusdaten auf cmi.exit=normal |
| `completionDeadline` | Zeichenfolge | Teilnehmer/Administrator | Ausfülltermin für Ressourcen vom Typ VC und F2F |
| `contentStructureInfoUrl` | Zeichenfolge | Teilnehmer/Administrator | URL für Inhaltsstrukturinformationen für CAPI-Ressourcen |
| `contentType` | Zeichenfolge | Teilnehmer/Administrator | Mit der Ressource verknüpfter Inhaltstyp. Mögliche Werte sind AICC, CP, DOC, OFFLINE, PDF, PPT, PR, SCORM12, SCORM2004, TINCAN, VIDEO, Virtual Classroom, Activity, Classroom, Adobe Connect |
| `contentZipSize` | Ganzzahl | Teilnehmer/Administrator | ZIP-Größe für den Ressourceninhalt, sofern verfügbar |
| `contentZipUrl` | Zeichenfolge | Teilnehmer/Administrator | Zip-URL für den Ressourceninhalt, sofern verfügbar |
| `dateCreated` | Zeichenfolge | Teilnehmer/Administrator | Erstellungsdatum der Ressource. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateStart` | Zeichenfolge | Teilnehmer/Administrator | Startzeit für Ressourcen vom Typ VC, F2F |
| `desiredDuration` | Ganzzahl | Teilnehmer/Administrator | Gewünschte Dauer der Ressource |
| `downloadUrl` | Zeichenfolge | Teilnehmer/Administrator | URL für den Ressourceninhalt herunterladen, sofern verfügbar |
| `extraData` | Zeichenfolge | Teilnehmer/Administrator | Alle anderen zusätzlichen Daten, um die Ressource wiederzugeben. |
| `hasQuiz` | boolesch | Teilnehmer/Administrator | Gibt an, ob die Ressource Quizinhalte enthält? |
| `hasToc` | boolesch | Teilnehmer/Administrator | Gibt an, ob eine Ressource ein Inhaltsverzeichnis enthält? |
| `inferPassOnComplete` | boolesch | Teilnehmer/Administrator | [Erzwungen] Annehmen, dass es für Ressourcen ohne Quizpunktzahl auf der Grundlage des Abschlussstatus bestanden hat |
| `instructorNames` | Array von Zeichenfolgen | Teilnehmer/Administrator | Kursleiternamen für VC- und F2F-Ressourcen |
| `isDefault` | boolesch | Teilnehmer/Administrator | Ob die Ressource die Standardressource ist |
| `isExternalUrl` | boolesch | Teilnehmer/Administrator | Wenn die Anlage eine externe URL ist |
| `launchUrl` | Zeichenfolge | Teilnehmer/Administrator | Start-URL, die dem Modul des LO zugeordnet ist |
| `locale` | Zeichenfolge | Teilnehmer/Administrator | Gebietsschema der Ressource |
| `location` | Zeichenfolge | Teilnehmer/Administrator | URL für den Ressourceninhalt. Sie müssen den integrierbaren Player verwenden, um dies zu spielen. Bei F2F ist dies der Ort des Klassenzimmers. |
| `name` | Zeichenfolge | Teilnehmer/Administrator | Name der Ressource |
| `onlyQuiz` | boolesch | Teilnehmer/Administrator | Gibt es bei der Ressource nur Quizinhalte? |
| `reportingInfo` | Zeichenfolge | Teilnehmer/Administrator | Berichtsinformationen für diese Ressource |
| `reportingType` | Zeichenfolge | Teilnehmer/Administrator | Berichtstyp. Mögliche Werte sind NONE, AICC, CAPI, SCORM12, SCORM2004, TINCAN |
| `roomLocation` | Zeichenfolge | Teilnehmer/Administrator | Standortinformationen für virtuelle Klassenzimmer |
| `seatLimit` | Ganzzahl | Teilnehmer/Administrator | Bei F2f ist dies die Anzahl der Plätze im Klassenzimmer. |
| `timeZoneCode` | Zeichenfolge | Teilnehmer/Administrator | Zeitzonencode der Sitzung für VC, Ressourcen vom Typ F2F |
| `type` | Zeichenfolge | Teilnehmer/Administrator | type |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `room` | Teilnehmer/Administrator | Raum: Mit der Ressource verknüpfter Raum |

### `learningObjectResourceGrade`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `completed` | boolesch | Teilnehmer/Administrator | Grad abgeschlossen für loResource |
| `dateCompleted` | Zeichenfolge | Teilnehmer/Administrator | Datum, an dem die Registrierung der Lernobjektressource abgeschlossen ist. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateStarted` | Zeichenfolge | Teilnehmer/Administrator | Startdatum der Lernobjektressourcenregistrierung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `dateSuccess` | Zeichenfolge | Teilnehmer/Administrator | Erfolgsdatum der Lernobjektressourcenregistrierung. Das Datum ist im ISO 8601-Format JJJJ-MM-TTh:mm:ss.fffZ. |
| `duration` | Tage | Teilnehmer/Administrator | In Sekunden verbrachte Zeit für diese Lernobjektressource |
| `hasPassed` | boolesch | Teilnehmer/Administrator | Ob die Registrierung der Lernobjektressource bestanden wurde |
| `highestScore` | Tage | Teilnehmer/Administrator | Höchste Punktzahl in dieser Lernobjektressourcenregistrierung |
| `maxScore` | Tage | Teilnehmer/Administrator | Maximale Punktzahl, die in dieser Lernobjektressourcenregistrierung erreicht werden kann |
| `progressPercent` | Ganzzahl | Teilnehmer/Administrator | Prozentsatz des Fortschritts bei der Registrierung von Lernobjektressourcen |
| `score` | Tage | Teilnehmer/Administrator | In dieser Lernobjektressourcenregistrierung erzielte Punktzahl |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `loResource` | Teilnehmer/Administrator | learningObjectResource: Lernobjektressourcen-ID der Lernobjektressourcen-Registrierung |

### `feedbackInfo`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `questions` | Array von Objekten | Teilnehmer/Administrator | feedbackQuestion: Feedback-Fragen |
| `score` | Ganzzahl | Teilnehmer/Administrator | Feedback-Punktzahl |
| `showAutomatically` | boolesch | Teilnehmer/Administrator | Gibt an, ob Feedback nach Abschluss automatisch angezeigt wird. |

Für dieses Antwortmodell ist keine Beziehungserweiterung definiert.

### `feedbackQuestion`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `answer` | Zeichenfolge | Teilnehmer/Administrator | Antwort auf die Feedbackfrage |
| `localizedMetadata` | Array von Objekten | Teilnehmer/Administrator | Lokalisierte Metadatenobjekte. Lesen Sie das gewünschte Gebietsschema und seinen Namen/seine Beschreibung. gehen nicht davon aus, dass der Arrayindex Null die gewünschte Sprache ist. |
| `mandatory` | boolesch | Teilnehmer/Administrator | Ist diese Frage obligatorisch? |
| `order` | Ganzzahl | Teilnehmer/Administrator | Die Reihenfolge der Frage in der gesamten Liste der Feedbackfragen |
| `questionId` | Zeichenfolge | Teilnehmer/Administrator | Frage-ID der Feedbackfrage |
| `questionType` | Zeichenfolge | Teilnehmer/Administrator | Fragentyp der Feedbackfrage. Mögliche Werte sind l1Qualitative, Likability, scaleTen |
| `rangeEnd` | Ganzzahl | Teilnehmer/Administrator | Ende des Bereichs für Fragen vom Typ NPS (gilt nur für neue Feedback-Workflows) |
| `rangeStart` | Ganzzahl | Teilnehmer/Administrator | Anfang des Bereichs für Fragen vom Typ NPS (nur bei neuen Feedback-Workflows anwendbar) |
| `textMaxLength` | Ganzzahl | Teilnehmer/Administrator | Maximale zulässige Länge der Antwort für qualitative Fragen/Fragen vom Typ Text (gilt nur für Workflows mit neuen Feedback-Formularen) |

Für dieses Antwortmodell ist keine Beziehungserweiterung definiert.

### `sessionConflict`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

Dieses Modell weist in seiner veröffentlichten Form keine geschäftlichen Attribute auf. ihre Beziehungen zu nutzen.

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `course` | Teilnehmer/Administrator | learningObject: Kurs einer Sitzung, die einen Konflikt verursacht |
| `courseInstance` | Teilnehmer/Administrator | learningObjectInstance:: Kursinstanz einer in Konflikt stehenden Sitzung |
| `learningObjectResource` | Teilnehmer/Administrator | learningObjectResource: LO-Ressource der in Konflikt stehenden Sitzung |
| `rootLearningObject` | Teilnehmer/Administrator | learningObject: Root-Lernobjekt eines in Konflikt stehenden Kurses |
| `rootLearningObjectInstance` | Teilnehmer/Administrator | learningObjectInstance:: Lernobjektinstanz der Lernobjektressource |

### `recommendation`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `externalSkills` | Einspruch | Teilnehmer/Administrator | Details der externen Kenntnisse, aufgrund derer das Lernobjekt empfohlen wurde |
| `internalSkills` | Einspruch | Teilnehmer/Administrator | Details zu den internen Kenntnissen, aufgrund derer das Lernobjekt empfohlen wurde |
| `reason` | Array von Zeichenfolgen | Teilnehmer/Administrator | Grund für Empfehlung |
| `reasonModel` | Array von Objekten | Teilnehmer/Administrator | recommendationReasonModel:: Grund für Empfehlung |

| Beziehung | Veröffentlichter Modellkontext | Ziel und Bedeutung |
| --- | --- | --- |
| `learningObject` | Teilnehmer/Administrator | learningObject: Empfohlene Lernobjekt-ID |

### `learningObjectPreview`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `catalogLabels` | Array von Objekten | Teilnehmer/Administrator | [Erzwungen] catalogLabel:: Katalogbeschriftungen, die mit dem angegebenen Lernobjekt verknüpft sind |
| `imageUrl` | Zeichenfolge | Teilnehmer/Administrator | Miniatur-URL für das Lernobjekt |
| `localizedMetadata` | Array von Objekten | Teilnehmer/Administrator | Lokalisierte Metadatenobjekte. Lesen Sie das gewünschte Gebietsschema und seinen Namen/seine Beschreibung. gehen nicht davon aus, dass der Arrayindex Null die gewünschte Sprache ist. |

Für dieses Antwortmodell ist keine Beziehungserweiterung definiert.

### `loInstanceSummary`

Die folgenden Felder beschreiben Antwortmodelle, nicht die Schreibberechtigung. Eine Ressourcentyp, ein Registrierungsstatus, eine Kontoeinstellung oder eine verfügbare Beziehung können bestimmen, welche Werte zurückgegeben werden. Wenn ein Modell in der Referenz vorhanden ist, stehen dieser Rolle nicht alle Vorgänge zur Verfügung.

| Attribut | JSON-Typ | Veröffentlichter Modellkontext | Bedeutung |
| --- | --- | --- | --- |
| `asOf` | Zeichenfolge | Teilnehmer/Administrator | Zeitstempel für die neueste Antwort |
| `completionCount` | Ganzzahl | Teilnehmer/Administrator | Anzahl der Teilnehmer, die die angegebene learningObject-Instanz bereits abgeschlossen haben |
| `enrollmentCount` | Ganzzahl | Teilnehmer/Administrator | Anzahl der Registrierungen in der angegebenen learningObject-Instanz |
| `seatLimit` | Ganzzahl | Teilnehmer/Administrator | Maximale Anzahl von Lizenzen, die in der angegebenen learningObject-Instanz zulässig sind |
| `waitlistCount` | Ganzzahl | Teilnehmer/Administrator | Anzahl der Teilnehmer in der Warteschlange für Registrierungs-Wartezeiten |
| `waitlistLimit` | Ganzzahl | Teilnehmer/Administrator | Maximale Anzahl von Wartelisten, die für eine Lernobjektinstanz konfiguriert sind |

Für dieses Antwortmodell ist keine Beziehungserweiterung definiert.

## Endpunkt 1

**GET /learningObjects**

**Zweck:** Lernobjekte auflisten.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 70 U/min |
| Administration | `admin:read` | 500 rph |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Optional | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `page[cursor]` | Abfrage | Zeichenfolge | Optional | Optional | Fortsetzung, die von der vorherigen Anforderung zurückgegeben wurde. bei der ersten Anforderung weglassen; Rolle, Filter, Sortierung zu behalten und unverändert einzubeziehen. |
| `page[limit]` | Abfrage | Ganzzahl | Optional. Standard `10` | Optional. Standard `10` | Seitengröße: default 10; max. 10 mit einer nicht-leeren Include-Angabe und 100 ohne Include-Angabe. Verwenden Sie 10 in Beispielen. |
| `filter.loTypes` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional. Standard `"course"`; zulässig: 1, 2, 3, 4`course`&#x200B;`learningProgram`&#x200B;`jobAid`&#x200B;`certification` | Optional. Standard `"course"`; zulässig: 1, 2, 3, 4`course`&#x200B;`learningProgram`&#x200B;`jobAid`&#x200B;`certification` | Wählen Sie den Filter basierend auf dem Typ des Lernobjekts aus. |
| `filter.catalogIds` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Optional | Erwähnen Sie die Katalog-IDs, aus denen das Ergebnis gefiltert werden soll |
| `filter.learnerState` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional. zulässig: `enrolled`, `completed`, `started`, `notenrolled` | Nicht veröffentlicht | Wählen Sie den Filter basierend auf dem Teilnehmerstatus aus den verfügbaren Optionen aus. |
| `filter.bookmarks` | Abfrage | boolesch | Optional | Optional | Wählen Sie aus, ob Sie anhand von Lesezeichen filtern möchten. Wenn Sie diese Option wählen, ist kein anderer Filter oder kein anderes Feld verfügbar, außer page_limit, page_offset und includes. |
| `sort` | Abfrage | Zeichenfolge | Optional. Standard `"name"`; zulässig: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13`name`&#x200B;`date`&#x200B;`dateCreated`&#x200B;`dateEnrolled`&#x200B;`-name`&#x200B;`-date`&#x200B;`dueDate`&#x200B;`-dateCreated`&#x200B;`-dateEnrolled`&#x200B;`effectiveness`&#x200B;`rating`&#x200B;`-rating`&#x200B;`-recommendationScore` | Optional. Standard `"name"`; zulässig: 1, 2, 3, 4, 5, 6, 7, 8`name`&#x200B;`date`&#x200B;`-name`&#x200B;`-date`&#x200B;`dueDate`&#x200B;`effectiveness`&#x200B;`rating`&#x200B;`-rating` | Wählen Sie die Sortierung aus, die auf die Ergebnisse angewendet werden soll. Die Sortierung auf der Grundlage der Empfehlungsbewertung gilt nur für LOs mit PRL-Aktivierung. |
| `filter.cityName` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie den genauen Ortsnamen an, um die Ergebnisse zu filtern. |
| `filter.lo.locationId` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | LOs nach Standort-ID filtern (Standardgebietsschema des Kontos). Akzeptiert einen oder mehrere hierarchische Pfadwerte: Nur Land, Land\|Bundesstaat oder Land\|Bundesstaat\|Stadt. IDs werden von /data/filters?type=structuredLocations zurückgegeben. |
| `filter.announcedGroups` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie die IDs der Ankündigungsgruppe an, um die Ergebnisse zu filtern. |
| `filter.skillName` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie den genauen Namen der Qualifikation an, um die Ergebnisse zu filtern. |
| `filter.skill.level` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie die genauen Kenntnisstufen an, um die Ergebnisse zu filtern. |
| `filter.tagName` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie zum Filtern der Ergebnisse den genauen Tag-Namen an. |
| `language` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Wichtige Sprachen. Beispiel:- en, fr, ja usw. |
| `ids` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Optional | Maximal 10 öffentliche IDs für diese Ressource. Direkte Suche; kombinieren Sie es nicht mit einem Beispiel für die gefilterte Suche oder hängen von einem normalen Paging ab. |
| `filter.duration.range` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie Zeitbereiche an, die durch Kommas getrennt sind, z. B. &quot;filter.duration.range=0-200,300-1200&quot;. |
| `filter.priceRange` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Geben Sie die durch Kommas getrennten Preisbereiche an, z. B. &quot;filter.priceRange=0-200,300-1200&quot;. |
| `filter.price` | Abfrage | Zeichenfolge | Optional. zulässig: `free`, `paid` | Nicht veröffentlicht | Legen Sie filter.price=paid fest, um nur bezahlte Lernobjekte zu erhalten. filter.price=kostenlos, um kostenlose Lernobjekte zu erhalten |
| `filter.loFormat` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional. zulässig: 0, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom`&#x200B;`Activity` | Nicht veröffentlicht | Geben Sie eine oder mehrere Lieferarten an, die als Filter angewendet werden sollen. |
| `filter.jobAidType` | Abfrage | Zeichenfolge | Optional. zulässig: `AI_COACH` | Nicht veröffentlicht | Lernobjekte nach Arbeitshilfetyp filtern (nur bei Filterung von Arbeitshilfen anwendbar) |
| `filter.ignoreHigherOrderLOEnrollment` | Abfrage | boolesch | Optional | Nicht veröffentlicht | Legen Sie filter.ignoreHigherOrderLOEnrollment=true fest, um Kurse aufzulisten, die Teil eines LO höherer Ordnung sind und für die sich der Teilnehmer registriert hat. Der Standardwert ist &quot;false&quot;, was darauf hinweist, dass Kurse Teil eines LO mit höherer Ordnung sind und wenn der Teilnehmer nicht registriert ist, nicht aufgeführt werden. |
| `filter.ignoreEnhancedLP` | Abfrage | boolesch | Optional. Standard `true` | Optional. Standard `true` | Legen Sie filter.ignoreEnhancedLP=false fest, um die erweiterten Lernprogramme aufzulisten. Der Standardwert ist true. |
| `sortLanguage` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Optional | Die Reihenfolge, in der die Suchergebnisse nach Sprache sortiert werden sollen. Wird mit Sortierparametern wie Name verwendet. Es können maximal 4 Werte übergeben werden. |
| `filter.creationDate.range` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Optional | CreationDate-Zeitbereichsfilter. Nur ein Zeitbereich kann übergeben werden, Array [startTime, endTime], Start- und Endzeit sollten im ISO 8601-Format vorliegen. |
| `filter.excludeAdaptiveLps` | Abfrage | boolesch | Optional | Optional | Adaptive LPs aus Suchergebnissen ausschließen |
| `filter.alternateCompleteLo.mode` | Abfrage | Zeichenfolge | Optional. zulässig: `union`, `intersection` | Optional. zulässig: `union`, `intersection` | Filtern von Lernobjekten basierend auf dem alternativen Abschlussstatus. Zulässige Werte: Union (einschließlich alternativer vollständiger LOs neben normalen Ergebnissen), Schnittmenge (nur alternative vollständige LOs zurückgeben) |
| `filter.alternateCompleteLo.exclude` | Abfrage | Zeichenfolge | Optional. zulässig: `completed` | Optional. zulässig: `completed` | Ausschließen der Teilnehmerstatus von alternativen Abschlussergebnissen. Gilt nur, wenn &quot;filter.alternateCompleteLo.mode&quot; festgelegt ist. Zulässige Werte: abgeschlossen |

### Mit einer übersichtlichen Liste beginnen

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Jeder `data[]`-Datensatz ist `learningObject`. Lesen Sie `attributes.localizedMetadata[].name` anstelle von `attributes.name`. Eine leere erfolgreiche Seite kann bedeuten, dass kein passender barrierefreier Inhalt vorhanden ist. Überprüfen Sie die Fortsetzung, bevor Sie einen Scan als abgeschlossen erklären.

### Teilnehmerfilter und Sortierung

- Der standardmäßige LO-Typ ist `course`, nicht alle vier Typen. Verwenden Sie &quot;`learningProgram`&quot;, um Lernpfade einzuschließen. Erweiterte Programme benötigen ebenfalls `filter.ignoreEnhancedLP=false`.
- Katalogkennungen von `GET /catalogs` abrufen; Kenntnisse-/Tag-/Städtenamen von Teilnehmer `GET /data`; strukturierte Standort- und Beschriftungswerte von Teilnehmer `GET /data/filters`. In der Identifizierung-Referenz in Abschnitt 6 werden Namen, Hierarchiewerte und IDs unterschieden.
- `filter.bookmarks=true` wählt die persönlichen Lesezeichen des Anrufers aus. Nur Paging beibehalten und Steuerelemente einschließen; nicht mit anderen Filtern kombinieren.
- `ids` ist eine direkte Suche mit maximal 10 bekannten LO-IDs, keine Schnittmenge mit jedem Suchfilter. Erhalten Sie zurückgegebene IDs und nehmen Sie keine Eingabereihenfolge an.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`, `dateEnrolled` und `-dateEnrolled` erfordern eine explizite Teilmenge des Teilnehmerstatus von `enrolled`, `started` und `completed`. `dateCreated` und `-dateCreated` werden abgelehnt, wenn `jobAid` angefordert wird. Verwenden Sie nur Sortiertoken in der Parametertabelle der Rolle. `-dueDate` ist nicht aufgeführt.

### Administratoranforderungen

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Verwenden Sie nur effektive Administratorfilter für eine Administratorliste. Verlassen Sie sich nicht auf die Optionen &quot;`sortLanguage`&quot;, &quot;`filter.creationDate.range`&quot;, &quot;`filter.excludeAdaptiveLps`&quot; oder &quot;`filter.alternateCompleteLo`&quot;, um die Administratorergebnisse einzugrenzen, obwohl sie im Verweis angezeigt werden. `dueDate` stellt keine Fälligkeitsdatumsreihenfolge des Administrators bereit und kann eine Metadatenwarnung mit HTTP 200 zurückgeben. Bevorzugen Sie `name`, `-name`, `date`, `-date` oder eine andere anwendbare unterstützte Reihenfolge.

Eine Administratorliste ist nicht die Ansicht des ausgewählten Teilnehmers. Es wird nicht die reine Teilnehmerregistrierungsbeziehung hinzugefügt. Verwenden Sie das entsprechende Teilnehmer-Token für die Teilnehmererkennung oder die Administratorregistrierungspfade für die Zuweisungen eines bestimmten Teilnehmers.

### Hinzufügen einer unterstützten Erweiterung

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lösen Sie die Verknüpfung `instances` und `skills` mithilfe von Abschnitt 5 auf. Verwenden Sie LO-Details, nicht diese Liste, um Module bis `instances.loResources.resources` zu erweitern.

### Fehler und Vorbehalte

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Inkompatible Lesezeichenfilter | 400; INCORRECT_FIELD_VALUE | &#x200B;1. Entwickler: Entfernen Sie Katalog, Teilnehmerstatus, Kenntnisse, Tag, Sprache, IDs, Preis, Dauer, Bereitstellung und andere Filter aus dem Lesezeichenaufruf. 2. Entwickler: Starten Sie eine saubere Lesezeichenanforderung mit nur Paging-/Include-Steuerelementen. 3. Administrator: Keine UI-Änderung behebt inkompatible Parameterkombinationen. |
| Sortierung nach Fälligkeits-/Registrierungsdatum ohne die erforderlichen Teilnehmerstatus | 400; INCORRECT_FIELD_VALUE | &#x200B;1. Entwickler: add filter.learnerState=enrolled,started,completed or choose another allowed sort. 2. Entwickler: Starten Sie das Paging nach dem Ändern der Abfrage neu. 3. Administrator: Für diese Formatregel ist keine Änderung der Benutzeroberfläche erforderlich. |
| Unbekannter Ort oder nicht verfügbare Ankündigungsgruppe | 400; BAD_REQUEST | &#x200B;1. Entwickler: Erhalten Sie Städtewerte über /data und Ankündigungsgruppen über die userGroups-Anforderung des Teilnehmers. 2. Administrator: Überprüfen Sie die Gruppe des Teilnehmers und die Ankündigungsgruppe, wenn eine Gruppe fehlt. 3. Autor: den gewünschten Inhalt nur überprüfen, wenn der Filterwert und die Zielgruppe korrekt sind. |
| Zu große Seiten- oder ID-Stapel ungültiger Include | 400; PAGE_LIMIT_OVER_MAX, BAD_REQUEST oder Modellpfaddiagnose | &#x200B;1. Entwickler: Verwenden Sie Seitengröße 10, höchstens 10 IDs und eine unterstützte Include-Datei. 2. Entwickler: Modulerweiterung auf LO-Details verschieben. 3. Integrations-Admin: check Grants nur, wenn die Antwort separat auf einen Autorisierungsfehler hinweist. |

Ein positives Ergebnis in Bezug auf Mitgliedschaft, Empfehlung oder Sichtbarkeit ist nicht der Nachweis der Selbsteinschreibung, einer bezahlten Berechtigung, verfügbarer Lizenzen, erfüllter Voraussetzungen oder einer Startberechtigung. Die Einstellungen für Veröffentlichung, Freigabe und Instanz gelten weiterhin.

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Cursor; Lassen Sie Seite[Cursor] bei der ersten Anforderung weg. Mit IDs sind Sie nicht von gewöhnlichem Listen-Paging abhängig. Verwenden Sie die separaten Regeln für Abschnitt 5 für den Lesezeichenpfad.
- **Sortierung:** Die Parametertabelle enthält rollenspezifische Werte und Standardwerte. Es gelten die oben genannten Einschränkungen für Datum/Registrierungsstatus.
- **Einschließen:** LO-Beziehungen für Teilnehmer- und Administratorunterstützung. Beginnen Sie mit Instanzen und wählen Sie skills.skillLevel.skill. Modulpfade, die loResources enthalten, gehören zu Detailanforderungen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 2

**GET /learningObjects/{id}**

**Zweck:** Rufen Sie ein Lernobjekt ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | `admin:read` | 500 rph |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Optional | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `id` | Pfad | Zeichenfolge | Erforderlich | Erforderlich | Geben Sie die ID des Lernobjekts an, für das die Daten angefordert werden und das den erforderlichen Berechtigungen unterliegt. |

### Saubere Teilnehmer- und Administratoranrufe

Rufen Sie die LO-ID aus dem `GET /learningObjects`-Ergebnis der entsprechenden Rolle ab.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

Diese verkürzte Antwort zeigt Verknüpfungen, nicht vollständig erweiterte Instanzen oder Kenntnisse. Eine Teilnehmeranforderung hängt von der Sichtbarkeit der Teilnehmer ab. Der administrative Kontext ist nicht die persönliche Ansicht eines anderen Teilnehmers.

### Detailseite erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Verwenden Sie in Abschnitt 5 die exakte Transformation der Verknüpfungen. Die `enrollment`-Beziehung nur für Teilnehmer ist eine primäre Registrierung, nicht der vollständige Verlauf von Registrierungen für mehrere Instanzen. Der Admin-Aufruf lässt sie absichtlich weg.

Wählen Sie für Namen und Beschreibungen den gewünschten Eintrag in &quot;`attributes.localizedMetadata`&quot;. Ein gültiger Gebietsschema- oder Include-Pfad verursacht keine fehlenden Übersetzungen und verzichtet nicht auf Berechtigungen. Die konfigurierten `instances.badge` und `skills.skillLevel.badge` sind Abzeichendefinitionen, kein Beweis für eine Auszeichnung.

### Fehler und Vorbehalte

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| LO-Identifizierung der unscharfen, missgebildeten oder falschen Art | 400; BAD_REQUEST | &#x200B;1. Entwickler: die exakte öffentliche ID von GET /learningObjects einschließlich des Typpräfixes verwenden. 2. Entwickler: die ID als Pfadwert codieren und Groß-/Kleinschreibung beibehalten. 3. Administrator: Keine Benutzeroberflächeneinstellung behebt eine fehlerhafte Identifizierung. |
| Unbekanntes oder unsichtbares LO im Teilnehmerkontext | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Entwickler: suchen Sie das Element mithilfe des gewünschten Teilnehmer-Tokens und des regionalen Veranstalters erneut. 2. Administrator: Überprüfen Sie den Kataloginhalt, den aktivierten Status, die Freigabe und die Mitgliedschaft in der Teilnehmergruppe. 3. Autor: Bestätigung der Veröffentlichung/des Lebenszyklus und der beabsichtigten Instanzen. |
| Falscher Einschlussname oder übermäßige Tiefe | 400; MODEL_PATH_DOESNT_EXIST oder TOO_LONG_MODEL_PATH | &#x200B;1. Entwickler: Beginnen Sie mit include=instances, und erweitern Sie dann jeweils eine Beziehung. 2. Entwickler: Attribute-/Containernamen zu entfernen und jeden gepunkteten Pfad innerhalb von sieben Segmenten zu halten. 3. Administrator: die Inhaltskonfiguration nur überprüfen, wenn eine gültige Beziehung keine relevanten Daten enthält. |

Fügen Sie `userId` nicht hinzu, um diese Anforderung in die Ansicht eines anderen Teilnehmers umzuwandeln. Behandeln Sie jede zurückgegebene Start-/Download-URL als vertraulich und verwenden Sie sie nur im autorisierten Kontext.

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; Dies ist ein Lesevorgang mit einer Ressource.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Beide Rollen unterstützen den veröffentlichten LO-Graf. Teilnehmerregistrierung und andere rollenbegrenzte Felder bleiben rollenspezifisch. Clean-Aufruf, Instanzen, dann &quot;instances.loResources.resources&quot; werden oben angezeigt.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 3

**POST /learningObjects/query**

**Zweck:** Abfragen von Lernobjekten.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 70 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Optionaler flacher Filter-JSON. Separate Muster oben zeigen die unterstützte Form. Der Textkörper ist keine Registrierungs- oder LO-Ressource.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `page[cursor]` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Fortsetzung, die von der vorherigen Anforderung zurückgegeben wurde. bei der ersten Anforderung weglassen; Rolle, Filter, Sortierung zu behalten und unverändert einzubeziehen. |
| `page[limit]` | Abfrage | Ganzzahl | Optional. Standard `10` | Nicht veröffentlicht | Seitengröße: default 10; max. 10 mit einer nicht-leeren Include-Angabe und 100 ohne Include-Angabe. Verwenden Sie 10 in Beispielen. |
| `sort` | Abfrage | Zeichenfolge | Optional. Standard `"name"`; zulässig: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13`name`&#x200B;`date`&#x200B;`dateCreated`&#x200B;`dateEnrolled`&#x200B;`-name`&#x200B;`-date`&#x200B;`dueDate`&#x200B;`-dateCreated`&#x200B;`-dateEnrolled`&#x200B;`effectiveness`&#x200B;`rating`&#x200B;`-rating`&#x200B;`-recommendationScore` | Nicht veröffentlicht | Wählen Sie die Sortierung aus, die auf die Ergebnisse angewendet werden soll. Die Sortierung auf der Grundlage der Empfehlungsbewertung gilt nur für LOs mit PRL-Aktivierung. |
| `body` | Text | JSON-Objekt | Optional | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Textfelder

Diese POST liest Daten. kein LO erstellt wird. Der Textkörper ist ein **flaches JSON-Objekt** mit literalen gepunkteten Tasten. Geben Sie &quot;`include`&quot;, &quot;`page[cursor]`&quot;, &quot;`page[limit]`&quot; und &quot;`sort`&quot; in die URL ein. Verwenden Sie keinen JSON:API-Wrapper oder kein `pageLimit`-Textfeld, um die Anforderung zu steuern.

| Haupttext | JSON-Typ | Bedeutung und Eingabequelle |
| --- | --- | --- |
| `filter.loTypes` | Zeichenfolgen-Array | course, learningProgram, certification, jobAid; Standardkurs. |
| `filter.catalogIds` | Zeichenfolgen-Array | Katalog-IDs aus GET /Katalogen im Teilnehmerkontext. |
| `filter.learnerState` | Zeichenfolgen-Array | Registriert, gestartet, abgeschlossen, nicht registriert. |
| `filter.bookmarks` | Boolesche Wert | true wählt persönliche Lesezeichen aus; nicht mit anderen Filtern kombinieren. |
| `filter.cityName` | Zeichenfolgen-Array | Genaue Städtewerte von Teilnehmer-GET/Daten. |
| `filter.lo.locationId` | Zeichenfolgen-Array | Hierarchiewerte aus /data/filters?type=structuredLocations. |
| `filter.announcedGroups` | Zeichenfolgen-Array | Verfügbare Gruppen-IDs für Teilnehmerankündigungen. |
| `filter.skillName` | Zeichenfolgen-Array | Konfigurierte Kenntnisnamen, keine Kenntnisse-IDs. |
| `filter.skill.level` | Zeichenfolgen-Array | Konfigurierte Ebenenwerte, z. B. 2, nicht zusammengesetzte IDs auf Kenntnisebene. |
| `filter.tagName` | Zeichenfolgen-Array | Exakt konfigurierte Tag-Namen. |
| `language` | Zeichenfolgen-Array | Suchen nach Sprachen wie en und fr; werden keine Inhalte Kamera bewogen. |
| `ids` | Zeichenfolgen-Array | höchstens 10 öffentliche LO-IDs; direktes Nachschlagen statt einer Suchüberschneidung. |
| `filter.duration.range` | Zeichenfolgen-Array | Numerische Bereiche wie 0-200 und 300-1200. |
| `filter.priceRange` | Zeichenfolgen-Array | Numerische Preisbereiche. Behalten Sie diese exakte Schreibweise bei. |
| `filter.price` | Zeichenfolge | kostenlos oder kostenpflichtig. |
| `filter.loFormat` | Zeichenfolgen-Array | Aktivität, Gemischt, Klassenzimmer, Selbststudium, virtuelles Klassenzimmer. |
| `filter.jobAidType` | Zeichenfolge | AI_COACH für Anfragen zu Arbeitshilfen. |
| `filter.ignoreHigherOrderLOEnrollment` | Boolesche Wert | Steuert die Aufnahme der einzelnen Kurse in die Teilnehmersuche; keine Zugriffsberechtigung. |
| `filter.ignoreEnhancedLP` | Boolesche Wert | Default true; false, um verbesserte Lernprogramme einzuschließen. |
| `filter.excludeAdaptiveLps` | Boolesche Wert | Schließen Sie adaptive Lernprogramme von der Teilnehmersuche aus. |
| `filter.excludeIgnoredRecommendations` | Boolesche Wert | Schließen Sie vom Teilnehmer ignorierte empfohlene LOs aus. |
| `filter.creationDate.range` | Array von zwei Zeitstempelzeichenfolgen | Ein ISO-8601 Start-/Endbereich für die Erstellungszeit. |
| `sortLanguage` | Zeichenfolgen-Array | Maximal vier Werte für die Sprachenreihenfolge. |
| `filter.alternateCompleteLo.mode` | Zeichenfolge | Verbindung oder Schnittmenge. |
| `filter.alternateCompleteLo.exclude` | Zeichenfolge | abgeschlossen; erfordert den Modus. |
| `filter.authors` | Array von Objekten | authorId und authorType; Intern oder extern, nicht in einer Anforderung gemischt. |
| `filter.recommendationProducts` | Array von Objekten | Konfigurierter Produktname und -stufen. |
| `filter.recommendationRoles` | Array von Objekten | Name und Ebenen der konfigurierten Rolle. |
| `filter.advanced.catalogLabel` | Array von Arrays | Identifizierungen für Labelwerte; ODER in jeder Zeile und UND in allen Zeilen. |
| `filter.advanced.tagName` | Array von Arrays | Exakte Tag-Zeichenfolgen ODER in jeder Zeile und UND in allen Zeilen. |
| `filter.availability` | Zeichenfolgen-Array | seatAvailable und/oder waitlistAvailable; höchstens zwei Werten entspricht. |
| `filter.session.range` | Zeichenfolgen-Array | Zeitstempelbereiche im Formular startTime_endTime; Ende nach Start, nicht in der Vergangenheit beginnen, maximale Spanne 365 Tage. |

Es gelten die Einschränkungen für das Sortieren/Filtern der Teilnehmerliste. Erweiterte Tag-/Label-Expressions ermöglichen maximal 10 äußere UND-Zeilen und 20 ODER-Alternativen pro Zeile. Beispielsweise bedeuten zwei Zeilen, dass beide Bedingungen übereinstimmen müssen. -Werte in einer Zeile sind Alternativen. Verwenden Sie echte Tag-Zeichenfolgen oder Katalogbeschriftungs-Wert-IDs vom Zielkonto.

### Vorbereiten einer schreibgeschützten Abfrage

**Berechtigung:** `learner:read`. **Voraussetzungen:** ein registrierter Teilnehmer, entsprechender Katalogzugriff und veröffentlichter Inhalt. Für die erste unten stehende Stelle ist keine Beispielkonto-ID erforderlich. Alle zurückgegebenen Daten hängen immer noch vom Zugriff dieses Teilnehmers ab.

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

**Illustrative Antwort**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**Bestätigen:** Lesen Sie die zurückgegebenen LO-Typen und IDs, überprüfen Sie die Fortsetzung, und öffnen Sie einen ausgewählten Datensatz mit `GET /learningObjects/{id}`. Ein leeres Ergebnis ist ein gültiges Ergebnis für keinen übereinstimmenden barrierefreien Inhalt.

### Katalogfilter hinzufügen und enthält

Ersetzen Sie `123` durch eine Katalog-ID, die von Teilnehmer `GET /catalogs` zurückgegeben wird. Halten Sie den gleichen Lernkontext.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

`data[].relationships.instances` und `skills` mithilfe von Abschnitt 5 auflösen. Fügen Sie `ids` nicht zu einem Beispiel hinzu, das kombinierte Suchfilter veranschaulichen soll, da IDs einen anderen Suchpfad auswählen. Befolgen Sie für Modul-/Inhaltsdetails eine zurückgegebene LO-ID mit `GET /learningObjects/{id}`.

### Anmerkungen eingeben

- URL-Steuerelemente haben Vorrang vor Body-Steuerelementen. die URL auch dann konsistent verwenden, wenn Sie eine Abfrage zur POST fortsetzen.
- Autorenfilter akzeptieren Objekte, keine Zeichenfolgenliste. Erhalten Sie Autoren-IDs/Typen aus den Autoren-Metadaten des Teilnehmer-LO. Vermischen Sie keine internen und externen Autorentypen in einem Filter.
- Die Werte für Ort, Standort und Beschriftung werden aus Abschnitt 6 konfiguriert. `filter.cityName=["true"]` ist kein aussagekräftiges Stadtbeispiel.
- Verfügbarkeit beschreibt die verfügbaren Ergebnisse; es reserviert keinen Platz. Sitzungsfilter überschreiben keine Sichtbarkeits- oder Registrierungsrichtlinien.
- Dies ist kein Endpunkt für die Freitextsuche. Erfinden Sie kein `q`- oder geschachteltes Abfrageobjekt.

### Fehler und Vorbehalte

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falscher Textkörperwrapper oder Feldtyp | 400 oder ein nicht angewendeter Filter; sind nicht von der Ablehnung abhängig | &#x200B;1. Entwickler: Senden Sie ein flaches Objekt mit wortgepunkteten Schlüsseln und echten JSON-Arrays/booleans. 2. Entwickler: Stellen Sie Paging-/Include-/Sortiersteuerelemente in die URL und bestätigen Sie die zurückgegebenen LO-Typen und den Katalogkontext. 3. Administrator: Keine UI-Änderung repariert einen falsch geformten Körper. |
| Gemischte Autorentypen | 400; INCORRECT_FILTER | &#x200B;1. Entwickler: Nur interne oder externe Autorenobjekte in einer Abfrage senden. 2. Entwickler: Identifizierungen und Typen verwenden, die für die LO-Autor-Metadaten zurückgegeben werden. 3. Autor/Administrator: den gewünschten verfassten Inhalt bestätigen, wenn kein gültiger Autorenfilter übereinstimmt. |
| Ungültiger erweiterter Beschriftungs-/Tag-Ausdruck | 400; Eingabe-/Filterdiagnose | &#x200B;1. Entwickler: maximal 10 AND-Zeilen und 20 OR-Werte pro Zeile beibehalten und gültige Zeichenfolgen/IDs verwenden. 2. Administrator: Überprüfen Sie die konfigurierten Katalogbeschriftungen und deren Verwendung. 3. Autor: die Tags/Beschriftungen bestätigen, die auf den veröffentlichten Inhalt angewendet wurden. |
| Ungültige Stadt, Verfügbarkeit oder Bereich | 400; BAD_REQUEST oder INCORRECT_FIELD_VALUE | &#x200B;1. Entwickler: Ermitteln der konfigurierten Werte für Ort und Ort; nur die zulässigen Verfügbarkeitswerte und gültigen Bereichsgrenzen verwenden. 2. Administrator: die Konfiguration der relevanten Instanz/Sitzung und des relevanten Speicherorts zu bestätigen. 3. Entwickler: eine neue Abfrage nach der Korrektur des Filters starten. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Cursor. Lassen Sie sie zuerst aus. Wiederholen Sie die POST mit demselben Hauptteil und anderen Steuerelementen, wenn Sie fortfahren. Die nächste URL ist kein Ersatz für den Haupttext der POST.
- **Sortieren:** Teilnehmer-LO-Sortierwerte von Endpunkt 1; Pass-Sortierung in der URL. Legen Sie für Sortierungen zum Fälligkeits-/Registrierungsdatum die erforderliche Teilmenge des Teilnehmerstatus im Textkörper fest.
- **Einschließen:** Nur Teilnehmer. Beginnen Sie ohne include, fügen Sie Instanzen hinzu und wählen Sie skills.skillLevel.skill. Verwenden Sie keine loResources-Pfade für diese Abfrage.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 4

**GET /learningObjects/isMemberOfVisibleCatalogs**

**Zweck:** Prüfen Sie die Mitgliedschaft im sichtbaren Katalog.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `ids` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Erforderlich | Nicht veröffentlicht | Erforderliche, durch Kommas getrennte, nicht leere Kurs-IDs; höchstens 10 übermittelte Werte, einschließlich Duplikate. |

### Anforderung

Kurs-IDs von `GET /learningObjects?filter.loTypes=course` abrufen. Senden Sie eine durch Kommas getrennte Liste, nicht ein JSON-Array in der URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Antwort

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Jede eindeutige angeforderte wohlgeformte Kurs-ID ist ein Schlüssel. `true` gibt die Mitgliedschaft in einem Katalog an, der für den Teilnehmer sichtbar ist, einschließlich der standardmäßigen Kontokatalogroute. `false` umfasst eine Nicht-Mitgliedschaft, einen fehlenden Kurs oder einen Kurs außerhalb des Kontos. Es ist kein Beweis dafür, dass ein Kurs nicht global existiert. Duplikate werden in der Ausgabe ausgeblendet, aber die Obergrenze für die übermittelte ID zählt weiterhin die übermittelten Werte.

Dies ist keine vollständige Prüfung der LO-Berechtigung oder der Berechtigung für die Registrierung. Ein positives Ergebnis bedeutet nicht, dass eine Veröffentlichung, verfügbare Lizenzen, eine offene Frist, Voraussetzungen, eine Selbsteinschreibung oder ein bezahlter Anspruch festgelegt werden.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Fehlende/leere IDs oder falsche Abfragesyntax | 400; Fehlender Parameter oder BAD_REQUEST | &#x200B;1. Entwickler: stellen nicht leere IDs als durch Kommas getrennte öffentliche IDs ohne Klammern, Anführungszeichen oder doppelte Kommas bereit. 2. Entwickler: von der Teilnehmerkursliste zurückgegebene IDs verwenden. 3. Administrator: keine Fehlerbehebung für fehlende oder fehlerhafte Eingaben über die Benutzeroberfläche. |
| Nicht-Kurs-LO Art | 400; BAD_REQUEST | &#x200B;1. Entwickler: Entfernen Sie Lernprogramm, Zertifizierung und Arbeitshilfe-IDs aus diesem reinen Kursaufruf. 2. Entwickler: verwenden stattdessen die unterstützten LO-Detail-Workflows. 3. Administrator: Überprüfen Sie die Katalogfreigabe nur auf eine gültige Kursidentität. |
| Mehr als 10 eingereichte IDs | 400; BAD_REQUEST | &#x200B;1. Entwickler: Teilt Anforderungen in Stapeln mit maximal 10 übermittelten Werten auf, einschließlich Duplikaten. 2. Entwickler: jede fehlgeschlagene Anforderung als Fehler zu speichern; keine erfolgreiche falsche Karte erstellen. 3. Integrations-Admin: kein zusätzlicher Zuschuss erhöht diese Obergrenze für die Chargenausgabe. |

Für ein gültiges falsches Ergebnis, das Sie untersuchen müssen, überprüft **Admin** Kataloge > Inhalt, aktivierter Status, Freigabe und die Gruppe des Testteilnehmers. **Autor** überprüft die Veröffentlichung und Instanzen separat. Die Mitgliedschaft allein beantwortet diese Fragen nicht.

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; Chargenverschluss 10.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht für jede Rolle; Die Antwort ist eine direkte boolesche Karte. Die Administratorrolle wird nicht unterstützt.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 5

**GET /learningObjects/{id}/relatedLOs**

**Zweck:** Rufen Sie verwandte Lerninhalte ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `limit` | Abfrage | Ganzzahl | Optional. Standard `5` | Nicht veröffentlicht | Dies ist die Obergrenze für die Anzahl der RelatedLOs, die zurückgegeben werden. |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Geben Sie die ID des Lernobjekts an, für das die Daten angefordert werden und das den erforderlichen Berechtigungen unterliegt. |
| `type` | Abfrage | Zeichenfolge | Optional. Standard `"recommendations"`; zulässig: 1, 2, 3`recommendations`&#x200B;`learningPrograms`&#x200B;`sourceAlternateLOs` | Nicht veröffentlicht | Der Typ der zugehörigen LOs, die abgerufen werden sollen. Empfehlung gibt empfohlene LOs zurück, während Lernprogramme zugehörige Lernprogramme zurückgeben. |

### Zugehörige Lerninhalte abrufen

Verwenden Sie eine LO-ID aus der LO-Liste/dem Detail des Teilnehmers. Für `sourceAlternateLOs` muss das Ziel ein Kurs oder ein Lernprogramm sein.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### Beziehungsmodi

| type | Bedeutung | Wichtiger Unterschied |
| --- | --- | --- |
| Empfehlungen | Empfohlenes verwandtes Lernen Versäumnis | Empfehlungsdaten und Teilnehmersichtbarkeit bestimmen die Kandidaten |
| Lernprogramme | Verwandte Lernprogramme | Kein Synonym für das Empfehlungs-Ranking |
| sourceAlternateLOs | Sichtbare Alternativen, die das Ziel-LO vervollständigen können | Nur Ziele für Kurse/Lernprogramme Konfiguration, nicht den abgeschlossenen Verlauf des Teilnehmers |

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

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Fügen Sie bei Bedarf `instances.badge` für konfigurierte Abzeichendefinitionen hinzu. Befolgen Sie die zurückgegebenen LOs und Instanz-IDs. Ein zugehöriges Element wird nicht zu einer Registrierung. `meta.count` kann die nach dem Anwenden des Limits zurückgegebene Anzahl überschreiten, und null sichtbare Kandidaten können eine leere erfolgreiche Liste zurückgeben.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Ungültige Quell-ID oder nicht unterstützter Typwert | 400; BAD_REQUEST oder FIELD_TYPE_INCORRECT | &#x200B;1. Entwickler: das Quell-LO erneut ermitteln und einen der veröffentlichten Typwerte auswählen. 2. Administrator: den Zugriff auf den Teilnehmerkatalog/die Zielgruppe zu bestätigen. 3. Autor: die Veröffentlichung und die beabsichtigte Konfiguration von übergeordnetem/untergeordnetem oder alternativem Lernen bestätigen. |
| Zertifizierung oder Arbeitshilfeziel für Quellenalternate | 400; BAD_REQUEST | &#x200B;1. Entwickler: Verwenden Sie ein Kurs- oder Lernprogrammziel für sourceAlternateLOs. 2. Autor/Administrator: bestätigen, dass für dieses Ziel eine alternative Vervollständigungsbeziehung konfiguriert wurde. 3. Entwickler: nicht von einer leeren oder nicht zugehörigen Empfehlungsliste auf eine alternative Vervollständigung schließen. |
| Keine Ergebnisse | 200; leere Datenliste | &#x200B;1. Entwickler: bestätigen Sie den Teilnehmer und den angeforderten Modus und unterscheiden Sie eine leere Liste von einem Fehler. 2. Administrator: Bestätigung der relevanten Empfehlungen und Katalogfreigabe. 3. Autor: veröffentlichte verwandte oder alternative Inhalte bestätigen; den Zugang zum Ausfüllen einer optionalen Liste nicht erweitern. |

Verwenden Sie ein positives `limit`. Recommendations und die zugehörigen Programmmodi legen die Ergebnisse auf 10 fest. Quellenvarianten berücksichtigen höchstens 50 sichtbare Kandidaten; keiner der beiden Modi stellt einen Cursor-Export bereit.

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Top-N-Grenzwert, Standard 5. Es wird keine Cursorfortsetzung/Versatzfortsetzung veröffentlicht. meta.count ist kein Beweis für eine Seitenfolge.
- **Sortieren:** Kein Sortierparameter; die modusspezifische zurückgegebene Reihenfolge verwenden.
- **Einschließen:** Nur Teilnehmer. Beginnen Sie mit Instanzen und wählen Sie dann instances.badge; LO-Details für weiter gehende Content-Anforderungen nutzen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 6

**GET /learningObjects/{loId}/applicableCertification**

**Zweck:** Lösen Sie eine entsprechende Zertifizierung auf.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 70 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `loId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |

### Stamm-ID auswählen

1. Rufen Sie die Zertifizierung mit dem Teilnehmer-LO-Detailendpunkt ab.
2. Lesen Sie `data.attributes.rootCertificationId`. Verwenden Sie diese zurückgegebene öffentliche Zertifizierungs-ID unverändert.
3. Rufen Sie den Auflösungsendpunkt mit demselben Teilnehmerkontext auf. Ersetzen Sie keine Instanz-/Registrierungs-ID, und setzen Sie nicht voraus, dass die neueste Version der Stamm ist.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

Das Beispiel zeigt den Eingabestamm und eine andere aufgelöste Version. Die nicht wiederkehrende Registrierung des Teilnehmers in der Kette wird zuerst in der Reihenfolge der wiederkehrenden Version berücksichtigt. Andernfalls wird die neueste nicht wiederkehrende, nicht gelöschte Zertifizierungsversion ausgewählt. Das ausgewählte LO muss die Sichtbarkeit der Teilnehmer weiterhin bestehen. Dies ist keine bedingungslose Zusage, die neueste veröffentlichte oder eine ältere sichtbare Version zurückzugeben.

### Erweitern Sie die gelöste Zertifizierung

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Die primäre `data.id`-Antwort der Antwort ist die aufgelöste Zertifizierungs-ID. Verwenden Sie die `instances`-Verknüpfung für einen nachfolgenden Instanzvorgang und `subLOs`, um konstituierende Kurse zu identifizieren. Verwenden Sie nicht weiterhin die Stamm-ID, als ob sie die Instanz der zurückgegebenen Version identifiziert hätte.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Fehlerhafte ID, falsche Art oder Zertifizierung ohne Wurzel | 400; BAD_REQUEST oder Eingabediagnose | &#x200B;1. Entwickler: Rufen Sie die rootCertificationId aus den Teilnehmerzertifizierungsdetails ab und behalten Sie das Zertifizierungspräfix bei. 2. Entwickler: keine Kurs-, Instanz- oder Registrierungs-ID übergeben. 3. Administrator: bestätigen Sie die beabsichtigte Zertifizierungskette, wenn der zurückgegebene Stammordner/die zurückgegebene Version nicht der erwartete ist. |
| Keine zutreffende oder sichtbare Zertifizierung | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Entwickler: überprüfen Sie den angemeldeten Teilnehmer und das Konto und stellen Sie die Zertifizierung mit diesem Teilnehmer erneut fest. 2. Administrator: die Katalogfreigabe und die Zertifizierungs-/Versionskonfiguration bestätigen. 3. Autor/Administrator: Lebenszyklus und verfügbare Inhalte zu bestätigen; keine Administratoridentität als Teilnehmermodifikation verwenden. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; ein zutreffendes LO gelöst wurde.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nur Teilnehmer. Beginne mit Instanzen. subLOs.instances kann konstituierendes Lernen identifizieren. Lesen Sie &quot;data.id&quot; als aufgelöste Version, nicht als Stammeingabe.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 7

**GET /learningObjects/{loId}/instances/{loInstanceId}**

**Zweck:** Rufen Sie eine Instanz ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | `admin:read` | Keine veröffentlichte Rate pro Vorgang |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Optional | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `loId` | Pfad | Zeichenfolge | Erforderlich | Erforderlich | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Pfad | Zeichenfolge | Erforderlich | Erforderlich | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |

### Instanz des LO auswählen

`loId` und `loInstanceId` bis `GET /learningObjects/{id}?include=instances` abrufen. Verwenden Sie statt einer Registrierungs-ID oder einer geschätzten Zeitplannummer die vollständige zurückgegebene Instanz-ID.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

Diese gekürzte Instanzantwort verknüpft sich mit ihren Modulen, erweitert sie jedoch nicht. Inspect hat Daten/Fristen, die Sitzkonfiguration und die verfügbaren Beziehungen verfasst, bevor die Option zur Anmeldung angeboten wurde. Eine Instanzdefinition ist keine Teilnehmerregistrierung oder eine Reservierung für eine Live-Lizenz.

### Module erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lösen Sie `data.relationships.loResources.data[]` auf `learningObjectResource` auf, dann die `resources`-Beziehung jedes Moduls zu `resource`. Verwenden Sie zum Abrufen eines konfigurierten Abzeichens &quot;`include=badge`&quot;. Verwenden Sie für die Registrierung des Teilnehmers, sofern verfügbar, die `enrollment`-Beziehung des Teilnehmermodells. es handelt sich nicht um eine Administratorbeziehung. Das Instanzmodell beschreibt die Registrierungsverknüpfung für Kurse. nicht davon ausgehen, dass jede LO-Art die gleiche Verknüpfung hat.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Fehlgeformtes oder nicht übereinstimmendes LO/Instanzpaar | 400; BAD_REQUEST | &#x200B;1. Entwickler: beide IDs aus derselben LO-Detailantwort übernehmen und sie unverändert codieren. 2. Entwickler: ersetzen Sie keine Benutzerregistrierungs-ID durch loInstanceId. 3. Administrator: die ausgewählte Instanz unter dem gewünschten LO bestätigen, wenn eine alte ID beibehalten wurde. |
| Teilnehmer kann das LO nicht sehen | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Entwickler: Testen der Erkennung mithilfe des vorgesehenen Teilnehmers und Kontos. 2. Administrator: Kataloginhalt/Freigabe und Gruppenmitgliedschaft bestätigen. 3. Autor: den Status &quot;Veröffentlicht/Lebenszyklus&quot; und die beabsichtigten Instanzen bestätigen. |
| Leere oder teilweise Detaildaten | Bei einer erfolgreichen Antwort fehlt möglicherweise eine verwendbare Instanzressource. | &#x200B;1. Entwickler: Überprüfen Sie Daten und Diagnosen, und suchen Sie die aktuellen Instanzen erneut. 2. Administrator: Überprüfen Sie, ob die Instanz eingestellt, ersetzt oder entfernt wurde, und wählen Sie die gewünschte verfügbare Instanz aus. 3. Entwickler: behandeln HTTP 200 nicht allein als Beweis dafür, dass eine Instanz registriert oder gestartet werden kann. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; Einzelinstanz.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Beide Rollen unterstützen anwendbare Instanzbeziehungen. Clean call, loResources, dann loResources.resources werden angezeigt. Die Teilnehmerregistrierung ist weiterhin nur für Teilnehmer möglich.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 8

**GET /learningObjects/{loId}/instances/{loInstanceId}/conflictSessions**

**Zweck:** Rufen Sie in Konflikt stehende Sitzungen ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `page[offset]` | Abfrage | Ganzzahl | Optional. Standard `0` | Nicht veröffentlicht | nichtnegative Startposition; Standardwert 0. Dieser Vorgang verwendet das Offset-Paging, keinen Cursor. |
| `page[limit]` | Abfrage | Ganzzahl | Optional. Standard `10` | Nicht veröffentlicht | Seitengröße: Verwenden Sie 1 bis 10, auch wenn &quot;Einschließen&quot; nicht vorhanden ist. |
| `loId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |

### Überlappende Sitzungen suchen

LO und ausgewählte Instanz-IDs aus LO-Details verwenden Dies ist eine Überprüfung des Teilnehmerkontexts; es reserviert keinen Platz und registriert den Teilnehmer nicht.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Lesen Sie die Beziehungen des Konflikts, anstatt den Kurstitel oder die Sitzungszeit als Stammattribute zu erwarten. `course` identifiziert den in Konflikt stehenden Kurs. `rootLearningObject` kann das darin enthaltene Lernprogramm oder ein anderes Root-LO identifizieren. Behalten Sie die spezifische Instanz- und Modulverknüpfung bei, wenn der Konflikt angezeigt wird.

### Konfliktdetails erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Beheben Sie die Inhalte/Übermittlungsressourcen des Moduls für relevante Sitzungsinformationen. Eine leere erfolgreiche Liste bedeutet, dass für diesen Anforderungskontext keine Konflikte zurückgegeben werden. es sich nicht um einen Nachweis der verfügbaren Lizenzen, eines bezahlten Anspruchs oder der Berechtigung zur Registrierung handelt. Konfliktdaten können sich ändern, wenn sich Pläne und Anmeldungen ändern.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Ungültiges LO/Instanzpaar oder Ziel für Arbeitshilfe | 400; BAD_REQUEST | &#x200B;1. Entwickler: eine Instanz desselben LO verwenden und kein Arbeitshilfeziel senden. 2. Administrator: Überprüfen Sie die gewünschte Kurs-/Programminstanz und deren Sitzungszuordnung. 3. Entwickler: den Lesevorgang mit den korrigierten zurückgegebenen IDs wiederholen. |
| Negativer Versatz, ungültiges Limit oder Include | 400; BAD_REQUEST, PAGE_LIMIT_OVER_MAX oder Modellpfaddiagnose | &#x200B;1. Entwickler: Versatz bei 0 beginnen, Seitenlimit von 1 bis 10 beibehalten und veröffentlichte Beziehungen verwenden. 2. Entwickler: die gleiche Rolle/Instanz und das normale Paging für nachfolgende Anforderungen verwenden. 3. Administrator: Keine Änderung der Benutzeroberfläche behebt negative Seitenumbrüche oder einen ungültigen Beziehungsnamen. |
| Fehler beim Abrufen von Konflikten | Eingabe-/Dienstdiagnose; keine leere Konfliktliste | &#x200B;1. Entwickler: den Status und die Einzelheiten der bereinigten Antwort beizubehalten; den Fehler nicht durch Konflikte ersetzen. 2. Administrator: Überprüfen Sie die relevanten Instanzsitzungen, wenn der Fehler spezifisch für eine konfigurierte Instanz ist. 3. Entwickler: bereinigte IDs und die Antwort auf den Support bereitstellen, wenn ein gültiges Lesen weiterhin fehlschlägt. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Offset, Standard 0; Standardseitengröße/maximal 10. Befolgen Sie den nachfolgenden Text, falls angegeben, andernfalls fahren Sie mit der angeforderten Seitengröße fort und halten Sie an einer leeren Terminalseite an.
- **Sortierung:** Es wird keine konfigurierbare Sortierung veröffentlicht. sind nicht von einer benutzerdefinierten Bestellung abhängig.
- **Einschließen:** Nur Teilnehmer. Beginnen Sie mit learningObjectResource und anschließend learningObjectResource.resources. course und courseInstance können den entsprechenden Kontext bereitstellen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 9

**GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback**

**Zweck:** Rufen Sie das L1-Feedbackformular ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `loId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |

### Abrufen des Formulars vor dem Senden von Antworten

Verwenden Sie den Kurs oder das Lernprogramm und die ausgewählten Instanz-IDs aus den LO-Details. Für die Instanz muss Feedback aktiviert sein. Ein verfügbares Formular selbst ist nicht berechtigt, vor Abschluss der erforderlichen Schulung das Formular zu senden.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

`data.attributes.questions[]` direkt lesen. Dies sind eingebettete Frageobjekte, keine Beziehung mit dem Namen `questions`. &quot;Beibehalten&quot; hat `questionId` und `questionType` zurückgegeben. Respektieren Sie `mandatory`, `rangeStart`, `rangeEnd` und `textMaxLength`, wenn diese Felder zurückgegeben werden. Das Beispiel ist ein Formular mit einer Skalierungsfrage. diese Frage nicht für eine Instanz mit einem anderen Formular wiederverwenden.

`showAutomatically` beschreibt die Feedbackpräsentationseinstellung. Die ID des Formulars ist kein Ersatz für die von `POST /enrollments/{id}/l1Feedback` verwendete Registrierungs-ID des Teilnehmers. Beziehen Sie diese Registrierungs-ID von der Teilnehmerregistrierungsliste/den Details.

### Feedback in der Benutzeroberfläche konfigurieren

1. **Administrator:** überprüfen das Formular, das dem spezifischen Kurs/der Lernprogramminstanz zugewiesen ist.
2. Überprüfen Sie in Konten, die wiederverwendbare Formulare verwenden, **Feedbackformulare** und die **Teilnehmerfeedback**-Einstellungen des Kurses. Vorhandene Instanzen können ihre zugewiesene Form beibehalten.
3. Überprüfen Sie in der vorhandenen Feedback-Benutzeroberfläche **Einstellungen > Feedback** und die L1-Feedback-Einstellung der Instanz.
4. Überprüfen Sie bei einem Kurs innerhalb eines Lernprogramms die Konfiguration des Programm-Feedbacks pro Kurs und die Einstellung des Feedbacks zu den Kursinstanzen. ein Umschalter nicht den anderen ersetzt.
5. **Entwickler:** ruft das Formular nach Konfigurationsänderungen erneut ab, bevor Antworten erstellt werden.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Feedback ist deaktiviert oder es ist kein brauchbares Formular verfügbar | 400; OBJECT_DOESNT_EXIST; Feedback ist für das angeforderte learningObject nicht aktiviert | &#x200B;1. Entwickler: die Kurs-/Programm- und Instanz-IDs exakt bestätigen. 2. Administrator: Feedback zu dieser Instanz aktivieren/überprüfen und das zugewiesene Formular in der entsprechenden Feedback-Benutzeroberfläche überprüfen. 3. Entwickler: diese GET vor der Einreichung zu wiederholen; keine fehlenden Fragen erfinden. |
| Nicht unterstützte LO-Art oder ungültiges Paar | 400; INCORRECT_FIELD_VALUE oder BAD_REQUEST | &#x200B;1. Entwickler: einen Kurs oder ein learningProgram und eine zugehörige Instanz verwenden. 2. Administrator: die beabsichtigte Schulung und die Instanzenauswahl überprüfen. 3. Entwickler: schließen die API-Unterstützung für die Zertifizierung nicht von einer Feedback-Funktion ab, die an anderer Stelle in der Benutzeroberfläche angeboten wird. |
| Teilnehmer kann das LO nicht abrufen | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Entwickler: den gewünschten Teilnehmer und die richtige Region/das richtige Konto verwenden. 2. Administrator: Überprüfen Sie die Katalogfreigabe/Zielgruppe. 3. Autor: die Veröffentlichung und die beabsichtigten Instanzen zu bestätigen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; ein Formular.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht für eine der beiden Rollen. Lesen Sie Fragen als Attribute und verwenden Sie den separaten Endpunkt für die Übermittlung von Feedback, um Antworten zu erhalten.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 10

**POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**Zweck:** Adaptiven Abschluss aktualisieren.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 10 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `loId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |

### Nur für berechtigte adaptive Lerninhalte verwenden

Mit dieser Aktion wird der Abschluss des angemeldeten Teilnehmers an einem **adaptiven Kurs oder adaptiven Lernprogramm zurückgesetzt**. Das Ergebnis der Fertigstellung und des Bestehens für diese Instanz wird gelöscht. Für einen Kurs werden auch die inaktiven Modulregistrierungen des Teilnehmers auf einen aktiven oder wartenden Status zurückgesetzt, es wird eine Fortschrittsbenachrichtigung gesendet und der Rollback für jeden alternativen Abschluss ausgelöst, der davon abhängt. Es handelt sich nicht um einen Lesevorgang, einen generischen Befehl zum Vervollständigen der Markierung, ein Zurücksetzen des Moduls oder eine Cacheaktualisierung.

**Berechtigung:** `learner:write`. **Haupttext:** keiner. **Unterstützte LO-Typen:** `course` und `learningProgram` mit der Voraussetzung für adaptiven Inhalt.

### Voraussetzungen

1. **Administrator/Autor:** bestätigt, dass das Ziel für den Testteilnehmer als adaptives Lernen konfiguriert ist; ändern Sie die Konfiguration nicht, nur um diesen Anruf verfügbar zu machen.
2. **Entwickler:** rufen die LO/Instanz-IDs von den LO-Details der Teilnehmer ab und bestätigen die aktuelle Teilnehmerregistrierung über `GET /enrollments` oder deren Details.
3. Der Teilnehmer muss in der entsprechenden Instanz registriert und abgeschlossen werden. Für einen Kurs müssen entsprechende obligatorische Module für diesen Teilnehmer vorhanden sein.
4. Die Berechtigung zur Aktualisierung des Abschlusses wird vor der Änderung überprüft. Ein abgeschlossener Datensatz berechtigt nicht automatisch jede Aktualisierungsanforderung.
5. Verwenden Sie ein Testkonto und eine absichtliche Teilnehmerbestätigung, da sich der Lernfortschritt durch die Aktion ändert.

### Anfrage und Antwort

Ersetzen Sie beide IDs durch den beabsichtigten adaptiven Kurs und seine Instanz. Lassen Sie den Körper leer.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Verwenden Sie für ein Lernprogramm ein eigenes LO und eine eigene Instanz-ID:

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Ergebnis bestätigen

1. Lesen Sie die gleiche Teilnehmerregistrierung erneut mit der Registrierungs-ID, die Sie vor der Änderung erhalten haben, es sei denn, die Antwort/Erkennung identifiziert eine andere aktuelle Registrierung.
2. Inspect `state`, `dateCompleted`, `progressPercent` und entsprechende Modulstufen, nicht nur HTTP-Status.
3. Lesen Sie die Details zum LO/der Instanz erneut, um den entsprechenden Inhalt des Teilnehmers zu ermitteln. Aktualisieren Sie alle Anwendungsansichten, in denen der Lernfortschritt abgeschlossen ist.
4. Versprechen Sie nicht, dass Abzeichen oder jeder nachgelagerte Bericht unverändert bleiben. Die Aktion sendet eine Fortschrittsbenachrichtigung und setzt alle alternativen Abschlüsse, die von diesem Abschluss abhängen, zurück. Überprüfen Sie den beabsichtigten Teilnehmer-Workflow mit dem Administrator, bevor Sie ihn verwenden.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Nicht registriert | 400; errorId ERROR_NOT_ENROLLED bei Rückgabe | &#x200B;1. Entwickler: Abrufen der aktuellen Teilnehmerregistrierung und Überprüfen von LO- und Instanz-IDs 2. Administrator: Überprüfen Sie den Teilnehmer unter dem Zielkurs/Programm und der ausgewählten Instanz. 3. Entwickler: den tatsächlichen Registrierungskontext zu verwenden; Fügen Sie dieser eigenständigen Aktion keine weitere Benutzer-ID hinzu. |
| Nicht abgeschlossen | 400; errorId ERROR_NOT_COMPLETED bei Rückgabe | &#x200B;1. Entwickler: Lesen Sie den Registrierungsstatus/dateCompleted, bevor Sie refresh aufrufen. 2. Administrator: Überprüfen Sie den Teilnehmerabschlussdatensatz und die ausgewählte Instanz. 3. Entwickler: nicht &quot;refreshCompletion&quot; verwenden, um das unvollständige Lernen als abgeschlossen zu markieren. |
| Keine Berechtigung für eine Abschlusserneuerung | 400; errorId ERROR_NOT_ELIGIBLE_FOR_ROLLBACK bei Rückgabe | &#x200B;1. Entwickler: Beenden Sie automatische Wiederholungsversuche und lesen Sie die Teilnehmerregistrierung/-inhalte erneut. 2. Administrator: die adaptive Konfiguration und die anwendbaren Vervollständigungsanforderungen überprüfen. 3. Entwickler: die Aktualisierung nur über den beabsichtigten geeigneten Arbeitsablauf anfordern; Lernregeln werden dadurch nicht überschrieben. |
| Nicht adaptives oder ungültiges Ziel | 400; Ein nicht adaptiver Kurs oder ein nicht adaptives Lernprogramm gibt den Titel `An internal error occurred` zurück. | &#x200B;1. Entwickler: die Art der öffentlichen ID bestätigen und bestätigen, dass die Instanz zu ihr gehört. 2. Administrator: Überprüfen Sie, ob der beabsichtigte Inhalt adaptiv ist. 3. Entwickler: Sie ersetzen nicht einen normalen Kurs, eine Zertifizierung oder eine Arbeitshilfe. |

Der Status beträgt 400 für diese öffentlichen Fehlerkategorien, aber in `errorId` kann anstelle von `code` ein Upstream-Name angezeigt werden. Eine zurückgewiesene Anforderung kann auch den Titel &quot;`An internal error occurred`&quot; enthalten. Entsprechende Angaben zum HTTP-Status &quot;`title`&quot; und &quot;`source.info`&quot;, nicht zum Namen in Großbuchstaben. Verwenden Sie die vollständige Antwort, wie in Abschnitt 39 erläutert.

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Die erfolgreiche Antwort ist leer. anschließend Registrierungs-/Detail-GETs verwenden.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 11

**GET /learningObjects/{loId}/instances/{loInstanceId}/summary**

**Zweck:** Abrufen einer Instanzzusammenfassung.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 80 U/min |
| Administration | `admin:read` | Keine veröffentlichte Rate pro Vorgang |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `loId` | Pfad | Zeichenfolge | Erforderlich | Erforderlich | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Pfad | Zeichenfolge | Erforderlich | Erforderlich | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |
| `excludeCompletionCount` | Abfrage | boolesch | Optional | Nicht veröffentlicht | Ob die Abschlussanzahl als Teil der LOInstanz-Zusammenfassung ausgeschlossen werden soll, wobei das Ausschließen der Anzahl die Leistung verbessern kann |

### Abrufen von Zählungen für eine Instanz

Verwenden Sie eine Instanz-ID, die von LO-Details zurückgegeben wird, keine Registrierungs-ID.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

Die Zusammenfassung meldet Informationen auf Instanzebene. Die Anwendbarkeit im Feld variiert je nach LO-Typ und verfügbarer Konfiguration. Eine Begrenzung/Anzahl der Lizenzen ist keine Reservierung oder Garantie dafür, dass eine spätere Registrierung erfolgreich ist. die ID der realen Instanz aus den LO-Details für andere Instanzvorgänge beibehalten; Eine Zusammenfassungsdatensatz-ID ist keine Registrierungs- oder Instanz-Identifizierung, die Sie selbst erstellen können.

### Option &quot;Anzahl der Teilnehmerabschlüsse&quot;

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount` ist ein Teilnehmerparameter. Die Anzahl der ausgelassenen Abschlüsse ist nicht identisch mit der Anzahl der Nullabschlüsse. Es wird nicht als Admin Query Control veröffentlicht.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falsche LO/Instanz-Identifizierungen | 400 oder unbrauchbares Detailergebnis | &#x200B;1. Entwickler: die Instanz unter dem vorgesehenen LO wiederfinden; Beide vollständigen IDs werden beibehalten. 2. Administrator: Überprüfen Sie die ausgewählte Instanz und den Lebenszyklus, wenn eine ältere Identifizierung nicht mehr aufgelöst wird. 3. Entwickler: Überprüfen Sie die Daten und die Diagnose, anstatt Null Zähler für einen Fehler zu ersetzen. |
| Teilnehmerzugriff oder nicht verfügbare Inhalte | Fehlende/Zugriffs-Diagnose oder keine brauchbare Zusammenfassung | &#x200B;1. Entwickler: Überprüfen des Teilnehmerkontexts und des regionalen Veranstalters. 2. Administrator: den Katalog/die Zielgruppe und die ausgewählte Instanz überprüfen. 3. Autor: gegebenenfalls Bestätigung des Lebenszyklus von Inhalten; eine nicht verfügbare Zusammenfassung nicht als Live-Kapazität behandeln. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; eine Zusammenfassung.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Zählungen sind Attribute und keine Beziehungen, die erweitert werden sollen. Verwenden Sie LO/Instanz-Details für verknüpfte Ressourcen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 12

**GET /preview/learningObjects**

**Zweck:** Rufen Sie Vorschaumetadaten in einem Stapel ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `ids` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Erforderlich | Nicht veröffentlicht | Erforderliche durch Kommas getrennte öffentliche LO-IDs; maximal 100 eingereichte IDs. Kein Paging oder Einschließen. |

### Lightweight-Metadaten für bekannte LOs abrufen

Öffentliche LO-IDs über Teilnehmer `GET /learningObjects` abrufen. Dieser Vorgang ist keine Vorschau des Inhalts-Players, keine Vorschau des Authoring oder kein uneingeschränkter Entwurfsexport.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

Das Vorschaumodell enthält einfache `imageUrl`-, `catalogLabels`- und `localizedMetadata`-Attribute. LO-Eingabe-ID für LO-Details, Instanzen oder Registrierungsvorgänge beibehalten ersetzen keine Vorschau-Ressourcen-ID.

Der Stapel akzeptiert höchstens **100 gesendete LO-IDs**. In der Beschreibung der generischen IDs der API-Referenz wird 10 angegeben. Dieser Vorschauvorgang hat eine eigene 100-ID-Grenze. Im Beispiel wird der Stapel klein gehalten. Unsichtbare oder nicht verfügbare Datensätze können in einem Stapelergebnis ausgelassen werden. Vergleichen Sie daher die zurückgegebenen Datensätze mit dem angeforderten Satz, anstatt die Arrayposition zu verwenden.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Fehlende IDs, fehlerhafte IDs oder übermäßiger Stapel | 400; required-parameter oder BAD_REQUEST diagnose | &#x200B;1. Entwickler: durch Kommas getrennte, gültige öffentliche LO-IDs, maximal 100 übermittelte Werte. 2. Entwickler: Entfernen Sie JSON-Klammern, Anführungszeichen, leere Token und Identifizierungen aus einer anderen Ressourcenfamilie. 3. Administrator: Keine Benutzeroberflächeneinstellung behebt einen fehlerhaft oder übergroß formatierten Stapel. |
| Weniger Vorschaudatensätze als angefordert | 200; gekürzte Datenliste | &#x200B;1. Entwickler: die ursprünglichen LO-IDs beibehalten und den Zugriff über die Teilnehmererkennung/-details überprüfen. 2. Administrator: Überprüfen Sie die Katalogfreigabe und die Teilnehmergruppe. 3. Autor: gegebenenfalls Prüfung der Publikation/des Lebenszyklus; gehen nicht davon aus, dass eine fehlende Vorschau das globale Löschen belegt. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; Nur IDs Stapel, maximal 100. Fügen Sie keine Cursor-/Offset-/Seitensteuerelemente hinzu.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Die Vorschau von Metadaten hat in diesem Arbeitsablauf keine Beziehungserweiterung.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 13

**GET /preview/learningObjects/{id}**

**Zweck:** Abrufen von Vorschaumetadaten.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | `admin:read` | Keine veröffentlichte Rate pro Vorgang |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Erforderlich | Geben Sie die ID des Lernobjekts an, für das die Daten angefordert werden und das den erforderlichen Berechtigungen unterliegt. |

### Anforderung

Verwenden Sie eine LO-ID aus der autorisierten LO-Erkennung. Der Pfad akzeptiert die LO-ID, keine Vorschau-Ressourcen-Identifizierung.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lesen Sie einfache Metadaten zur Präsentation. Verwenden Sie für Registrierungseinstellungen, Instanzen, Module, Kenntnisbeziehungen oder den Teilnehmerfortschritt das entsprechende LO sowie die entsprechenden Instanz- und Registrierungsvorgänge. Die Vorschauverfügbarkeit ist kein Beweis dafür, dass sich ein Teilnehmer für das Element registrieren oder das Element starten kann.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Fehlgeformte LO-ID | 400; BAD_REQUEST | &#x200B;1. Entwickler: eine öffentliche LO-ID verwenden, die von der entsprechenden autorisierten LO-Liste zurückgegeben wird. 2. Entwickler: keine Instanz-, Registrierungs- oder Vorschauressourcen-ID verwenden. 3. Administrator: Keine Änderung der Benutzeroberfläche repariert das Eingabeformat. |
| Unbekanntes oder unsichtbares Teilnehmerziel | 400; OBJECT_DOESNT_EXIST oder nicht verfügbare Antwortdaten | &#x200B;1. Entwickler: das LO mit dem gewünschten Teilnehmer-Token neu zu erkennen und die Antwortdaten zu überprüfen. 2. Administrator: Überprüfen Sie die Katalogzielgruppe/Freigabe. 3. Autor: Prüfen der Publikation/des Lebenszyklus; Der Metadatenendpunkt ist kein Workaround für die Entwurfsvorschau. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; einen Vorschau-Metadatendatensatz.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Verwenden Sie LO-Details, um unterstützte Beziehungen abzurufen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 14

**GET /recommendations**

**Zweck:** Abrufen von Teilnehmerempfehlungen.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 25 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `page[cursor]` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Fortsetzung, die von der vorherigen Anforderung zurückgegeben wurde. bei der ersten Anforderung weglassen; Rolle, Filter, Sortierung zu behalten und unverändert einzubeziehen. |
| `page[limit]` | Abfrage | Ganzzahl | Optional. Standard `10` | Nicht veröffentlicht | Seitengröße: default 10; max. 10 mit einer nicht-leeren Include-Angabe und 100 ohne Include-Angabe. Verwenden Sie 10 in Beispielen. |
| `filter.recType` | Abfrage | Zeichenfolge | Optional. Standard `"standard"`; zulässig: 1, 2, 3, 4, 5`standard`&#x200B;`announcement`&#x200B;`skill_interest`&#x200B;`peer_group`&#x200B;`multi_skill_interest` | Nicht veröffentlicht | Filter, der verschiedene Arten von Empfehlungen ermöglicht |
| `filter.loTypes` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional. Standard `"course"`; zulässig: 1, 2, 3, 4`course`&#x200B;`learningProgram`&#x200B;`certification`&#x200B;`jobAid` | Nicht veröffentlicht | Wählen Sie den Filter basierend auf dem Typ des Lernobjekts aus. |
| `strip` | Abfrage | Ganzzahl | Optional. Standard `1` | Nicht veröffentlicht | Geben Sie den Wert des Streifens zwischen 1 und 5 an, um eine Empfehlung des entsprechenden Streifens zu erhalten. |

### Abrufen von Teilnehmerempfehlungen

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

Lesen Sie `data[].attributes.reason` für den angegebenen Begründungstext und `relationships.learningObject.data` für die empfohlene LO-ID. Eine Empfehlungs-ID ist keine LO-ID oder Registrierung. Die zurückgegebene Liste ist der Teilnehmerkontext, kein administratives Inventar.

### Empfehlungsmodi

| filter.recType | Nutzung |
| --- | --- |
| Standard | Standardempfehlungen; Versäumnis |
| Ankündigung | Empfehlungen zu Ankündigungen |
| skill_interest | Auf Kompetenzinteressen basierende Empfehlungen |
| peer_group | Empfehlungen auf Basis von Peer-Gruppen |
| multi_skill_interest | Pro-Strip-Empfehlungen für Kompetenzinteressen; Streifen 1 bis 5 auswählen |

Der standardmäßige LO-Typ ist `course`. Verwenden Sie die zulässigen Typen in der Parametertabelle. `strip` ist standardmäßig auf 1 festgelegt; sie unverändert lassen, damit sie in einem Streifen fortgesetzt werden kann. Relevante Interessen, Ankündigungen, Empfehlungsdaten und die Sichtbarkeit der Teilnehmer bestimmen die verfügbaren Ergebnisse. Eine erfolgreiche leere Liste ist keine Anweisung, Inhalte von einem anderen Teilnehmer legen.

### Erweitern des empfohlenen LO

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ordnen Sie jede LO-Verknüpfung im Lieferumfang mit `(learningObject,id)` zu, und überprüfen Sie dann deren Instanzen. In der Empfehlung werden keine Selbsteinschreibung, kein verfügbarer Sitz, keine abgeschlossenen Voraussetzungen oder kein kostenpflichtiger Zugang festgelegt.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Unbekannte Empfehlung/LO-Art oder ungültiger Streifen | 400; FIELD_TYPE_INCORRECT oder BAD_REQUEST | &#x200B;1. Entwickler: nur den veröffentlichten Modus und die LO-Werte verwenden; für multi_skill_interest wählen Sie Streifen 1 bis 5. 2. Entwickler: die Anforderung neu zu starten, wenn der Modus oder das Entfernen geändert wird, anstatt einen alten Cursor erneut zu verwenden. 3. Administrator: Überprüfen Sie die relevanten Empfehlungs-/Interesseneinstellungen erst, wenn die Anforderungswerte korrekt sind. |
| Zu große Seite oder ungültige Erweiterung | 400; PAGE_LIMIT_OVER_MAX oder Modellpfaddiagnose | &#x200B;1. Entwickler: Reduzieren Sie die Seitengröße auf 10, wenn Sie &quot;Einschließen&quot; verwenden. 2. Entwickler: mit learningObject beginnen, dann learningObject.instances. 3. Autor/Administrator: Überprüfen Sie den konfigurierten veröffentlichten Inhalt, wenn kein gültiges verknüpftes LO verfügbar ist. |
| Leere Empfehlungsliste | 200; leere Datenliste | &#x200B;1. Entwickler: Bestätigen Sie den angemeldeten Teilnehmer, den Modus, die LO-Typen und die Fortsetzung. 2. Administrator: Prüfen Sie die entsprechende Einrichtung der Ankündigung/des Interesses/der Empfehlung. 3. Autor: Bestätigung der relevanten veröffentlichten Inhalte und Metadaten; Eine leere optionale Empfehlungsliste ist kein Grund, die Sichtbarkeit zu umgehen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Cursor. Lassen Sie den Cursor zuerst aus. Erhalten Sie recType, LO-Typen, Strip, Include und Seitengröße unverändert. Cursor sind keine Synchronisations-Checkpoints.
- **Sortierung:** Es wurde kein Sortierparameter veröffentlicht. verwenden Sie die Empfehlungsreihenfolge.
- **Einschließen:** Nur Teilnehmer. Beginnen Sie mit learningObject, dann learningObject.instances; Analysieren der Empfehlungs-Root-IDs getrennt von den LO-IDs.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 15

**POST /learningObjects/{id}/bookmark**

**Zweck:** Fügen Sie ein LO-Lesezeichen hinzu.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Geben Sie die ID des Lernobjekts an, für das die Daten angefordert werden und das den erforderlichen Berechtigungen unterliegt. |

### Persönliches LO-Lesezeichen hinzufügen

**Berechtigung:** `learner:read`, obwohl es sich um eine POST zur Datenänderung handelt. **Haupttext:** keiner. Beziehen Sie die LO-ID von der LO-Erkennung/den Details des Teilnehmers. Dieses Lesezeichen ist für das LO, kein Themenlesezeichen im Inhaltsplayer.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### Bestätigen Sie das Lesezeichen

1. Rufen Sie dasselbe LO mit demselben Teilnehmertoken ab, und überprüfen Sie `attributes.isBookmarked`, wenn es zurückgegeben wird.
2. Alternativ können Sie die Lesezeichen des Anrufers auflisten und die genaue LO-ID finden:

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. Führen Sie die Fortsetzung nach Bedarf durch. Kombinieren Sie den Lesezeichenfilter nicht mit Katalog, Teilnehmerstatus, Kenntnisse, Tag, Preis, Sprache, IDs oder anderen Suchfiltern.
4. Wenn beim Lesen ein Lesezeichenattribut fehlt, interpretieren Sie die Auslassung nicht als &quot;false&quot;. die Liste der unterstützten Lesezeichen verwenden.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falsche Identität oder fehlende Bewilligung | 401 oder Autorisierungsdiagnose | &#x200B;1. Entwickler: Verwenden Sie das beabsichtigte Teilnehmer-Token, kein Admin-Token oder Token für freigegebene Benutzer. 2. Integrations-Admin: Überprüfen Sie die Teilnehmer-Leseberechtigung in den Anwendungen und in der Kontoregion. 3. Administrator: Katalogeinstellungen oder Kurseinstellungen reparieren kein ungültiges Token. |
| Fehlgeformte oder unbrauchbare LO-Identifizierung | 400; Eingabe-/Dienstdiagnose | &#x200B;1. Entwickler: Wählen Sie eine öffentliche LO-ID aus, die von der Teilnehmererkennung zurückgegeben wird, und behalten Sie ihr Präfix bei. 2. Administrator: Überprüfen Sie die Freigabe/Zielgruppe, wenn der Teilnehmer das Element nicht erkennen kann. 3. Autor: gegebenenfalls Prüfung der Publikation/des Lebenszyklus; keine ID erstellen. |

In der generierten Erfolgsliste der API-Referenz wird 200 angezeigt, dieser Vorgang gibt jedoch 201 ohne Ressourcentext zurück. JSON oder ein Registrierungsergebnis ist nicht erforderlich. Lesen Sie nach einem Timeout den Lesezeichenstatus, bevor Sie entscheiden, ob die Aktion wiederholt werden soll.

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Kein Seitenumbruch auf der POST; die separate Lesezeichenliste die Cursorfortsetzung verwendet.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht im Schreibvorgang veröffentlicht. Verwenden Sie danach LO detail oder die unterstützte Lesezeichenliste.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 16

**DELETE /learningObjects/{id}/bookmark**

**Zweck:** Entfernen Sie ein LO-Lesezeichen.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Geben Sie die ID des Lernobjekts an, für das die Daten angefordert werden und das den erforderlichen Berechtigungen unterliegt. |

### Entfernen eines persönlichen LO-Lesezeichens

**Berechtigung:** `learner:read`. **Haupttext:** keiner. Verwenden Sie eine LO-ID, die für denselben Teilnehmer ermittelt wurde, z. B. aus der Lesezeichenliste des Anrufers.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

Der Status &quot;Erfolgreich&quot; lautet 201, auch wenn Lesezeichen entfernt wurden. es bedeutet nicht, dass ein LO erstellt wurde. Es ist kein JSON-Ressourcentext erforderlich. Die generierte 200-Liste der API-Referenz beschreibt diese leere 201-Antwort nicht.

### Entfernen bestätigen

1. Lesen Sie das LO im gleichen Teilnehmerkontext und überprüfen Sie `isBookmarked`, falls vorhanden.
2. Lesen Sie `GET /learningObjects?filter.bookmarks=true&page[limit]=10` und folgen Sie der Fortsetzung, um zu bestätigen, dass die beabsichtigte ID nicht mehr aufgeführt ist.
3. Behandeln Sie eine fehlgeschlagene Lesezeichenlisten-Anforderung nicht als leere erfolgreiche Liste. Der Fehler muss klar definiert sein.
4. Durch Entfernen eines Lesezeichens wird die Registrierung des Teilnehmers nicht aufgehoben, das LO wird gelöscht oder der Fortschritt wird zurückgesetzt.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falscher Kontext oder ungültige Identifizierung | Autorisierung oder 400-Eingabe-Diagnose | &#x200B;1. Entwickler: Sie behalten den Teilnehmerkontext und die exakte LO-ID bei, keine Registrierungs- oder Player-Topic-Identifizierung. 2. Integrations-Admin: Überprüfen Sie die Teilnehmer-Leseberechtigung nur auf einen Autorisierungsfehler. 3. Administrator: Zielgruppe/Publikation überprüfen, wenn das LO nicht erkannt werden kann; Keine Benutzeroberflächenänderung behebt fehlerhafte Eingaben. |
| Timeout oder mehrdeutiges Schreibergebnis | Keine zuverlässige endgültige Antwort | &#x200B;1. Entwickler: den aktuellen Lesezeichenstatus lesen, bevor Sie das DELETE wiederholen. 2. Entwickler: Überprüfen Sie den gleichen Teilnehmer und die genaue LO-ID in der Lesezeichenliste. 3. Administrator: Sie sollten die Registrierung für oder das Löschen von Inhalten nicht aufheben, um das Entfernen von Lesezeichen zu ersetzen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Kein DELETE.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Verwenden Sie unterstützte LO-Lesevorgänge von Teilnehmern, um den Lesezeichenstatus zu bestätigen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 17

**PATCH /learningObjects/{id}/loResources/{loResourceId}**

**Zweck:** Verknüpfen Sie eine Aktivitätsübermittlungs-URL.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Erforderliches JSON:API-style-Modulobjekt mit übereinstimmender data.id, type=learningObjectResource und attributes.submissionUrl.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Erwähnen Sie die learningObject-ID, für die die Dateiübermittlung erforderlich ist. |
| `loResourceId` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Modul-/LO-Ressourcen-ID aus LO-Detail mit include=instances.loResources. Dies ist keine Inhaltsressourcen-ID. |
| `body` | Text | JSON-Objekt | Erforderlich | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Aktivitätsübermittlung vorbereiten

**Berechtigung:** `learner:write`. Diese PATCH verknüpft eine Einreichungs-URL mit einem Kursaktivitätsmodul. Bytes werden nicht hochgeladen und die Übermittlung wird nicht genehmigt.

1. **Entwickler:** rufen die Kurs-ID von der LO-Erkennung des Teilnehmers und die genaue Modul-ID von den LO-Details mit `include=instances.loResources` ab. Wählen Sie das Modul in der Kursinstanz, für die der Teilnehmer registriert ist.
2. **Autor:** bestätigt, dass das Aktivitätsmodul/die Aktivitätssitzung die Dateiübermittlung zulässt. Die Sitzung muss gestartet sein, wenn eine Startzeit gilt.
3. **Entwickler:** schließt den unterstützten Arbeitsablauf zum Hochladen von Dateien ab und behält die resultierende URL bei. Upload-Endpunkte wie `/uploadInfo` und `/uploadSignature` werden separat in der [regionalen API-Referenz dokumentiert](#test-in-the-swagger-api-reference).
4. Ersetzen Sie `course:77341`, die vollständige LO-Ressourcen-ID und die unten stehende Beispiel-URL. Der Beispiel-Host ist ein Platzhalter und keine Zusage, dass eine beliebige externe URL akzeptiert wird.

### Anforderung

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id` muss dem Pfad `loResourceId` entsprechen. Verwenden Sie `type=learningObjectResource` und nur `attributes.submissionUrl` für diese Aktion. Kopieren Sie keine Flags, Vervollständigung, Genehmigung, Versuchsinformationen oder die gesamte Modulantwort in den Textkörper.

### Antwort und Bestätigung

```http
HTTP/1.1 200 OK
```

Der Erfolgstext ist leer, obwohl in der Referenz ein Lernobjekt-Ressourcen-Antwortmodell aufgelistet wird.

1. Lesen Sie die Details zu LO/Instanz des Teilnehmers mit der ausgewählten Modulerweiterung erneut, z. B. `include=instances.loResources`.
2. Lösen Sie dieselbe Modul-ID und überprüfen Sie die zurückgegebenen Felder für Einreichungs-URL/Status/Datum, sofern vorhanden.
3. Stellen Sie die Einreichung nicht mit Genehmigung, Bestehen des Status oder Kursabschluss gleich. Überprüfen Sie den Fortschritt des Moduls/der Registrierung des Teilnehmers separat.
4. Überprüfen Sie nach einem Timeout den Übermittlungsstatus, bevor Sie den Schreibvorgang wiederholen.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Identitätskonflikt zwischen Pfad/Haupttext/Modul | 400; BAD_REQUEST; loResourceIds stimmt nicht überein, oder loResource gehört nicht zu lo | &#x200B;1. Entwickler: Verwenden Sie die learningObjectResource-ID der ausgewählten Instanz, und geben Sie data.id als Pfad an. 2. Entwickler: ersetzen Sie keine Inhaltsressource oder Grad-ID. 3. Autor/Administrator: Überprüfen Sie, ob das Modul weiterhin zum beabsichtigten Kurs/zur beabsichtigten Instanz gehört, wenn der Inhalt ersetzt wurde. |
| Nicht für den Kurs/die Instanz registriert | 400; BAD_REQUEST; Registrierung nicht gefunden | &#x200B;1. Entwickler: Abrufen der aktuellen Teilnehmerregistrierung und Überprüfen der Modulinstanz. 2. Administrator: Wählen Sie &quot;Kurse&quot; > &quot;Ausgewählter Kurs&quot; > &quot;Teilnehmer&quot; und die ausgewählte Instanz. 3. Entwickler: den Kontext des registrierten Moduls verwenden; Sichtbarkeit allein ist keine Registrierung. |
| Übermittlung nicht zulässig oder Sitzung nicht gestartet | 400; BAD_REQUEST | &#x200B;1. Entwickler: Überprüfen Sie das Timing und die Sendeeinstellungen des zurückgegebenen Moduls/der zurückgegebenen Sitzung. 2. Autor: den Aktivitätsmodultyp und die Übermittlungskonfiguration überprüfen. 3. Administrator: die ausgewählte Instanz/Startzeit der Sitzung bestätigen; die Zeitvorgabe nicht umgehen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht auf diesem PATCH veröffentlicht. Rufen Sie anschließend den Modulstatus über unterstützte LO/Instanz-Details ab.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 18

**GET /enrollments**

**Zweck:** Auflisten der Teilnehmerregistrierungen.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 38 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `page[cursor]` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Fortsetzung, die von der vorherigen Anforderung zurückgegeben wurde. bei der ersten Anforderung weglassen; Rolle, Filter, Sortierung zu behalten und unverändert einzubeziehen. |
| `page[limit]` | Abfrage | Ganzzahl | Optional. Standard `10` | Nicht veröffentlicht | Seitengröße: default 10; max. 10 mit einer nicht-leeren Include-Angabe und 100 ohne Include-Angabe. Verwenden Sie 10 in Beispielen. |
| `filter.loTypes` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional. Standard `"course"`; zulässig: 1, 2, 3, 4`course`&#x200B;`learningProgram`&#x200B;`jobAid`&#x200B;`certification` | Nicht veröffentlicht | Wählen Sie den Filter basierend auf dem Typ des Lernobjekts aus. |
| `filter.states` | Abfrage | Zeichenfolge | Optional. zulässig: `active` | Nicht veröffentlicht | Wählen Sie Aktiv , um nur aktive Registrierungen zu erhalten |
| `filter.hasDeadline` | Abfrage | boolesch | Optional | Nicht veröffentlicht | Wählen Sie nur Registrierungen mit Deadlines aus. Gilt nicht für Arbeitshilfen |
| `filter.completed` | Abfrage | boolesch | Optional | Nicht veröffentlicht | Filtern Sie Registrierungen basierend auf dem Abschlussstatus. Gilt nicht für Arbeitshilfen |
| `includeHierarchicalEnrollments` | Abfrage | boolesch | Optional. Standard `false` | Nicht veröffentlicht | Schließt Sub-LOs-Registrierungen nur dann als Antwort ein, wenn Sub-LOs zuerst registriert werden. |
| `includeMultiInstanceEnrollments` | Abfrage | boolesch | Optional. Standard `false` | Nicht veröffentlicht | Wenn `true`, gibt die Liste auch die zusätzlichen Registrierungen des Teilnehmers für andere Instanzen eines Kurses zurück (Registrierung für mehrere Instanzen). Dies gilt für Kursregistrierungen, daher muss `filter.loTypes` `course` enthalten. Es hat keine Auswirkungen, wenn `ids` angegeben wird. |
| `ids` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Optional | Nicht veröffentlicht | Maximal 10 öffentliche IDs für diese Ressource. Direkte Suche; kombinieren Sie es nicht mit einem Beispiel für die gefilterte Suche oder hängen von einem normalen Paging ab. |
| `sort` | Abfrage | Zeichenfolge | Optional. Standard `"dateEnrolled"`; zulässig: 1, 2, 3`dateEnrolled`&#x200B;`-dateEnrolled`&#x200B;`dueDate` | Nicht veröffentlicht | Wählen Sie die Sortierung aus, die auf die Ergebnisse angewendet werden soll. Die Sortierung auf der Grundlage der Empfehlungsbewertung gilt nur für LOs mit PRL-Aktivierung. |

### Listen Sie die Registrierungen des angemeldeten Teilnehmers auf

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Der Endpunkt löst den aktuellen Teilnehmer; Es akzeptiert keinen Zielbenutzer. `filter.loTypes` ist standardmäßig auf `course` festgelegt. Legen Sie daher die gewünschten LO-Typen fest, anstatt ein vollständiges Querverweistranskript anzunehmen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filter und Kennungen

- `filter.states=active` wählt aktive Kursregistrierungen aus; behandeln Sie es nicht als generischen Statusnamenfilter für jede LO-Art.
- `filter.hasDeadline` und `filter.completed` gelten für relevante Registrierungen, nicht für den Verlauf der Arbeitshilfe.
- &quot;`includeHierarchicalEnrollments`&quot; ist standardmäßig auf &quot;false&quot; festgelegt. In der Standardliste fehlen Kurse, die mit dem Lernprogramm oder den Zertifizierungsregistrierungen des Teilnehmers verknüpft sind. Wenn Sie &quot;true&quot; festlegen, werden nur Kursregistrierungen angezeigt, die aus einem anderen Grund vorhanden sind, z. B. eine unabhängige Registrierung. Registrierungen, die nur über das übergeordnete Programm oder die Zertifizierung erstellt wurden, werden weiterhin ausgeschlossen. Es werden keine Registrierungen erstellt oder eine vollständige LO-Unterstruktur zurückgegeben.
- &quot;`includeMultiInstanceEnrollments`&quot; ist standardmäßig auf &quot;false&quot; festgelegt. Andernfalls gibt eine Kursliste nur die primäre Registrierung für jeden Kurs zurück. Senden Sie `includeMultiInstanceEnrollments=true` mit `filter.loTypes`, das `course` enthält, um auch die Registrierungen für zusätzliche Instanzen des Teilnehmers zu erhalten. Dieser Parameter ist nur in der Teilnehmerliste verfügbar.
- `ids` akzeptiert höchstens 10 Registrierungs-IDs und verwendet die direkte Suche. Verwenden der für den Anrufer zurückgegebenen tatsächlichen IDs; die Datensätze eines anderen Teilnehmers werden nicht autorisiert.

### Hinzufügen von Beziehungen

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lesen Sie `data[].id` als Registrierungs-ID. Lösen Sie `learningObject` für das LO auf, `loInstance` für die tatsächliche Instanz und `loResourceGrades` für die Teilnehmerergebnisse. Die Standardkursliste gibt nur primäre Registrierungen zurück. Um zusätzliche Instanzregistrierungen in die Teilnehmerliste aufzunehmen, senden Sie `includeMultiInstanceEnrollments=true` mit `filter.loTypes`, das `course` enthält. Sie können auch die Registrierungs-IDs beibehalten, die von einzelnen Registrierungsaktionen zurückgegeben werden, und diese Datensätze nach ID abrufen.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Ungültiges Format der Registrierungs-ID oder überhöhte IDs | 400; BAD_REQUEST | &#x200B;1. Entwickler: Verwenden Sie höchstens 10 exakte Registrierungs-IDs, die von dieser Teilnehmerliste bezogen werden. 2. Entwickler: LO- oder Instanz-IDs nicht an IDs übergeben. 3. Administrator: Keine Zielgruppe oder Kursänderung repariert eine ungültige Identifizierung. |
| Ungültiger Filter, ungültige Seite oder ungültiger Include-Wert | 400; FIELD_TYPE_INCORRECT, BAD_REQUEST, PAGE_LIMIT_OVER_MAX oder Modellpfaddiagnose | &#x200B;1. Entwickler: beim Erweitern von Beziehungen nur die veröffentlichten Filterwerte und die Seitengröße 10 verwenden. 2. Entwickler: ohne Include beginnen, fügen Sie dann learningObject oder loInstance hinzu. 3. Integrations-Admin: check Grants nur, wenn die Antwort separat auf einen Autorisierungsfehler hinweist. |
| Erwartete Registrierung fehlt | 200; kein passender zurückgegebener Datensatz oder keine leere Liste | &#x200B;1. Entwickler: Bestätigen Sie das Teilnehmer-Token, die angeforderten LO-Typen und die Fortsetzung. 2. Administrator: Überprüfen Sie den Teilnehmer unter dem tatsächlichen Kurs/Programm/der Zertifizierung und der Instanz. 3. Autor/Administrator: Überprüfung des Einstellungskontexts/-lebenszyklus und des hierarchischen Registrierungskontexts; nicht auf eine globale Löschung oder Vervollständigung durch Auslassung schließen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Paginierung:** Cursor, erste Anforderung ohne Cursor; LO-Typen beibehalten, Filter sortieren und einschließen. Bei der ID-Suche wird kein normaler Seitenumbruch verwendet.
- **Sortierung:** dateEnrolled by default; -dateEnrolled und dueDate sind die veröffentlichten Alternativen.
- **Einschließen:** Nur Teilnehmer. Mit learningObject oder loInstance beginnen Verwenden Sie loResourceGrades.loResource für Modulergebnisse und learnerBadge.model für ein anwendbares erworbenes Abzeichen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 19

**POST /enrollments**

**Zweck:** Registrieren Sie den aktuellen Teilnehmer.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Stelle anfordern:** Keine Stelle für Kurs/Zertifizierung/jobAid oder normale, nicht flexible Programmregistrierung. Eine optionale flache Registrierungskarte wird für ein flexibles Lernprogramm unterstützt.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `loId` | Abfrage | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Abfrage | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |
| `allowMultiEnrollment` | Abfrage | boolesch | Optional. Standard `true` | Nicht veröffentlicht | Nur Kurse. Steuert, ob die Anforderung eine zusätzliche Registrierung erstellen kann, wenn der Teilnehmer bereits über eine primäre Registrierung in einer anderen Instanz des Kurses verfügt. Die Standardeinstellung &quot;`true`&quot; lässt sie zu, wenn der Kurs eine Mehrfachregistrierung zulässt. Senden Sie stattdessen `false`, damit eine solche Anforderung abgelehnt wird. Ignoriert für Lernprogramme, Zertifizierungen und Arbeitshilfen. Dieser Parameter ist in der Swagger-API-Referenz für die Teilnehmerrolle nicht aufgeführt. Siehe [Mehrfacheinschreibung](#multi-enrollment). |
| `body` | Text | JSON-Objekt | Optional | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Kurszertifizierung oder Registrierung für Arbeitshilfe: keine Leiche

**Berechtigung:** `learner:write`. **Ziel:** der angemeldete Teilnehmer. Beziehen Sie `loId` und `loInstanceId` von den LO-Details des Teilnehmers und seinen Instanzen, bevor Sie die Anforderung stellen.

1. **Autor/Administrator:** bestätigt die Veröffentlichung von Inhalten, den Instanzstatus, den Registrierungstyp, die Fristen, die Kapazität und die anwendbaren Voraussetzungen.
2. **Entwickler:** bestätigt den gewünschten Teilnehmer und die vorhandene Registrierung, um zu vermeiden, dass die falsche Instanz zugewiesen oder eine abgeschlossene Aktion wiederholt wird.
3. Verwenden Sie für kostenpflichtiges Lernen den unterstützten Kauf-/Registrierungsablauf. Sichtbarkeit ist keine Zahlungsberechtigung. Bei adaptiven Inhalten ist der Zugriff auf die Zielgruppe der Lernenden ebenfalls wichtig.
4. Ersetzen Sie beide Beispiel-IDs und lassen Sie den Textkörper für einen Kurs, eine Zertifizierung oder eine Arbeitshilfe leer.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Illustrative Antwort**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Dieses Beispiel ist ein registriertes Ergebnis. Genehmigung, Wartezeit und andere berechtigte Staaten müssen aus der tatsächlichen Antwort abgelesen werden. Erfolg bedeutet nicht immer, dass sofort registriert oder neu zugewiesen wird. Eine gültige bestehende Kursregistrierung kann zurückgegeben werden. Behalten Sie die zurückgegebene Registrierungs-ID für nachfolgende Lesevorgänge/Aktionen bei.

### Registrieren Sie sich in einer anderen Instanz eines Kurses

Verwenden Sie dieselbe Anforderung mit einem anderen `loInstanceId`, wenn der Teilnehmer bereits über eine primäre Registrierung in einer anderen Instanz des Kurses verfügt und der Kurs eine mehrfache Registrierung zulässt. Die Anforderung erstellt eine zusätzliche Registrierung. Es wechselt nicht die Instanz des Teilnehmers.

**Voraussetzungen:** Der Teilnehmer hält eine aktive primäre Registrierung in einer anderen Instanz, der `multienrollmentEnabled`-Wert des Kurses ist `true`, und der Teilnehmer hat noch keine Registrierung in der angeforderten Instanz. `allowMultiEnrollment=true` ist der Standardwert für diesen Teilnehmervorgang, daher ist der Parameter optional. Senden Sie `allowMultiEnrollment=false`, wenn Ihre Anwendung nie eine zusätzliche Registrierung erstellen darf.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Die Antwort ist eine Registrierungsressource für die angeforderte Instanz, beispielsweise `course:77341_88002_48213`. Eine Anforderung einer Instanz, in der der Teilnehmer bereits über eine Registrierung verfügt, gibt diese vorhandene Registrierung anstelle eines Fehlers zurück. Die vollständigen Regeln, das Ergebnis für jede Situation und die Fehlertabelle finden Sie unter [Multi-enrollment](#multi-enrollment).

### Flexibles Lernprogramm: Auswahlgremium

Verwenden Sie diesen Text nur für ein flexibles Lernprogramm. **Admin/Author** bestätigt, dass die Programminstanz flexibel ist und die ausgewählten Kursinstanzen zu ihrem Lehrplan gehören. Rufen Sie die Programm-/Instanz-IDs und Kurs-IDs/Instanzen über LO/Instanz-Details ab, einschließlich `subLOs` und anwendbarer Instanzzuordnungen.

Ersetzen Sie `learningProgram:9102` und seine Instanz sowie jedes Kurs-/Instanzpaar in der Map.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll` ist eine flache Zuordnung von IDs öffentlicher Kurse zu ausgewählten IDs öffentlicher Kursinstanzen. Packen Sie es nicht in `data` ein, oder senden Sie es an einen normalen Kurs/eine Zertifizierung/Registrierung für Arbeitshilfe. Nicht flexible Programme akzeptieren diese Auswahlinstanz nicht.

### Ergebnis bestätigen

1. Rufen Sie die zurückgegebene Registrierung mit `GET /enrollments/{id}` ab, und überprüfen Sie die Verknüpfung `state`, `learningObject` und `loInstance`.
2. Für ein flexibles Programm lesen Sie das ausgewählte Programm und die Kursregistrierungen. Überprüfen Sie alle Kursergebnisse/Fehlerinformationen, bevor Sie es erneut versuchen.
3. **Administrator:** bestätigt den Teilnehmer und die ausgewählte Instanz auf der Teilnehmerseite der Schulung, wenn eine Genehmigungs- oder Kapazitätsentscheidung untersucht werden muss.
4. Für einen Kurs wird `allowMultiEnrollment` für diesen Teilnehmervorgang standardmäßig auf `true` festgelegt. Der Administratorvorgang ist standardmäßig auf &quot;`false`&quot; festgelegt. Die Einstellungen für mehrere Registrierungen für Kurse und Konten entscheiden weiterhin, ob eine zusätzliche Registrierung erstellt werden kann.
5. **Mehrere Instanzen eines Kurses.** Wenn der Teilnehmer bereits eine primäre Registrierung in einer Instanz eines Kurses hat und der Kurs eine mehrfache Registrierung zulässt, erstellt eine `POST` für eine andere Instanz eine zusätzliche Registrierung in dieser Instanz. Es wechselt nicht die Instanz des Teilnehmers; &quot;`PATCH /enrollments`&quot; verwenden, um zu wechseln (siehe [Endpunkt 20](#endpoint-20)). Die zusätzliche Registrierung wird nicht in der Standardregistrierungsliste angezeigt. Rufen Sie sie anhand ihrer Registrierungs-ID ab, oder senden Sie `includeMultiInstanceEnrollments=true` an die Teilnehmerregistrierungsliste. Wenn der Kurs keine Mehrfacheinschreibung zulässt oder Sie `allowMultiEnrollment=false` senden, wird die Anforderung mit einem Registrierungsfehler abgelehnt. Überprüfen Sie den Antwortstatus, `title`, `errorId` und `source.info`. Eine Anforderung einer Instanz, in der der Teilnehmer bereits über eine Registrierung verfügt, gibt diese vorhandene Registrierung zurück, anstatt eine weitere zu erstellen. Die vollständigen Regeln und die Fehlertabelle finden Sie unter [Multi-enrollment](#multi-enrollment).

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| JSON, sofern nicht zutreffend | 400; PAYLOAD_NOT_APPLICABLE | &#x200B;1. Entwickler: die Stelle für einen Kurs, eine Zertifizierung, eine Arbeitshilfe oder ein nicht flexibles Programm zu entfernen. 2. Entwickler: loId und loInstanceId in der URL-Abfrage beibehalten. 3. Administrator: Flexibilität nur dann zu bestätigen, wenn eine flexible Programmauswahl tatsächlich vorgesehen ist. |
| Ungültige flexible Auswahl | 400; INVALID_PAYLOAD oder Eingabediagnose | &#x200B;1. Entwickler: stellen nicht leere Kurs-zu-Instanz-Paare bereit, die erkannte IDs verwenden. 2. Administrator: bestätigen, dass jede ausgewählte Instanz dem Kurs im flexiblen Programm zugeordnet ist und nicht eingestellt wird. 3. Entwickler: Korrigieren Sie die Paare und lesen Sie dann den vorhandenen Registrierungsstatus vor einer anderen POST. |
| Fehler bei der Anmeldung für das flexible Programm | 424; CREATION_FAILED mit Fehlerinformationen pro Kurs | &#x200B;1. Entwickler: Prüfen Sie jedes zurückgegebene Kursergebnis und lesen Sie die Programm-/Kursregistrierungen. 2. Administrator: die betroffene Instanz, den Teilnehmer, die Fristen oder die Kapazität zu untersuchen; Der Autor überprüft die Curriculum-/Instanzzuordnung. 3. Entwickler: die Ergebnisse vor dem erneuten Versuch miteinander in Einklang bringen; gehen Sie nicht von einer Alles-oder-Nichts-Transaktion aus. |
| Registrierungsrichtlinie oder -inhalt verhindert Registrierung | 400; Registrierungs-/Eingabediagnose | &#x200B;1. Entwickler: den genauen Teilnehmer, das LO und die Instanz zu überprüfen und die spezifische Antwort beizubehalten. 2. Administrator: Prüfung von Anmeldetyp, Genehmigung, Lizenzen, Terminen und Zielgruppe. 3. Autor: Überprüfen Sie die Veröffentlichung, die Voraussetzungen und die Konfiguration des adaptiven Moduls. |
| Es wird keine zusätzliche Registrierung erstellt | 400; CREATION_FAILED mit `errorId` ERROR_CRS_DOESNT_SUPPORT_ME, ERROR_LEARNER_ALREADY_ENROLLED oder ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Entwickler: Lesen Sie &quot;`errorId`&quot; und &quot;`source.info`&quot; und listen Sie dann die Registrierungen des Teilnehmers für &quot;`includeMultiInstanceEnrollments=true`&quot; auf. 2. Entwickler: `allowMultiEnrollment=false` wird nur gesendet, wenn eine zusätzliche Registrierung verweigert werden muss. 3. Administrator: Überprüfen Sie die Einstellungen für mehrere Registrierungen für Kurse und Konten sowie den Status der primären Registrierung. Siehe [Fehler bei mehreren Registrierungen](#multi-enrollment-errors). |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine bei POST. Bestätigen Sie eine zusätzliche Aufgabe mit der zurückgegebenen Registrierungs-ID, oder lesen Sie die Teilnehmerregistrierungsliste mit `includeMultiInstanceEnrollments=true`.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht für diesen Schreibvorgang veröffentlicht. Rufen Sie die zurückgegebene Registrierung mit unterstützten Einfügeoptionen anschließend ab.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 20

**PATCH /enrollments**

**Zweck:** Wechseln Sie eine Kursinstanz, oder aktualisieren Sie ein flexibles Lernprogramm.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Erforderliche flache Registrierungszuordnung. Die Abfrage &quot;enrollmentId&quot; identifiziert die Quellregistrierung. Dies ist keine JSON:API-Registrierungs-PATCH.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | Abfrage | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID zurückgegeben. Bei Administratorpfaden muss der Zielteilnehmer in der URL identifiziert werden. |
| `body` | Text | JSON-Objekt | Erforderlich | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Schalter &quot;Kursinstanz&quot;

**Berechtigung:** `learner:write`. Dieser Vorgang verwendet die Registrierungs-ID in einem **Abfrageparameter**, nicht `/enrollments/{id}`. Bei der letztgenannten PATCH handelt es sich um einen externen Zertifizierungsnachweis.

1. Rufen Sie die aktuelle Kursregistrierungs-ID von `GET /enrollments` oder ihre Details ab.
2. Holen Sie Kandidateninstanzen von `GET /learningObjects/{id}?include=instances` ab und wählen Sie eine andere nicht eingestellte Instanz desselben Kurses aus.
3. **Autor/Administrator:** bestätigt, dass die Konfiguration des Instanzwechsels des Kurses den beabsichtigten Teilnehmerworkflow zulässt. Der Wechsel ist keine Möglichkeit, die Registrierungsrichtlinie zu umgehen.
4. Ersetzen Sie die Quellregistrierungs-ID und die Zielkursinstanzen-ID. Die Kurskarte muss genau einen Eintrag für einen Kursschalter enthalten.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**Illustrative Antwort**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Die Ziel-Registrierungs-ID kann von der Quelle abweichen. Behalten Sie die zurückgegebene ID bei. Das Wechseln der Kursinstanz behält den Fortschritt über den unterstützten Arbeitsablauf bei. implementieren es nicht als Löschvorgang, auf den eine erneute Registrierung folgt.

**Teilnehmer mit zusätzlichen Registrierungen.** Mit dem Schalter wird die **primäre**-Registrierung des Teilnehmers für den Kurs verschoben. Die Instanz in &quot;`enrollmentId`&quot; wird verwendet, um ein Ziel zurückzuweisen, das dieselbe Instanz ist, aber es wird nicht ausgewählt, welche Registrierung verschoben wird: Wenn die ID einer zusätzlichen Registrierung gesendet wird, wird stattdessen die primäre Registrierung geändert. Verwenden Sie die ID der primären Registrierung als Quelle und halten Sie alle gespeicherten IDs von der zurückgegebenen Ziel-ID auf dem aktuellen Stand. Siehe [Mehrfacheinschreibung](#multi-enrollment).

### Flexibles Lernprogramm-Update

Die API-Referenzbeschreibung betont flexible Programme. dieser Vorgang unterstützt auch den oben genannten Kursschalter. Um ein flexibles Programm zu aktualisieren, verwenden Sie die Registrierungs-ID des Programms und eine flache Zuordnung der Kursauswahl.

**Voraussetzungen:** **Administrator/Autor** bestätigt eine flexible Instanz und gültige Kursinstanzzuordnungen. **Entwickler** ruft die Programmregistrierung von `GET /enrollments?filter.loTypes=learningProgram` und für jeden Kurs/jede Instanz vom Programm/LO-Detail ab. Überprüfen Sie die Effekte zu verwandtem Lernen, bevor Sie die Auswahl ändern.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### Ergebnis bestätigen

1. Bei einem Kurswechsel hat die GET **die Zielregistrierungs-ID** zurückgegeben und die LO/Instanzverknüpfung sowie den Fortschritt bestätigt.
2. Wenn Sie ein flexibles Programm-Update benötigen, lesen Sie das Programm und die betroffenen Kursregistrierungen und überprüfen Sie die Fehlerergebnisse pro Kurs.
3. **Administrator:** überprüfen den Teilnehmer unter der gewünschten Schulung und Instanz, wenn Support benötigt wird. **Autor** überprüft die flexiblen Lehrpläne und Instanzzuordnungen.
4. Stimmen Sie nach einem Timeout oder einem teilweisen Fehler die aktuelle Registrierung ab, bevor Sie den PATCH wiederholen.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Die Registrierung gehört einem anderen Teilnehmer | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Entwickler: Abrufen der Registrierung über das aktuelle Teilnehmer-Token und Vergleichen der beabsichtigten Identität. 2. Integrations-Admin: den Kontext autorisierter Teilnehmer zu bestätigen, wenn ein Token für einen anderen Benutzer ausgestellt wurde. 3. Administrator: die Freigabe nicht ändern, um die Eigentümerschaft der Registrierung zu umgehen. |
| Leerer Textkörper mit mehreren Einträgen oder nicht übereinstimmendem Kursschalter | 400; INVALID_PAYLOAD oder UNEXPECTED_PARAM | &#x200B;1. Entwickler: eine gültige Quellregistrierung und genau einen Registrierungseintrag für diesen Kurs verwenden. 2. Entwickler: eine andere Zielinstanz auswählen; die Kurs-ID und die Zielinstanz korrekt zugeordnet werden. 3. Administrator: bestätigen, dass die Zielinstanz aktiv/nicht eingestellt ist und zum Kurs gehört. |
| Nicht unterstützte Zertifizierung/Aktualisierung der Arbeitshilfe | 400; UNSUPPORTED_PUT_CERTIFICATE oder UNSUPPORTED_PUT_JOBAID | &#x200B;1. Entwickler: Verwenden Sie diese Aktion nur für den unterstützten Kurswechsel oder ein flexibles Programmupdate. 2. Entwickler: Verwenden Sie PATCH /enrollments/{id} nur zum Nachweis der externen Zertifizierung, nicht zum Wechseln. 3. Administrator: Wählen Sie stattdessen den entsprechenden unterstützten Arbeitsablauf für die Verwaltung der Registrierung aus. |
| Flexibler programmabhängiger Ausfall | 424; CREATION_FAILED mit Kursergebnissen | &#x200B;1. Entwickler: die gemeldeten Ergebnisse und die betroffenen Programm-/Kursregistrierungen lesen. 2. Administrator: Überprüfen Sie die Voraussetzungen für die Zuordnung der betroffenen Instanz und die Registrierung. 3. Entwickler: auszugleichen, bevor Sie es erneut versuchen, anstatt die gesamte Auswahl blind zu wiederholen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht auf dem PATCH veröffentlicht. Verwenden Sie Details/Listen zu unterstützten Teilnehmerregistrierungen nach dem Update.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 21

**GET /enrollments/{id}**

**Zweck:** Abrufen einer Teilnehmerregistrierung.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 10 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Optional | Nicht veröffentlicht | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID, die von GET /enrollments für den aktuellen Teilnehmer zurückgegeben wird. |

### Abrufen einer bestimmten Registrierung

Verwenden Sie eine Registrierungs-ID, die von `GET /enrollments` für den angemeldeten Teilnehmer zurückgegeben wird. Eine Kurs-ID oder Instanz-ID ist keine Registrierungs-ID.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Der Teilnehmer muss mit dem Eigentümer der Registrierung übereinstimmen, und die LO-Sichtbarkeit des Teilnehmers gilt weiterhin. Lesen Sie `state`, Datumsangaben und relevante Felder für Fortschritt/Punktzahl aus der tatsächlichen Antwort. Behandeln Sie 100 Prozent bei einem konfigurierten LO, einem Lesezeichen oder einem Instanzabzeichen nicht als Abschluss dieser Registrierung.

Um eine zusätzliche Registrierung zu lesen, senden Sie eine eigene Registrierungs-ID. In der Standardregistrierungsliste fehlen zusätzliche Registrierungen. Sie können sie mit `includeMultiInstanceEnrollments=true` auf `GET /enrollments` abrufen oder die ID wird zurückgegeben, wenn die Registrierung erstellt wurde. Siehe [Mehrfacheinschreibung](#multi-enrollment).

### Erweitern der Ergebnisse für Instanz und Modul

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Verwenden Sie `loInstance` für die zugewiesene Instanz, nicht für die Standardinstanz des LO. `loResourceGrades` gilt für Kursergebnisse; Jede Stufe wird über `loResource` mit ihrem Modul verknüpft. Interpretieren Sie `completed`, `hasPassed` und bewerten Sie separat und behalten Sie den vom Dienst zurückgegebenen Modul-/Versionskontext bei.

Für ein erworbenes Abzeichen beginnen Sie mit `learnerBadge` und dann mit `learnerBadge.model`. Das Ertragsmodell kann `learningObject` oder `skillLevel` sein. Wählen Sie tiefere Pfade durch den zurückgegebenen Typ, wie in Abschnitt 5 beschrieben.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Die Registrierung richtet sich an einen anderen Teilnehmer | 400; USER_MISMATCH | &#x200B;1. Entwickler: die ID mithilfe des aktuellen Teilnehmer-Tokens abrufen, nicht mithilfe eines anderen Teilnehmerkontos oder einer Administratorantwort, die in einen Selbstaufruf kopiert wurde. 2. Integrations-Admin: Überprüfen Sie den autorisierten Benutzerkontext, wenn das falsche Teilnehmertoken ausgestellt wurde. 3. Administrator: die Freigabe nicht ändern, um den Eigentümer zu umgehen. |
| Unbekanntes oder unsichtbares LO | 400; OBJECT_DOESNT_EXIST | &#x200B;1. Entwickler: Überprüfen Sie, ob das LO/die Registrierung in derselben Region/demselben Konto/demselben Teilnehmerkontext erkannt wurde. 2. Administrator: die Teilnehmerzuweisung und die Katalogzielgruppe auswerten. 3. Autor: Prüfen Sie die Publikation/den Lebenszyklus und den gewünschten Inhalt. |
| Falsch formatierte ID, ungültige Include-Angabe oder keine verwendbare Registrierung | 400 Eingabe-/Modellpfaddiagnose oder leere/partielle Ressourcendaten | &#x200B;1. Entwickler: Verwenden Sie eine exakte zurückgegebene Registrierungs-ID und starten Sie ohne Include. 2. Entwickler: die Reaktionsdaten und die Diagnosedaten zu überprüfen; keine universelle 404-Note oder einen Ersatz für eine leere Note benötigen. 3. Administrator: die ausgewählte Teilnehmer-/Instanzzuweisung bestätigen, wenn der Datensatz nicht mehr verfügbar ist. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; Einzelregistrierung.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nur Teilnehmer. Mit loInstance oder learningObject beginnen dann &quot;loResourceGrades.loResource.resources&quot; für die Ergebnisse des Kursmoduls oder den entsprechenden Zweig &quot;learnerBadge.model&quot;.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 22

**PATCH /enrollments/{id}**

**Zweck:** Reichen Sie einen externen Zertifizierungsnachweis ein.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Erforderlicher JSON:API-style-Registrierungstext mit übereinstimmender data.id, type=learningObjectInstanceEnrollment und der gewünschten attributes.url.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID, die von GET /enrollments für den aktuellen Teilnehmer zurückgegeben wird. |
| `body` | Text | JSON-Objekt | Erforderlich | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Vorbereitung eines externen Zertifizierungsnachweises

**Berechtigung:** `learner:write`. Diese PATCH verknüpft einen Nachweis mit der **externen Zertifizierung** des Teilnehmers für die Registrierung. Es kann den Fortschritt, die Punktzahl oder die Registrierungsinstanz eines Kurses nicht ändern.

1. Holen Sie sich die externe Zertifizierungs-LO-ID von der LO-Erkennung/-Details des Teilnehmers. Bei einer Zertifizierungskette sollten Sie die betreffende Version zuerst beheben, wenn sie benötigt wird.
2. Rufen Sie die tatsächliche Registrierungs-ID von `GET /enrollments?filter.loTypes=certification` ab. Verwenden Sie diese zurückgegebene ID, nicht nur die Zertifizierungs-ID.
3. **Administrator:** bestätigt, dass der Zertifizierungsaussteller extern ist, und überprüft den Status des Teilnehmers für die Übermittlung/Genehmigung. Ein zuvor eingereichter Nachweis kann über diesen Arbeitsablauf ersetzt werden, wenn er abgelehnt wurde, nicht nur, weil der Teilnehmer eine andere URL angibt.
4. **Entwickler:** schließt den unterstützten Upload-Arbeitsablauf ab und behält seine Dateiverweis-URL bei. Ersetzen Sie die unten stehende Beispiel-Registrierungs-ID und -URL. Die Beispiel-URL ist ein Platzhalter und keine Zusage, dass ein beliebiger externer Host akzeptiert wird.

### Anforderung

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

`attributes.url` als Zertifizierungsnachweis verwenden; `submissionUrl` gehört zum Aktivitätsendpunkt. `data.id` muss der Pfadregistrierungs-ID entsprechen, und `type` ist `learningObjectInstanceEnrollment`.

### Akzeptierte Beweisfelder

| Feld | JSON-Typ | Verwenden |
| --- | --- | --- |
| data.id | Zeichenfolge | Dieselbe zurückgegebene Registrierungs-ID für die externe Zertifizierung wie der Pfad |
| data.type | Zeichenfolge | learningObjectInstanceEnrollment |
| data.attributes.url | Zeichenfolge | Dateiverweis-URL aus dem unterstützten Upload-Arbeitsablauf |
| data.attributes.dateCompleted | Zeitstempelzeichenfolge, optional | Befolgen Sie die Richtlinie für das zulässige Abschlussdatum der Zertifizierung. Verwenden Sie ISO-8601, wenn ein Teilnehmerabschlussdatum angegeben wird. |

Die für diesen Proofworkflow unterstützten Dateinamenerweiterungen sind `pdf`, `doc`, `docx`, `png`, `jpeg`, `jpg`, `gif`, `mp4` und `mov`. Bewahren Sie die unterstützte Erweiterung in Kleinbuchstaben und die erwartete Referenz des Upload-Arbeitsablaufs auf. fügen Sie keinen Verfolgungstext an und bearbeiten keine Signaturinformationen. Die URL entspricht nicht den Dateibytes.

### Antwort und Bestätigung

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

Die gekürzte Antwort zeigt das Feld &quot;Proof-URL&quot; an, nicht die Proofgenehmigung. Eine zurückgegebene URL kann gesichert werden oder sich in der Präsentation von der übermittelten Referenz unterscheiden.

1. Beenden Sie die gleiche Registrierung erneut und überprüfen Sie die Proof-URL und den zurückgegebenen Status.
2. **Administrator:** überprüfen den Teilnehmer-/Übermittlungsdatensatz der Zertifizierung und den entsprechenden Genehmigungsarbeitsablauf.
3. Melden Sie die Zertifizierung nicht als genehmigt oder abgeschlossen, nur weil PATCH 200 zurückgegeben oder eine URL wiedergegeben hat.
4. Wenn Sie `url` nicht angeben oder leer lassen, kann der Beweis unverändert bleiben. Senden Sie immer die beabsichtigte nicht leere Referenz und überprüfen Sie sie durch einen neuen Lesevorgang.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Nicht übereinstimmende Pfade/Körper oder Teilnehmer | 400; BAD_REQUEST oder USER_MISMATCH | &#x200B;1. Entwickler: die aktuelle Teilnehmerregistrierung verwenden und data.id der Pfad-ID zuordnen. 2. Entwickler: verwenden Sie keine Stammzertifizierung, LO oder Instanz-ID als Registrierung. 3. Integrations-Admin: Überprüfen Sie den Token-Benutzerkontext, wenn der beabsichtigte Teilnehmer unterschiedlich ist. |
| Nicht externe Zertifizierung oder fehlende Registrierung | 400; BAD_REQUEST | &#x200B;1. Entwickler: eine vorhandene Zertifizierungsregistrierung aus der Teilnehmerliste verwenden. 2. Administrator: Bestätigen Sie den externen Aussteller und die Teilnehmerzuweisung in den Zertifizierungen. 3. Entwickler: senden Sie keinen Kurs, kein Programm oder kein Arbeitshilfeziel an diesen Beweispunkt. |
| Bereits übermittelter Nachweis | 400; BAD_REQUEST; Der Zertifizierungsnachweis wurde bereits eingereicht. | &#x200B;1. Entwickler: GET Sie die Registrierung und überprüfen Sie den vorhandenen Nachweis/Status, bevor Sie den Schreibvorgang wiederholen. 2. Administrator: das tatsächliche Ergebnis der Überprüfung zu überprüfen; Verwenden Sie gegebenenfalls den zulässigen Arbeitsablauf für die abgelehnte Einreichung. 3. Entwickler: einen ausstehenden/genehmigten Nachweis nicht mit Blindversuch überschreiben oder duplizieren. |
| Nicht unterstützter Dateiverweis oder ungültiges Abschlussdatum | 400; BAD_REQUEST oder INCORRECT_FIELD_VALUE | &#x200B;1. Entwickler: Verwenden Sie eine unterstützte Referenz für die hochgeladene Datei und ein gültiges Datum nach ISO-8601, sofern angegeben. 2. Administrator: bestätigen Sie die Richtlinie für das Abschlussdatum der Zertifizierung, wenn ein vom Teilnehmer angegebenes Datum vorgesehen ist. 3. Entwickler: Keine Autoren-/Benutzeroberflächenänderung repariert fehlerhafte URL-/Datumseingabe. korrigieren, bevor Sie es erneut versuchen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht auf dem PATCH veröffentlicht. Verwenden Sie Details zur Teilnehmerregistrierung und unterstützte Beziehungen nach der Änderung.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 23

**DELETE /enrollments/{id}**

**Zweck:** Registrierung des aktuellen Teilnehmers aufheben.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 10 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID, die von GET /enrollments für den aktuellen Teilnehmer zurückgegeben wird. |

### Registrierung des angemeldeten Teilnehmers aufheben

**Berechtigung:** `learner:write`. **Haupttext:** keiner. Besorgen Sie sich die genaue Registrierungs-ID von der Registrierungsliste/den Details des aktuellen Teilnehmers und bestätigen Sie die beabsichtigte Instanz, bevor Sie sie entfernen.

1. **Entwickler:** hat die aktuelle Registrierung und ihre LO/Instanzverknüpfung gelesen.
2. **Administrator/Autor:** Überprüfen Sie die Einstellung für die Registrierung der Teilnehmer für die Schulung und den Termin für die Aufhebung der Registrierung einer Instanz. Ein sichtbarer Kurs kann nicht automatisch entfernt werden.
3. Überprüfen Sie den aktuellen Status. Abgeschlossene, abgelaufene, abgelehnte und ablaufende Schulungsregistrierungen sind keine normalen Teilnehmer, die ihre Registrierung für diesen Workflow aufheben.
4. Bitten Sie den Teilnehmer, das beabsichtigte Entfernen zu bestätigen, und senden Sie dann das DELETE einmal.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Ein erfolgreicher leerer Körper ist normal. Verwenden Sie nicht 204 oder versuchen Sie nicht, JSON zu analysieren, wenn der Textkörper leer ist. Durch diese Aktion wird weder das Lernobjekt noch das Benutzerkonto gelöscht.

**Mehr als eine Registrierung für den Kurs.** Die Instanz in der Registrierungs-ID wählt aus, was entfernt wird. Beim Entfernen einer zusätzlichen Registrierung bleiben die primäre Registrierung und die anderen zusätzlichen Registrierungen bestehen. Wenn Sie die primäre Registrierung entfernen, während zusätzliche Registrierungen vorhanden sind, wird eine von ihnen in die primäre umgewandelt. Listen Sie die Registrierungen des Teilnehmers erneut mit `includeMultiInstanceEnrollments=true` auf, und ersetzen Sie die von Ihnen gespeicherten IDs. Siehe [Mehrfacheinschreibung](#multi-enrollment).

### Ergebnis bestätigen

1. Lesen Sie die Teilnehmerregistrierungsliste für den entsprechenden LO-Typ und überprüfen Sie den Zieldatensatz/-status und die Diagnose.
2. Wenn ein gelesenes Detail keinen brauchbaren Datensatz mehr zurückgibt, benötigen Sie keinen universellen Status für fehlende Datensätze. Verwenden Sie bei Bedarf die Liste und die Teilnehmeransicht der ausgewählten Instanz des Administrators.
3. Gehen Sie nicht davon aus, dass Kurs, Programm, Zertifizierung und Verlauf der Arbeitshilfe dieselbe Entfernungssemantik aufweisen. Insbesondere ist das Entfernen von Teilnehmerarbeitshilfen nicht der Arbeitsablauf für das Löschen von Administratorarbeitshilfen.
4. Bestätigen Sie nach einem Timeout den aktuellen Status, bevor Sie das DELETE wiederholen.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falscher Eigentümer oder ungültige Registrierungs-ID | 400; USER_MISMATCH oder Eingabediagnose | &#x200B;1. Entwickler: eine vollständige Registrierungs-ID verwenden, die für den angemeldeten Teilnehmer zurückgegeben wird. 2. Integrations-Admin: Überprüfen Sie den Token-Kontext, wenn der falsche Teilnehmer autorisiert wurde. 3. Administrator: die Zielgruppenfreigabe nicht ändern, um die Eigentümerschaft zu umgehen. |
| Die Registrierung von Teilnehmern ist nicht zulässig oder wird durch den Status verhindert | 400; BAD_REQUEST; Die Registrierung für das angegebene LO ist nicht zulässig. | &#x200B;1. Entwickler: Lesen Sie den aktuellen Registrierungsstatus, bevor Sie versuchen, die Registrierung zu entfernen. 2. Administrator: Überprüfen Sie die Einstellung für die Registrierung für die Schulung und die entsprechende Richtlinie. 3. Administrator: einen geeigneten autorisierten administrativen Arbeitsablauf verwenden, wenn das Entfernen von Teilnehmern nicht zulässig ist; die Teilnehmer-API-Regel nicht umgehen. |
| Abmeldefrist überschritten | 400; BAD_REQUEST; Frist für die Aufhebung der Registrierung überschritten | &#x200B;1. Entwickler: die ausgewählte Instanz und den aktuellen Registrierungskontext zu bestätigen. 2. Administrator: Überprüfen Sie die Registrierungsfrist für diese Instanz und die genehmigte Schulungsrichtlinie. 3. Entwickler: Daten werden nicht geändert, und es wird nicht automatisch die gleiche abgelehnte Anfrage wiederholt. |
| LO, Instanz oder Registrierung nicht verfügbar | 400; OBJECT_DOESNT_EXIST, BAD_REQUEST oder DELETION_FAILED | &#x200B;1. Entwickler: den aktuellen Teilnehmerdatensatz neu zu ermitteln und die spezifische Antwort zu überprüfen. 2. Administrator: bestätigen Sie die Teilnehmerzuweisung und die ausgewählte Instanz. 3. Autor/Administrator: Überprüfen Sie den Lebenszyklus oder den Austausch der Schulung/Instanz. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Kein DELETE.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Verwenden Sie unterstützte Teilnehmerregistrierungen/LO-Lesevorgänge zur Bestätigung. Für den Erfolg ist kein enthaltener Graf erforderlich.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 24

**POST /enrollments/{id}/l1Feedback**

**Zweck:** Senden Sie L1-Feedback.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Erforderliches JSON:API-style-Feedback-Objekt mit den aktuellen Formularfragen und der aktuellen Punktzahl. Senden Sie keine flache Bewertung oder kein Objekt zum Registrierungsfortschritt.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID, die von GET /enrollments für den aktuellen Teilnehmer zurückgegeben wird. |
| `body` | Text | JSON-Objekt | Erforderlich | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Vorbereiten der Antworten der aktuellen Instanz

**Berechtigung:** `learner:write`. **Unterstützte LO-Typen:** Kurs und Lernprogramm. **Ziel:** die abgeschlossene teilnahmeberechtigte Registrierung des aktuellen Teilnehmers.

1. Rufen Sie die Registrierungs-ID und die LO/Instanzverknüpfung von `GET /enrollments` oder den Registrierungsdetails ab.
2. Rufen Sie `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` für genau diese Instanz ab.
3. **Administrator:** bestätigen, dass Feedback aktiviert ist und das beabsichtigte Formular zugewiesen ist. Überprüfen Sie für einen Kurs innerhalb eines Lernprogramms die entsprechenden Feedback-Einstellungen für das Programm und die Kursinstanz.
4. Der Teilnehmer muss die Abschlussprüfungen/die Erfolgsprüfungen für die Registrierung erfüllen. Senden Sie kein Formular, nur weil ein Teilnehmer den Kurs sehen kann.
5. Ersetzen Sie die Beispiel-Registrierungs-ID, die Frage-ID/den Typ, die Antwort und die Punktzahl durch die unterstützten Werte des aktuellen Formulars. Das folgende Beispiel mit einer Frage gilt nur für ein entsprechendes skaliertes Formular. Es handelt sich nicht um einen universellen Fragebogen oder eine Bewertungsformel.

### Anforderung

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

`data.id` bleibt an der Pfadregistrierung ausgerichtet. Verwenden Sie `type=feedback` und die erforderlichen `attributes.questions` und `attributes.score`. Antworten sind Strings in dieser Form. Verwenden Sie den zurückgegebenen Fragentyp, die obligatorischen und die Einstellungen für Bereich und Text. keine Fragen-IDs erfinden oder davon ausgehen, dass jedes Formular eine Zehn-Punkt-Frage verwendet.

`score` ist eine Feedbackinformation, keine Quizpunktzahl, keine Sternebewertung oder eine Anweisung, den Kurs als abgeschlossen zu markieren. Geben Sie hier keine Bewertungssterne ein.

### Antwort und Bestätigung

```http
HTTP/1.1 204 No Content
```

Der Vorgang gibt 204 ohne body zurück, trotz der generierten 200-Auflistung in der Referenz. Sie benötigen keine Feedback-Ressource oder eine JSON-Registrierungsantwort.

1. Behandeln Sie 204 als eine akzeptierte Antwort auf die Einreichung, nicht die Erlaubnis, die gleichen Antworten wiederholt zu senden.
2. **Der Administrator:** verwendet die L1-Feedbackansicht/den L1-Feedbackbericht der Schulung und wählt die gewünschte Instanz aus, um die gespeicherte Antwort bei Bedarf zu bestätigen.
3. Das Formular GET ruft Formularinformationen ab; Es handelt sich nicht um eine separate Einreichungsquittung oder eine Zusage, die gespeicherten Antworten des Teilnehmers zurückzugeben.
4. Bestätigen Sie nach einem mehrdeutigen Timeout das gespeicherte Ergebnis über den genehmigten Teilnehmer-/Admin-Arbeitsablauf, bevor Sie die POST wiederholen.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Die Registrierung gehört einem anderen Teilnehmer | 401; UNAUTHORIZED_ACCESS | &#x200B;1. Entwickler: die unter dem aktuellen Teilnehmer-Token erkannte Registrierung verwenden. 2. Integrations-Admin: bestätigen Sie den Token-Benutzerkontext, wenn der beabsichtigte Teilnehmer unterschiedlich ist. 3. Administrator: Keine Katalogeinstellung überschreibt den Besitz einer Feedbackübermittlung. |
| Nicht registriert, nicht abgeschlossen oder Feedback nicht zutreffend | 400; BAD_REQUEST | &#x200B;1. Entwickler: Registrierungsstatus lesen, Abschluss/Bestehen und Instanzverknüpfung. 2. Administrator: Überprüfen Sie den Teilnehmer unter diesem Kurs/Programm und der ausgewählten Instanz. 3. Administrator: Überprüfen Sie die Programm-/Kursfeedback-Regeln, bei denen der Kurs zu einem Lernprogramm gehört. |
| Feedback deaktiviert oder Formular nicht verfügbar | 400; BAD_REQUEST oder OBJECT_DOESNT_EXIST | &#x200B;1. Entwickler: Aktuelles Formular erneut für dieselbe Instanz mit einer GET versehen. 2. Administrator: das Feedbackformular für die zugewiesene Instanz in der entsprechenden Feedback-Benutzeroberfläche aktivieren/überprüfen. 3. Entwickler: den Antwortkörper anhand dieses Formulars neu aufbauen; Fragen nicht erfinden. |
| Ungültige Antworten oder bereits gegebenes Feedback | 400; Eingabe/Feedback-Diagnose | &#x200B;1. Entwickler: Sie behalten die exakte Antwort bei und vergleichen Fragen-IDs/Typen, erforderliche Antworten und die angegebene Punktzahl mit dem aktuellen Formular. 2. Administrator: die gespeicherte Antwort/das gespeicherte Formular für die Instanz vor einem erneuten Versuch überprüfen. 3. Entwickler: Sie müssen im Textkörper kein obligatorisches Flag ändern, um den konfigurierten Fragebogen zu umgehen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht bei Übermittlung. Das aktuelle Formular wird separat abgerufen. der Erfolgskörper der POST ist leer.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 25

**PATCH /enrollments/{id}/rate**

**Zweck:** Senden Sie eine Sternebewertung.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:write` | 10 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Erforderliches flaches JSON-Objekt mit einer Ganzzahl von 1 bis 5.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID, die von GET /enrollments für den aktuellen Teilnehmer zurückgegeben wird. |
| `body` | Text | JSON-Objekt | Erforderlich | Nicht veröffentlicht | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Bewerten eines Kurses oder eines Lernprogramms

**Berechtigung:** `learner:write`. Der Teilnehmer muss eine gültige Registrierung für einen Kurs oder ein Lernprogramm besitzen. Der Abschluss ist nicht erforderlich, um lediglich eine Sternebewertung abzugeben. **Admin** bestätigt, dass die entsprechende Bewertungseinstellung für die Teilnehmererfahrung aktiviert ist.

Rufen Sie die Registrierungs-ID aus der Teilnehmerregistrierungsliste/den Details ab. Ersetze sie unten und wähle eine Ganzzahl von 1 bis 5.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "rating": 4
}
```

Ein flaches Objekt verwenden: kein `data`-, `attributes`- oder `type`-Wrapper. Ein Bruchwert, eine Zeichenfolge oder ein Wert außerhalb von 1 bis 5 ist keine unterstützte Bewertung. Zertifizierungs- und Arbeitshilfebewertungen werden von diesem Vorgang nicht unterstützt.

### Antwort und Bestätigung

```json
{}
```

Ein leeres Objekt kann ein erfolgreiches Ergebnis sein. Wenn `awardedPoints` zurückgegeben wird, werden Punkte aus dieser Aktion beschrieben. nicht davon ausgehen, dass jede Bewertung Punkte verleiht oder eine Registrierungsressource zurückgibt.

1. Rufen Sie die Teilnehmerregistrierung ab, und überprüfen Sie `attributes.rating`, wenn es unter der Bewertungseinstellung zurückgegeben wird.
2. Lesen Sie die zurückgegebene Gesamtbewertung des LO separat, wenn die Anwendung Durchschnittswerte/Zählungen anzeigt. eine Teilnehmerbewertung und ein LO-Durchschnitt sind unterschiedliche Werte.
3. Der Teilnehmer kann über den unterstützten Arbeitsablauf eine aktualisierte Bewertung senden; nicht mehrere Änderungen als Zeitüberschreitungs-Wiederholungs-Strategie veröffentlichen, ohne das aktuelle Ergebnis zu lesen.
4. **Administrator:** überprüfen die Kontobewertungseinstellung, wenn die Teilnehmer-Benutzeroberfläche keine Bewertungen anzeigt. Ändern Sie die L1-Feedbackeinstellungen nicht, um eine Sternbewertungsanforderung zu reparieren.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falsche LO-Art, ungültiger Eigentümer oder ungültige Registrierung | 400; INCORRECT_FIELD_VALUE oder USER_MISMATCH | &#x200B;1. Entwickler: verwenden Sie die aktuelle Registrierungs-ID des Teilnehmerkurses/Programms, keine LO-ID oder einen anderen Teilnehmerdatensatz. 2. Administrator: Überprüfen Sie die beabsichtigte Teilnehmer-/Instanzzuweisung, wenn die Registrierung fehlt. 3. Integrations-Admin: Überprüfen Sie den Token-Benutzerkontext, wenn der falsche Teilnehmer autorisiert ist. |
| Fehlende, Nicht-Ganzzahl- oder Nicht-Reichweite-Einstufung | 400; INCORRECT_FIELD_VALUE oder Eingangsdiagnose | &#x200B;1. Entwickler: Senden Sie ein flaches JSON-Objekt mit einer Ganzzahl von 1 bis 5. 2. Entwickler: senden Sie keine Null, eine zitierte Zahl, einen Bruch oder einen L1-Punkttext. 3. Administrator: keine Änderung der Benutzeroberfläche behebt JSON-Form oder numerischen Bereich. |
| Bewertung wird nach erfolgreicher Anforderung nicht angezeigt | Problem mit der Präsentation oder dem Antwortfeld, nicht automatischer Fehler bei der Anforderung | &#x200B;1. Entwickler: die Registrierung lesen und individuelle Bewertungen von LO-Aggregatwerten unterscheiden. 2. Administrator: Überprüfen Sie die Sternbewertungs-Einstellung des Kontos. 3. Entwickler: keine zuerkannten Punkte beanspruchen oder ein gefertigtes Aggregat anzeigen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Verwenden Sie Registrierungs- und LO-GETs, um einzelne und aggregierte Bewertungsdaten zu überprüfen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 26

**GET /enrollments/{id}/waitlistPosition**

**Zweck:** Abrufen einer Wartelistenposition.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | `learner:read` | 15 U/min |
| Administration | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Erforderlich | Nicht veröffentlicht | Registrierungs-ID, die von GET /enrollments für den aktuellen Teilnehmer zurückgegeben wird. |

### Position der Kursregistrierung anfordern

Rufen Sie die Kursregistrierungs-ID des aktuellen Teilnehmers von `GET /enrollments` oder Details ab. Inspect den Status beim Anzeigen einer Kurs-Warteliste die Kurs- oder Instanz-ID nicht ersetzen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

Der Textkörper ist ein numerischer Rohtext, nicht `data`, eine Registrierung oder ein JSON:API-Objekt. Der Beispielwert ist illustrativ. keine Warteschlangenbewegung oder eine garantierte Registrierungszeit von einer Position ableiten.

### -1 als nicht schlüssige Suche behandeln

Validierungs-, Eigentums- und Suchfehler innerhalb dieses Workflows können `-1` mit HTTP 200 zurückgeben. Beschriften Sie nicht alle `-1` als nicht auf der Warteliste, keine wartenden Benutzer oder als bestätigte gültige Registrierung. Behalten Sie es als nicht verfügbare/nicht schlüssige Position bei, bis der richtige Registrierungskontext bestätigt wurde.

1. **Entwickler:** ruft die Teilnehmerregistrierung erneut ab, bestätigt den Anrufer und vergleicht die LO/Instanzverknüpfung.
2. **Administrator:** überprüfen **Kurse > ausgewählter Kurs > Warteliste** und die ausgewählte Instanz/den ausgewählten Teilnehmer, wenn ein Wartelistenergebnis untersucht werden muss.
3. **Administrator:** Überprüfen Sie den aktuellen Registrierungs-/Wartestatus und die Konfiguration von Instanzensitz/Warteliste.
4. **Entwickler:** behält eine nicht eindeutige Position im Gegensatz zu einer bestätigten numerischen Warteschlangenposition bei. Ersetzen Sie niemals Null oder einen gefälschten erfolgreichen Datensatz.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Raw -1 oder ein unerwarteter leerer/nicht numerischer Textkörper | 200 ist möglicherweise noch nicht schlüssig; Fehler bei der Suche/Validierung | &#x200B;1. Entwickler: Verwenden Sie die exakte aktuelle Registrierungs-ID des Teilnehmers und analysieren Sie den Text als dokumentiertes numerisches Ergebnis. 2. Administrator: Überprüfen Sie den Teilnehmer und die ausgewählte Kursinstanz in der Warteliste/in den Teilnehmern. 3. Entwickler: eine nicht verfügbare Position anzeigen, wenn diese nicht bestätigt werden kann; keine Warteliste ableiten. |
| Authentifizierungsfehler | 401 oder Autorisierungsdiagnose | &#x200B;1. Entwickler: den Token und den regionalen Veranstalter bestätigen. 2. Integrations-Admin: Überprüfen Sie die Teilnehmer-Leseberechtigung und den autorisierten Benutzer. 3. Administrator: Keine Schulungseinstellung behebt ein ungültiges oder abgelaufenes Token. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; eine Positionssuche.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Verwenden Sie die Details der Teilnehmerregistrierung separat für den Registrierungsstatus und die Beziehungen.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 27

**GET /users/{id}/enrollments**

**Zweck:** Listen Sie die Registrierungen für einen vom Administrator ausgewählten Teilnehmer auf.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |
| Administration | `admin:read` | 500 rph |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Optional | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `id` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Wählen Sie die Benutzer-ID eines Teilnehmers aus einem Ergebnis für autorisierte GET /users aus. keine Registrierungs-ID. |
| `page[cursor]` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Optional | Fortsetzung, die von der vorherigen Anforderung zurückgegeben wurde. bei der ersten Anforderung weglassen; Rolle, Filter, Sortierung zu behalten und unverändert einzubeziehen. |
| `page[limit]` | Abfrage | Ganzzahl | Nicht veröffentlicht | Optional. Standard `10` | Seitengröße: default 10; max. 10 mit einer nicht-leeren Include-Angabe und 100 ohne Include-Angabe. Verwenden Sie 10 in Beispielen. |
| `filter.loTypes` | Abfrage | Durch Kommas getrennte Zeichenfolgen | Nicht veröffentlicht | Optional. Standard `"course"`; zulässig: 1, 2, 3, 4`course`&#x200B;`learningProgram`&#x200B;`jobAid`&#x200B;`certification` | Wählen Sie den Filter basierend auf dem Typ des Lernobjekts aus. |
| `filter.states` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Optional. zulässig: `active` | Wählen Sie Aktiv , um nur aktive Registrierungen zu erhalten |
| `sort` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Optional. Standard `"dateEnrolled"`; zulässig: 1, 2`dateEnrolled`&#x200B;`-dateEnrolled` | Wählen Sie die Sortierung aus, die auf die Ergebnisse angewendet werden soll. Die Sortierung auf der Grundlage der Empfehlungsbewertung gilt nur für LOs mit PRL-Aktivierung. |

### Zielteilnehmer auswählen

Verwenden Sie `admin:read` und eine Benutzer-ID, die von einer autorisierten `GET /users`-Anforderung zurückgegeben wird. Die Zielbenutzer-ID ist keine Kurs-, E-Mail- oder Registrierungs-ID. Teilnehmertoken erhalten keinen Zugriff auf diesen Pfad, indem sie ihre eigene Benutzer-ID ersetzen.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Der standardmäßige LO-Typ ist `course`. Um andere unterstützte Typen anzufordern, legen Sie den Filter absichtlich fest:

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Die Administratorliste veröffentlicht weniger Abfragefilter als die Teilnehmerliste. Kopieren Sie die Steuerelemente für Frist, Abschluss und Hierarchie der Teilnehmer nicht in dieses Feld. `filter.states=active` betrifft aktive Kursregistrierungen; behandeln Sie es nicht als einen freien generischen Statusfilter für alle LO-Typen.

Bei Kursen mit mehreren Registrierungen gibt die normale Administratorliste die primären Registrierungen zurück. Es handelt sich nicht um einen vollständigen Export für mehrere Registrierungen. Bewahren Sie Registrierungs-IDs aus Zuweisungsaktionen auf, und verwenden Sie den Endpunkt &quot;Administrator enrollment-detail&quot;, um eine bestimmte zusätzliche Registrierung auszuwerten.

### Ergänzende Lerninhalte.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lösen Sie die Verknüpfung `learningObject` und `loInstance` der Zielregistrierung nach Typ und ID auf. Ein konfiguriertes Instanzabzeichen weist nicht nach, dass der Zielteilnehmer es verdient hat; Überprüfen eines tatsächlichen `learnerBadge`-Datensatzes, wenn eine Prämie benötigt wird.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Authentifizierungs- oder Rollenfehler | 401 oder Autorisierungsdiagnose | &#x200B;1. Entwickler: Verwenden Sie ein Admin-Kontext-Token für diesen Pfad. 2. Integrations-Admin: Überprüfen Sie die Admin-Region für die Leseberechtigung und das Konto in &quot;Anwendungen&quot;. 3. Administrator: bestätigen, dass die Integration für das Zielkonto autorisiert ist; Der Autor kann OAuth-Zuwendungen nicht ändern. |
| Ungültiger Filter, ungültige Seitengröße, ungültiger Cursor oder ungültiger Einschluss | 400; Eingabe, PAGE_LIMIT_OVER_MAX oder Modellpfaddiagnose | &#x200B;1. Entwickler: Verwenden Sie nur den Parametersatz Administrator und die Seitengröße 10 für Includes. 2. Entwickler: eine neue erste Seite zu starten, nachdem der Zielteilnehmer geändert, Filter oder Include geändert wurde. 3. Administrator: Keine Schulungseinstellung behebt eine ungültige Abfrage oder einen ungültigen Beziehungsnamen. |
| Keine erwartete Registrierung für das Ergebnis | 200; keine übereinstimmende zurückgegebene Registrierung | &#x200B;1. Entwickler: Überprüfen Sie die genauen Zielbenutzer-, Konto- und LO-Typen und geben Sie die Fortsetzung zurück. 2. Administrator: Überprüfen Sie den Zielteilnehmer und die ausgewählte Schulung/Instanz unter &quot;Teilnehmer&quot;. 3. Autor/Administrator: den Lebenszyklus und den tatsächlichen Zuweisungskontext zu überprüfen; nicht zu dem Schluss, dass der Teilnehmer keinen Lernverlauf von einer nur dem Kurs unterliegenden ersten Seite hat. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Cursor. Lassen Sie zuerst Seite[Cursor] aus und behalten Sie beim Fortfahren den gleichen Zielteilnehmer, die gleichen LO-Typen, Filter, Sortier- und Einschlusswerte bei.
- **Sortierung:** dateEnrolled per default or -dateEnrolled. DueDate für Teilnehmer ist hier keine veröffentlichte Sortierung.
- **Einschließen:** Nur Administrator. Beginnen Sie mit learningObject, und wählen Sie loInstance.badge. Verwenden Sie eine exakte Registrierungsverknüpfung anstelle einer LO-Standardinstanz.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 28

**POST /users/{id}/enrollments**

**Zweck:** Registrieren Sie einen Teilnehmer als Administrator.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |
| Administration | `admin:write` | Keine veröffentlichte Rate pro Vorgang |

**Anforderungstext:** **Kein Text.** Geben Sie einen Zielbenutzer im Pfad an und geben Sie loId, loInstanceId und die absichtliche Auswahl der Mehrfacheinschreibung für Kurse in Abfrageparametern an.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Wählen Sie die Benutzer-ID eines Teilnehmers aus einem Ergebnis für autorisierte GET /users aus. keine Registrierungs-ID. |
| `loId` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Öffentliche LO-ID von GET /learningObjects. Siehe die unterstützten LO-Typen und Voraussetzungen unten. |
| `loInstanceId` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Instanz-ID aus LO-Detail mit include=instances. Wählen Sie eine Instanz desselben LO aus. |
| `allowMultiEnrollment` | Abfrage | boolesch | Nicht veröffentlicht | Optional. Standard `false` | Auswahl zwischen mehreren Kursregistrierungen; default false wenn ausgelassen. Fügen Sie es explizit hinzu. Die Kurs- oder Kontorichtlinie wird nicht außer Kraft gesetzt. |

### Vorbereiten einer Administratorzuweisung

**Berechtigung:** `admin:write`. **Haupttext:** keiner. Dies ist abfragegeschützt, auch wenn ein Lernprogramm flexibel ist. senden Sie hier nicht die `enroll`-Auswahlzuordnung des Teilnehmers.

1. Rufen Sie die Zielbenutzer-ID aus der Suche nach autorisierten Administratorbenutzern ab.
2. Rufen Sie die LO-ID und ihre Instanz-IDs mit Administrator-LO/Detail-Anforderungen ab. Wählen Sie die beabsichtigte Schulung und Instanz aus, keine Registrierungs-ID oder vermutete Standardeinstellung.
3. **Administrator:** überprüft den Zielteilnehmer, die Zuweisungsrichtlinie, die beabsichtigte Instanz, die Fristen und die Kapazität. **Autor** bestätigt veröffentlichten Inhalt und relevante Voraussetzungen/Modulkonfiguration.
4. Überprüfen Sie, ob eine vorhandene Registrierung vor einer neuen Aufgabe vorliegt.
5. Wählen Sie `allowMultiEnrollment` explizit für einen Kurs aus. Der Standardwert ist false, wenn er nicht angegeben wird, obwohl der Verweis das erforderliche Feld markiert. Es setzt die Konto-/Kursrichtlinie nicht außer Kraft und ist keine allgemeine Regel für jede LO-Art. Um eine Registrierung in einer zweiten Instanz für einen Teilnehmer hinzuzufügen, der bereits über eine primäre Registrierung in einer anderen Instanz verfügt, senden Sie `allowMultiEnrollment=true`; mit dem Standardwert `false`, dass die Anforderung abgelehnt wird. Siehe [Mehrfacheinschreibung](#multi-enrollment).

### Anfrage: keine Leiche

Alle drei IDs ersetzen. Lassen Sie den Körper leer.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Erläuternde Antwort

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Eine gültige bestehende Kursregistrierung kann zurückgegeben werden. HTTP 200 allein weist nicht nach, dass eine neue Aufgabe erstellt wurde, dass eine neue Mehrfachregistrierung stattgefunden hat oder dass der Teilnehmerfortschritt zurückgesetzt wurde. Behalten Sie die zurückgegebene Registrierungs-ID bei.

### Ergebnis bestätigen

1. Lesen Sie &quot;`GET /users/{id}/enrollments/{enrollmentId}`&quot; mithilfe des Zielbenutzers und geben Sie die Registrierungs-ID zurück.
2. Inspect `state`, `learningObject` und `loInstance`. Die Liste der normalen Administratoren gibt die primären Kursregistrierungen zurück. Vergleichen Sie zusätzliche Zuweisungen mit den beibehaltenen Registrierungs-IDs und dem Detailendpunkt.
3. **Administrator:** Überprüfen Sie den Teilnehmer und die ausgewählte Instanz auf der Teilnehmerseite der Schulung.
4. Lesen Sie nach einem Timeout, bevor Sie die POST wiederholen. Lassen Sie das Aktionsjournal von der Annahme getrennt, dass 200 eine neu erstellte Aktion bedeutet.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Falsche Zielbenutzer-, LO- oder Instanzwerte | 400; Eingabe-/Registrierungsdiagnose | &#x200B;1. Entwickler: erkennt alle IDs im Administratorkonto erneut und verwendet eine Instanz desselben LO. 2. Administrator: den gewünschten Teilnehmer und die zugewiesene Schulung/Instanzzuweisung auswerten. 3. Autor: Inhalte/Lebenszyklus bestätigen, wenn die ausgewählte Schulung nicht verfügbar ist. |
| Registrierungsrichtlinie, Zuweisung von Instanzstatus oder Kapazitätsblöcken | 400; spezifische Registrierungsdiagnose | &#x200B;1. Entwickler: behalten und lesen Sie die vollständige bereinigte Antwort. 2. Administrator: Überprüfen Sie die Instanz, den Teilnehmer, die Einstellungen für Lizenz/Frist und die Zuweisungsrichtlinie. 3. Autor/Administrator: veröffentlichte Inhalte und geltende Voraussetzungen vor einer korrigierten Anforderung zu bestätigen. |
| Es wird keine zusätzliche Registrierung erstellt | 400; CREATION_FAILED mit `errorId` ERROR_LEARNER_ALREADY_ENROLLED, ERROR_CRS_DOESNT_SUPPORT_ME oder ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. Entwickler: Lesen Sie &quot;`errorId`&quot; und &quot;`source.info`&quot;, und listen Sie dann die Registrierungen des Zielbenutzers auf. 2. Entwickler: `allowMultiEnrollment=true` nur senden, wenn eine zusätzliche Registrierung vorgesehen ist; Der Standardwert ist `false`. 3. Administrator: Überprüfen Sie die Einstellungen für mehrere Registrierungen für Kurse und Konten sowie den Status der primären Registrierung. Siehe [Fehler bei mehreren Registrierungen](#multi-enrollment-errors). |
| Mehrdeutiges Ergebnis oder wiederholte Zuweisung | Möglicherweise ist bereits eine zurückgegebene Registrierung vorhanden | &#x200B;1. Entwickler: GET/Liste der Zielbenutzerregistrierungen vor einer anderen POST. 2. Administrator: bestätigen Sie die beabsichtigte Instanz und ob mehrere Registrierungen für den Kurs konfiguriert sind. 3. Entwickler: leiten nicht von einer neuen Aufgabe oder einer Fortschrittszurücksetzung ab, die ausschließlich auf einen erfolgreichen Status zurückzuführen ist. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine bei POST. Bestätigen Sie eine zusätzliche Zuweisung mit der zurückgegebenen Registrierungs-ID. Die normale Administratorliste ist kein vollständiges Inventar mit mehreren Registrierungen.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht bei Erstellung veröffentlicht. Lesen Sie die zurückgegebene Registrierung anschließend über den Administrator-Detailendpunkt.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 29

**GET /users/{id}/enrollments/{enrollmentId}**

**Zweck:** Rufen Sie eine vom Administrator ausgewählte Registrierung ab.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |
| Administration | `admin:read` | 500 rph |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `include` | Abfrage | Zeichenfolge | Nicht veröffentlicht | Optional | Pfade für verwandte Ressourcen. Verwenden Sie die rollenspezifischen Pfade in diesem Endpunkt und in Abschnitt 5. |
| `id` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Wählen Sie die Benutzer-ID eines Teilnehmers aus einem Ergebnis für autorisierte GET /users aus. keine Registrierungs-ID. |
| `enrollmentId` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Registrierungs-ID zurückgegeben. Bei Administratorpfaden muss der Zielteilnehmer in der URL identifiziert werden. |

### Abrufen der Registrierung des Zielteilnehmers

Verwenden Sie die Benutzer-ID aus der Suche nach einem autorisierten Administrator-Benutzer und eine Registrierungs-ID, die von der Registrierungsliste dieses Benutzers zurückgegeben wird. Halten Sie die Konsistenz von Benutzer und Registrierungseigentümer aufrecht. Eine Ressourcen-ID ist keine kontenübergreifende Leseberechtigung.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Die Antwort ist `learningObjectInstanceEnrollment`, keine LO- oder Instanzdefinition. Lesen Sie die Verknüpfung `learningObject` und `loInstance` der aktuellen Aufgabe, den Status, die Datumsangaben und die entsprechenden Felder. Ersetzen Sie nicht die Registrierung des Administrationstokenbesitzers oder die Standardinstanz des LO.

### Die zugewiesene Instanz erweitern

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lösen Sie `data.relationships.loInstance.data` auf den enthaltenen `learningObjectInstance`-Datensatz auf. `badge` für die Konfiguration folgen, keine erworbenen Anmeldeinformationen. Die veröffentlichten verwandten Felder des Modells beschreiben die verfügbaren Ressourcenformen. Die Datenverfügbarkeit folgt weiterhin den jeweiligen Registrierungs- und Kontoberechtigungen.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| USER_MISMATCH-Diagnose | 400; USER_MISMATCH, wenn zurückgegeben | &#x200B;1. Entwickler: die Benutzer-ID verwenden, deren Registrierungsliste die Registrierungs-ID zurückgegeben hat. 2. Administrator: Überprüfen Sie diesen Teilnehmer und die ausgewählte Schulung/Instanz, anstatt den Tokenbesitzer zu überprüfen. 3. Entwickler: Pfad und Eigentümer konsistent zu halten; Verwenden Sie keine Nichtübereinstimmung als Discovery-Mechanismus. |
| Falsche Identifizierungen, fehlende oder unbrauchbare Daten | 400-Eingangsdiagnose oder keine verwendbaren Ressourcendaten | &#x200B;1. Entwickler: von der Zielbenutzerregistrierungsliste starten und die zurückgegebene ID beibehalten. 2. Administrator: die aktuelle Zuweisung und die Instanz/den Lebenszyklus bestätigen. 3. Entwickler: Prüfen Sie Status, Daten und Diagnosen, anstatt eine universelle 404 zu benötigen oder eine leere Anmeldung zu erstellen. |
| Ungültige Include- oder übermäßige Include-Tiefe | 400; Modellpfaddiagnose | &#x200B;1. Entwickler: mit loInstance beginnen und dann nach Bedarf auf loInstance.badge erweitern. 2. Entwickler: Beziehungsnamen und höchstens sieben Segmente pro Pfad verwenden. 3. Administrator: Überprüfen Sie die relevante Badge-/Instanzkonfiguration erst, nachdem der Pfad gültig ist. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Keine; Einzelregistrierung.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nur Administrator. &quot;Clean read&quot;, &quot;loInstance&quot; und &quot;loInstance.badge&quot; werden angezeigt. Verwenden Sie die Zielregistrierungsbeziehungen, nicht eine generische primäre Registrierung des Teilnehmers.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 30

**PATCH /users/{id}/enrollments/{enrollmentId}**

**Zweck:** Aktualisieren Sie das Enddatum des Kursinhaltszugriffs.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |
| Administration | `admin:write` | Keine veröffentlichte Rate pro Vorgang |

**Anforderungstext:** Erforderliches JSON:API-style-Kursregistrierungsobjekt mit übereinstimmender data.id und attributes.lastAccessDate.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Wählen Sie die Benutzer-ID eines Teilnehmers aus einem Ergebnis für autorisierte GET /users aus. keine Registrierungs-ID. |
| `enrollmentId` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Registrierungs-ID zurückgegeben. Bei Administratorpfaden muss der Zielteilnehmer in der URL identifiziert werden. |
| `body` | Text | JSON-Objekt | Nicht veröffentlicht | Erforderlich | JSON-Körper wird unten separat beschrieben. Eine Antwortfeldliste ist keine zulässige Schreibliste. |

### Nur das Enddatum des Kursinhaltszugriffs aktualisieren

**Berechtigung:** `admin:write`. **Unterstützter LO-Typ:** Kurs. Das öffentliche Feld &quot;`lastAccessDate`&quot; ist das **-Enddatum für den Inhaltszugriff** und nicht die letzte Aktivitätszeit des Teilnehmers. Bei dieser Aktion handelt es sich nicht um eine allgemeine PATCH zum Fortschritt, zur Punktzahl, zum Status, zum Fristablauf oder zum Wechseln der Instanz.

1. Rufen Sie die Zielbenutzer-ID aus der Administratorbenutzererkennung und die Kursregistrierungs-ID aus der Registrierungsliste/den Details dieses Benutzers ab.
2. Lesen Sie die aktuelle Registrierung und überprüfen Sie ihren Kurs und ihre Instanz.
3. **Administrator:** bestätigt den genehmigten Zeitraum für den Inhaltszugriff für diesen Teilnehmer/diese Kursinstanz. **Der Autor** ändert keine Anwendungsberechtigungen oder verwendet diese API zum Umgehen der Richtlinie.
4. Ersetzen Sie die Benutzer-/Registrierungs-IDs und den Beispiel-Zeitstempel. Halten Sie `data.id` genau gleich der Pfadregistrierungs-ID.
5. Verwenden Sie einen gültigen ISO-8601-Zeitstempel spätestens `2038-01-19T03:14:07.000Z`. Überprüfen Sie das Datum lokal vor dem Senden.

### Anforderung

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Beispielanforderungstext (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

Fügen Sie nicht `progressPercent`, `score`, `hasPassed`, `state`, `completionDeadline` oder andere Felder hinzu, die eine Fortschrittsaktualisierung erwarten. Andere analysierte Felder können nicht einfach deshalb geschrieben werden, weil sie in GET oder in einem allgemeinen Modellbeispiel angezeigt werden.

### Antwort und Bestätigung

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. GET der gleichen vom Administrator ausgewählten Registrierung nach dem PATCH.
2. Vergleichen Sie die zurückgegebenen `attributes.lastAccessDate` mit dem Enddatum des beabsichtigten Zugriffs.
3. Vergewissern Sie sich, dass die Zielbenutzer-/Kurs-/Instanzverknüpfung weiterhin die beabsichtigte Aufgabe ist. Interpretieren Sie den Schreibvorgang nicht als Abschluss, Bewertung oder als einen Instanzschalter.
4. **Administrator:** überprüfen Sie die Teilnehmerzuweisungs-/Inhaltszugriffsrichtlinie, wenn das resultierende Zugriffsverhalten untersucht werden muss.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Körper/ID/Datum fehlt oder ist fehlerhaft | 400; Feld-/Eingangsdiagnose; lastAccessDate kann nicht leer gelassen werden, wenn zutreffend | &#x200B;1. Entwickler: send data.id, den richtigen Registrierungstyp und ein nicht leeres ISO-8601 lastAccessDate. 2. Entwickler: Einheitliche Text- und Pfad-IDs und gleiche Werte für den Zielbenutzer. 3. Administrator: Keine UI-Änderung repariert fehlerhaftes JSON oder ein fehlendes Datum. |
| Das Zugriffsdatum liegt außerhalb der unterstützten Grenze | 400; BAD_REQUEST; Überprüfen Sie lastAccessDate. | &#x200B;1. Entwickler: Verwenden Sie einen gültigen Zeitstempel bei oder vor 2038-01-19T03:14:07.000Z. 2. Administrator: die beabsichtigte erlaubte Zugriffszeit zu vereinbaren, anstatt einen willkürlichen, weit in die Zukunft reichenden Wert zu ersetzen. 3. Entwickler: das Feld nach einer korrigierten Anforderung zurücklesen. |
| Registrierung ohne Kurse | 400; BAD_REQUEST; learningProgram-, Zertifizierungs- und jobAid-Registrierungsaktualisierungen sind hier nicht zulässig. | &#x200B;1. Entwickler: die LO-Art aus der Zielregistrierung bestätigen. 2. Administrator: Verwenden Sie den entsprechenden unterstützten Produktarbeitsablauf für diesen Schulungstyp. 3. Entwickler: Sie dürfen das Präfix nicht ändern oder ein Kursbeispiel für einen anderen LO-Typ wiederverwenden. |
| Zielbenutzer stimmt nicht mit Registrierungseigentümer überein | 400; USER_MISMATCH | &#x200B;1. Entwickler: die Registrierung über die Liste/das Detail des gewünschten Benutzers abrufen. 2. Administrator: bestätigen Sie die Teilnehmerzuweisung. 3. Entwickler: URL-Benutzer, Registrierungs-ID und Body ID immer auf einer Linie ausgerichtet, bevor Sie es erneut versuchen. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Ohne.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht auf dem PATCH veröffentlicht. Überprüfen Sie das Enddatum des Zugriffs mithilfe der GET für die Administratorregistrierung.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Endpunkt 31

**DELETE /users/{id}/enrollments/{enrollmentId}**

**Zweck:** Registrierung eines Teilnehmers als Administrator aufheben.

### Verfügbarkeit und Preis

| Kontext | Verfügbarkeit und OAuth-Zuschuss | Veröffentlichungsrate |
| --- | --- | --- |
| Teilnehmer | Nicht unterstützt für diesen Vorgang | Nicht zutreffend |
| Administration | `admin:write` | Keine veröffentlichte Rate pro Vorgang |

**Anforderungstext:** Keine. Dieser Vorgang hat keinen JSON-Anforderungstext.

### Parameter

| Parameter | Standort | Typ | Teilnehmer | Administration | Bedeutung |
| --- | --- | --- | --- | --- | --- |
| `id` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Wählen Sie die Benutzer-ID eines Teilnehmers aus einem Ergebnis für autorisierte GET /users aus. keine Registrierungs-ID. |
| `enrollmentId` | Pfad | Zeichenfolge | Nicht veröffentlicht | Erforderlich | Registrierungs-ID zurückgegeben. Bei Administratorpfaden muss der Zielteilnehmer in der URL identifiziert werden. |

### Von einem Administrator ausgewählte Registrierung entfernen

**Berechtigung:** `admin:write`. **Haupttext:** keiner. Abrufen der Benutzer- und Registrierungs-IDs aus der Suche nach einem autorisierten Administrator ihre Beziehung vor dem Entfernen zu bestätigen.

1. Lesen Sie die Zielregistrierung und ihren Kurs/das Programm/die Zertifizierung, die ausgewählte Instanz und den aktuellen Status.
2. **Administrator:** bestätigt die genehmigte Entfernungsanforderung und den gewünschten Teilnehmer auf der Teilnehmerseite der Schulung.
3. Senden Sie dieses DELETE nur für eine unterstützte Schulungsregistrierung. Die Registrierung der Administrator-Arbeitshilfe wird durch diesen Vorgang abgelehnt.
4. Führen Sie eine Aufzeichnung des beabsichtigten Benutzers/der beabsichtigten Registrierung durch und lesen Sie das Ergebnis, bevor Sie entscheiden, ob eine Zeitüberschreitungsanforderung wiederholt werden soll.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Es wird keine JSON-Stelle auf Anfrage oder eine erfolgreiche Antwort benötigt. Nehmen Sie nicht 204 an, nur weil ein anderes ALM-DELETE es verwendet. Durch diese Aktion werden weder das Teilnehmerkonto noch die Schulungsdefinition gelöscht.

### Ergebnis bestätigen

1. Lesen/listen Sie die Registrierungen dieses Benutzers für den entsprechenden LO-Typ auf und überprüfen Sie den zurückgegebenen Status/die zurückgegebenen Daten und die Diagnose.
2. **Administrator:** überprüfen die Teilnehmerseite der ausgewählten Schulung und die beabsichtigte Instanz.
3. die Behandlung fehlender Details, historischer Daten und eines fehlgeschlagenen Lesevorgangs ist unterschiedlich; nicht für jede Ausbildungsart einen universellen Fehlrekordstatus benötigen.
4. Eine Aktion zum Entfernen einer Arbeitshilfe an einem anderen Ort durch einen Teilnehmer ist kein Beweis dafür, dass ein Admin-Token eine Arbeitshilfe hier entfernen kann.

### Fehler und Prüfungen

| Bedingung | HTTP und Diagnose | Fehlerbehebung nach Bestellung |
| --- | --- | --- |
| Nicht übereinstimmender Zielbenutzer/Registrierung | 400; USER_MISMATCH | &#x200B;1. Entwickler: die Registrierung über diese Zielbenutzerliste abzurufen und den Pfadbenutzer konsistent zu halten. 2. Administrator: Überprüfen Sie die beabsichtigte Teilnehmerzuweisung, nicht den Eigentümer des Integrationstokens. 3. Entwickler: die Identifizierungen vor einem anderen DELETE zu korrigieren. |
| Ziel für Arbeitshilfe | 400; BAD_REQUEST; Die Registrierung der Administrator-Arbeitshilfe wurde abgelehnt | &#x200B;1. Entwickler: senden keine jobAid-Registrierung an diesen Administratorvorgang. 2. Administrator: den entsprechenden unterstützten Arbeitsablauf für Arbeitshilfen zu verwenden; den Inhalt nicht löschen, um die Aufhebung der Registrierung zu simulieren. 3. Entwickler: Kopieren Sie die Semantik der Arbeitshilfe für Teilnehmer nicht in den Administrator. |
| Die Registrierung oder Richtlinie verhindert das Entfernen | 400; spezifische Abmelde-/Eingabediagnose | &#x200B;1. Entwickler: behält die vollständige bereinigte Antwort bei und liest die aktuelle Zielzuweisung. 2. Administrator: den Teilnehmer, die Schulungsinstanz und die genehmigte Entfernungsrichtlinie überprüfen. 3. Autor/Administrator: den Lebenszyklus bestätigen, wenn die Schulung/Instanz ersetzt oder eingestellt wurde; versuchen Sie es nicht blind. |

### Sortieren und Einschließen von Seitenumbrüchen

- **Seitenumbruch:** Kein DELETE.
- **Sortieren:** Es wurde kein Sortierparameter veröffentlicht. fügen Sie keinen hinzu.
- **Einschließen:** Nicht veröffentlicht. Verwenden Sie unterstützte Lesezugriffe für die Administratorregistrierung zur Bestätigung. Es ist kein integrierter Response-Graf erforderlich.

### Häufige Anfrageprüfungen

Verwenden Sie für Authentifizierungs- oder Berechtigungsfehler [Zugriff und Token](#error-access). Verwenden Sie für fehlerhafte IDs, Parameter oder JSON [Anforderungsformat](#error-format). Verwenden Sie für einen Einschluss- oder Paging-Fehler [Einschließen und Paging](#error-include). In diesen Abschnitten zur Fehlerbehebung werden der Entwickler und die anwendbaren Prüfungen für Integrations-Admin, Admin oder Autor identifiziert. Versuchen Sie keine unveränderte fehlerhafte Anforderung erneut.

## Mehrfachregistrierung

Mit einem Kurs kann ein Teilnehmer zur gleichen Zeit Registrierungen für mehr als eine seiner Instanzen halten. In diesem Abschnitt wird das Verhalten dieser Registrierungen bei allen Vorgängen in diesem Handbuch beschrieben. Sie gilt nur für Kurse. Durch Lernprogramme, Zertifizierungen und Arbeitshilfen werden keine zusätzlichen Registrierungen erstellt.

### Nutzungsbedingungen und Einstellungen

| Begriff | Bedeutung |
| --- | --- |
| Primärregistrierung | Die erste Registrierung des Teilnehmers für einen Kurs. Ein Teilnehmer hat höchstens eine primäre Registrierung pro Kurs. Die Standardregistrierungslisten für Teilnehmer und Administrator geben sie zurück, und die `enrollment`-Beziehung nur für Teilnehmer zu einem Lernobjekt verweist darauf. |
| Zusätzliche Registrierung | Eine Registrierung in einer anderen Instanz desselben Kurses, die während der primären Registrierung erstellt wurde. Sie verfügt über eine eigene Registrierungs-ID. |
| `multienrollmentEnabled` | Boolesche Wert an einem Kurs in Teilnehmerlernobjekt-Lesevorgängen (nur Kurse). Es wird angezeigt, ob der Kurs mehr als eine Registrierung für einen Teilnehmer zulässt. Die Kontoressource hat ein Feld mit demselben Namen für die Einstellung auf Kontoebene. |
| `allowMultiEnrollment` | Abfrageparameter für `POST /enrollments` (Teilnehmer) und `POST /users/{id}/enrollments` (Administrator). Der Dienst wird aufgefordert, eine zusätzliche Registrierung zu erstellen, wenn der Teilnehmer bereits über eine primäre Registrierung in einer anderen Instanz verfügt. |
| `includeMultiInstanceEnrollments` | Abfrageparameter in der Teilnehmerliste `GET /enrollments`. Es fügt die zusätzlichen Registrierungen des Teilnehmers zur Antwort hinzu. |

Jede Registrierung hat eine eigene ID. Für einen Teilnehmer und einen Kurs kann die primäre Registrierung `course:77341_88001_48213` und eine zusätzliche Registrierung `course:77341_88002_48213` sein. Registrierungs-IDs als deckend behandeln: speichern die ID, die die API zusammen mit ihrer Instanz zurückgibt, und erstellen Sie keine ID aus einem Kurs, einer Instanz und einem Benutzer.

Die Mehrfachregistrierung verfügt über eine Einstellung auf Kontoebene und eine Einstellung **Mehrfachregistrierung** pro Kurs, die von einem Autor oder Administrator konfiguriert wird. Wenn Sie eine zusätzliche Registrierung erstellen, wird die Kurseinstellung überprüft. Das Lesen und Aufheben der Registrierung für zusätzliche Registrierungen hängt auch von der Kontoeinstellung ab. Lassen Sie daher beide Einstellungen aktiviert, während die Teilnehmer zusätzliche Registrierungen vornehmen.

### Erstellen einer zusätzlichen Registrierung

Eine zusätzliche Registrierung wird nur erstellt, wenn alle diese Werte zutreffen:

1. Der Teilnehmer hat bereits eine primäre Registrierung und sie befindet sich in einer anderen Instanz als der angeforderten.
2. Die primäre Registrierung ist aktiv. Wenn die Anforderung auf Genehmigung oder eine Lizenz wartet oder anderweitig nicht aktiv ist, schlägt die Anforderung mit `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` fehl.
3. Der Kurs ermöglicht eine Mehrfachregistrierung (`multienrollmentEnabled` ist `true`).
4. Die Anfrage verlangt danach. Der Teilnehmervorgang führt dies standardmäßig aus, da `allowMultiEnrollment` standardmäßig auf `true` festgelegt ist. Der Administratorvorgang wird nicht ausgeführt, da der Standardwert `allowMultiEnrollment` auf `false` festgelegt ist.
5. Der Teilnehmer hat noch keine Registrierung für die angeforderte Instanz.
6. Die neue Registrierung ist sofort aktiv. Eine Anforderung, die den Teilnehmer auf eine Warteliste oder in einen Genehmigungsstatus setzen würde, wird abgelehnt, anstatt eine zusätzliche Registrierung zu erstellen. Instanzregeln wie Fristen, das Registrierungsfenster und die Kapazität können die Anforderung auch ablehnen.

`allowMultiEnrollment` gilt nur für Kurse und wird für andere LO-Typen ignoriert. Der Teilnehmer-Parameter ist in der Swagger-API-Referenz für die Teilnehmerrolle nicht aufgeführt, aber `POST /enrollments` akzeptiert ihn. Senden Sie `allowMultiEnrollment=false` zum Teilnehmervorgang, wenn Ihre Anwendung nie eine zusätzliche Registrierung erstellen darf: Die Anforderung wird dann für einen Teilnehmer abgelehnt, der bereits über eine primäre Registrierung in einer anderen Instanz verfügt.

### Ergebnis nach Situation

Diese Tabelle beschreibt eine Kursregistrierungsanforderung für eine Instanz (`loInstanceId`). Teilnehmer- und Administratorvorgänge befolgen dieselben Regeln. sie unterscheiden sich nur im Standardwert `allowMultiEnrollment`.

| Die Registrierungen des Teilnehmers für den Kurs | `allowMultiEnrollment` | Ergebnis |
| --- | --- | --- |
| Ohne | Beliebig | Die Registrierung wird als primäre Registrierung erstellt, die den üblichen Instanzregeln unterliegt. |
| Eine Registrierung (primär oder zusätzlich, in einem beliebigen Status) in der angeforderten Instanz | Beliebig | Eine Erfolgsantwort mit dieser vorhandenen Registrierung. Es wird nichts erstellt, umgeschaltet oder zurückgesetzt. Lesen Sie `state` und `loInstance`. |
| Aktive Primärregistrierung in einer anderen Instanz und der Kurs ermöglicht eine Mehrfachregistrierung | `true` | Eine zusätzliche Registrierung wird in der angeforderten Instanz erstellt, wenn sie sofort aktiv wäre. |
| Primäre Registrierung in einer anderen Instanz, und der Kurs ermöglicht mehrere Registrierungen | `false` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED`. |
| Primäre Registrierung in einer anderen Instanz, und der Kurs erlaubt keine mehrfache Registrierung | Beliebig | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`. |
| Primäre Registrierung in einer anderen Instanz, die nicht aktiv ist, und der Kurs ermöglicht eine mehrfache Registrierung | `true` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. |

**Teilnehmerbeispiel.** Der Teilnehmer hat bereits die primäre Registrierung &quot;`course:77341_88001_48213`&quot;. Ersetzen Sie beide IDs durch Werte aus Ihrem Konto.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Die Antwort hat dieselbe Form wie jede Registrierung. Eine neue ID für eine andere Instanz bestätigt, dass eine zusätzliche Registrierung erstellt wurde. Eine ID, die Sie bereits besitzen, bedeutet, dass die Anforderung die vorhandene Registrierung für diese Instanz zurückgegeben hat.

**Administratorbeispiel.** Die Antwort hat die gleiche Form. Der Administratorvorgang benötigt `allowMultiEnrollment=true`, um die zusätzliche Registrierung zu erstellen.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Fehler bei der Mehrfachregistrierung

Diese Erstellungsfehler verwenden HTTP 400 und den Titel `Creation failed. Check inputs.`. Übereinstimmung mit `errorId` und `source.info`, da der Titel bei jedem Erstellungsfehler gleich ist.

| Bedingung | `errorId` | `source.info` | Ursache und Vorgehensweise |
| --- | --- | --- | --- |
| Der Kurs ermöglicht keine Mehrfachregistrierung | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | Der Teilnehmer hat eine primäre Registrierung in einer anderen Instanz und der Kurs lässt nur eine Registrierung zu. Diese Prüfung wird ausgeführt, bevor `allowMultiEnrollment` gelesen wurde. `true` hilft also nicht. Verwenden Sie &quot;`PATCH /enrollments`&quot;, um die Instanz zu wechseln, oder fragen Sie den Autor oder Administrator, ob der Kurs die Mehrfacheinschreibung zulassen soll. |
| Die Anforderung hat sich gegen eine zusätzliche Registrierung entschieden | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | Der Kurs ermöglicht eine Mehrfachregistrierung, aber `allowMultiEnrollment` war `false`. Der Administratorvorgang verwendet `false`, wenn der Parameter ausgelassen wird. Senden Sie `allowMultiEnrollment=true`, wenn eine zusätzliche Registrierung vorgesehen ist. Verwenden Sie `errorId`, um diesen Fall zu erkennen: die Nachrichtentextnamen &quot;this instance&quot;, obwohl die bestehende Registrierung in einer anderen Instanz erfolgt. |
| Die primäre Registrierung ist nicht aktiv. | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | Der Kurs ermöglicht eine Mehrfachregistrierung und die Anforderung hat dies erfordert, aber die Primärregistrierung steht noch aus, steht noch aus oder ist auf andere Weise nicht aktiv. Ein Administrator überprüft den Status der primären Registrierung. |
| Die zusätzliche Registrierung wäre nicht sofort aktiv, oder eine andere Registrierungsregel ist fehlgeschlagen | Nicht zurückgegeben | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | Die angeforderte Instanz muss beispielsweise genehmigt oder auf eine Warteliste gesetzt werden. Ein Administrator oder Autor überprüft den Registrierungstyp, die Kapazität und die Fristen der Instanz. |

Andere Registrierungsregeln, z. B. ein geschlossenes Registrierungsfenster oder ein Fristüberschreitungsdatum, verwenden denselben Titel mit eigenen `errorId` und `source.info`.

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### Weitere Registrierungen lesen

| Vorgang | Primärregistrierung | Zusätzliche Registrierung |
| --- | --- | --- |
| Teilnehmer `GET /enrollments` | Zurückgegeben | Nur zurückgegeben, wenn `includeMultiInstanceEnrollments=true` und `filter.loTypes` `course` enthalten. Der Parameter hat keine Auswirkungen, wenn `ids` angegeben wird. |
| Teilnehmer `GET /enrollments/{id}` | Zurückgegeben durch seine ID | Zurückgegeben durch eigene ID |
| `enrollment` Beziehung zu einem Lernobjekt (Teilnehmer) | Zeigt darauf. | Nicht enthalten |
| Administrator `GET /users/{id}/enrollments` | Zurückgegeben | Nicht zurückgegeben |
| Administrator `GET /users/{id}/enrollments/{enrollmentId}` | Zurückgegeben durch seine ID | Zurückgegeben durch eigene ID |

### Umschalten, Aufheben der Registrierung und andere Vorgänge

**Instanz wechseln (`PATCH /enrollments`).** Mit einem Schalter wird die **primäre** Registrierung des Teilnehmers verschoben. Die API verwendet die Instanz in `enrollmentId` nur, um eine Anforderung abzulehnen, deren Ziel dieselbe Instanz ist, und fordert den Lern-Manager dann auf, die primäre Registrierung des Teilnehmers für diesen Kurs zu ändern. Die Instanz in `enrollmentId` wählt nicht aus, welche Registrierung verschoben wird. Wenn Sie also die ID einer zusätzlichen Registrierung senden, wird die primäre Registrierung umgeschaltet, nicht die zusätzliche. Verwenden Sie die ID der primären Registrierung als Quelle. Die API-Referenz verfügt über keinen Vorgang, durch den eine zusätzliche Registrierung in eine andere Instanz verschoben wird.

**Registrierung aufheben (`DELETE /enrollments/{id}` und `DELETE /users/{id}/enrollments/{enrollmentId}`).** Die Instanz in der Registrierungs-ID wählt die zu entfernende Registrierung aus.

- Wenn Sie eine zusätzliche Registrierung entfernen, wird nur diese Registrierung entfernt. Die primäre Registrierung und alle anderen zusätzlichen Registrierungen bleiben erhalten.
- Wenn Sie die primäre Registrierung entfernen, während der Teilnehmer zusätzliche Registrierungen hält, hinterlässt der Kurs nicht ohne primäre Registrierung: eine zusätzliche Anmeldung erfolgt. Nachdem Sie eine primäre Registrierung entfernt haben, listen Sie die Registrierungen des Teilnehmers mit `includeMultiInstanceEnrollments=true` auf und ersetzen Sie die primären und zusätzlichen IDs, die Sie speichern.
- Die normalen Regeln für die Aufhebung der Registrierung gelten für die Registrierung, die Sie entfernen, wie z. B. die Einstellung zur Aufhebung der Registrierung des Teilnehmers für die Schulung und die Frist für die Aufhebung der Registrierung der Instanz.

**xAPI.** Wenn ein Teilnehmer mehr als eine Registrierung für einen Kurs hat, senden Sie die `courseInstanceId`-Erweiterung mit jeder xAPI-Anweisung, damit der Lern-Manager das Modulergebnis auf die beabsichtigte Instanz anwenden kann. Im xAPI-Entwicklerhandbuch wird beschrieben, wie die Instanz ausgewählt wird.

### Empfohlene Vorgehensweise

1. Kurs mit `GET /learningObjects/{id}?include=instances` lesen. Bestätigen Sie, dass `multienrollmentEnabled` `true` ist, und wählen Sie eine Instanz aus, für die der Teilnehmer keine Registrierung besitzt.
2. Listen Sie die Registrierungen des Teilnehmers für `filter.loTypes=course&includeMultiInstanceEnrollments=true` auf. Bestätigen Sie, dass die primäre Registrierung aktiv ist und dass keine zurückgegebene `loInstance` die ausgewählte Instanz ist.
3. Senden Sie die Registrierungsanforderung. Verlassen Sie sich nicht auf eine Standardeinstellung: &quot;`allowMultiEnrollment`&quot; für beide Vorgänge explizit festgelegt.
4. Speichern Sie die zurückgegebene Registrierungs-ID mit ihrer Instanz. Vergleichen Sie es mit den IDs, die Sie bereits besitzen, bevor Sie es als neu behandeln.
5. Lesen Sie jede Registrierung anhand ihrer eigenen ID und bestätigen Sie `state` und `loInstance`.
6. Führen Sie die Registrierungen nach einem Wechsel oder einer Aufhebung der Registrierung für die primäre Registrierung erneut auf und aktualisieren Sie alle gespeicherten IDs.

## Fehlerbehebung

Verwenden Sie den HTTP-Status zusammen mit den tatsächlichen Antwortfeldern. Gehen Sie nicht von einem Fehlerrahmen aus und behandeln Sie HTTP 200 nicht als vollständige, erfolgreiche Ressource. Die Diagnosenamen in diesem Leitfaden geben Fehlerkategorien an. Sie sind kein Versprechen, dass jeder Name in einer `code`-Eigenschaft angezeigt wird.

### Antwort lesen

Fehler können `title` und `source.info` der obersten Ebene mit den optionalen `code`, `errorId` oder `errors` enthalten. Einige Ressourcenantworten enthalten stattdessen Metadatenwarnungen/Fehler. Gateway- oder Transportantworten können leer oder nicht-JSON sein. Bewahren Sie den Status und eine bereinigte Antwort für die Diagnose auf, ohne davon auszugehen, dass fehlende Felder keinen Fehler bedeuten.

**Verkürztes Beispiel für fehlende Objekte; HTTP-Status 400:**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**Beispiel für verkürzte Seitenbegrenzung; HTTP-Status 400:**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

In diesen Beispielen werden absichtlich anforderungsspezifische Diagnosen ausgelassen. Geben Sie niemals Zugriffstoken, signierte URLs, persönliche Datensätze oder interne Diagnoseinformationen frei, die auf einen Fehler zurückzuführen sind.

<a id="error-access"></a>

### Zugriff und Token

**Betrifft:** HTTP 401, `UNAUTHORIZED_ACCESS` und Berechtigungsfehler; für einen zurückgegebenen 403, folgen Sie der gleichen Erlaubnis Untersuchung.

1. **Entwickler:** bestätigt den regionalen Host und einen korrekt formatierten `Authorization: Bearer <access-token>`-Header. Verwenden Sie ein gültiges Token für die beabsichtigte Anwendung/das Konto/den Benutzer. Fügen Sie das Token niemals in eine Support-Nachricht ein.
2. **Entwickler:** vergleichen die genaue Methode/den genauen Pfad mit der Teilnehmer-/Admin-Tabelle. Ein Admin-Token wird nicht von jedem Teilnehmerendpunkt akzeptiert und die Rollenauswahl ändert die Tokenberechtigungen nicht.
3. **Integrationsadministrator:** öffnet **Anwendungen**, überprüft die Lese-/Schreibberechtigungen und den Kontext des autorisierten Kontos für Teilnehmer/Administratoren der registrierten Anwendung und verwendet den unterstützten Autorisierungsfluss, um den erforderlichen Zugriff zu erhalten.
4. **Administrator:** bestätigt das beabsichtigte Zielkonto/den beabsichtigten Zielbenutzer, wenn das Token gültig ist, die Anwendung jedoch im falschen Kontext verwendet wird.
5. **Autor:** Keine Inhaltsbearbeitung kann ein abgelaufenes Token, einen fehlenden Bearer-Header, eine falsche Erlaubnis oder eine falsche Tokenidentität reparieren. die korrekte Genehmigung zuerst einholen; den Zugriff auf Inhalte erst nach erfolgreicher Authentifizierung zu untersuchen.

<a id="error-format"></a>

### Anforderungsformat

**Betrifft:** HTTP 400-Eingabefehler; `BAD_REQUEST`, `MISSING_PARAM`, `UNEXPECTED_PARAM`, `PARAM_NOT_AS_EXPECTED`, `INCORRECT_FIELD_KEY`, `INCORRECT_FIELD_VALUE`, `FIELD_TYPE_INCORRECT`, `DATA_OBJECT_MISSING`, fehlende/unerwartete Diagnose im Feld oder ein ungültiger Texttitel.

1. **Entwickler:** vergleicht Methode/Pfad, erforderliche Werte und Textform mit dem Endpunktsample. GET/query-array-Werte werden durch Kommas getrennt. JSON-body-Arrays sind tatsächliche Arrays. Halten Sie literale punktierte Abfragetextschlüssel flach.
2. **Entwickler:** ruft IDs aus Abschnitt 6 ab, bewahrt deren Typ/Präfix/Groß-/Kleinschreibung auf und codiert jeden Pfad/Abfragewert. Tauschen Sie keine LO, Instanz, Registrierung, Modul, Inhaltsressource oder Entgeltgruppen-ID aus.
3. **Entwickler:** für JSON:API-style-Körper, halten Sie `data.type` richtig, und stellen Sie sicher, dass die Text-ID der Pfad-ID entspricht. Fügen Sie für flache Bewertungen oder `enroll` Maps keinen JSON:API-Wrapper hinzu.
4. **Entwickler:** verwendet die aufgelisteten zulässigen Werte und die richtigen JSON-Typen. Vermeiden Sie null oder ausgelassene Werte, wenn die Aktion einen expliziten Wert benötigt, z. B. eine Übermittlungs-URL oder eine Bewertung.
5. **Admin/Author:** Keine UI-Einstellung repariert fehlerhaftes JSON, nicht unterstützte Abfragesyntax oder einen falschen numerischen Bereich. Bitten Sie sie, konfigurierte Werte nur zu überprüfen, wenn die Anforderung einen korrekt formatierten Wert verwendet, der im Konto vorhanden sein muss, z. B. ein Katalog, ein Ort, ein Tag oder ein Autor.
6. Korrigieren Sie die Eingabe, bevor Sie es erneut versuchen. Reichen Sie nicht wiederholt die gleiche 400-Anfrage ein.

<a id="error-include"></a>

### Einschließen und Paging

**Gilt für:** `MODEL_PATH_DOESNT_EXIST` (Modellpfad ist nicht vorhanden), `TOO_LONG_MODEL_PATH` (Modellpfad zu lang), `PAGE_LIMIT_OVER_MAX` (Seitenlimit überschritten), Pfad `BAD_REQUEST`, ungültiger Sortier-/Paging-Diagnosepfad.

1. **Entwickler:** bestätigen den Vorgang und die Rollenveröffentlichung. Beginnen Sie mit einem klaren Aufruf, dann eine Beziehung auf erster Ebene von seinem Modell.
2. **Entwickler:** verwenden nur Beziehungsnamen. Entfernen Sie `data`, `included`, `attributes` und Attributnamen aus Include-Pfaden. Jeder gepunktete Pfad bleibt innerhalb von sieben Segmenten.
3. **Entwickler:** verwenden die Seitengröße 10 für erweiterte Listen und Paging für Konfliktsitzungen. Eine 100-Datensatz-No-Include-Liste lässt 100 mit include oder 100 expliziten IDs nicht zu.
4. **Entwickler:** fordert Module/Inhaltspfade von LO oder Instanzdetails an, nicht von LO-Listen/Abfragen. Anforderungstext und Filter beibehalten, sortieren und einbeziehen, während eine Cursorsequenz fortgesetzt wird.
5. **Entwickler:** verwendet nur die veröffentlichten Sortiertoken der Rolle. Geben Sie für die Sortierung des Fälligkeits-/Registrierungsdatums des Teilnehmers die erforderliche Teilmenge &quot;Teilnehmerstatus&quot; an. Verwenden Sie Admin `dueDate` nicht als echte Bestellung.
6. **Administrator/Autor:** überprüft die Konfiguration der Instanz/des Moduls/des Abzeichens/der Kenntnisse nur, wenn ein gültiger Pfad keine verknüpften Daten enthält. Benutzeroberflächenbearbeitungen korrigieren keinen falsch geschriebenen oder übertrieben tiefen Pfad oder eine übermäßige Seitengröße.

### Fehlende Sichtbarkeit der Ressource oder Nichtübereinstimmung des Benutzers

**Gilt für:** `OBJECT_DOESNT_EXIST`, `USER_MISMATCH`, eine fehlende/unbrauchbare Ressource oder eine erfolgreiche Liste, in der ein erwarteter Datensatz fehlt.

1. **Entwickler:** erkennt das Element im selben Konto/in derselben Region/Rolle erneut. Verwenden Sie für Selbstvorgänge die IDs, die für den angemeldeten Teilnehmer zurückgegeben werden. Rufen Sie für Administratorpfade die Registrierung aus der Liste der ausgewählten Zielbenutzer ab und halten Sie den Pfadbesitzer konsistent.
2. **Entwickler:** überprüfen Sie die Fortsetzung und die Filter. Eine nur für den Kurs bestimmte erste Seite ist kein vollständiger Teilnehmerverlauf, und die direkte ID-Suche ist keine uneingeschränkte kontoübergreifende Suche.
3. **Administrator:** überprüft das Teilnehmerkonto/die Teilnehmergruppe, den aktivierten Katalog, den Kataloginhalt/die Katalogfreigabe und die Zuweisung der ausgewählten Instanz.
4. **Autor/Administrator:** überprüft Publikation/Lebenszyklus, eingestellte/ersetzte Instanzen und die beabsichtigte Über-/Unterordnung.
5. Ziehen Sie nicht von der Unsichtbarkeit oder Auslassung des Teilnehmers auf eine globale Löschung. Fehlende/unsichtbare Objekte verwenden häufig HTTP 400. Einige Workflows geben leere oder teilweise Daten zurück. Ein ungelöstes Ergebnis muss sich von einer bestätigten leeren Beziehung unterscheiden.

### Erstellen oder Aktualisieren von Registrierungen

**Gilt für:** `PAYLOAD_NOT_APPLICABLE`, `INVALID_PAYLOAD`, `CREATION_FAILED`, nicht unterstützte Updatediagnose, Fehler bei der Kursabhängigkeit oder einen bestimmten Registrierungsrichtlinienfehler.

1. **Entwickler:** Wählen Sie den richtigen Pfad und die richtige Textkörperfamilie aus: Registrierung nur für Teilnehmerabfrage, Karte für flexibles Programm `enroll`, Kurswechsel, Proofer-Einreichung oder PATCH für das Administratorzugriffsdatum.
2. **Entwickler:** überprüfen die aktuelle Registrierung und alle zurückgegebenen Kurse `errors` vor einem weiteren Schreiben. Eine zurückgegebene bestehende Kursregistrierung ist kein Beweis für eine neue Aufgabe.
3. **Administrator:** überprüfen den Registrierungstyp, den Genehmigungs-/Wartestatus, die Teilnehmergruppe, die Lizenzen, die Fristen und die ausgewählte Instanz.
4. **Autor/Administrator:** überprüft Publikation, Voraussetzungen, Lehrplan/Zuordnungen für flexible Programme, Einstellungen für den Wechsel von Kursinstanzen und die adaptive Konfiguration.
5. Bei einem gemeldeten HTTP 424-Fehler bei flexiblen Programmen müssen die betroffenen Kurse und die Programmregistrierung abgeglichen werden. Nehmen Sie kein Alles-oder-Nichts-Verhalten an oder wiederholen Sie jede Aufgabe blind.
6. **Entwickler:** Lesen Sie nach der Korrektur die resultierende Registrierungs-ID, den Status und die LO/Instanzverknüpfung. Verwenden Sie keine vollständige Antwort als beschreibbare Nutzlast.

### Mehrfachregistrierung

**Betrifft:** `CREATION_FAILED` mit `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`, `ERROR_LEARNER_ALREADY_ENROLLED` oder `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`; eine Registrierungsanforderung, die eine nicht erwartete Registrierung zurückgibt; eine zusätzliche Registrierung, die in der Standardliste fehlt.

1. **Entwickler:** hat zuerst `errorId` und `source.info` gelesen. Der Titel ist bei jedem Erstellungsfehler identisch. Die Fälle werden unter [Fehler bei mehreren Registrierungen](#multi-enrollment-errors) aufgeführt.
2. **Entwickler:** listet die Registrierungen des Teilnehmers für den Kurs mit `includeMultiInstanceEnrollments=true` auf und vergleicht jede zurückgegebene `loInstance` mit der angeforderten Instanz. Eine zurückgegebene ID, die Sie bereits besitzen, bedeutet, dass der Teilnehmer bereits für diese Instanz registriert war und keine neue Registrierung erstellt wurde.
3. **Administrator/Autor:** Überprüfen Sie die Einstellung **Mehrere Registrierungen** des Kurses und die Kontoeinstellung sowie den Status der primären Registrierung des Teilnehmers. Eine primäre Registrierung, die auf die Genehmigung wartet oder noch aussteht, blockiert eine zusätzliche Registrierung.
4. **Entwickler:** versuchen Sie es nicht mit einem anderen `allowMultiEnrollment`-Wert, es sei denn, eine zusätzliche Registrierung ist das beabsichtigte Geschäftsergebnis. Verwenden Sie `PATCH /enrollments` nur, um die primäre Registrierung zu verschieben.
5. Wenn in `GET /enrollments` eine zusätzliche Registrierung fehlt, fügen Sie `includeMultiInstanceEnrollments=true` hinzu (mit `filter.loTypes` einschließlich `course`) oder lesen Sie sie mit einer eigenen Registrierungs-ID. Die Administratorliste gibt keine zusätzlichen Registrierungen zurück.

### Registrierung widerrufen

**Gilt für:** `DELETION_FAILED`, Fehler bei der Aufhebung der Registrierung, der Richtlinie/Frist, falscher Eigentümer oder die Einschränkung für die Administratorauftragshilfe.

1. **Entwickler:** bestätigt den Zielteilnehmer/die Registrierung und liest vor dem DELETE seinen aktuellen Status und die ausgewählte Instanz.
2. **Administrator/Autor:** überprüfen Sie die Berechtigung zum Aufheben der Registrierung für Teilnehmer und den Fristablauf für die Instanz. Der Status des Teilnehmers abgeschlossener/abgelaufener/abgelehnter/ablaufender Schulungen ist keine normale Kandidatur für die Selbstregistrierung.
3. **Der Administrator:** verwendet nur einen genehmigten unterstützten Arbeitsablauf zum Entfernen von Administratoren, wenn das Entfernen von Teilnehmern verweigert wird. Die Registrierung der Administrator-Arbeitshilfe wird von dieser Familie abgelehnt.
4. **Entwickler:** Lesen Sie nach einer Zeitüberschreitung das Ziel vor dem Wiederholen des DELETE. Erfolgreiche leere Körper sind normal; einen leeren Textkörper nicht in einen fehlgeschlagenen JSON-Fehler umwandeln.

### Feedback und Bewertung

1. **Entwickler:** unterscheidet L1-Feedback von einer Sternebewertung. Bei der Rückmeldung werden die Fragen und die Punktzahl des aktuellen Formulars verwendet. Die Bewertung verwendet eine flache Ganzzahl `rating` von 1 bis 5.
2. **Entwickler:** bestätigen, dass der Teilnehmer Eigentümer der Registrierung ist. Für die L1-Übermittlung ist der anwendbare Status &quot;Abgeschlossen/Bestanden&quot; erforderlich. Die Bewertung ist nicht auf abgeschlossenes Lernen ausschließlich durch diese API beschränkt.
3. **Administrator:** für L1-Fehler überprüfen Sie das Formular, das der exakten Instanz zugewiesen ist, den aktivierten Status und die anwendbaren Programm-/Kurseinstellungen in **Feedbackformularen/Teilnehmerfeedback** oder der vorhandenen **Einstellungen > Feedback**-Benutzeroberfläche.
4. **Administrator:** für die Bewertungspräsentation überprüfen Sie die Bewertungseinstellung für Sterne, nicht die L1-Feedback-Konfiguration.
5. **Entwickler:** ruft das aktuelle Formular ab und verwendet echte Fragen-IDs/Typen. Bearbeiten Sie kein obligatorisches Flag, um das konfigurierte Formular zu umgehen. Wenn Feedback bereits gespeichert ist, bestätigen Sie den Datensatz, bevor Sie ihn wiederholen.
6. Fehlerhafte JSON/Typen lokal korrigieren. Keine Bearbeitung in der Benutzeroberfläche des Autors korrigiert einen Bruchteil der Bewertung, einen falschen Body Wrapper oder ein ungültiges Bärentoken.

### Nachweis der Tätigkeit oder Zertifizierung

1. **Entwickler:** bestätigen die Aktion: Aktivität verwendet Modul `submissionUrl`; Für die externe Zertifizierung wird die Registrierung `url` verwendet. Beide verknüpfen eine Dateireferenz, anstatt Bytes hochzuladen.
2. **Entwickler:** rufen die Modul-/Registrierungs-ID über die unterstützte Ermittlungskette ab und verwenden die URL des unterstützten Upload-Workflows. Entspricht Text- und Pfad-IDs.
3. **Autor:** für eine Aktivität, überprüfen Sie die Konfiguration des Moduls/der Sitzung mit aktivierter Übermittlung und die Startzeit. **Admin** überprüft die Registrierung der ausgewählten Instanz des Teilnehmers.
4. **Administrator:** zum Nachweis überprüfen Sie den externen Zertifizierungsaussteller, die Teilnehmerregistrierung, den aktuellen Nachweis-/Überprüfungsstatus und die Richtlinie für das Abschlussdatum. Ersetzen Sie einen übermittelten Nachweis nicht einfach durch das Senden einer anderen URL.
5. **Entwickler:** verwenden eine unterstützte Prooferweiterung und ein gültiges Datum, sofern angegeben. Bei einer fehlenden Proof-URL können die Daten unverändert bleiben, bei einer als Echo gekennzeichneten URL handelt es sich nicht um einen Genehmigungsnachweis. Lies den Eintrag noch einmal.

### Adaptive Vervollständigungsaktualisierung

1. **Entwickler:** Überprüfen Sie den Kurs- oder Lernprogrammtyp, das zurückgegebene LO/Instanzpaar und die aktuelle Teilnehmerregistrierung. Verwenden Sie diese Mutation nur absichtlich.
2. **Administrator/Autor:** bestätigt adaptive Inhalte und die anwendbare Konfiguration für obligatorisches Lernen. gewöhnlicher Inhalt ist kein Ersatz.
3. Bestätigen Sie für `ERROR_NOT_ENROLLED` die eigentliche Zuweisung. Überprüfen Sie für &quot;`ERROR_NOT_COMPLETED`&quot; den Status &quot;Aktuell abgeschlossen&quot;. Beenden Sie für `ERROR_NOT_ELIGIBLE_FOR_ROLLBACK` die Wiederholungsversuche, und überprüfen Sie die entsprechenden Abschlussanforderungen mit dem Administrator/Autor.
4. **Entwickler:** hat den `errorId`-Titel und die Informationen der öffentlichen Antwort gelesen, anstatt den Upstream-Namen in `code` zu erwarten. Diese öffentlichen Fehlerkategorien verwenden HTTP 400.
5. Lesen Sie nach dem Erfolg die Registrierung/den Fortschritt erneut und aktualisieren Sie die Teilnehmeransicht. Behandeln Sie 200 Leer nicht als neue, abgeschlossene Auszeichnung oder als harmlose Lektüre.

### Warteliste oder Kapazitätsergebnis

1. **Entwickler:** unterscheidet eine numerische Wartelistenposition von einer Zusammenfassung oder Reservierung. `-1` kann eine nicht eindeutige/fehlgeschlagene Suche sein, selbst bei HTTP 200.
2. **Entwickler:** bestätigt die genaue Registrierung des aktuellen Teilnehmers und die ausgewählte Instanz.
3. **Administrator:** überprüfen die Kursansichten **Warteliste** und **Teilnehmer**, den Status der Teilnehmer-Wartezeit und die Einstellungen für die Lizenz-/Warteliste der Instanz.
4. Nicht verfügbare Positions-/Kapazitätsdaten sind von Null oder gar keinem Konflikt zu unterscheiden. vor einer Entscheidung über die Registrierung erneut zu lesen; der Leser reserviert keinen Platz.

### Drosselung und vorübergehende Ausfälle

1. **Entwickler:** hat den HTTP-Status gelesen und `Retry-After`, wenn angegeben. Tempo nach den veröffentlichten Einheiten des Endpunkts; 500 rph pro Stunde, nicht pro Minute.
2. Reduzieren Sie die Parallelität, binden Sie Lesewiederholungen ein und verwenden Sie die zunehmenden Verzögerungen durch Jitter. Ein Fehler beim Lesen wird nicht in eine erfolgreiche leere Liste transformieren.
3. Bevor Sie eine Änderung nach einem Timeout oder einem temporären Fehler erneut versuchen, überprüfen Sie, ob die Änderung bereits erfolgt ist.
4. **Integrations-Admin:** bestätigt die Anforderungen an die Anwendung und den Betriebszugriff. **Admin** bestätigt den Kontokontext, wenn das Problem kontenspezifisch ist. Eine Bearbeitung des Autoreninhalts ist keine Maßnahme gegen Drosselung.
5. Wenden Sie sich an den Adobe-Support mit bereinigter Methode/Pfad, Status, relevanten IDs und Fehlerinformationen, wenn eine richtig formatierte Anforderung weiterhin fehlschlägt. Fügen Sie keine Tokens, signierten URLs oder persönlichen Antwortdatensätze hinzu.

## Wichtige Hinweise zur Verwendung

### Empfohlene Integrationsoptionen.

- **Beginnen Sie mit Seitengröße 10.** Erstellen Sie bei Bedarf nur eine unterstützte Liste ohne Einbeziehung. ID-Batch-Beschränkungen beibehalten und die separate Ausnahme der Vorschau getrennt festlegen.
- **Einmal entdecken, absichtlich erweitern.** Verwenden Sie Listendaten für Listenansichten und ein ausgewähltes LO-Detail für Module, Inhalte und Kompetenzbeziehungen. Vermeiden Sie eine Detailanforderung pro Listenkarte, wenn eine geeignete Liste/Einbindung die benötigten Daten liefert.
- **Eine typisierte Identifizierung-Registrierung beibehalten.** Konto/Region, Ressourcentyp und zurückgegebene ID zusammen speichern. Die Instanz einer Registrierung darf nicht durch eine LO-Standardinstanz ersetzt werden, und eine Inhaltsressourcen-ID ist keine Modul-ID.
- **Workflows für Teilnehmer und Administrator getrennt halten.** Leiten Sie keine willkürlichen Benutzer-IDs unter einem Admin-Token weiter oder behandeln Sie den Administrator als Sichtbarkeitstest für Teilnehmer.
- **Minimale Schreibkörper verwenden.** Kopieren Sie das Anforderungsbeispiel des Endpunkts, nicht das vollständige Ressourcenmodell. Schreibbare Felder unterscheiden sich je nach Aktion, selbst wenn das Antwortmodell identisch ist.
- **Aktualisierte Registrierungs-IDs beibehalten.** Ein Kursschalter kann eine neue Zielregistrierungs-ID zurückgeben. Verwenden Sie es für spätere Bewertungen, Feedback und Detailanfragen.
- **Primäre und zusätzliche Registrierungen getrennt halten.** Speichern Sie jede Registrierungs-ID mit ihrer Instanz. Ein Schalter verschiebt die primäre Registrierung, und durch Aufhebung der Registrierung der primären Registrierung wird eine zusätzliche Registrierung möglich. Listen Sie die Registrierungen nach jeder Aktion erneut auf. Siehe [Mehrfacheinschreibung](#multi-enrollment).
- **Änderungen zurücklesen.** Leere Antworten vom 20.1.2004 sind gültige Erfolgsformulare. Überprüfen Sie den Status über die unterstützte Nachverfolgung, anstatt einen nicht vorhandenen Text zu analysieren oder eine neue Aufgabe anzunehmen.
- **Fehler und leere Ergebnisse getrennt halten.** Ein falscher Mitgliedschaftswert, eine leere Empfehlungsliste, ein ausgelassener Vorschaudatensatz, ein ungelöster Include und eine fehlgeschlagene Anforderung haben unterschiedliche Bedeutungen.
- **Die echte Konfiguration berücksichtigen.** Sichtbarkeit, Berechtigung zur Registrierung, Voraussetzungen, Lizenzen, kostenpflichtiger Zugriff, Sitzungszeiten, Einreichungsberechtigung und Abschluss sind separate Entscheidungen.
- **Adaptive Vervollständigungsaktualisierung als Mutation behandeln.** Es kann den Abschluss/Fortschritt ändern. Führen Sie es niemals in einem Abrufplan aus, nur um einen Bildschirm zu aktualisieren.
- **Für die Synchronisierung neue Scans verwenden.** Zurückgegebene Cursors sind keine dauerhaften Checkpoints. Deduplizierung nach Typ/ID, Beibehalten des Anforderungskontexts innerhalb eines Scans und Starten einer neuen Sequenz für den nächsten Durchlauf.
- **Minimieren Sie persönliche Daten und URLs.** Zugehörige Teilnehmer-/Abzeichen-/Einreichungsdatensätze sind möglicherweise vertraulich, und Start-/Download-URLs können Autorisierungen enthalten. Speichern Sie Token und administrativen Zugriff auf der entsprechenden vertrauenswürdigen Seite der Anwendung.

### Gemeinsame Felder sorgfältig interpretieren

| Feld oder Beziehung | Richtige Interpretation |
| --- | --- |
| localizedMetadata[].name | lokalisierter LO-Name; kein Stammnamensattribut oder garantierte Übereinstimmung in der ersten Sprache |
| Registrierung | Teilnehmer-Primärregistrierung für ein LO nicht jede Mehrfachregistrierung oder jede Administratorliste |
| Instanzen | Verfügbare IDs zugehöriger Instanzen keine Bestätigung der aktuellen Teilnehmerregistrierung |
| isBookmark | Status des persönlichen LO-Lesezeichens bei Rückgabe; keine Registrierung oder ein Lesezeichen für Player-Themen |
| lastAccessDate | Enddatum des Kursinhaltszugriffs auf der Administrator-PATCH nicht letzte Aktivität |
| hasPassed and completed/dateCompleted | Unterschiedliche Felder für Bestehen/Ausfüllen; die tatsächliche Ressource und die konfigurierten Kriterien überprüfen |
| Bewertung | Einzelbewertungsberechtigung oder LO-Bewertungsstruktur je nach Modell; Nicht-L1-Score |
| url | Referenz des externen Zertifizierungsnachweises für eine Anmeldung; kein allgemeines Feld zum Starten des Kurses |
| submissionUrl | Übermittlungsreferenz für Aktivitätsmodule keine Genehmigung oder hochgeladene Bytes |
| Abzeichen im Vergleich zu Teilnehmer-Abzeichen | Konfigurierte Definition und verdienter userBadge-Datensatz |
| Kataloge | LO-Attribut; keine Beziehung mit dem Namen einzuschließender Kataloge |
| prequisiteConstraints | genaue öffentliche Rechtschreibung; den API-Schlüssel nicht im Hintergrund umbenennen |

### Die Bestätigung getrennt von der Änderung aufbewahren

Speichern Sie die beabsichtigte Aktion und das Ziel, bevor Sie sie senden. Verwenden Sie anschließend eine autorisierte GET/Liste, um den aktuellen Status der Ressource zu lesen. Dies ist besonders wichtig, wenn der Schreibvorgang eine vorhandene Registrierung, einen leeren Textkörper, einen wiederholten Übermittlungswert oder pro Kursergebnis zurückgibt. Machen Sie keinen Blind-Write, und wiederholen Sie den Bestätigungsmechanismus.

## Häufige Workflows erstellen

### Teilnehmererkennung und eine Detailseite

1. Rufen Sie für Teilnehmer sichtbare Katalog-IDs über `GET /catalogs` ab, wenn das Erlebnis katalogspezifisch ist.
2. Verwenden Sie &quot;`GET /learningObjects`&quot; für die schreibgeschützte POST-Abfrage mit bewussten LO-Typen, Filtern, Seitengröße und Sortierung.
3. Lesen von Anzeigefeldern aus `data[].attributes.localizedMetadata`. Behalten Sie jede öffentliche LO-ID und ihre `loType` bei.
4. Öffnen Sie ein ausgewähltes LO mit `GET /learningObjects/{id}`, ohne zuerst einzuschließen, fügen Sie dann `instances`, `skills.skillLevel.skill` und andere erforderliche Beziehungen hinzu.
5. Verwenden Sie für Module/Inhalte das LO-Detail `instances.loResources.resources` oder das Instanzdetail `loResources.resources`. Lösen Sie alle Verknüpfungen nach Typ und ID auf.
6. Registrierung/Kapazität/kostenpflichtiger Zugriff als separate Entscheidungen anzeigen und nicht als Folgen einer Erkennung.

### Lernprogramm und zugehörige Instanzen

1. Entdecken Sie das Programm mit `filter.loTypes=learningProgram`. bei Bedarf gezielt verbesserte Programme einbeziehen.
2. Lesen Sie die `subLOs`- und Instanzbeziehungen des Programms. Verwenden Sie die tatsächlich zurückgegebenen Kurs-IDs und die anwendbaren `subLoInstances`-Zuordnungen und nicht die angenommenen Standardinstanzen der einzelnen Kurse.
3. Lesen Sie einen ausgewählten Kurs/eine ausgewählte Instanz, bevor Sie eine Sitzungsauswahl anbieten.
4. Verwenden Sie für eine flexible Programmauswahl den Anmelde-/Aktualisierungsablauf des Teilnehmers mit einer flachen `enroll`-Zuordnung und den tatsächlich ausgewählten Kursinstanzen-IDs.
5. Überprüfen Sie nach dem Schreiben die Registrierungen für das Programm und die betroffenen Kurse sowie alle Ergebnisse pro Kurs. Bestätigen Sie den Lehrplan/die Zuordnungen mit dem Administrator/Autor, wenn eine Auswahl fehlschlägt.

### Selbstregistrierung und Fortschritt

1. Entdecken Sie das LO und die Instanzen für den aktuellen Teilnehmer. Lesen Sie bestehende Registrierungen mit der richtigen LO-Art.
2. Überprüfen Sie den konfigurierten Registrierungstyp, den Zeitpunkt/die Kapazität der Instanz, die Voraussetzungen und den anwendbaren kostenpflichtigen/adaptiven Zugriff.
3. POST der Teilnehmerregistrierung mit `loId` und `loInstanceId` keine Stelle für ordentliche Kurse/Zertifizierungen/Anträge auf Arbeitshilfe.
4. Speichern Sie die zurückgegebene Registrierungs-ID und überprüfen Sie ihren Status. Warten oder Genehmigung ist keine sofortige aktive Registrierung.
5. Rufen Sie die Registrierung für `include=loInstance,loResourceGrades.loResource` ab, wenn Modulergebnisse erforderlich sind.
6. Übereinstimmung des Fortschritts mit dem zurückgegebenen Modul-/Ressourcenkontext; sie nicht von einem konfigurierten Abzeichen oder Lesezeichen ableiten.

### Kursinstanz wechseln

1. Lesen Sie die aktuelle Teilnehmerkursregistrierung und die verfügbaren Kursinstanzen.
2. Bestätigen Sie die Konfiguration des Instanz-Switches mit dem Autor/Administrator und wählen Sie eine andere, nicht eingestellte Instanz desselben Kurses aus.
3. PATCH `/enrollments?enrollmentId=...` mit genau einer Zuordnung von Kurs zu Zielinstanz.
4. Speichern Sie die zurückgegebene Ziel-Registrierungs-ID und lesen Sie sie erneut, um die Instanzverknüpfung und den Fortschritt zu bestätigen.
5. Simulieren Sie den Wechsel nicht, indem Sie die Registrierung löschen und neu erstellen.

### Registrieren Sie einen Teilnehmer für eine zweite Instanz eines Kurses

1. Kurs mit `GET /learningObjects/{id}?include=instances` lesen. Bestätigen Sie, dass `multienrollmentEnabled` `true` ist, und wählen Sie eine Instanz aus, für die der Teilnehmer keine Registrierung besitzt.
2. Listen Sie die Registrierungen des Teilnehmers für `filter.loTypes=course&includeMultiInstanceEnrollments=true` auf. Bestätigen Sie, dass die primäre Registrierung aktiv ist und dass keine zurückgegebene `loInstance` die ausgewählte Instanz ist.
3. Senden Sie die Registrierungsanforderung mit `allowMultiEnrollment` explizit festgelegt: Teilnehmer `POST /enrollments` oder Administrator `POST /users/{id}/enrollments` mit `allowMultiEnrollment=true`.
4. Speichern Sie die zurückgegebene Registrierungs-ID mit ihrer Instanz. Eine zurückgegebene ID, die Sie bereits besitzen, bedeutet, dass der Teilnehmer bereits für diese Instanz registriert war.
5. Lesen Sie die primäre und die zusätzliche Registrierung anhand ihrer eigenen IDs und bestätigen Sie jede `loInstance`.
6. Verwenden Sie `PATCH /enrollments` nur, um die primäre Registrierung zu verschieben. Führen Sie nach einem Wechsel oder einer Aufhebung der Registrierung für die primäre Registrierung die Registrierungen erneut auf und aktualisieren Sie die gespeicherten IDs.

### Aktivität oder externen Nachweis einreichen

1. Entscheiden Sie, ob die Aktion für ein Modul oder eine externe Zertifizierungsregistrierung gedacht ist.
2. Erhalten Sie Modul-IDs von den LO/Instanzdetails oder Registrierungs-IDs für externe Zertifizierungen von der Teilnehmerregistrierungserkennung.
3. Schließen Sie den unterstützten Arbeitsablauf zum Hochladen ab und verwenden Sie die zurückgegebene Dateireferenz.
4. PATCH der Aktivität mit `submissionUrl` oder der Proof-Registrierung mit `url`, wobei der richtige Ressourcentyp und die entsprechende Body-/Path-ID beibehalten werden.
5. Lies das Ziel erneut. Die Einreichung ist keine Genehmigung, kein Bestehen des Status oder Abschluss der Zertifizierung.
6. Der Autor überprüft die Aktivität/Sitzungskonfiguration. Der Administrator überprüft die Teilnehmerzuweisung oder die Richtlinie für die Zertifizierung/Überprüfung. Keine UI-Änderung repariert fehlerhaftes JSON oder einen Token-Fehler.

### Feedback einholen und Bewertung abgeben

1. Lesen Sie die aktuelle Teilnehmerregistrierung und identifizieren Sie die richtige Kurs-/Programminstanz.
2. Rufen Sie das L1-Formular dieser Instanz ab, nachdem Sie den entsprechenden Abschluss-/Bestanden-Status und die Verfügbarkeit des Feedbacks bestätigt haben.
3. Erstellen Sie Antworten aus den zurückgegebenen Fragen-IDs/Typen und den unterstützten Einstellungen. Senden Sie die Feedback-JSON an den Registrierungsfeedback-Endpunkt.
4. Handle 204 leer, ohne eine Ressource zu verlangen. Verwenden Sie die Ansicht/den Bericht des Admin-Feedbacks, um gespeicherte Antworten zu bestätigen, wenn dies erforderlich ist.
5. Sternebewertung getrennt behandeln: Eine gültige Kursregistrierung kann eine pauschale Ganzzahl von 1 bis 5 senden. Lesen Sie einzelne Rating- und LO-Aggregatinformationen separat.

### Verwaltung der Administratoreinschreibung

1. Entdecken Sie den autorisierten Zielbenutzer, das LO und die beabsichtigte Instanz mithilfe von Lesevorgängen durch den Administrator.
2. Listen Sie die Registrierungen des Benutzers mit absichtlichen LO-Typen und Fortsetzungen auf, bevor Sie eine weitere zuweisen.
3. POST der Nur-Abfrage-Zuweisung mit einer expliziten Auswahl für mehrere Kursregistrierungen und ohne JSON-Textkörper.
4. Lesen Sie die zurückgegebene Registrierung mit demselben Zielbenutzer und bestätigen Sie den Status und die Instanz.
5. Bei der Genehmigung wird nur die `lastAccessDate` des Kurses für das Enddatum des Zugriffs PATCH. enthalten keine Felder für willkürlichen Fortschritt oder Status.
6. Um das genehmigte Entfernen auszuführen, erstellen Sie ein DELETE der unterstützten Kurs-/Programm-/Zertifizierungsanmeldung und überprüfen Sie das Ergebnis über die Lese-/Admin-Teilnehmeransicht. Senden Sie kein Administrator-Arbeitshilfeziel.

### Berechtigte adaptive Vervollständigung aktualisieren

1. Verwenden Sie LO/Instance- und Registrierungslesevorgänge von Teilnehmern, um den beabsichtigten adaptiven Inhalt und die abgeschlossene Registrierung zu identifizieren.
2. Bestätigen Sie die entsprechende Konfiguration mit dem Administrator/Autor. Die Förderfähigkeit wird durch die Maßnahme geprüft. Der Abschluss allein ist keine Erfolgsgarantie.
3. Bitten Sie den Teilnehmer, die Fortschrittsänderungsaktion zu bestätigen und dann die POST &quot;`refreshCompletion`&quot; ohne Text zu bestätigen.
4. Behandeln Sie 200 leere und erneut gelesene Registrierungen/Fortschritte, einschließlich der betroffenen Lerninhalte, falls erforderlich.
5. Führen Sie diesen Vorgang nicht als Leseaktualisierung, generischer Abschlussbefehl oder automatische Wiederholungsschleife nach einer Berechtigungsverweigerung aus.

### Regelmäßig genehmigtes Inventar

1. Starten Sie eine neue LO-Listensequenz für jeden Durchlauf mit der gewünschten Rolle und den expliziten LO-Typen.
2. Lassen Sie Filter, Sortierung, Seitengröße unverändert in dieser Sequenz. Bei einer Seitenabfrage sollte der Haupttext auf jeder POST beibehalten werden.
3. Folgen Sie der Fortsetzung, weisen Sie wiederholte Cursorschleifen zurück und stimmen Sie Datensätze nach Konto/Typ/ID ab.
4. Fehlerhafte Seiten, leere erfolgreiche Seiten und ausgelassene/unsichtbare Ressourcen getrennt halten. Konvertieren Sie Fehler nicht unbeaufsichtigt in Löschungen.
5. Speichern Sie einen Endcursor nicht als dauerhaften Checkpoint für die nächste Ausführung oder behaupten Sie nicht, dass die Erstellungsdatumsfilter einen vollständigen Änderungs-/Löschfeed bereitstellen.

## Vorbereitung für den Start

Verwenden Sie diese Prüfungen mit Ihrem eigenen Testkonto und Ihrer eigenen Konfiguration, bevor Sie produktive Lerndaten verbinden. Testen Sie Teilnehmer- und Administratorkontexte separat.

| Überprüfen | Eigentümer | Voraussichtliche Vorbereitung oder Bestätigung |
| --- | --- | --- |
| Region und geringste Privilegien | Integrations-Admin/Entwickler | Registrierter Antrag, korrekte OAuth-Finanzhilfen und zugewiesener regionaler Gastgeber; Keine Geheimnisse in Client-sichtbaren Protokollen |
| Zielgruppe und Content | Administrator/Autor | Veröffentlichter Inhalt, aktivierter/freigegebener Katalog, richtige Teilnehmergruppe und gewünschte Instanz |
| Handhabung von Identifizierungen | Entwickler | Die IDs stammen aus der Erkennungstabelle. body/path IDs match; Quell- und Zielinstanz-/Registrierungs-IDs bleiben unterschiedlich |
| Standardfilter | Entwickler | Explizites Testen der Standardeinstellung &quot;Nur Kurs&quot; und der gewünschten LO-Typen/erweiterten Programmoption |
| Paginierung | Entwickler | Mehrere Seiten mit unverändertem Anforderungskontext ausfüllen; POST zu halten; wiederholte Cursor stoppen; Neuer Scan starten |
| Einschränkungen und Includes | Entwickler | Startseite10; Prüfung eines gültigen ersten/tieferen Includes; Handle übergroße Stapel/Pfade ohne automatischen Fallback |
| Unterschiede zwischen Teilnehmern und Administratoren | Entwickler/Integrations-Admin | Nicht unterstützte Rollenpfade werden nicht verwendet. Die Antwort des Administrators beinhaltet keinen Teilnehmerzugriff oder eine persönliche Registrierung |
| Registrierungsergebnisse | Administrator/Entwickler | Vorhandene, registrierte, wartende/genehmigende und ausgewählte Instanzergebnisse werden über den aktuellen Rückgabezustand verarbeitet. |
| Instanzschalter | Autor/Administrator/Entwickler | Unterstützte Kurskonfiguration, anderes gültiges Ziel, zurückgegebene Registrierungs-ID des Ziels beibehalten, Status überprüft |
| Mehrfachregistrierungen | Autor/Administrator/Entwickler | Einstellungen für mehrere Registrierungen für Kurse und Konten, separate gespeicherte IDs für die primäre und zusätzliche Registrierung sowie getestete Erstellung, Wechsel und Aufhebung der Registrierung für einen Teilnehmer, der zwei Registrierungen hält |
| Aktivitätsübermittlung | Autor/Administrator/Entwickler | Korrektes Modul/korrekte Sitzung, eigene Registrierung, Einreichungsberechtigung, unterstützte Referenz für hochgeladene Dateien und Lesezugriff nach dem Upload |
| Externer Nachweis | Administrator/Entwickler | Externer Herausgeber, korrekte Teilnehmerregistrierung, zulässige Status-/Datumsrichtlinie für die Überprüfung, Proof-URL, die ohne Genehmigung zurückgelesen wird |
| Feedback und Bewertung | Administrator/Entwickler | Aktuelles Instanzformular, Abschluss/Bestehen für Feedback, korrekte Antwortform und separate flache Sternebewertungsanforderung |
| Leerer Erfolg | Entwickler | Bookmark201, feedback204, activity/refresh200 und die Aufhebung der Registrierung leerer Körper lösen keine JSON-Parserfehler aus |
| Adaptive Vervollständigungsaktualisierung | Administrator/Autor/Entwickler | adaptive Inhalte und beabsichtigte Arbeitsabläufe für die Berechtigungen; vorsätzliche Bestätigung; Lesevorgang mit geändertem Fortschritt |
| Diagnosen und Wiederholungen | Entwickler | HTTP-Status plus tatsächliche Fehlerfelder, Metadaten-Warnungen, Drosselungsverzögerungen und keine blinden Schreibversuche |
| Datenschutz | Integrationsadministrator/Administrator/Entwickler | Genehmigte Datenerfassung/Freigabe und bereinigte Token, signierte URLs, Benutzerdatensätze, Einreichungen und Feedback |

### Vor einer Produktionsänderung

1. Bestimmen Sie Teilnehmer, Schulung, Instanz und Aktion im Einzelnen, einschließlich des Datums des Inhaltszugriffs oder der ausgewählten Zielinstanz.
2. Bestätigen Sie die geschäftliche Genehmigung und den aktuellen Datensatz über die GET/Liste der entsprechenden Rolle.
3. Senden Sie nur einmal die unterstützten Text-/Abfragefelder des Endpunkts.
4. Lesen Sie das Ergebnis zurück und zeichnen Sie den tatsächlichen Ergebnisstatus/die tatsächliche Ergebniskennung auf.
5. Beenden und untersuchen Sie eine unzulässige Anforderung, eine Verweigerung der Berechtigung oder ein teilweise abhängiges Ergebnis. die Berechtigungen nicht erweitern oder die Content-Konfiguration nicht ändern, nur um eine fehlgeschlagene Anforderung zum Erfolg zu führen.

## Häufig gestellte Fragen

**Kann ein Admin-Token jeden Teilnehmervorgang aufrufen?**
Anzahl Der Administratorzugriff ist keine Übermenge. Verwenden Sie die Verfügbarkeitstabelle für die genaue Methode/den genauen Pfad und den richtigen OAuth-Grant. Die Auswahl der API-Referenzrolle ändert kein Token.

**Erstellt oder bearbeitet diese Familie Kursdefinitionen?**
Es bietet keine allgemeine CRUD-Oberfläche für LO-Authoring. `POST /learningObjects/query` ist ein Lesevorgang, und Registrierungs-/Übermittlungs-/Feedback-Schreibvorgänge haben ihre eigenen spezifischen Zwecke. Verwenden Sie unterstützte Authoring-/Produkt-Workflows für die Inhaltskonfiguration.

**Warum fehlen Lernpfade in meiner ersten Liste?**
Die LO-Liste und die Abfrage verwenden standardmäßig `course`. Fordern Sie `learningProgram` explizit an, und legen Sie `filter.ignoreEnhancedLP=false` fest, wenn Sie erweiterte Programme benötigen. Die Regeln für Zielgruppen und die Veröffentlichung gelten weiterhin.

**Wo ist der LO-Name?**
Lesen Sie `attributes.localizedMetadata[].name` für das gewünschte Gebietsschema. Es handelt sich nicht um ein flaches LO `attributes.name`-Feld, und die Gebietsschemaanordnung ist keine Garantie dafür, dass der erste Eintrag mit der Sprache des Teilnehmers übereinstimmt.

**Wie erhalte ich eine Kursinstanzmodul- oder Registrierungs-ID?**
Verwenden Sie die Identifizierung in Abschnitt 6. LO-Detail mit `include=instances` stellt Instanzen bereit; `instances.loResources` für Module hinzufügen. Registrierungs-Listen für Teilnehmer oder Administratoren enthalten Registrierungs-IDs. Teilen oder konstruieren Sie keine IDs.

**Warum gibt &quot;include&quot; kein vollständiges Objekt zurück?**
Überprüfen Sie, ob die Operation/Rolle Folgendes unterstützt: Der Pfad verwendet Beziehungen, und jede Verknüpfung wird durch Typ und ID abgeglichen. Fehlende Verknüpfungen oder ungelöste eingeschlossene Daten sind nicht automatisch der Nachweis, dass kein Objekt vorhanden ist. Die Sichtbarkeit und Konfiguration des Kontos bleiben erhalten.

**Kann ich die LO-Liste verwenden, um jedes Modul zu erweitern?**
Verwenden Sie Detail-/Instanzanforderungen für `loResources` Pfade. Beginnen Sie am ausgewählten LO und erweitern Sie `instances.loResources.resources`, anstatt sich auf eingeschränkte Modulpfade in der Liste/Abfrage zu verlassen.

**Gewährleistet ein echtes Mitgliedschafts- oder Empfehlungsergebnis die Registrierung?**
Anzahl Katalogmitgliedschaft, Sichtbarkeit, Berechtigung, Kapazität, Voraussetzungen, kostenpflichtiger Zugriff und tatsächliche Registrierung sind getrennt. Eine Lektüre reserviert keine Lizenz und kein vollständiges Lernen.

**Welche PATCH wechselt Instanzen?**
Verwenden Sie `PATCH /enrollments?enrollmentId=...` mit einer flachen `enroll`-Map für den unterstützten Kurs-/flexiblen Programmworkflow. `PATCH /enrollments/{id}` ist ein externer Zertifizierungsnachweis. Die PATCH für die Administratorregistrierung ändert nur das Enddatum des Kursinhaltszugriffs.

**Wie registriere ich einen Teilnehmer für eine zweite Instanz desselben Kurses?**
Senden Sie dieselbe Registrierungsanforderung mit der ID der anderen Instanz. Der Kurs und das Konto müssen eine Mehrfachregistrierung zulassen, und die primäre Registrierung des Teilnehmers muss aktiv sein. Der Teilnehmervorgang erstellt die zusätzliche Registrierung standardmäßig. Der Administratorvorgang benötigt `allowMultiEnrollment=true`. Siehe [Mehrfacheinschreibung](#multi-enrollment).

**Warum hat die Registrierungsanforderung eine Registrierung zurückgegeben, aber es ist nichts Neues aufgetreten?**
Wenn der Teilnehmer bereits über eine Registrierung in der angeforderten Instanz verfügt (primäre oder zusätzliche Registrierung in einem beliebigen Status), gibt die API diese Registrierung anstelle eines Fehlers zurück. Vergleichen Sie die zurückgegebene ID und `state` mit den Registrierungen, die Sie bereits besitzen.

**Welche Registrierung verschiebt einen Schalter, wenn der Teilnehmer mehr als einen hat?**
Die primäre Registrierung. Die Instanz in `enrollmentId` wählt die zu verschiebende Registrierung nicht aus, und bei keinem Vorgang in dieser Anleitung wird eine zusätzliche Registrierung verschoben. Siehe [Mehrfacheinschreibung](#multi-enrollment).

**Was bedeutet &quot;lastAccessDate&quot; auf der Administrator-PATCH?**
Dies ist das Enddatum des Inhaltszugriffs und nicht das Datum der letzten Aktivität des Teilnehmers. Verwenden Sie die unterstützte Zeitstempelgrenze und lesen Sie das Feld zurück. Der Fortschritt, die Bewertung oder der Abschlussstatus werden nicht aktualisiert.

**Sind Feedback und Bewertung identisch?**
Anzahl Für das L1-Feedback werden die Fragen/die Punktzahl des aktuellen Formulars sowie die anwendbaren Fertigstellungs-/Erfolgsprüfungen verwendet, wobei 204 leere Felder zurückgegeben werden. Bei der Bewertung wird eine Ganzzahl von 1 bis 5 für eine gültige Kurs-/Programmregistrierung verwendet und es kann ein leeres Objekt oder Punkte zurückgegeben werden.

**Genehmigt das Verknüpfen einer Datei-URL eine Übermittlung oder Zertifizierung?**
Anzahl Aktivitäts-/Proof-Endpunkte verknüpfen unterstützte Dateiverweise. Überprüfung/Genehmigung und Abschluss erfolgen separat. Lesen Sie das Ziel und verwenden Sie den entsprechenden Administrator-/Autoren-Arbeitsablauf. eine echoed URL oder der Status 200 ist kein Genehmigungsnachweis.

**Warum gibt es nach einer erfolgreichen Änderung keine JSON-Datei?**
Mehrere Vorgänge geben absichtlich leere Erfolgskörper zurück. Lesezeichen verwenden 201, Feedback 204 und Aktivitätsübermittlung/Aktualisierung 200. Befolgen Sie den Bestätigungscode des Endpunkts, anstatt eine JSON-Ressource zu benötigen.

**Was bedeutet &quot;Wartelistenposition -1&quot;?**
Behandeln Sie es als nicht eindeutig/nicht verfügbar, bis die Teilnehmerregistrierung und die Warteliste bestätigt wurden. Validierungs- und Suchfehler können ebenfalls -1 mit HTTP 200 erzeugen. Es ist kein zuverlässiges universelles Ergebnis, das nicht auf der Warteliste steht.

**Kann ich einen abgeschlossenen Kurs aktualisieren, um den Fortschritt neu zu berechnen?**
Anzahl Die Abschlusserneuerung ist eine Teilnehmermutation für berechtigte adaptive Kurse/Lernprogramme. Es überprüft Registrierung, Abschluss und Berechtigung und kann den Status &quot;Abgeschlossen&quot; zurücksetzen. Es handelt sich nicht um einen harmlosen zwischengespeicherten Lesevorgang.

**Kann ein Cursor mein Prüfpunkt für die inkrementelle Synchronisierung sein?**
Anzahl Verwenden Sie diese Option nur, um mit derselben Anforderungssequenz fortzufahren. Starten Sie einen neuen Scan für einen späteren Durchlauf. nicht als stabiler Snapshot, dauerhafter Checkpoint oder Löschfeed zu behandeln.

**Kann ich die Beispiel-IDs und URLs wiederverwenden?**
Anzahl Sie sind erfunden. Entdecken Sie echte Konto-IDs über die aufgelisteten Endpunkte, schließen Sie ggf. den unterstützten Upload-Arbeitsablauf ab und testen Sie Änderungen mit Ihren eigenen genehmigten Datensätzen.

## Weitere Informationsquellen

### API-Referenzen

- [US Swagger API-Referenz](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [EU Swagger API-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [API-Referenz APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [API-Referenz für France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Handbuch für Anwendungsentwickler](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)

Verwenden Sie den zugewiesenen regionalen Host des Kontos für Autorisierungs- und API-Anfragen. Wählen Sie die erforderliche Rolle in der Referenz aus und überprüfen Sie Vorgang, Modell und zulässige Werte, bevor Sie einen neuen Arbeitsablauf hinzufügen.

### Produkteinrichtung und Teilnehmererlebnis

- [Kurse erstellen, ändern und veröffentlichen](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses)
- [Kursinstanzen erstellen, Teilnehmer registrieren und Feedback konfigurieren](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/courses)
- [Erstellen und Verwalten von Zertifizierungen](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/certifications)
- [Verwalten von Katalogen und Freigeben](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs)
- [Teilnehmerkurse, Wechseln zwischen Instanzen und Bewertungen](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/courses)
- [Wiederverwendbare L1-Feedbackformulare konfigurieren](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/l1-feedback-form)

Diese Produktseiten beschreiben die Einrichtung der Benutzeroberfläche und die unterstützten Erlebnisse. Methoden, Gewährungen, schreibbare Felder oder Anforderungsparameter werden einem API-Vorgang nicht hinzugefügt. Verwenden Sie die endpunkt- und rollenspezifischen Anfrageregeln dieses Handbuchs, wenn Sie diese Erlebnisse mit Ihrer Anwendung verbinden.
