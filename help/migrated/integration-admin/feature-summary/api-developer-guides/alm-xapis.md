---
title: Adobe Learning Manager xAPI - Entwicklerhandbuch
description: Verknüpfen Sie externe Lernerlebnisse, Modulabschlüsse und Lerndatensätze mit Adobe Learning Manager.
product: Adobe Learning Manager
api_version: xAPI 1.0.3
endpoint_count: 18
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '19706'
ht-degree: 2%
---

# Adobe Learning Manager xAPI

**URLs für regionale Anforderungen:** Die Anforderungsbeispiele in diesem Handbuch verwenden die Region USA. Bestätigen Sie die Region Ihres Kontos und verwenden Sie die entsprechenden URLs für regionale Anforderungen. Die Beispiele wurden in einem US-Regionalkonto getestet und nicht separat in den anderen Regionen getestet.

**Einschränkungen, die für jeden Vorgang in diesem Handbuch gelten**

- **Zugriffstoken abgelehnt.** Eine Anforderung mit einem ungültigen, abgelaufenen oder unzureichenden Zugriffstoken wird vom Autorisierungsdienst mit HTTP 401 und dem Titel &quot;`Execution Error`&quot; abgelehnt, bevor sie den Datensatzspeicher erreicht.
- **Zu viele Anforderungen.** Eine Anforderung über das Limit wird mit HTTP 429 und dem `{"message":"429 Too many requests"}`-Textkörper abgelehnt. Die Antwort enthält `Retry-After` (die Anzahl der zu wartenden Sekunden), `x-rate-limit` (die konfigurierte Rate) und `x-burst` (den konfigurierten Burst). Der erzwungene Preis wird von Adobe Learning Manager konfiguriert und kann je nach Konto, Anwendung oder Benutzer unterschiedlich sein. Warten Sie auf `Retry-After`, und versuchen Sie es dann langsamer und mit geringerer Parallelität erneut.

Bringen Sie externe Lernerlebnisse in Adobe Learning Manager (ALM) ein. Verwenden Sie xAPI-Anweisungen, um aufzuzeichnen, was ein Teilnehmer getan hat, das Ergebnis zu erfassen und berechtigte externe Aktivitäten mit dem Fortschritt des ALM-Moduls zu verbinden. Rufen Sie Lerndatensätze für die Berichterstellung ab, speichern Sie Teilnehmer-/Aktivitätsfortsetzungsdaten über den Status und speichern Sie Anwendungsdokumente über die APIs für das Agentenprofil und das Aktivitätsprofil.

Dieser Leitfaden deckt 18 Vorgänge in dieser Reihenfolge ab: **Anweisung, Agents, Aktivität, Status, Agentenprofil, Aktivitätsprofil, Info**. Hier werden der Zugriff von Teilnehmern und Administratoren getrennt erläutert sowie praktische Anfragestellen, die Erkennung von Identifizierungen, die Antwortnavigation und die Fehlerbehebung erläutert.

**Bevor Sie beginnen:** Verwenden Sie ein Testkonto und die richtigen xAPI OAuth-Berechtigungen. Ersetzen Sie alle Beispiel-E-Mails, IDs, UUIDs und Aktivitäts-IRIs durch Ihre autorisierten Testwerte. Ein gut durchdachtes Beispiel autorisiert keinen Anrufer und erstellt keine Teilnehmerregistrierung.

## Inhaltsverzeichnis

1. [Zweck- und Ressourcenkarte](#purpose-and-resource-map)
2. [Kurzreferenz und Rollenmatrix](#quick-reference-and-role-matrix)
3. [xAPI-Modul einrichten und Kurs testen](#set-up-an-xapi-module-and-test-course)
4. [Authentifizierung, Regionen und Anforderungsheader](#authentication-regions-and-request-headers)
5. [Identifizierungen, Nutzlasten, Seitenumbruch und Einschränkungen](#identifiers-payloads-pagination-and-limits)
6. [Vollständige Nutzlast und JSON-Feldverweis](#completion-payload-and-json-field-reference)
7. [Erklärung](#statement)
8. [Agents](#agents)
9. [Aktivität](#activity)
10. [Status](#state)
11. [Agentenprofil](#agent-profile)
12. [Aktivitätsprofil](#activity-profile)
13. [Informationen](#about)
14. [Antwortnavigation und Include-Unterstützung](#response-navigation-and-include-support)
15. [Fehler und Fehlerbehebung](#errors-and-troubleshooting)
16. [Häufige Workflows und Startprüfungen](#common-workflows-and-launch-checks)
17. [Häufig gestellte Fragen](#faq)
18. [Weitere Informationsquellen](#additional-resources)

## Zweck- und Ressourcenkarte

### Was xAPI kann

Die Experience API, häufig als **xAPI** bezeichnet, beschreibt Lernerlebnisse als **Akteur, Verb und Objekt**: ein Teilnehmer ein Modul abgeschlossen, eine Frage beantwortet oder ein Verfahren geübt hat. Ein optionales Ergebnis zeichnet den Abschluss, das Bestehen oder Nichtbestehen, Punktzahlen, die Dauer und Antworten auf. Kontext und Erweiterungen fügen Details hinzu, die für Ihre Lernanwendung und Ihre Reporting-Tools nützlich sind.

Ein **Learning Record Store (LRS)** akzeptiert diese Anweisungen und ruft sie ab. ALM verfügt über einen integrierten LRS, der Anweisungen von externen xAPI-Aktivitätsanbietern empfängt. Der ALM-Player zeichnet keine xAPI-Anweisungen von Inhalten auf, die in ALM gehostet werden. einen externen xAPI-Aktivitätsanbieter verwenden, um Anweisungen an den LRS zu senden. Es unterstützt xAPI 1.0.3. Gehen Sie nicht davon aus, dass die Unterstützung für xAPI 1.0.3 auch die Unterstützung für xAPI 2.0, ein bestimmtes xAPI-Profil oder einen cmi5-Arbeitsablauf zum Starten umfasst.

Weitere Informationen zum umfassenderen Standard finden Sie unter [xAPI.com](https://xapi.com/) und der Übersicht über die [Entwickler](https://xapi.com/developer-overview/). Verwenden Sie die ALM-spezifischen Berechtigungen, Identifizierungen und Abschlussregeln in diesem Handbuch für ALM-Anforderungen.

### Wo es hilft.

- Verbinden Sie eine externe Schulungsplattform, einen Test oder einen Simulator mit einem ALM xAPI-Modul.
- Erfassen Sie detailliertere Ergebnisse als nur ein Abschlussflag, einschließlich Antwortdaten und Zeitaufwand.
- Korrelieren einer Erfahrung über mehrere Anweisungen hinweg mithilfe einer Registrierungs-UUID.
- Abrufen von Lerndatensätzen für einen genehmigten Reporting- oder Data-Warehouse-Workflow
- Speichern Sie Anwendungsvoreinstellungen für einen Agenten oder freigegebene Metadaten für eine Aktivität, ohne diese Dokumente als ALM-Kurskonfiguration zu behandeln.

Das Aufzeichnen eines Erlebnisses in der LRS und das Aktualisieren eines ALM-Moduls sind miteinander verknüpft, aber unterschiedliche Ergebnisse. Eine Anweisung kann gespeichert werden, ohne den Kursfortschritt zu ändern, wenn der Teilnehmer, das Modul-IRI, der Kurs oder die Kursinstanz nicht aufgelöst werden kann. Der Kursabschluss hängt weiterhin von den konfigurierten Kursanforderungen ab.

### Ressourcenglossar

| Ressource | Bedeutung | Identität |
| --- | --- | --- |
| Erklärung | Erfahrungsbericht. Eine bestehende Anweisung wird nicht über PATCH bearbeitet. | UUID der Anweisung. |
| Agent | Die Person, die in einer ALM-Teilnehmeranweisung dargestellt wird. | Verwenden Sie die registrierte E-Mail in `mbox`, dem `mailto:` vorangestellt ist. |
| Person | Die kombinierte Informationsantwort von GET/Agents. | Identitätswerte werden in Arrays wie `mbox` angezeigt. |
| Verb | Ereignissen, z. B. abgeschlossenen oder beantworteten Dokumenten. | Ein Vokabular-IRI in `verb.id`. |
| Aktivität | Die Erfahrung oder die Lernaktivität. | Ein IRI in `object.id` oder `activityId`. |
| Aktivitätsdefinition | Vom Menschen lesbare und strukturierte Details zu einer Aktivität. | Teil der Aktivität, kein neuer ALM-Kurs. |
| Staatspapier | Bewerbungs-Lebenslauf-/Lesezeichen-/Antwortdaten für einen Agenten und eine Aktivität, mit optionaler Registrierung. | eine eindeutige Status-UUID; das Textkörperschema zu Ihrer Anwendung gehört. |
| Agentenprofil | Ein Anwendungsdokument, das einem Agenten zugeordnet ist. | Eine neue Profil-UUID und ein Agent-Abfragewert. |
| Aktivitätsprofil | Ein Anwendungsdokument, das für eine Aktivität verwendet wird. | Eine neue Profil-UUID und eine Aktivität-IRI. |
| Registrierung | Eine Korrelations-Identifizierung für ein bestimmtes Erlebnis oder einen bestimmten Versuch. | UUID keine ALM-Composite-Registrierungs-ID. |
| ALM-Lernobjekt, Instanz, Registrierung, Modulressource | Der ALM-Kurs und die Teilnehmerzuweisung, die zum Verbinden eines Lernergebnisses verwendet wurden. | Separate v2-IDs sie nicht durch eine Aktivitäts-IRI ersetzen. |

## Kurzreferenz und Rollenmatrix

Die folgenden Pfade sind relativ zur LRS-Basis, die in der xAPI-API-Referenz für Ihr Konto angezeigt wird. Für den US-Verweis ist die Basis `https://captivateprimelrs.adobe.com/api/xapi`. Siehe [Regionen und Kopfzeilen](#authentication-regions-and-request-headers).

OAuth-Geltungsbereiche sind Anwendungszuschüsse, keine Kontorollen. Wenn der Administrator in der Benutzeroberfläche bleibt, wird `admin:xapi` nicht zu einem Token hinzugefügt, und durch Auswählen einer Rolle in der API-Referenz wird ein vorhandenes Token nicht geändert. Behandeln Sie den Administratorzugriff nicht als eine universelle Obermenge des Teilnehmerzugriffs.

| Festlegen | Vorgang | Teilnehmerberechtigung und -grenze | Administratorberechtigung und -begrenzung |
| --- | --- | --- | --- |
| Erklärung | `POST https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi` Der Schauspieler muss der Anrufer sein. | `admin:xapi` actor muss ein registrierter Benutzer im Konto sein. |
| Erklärung | `PUT https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi` Der Schauspieler muss der Anrufer sein. | `admin:xapi` actor muss ein registrierter Benutzer im Konto sein. |
| Erklärung | `GET https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi` Aufruferbezogene Sammlung; Bei individuellen Lesevorgängen wird auch die Identität des Teilnehmers überprüft. Lesezugriffe für ungültige Anweisungen sind eingeschränkt. | `admin:xapi` Kontodatensätze mit unterstützten Filtern. |
| Agents | `GET https://captivateprimelrs.adobe.com/api/xapi/agents` | `learner:xapi` Suche des Agenten für das registrierte Konto. Dies ist kein uneingeschränktes öffentliches Verzeichnis. | `admin:xapi` Suche des Agenten für das registrierte Konto. |
| Aktivität | `GET https://captivateprimelrs.adobe.com/api/xapi/activities` | `learner:xapi` Account-gespeicherte Aktivität von IRI. | `admin:xapi` Account-gespeicherte Aktivität von IRI. |
| Status | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi` der angegebene Agent muss der Anrufer sein; Wählen Sie die UUID über die richtige Anwendungszuordnung aus. | `admin:xapi` zugelassener Kundenbetreuer; Es gelten die Vorbehalte gegen die einmalige UUID-Zuordnung. |
| Status | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi` der angegebene Agent muss der Anrufer sein; UUID des neuen Status. | `admin:xapi` zugelassener Kundenbetreuer; UUID des neuen Status. |
| Status | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi` der angegebene Agent muss der Anrufer sein; Ausgewähltes Dokument erstellen/aktualisieren. | `admin:xapi` zugelassener Kundenbetreuer; Ausgewähltes Dokument erstellen/aktualisieren. |
| Status | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi` der angegebene Agent muss der Anrufer sein; ausdrückliche Genehmigung des Dokuments/der Sammlung. | `admin:xapi` zugelassener Kundenbetreuer; ausdrückliche Genehmigung des Dokuments/der Sammlung. |
| Agentenprofil | `GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. | `admin:xapi` Der angegebene Agent muss im Konto registriert sein. |
| Agentenprofil | `PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. | `admin:xapi` Der angegebene Agent muss im Konto registriert sein. |
| Agentenprofil | `POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. | `admin:xapi` Der angegebene Agent muss im Konto registriert sein. |
| Agentenprofil | `DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. | `admin:xapi` Der angegebene Agent muss im Konto registriert sein. |
| Aktivitätsprofil | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` kontospezifisches Aktivitätsdokument. | `admin:xapi` kontospezifisches Aktivitätsdokument. |
| Aktivitätsprofil | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` kontospezifisches Aktivitätsdokument. | `admin:xapi` kontospezifisches Aktivitätsdokument. |
| Aktivitätsprofil | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` kontospezifisches Aktivitätsdokument. | `admin:xapi` kontospezifisches Aktivitätsdokument. |
| Aktivitätsprofil | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` kontospezifisches Aktivitätsdokument. | `admin:xapi` kontospezifisches Aktivitätsdokument. |
| Informationen | `GET https://captivateprimelrs.adobe.com/api/xapi/about` | Versionserkennung keine teilnehmerspezifischen Daten. | Versionserkennung keine admin-spezifischen Daten. |

**Raten für alle 18 Vorgänge:** Hier wird kein fester Wert für Anforderungen pro Vorgang und Minute festgelegt. Verwenden Sie begrenzte Anforderungsvolumes, berücksichtigen Sie `429` und `Retry-After`, wenn sie zurückgegeben werden, und fragen Sie den ALM-Support nach den für Ihr Konto geltenden Grenzwerten. Verwenden Sie das Fehlen einer angegebenen Rate nicht als Genehmigung für unbegrenzte Anrufe. Dieselbe Regel gilt für jeden Endpunktabschnitt.

**Für beide Rollen einschließen:** Diese xAPI-Vorgänge stellen nicht das Feature &quot;v2 related-resource `include`&quot; bereit. [Die Antwortnavigation](#response-navigation-and-include-support) erläutert die richtigen JSON-Rohformen und die separate v2-Erkennungsdurchleitung.

## xAPI-Modul einrichten und Kurs testen

Die folgenden Modul-/Kursschritte unterstützen verknüpfte Lernobjekt-Workflows. Verwenden Sie für die unabhängige Speicherung von Lebenslaufdaten [Einen Arbeitsablauf vorbereiten](#prepare-a-state-workflow); Eine Kurspublikation oder Registrierung ist nicht nur für diesen Dokumentspeicher erforderlich.

### Integrationsadministrator: registrieren und den Antrag genehmigen

1. Melden Sie sich als Integrationsadministrator an und öffnen Sie **Anwendungen > Registrieren**.
2. Registrieren Sie die Anwendung und die zugelassenen Umleitungsdomänen.
3. Aktivieren Sie die beabsichtigten Lese- und Schreibberechtigungen für die **Teilnehmerrolle xAPI** und/oder die **Administratorrolle xAPI für Lese- und Schreibzugriff**. Gewähren Sie nur, was die Anwendung benötigt.
4. Speichern Sie die Anwendung. Behalten Sie den Client in Ihrer vertrauenswürdigen Integrationsumgebung geheim.
5. Vollständige Autorisierung für die erforderliche `learner:xapi`- oder `admin:xapi`-Erlaubnis für den Kontobereich. Generieren und überprüfen Sie jedes effektive Rollen-Token separat.
6. Wenn die Integration auch Benutzer, Kursressourcen oder Registrierungen über Version 2 erkennt, gewähren Sie die entsprechende `learner:read`- oder `admin:read`-Berechtigung. Ein xAPI-Grant gewährt nicht automatisch v2-Lesezugriffe, und ein v2-Lesezugriff gewährt nicht automatisch xAPI-Zugriff.

Das Ändern einer Anwendungsberechtigung allein ist kein Ersatz für die beabsichtigte genehmigte Finanzhilfe. Beim Aktualisieren eines Tokens darf nicht davon ausgegangen werden, dass ein fehlender Bereich hinzugefügt wird.

### Autor: Aktivitätsmodul erstellen

1. Öffnen Sie den Workflow für die Kurserstellung, und fügen Sie ein **Aktivitätsmodul** hinzu.
2. Wählen Sie in **Typ** **xAPI-basiertes Modul** aus.
3. Geben Sie die Aktivität-IRI ein, die die externe Plattform als `object.id` senden wird, oder lassen Sie ALM eine IRI generieren.
4. Kehren Sie zur Aktivitätsmodul-Seite zurück und kopieren Sie die gespeicherte IRI genau. Die Konfiguration der externen Plattform und des ALM-Moduls bleibt synchronisiert.
5. Publish das Modul und den Kurs über den normalen Authoring-Arbeitsablauf.

Eine IRI identifiziert eine logische Aktivität und muss für die entsprechende Modulkonfiguration eindeutig sein. Verwenden Sie eine IRI nicht für nicht verwandte Module. Arbeitsabläufe für freigegebene Konten und wiederkehrende Zertifizierungen können zu einer anderen IRI führen; das aktuelle Ziel erkennen, anstatt einen alten Wert zu überschreiben.

### Administrator: Teilnehmer und Kursinstanz vorbereiten

1. Bestätigen Sie in **Benutzer > Intern** oder **Benutzer > Extern**, dass der Teilnehmer im Zielkonto registriert und berechtigt ist.
2. Öffnen Sie den Kurs und bestätigen Sie seinen Veröffentlichungsstatus und die beabsichtigte Instanz.
3. Registrieren Sie den Testteilnehmer in dieser Instanz über den normalen Registrierungsarbeitsablauf.
4. Bestätigen Sie, dass es sich bei dem xAPI-Modul um das Zielmodul handelt, und überprüfen Sie andere obligatorische Module, Voraussetzungen, Fristen und Abschlussanforderungen.
5. Wenn es sich um mehrere Registrierungen oder Kursinstanzen handelt, identifizieren Sie die beabsichtigte Registrierung explizit, bevor Sie den Abschluss senden. Eine benutzerdefinierte Registrierungs-UUID alleine wählt keine ALM-Kursinstanz aus. Siehe [6.11 Teilnehmer mit mehr als einer Registrierung für einen Kurs](#learners-with-more-than-one-enrollment-in-a-course).

### Externen Aktivitätsanbieter verbinden

Weisen Sie dem Aktivitätsanbieter den richtigen LRS-Endpunkt, den genehmigten Autorisierungsmechanismus, die Identität des registrierten Teilnehmers und die Modul-Aktivitäts-IRI zu. Eine Tätigkeit IRI ist eine Identifizierung; Es muss sich nicht um dieselbe URL handeln, über die die Schulung geöffnet wird. Fügen Sie keine Inhabertoken in die Aktivitäts-IRI, den Dokumenttext, Erweiterungen oder freigegebene Screenshots ein.

Verwenden Sie für einen einfachen Test mit zugeordneten Modulen die Nutzlast [Abschluss](#complete-an-alm-xapi-module), nachdem Sie das Postfach und die Aktivitäts-IRI ersetzt haben. Lesen Sie die zurückgegebene Anweisung zurück und bestätigen Sie dann das Modulergebnis in ALM. Ein HTTP-Erfolg bestätigt die Anforderungsverarbeitung, nicht, dass alle Kursanforderungen erfüllt wurden.

### Laden Sie den xAPI-Bericht herunter

**Administrator:** Öffnen Sie **Berichte > Excel-Berichte > xAPI-Aktivitätsbericht**. Generieren und laden Sie den Bericht mithilfe der verfügbaren Berichtssteuerelemente herunter. Überprüfen Sie dann den relevanten Teilnehmer, die Aktivität und den Berichtszeitraum. Der Bericht unterscheidet sich vom Teilnehmertranskript und von der Raw-GET-Anweisungsantwort.

**Der Integrationsadministrator:** Workflows für FTP- und Box-Verbindungen können einen **xAPI-Aktivitätsbericht** für eine genehmigte Downstream-Integration generieren oder planen. Konfigurieren Sie das Ziel und den Zeitplan über die Verbindung, nicht über einen nicht dokumentierten Endpunkt in dieser Familie.

Die optionalen `result.response`, beschreibenden Metadaten und benutzerdefinierten Erweiterungen bleiben in abgerufenen Anweisungen nützlich, auch wenn sie nicht als dedizierte Transkriptspalten gerendert werden. Versprechen Sie nicht, dass jeder benutzerdefinierte Schlüssel zu einer separaten ALM-Benutzeroberfläche oder Berichtsspalte wird.

Weitere Informationen zum Arbeitsablauf für die Produkteinrichtung und den Bericht finden Sie unter [xAPI in Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/xapi).

## Authentifizierung, Regionen und Anforderungsheader

### Öffnen Sie die Referenz für Ihre Kontoregion

| Kontobereich | xAPI Swagger-API-Referenz | v2 Swagger API-Referenz zur Unterstützung der Erkennung |
| --- | --- | --- |
| USA | [US xAPI-Referenz](https://learningmanager.adobe.com/docs/primeapi/xapi/) | [US v2 reference](https://learningmanager.adobe.com/docs/primeapi/v2/) |
| EU | [EU xAPI-Referenz](https://learningmanagereu.adobe.com/docs/primeapi/xapi/) | [EU v2 reference](https://learningmanagereu.adobe.com/docs/primeapi/v2/) |
| APAC | [APAC xAPI-Referenz](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/) | [APAC v2 reference](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) |
| Frankreich | [Frankreich xAPI-Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/) | [Frankreich v2 Referenz](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) |

Verwenden Sie den dem Konto zugewiesenen regionalen ALM-Host für die Anmeldung und OAuth-Autorisierung. Verwenden Sie den **LRS-Anforderungshost, der von dieser regionalen xAPI-Referenz angezeigt wird**, für xAPI-Vorgänge. Der ALM-Autorisierungshost und der LRS-Anforderungshost können sich unterscheiden. Hängen Sie diese xAPI-Pfade nicht an `/primeapi/v2` an und leiten Sie nicht vom Hostnamen &quot;EU&quot; oder &quot;APAC LRS&quot; ab, indem Sie den US-Hostnamen bearbeiten.

### Testen in der Swagger-API-Referenz

1. Öffnen Sie die xAPI-Referenz für Ihre Kontoregion. Verwenden Sie bei Bedarf den API-Selektor, um **xAPI** auszuwählen.
2. Wählen Sie in **Rolle auswählen** **Teilnehmer** oder **Administrator** für den zu testenden Vorgang aus.
3. Wählen Sie **Autorisieren** und autorisieren Sie das entsprechende Konto und den xAPI-Bereich. Der Selektor ändert den angezeigten Rollenkontext. das Token wird nicht aktualisiert.
4. Erweitern Sie die beabsichtigte Gruppe und den beabsichtigten Vorgang. Geben Sie die genaue Kopfzeile, die Abfragewerte und den Textkörper ein, die für den Endpunkt erforderlich sind.
5. Wählen Sie **Testen!**. Überprüfen Sie die **Anforderungs-URL**, generiert **Curl**, den Antwortstatus, die Antwortkopfzeilen und den Antworttext. Die generierte Kurve ist nützlich, um zu überprüfen, was gesendet wurde. Für dieses Handbuch ist keine Befehlszeilenanforderung erforderlich.
6. Entfernen Sie Token, persönliche Informationen und geschützte URLs, bevor Sie diese Details freigeben.

**Testen! Eine echte Anforderung wird gesendet.** Verwenden Sie ein Testkonto für Anweisungsschreibvorgänge, Profilaktualisierungen und Löschvorgänge. Wenn im Testformular kein optionales Abfragefeld verfügbar ist, verwenden Sie ein HTTP-API-Tool mit den hier dokumentierten Parametern. erfinden keinen JSON-Anfragekörper für eine reine Abfrage-GET.

### Standardkopfzeilen

Für geschützte xAPI-Vorgänge:

```http
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

Für JSON-Textkörper-Texte senden Sie außerdem Folgendes:

```http
Content-Type: application/json
```

Verwenden Sie für das JSON-Profil und die Statusbeispiele den genauen `application/json`-Medientyp. Durch das Hinzufügen eines Zeichensatzsuffixes ändert sich die Dokumentzusammenführungsbehandlung und es kann zu einem Fehler beim inkompatiblen Medientyp kommen. Verwenden Sie für ein abgerufenes Profil- oder Statusdokument den zurückgegebenen `Content-Type`, um den Parser auszuwählen. Behandeln Sie bei Anweisungen, die mit `attachments=true` angefordert werden, eine `multipart/mixed`-Antwort, anstatt anzunehmen, dass die gesamte Antwort JSON ist.

Verwenden Sie für Profilanfragen mit `If-Match` oder `If-None-Match` ein vertrauenswürdiges Backend oder einen HTTP-API-Client, wenn der Browser das Präflight für den ursprungsübergreifenden Zugriff blockiert. Die LRS-Richtlinie für den Cross-Origin kann diese bedingten Header ablehnen, bevor der Endpunkt die Anforderung erhält. Entfernen Sie keine erforderliche Parallelitätsbedingung, um diese Browsereinschränkung zu umgehen.

Der Vorgang Info kann ohne ein Rollentoken oder einen Anforderungsversionsheader aufgerufen werden. Es wird nur die Versionsfähigkeit angegeben. der Erfolg überprüft nicht die für geschützte Endpunkte erforderlichen Finanzhilfen.

Senden Sie `X-Experience-API-Version` bei jeder geschützten Anforderung. Die Anfrage wird weitergeleitet, je nachdem, ob der Header vorhanden ist, und der Wert wird anschließend überprüft. Eine authentifizierte Anforderung, die den Header auslässt, wird als Legacy-Anforderung behandelt: for-Anweisungen, Aktivitäten und Agents fordert, dass HTTP 400 ohne body zurückgegeben wird. Ein fehlender Header kann daher leicht mit einem Token- oder Parameterproblem verwechselt werden.

### Datenschutz und sichere Änderungen

- Verwenden Sie die individuelle Teilnehmerautorisierung für registrierte, angemeldete Teilnehmer-Workflows. Veröffentlichen Sie kein freigegebenes Teilnehmertoken als anonymen Daten-Feed.
- Administratorautorisierung auf einem vertrauenswürdigen Backend beibehalten und Berechtigungsprüfungen in Ihrer eigenen Anwendung erzwingen.
- Anweisungen, Antworten, Profildokumente, Namen, E-Mails und Anhänge können persönliche oder vertrauliche Informationen enthalten. Erfassen Sie nur genehmigte Details.
- Verwenden Sie eine UUID mit einer neuen Anweisung für ein wirklich neues Ereignis, und verwenden Sie die ursprüngliche UUID erneut, wenn Sie dieses Ereignis überprüfen oder erneut versuchen.
- Versuchen Sie nach einem Timeout kein Lernobjekt mit einer neuen UUID erneut: ein zweites Ereignis kann die Dauer erhöhen oder eine Stufe erneut aktualisieren.
- Verwenden Sie eine neue, eindeutige UUID für jedes Dokument mit unabhängigen Status, Agentenprofil und Aktivitätsprofil. Trennen Sie die UUIDs des Status zwischen Aktivitäten und Registrierungen und erzwingen Sie die Dokumentzuordnung in Ihrer Anwendung. Verwenden Sie keine vom Anrufer bereitgestellten Agent-/Aktivitätswerte als einzigen Isolationsmechanismus für eine wiederverwendete UUID.
- Entfernen Sie benutzerdefinierte Erweiterungen und Dokumente von Tokens und vertraulichen Anwendungen.

## Identifizierungen, Nutzlasten, Seitenumbruch und Einschränkungen

### Woher die einzelnen Identifizierungen kommen

| Eingabe oder Filter | Bezugsquellen | Verwenden und Ersetzen der Regel |
| --- | --- | --- |
| `statementId` oder Anweisung `id` | Das UUID-Array, das von POST /Anweisungen zurückgegeben wird; `statements[].id` aus GET /Anweisungen; oder eine neue, von der Anwendung generierte UUID für den PUT. | Behalten Sie die zurückgegebene UUID bei. Für den PUT muss ein optionaler Textkörper `id` mit der Abfrage-UUID übereinstimmen. |
| `voidedStatementId` | Die UUID der ursprünglichen Anweisung, die vor der Stornierung abgerufen wurde, oder `object.id` der voiding StatementRef. | Dies ist die ungültige ursprüngliche ID, nicht die ID der neuen ungültigen Anweisung. Die Lesezugriff des Teilnehmers auf diesen Filter ist eingeschränkt. |
| `agent`, `actor.mbox` | v2 GET /user für sich selbst oder ein autorisierter Administrator GET /users/{id}; `data.attributes.email` verwenden. GET /Agents stellt kombinierte Personendaten bereit. | Fügen Sie der registrierten E-Mail `mailto:` ein Präfix hinzu und senden Sie den Agent als stringified JSON für eine `agent`-Abfrage. GET /Agents erstellt keinen ALM-Teilnehmer und weist auch keine neue Benutzer-ID zu. |
| `activity`, `activityId`, Aktivität `object.id` | Das gespeicherte Author Activity Module IRI; die korrekte zugehörige v2-Ressource &quot;`attributes.location`&quot;; oder die Aktivitäts-ID in einer bestehenden Anweisung/GET/Aktivitäten-Antwort. | Kopieren Sie die aktuelle IRI exakt. `activity` ist der Name des Anweisungsfilters. `activityId` wird von den Endpunkten des Aktivitäts- und Aktivitätsprofils verwendet. |
| `verb`, `verb.id` | Das ausgewählte xAPI-Vokabular, z. B. der von ADL abgeschlossene IRI oder ein vorhandenes `statements[].verb.id`. | In diesen sieben Sätzen gibt es keinen Endpunkt für die Verbliste. Bewahren Sie das Vokabular IRI und seine Bedeutung. |
| Agent/Aktivität `profileId` | Eine neue, von der Anwendung generierte UUID beim Erstellen eines Dokuments; GET Sie dann den entsprechenden Profilendpunkt ohne `profileId`, um die gespeicherten UUIDs aufzulisten. | Es ist kein Profils-UUID-Ausstellungsendpunkt vorhanden. Speichern Sie separate UUIDs für separate Dokumente und verwenden Sie nur die UUID des zu aktualisierenden Dokuments erneut. |
| `stateId` | Generieren einer neuen Anwendungs-UUID für ein Statusdokument GET /activities/state ohne stateId listet entsprechende gespeicherte UUIDs auf. | Kein Ausgabenendpunkt für &quot;Status-ID&quot;. Behalten Sie eine eindeutige UUID und die richtige Konto-/Agent-/Aktivität-/Registrierungszuordnung für jedes unabhängige Dokument bei. |
| `registration`, `context.registration` | Die vom Aktivitätsanbieter zugewiesene Registrierungs-UUID oder `context.registration` aus einer zuvor abgerufenen Anweisung. | Es gibt keinen Registrierungserstellungsendpunkt in dieser Familie. Behalte immer eine UUID für das Erlebnis, das du miteinander in Beziehung setzen willst. Ersetzen Sie keine ALM-Registrierungs-ID. |
| ALM-Kurs-ID | v2 GET /learningObjects oder eine autorisierte Kursdetailanzeige. | Nur zur Unterstützung der Einrichtung, z. B. `course:70001`. Es handelt sich nicht um die xAPI-Aktivitäts-IRI. |
| ID der ALM-Kursinstanz | Die `instances`-Beziehung oder die eingeschlossene Instanz im gelesenen Kursdetail. | Wählen Sie die gewünschte Instanz aus. Die öffentliche ID ist keine Registrierungs-UUID. |
| ALM-Registrierungs-ID | Teilnehmer: v2 GET /enrollments. Administrator: v2 GET /users/{id}/enrollments. | Verwenden Sie den entsprechenden rollenspezifischen Registrierungsendpunkt. Teilen Sie keine zusammengesetzte Registrierungs-ID, um eine xAPI-Identität herzustellen. |
| Modul-/Ressourcen-ID | Die Kursinstanz &quot;`loResources`&quot; und die Beziehung jedes Moduls &quot;`resources`&quot; in Version 2. | Verwenden Sie es, um das richtige Modul und seine IRI zu finden. Verwenden Sie diese zusammengesetzte ID nicht als xAPI-Objekt-ID. |
| Kontextaktivitäts-IDs und benutzerdefinierte Erweiterungsschlüssel | Ihr Vokabular des genehmigten Aktivitätsanbieters, der vorhandene Kontext in einer abgerufenen Anweisung oder ein Namespace, den Ihre Organisation steuert. | Kein Endpunkt in diesen Sätzen gibt benutzerdefinierte Vokabular-IRIs aus. Ein Erweiterungsschlüssel ist eine IRI, keine ALM-Objekt-ID. |
| Anhang `fileUrl`, `length`, `sha2` | Ihr genehmigter Beweisspeicher, die genaue Dateibytelänge und der Hash dieser Bytes. | Hier stellt kein Endpunkt gültige Anhangsmetadaten her. Ersetzen Sie alle Werte gleichzeitig, wenn sich die Datei ändert. |

[In der v2 Discovery-exemplarischen Vorgehensweise &#x200B;](#discover-the-module-iri-through-v2) wird die genaue Navigation `data`, `attributes`, `relationships` und `included` angezeigt. Diejenigen, die Lesevorgänge unterstützen, benötigen einen eigenen v2-Bereich.

### Abfragewerte und Textkörperfamilien

xAPI verwendet Raw-Anweisung und Dokument-JSON, keine Umhüllung der Version 2 `data.type.attributes`. Beispiele für GET und DELETE sind nur **Abfragen: kein**-Text. POST /Anweisungen akzeptiert ein Statement-Objekt oder ein Array. PUT /statement akzeptiert ein Statement-Objekt. Die Profil-PUT/POST und die Status-PUT/POST akzeptieren das Anwendungsdokument selbst, keinen obligatorischen `content`-Wrapper. Verwenden Sie ein JSON-Stammobjekt für die genauen JSON-Dokumentbeispiele. geschachtelte Arrays sind zulässig. In diesem Bereich mit sieben Sätzen ist kein PATCH-Vorgang vorhanden.

Der logische Wert einer `agent`-Abfrage lautet beispielsweise:

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

URL-codieren den vollständigen JSON-Wert einmal, wenn er in einer Abfragezeichenfolge platziert wird. Boolesche Werte als `true`/`false` und numerische Werte als Zahlen in JSON beibehalten; zitieren Sie sie nicht. Verwenden Sie Arrays, in denen die Nutzlast Arrays definiert, einschließlich `attachments` und `contextActivities.parent`, `grouping`, `category` und `other`.

### Seitenumbruch für Anweisungen und Sortierung

| Parameter oder Verhalten | Regel |
| --- | --- |
| `limit` | Der effektive Standardwert ist 5. Für fehlende, Null- oder negative Werte wird die Standardeinstellung verwendet. einen positiven Grenzwert für vorhersehbares Paging senden. Ein universelles positives Maximum wird hier nicht festgelegt. |
| `offset` | Der Standardwert ist 0. Nicht positive Werte beginnen bei 0. Befolgen Sie vorzugsweise die zurückgegebene `more`-URL, um die nächste Abfrage neu zu erstellen. |
| `ascending` | Der Standardwert ist `false`: speicherzeitabsteigend. `true` Anforderungen in aufsteigender Speicherzeit. |
| `since` | Wählt Anweisungen aus, die streng nach dem angegebenen Zeitstempel gespeichert sind. |
| `until` | Wählt Anweisungen aus, die bei oder vor dem angegebenen Zeitstempel gespeichert sind. |
| `more` | eine Fortsetzungs-URL, die Offset-basierte Parameter enthält; kann fehlen, wenn keine Fortsetzung angegeben wird. Auf eine ganze Seite kann weiterhin eine leere Seite folgen. |
| Gleiche Speicherzeiten | Nehmen Sie keine stabile sekundäre Reihenfolge für Datensätze mit der gleichen gespeicherten Zeit an. |
| Cursor, Sortieren, Einschließen | Fügen Sie `page[cursor]`, `page[limit]`, `page[offset]`, `sort` oder `include` nicht zu einer xAPI-Anweisungs-GET hinzu. Es handelt sich nicht um diese Endpunktparametersyntax. |

Eine `more`-URL ist kein dauerhafter Synchronisierungs-Prüfpunkt. Bevor Sie die Autorisierung weiterleiten, überprüfen Sie den HTTPS-Host, den öffentlichen Pfad und die Abfrageparameter anhand der für Ihre Kontoregion genehmigten Endpunkte. Eine Fortsetzung kann einen anderen Adobe LRS-Hostnamen als die API-Referenz verwenden. Wenn dieser Hostname nicht für Ihre Integration genehmigt wurde, behalten Sie den bekannten HTTPS-LRS-Endpunkt bei und wenden Sie die validierte Paging-Abfrage auf denselben Pfad `https://captivateprimelrs.adobe.com/api/xapi/statements` an. senden Sie kein Token an einen nicht verifizierten Ursprung. Behalten Sie alle zurückgegebenen Filter und den aktualisierten Offset bei.

Verwenden Sie für die inkrementelle Extraktion ein genehmigtes begrenztes Speicherzeitfenster, bewahren Sie die UUIDs der Anweisung für die Deduplizierung auf, folgen Sie jeder validierten Fortsetzung, und berücksichtigen Sie späte Sichtbarkeit und Aufzeichnungen zur gleichen Zeit. Verwenden Sie das Lernobjekt &quot;`timestamp`&quot; nicht so, als wäre es der gespeicherte LRS-Zeitfilter.

Profil- und Status-ID-Listen haben keine gelegt Seitengröße, Offset-, Cursor- oder Sortierparameter. Die optionale `since`-Funktion filtert die Aktualisierungszeit des Dokuments. Bei der Auswahl der Statusliste werden auch der Agent, die Aktivität und die optionale Registrierung verwendet. Wenn die Registrierung ausgelassen wird, können die entsprechenden Dokumente registrierungsübergreifend vorhanden sein. Agenten- und Aktivitätsdetails sind keine paginierten Sammlungen.

### Nutzlastgröße und Stapelsicherheit

Hier wird keine Stapelanzahl für universelle Anweisungen, kein Anweisungsbyte oder kein Maximum für Profile-Byte festgelegt. Halten Sie die Stapel klein und die Nutzdaten fokussiert, und befolgen Sie dann die Kontoanleitung und die zurückgegebenen Fehler. Aktivitätsprofilschreibvorgänge können einen übergroßen Textkörper mit `403` ablehnen. nicht denselben numerischen Schwellenwert für jedes Konto oder für Agentenprofile annehmen.

Senden Sie keinen gemischten Stapel neuer Anweisungen und zuvor gespeicherter Anweisungs-IDs, vorausgesetzt, jedes Element wird verarbeitet. Eine vorhandene vergleichbare ID kann `204` ohne das normale Array der neuen ID zurückgeben. Überprüfen Sie die beabsichtigten IDs nach einem Wiederholungsversuch oder einer ungewöhnlichen Antwort. Ein leeres POST-Array kann `200` mit `[]` zurückgeben. Dies weist nicht darauf hin, dass ein Abschlussereignis aufgetreten ist.

### Regeln für die Profilzusammenführung und Parallelität

| Vorgang | Verhalten |
| --- | --- |
| PUT, neue UUID | Geben Sie `If-None-Match: *` für die reine Erstellen-Verwendung an. Das PUT eines neuen, nicht bedingten Dokuments schlägt fehl. |
| PUT, vorhandene UUID | Lesen Sie das Dokument und verwenden Sie den exakt zitierten ETag in `If-Match` erneut. Konflikte bei einer nicht bedingten Aktualisierung ein veraltetes Tag die Vorbedingung nicht erfüllt. |
| PUT oder POST des Profils, exakt `application/json` | JSON-Tasten der obersten Ebene für eine langsame Zusammenführung. Neue Werte überschreiben dieselben Schlüssel. Es bleiben keine Tasten der obersten Ebene erhalten. Verschachtelte Objekte und Arrays werden auf der obersten Ebene ersetzt und nicht rekursiv zusammengeführt. |
| PUT oder POST des Profils, anderer Inhaltstyp | Ersetzen von Raw-Inhalten anstelle der JSON-Zusammenführungsregel. Das Wechseln zwischen JSON- und Nicht-JSON-Inhalten kann fehlschlagen. |
| Profil-POST | Erzwingt keine Bereitstellung von `If-Match` oder `If-None-Match`. Bevorzugen Sie PUT für geschützte Updates. |
| Profil-DELETE | Erzwingt diese bedingten Kopfzeilen nicht. Bestätigen Sie das gewünschte Dokument vor dem Löschen. |
| Profil-GET, fehlende UUID | Eine erfolgreiche Antwort kann keinen Dokumenttext haben. Behandeln Sie ein leeres `200` nicht als ein ausgefülltes JSON-Dokument. |

Die Statusaktualisierungssemantik ist von der Profilsemantik getrennt: PUT erstellt eine neue Status-UUID und verursacht Konflikte, wenn sie bereits vorhanden ist. POST erstellt/aktualisiert sie. Wenden Sie keine Profil-ETag-Aktualisierungsbedingungen auf den Status an. Informationen zum Umfang der JSON-Zusammenführung und -Löschung finden Sie unter [Status](#state).

## Vollständige Nutzlast und JSON-Feldverweis

### ALM xAPI-Modul abschließen

**Methode und Pfad:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements` auf der Konto-LRS-Basis. **Haupttext:** eine Raw-JSON-Anweisung. **Berechtigung:** `learner:xapi` für den authentifizierten Teilnehmer oder `admin:xapi` für einen autorisierten Teilnehmerworkflow mit demselben Konto.

**Voraussetzungen:** ein registrierter Teilnehmer, eine berechtigte Registrierung in der beabsichtigten Kursinstanz und ein veröffentlichtes xAPI-Aktivitätsmodul, dessen gespeicherte IRI genau `object.id` entspricht. Ersetzen Sie `xyzuser@example.com` durch die registrierte Teilnehmer-E-Mail und ersetzen Sie den Beispiel-Aktivitäten-IRI durch den gespeicherten Modul-IRI. Diese Beispielwerte sind nicht unbedingt in Ihrem Konto vorhanden.

**JSON, das zum Einfügen bereit ist:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Die Anweisung zeichnet eine abgeschlossene, erfolgreiche Aktivität mit den angegebenen Punktzahlen auf. `result.completion` und `result.success` drücken unterschiedliche Fakten aus: abgeschlossen und bestanden hat. Eine Punktzahl allein ist keine Abschlussinstruktion.

**Ergebnis bestätigen:**
1. Prüfen Sie die Antwort der POST und behalten Sie die zurückgegebene UUID der Anweisung bei. Eine normale Antwort auf eine neue Anweisung ist ein JSON-UUID-Array.
2. UUID mit GET /statement?statementId={returned-uuid}; lesen Überprüfen Sie den Akteur, die Aktivität IRI, das Ergebnis, den Zeitstempel und die gespeicherte Zeit.
3. Bestätigen Sie das Ergebnis des Zielmoduls und die Kursinstanz im Teilnehmer-/Kursarbeitsablauf. Andere erforderliche Module können den Kurs unvollständig halten.
4. Lassen Sie den Administrator den xAPI-Aktivitätsbericht für den entsprechenden Zeitraum generieren und das aufgezeichnete Erlebnis auswerten.

### Jeder Schlüssel in der Abschlussprobe

| JSON-Pfad | Typ | Beispielwert und Verwendungszweck |
| --- | --- | --- |
| `verb` | Einspruch | Enthält die Aktion. |
| `verb.id` | IRI-Zeichenfolge | ADL abgeschlossen identifiziert die Abschlussaktion; ihn nicht durch Anzeigetext ersetzen. |
| `actor` | Einspruch | Identifiziert die Person, deren Erfahrung aufgezeichnet wird. |
| `actor.mbox` | Zeichenfolge | `mailto:xyzuser@example.com` registrierte ALM-E-Mail mit dem Präfix mailto. |
| `actor.objectType` | Zeichenfolge | `Agent` die für die Vervollständigung dieses Moduls verwendete Personendarstellung. |
| `object` | Einspruch | Die abgeschlossene Lernaktivität. |
| `object.id` | IRI-Zeichenfolge | Die gespeicherte xAPI-Modul-Aktivitäts-IRI, keine Kurs-ID, Ressourcen-ID oder Registrierungs-ID. |
| `object.objectType` | Zeichenfolge | `Activity` unterscheidet es von einem Agent-, StatementRef- oder SubStatement-Objekt. |
| `result` | Einspruch | Gemessenes Ergebnis im Zusammenhang mit dieser Aktivität. |
| `result.score` | Einspruch | Übermittelte Bewertungswerte; sie selbst markiert nicht den Abschluss. |
| `result.score.max` | Tage | 100 ist die obere Grenze der Rohpunktskala. |
| `result.score.min` | Tage | 30 ist die Untergrenze der Rohpunktskala. Es ist keine Mindestpunktzahl für das Bestehen. |
| `result.score.raw` | Tage | 70 ist die erreichte Rohpunktzahl. Wenn Grenzen angegeben werden, müssen sie innerhalb dieser Grenzen liegen. |
| `result.score.scaled` | Tage | 0,77 ist ein separat beiliegendes normalisiertes Ergebnis. Der zulässige Bereich liegt zwischen -1 und 1. bei einem normalen Prozentwert entspricht er 77 %. ALM leitet sie nicht von den drei Rohpunktzahlen in dieser Anforderung ab. |
| `result.success` | boolesch | `true` gibt an, dass der Teilnehmer die beabsichtigte Erfolgsbedingung bestanden oder erreicht hat. |
| `result.completion` | boolesch | `true` gibt an, dass die Aktivität abgeschlossen ist. |

**Konsistenz der Punktzahl:** In diesem Beispiel wird eine Rohpunktzahl von 70 und eine skalierte Punktzahl von 0,77 beibehalten. Sendet diese nur dann zusammen, wenn sie die Bewertungsrichtlinien eurer externen Plattform korrekt wiedergeben. Wenn Ihre Absicht einfach 70 % ist, wählen Sie den entsprechenden skalierten Wert von 0,70 aus. Die API interpretiert &quot;`min: 30`&quot; nicht erneut als ein Kennzeichen oder berechnet einen skalierten Punktwert für Sie.

### Beschreibende Informationen, Kontext und benutzerdefinierte Ergebnisse hinzufügen

Im folgenden Beispiel werden dieselben Vervollständigungs- und Bewertungswerte beibehalten und optionale Eigenschaften hinzugefügt. Es ist ein separates Beispiel für die gleiche Payload-Design, nicht ein zweites Ereignis, um unmittelbar nach dem ersten zu posten. Ersetzen Sie die UUID und die Zeitstempel durch die Werte des realen Ereignisses, und verwenden Sie nur die optionalen Felder, die für Ihre Integration relevant sind. Lassen Sie die Serververwaltung von `stored` und normalerweise `authority` aus der Anforderung aus.

**Methode und Pfad:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Berechtigungen und erforderliche Module:** sind identisch mit Abschnitt 6.1. Die IRIs der benutzerdefinierten `example.com`-Erweiterung veranschaulichen ein Anwendungsschema. ersetzen Sie sie mit Ihrem zugelassenen Vokabular. IRIs mit Kontextaktivität beschreiben das Erlebnis und erstellen oder registrieren keinen ALM-Kurs.

**Einfügefähiges erweitertes JSON:**

```json
{
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {
      "en-US": "completed"
    }
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent",
    "name": "Jordan Learner"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safe equipment operation"
      },
      "description": {
        "en-US": "Complete the external equipment safety module."
      },
      "type": "http://adlnet.gov/expapi/activities/lesson",
      "moreInfo": "https://example.com/module-guides/safe-operation",
      "extensions": {
        "https://example.com/xapi/extensions/module-category": "safety",
        "https://example.com/xapi/extensions/content-version": "2.0"
      }
    }
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true,
    "duration": "PT12M30S",
    "extensions": {
      "https://example.com/xapi/extensions/attempt-number": 1,
      "https://example.com/xapi/extensions/competency-breakdown": {
        "procedure": 0.8,
        "judgement": 0.7
      },
      "https://example.com/xapi/extensions/feedback": "All required safety steps completed."
    }
  },
  "context": {
    "registration": "6a170993-6b78-4c77-9399-1f1a62a478ca",
    "platform": "External learning platform",
    "language": "en-US",
    "revision": "2.0",
    "contextActivities": {
      "parent": [
        {
          "id": "https://example.com/xapi/courses/equipment-safety",
          "objectType": "Activity"
        }
      ],
      "grouping": [
        {
          "id": "https://example.com/xapi/programs/onboarding",
          "objectType": "Activity"
        }
      ],
      "category": [
        {
          "id": "https://example.com/xapi/profiles/safety-training",
          "objectType": "Activity"
        }
      ],
      "other": [
        {
          "id": "https://example.com/xapi/campaigns/new-starter-training",
          "objectType": "Activity"
        }
      ]
    },
    "extensions": {
      "https://example.com/xapi/extensions/delivery-mode": "external-platform",
      "https://example.com/xapi/extensions/tags": [
        "onboarding",
        "safety"
      ]
    }
  },
  "timestamp": "2026-01-15T10:30:00.000Z",
  "version": "1.0.3"
}
```

**Bestätigen:** behält die UUID bei und liest die exakte Anweisung durch diese ID. Überprüfen Sie die hinzugefügten Metadaten und das gewünschte Modulergebnis separat. Benutzerdefinierte Erweiterungen fügen nicht automatisch ALM-Benutzeroberflächenspalten hinzu oder erstellen neue Grading-Regeln.

### Optionale Eigenschaften der obersten Ebene

| Eigenschaft | Typ | Zweck und Verwendung von ALM |
| --- | --- | --- |
| `id` | UUID-Zeichenfolge | Vom Client zugewiesene Anweisungsidentität für die Verfolgung und Wiederholungsversuche. POST kann sie zuweisen, wenn sie nicht angegeben wird. PUT verwendet eine erforderliche Abfrage-UUID. |
| `timestamp` | ISO-Datums-/Uhrzeitzeichenfolge | Wenn die Erfahrung aufgetreten ist. Verwenden Sie einen UTC-Wert mit Millisekunden, z. B. `2026-01-15T10:30:00.000Z`. Wenn nicht angegeben, wird die aktuelle Zeit angegeben. Verwenden Sie die Ereigniszeit, kein fertiggestelltes Registrierungsdatum. |
| `stored` | ISO-Datums-/Zeitzeichenfolge in Antworten | Wenn das LRS den Datensatz gespeichert hat. Für eine öffentliche Schreiboperation stellt ALM diesen Wert bereit. versuchen Sie nicht, es zu aktualisieren. |
| `version` | Zeichenfolge | xAPI, Anweisungsversion `1.0.3` verwenden. Wenn nicht angegeben, stellt ALM die xAPI-Version bereit. |
| `authority` | Agent oder Gruppe | Attribution der eingereichten Unterlagen. Normalerweise lassen Sie es aus und erlauben Sie ALM, die authentifizierten Submitter-/Anwendungsinformationen auszufüllen. Dies ist keine Möglichkeit, sich als Teilnehmer auszugeben oder eine Autorisierung zu erteilen. |
| `attachments` | Array von Anhangsmetadaten | Belege im Zusammenhang mit einer Erklärung. Siehe Tabelle mit Anhangsfeldern; Eine Dateireferenz ist kein von ALM ausgestelltes Abzeichen oder Zertifikat. |
| `result` | Einspruch | Optional für allgemeine Lerndatensätze. Geben Sie das entsprechende Ergebnis für einen ALM-Modul-Ergebnisarbeitsablauf an. Die ausgelassenen Eigenschaften &quot;Abschluss&quot;, &quot;Erfolg&quot; und &quot;Punktzahl&quot; werden nicht zu &quot;false&quot; oder &quot;null&quot;, nur weil der DTO für die Anweisung vorhanden ist. |
| `context` | Einspruch | Optionale Informationen, die diese Veranstaltung mit dem weiteren Erlebnis verbinden. |
| Willkürliche Eigenschaften der obersten Ebene | kein unterstützter Erweiterungsspeicherort | Fügen Sie keine `attributes`, `extensions`, `voided` oder nicht zugehörige benutzerdefinierte Eigenschaft der obersten Ebene hinzu. Benutzerdefinierte Daten unter den definierten Speicherorten für Erweiterungen bereitstellen. |

### Agent-, Verb- und Aktivitätseigenschaften

| Eigenschaft | Typ | Zweck und Einschränkungen |
| --- | --- | --- |
| `actor.name` | Zeichenfolge | Optional ein lesbarer Name. Ein ALM-Benutzer wird nicht identifiziert oder umbenannt. |
| `actor.mbox` | Zeichenfolge | Registrierte Postfachidentität für die ALM-Teilnehmeranweisung. Verwenden Sie eine unterstützte Identität, nicht konkurrierende Identifizierungen. |
| `actor.objectType` | Zeichenfolge | Verwenden Sie `Agent` in den Abschlussbeispielen. Eine Gruppe ist kein Ersatz für einen zugeordneten Teilnehmerabschluss. |
| `verb.id` | IRI-Zeichenfolge | Stabile Vokabelidentität der Aktion. |
| `verb.display` | Sprachkarte | Optionaler lokalisierter Aktionstext, z. B. `{"en-US":"completed"}`. |
| `object.id` | IRI-Zeichenfolge | Stabile Aktivitätsidentität. Kopieren Sie den gespeicherten ALM-Modul-IRI, wenn Sie dieses Modul aktualisieren. |
| `object.objectType` | Zeichenfolge | `Activity` für das Abschlussbeispiel. Wird das Aktivitätsformular für ein aktivitätsgeformtes Objekt nicht angegeben, wird es verwendet. |
| `object.definition` | Einspruch | Optionale deskriptive Daten/Interaktionsdaten zu dieser logischen Aktivität. |
| `object.definition.name` | Sprachkarte | Lokalisierter Aktivitätstitel. Der ALM-Kurs wird nicht umbenannt. |
| `object.definition.description` | Sprachkarte | Lokalisierte Aktivitätsbeschreibung. |
| `object.definition.type` | IRI-Zeichenfolge | Vokabelaktivitätstyp, z. B. Lektion, Bewertung oder cmi.interaction; kein ALM-Kurstyp-Parameter. |
| `object.definition.moreInfo` | URL-Zeichenfolge | Ein vom Menschen lesbarer Informationsspeicherort, der von der Activity-Identifizierung getrennt ist. |
| `object.definition.extensions` | IRI-codiertes JSON-Objekt | Benutzerdefinierte Aktivitätsdefinitionsmetadaten. |
| `object.definition.interactionType` | Zeichenfolge | Interaktionskategorie für Fragen-/Interaktionsdatensätze. Verwenden Sie die unten beschriebenen übereinstimmenden unterstützten Interaktionswerte. |
| `object.definition.correctResponsesPattern` | Zeichenfolgen-Array | Antwortmuster für eine Interaktion. Fügen Sie bei der Bereitstellung korrekter Antwortmuster einen Interaktionstyp hinzu. |
| `object.definition.choices` | Anordnung von Komponenten | Auswahloptionen für eine Auswahl- oder Sequenzierungsinteraktion. |
| `object.definition.scale` | Anordnung von Komponenten | Skalierungsoptionen für eine ähnliche Interaktion. |
| `object.definition.source` | Anordnung von Komponenten | Quellkomponenten für passende Interaktionen. |
| `object.definition.target` | Anordnung von Komponenten | Zielkomponenten für passende Interaktionen. |
| `object.definition.steps` | Anordnung von Komponenten | Schritte für Leistungsinteraktionen. |
| Komponente `id` | Zeichenfolge | Eine vom Aktivitätsanbieter definierte lokale Auswahl-/Skalierungs-/Schrittweite-Identifizierung. Es handelt sich nicht um eine Anweisungs-UUID oder eine ALM-Benutzer-ID. |
| Komponente `description` | Sprachkarte | Lokalisierte Beschreibung dieser Interaktionskomponente. |
| Sprachzuordnungsschlüssel, z. B. `en-US` | Sprachflagge | Sprachliche Identifizierung. Jeder Wert ist eine Zeichenfolge. Eine Sprachzuordnung ist kein reiner Textwert. |

Verwenden Sie für ALM-Teilnehmeranweisungen und Agent-Profilvorgänge die registrierte `mbox`-Identität. Nur `mbox` wird für den Darsteller unterstützt: Eine `account`-, `openid`- oder `mbox_sha1sum`-Identität, die aus einem allgemeinen xAPI-Beispiel kopiert wurde, wird mit HTTP 400 und einem leeren Text abgelehnt. Das Postfach muss einem aktiven Benutzer im selben Konto gehören, und ein Teilnehmer-Token muss das Postfach des Teilnehmers selbst verwenden. Eine vom Server ausgefüllte Berechtigung oder ein Personenmodell können ein anderes Identitätsbild haben.

Die für xAPI-Interaktionsdefinitionen verwendeten Interaktionswerte umfassen `true-false`, `choice`, `fill-in`, `long-fill-in`, `matching`, `performance`, `sequencing`, `likert`, `numeric` und `other`. Halten Sie die Antwortcodierung und Komponenten-Arrays mit der ausgewählten Interaktion konsistent. Ein Datensatz auf Fragenebene schließt nicht allein das ALM-Modul ab, dessen IRI die gesamte Schulung identifiziert.

### Ergebniseigenschaften und Lernoffekte

| Eigenschaft | Typ | Zweck und Verhalten |
| --- | --- | --- |
| `result.completion` | boolesch | Abschlussstatus für die zugeordnete Aktivität/das zugeordnete Modul. Ziehen Sie es nicht aus einer Punktzahl. |
| `result.success` | boolesch | Erfolgs-/Erfolgsstatus, getrennt vom Abschluss. |
| `result.score.scaled` | Tage | Normalisierter Punktwert; muss zwischen -1 und 1 liegen. Geben Sie einen nicht negativen Teil für ein normales Ergebnis in Prozent an. |
| `result.score.raw` | Tage | Erzielte Punktzahl auf der Anbieterskala. |
| `result.score.min` | Tage | Unformatierte Untergrenze, kein Durchlassschwellenwert. |
| `result.score.max` | Tage | Raw-Scale-Obergrenze. Max. auf min oder höher halten und innerhalb der bereitgestellten Grenzen rohen. |
| `result.response` | Zeichenfolge | Antwort des Teilnehmers oder aktivitätsspezifische Antwort. Dies bereichert die Aufzeichnung; Es handelt sich nicht um einen automatischen ALM-Quizfrage-Konfigurationsendpunkt. |
| `result.duration` | Zeichenfolge der ISO-Dauer | Verstrichene Zeit, zum Beispiel `PT12M30S` für 12 Minuten 30 Sekunden. Für ein zugeordnetes Modulergebnis kann die Dauer der akkumulierten Lernzeit hinzugefügt werden. |
| `result.extensions` | IRI-codiertes JSON-Objekt | Benutzerdefinierte Ergebnisdaten. Eine von ALM erkannte Grading-Erweiterung kann eine andere Wirkung haben als Ihre eigene beschreibende Erweiterung. |

Verwenden Sie für die Modullernzeit verstrichene Stunden/Minuten/Sekunden anstelle von Kalendermonaten oder -jahren. Verwenden Sie zum Codieren des Fortschritts keine Punktzahl, senden Sie keine Dauer als nicht qualifizierte Zahl und wiederholen Sie kein Ereignis unter einer neuen UUID, nur um den Abschluss zu überprüfen.

ALM löst Teilnehmer, Kurs, Modul und Kursinstanz, bevor das Modulergebnis angewendet wird. Ein übereinstimmendes Ergebnis kann den Lernbeginn markieren, die angegebenen Werte für Abschluss, Erfolg/Punktzahl aktualisieren, Dauer hinzufügen und Abschlussprüfungen auslösen. Es kann noch andere Kursanforderungen geben. Versprechen Sie nicht, dass ein gespeichertes Ergebnis einem abgeschlossenen Kurs entspricht.

**Was entscheidet über den Modulfortschritt.** Die `verb`-Anweisung wird nicht zum Aktualisieren des Modulfortschritts verwendet. Jede Anweisung, deren `object.id` mit der Aktivitäts-IRI eines Moduls übereinstimmt und die ein `result` trägt, kann dieses Modul für die aufgelöste Teilnehmer- und Kursinstanz aktualisieren:

- `result.completion: true` markiert das Modul als abgeschlossen und zeichnet die Anweisung `timestamp` als Abschlussdatum auf. Eine spätere Anweisung mit `result.completion: false` ersetzt den gespeicherten Abschlussstatus. Senden Sie daher nicht `completion: false` für ein Modul, das der Teilnehmer bereits abgeschlossen hat, es sei denn, Sie beabsichtigen diese Änderung.
- `result.success` und die `result.score`-Werte ersetzen die aus früheren Anweisungen gespeicherten Werte. `result.duration` wird der akkumulierten Zeit hinzugefügt.
- Die erste Anweisung mit einer `result` für ein Modul, das nicht gestartet wurde, zeichnet die Anweisung `timestamp` als Startdatum auf.

**Wie die Kursinstanz ausgewählt wird.** Beim Senden verwendet ALM die Erweiterung &quot;`courseInstanceId`&quot; in &quot;`object.definition.extensions`&quot; (ein IRI, der in &quot;`/object/extensions/courseInstanceId`&quot; endet; fragen Sie den ALM Support nach dem genauen IRI für Ihre Umgebung). Andernfalls verwendet ALM die einzige Registrierung des Teilnehmers für den Kurs. Wenn der Teilnehmer keine oder mehrere Registrierungen hat, kann ALM keine Instanz auswählen. Die Anforderung ist weiterhin mit einer normalen Antwort erfolgreich, und die Anweisung wird gespeichert, aber das Modulergebnis ist **nicht** aktualisiert. Wenn ein Teilnehmer mehr als eine Registrierung für einen Kurs hat, einschließlich einer zusätzlichen Registrierung, die durch mehrere Registrierungen erstellt wurde, senden Sie immer die Erweiterung `courseInstanceId`. Siehe [6.11 Teilnehmer mit mehr als einer Registrierung für einen Kurs](#learners-with-more-than-one-enrollment-in-a-course).

### Kontexteigenschaften

| Eigenschaft | Typ | Zweck und Einschränkungen |
| --- | --- | --- |
| `context.registration` | UUID-Zeichenfolge | Korreliert verwandte Anweisungen für eine Erfahrung oder einen Versuch. Es handelt sich nicht um eine ALM-Registrierungs-ID oder einen automatischen Instanzschalter. |
| `context.instructor` | Agent oder Gruppe | Der Kontext des Kursleiters. Die Validierung des Akteurs gilt auch für diese Identität: Ein Administrator kann einen berechtigten Beauftragten für dasselbe Konto verwenden. Ein Teilnehmer darf dieses Feld nicht verwenden, um eine ansonsten nicht autorisierte Agentenidentität einzureichen. |
| `context.team` | Gruppe | Teamkontext; Mitglieder unterliegen weiterhin unterstützten Identitäts- und Berechtigungsprüfungen. Fügen Sie keine Gruppenidentitäten in das Beispiel für die Vervollständigung der Grundlinie der Teilnehmer ein, ohne den beabsichtigten Arbeitsablauf zu testen. |
| `context.contextActivities` | Einspruch | Aktivitätszuordnungen mit den vier unten stehenden Arrays. |
| `context.contextActivities.parent` | Tätigkeitsfeld | Eine Aktivität, die direkt einen Inhalt enthält, z. B. den externen Kurs, der diese Lektion enthält. |
| `context.contextActivities.grouping` | Tätigkeitsfeld | Größere Assoziationen, wie z. B. ein Programm oder eine organisatorische Lerngruppierung. |
| `context.contextActivities.category` | Tätigkeitsfeld | Eine Kategorie-/Profilvokabular, die die Anweisungskonvention beschreibt; kein ALM-Benutzerprofildokument. |
| `context.contextActivities.other` | Tätigkeitsfeld | Zusätzliche Aktivitätszuordnungen, die nicht durch die vorhergehenden Kategorien dargestellt werden. |
| Kontextaktivität `id` und `objectType` | IRI-Zeichenfolge und -Zeichenfolge | Dieselben Aktivitätsidentitätsfelder, die in `object` verwendet werden. In diesen Beispielen wird `objectType: Activity` verwendet. |
| `context.revision` | Zeichenfolge | Überarbeitung des erfahrenen Inhalts. Eine ALM-Modulversion wird dadurch nicht geändert. |
| `context.platform` | Zeichenfolge | Die Plattform, auf der das Erlebnis aufgetreten ist. |
| `context.language` | Sprach-Tag-Zeichenfolge | Die Sprache der Erfahrung, z. B. `en-US`. Die Voreinstellung der Benutzeroberfläche für Teilnehmer wird dadurch nicht geändert. |
| `context.statement` | StatementRef-Objekt | Verweis auf eine andere damit zusammenhängende Erklärung; Verwenden Sie die echte UUID und `objectType: StatementRef`. |
| `context.extensions` | IRI-codiertes JSON-Objekt | Benutzerdefinierte Umstände dieser Erfahrung. |

Wenn `revision` oder `platform` enthalten ist, muss das Anweisungsobjekt eine Aktivität sein. Fügen Sie sie nicht einem Agent-, Group-, StatementRef- oder SubStatement-Objekt hinzu, das dasselbe Verhalten erwartet.

### Erweiterungen: den richtigen Standort und stabile Schlüssel wählen

| Standort | Verwenden Sie es für | Beispiele in der erweiterten Nutzlast |
| --- | --- | --- |
| `object.definition.extensions` | Eigenschaften der logischen Aktivität/des Inhalts. | `.../module-category` = `safety`; `.../content-version` = `2.0`. |
| `context.extensions` | Umstände dieser besonderen Erfahrung. | `.../delivery-mode` = `external-platform`; `.../tags` = das Onboarding-/Sicherheitszeichenfolgen-Array. |
| `result.extensions` | Gemessene Ergebnisse oder Feedback. | `.../attempt-number` = 1; `.../competency-breakdown` = das numerische Objekt; `.../feedback` = die Feedbackzeichenfolge. |

Jeder Erweiterungsschlüssel muss ein vollständiger IRI sein. Bevorzugen Sie ein vorhandenes Vokabular oder einen Namespace, dessen bzw. dessen Verwendung Ihre Organisation berechtigt ist. Behalten Sie die Bedeutung und die JSON-Wertform für jeden Schlüssel in allen Anweisungen bei. Werte können Zeichenfolgen, Zahlen, boolesche Werte, Arrays oder Objekte sein. ALM erfordert nicht, dass jeder Erweiterungswert eine Zeichenfolge ist.

Die Schlüssel &quot;`procedure`&quot; und &quot;`judgement`&quot; innerhalb des Kompetenzaufteilungswerts sind anwendungsdefinierte Metriknamen mit jeweils einem numerischen Wert. Es handelt sich nicht um ALM-Kenntnisse-IDs, und sie vergeben keine ALM-Kenntnisse. Der `tags`-Wert ist ein Zeichenfolgen-Array, keine durch Kommas getrennte Zeichenfolge. Keiner dieser benutzerdefinierten Beispielschlüssel stellt ein Token bereit, ändert eine Rolle, erstellt eine Registrierung oder überschreibt die Kursrichtlinie.

ALM kann bestimmte Ergebniserweiterungen für den Modulfortschritt und Kommentare erkennen. Ihre IRIs müssen die konfigurierten, genehmigten ALM-Identifizierungen für Ihre Umgebung sein. Erraten Sie diese IRIs nicht aus einem Hostnamen, oder behandeln Sie einen beliebigen benutzerdefinierten Schlüssel, der in `progress` oder `comment` endet, nicht als ALM-Bewertungsanweisung. Die oben aufgeführten `example.com`-Schlüssel sind beschreibende benutzerdefinierte Daten.

Bestätigen Sie eine zusätzliche Erweiterung, indem Sie die exakt gespeicherte Anweisung lesen und ihre Platzierung, den IRI-Schlüssel, den Werttyp und den Wert überprüfen. Gehen Sie nicht davon aus, dass ein benutzerdefinierter Schlüssel ein unterstützter Anweisungsfilter oder eine dedizierte Berichtsspalte ist.

### Polymorphe Anweisungsobjekte und Attribution

| `object.objectType` | Schlüsselfelder | Bedeutung und ALM-Vorsicht |
| --- | --- | --- |
| `Activity` | `id`, optional `definition` | Das Abschlussformular für das zugeordnete Modul. |
| `Agent` | `mbox`, optional `name` | Eine Erfahrung über eine Person. Es gelten weiterhin die unterstützten Identitätsprüfungen von Agenten. Es handelt sich nicht um das Aktivitätsformular, das für die Modulausfüllung verwendet wird. |
| `Group` | Gruppenidentität und Mitglieder | Ein allgemeines xAPI-Modell. Ersetzen Sie es nicht durch einen einzelnen ALM-Teilnehmer, oder übernehmen Sie uneingeschränkte Unterstützung für Gruppen-Workflows. |
| `StatementRef` | `id` UUID | Ein Verweis auf eine gespeicherte Anweisung, einschließlich des Ziels einer ungültigen Anweisung. |
| `SubStatement` | `actor`, `verb`, `object`, optionales Ergebnis/Kontext/Zeitstempel | Eine eingebettete Anweisung. Es kann kein anderes SubStatement als Objekt enthalten und verfügt nicht über eine eigenständige LRS-UUID. |

Eine `authority`-Antwort kann ein Agent oder eine Gruppe sein, die die Anwendung und den authentifizierten Absender darstellt. Für eine Gruppe ist `member` ein Array. Ein Mitglied kann eine Anwendung `account` mit `homePage` und `name` einschließen. Dies sind Attributionswerte, keine Anmeldedaten oder neu ausgegebene ALM-Konto-IDs. Lesen Sie den Objekttyp, bevor Sie davon ausgehen, dass jede Berechtigung ein reiner E-Mail-Agent ist.

### Eigenschaften des Anhangs

| Eigenschaft | Typ | Zweck und Anforderungen |
| --- | --- | --- |
| `attachments` | Feld | Mindestens ein Metadatenobjekt, nicht die Binärdateibytes. |
| `attachments[].usageType` | IRI-Zeichenfolge | Warum der Anhang der Erklärung beigefügt ist. Erforderlich. |
| `attachments[].display` | Sprachkarte | Vom Menschen lesbarer Anlagenname. Erforderlich. |
| `attachments[].description` | Sprachkarte | Optionale vollständige Beschreibung. |
| `attachments[].contentType` | MIME-Zeichenfolge | Der Medientyp &quot;Real File&quot;. Erforderlich. |
| `attachments[].length` | Ganzzahl | Tatsächliche Bytelänge ungleich null. Erforderlich für diese Beispiele/Workflows. |
| `attachments[].sha2` | Hash-Zeichenfolge | Hash der tatsächlichen Anhangsbytes. Erforderlich; erfindet nie einen Dummy-Hash für einen echten Upload. |
| `attachments[].fileUrl` | URL-Zeichenfolge | Genehmigter Speicherort zum Abrufen der Datei, wenn sie nicht als mehrteiliger Inhalt bereitgestellt wird. |
| Mehrteilig `X-Experience-API-Hash` | Anfangswert | Entspricht dem Metadaten-Hash eines angegebenen Anhangsteils. |

In den Vervollständigungsbeispielen werden absichtlich Anhänge ausgelassen, sodass sie nicht von einer nicht verfügbaren Datei, einem gefälschten Hash oder einer Beispiel-Beweis-URL abhängen. Wenn Sie eine Anlage hinzufügen, geben Sie die wirklich erforderlichen Metadaten und entweder den Dateiinhalt in der unterstützten mehrteiligen Anforderung oder die entsprechende Dateireferenz an. Die Handhabung von mehrteiligen ALM-Anhängen ist keine allgemeine binäre Batch-Schnittstelle mit mehreren Anweisungen. Verwenden Sie eine einzelne Anweisung für einen mehrteiligen Upload und überprüfen Sie die hochgeladenen Bytes und den Hash während des Abrufs.

Behalten Sie die ursprünglichen Metadaten, den Hash, die Bytelänge und die Datei-URL der Anlage in Ihrem Integrationsjournal bei. Bei den Antworten auf die ALM-Anweisungs-GET kann das `attachments`-Metadatenarray ausgelassen werden, einschließlich des JSON-Teils einer mehrteiligen `attachments=true`-Antwort. Hochgeladener Inhalt kann weiterhin in separaten mehrteiligen Teilen mit Inhaltsüberschriften und einem entsprechenden Hash zurückgegeben werden. Ein `fileUrl`-Verweis allein bedeutet nicht, dass ALM diese Datei herunterlädt oder spiegelt. nicht erwarten, dass ein zusätzlicher Teil des Dateiinhalts ausschließlich aufgrund der Annahme des Verweises erstellt wird.

Weitere Hinweise zum Feldentwurf finden Sie unter [Anweisungen 101](https://xapi.com/statements-101/), [Ergebnis](https://xapi.com/blog/deep-dive-result/), [Kontext](https://xapi.com/blog/deep-dive-context/), [Erweiterungen](https://xapi.com/blog/deep-dive-extensions/) und [Anlagen](https://xapi.com/blog/deep-dive-attachments/).

### Teilnehmer mit mehr als einer Registrierung für einen Kurs

Ein Teilnehmer kann im selben Kurs mehr als eine Registrierung durchführen: einer primären Registrierung und, wenn der Kurs mehrere Registrierungen zulässt, zusätzlichen Registrierungen in anderen Instanzen. Im Abschnitt &quot;Mehrfach-Registrierung&quot; des Lernobjekt-Entwicklerhandbuchs wird beschrieben, wie diese Registrierungen erstellt werden. ALM wendet ein Modulergebnis auf eine Kursinstanz an, sodass eine Anweisung für einen solchen Teilnehmer die beabsichtigte Instanz identifizieren muss.

**Wie ALM die Instanz auswählt.** Bei einer Anweisung eines externen Aktivitätsanbieters löst ALM die Instanz in dieser Reihenfolge auf:

1. **Die `courseInstanceId`-Erweiterung.** Wenn `object.definition.extensions` die Erweiterung &quot;`courseInstanceId`&quot; enthält, verwendet ALM seinen Wert als Instanz. Der Wert ist die ID der numerischen Instanz, z. B. `81401`, nicht die öffentliche ID `course:70001_81401`.
2. **Die Registrierungen des Teilnehmers für den Kurs.** Ohne die Erweiterung prüft ALM alle Registrierungen des Teilnehmers für den Kurs: die primäre Registrierung und jede zusätzliche Registrierung in einem beliebigen Status, einschließlich abgeschlossener Registrierungen. Die Instanz wird nur verwendet, wenn genau eine Registrierung vorhanden ist.
3. **Ein instanzspezifisches Modul-IRI.** Wenn der Aktivitäts-IRI des Moduls zu einer bestimmten Kursinstanz gehört und nicht das Modul als Ganzes, kann ALM die Instanz vom IRI übernehmen, wenn die ersten beiden Schritte keine Instanz ergeben. Fragen Sie den Autor oder Administrator, ob Ihr Modul-IRI instanzspezifisch ist. verlassen sich nicht auf diesen Schritt.
4. **Keine Instanz.** Wenn keiner der Schritte eine Instanz ergibt, aktualisiert ALM das Modulergebnis nicht. Die Anforderung gibt weiterhin eine Erfolgsantwort zurück und die Anweisung wird gespeichert.

`context.registration` nimmt an dieser Auswahl nicht teil.

| Die Registrierungen des Teilnehmers für den Kurs | `courseInstanceId`-Erweiterung | Modulergebnis |
| --- | --- | --- |
| Genau eine Registrierung | Nicht gesendet | Auf die Instanz dieser Registrierung angewendet |
| Eine primäre und eine oder mehrere zusätzliche Registrierungen | Nicht gesendet | Nicht angewendet, außer das Modul IRI ist instanzspezifisch |
| Beliebige Zahl | Gesendet | Auf die Instanz in der Erweiterung angewendet. Senden Sie eine Instanz, in der sich der Teilnehmer registriert hat |
| Ohne | Nicht gesendet | Nicht angewendet. Der Teilnehmer muss registriert sein |

**Zu sendende Inhalte.**

- Senden Sie die `courseInstanceId`-Erweiterung bei jedem Abschluss oder jeder Fortschrittsanweisung für einen Kurs, der mehrere Registrierungen zulässt, selbst wenn der Teilnehmer heute nur eine Registrierungen hat. Wenn Sie später eine zusätzliche Registrierung hinzufügen, ändert sich, wie Anweisungen ohne die Erweiterung aufgelöst werden: sie beenden die Aktualisierung des Moduls.
- Verwenden Sie die numerische ID der Instanz, bei der sich der Teilnehmer registriert. Lesen Sie sie aus `data.relationships.loInstance.data.id` der beabsichtigten Registrierung (z. B. `course:70001_81401`) und behalten Sie die Zahl nach dem Unterstrich bei. Die Teilnehmerliste gibt zusätzliche Registrierungen nur mit `includeMultiInstanceEnrollments=true` zurück. Sie können auch die Instanz-IDs aus den Kursdetails mit `include=instances` lesen, wie in [Modul-IRI bis v2 entdecken](#discover-the-module-iri-through-v2) gezeigt.
- Fragen Sie den ALM Support nach der genauen Erweiterung IRI für Ihre Umgebung. Er endet in `/object/extensions/courseInstanceId`.

**Beispiel.** Die Erweiterung befindet sich in der Aktivitätsdefinition &quot;`object`&quot;. Ersetzen Sie die Erweiterungsbasis durch die exakte IRI des ALM-Supports und ersetzen Sie das Postfach, die Aktivitäts-IRI und die Instanz-ID durch Werte aus Ihrem Konto.

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "extensions": {
        "https://REPLACE-WITH-BASE-FROM-ALM-SUPPORT/object/extensions/courseInstanceId": 81401
      }
    }
  },
  "result": {
    "success": true,
    "completion": true
  }
}
```

**Bestätigen Sie das Ergebnis.**

1. Lesen Sie die UUID der zurückgegebenen Anweisung mit `GET /statements?statementId={returned-uuid}`.
2. Lesen Sie die Registrierung für die beabsichtigte Instanz anhand ihrer eigenen Registrierungs-ID mit `include=loResourceGrades.loResource`, und bestätigen Sie das Modulergebnis. Überprüfen Sie, ob die anderen Registrierungen des Teilnehmers für den Kurs nicht geändert wurden.
3. Wenn sich das Modul nicht geändert hat und die Antwort erfolgreich war, prüfen Sie zunächst die Anzahl der Registrierungen und den Erweiterungswert. Ein übersprungenes Modulergebnis wird nicht als Fehler gemeldet.

## Erklärung

Verwenden Sie Anweisungen zum Aufzeichnen, Abrufen und Invalidieren von Lernerfahrungen. Ein Ereignis des abgeschlossenen Moduls gehört zu dieser Gruppe. POST- und PUT-Aufzeichnungen; Dies gilt auch für die Bearbeitung einer bestehenden Anweisung im PATCH-Stil.

### Endpunkt 1: POST /Anweisungen

**Zweck:** speichert eine Lernanweisung oder ein kleines Array von Anweisungen. Der Ein-Objekt-Vervollständigungstext ist nützlich, wenn eine externe Plattform ein ALM xAPI-Modul abschließt.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Jeder relevante Teilnehmer-Agent muss die Validierung der Anruferidentität bestehen. |
| Administration | `admin:xapi` zugelassene registrierte Kundendienstmitarbeiter. |
| Anforderungstext | Raw JSON-Anweisung oder -Array erforderlich ist. |
| Paginierung | Keine für den Schreibvorgang; response ist normalerweise ein Array von UUIDs für Anweisungen. |
| Paginierung | Gilt nicht für den Schreibvorgang. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `X-Experience-API-Version` | Ja | `1.0.3` senden. |
| `Content-Type` | Ja für dieses Beispiel | `application/json` senden. |
| `Authorization` | Ja | xAPI-Bearer-Grant. |
| JSON-Körper | Ja | die Anweisung selbst oder ein Array; kein `data`- oder `attributes`-Umschlag. |
| Anweisung `id` | Nein zur POST | Neuer UUID-Wert für ein neues Ereignis Behalten Sie die UUID für den erneuten Versuch/die Überprüfung bei. |

**Voraussetzungen und Ersatz:** folgen dem [Modul-Setup](#set-up-an-xapi-module-and-test-course). Ersetzen Sie die Mailbox durch den autorisierten registrierten Teilnehmer und den Activity IRI durch den gespeicherten xAPI-Modul IRI. Teilnehmer-Kontextaufrufe können das Ereignis nicht einem anderen Teilnehmer zuordnen. Ein entsprechender IRI erstellt keine Registrierung.

**HTTP-Anforderung:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/statements
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Alle Schlüssel werden in [der Fertigstellungsfeldtabelle](#every-key-in-the-completion-sample) erläutert. Verwenden Sie für optionale Namen, lokalisierte Definitionen, Dauer, Kontext und benutzerdefinierte Erweiterungswerte die separat erläuterten [erweiterten Nutzdaten](#add-descriptive-information-context-and-custom-results). Veröffentlichen Sie nicht beide Beispiele als zwei Datensätze desselben Ereignisses.

**Typische Neuereignisantwort:** `200 OK`, mit einem UUID-Array:

```json
[
  "2b5581fa-413c-4f11-8ad8-fa604c408d16"
]
```

Die UUID ist die neue Anweisungsidentität. Es handelt sich nicht um eine Benutzer-, Aktivitäts- oder Registrierungs-ID. Behalten Sie bei einer Array-Anforderung die zurückgegebenen IDs bei, und bestätigen Sie die beabsichtigten Datensätze, anstatt sich nach einem ungewöhnlichen Wiederholungsversuch nur auf die Array-Länge zu verlassen.

**Kleiner Batchtext:** Das folgende Array zeigt die JSON-Form für ein Ereignis an. Fügen Sie nur wirklich unterschiedliche Ereignisse mit ihren eigenen UUIDs hinzu.

```json
[
  {
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/completed"
    },
    "actor": {
      "mbox": "mailto:xyzuser@example.com",
      "objectType": "Agent"
    },
    "object": {
      "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
      "objectType": "Activity"
    },
    "result": {
      "score": {
        "max": 100,
        "min": 30,
        "raw": 70,
        "scaled": 0.77
      },
      "success": true,
      "completion": true
    },
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
]
```

**Ergebnis bestätigen:**
1. jede zurückgegebene UUID beibehalten.
2. Lesen Sie jeden beabsichtigten Datensatz mit GET /Anweisungen nur mit `statementId` und allen unterstützten Antwortformatoptionen.
3. Identität des Akteurs, IRI der Aktivität und Ergebnis bestätigen; ermöglichen die Sichtbarkeit von Datensätzen nach der Verarbeitung.
4. Überprüfen Sie das zugeordnete Modul und die entsprechende Kursinstanz separat.

**Fehler und Vorbehalte:**
- `401` oder anderer Autorisierungsfehler: Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.
- `400` fehlerhaftes/nicht unterstütztes JSON, ungültige Identität, widersprüchliche IDs in einem Stapel, ungültige Punktzahlen/Male oder ungültige Anhänge. [JSON-Prüfungen](#headers-query-values-and-json) und [Identitätsprüfungen](#identity-course-and-activity-checks) ausführen.
- `409` Eine vorhandene UUID steht in Konflikt mit dem übermittelten Datensatz. [ID-Prüfungen für Anweisungen](#statement-ids-duplicates-and-voiding) ausführen.
- `500` Verarbeitungsfehler; [Serverfehleranleitung](#server-errors-and-throttling) befolgen und die ursprünglichen IDs überprüfen, bevor Sie es erneut versuchen.
- Ein leeres Array kann `200` mit `[]` zurückgeben. Eine zuvor gespeicherte vergleichbare UUID kann `204` statt eines neuen UUID-Arrays zurückgeben. Keine der beiden Antworten belegt, dass jedes neue Ereignis in einem gemischten Wiederholungsstapel gespeichert wurde.
- **Vorhandene UUID in einem Stapel.** Wenn eine Anweisungs-ID im Array bereits mit vergleichbarem Inhalt gespeichert ist, gibt die gesamte Anforderung `204` ohne Text zurück, und keine der anderen Anweisungen im Array wird gespeichert, einschließlich neuer Anweisungen. Eine gespeicherte ID mit anderem Inhalt gibt `409` zurück. Eine wiederholte ID im selben Array oder eine ungültige Anweisung gibt `400` für die gesamte Anforderung zurück, und es wird nichts gespeichert. Die Prüfung auf eine bereits gespeicherte ID wird zuerst ausgeführt, sodass ein Stapel, der eine ID enthält, `204` zurückgeben kann, bevor die anderen Anweisungen validiert werden. Senden Sie Anweisungen, die Sie noch nicht gesendet haben, in einer separaten Anforderung.
- **Der Speicher ist asynchron.** Eine Anweisung wird kurz nach der Annahme der Anforderung gespeichert, sodass die doppelte Prüfung auf einen sofortigen Wiederholungsversuch diese verpassen kann. Wenn Sie sofort mit derselben Anweisungs-ID wiederholen, können Sie die Bewertung und die Dauer des Ergebnisses ein zweites Mal anwenden, und ein GET kurz nach einer erfolgreichen POST kann die Anweisung vorübergehend nicht finden. Warten Sie, bevor Sie die Anweisung wieder lesen, und senden Sie sie nicht erneut, nur weil sie noch nicht sichtbar ist.
- Dauer- und Abstufungseffekte machen einen New-UUID-Wiederholungsversuch für dasselbe Lernereignis unsicher. Es gibt in dieser Anleitung keine vermutete maximale Stapelanzahl oder automatische Transaktionsgarantie.

### Endpunkt 2: PUT /Anweisungen

**Zweck:** speichert eine einzelne Anweisung unter der UUID, die Ihre Anwendung zugewiesen hat. Verwenden Sie es für ein neues Ereignis mit einer bekannten Identität, nicht um einen gespeicherten Datensatz zu ändern.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Teilnehmer-Darsteller müssen mit dem Anrufer übereinstimmen. |
| Administration | `admin:xapi` Der Akteur muss auf dem Konto zugelassen sein. |
| Anforderungstext | eine Raw-JSON-Anweisung; erforderlich ist. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `statementId` | Ja | Fragen Sie die UUID für den einen Datensatz ab. Generieren Sie eine neue UUID für ein neues Ereignis, oder verwenden Sie die ursprüngliche UUID des Ereignisses für einen kontrollierten Wiederholungsversuch. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Bearer-Grant. |
| `Content-Type` | Ja für JSON | `application/json`. |
| JSON-Körper | Ja | Eine Erklärung. Wenn der Text &quot;`id`&quot; vorhanden ist, muss er &quot;`statementId`&quot; entsprechen. |

**Voraussetzungen und Ersetzungen:** verwenden denselben registrierten Teilnehmer, denselben gespeicherten Modul-IRI, dieselben Registrierungs- und Rollenbedingungen wie die POST. Ersetzen Sie die Abfrage-UUID durch die UUID dieses Ereignisses. Im folgenden Text wird &quot;`id`&quot; absichtlich weggelassen, sodass keine Pfad-/Textidentitätskonflikte vorliegen.

**HTTP-Anforderung:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

**Antwort:** `204 No Content` bei Erfolg; nicht als JSON-Objekt analysieren. Ein wiederholtes vergleichbares Ereignis kann auch `204` erzeugen, ohne die gespeicherte Anweisung zu ändern.

**Bestätigen Sie:** GET /statement?statementId={the-same-uuid}, und überprüfen Sie dann den Datensatz und das zugeordnete Modul separat. Bei einem gespeicherten Ereignis bleiben die ursprüngliche Identität und der ursprüngliche Inhalt erhalten, anstatt zu versuchen, es zu überschreiben.

**Fehler und Einschränkungen:** ungültige/fehlende UUID, ungültige Version/ungültiger Header, ungültiger Text, Identitätsfehler oder nicht übereinstimmende Text-/Abfrage-ID kann `400` zurückgeben; Eine wiederverwendete, in Konflikt stehende UUID kann `409` zurückgeben. Verarbeitungsfehler können `500` zurückgeben. [Abfrage-/JSON-Prüfungen](#headers-query-values-and-json), [Identitätsprüfungen](#identity-course-and-activity-checks) und [Anweisungs-ID-/Wiederholungsprüfungen](#statement-ids-duplicates-and-voiding) ausführen. Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 3: GET /Anweisungen

**Zweck:** Abrufen einer normalen oder ungültigen Anweisung durch UUID oder einer gefilterten Sammlung für einen genehmigten Arbeitsablauf für Lerndatensätze.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der Sammlungsfilter ist auf den authentifizierten Agenten beschränkt. Individuelle Lesevorgänge validieren auch die Teilnehmeridentität. `voidedStatementId` ist nicht als uneingeschränkter Teilnehmerlesevorgang verfügbar. |
| Administration | `admin:xapi` Kontodatensätze, einschließlich der für die Stornoabrechnung in Frage kommenden Lesezugriffe. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | `limit`, `offset` und `more` Fortsetzung zurückgegeben. Gültiges Standardlimit 5. |
| Paginierung | Gespeicherte Zeit, die standardmäßig absinkt; `ascending=true` fordert aufsteigende Reihenfolge an. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Abfrage/Kopfzeile | Erforderlich | Standard/Typ | Zweck und Einschränkungen |
| --- | --- | --- | --- |
| `X-Experience-API-Version` | Ja | `1.0.3` | Erforderlicher Versionsheader. |
| `Authorization` | Ja | Inhabermarke | xAPI-Zuweisung. |
| `statementId` | Nein | UUID-Zeichenfolge | Abrufen eines nicht ungültigen Datensatzes. Nicht mit Sammlungsfiltern kombinieren. |
| `voidedStatementId` | Nein | UUID-Zeichenfolge | Abrufen eines ungültigen Originaldatensatzes Gegenseitiges Ausschließen mit `statementId`; Der Lesezugriff für Teilnehmer ist eingeschränkt. |
| `agent` | Nein | Stringified Agent JSON | Der Administrator wählt einen Agenten für das registrierte Konto aus. Die Identität des Teilnehmers ist auf den Anrufer beschränkt. |
| `verb` | Nein | IRI-Zeichenfolge | Nach `verb.id` aus dem Vokabular oder einem vorherigen Datensatz filtern. |
| `activity` | Nein | IRI-Zeichenfolge | Nach Aktivitäten-ID filtern. Der Name &quot;`activityId`&quot; ist auf diesem Endpunkt nicht vorhanden. |
| `registration` | Nein | UUID-Zeichenfolge | Filtern Sie nach dem aufgezeichneten `context.registration`. |
| `related_agents` | Nein | `false`, boolean | Erweitern Sie den Agent-Abgleich auf die zugehörigen Agent-Positionen, z. B. Autorität und Kontext. Erteilt keine zusätzlichen Berechtigungen. |
| `related_activities` | Nein | `false`, boolean | Optionaler Schalter für die Aktivitätsanpassung. Hängen Sie nicht davon ab, dass nur kontextbezogene Aktivitätsübereinstimmungen erkannt werden. siehe unten stehende Anleitung. |
| `since` | Nein | ISO Datum/Uhrzeit | Streng aufbewahrt nach dieser Zeit. |
| `until` | Nein | ISO Datum/Uhrzeit | Wird zu oder vor diesem Zeitpunkt gespeichert. |
| `limit` | Nein | Gültig ab 5. Ganzzahl | Positiv begrenztes Seitenformat nicht positive Werte verwenden den Standardwert. |
| `offset` | Nein | 0, Ganzzahl | Anzahl der übersprungenen Zeilen die zurückgegebene Fortsetzung zu bevorzugen. |
| `ascending` | Nein | `false`, boolean | Reihenfolge nach gespeicherter Zeit. |
| `format` | Nein | `exact`, Zeichenfolge | Zulässige Werte: `exact`, `ids`, `canonical` `exact` für vollständige Überprüfung des Originaldatensatzes aufbewahren. |
| `attachments` | Nein | `false`, boolean | `true` fordert eine mehrteilige Antwort mit der Verarbeitung von Anlageninhalten an. |
| `Accept-Language` | Nein | Spracheinstellungen | Relevant für lokalisiertes/kanonisches Rendering; keine Autorisierungs- oder Teilnehmer-UI-Einstellung. |

**Einschränkungen für einzelne Datensätze:** `statementId` und `voidedStatementId` können nicht zusammen verwendet werden. Kombinieren Sie keine ID mit `agent`, `verb`, `activity`, `registration`, den zugehörigen Flags, `since`, `until`, `offset`, `limit` oder `ascending`. `format` und `attachments` sind Antwortmöglichkeiten, verwenden jedoch `format=exact` und keine Anhänge für die einfachste Identitätsüberprüfung.

**Erkennung von Kontextaktivitäten:** Eine erfolgreiche Antwort mit `related_activities=true` ist keine Garantie dafür, dass jede übereinstimmende übergeordnete, gruppierte, kategorisierte oder andere Aktivität von `contextActivities` zurückgegeben wird. Behalten Sie die primäre Aktivitäts-ID als zuverlässigen Aktivitätsfilter für die Beispiele in diesem Handbuch bei. Rufen Sie für eine kontextbezogene Berichtsanforderung den entsprechenden autorisierten Datensatz für gespeicherte Zeit/Registrierung ab, und überprüfen Sie die zurückgegebenen `context.contextActivities`-Arrays. Interpretieren Sie eine leere Abfrage im Kontextmenü nicht als Beweis dafür, dass keine solche Anweisung aufgezeichnet wurde.

**Sammlungsaufruf bereinigen:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
Accept: application/json
```

**Typische Sammlungsantwort:**

```json
{
  "statements": [
    {
      "verb": {
        "id": "http://adlnet.gov/expapi/verbs/completed"
      },
      "actor": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "object": {
        "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
        "objectType": "Activity"
      },
      "result": {
        "score": {
          "max": 100,
          "min": 30,
          "raw": 70,
          "scaled": 0.77
        },
        "success": true,
        "completion": true
      },
      "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
      "timestamp": "2026-01-15T10:30:00.000Z",
      "stored": "2026-01-15T10:30:02.000Z",
      "authority": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "version": "1.0.3"
    }
  ],
  "more": "https://captivateprimelrs.adobe.com/api/xapi/statements?offset=1&limit=1"
}
```

Dies ist eine einzeilige Beispielseite mit einer Fortsetzung. Die tatsächliche `more`-URL enthält die Parameter dieser Anforderung. Verwenden Sie anstelle der Beispiel-URL die zurückgegebene URL. `more` darf nicht vorhanden sein. Eine gültige Abfrage ohne übereinstimmende Datensätze kann `{"statements":[]}` zurückgeben.

**Einen Filter hinzufügen, dann ein begrenztes Zeitfenster:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&limit=5

GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&since=2026-01-15T00%3A00%3A00.000Z&until=2026-01-15T23%3A59%3A59.000Z&limit=5&ascending=true
```

Ersetzen Sie den Activity IRI und das Zeitfenster durch Ihr echtes Reporting-Ziel. Ein Sammelteilnehmerfilter kann mit dem authentifizierten Agenten in der Schauspielerposition oder einer anderen unterstützten direkten Agentenposition übereinstimmen. Das bedeutet nicht, dass jede Kontoauszug sichtbar ist. Eine einzelne gelesene ID kann eine strengere Überprüfung der Teilnehmeridentität als eine Sammlungszuordnung vornehmen.

**Einzeldatensatzaufruf:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

**Antwort auf einen einzelnen Datensatz:** die Anweisung selbst, kein Wrapper für ein Element `statements`:

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  },
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "stored": "2026-01-15T10:30:02.000Z",
  "authority": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "version": "1.0.3"
}
```

`id` ist die Datensatz-UUID, `timestamp` ist die Ereigniszeit, `stored` ist die LRS-Speicherzeit, `authority` ist die Übermittlungsattribution und `version` ist die xAPI-Version. Die Felder &quot;Akteur/Verb/Objekt/Ergebnis&quot; werden in Abschnitt 6 erläutert. Berechtigungswerte können zwischen Teilnehmer- und Administratorübermittlungen abweichen.

**Antwortformate:** `exact` ist die Standarddatensatzdarstellung. `ids` reduziert identifizierende Objekte und kann Anzeige-, Name- und Definitionsdetails auslassen. `canonical` verwendet die verfügbaren gespeicherten Definitionen und Spracheinstellungen. Verwenden Sie nicht in jedem Format die gleichen beschreibenden Schlüssel oder Anhangsdetails und wandeln Sie diese Formate nicht in v2 `include`-Anforderungen um.

Verwenden Sie `exact` für die routinemäßige Datensatzüberprüfung. Wenn ein nicht exakter Lesevorgang fehlschlägt oder das Zeitlimit überschreitet, wiederholen Sie die UUID mit `format=exact`, anstatt das Lernobjekt zu ändern oder erneut zu veröffentlichen. Ein erfolgreicher exakter Lesevorgang garantiert nicht, dass eine andere Darstellung desselben Datensatzes erfolgreich ist. Wenn der Fehler spezifisch für eine Darstellung ist, bewahren Sie die geschwärzten Status-/Anfragedetails auf und wenden Sie sich an den ALM-Support.

**Fehler und Vorbehalte:**
- Ungültige Version, unbekannter Parameter, ungültiger Agent/UUID/Uhrzeit oder inkompatible Filter für eine einzelne ID können `400` zurückgeben. [Anforderungsprüfungen durchführen](#headers-query-values-and-json).
- Eine nicht vorhandene UUID der normalen Anweisung kann `404` zurückgeben. Das Lesen eines ungültigen Originals über &quot;`statementId`&quot; kann auch &quot;`404`&quot; zurückgeben. eine falsche Anforderung für ungültigen Datensatz `400` zurückgibt und ein Teilnehmertoken, das mit `voidedStatementId` liest, immer `400` zurückgibt. [ID/voiding checks](#statement-ids-duplicates-and-voiding) folgen.
- Unstimmigkeiten zwischen Aufrufer und Agent können `400` zurückgeben, obwohl das Token selbst gültig ist. [Identitätsprüfungen](#identity-course-and-activity-checks) ausführen.
- Verarbeitungsfehler können `500` zurückgeben. Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.
- Fügen Sie keine `include`, `ids`, `sort` oder v2 `page[...]` Parameter hinzu. Folgen Sie `more` nur innerhalb des vertrauenswürdigen LRS/Konto-Anforderungskontexts und behandeln Sie es nicht als dauerhaften Synchronisationscheckpunkt.

## Agents

### Endpunkt 4: GET/Agents

**Zweck:** Erhalten kombinierter Personeninformationen für einen registrierten Kontomagenten. Dadurch wird kein ALM-Benutzer erstellt, eine Benutzer-UUID ausgestellt oder jeder Teilnehmer wird aufgelistet.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Suche des Agenten für das registrierte Konto. Persönliche Informationen zu Protect in der umliegenden Anwendung. |
| Administration | `admin:xapi` Suche des Agenten für das registrierte Konto. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine; Personeninformationen sind ein Objekt, das Identitätsarrays enthält. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `agent` | Ja | JSON-Agent mit Zeichenkette. Die registrierte `mbox` mit `mailto:` verwenden; die E-Mail durch einen autorisierten Benutzer zu lesen. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |

**Logischer Abfragewert:**

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

**Verschlüsselte HTTP-Anforderung:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Beispielhafte Antwort:** `200 OK`:

```json
{
  "objectType": "Person",
  "name": [
    "Jordan Learner"
  ],
  "mbox": [
    "mailto:xyzuser@example.com"
  ]
}
```

`objectType` ist **Person**, kein Agent. `name` und `mbox` sind Arrays mit kombinierten Werten. Der Name kann aus dem registrierten Kontoprofil und nicht aus dem optionalen Text in der Abfrage entnommen werden. Ein Personenmodell kann auch Standardidentitätsarrays wie `account`, `openid` oder `mbox_sha1sum` darstellen. gehen nicht davon aus, dass diese das registrierte ALM-Postfach in einem Abschlussschreibvorgang ersetzen können.

**Bestätigen:** Überprüfen Sie das zurückgegebene registrierte Postfach und den zurückgegebenen Namen unter Verwendung der genehmigten Datenverarbeitung. ALM-Benutzer-ID-Erkennung im separaten v2-Benutzer-Workflow beibehalten.

**Fehler und Einschränkungen:** ungültige Versions-/Abfrage-/Agent-Daten oder ein unbekanntes registriertes Teilnehmerpostfach können `400` zurückgeben. Eine fehlgeschlagene Antwort kann `{}` sein. Für einen nicht registrierten Agent ist nicht `404` angenommen. [Abfrageprüfungen](#headers-query-values-and-json) und [Prüfungen für registrierte Benutzer](#identity-course-and-activity-checks) ausführen. Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

## Aktivität

### Endpunkt 5: GET/Aktivitäten

**Zweck:** Lesen Sie die gespeicherte Definition einer Kontoaktivität durch die IRI. Verwenden Sie sie, um eine bereits im LRS dargestellte Aktivität zu untersuchen. Es ist nicht die API für die Erstellung von ALM-Kursen/Modulen.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Konto-Aktivitätssuche. |
| Administration | `admin:xapi` Konto-Aktivitätssuche. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine; eine Aktivität. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | Genaue Aktivitäts-IRI aus der gespeicherten Modulkonfiguration oder einer zuvor abgerufenen Aktivitätsanweisung. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |

**HTTP-Anforderung:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Beispielhafte Antwort:** `200 OK`:

```json
{
  "objectType": "Activity",
  "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
  "definition": {
    "name": {
      "en-US": "Safe equipment operation"
    },
    "description": {
      "en-US": "External equipment safety module."
    },
    "type": "http://adlnet.gov/expapi/activities/lesson"
  }
}
```

`id` ist die Aktivität-IRI. `definition` enthält gespeicherte beschreibende Daten; `name` und `description` sind Sprachzuordnungen, und `type` ist ein IRI-Vokabeltyp vom Typ Aktivität. Nicht jede Aktivität verfügt über jeden optionalen Definitionsschlüssel. Diese Antwort gibt keine v2-Registrierung oder Modulbeziehungen zurück.

**Bestätigen:** vergleichen Sie den exakt zurückgegebenen IRI mit der Konfiguration des Autorenmoduls und der Aktivität in der gespeicherten Anweisung. Ein veröffentlichtes Modul kann vorhanden sein, bevor seine Aktivitätsdefinition über das gelesene LRS-Detail verfügbar ist.

**Fehler und Einschränkungen:** ungültige Version/Abfrage/IRI kann `400` zurückgeben; Eine Aktivität, die nicht für das Konto gespeichert ist, gibt `404` zurück. Eine Kurs-ID wie `course:70001` ist kein Ersatz für den beabsichtigten Modul-IRI. Führen Sie [Aktivitätsidentitätsprüfungen durch](#identity-course-and-activity-checks). Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

## Status

Zustandsdokumente enthalten Anwendungsdaten für einen **Agent und eine**-Aktivität mit einer optionalen Registrierungs-UUID für ein Erlebnis oder einen Versuch. Verwenden Sie dieses Set für Lesezeichen, gespeicherte Antworten, besuchte Seiten oder Informationen, die Ihre externe Anwendung benötigt, um ein Erlebnis fortzusetzen. Die Anwendung wählt das Dokumentschema aus und liest die gespeicherten Werte, wenn sie fortfährt.

Der Status ist von einem Anweisungsergebnis, einem Agentenprofil und einem Aktivitätsprofil getrennt. Das Speichern von `resumePosition`, `answers` oder anderen benutzerdefinierten Schlüsseln markiert nicht den Abschluss eines ALM-Moduls, das Hinzufügen von Lernzeit, das Ändern eines Teilnehmerprofils oder das Erstellen einer Lernanweisung. Verwenden Sie die Anweisungs-APIs für Lernergebnisse und das Berichten von Ereignissen.

### Vorbereiten eines Status-Workflows

1. **Integrationsadministrator:** Registrieren/Autorisieren der Anwendung für die beabsichtigte `learner:xapi`- oder `admin:xapi`-Erlaubnis in der Kontoregion. Ein Zuschuss nur für Version 2 ist nicht ausreichend.
2. **Administrator:** bestätigt, dass das ausgewählte Teilnehmer-Postfach registriert und für das Konto berechtigt ist. Für ein Teilnehmer-Token muss der angegebene Agent mit dem angemeldeten Teilnehmer übereinstimmen.
3. **Aktivitätsanbieter oder Autor:** geben die exakte absolute Aktivitäts-IRI an, die von diesem Anwendungsarbeitsablauf verwendet wird. Der Status erfordert ein Schema wie `https:` oder `urn:`. Eine Identifizierung ohne Schema kann nicht direkt verwendet werden. Fügen Sie kein Schema hinzu, das nur zum Bestehen der Validierung erforderlich ist, da sich dadurch die Identität der Aktivität ändert.
4. Entscheiden Sie, ob das Dokument zu einer Aktivität bei mehreren Versuchen oder zu einer einzigen Registrierung gehört. `registration` für erstere auslassen; verwenden Sie dafür die vom Anbieter zugewiesene Registrierungs-UUID. Eine xAPI-Registrierungs-UUID ist keine zusammengesetzte ALM-Registrierungs-ID.
5. Generieren Sie für jedes unabhängige Dokument eine neue Status-UUID. Verwenden Sie in Ihrer Anwendung die Zuordnung zwischen Konto, Agent, Aktivität, optionaler Registrierung, Zweck des logischen Dokuments und UUID. ALM gibt die Status-UUID nicht aus oder akzeptiert stattdessen keinen willkürlichen Namen wie `bookmark`.
6. Erstellen mit PUT, Überprüfen mit GET und Verwenden von POST für Updates. Verarbeiten Sie das zurückgegebene JSON- oder RAW-Dokument in Ihrer Anwendung, um die gespeicherte Position oder Antworten wiederherzustellen.

Es ist kein veröffentlichter Kurs oder keine Registrierung nur zum Speichern eines unabhängigen Statusdokuments erforderlich. Richten Sie für den an ein ALM-Modul gebundenen Status die externe Anwendung auf den absolut gespeicherten IRI dieses Moduls aus. Ein separater gültiger IRI, der für das Testen von Dokumenten verwendet wird, wird nicht automatisch mit einem Kurs verknüpft.

### Identifizierungen, Schemas und Identitätsgrenzen

| Wert | Bezugsquellen | Verwenden |
| --- | --- | --- |
| `activityId` | Aktivitätsanbieterkonfiguration, die gespeicherte IRI des Autorenmoduls (wenn absolut) oder ein vorhandener Aktivitäts-/Anweisungsdatensatz. | genaue absolute Aktivität IRI; keine zusammengesetzte Kurs-/Ressourcen-ID oder eine automatisch normalisierte Start-URL. |
| `agent` | Registriertes Postfach von einem autorisierten v2-Benutzer, der gelesen wurde, oder vom Identitätsfluss der genehmigten Anwendung. | JSON-Agent mit `mbox: mailto:...` ist stringisiert; für die URL codieren. |
| `stateId` | Generieren Sie beim Erstellen eine neue UUID in der Anwendung. GET der kontextspezifischen Statusliste zum Abrufen gespeicherter UUIDs. | Erforderlich zum PUT/POST und zum Lesen/Löschen einzelner Dokumente. Es ist kein Ausstellungsendpunkt für &quot;State-ID&quot; vorhanden. |
| `registration` | Die vom Aktivitätsanbieter zugewiesene UUID oder eine zuvor aufgezeichnete `context.registration` aus einer Anweisung. | Optionaler Korrelationsbereich; nicht von einem State Write ausgestellt und nicht mit einer ALM-Registrierungs-ID austauschbar. |
| ETag | Antwortkopfzeile aus einer ausgefüllten State-GET. | Tag &quot;Undurchsichtiger Inhalt&quot; behalten Sie es genau wie zurückgegeben. State PUT oder POST werden dadurch nicht zu einem geschützten Update. |
| Zuletzt geändert | Antwortkopfzeile aus einem ausgefüllten Dokument oder einer Liste, sofern verfügbar. | Metadaten zur Dokumentaktualisierungszeit, nicht die gespeicherte Anweisungszeit oder Ihr benutzerdefinierter Sitzungszeitstempel. |

**Wichtig:** UUIDs von Statusdokumenten müssen für unabhängige Dokumente, einschließlich über Aktivitäten und Registrierungen hinweg, eindeutig sein. Bei einer Suche nach einem einzelnen Status werden das Konto und die UUID aufgelöst, nachdem der angegebene Anforderungskontext und der angegebene Agent überprüft wurden. Es handelt sich nicht um eine Zuordnungsprüfung für die von Ihnen angegebenen Aktivitäts-/Registrierungswerte. Verwenden Sie eine kontextgefilterte Liste und Ihre eigene Zuordnung, um die richtige UUID auszuwählen. Leiten Sie keine willkürlichen UUIDs unter einem Admin-Token weiter oder verwenden Sie eine UUID für verschiedene Teilnehmer oder Versuche erneut.

Eine Liste ohne `registration` kann über Registrierungen hinweg übereinstimmende Dokumente enthalten, einschließlich Dokumente, die ohne Registrierung erstellt wurden. Geben Sie bei der Auswahl eines Versuchs die genaue Registrierungs-UUID an. `since` filtert Listen nach Aktualisierungszeit des Dokuments. es bedingt keinen UUID-Lesevorgang für ein einzelnes Dokument.

### Endpunkt 6: GET /activities/state

**Zweck:** Lesen Sie ein Statusdokument oder suchen Sie nach den gespeicherten UUIDs für den angegebenen Agent/die angegebene Aktivität und die optionale Registrierung.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene registrierte Agent muss der authentifizierte Teilnehmer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss ein berechtigter registrierter Benutzer im Konto sein. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Seitenumbruch und Sortierung | Kein Seite-, Offset-, Cursor- oder Sortierparameter nicht auf die Listenreihenfolge angewiesen sind. |
| Einschließen | Keine Funktion zum Einschließen verwandter Ressourcen für eine der Rollen. |
| Preise und Nutzlastgröße | Es wird hier keine universelle numerische Rate oder Größenbeschränkung für Statusdokumente festgelegt. Halten Sie Anwendungsdokumente kompakt und fordern Sie Volumes an. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI mit absoluter Aktivität. |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `stateId` | Nein | UUID. vorhanden: Lesen Sie ein Dokument. Ausgelassen: Liste der Status-UUIDs. |
| `registration` | Nein | UUID-Filter für die Liste; den tatsächlichen Dokumentkontext beim Lesen einer UUID verwenden. |
| `since` | Nein | ISO-Datums-/Uhrzeitfilter für Listen: Dokument, das streng nach diesem Zeitpunkt aktualisiert wird. Verwenden Sie einen UTC-Wert mit Millisekunden, z. B. `2026-01-15T00:00:00.000Z`. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | Übereinstimmung mit Teilnehmer-/Admin-xAPI-Berechtigung. |
| `Accept` | Empfohlen | Wählen Sie den Dokumentparser mit dem zurückgegebenen Inhaltstyp aus. |

**Anforderung zum Bereinigen der Kontextliste: Kein Text.** Ersetzen Sie die Aktivitäts-IRI und die registrierte Mailbox. Behalten Sie die Standardüberschriften für Autorisierungen und Versionen aller abgekürzten Beispiele bei.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

**illustrative Listenantwort:** `200 OK`, mit UUID-Zeichenfolgen:

```json
[
  "08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8",
  "34f0e26e-8398-4f15-a055-83ea4fcbdb2c"
]
```

Diese Zeichenfolgen sind Status-IDs, nicht Agent- oder Registrierungs-IDs. Die Bestellung ist keine Garantie. Ein Kontext ohne Dokumente kann `[]` zurückgeben. Verwenden Sie keinen Parser für v2 `data`, `relationships` oder `included`.

**Liste auf eine Registrierung und ein Zeitfenster beschränken: Kein Text.**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b&since=2026-01-15T00%3A00%3A00.000Z
```

**Ausgewählte UUID lesen: Kein Text.** Verwenden Sie eine ID aus der entsprechenden Liste oder einen eigenen Erstellungsdatensatz.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
```

**Illustrative JSON-Dokumentantwort ausgefüllt:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

Ein gefüllter Lesevorgang gibt den Dokumenttext, den gespeicherten Inhaltstyp und die Metadaten ETag/Last-Modified zurück, sofern verfügbar. Eine fehlende gültige UID kann `200` mit einem leeren Text zurückgeben. nicht als bevölkertes JSON behandeln oder eine 404 benötigen.

**Bestätigen:** Vergleichen Sie die zurückgegebenen Anwendungswerte mit dem gewünschten Dokument und Ihrer gespeicherten Identitätszuordnung. Für einen Fortsetzungsarbeitsablauf verwendet die Anwendung diese Werte dann, um ihre eigene Seite/Position/Antworten wiederherzustellen. Beim Lesen eines Statusdokuments wird ein ALM-Player nicht automatisch fortgesetzt.

**Fehler und Einschränkungen:** ungültige/fehlende Aktivität oder Agent, ungültige UUID/Registrierung/Datum/Version oder ein unbekannter GET-Parameter können `400` zurückgeben, häufig ohne Text. Fügen Sie weder `page[...]`, `sort`, `include` noch einen Parameter für Anweisung `format` hinzu. Token-/Gewährungsfehler sind getrennt. [Fehlerbehebung für Status](#state-errors-and-troubleshooting) und [Authentifizierungshandbuch](#authentication-and-permissions).

### Endpunkt 7: PUT /activities/state

**Zweck:** Erstellen eines Statusdokuments mit einer neuen UUID, die von der Anwendung zugewiesen wurde. Dies ist nicht das Profil-behütetes Aktualisierungsmuster: PUT lehnt eine vorhandene Status-UUID ab, selbst wenn ein If-Match-Header angegeben wird.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene registrierte Agent muss der authentifizierte Teilnehmer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss ein berechtigter registrierter Benutzer im Konto sein. |
| Anforderungstext | Rohdokumentkörper erforderlich ist. Verwenden Sie für das JSON-Beispiel ein Objekt mit exakter `application/json`. |
| Seitenumbruch und Sortierung | Kein Seite-, Offset-, Cursor- oder Sortierparameter nicht auf die Listenreihenfolge angewiesen sind. |
| Einschließen | Keine Funktion zum Einschließen verwandter Ressourcen für eine der Rollen. |
| Preise und Nutzlastgröße | Es wird hier keine universelle numerische Rate oder Größenbeschränkung für Statusdokumente festgelegt. Halten Sie Anwendungsdokumente kompakt und fordern Sie Volumes an. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI mit absoluter Aktivität. |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `stateId` | Ja | Neue UUID für dieses unabhängige Dokument. |
| `registration` | Nein | Optionale UUID des Anwenders/Versuchs. Sorgen Sie für Konsistenz mit der Dokumentzuordnung. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Content-Type` | Ja für JSON | Genau `application/json`; JSON-Stammobjekt, mit verschachtelten Objekten/Arrays nach Bedarf. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| `If-Match` / `If-None-Match` | Keine Bedingung für Erstellung/Aktualisierung eines Status | Kopieren Sie nicht den Profil-ETag-Arbeitsablauf. Eine neue Status-UUID benötigt diese Header nicht. eine vorhandene UUID weiterhin in Konflikt steht. |
| Dokumenttext | Ja | Anwendungsdaten selbst, kein erforderlicher `content`-, `data`- oder Anweisungswrapper. |

**Voraussetzungen und Ersetzungen:** eine genehmigte xAPI-Berechtigung, ein registrierter Agent, eine absolute Aktivitäts-IRI und eine neue Status-UUID. Ersetzen Sie die Beispiel-E-Mail/IRI/UUID durch die genehmigten Werte. Die optionale Registrierungs-UUID gehört in die Abfrage, nicht nur als benutzerdefiniertes Textfeld. Diese Dummy-Werte sind nicht garantiert.

**Methode und Pfad:** `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` auf der Konto-LRS-Basis.

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

**Antwort:** `204 No Content`. UUID beibehalten, die Sie gesendet haben; gibt der Server keine neu zugewiesene ID zurück. GET, die das Dokument exakt umsetzen und seinen Inhalt prüfen. Für ein registrierungsspezifisches Dokument fügen Sie der Abfrage die echte `registration`-UUID hinzu und behalten eine separate Status-UUID bei.

**Konfliktbehandlung:** Eine vorhandene UUID kann `409` mit Text wie `document with id: <state-uuid>, already exists` zurückgeben. Wenn der beabsichtigte Vorgang ein Update Ihres bekannten Dokuments ist, verwenden Sie POST. Wenn es sich wirklich um ein neues unabhängiges Dokument handelt, verwenden Sie eine neue UUID und Zuordnung. Nach einem Timeout wird die ursprüngliche UUID GET, bevor ein weiteres Dokument erstellt wird.

**Fehler:** fehlende/ungültige UUID, IRI, Agent, Registrierung, Version oder Body-/Content-Typ kann `400` zurückgeben. Der unbekannte/nicht berechtigte Agent und die falsche Teilnehmeridentität können ebenfalls nicht validiert werden. Siehe [Fehlerbehebung für Status](#state-errors-and-troubleshooting).

### Endpunkt 8: POST /Aktivitäten/Status

**Zweck:** Erstellen oder aktualisieren Sie das Dokument unter der UUID, die Ihre Anwendung bereitstellt. Exakte JSON MIME-Updates führen eine flache Zusammenführung auf höchster Ebene durch.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene registrierte Agent muss der authentifizierte Teilnehmer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss ein berechtigter registrierter Benutzer im Konto sein. |
| Anforderungstext | Rohdokumentkörper erforderlich ist. Exact JSON MIME führt Objektschlüssel zusammen; RAW-Text-Dokumente werden ersetzt. |
| Seitenumbruch und Sortierung | Kein Seite-, Offset-, Cursor- oder Sortierparameter nicht auf die Listenreihenfolge angewiesen sind. |
| Einschließen | Keine Funktion zum Einschließen verwandter Ressourcen für eine der Rollen. |
| Preise und Nutzlastgröße | Es wird hier keine universelle numerische Rate oder Größenbeschränkung für Statusdokumente festgelegt. Halten Sie Anwendungsdokumente kompakt und fordern Sie Volumes an. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI mit absoluter Aktivität. |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `stateId` | Ja | UUID des zu erstellenden/zu aktualisierenden Dokuments. |
| `registration` | Nein | Verwenden Sie den tatsächlichen Suchbereich dieses unabhängigen Dokuments. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Content-Type` | Ja für JSON-Zusammenführung | Genau `application/json`. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| Bedingte Kopfzeilen | Nicht zur staatlichen POST durchgesetzt | Gehen Sie nicht davon aus, dass das Update durch das veraltete If-Match verhindert wird. |
| JSON-Körper | Ja | Die zu schreibenden Anwendungsschlüssel; kein JSON-Patch-Array oder erforderliche Hüllkurve. |

**Voraussetzungen und Ersetzungen:** Für dieses Aktualisierungsbeispiel erstellen/lesen Sie zunächst Ihr Statusdokument wie oben beschrieben und überprüfen Sie dessen Identitätszuordnung. Ersetzen Sie die Abfrage-UUID, das Postfach und die Aktivitäts-IRI. Für die POST eines neuen Dokuments ist weiterhin eine vom Client zugewiesene UUID erforderlich. keine ID in der Antwort ausgegeben wird.

**Methode und Pfad:** `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state`.

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "sessionNotes": "Updated resume position."
}
```

**Antwort:** `204 No Content`. Bei exakter JSON-MIME bleiben ausgelassene Schlüssel der obersten Ebene erhalten, während ein angegebenes verschachteltes Objekt oder Array diesen gesamten Wert der obersten Ebene ersetzt. In diesem Beispiel wird die alte `resumePosition.offsetSeconds` entfernt, da `resumePosition` durch ein reines Seitenobjekt ersetzt wurde. Geben Sie den vollständigen verschachtelten Wert an, wenn Sie beide Felder beibehalten müssen.

**Erwartetes zusammengeführtes Dokument auf GET:**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Updated resume position."
}
```

**Bestätigen:** Sie das gleiche Dokument, und überprüfen Sie die beabsichtigten Schlüssel, die Beibehaltung der Werte der obersten Ebene und die Ersetzung verschachtelter Werte. ETag kann sich nach dem Schreiben ändern, aber die State-POST erzwingt keine ETag-Voraussetzung. Koordinieren Sie Multiwriter-Updates in Ihrer Anwendung, anstatt sich auf ein benutzerdefiniertes JSON-Versionsfeld zu verlassen oder den bedingten Header als atomares Schloss zu ignorieren.

**Raw-Text-Alternative:** Verwenden Sie eine eindeutige UUID und `Content-Type: text/plain` für ein Raw-Dokument. POST, die denselben Medientyp verwenden, ersetzen den alten Text. es nicht angehängt oder JSON-Merge es nicht. Halte den Content-Typ konsistent. Wechseln Sie ein vorhandenes Dokument nicht zwischen JSON und Nicht-JSON, und fügen Sie kein Zeichensatzsuffix hinzu, vorausgesetzt, es handelt sich um die exakte MIME zum Zusammenführen von JSON-Dokumenten.

**Fehler:** ungültige Identität/UUID/Registrierung/Version, fehlerhaftes JSON, ein Root-JSON-Array mit exakter JSON-MIME oder inkompatible Inhaltstypen können `400` zurückgeben. Führen Sie [Fehlerbehebung für Status](#state-errors-and-troubleshooting) aus.

### Endpunkt 9: DELETE /Aktivitäten/Status

**Zweck:** Entfernen eines ausgewählten Statusdokuments oder einer explizit genehmigten Sammlung von Dokumenten für den angegebenen Agent/die bereitgestellte Aktivität und die optionale Registrierung. Das Löschen wirkt sich auf gespeicherte Anwendungsdaten aus, nicht auf den ALM-Kursfortschritt oder die Lernanweisungen.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene registrierte Agent muss der authentifizierte Teilnehmer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss ein berechtigter registrierter Benutzer im Konto sein. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Seitenumbruch und Sortierung | Kein Seite-, Offset-, Cursor- oder Sortierparameter nicht auf die Listenreihenfolge angewiesen sind. |
| Einschließen | Keine Funktion zum Einschließen verwandter Ressourcen für eine der Rollen. |
| Preise und Nutzlastgröße | Es wird hier keine universelle numerische Rate oder Größenbeschränkung für Statusdokumente festgelegt. Halten Sie Anwendungsdokumente kompakt und fordern Sie Volumes an. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI mit absoluter Aktivität. |
| `agent` | Ja | Registrierter Agent JSON. |
| `stateId` | Optional, aber erforderlich für das Löschen nur eines Dokuments | vorhanden: die ausgewählte UUID zu löschen. Ausgelassen oder leer: den Bereich für das Löschen von Auflistungen verwenden. |
| `registration` | Nein | Filtert das Löschen der Auflistung nach Angabe in diese Registrierung. Ohne diese Option können übereinstimmende Zustandsdokumente aus Registrierungen entfernt werden. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| Bedingte Kopfzeilen | Kein Löschsicherheitsmechanismus | explizite Anwendungsgenehmigung und die richtige UUID/den richtigen Kontext verwenden gehen nicht davon aus, dass ETag-Bedingungen erzwungen werden. |

**Ein Dokument löschen: Kein Text.** Lesen/listen Sie es zuerst, bestätigen Sie die Zuordnung und erhalten Sie eine explizite Genehmigung, bevor Sie gespeicherte Antworten entfernen oder Daten fortsetzen.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
```

**Antwort:** `204 No Content`. Eine fehlende gültige UID kann dieselbe No-op-Antwort erzeugen. Bestätigen Sie das Entfernen, indem Sie den richtigen Kontext auflisten und eine leere individuelle GET behandeln, die immer noch 200 zurückgeben kann.

**Löschen der Sammlung: Kein Text.** Verwenden Sie diese Option nur nach ausdrücklicher Genehmigung für die gesamte ausgewählte Sammlung. Führen Sie zuerst den identischen Agent-/Aktivitäts-/Registrierungsbereich auf.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b
```

**Löschsicherheit:** Durch Löschen oder Leeren von `stateId` wird eine Anforderung eines einzelnen Dokuments in eine Sammlungsanforderung geändert. Durch das Löschen von `registration` wird diese Sammlung über Registrierungen für den Agent/die Aktivität hinweg erweitert. Entfernen Sie keinen der beiden Werte, um einen Eingabefehler zu umgehen. Bewahren Sie Wiederherstellungsinhalte auf, und wenden Sie die Datenaufbewahrungsrichtlinie vor dem genehmigten Löschen an. Diese API stellt keinen Rückgängig-Vorgang bereit.

**Fehler:** fehlende oder ungültige erforderliche Identität/IRI/Version, fehlerhafte UUID/Registrierung oder nicht autorisierter Agent-Kontext können `400` oder einen Autorisierungsfehler zurückgeben. Siehe [Fehlerbehebung für Status](#state-errors-and-troubleshooting).

### Statusfehler und Fehlerbehebung

| Bedingung | Antwort auf Handle | Eigentümer und bestellte Schecks |
| --- | --- | --- |
| Fehlendes/abgelaufenes Token oder fehlende xAPI-Berechtigung | Autorisierungsfehler, häufig 401. | Integrationsentwickler überprüft Host/Token/Rolle. Der Integrationsadministrator überprüft die xAPI-Berechtigung für Anwendungen und die genehmigte Autorisierung. einen kleinen GET erneut versuchen, bevor er schreibt. |
| Fehlender/ungültiger Agent oder nicht berechtigtes Postfach | 400, möglicherweise leer. | Der Administrator überprüft die Berechtigung für &quot;Benutzer&quot; > &quot;Intern/Extern&quot;. Der Entwickler überprüft die genaue Mailto-Identität und die Selbstregel des Teilnehmers. |
| Ungültige oder schemabezogene activityId | 400. | Aktivitätsanbieter/Autor liefert den genauen absoluten IRI; -Entwickler überprüft das Schema und die Codierung. Herstellen Sie keine andere Identität, indem Sie ein Schema vorbereiten. |
| Fehlende/ungültige stateId auf PUT/POST; ungültige Eintragung | 400. | Der Entwickler verwendet die UUID-Zuordnung der Anwendung und die fakultative Registrierung. Keine Einstellung der Administrator-/Autoren-Benutzeroberfläche korrigiert die UUID-Syntax. |
| UUID des vorhandenen Status, die mit PUT verwendet wird | 409; Text aus vorhandenen Dokumenten kann zurückgegeben werden. | Der Entwickler überprüft zuerst das bekannte Dokument. POST für das Update verwenden oder eine neue UUID nur für ein wirklich neues Dokument. If-Match ändert PUT nicht in ein Update. |
| Fehlerhaftes JSON, Root-JSON-Array oder inkompatibles MIME | 400, oft leer. | Der Entwickler überprüft ein JSON-Objekt und den genauen JSON-Medientyp oder behält ein separates RAW-Text-Dokument und seinen Medientyp bei. Keine Benutzeroberflächeneinstellung behebt die Anforderungsformatierung. |
| Unbekannter GET-Parameter oder ungültig seit | 400. | Der Entwickler entfernt die Parameter &quot;include/page/sort/Statement-format&quot; und überprüft einen gültigen Filter für die Dokumentaktualisierungszeit. |
| Fehlende gültige Status-UUID. | Kann ein leerer Wert 200 sein; Die Liste kann [] sein. | Der Entwickler verarbeitet nicht vorhandene Inhalte, überprüft die kontextspezifische Zuordnung und vermeidet die Analyse eines leeren Textkörpers als JSON. |
| Zeitüberschreitung oder Dienstfehler | Kein vom Client erfasster HTTP-Status oder ein zurückgegebener Dienststatus. | Der Entwickler überprüft die ursprüngliche UUID und den Dokumentstatus, bevor er einen Schreibvorgang erneut versucht. Koordiniert beständige Service-Probleme mit dem Integrations-Admin und dem ALM-Support. |

Wenden Sie diese geordnete Prozedur an:
1. **Integrationsentwickler:** identifiziert die exakte Methode, den Host, den Versionsheader, die Abfragewerte, den Inhaltstyp, den Antwortstatus und eine beliebige sichere Nachricht. Gehen Sie nicht davon aus, dass ein leerer Textkörper ein v2-Fehlerarray aufweist.
2. **Integrations-Admin:**. Bestätigen Sie die Anwendungserteilung und die effektive Rolle nur bei Autorisierungsfehlern. Ein Autor kann die OAuth-Berechtigung nicht über eine Moduleinstellung reparieren.
3. **Administrator:** für Agent-Fehler: Bestätigen Sie, dass der ausgewählte registrierte Teilnehmer berechtigt ist. Ein Teilnehmeranruf muss eine eigene Agentenidentität verwenden.
4. **Aktivitätsanbieter/Autor:** für IRI-Fehler geben Sie die gewünschte absolute Identifizierung an. Für die unabhängige Speicherung im Status ist es nicht erforderlich, einen Kurs zu erstellen oder zu registrieren, nur um eine Dokumentanforderung zu korrigieren.
5. **Integrationsentwickler:** überprüft Status-/Registrierungs-UUIDs, das RAW-JSON-Objekt, Merge-/MIME-Regeln und Listen-gegen-Einzelselektoren. Verwenden Sie die POST für ein bestehendes Statusdokument. Für Formatierungen, veraltete Annahmen oder eine wiederverwendete UUID gibt es keine Korrektur der Benutzeroberflächenberechtigung.
6. Lesen Sie die entsprechende Statusliste/das entsprechende Dokument, um das Ergebnis zu bestätigen. Verwenden Sie keine andere UUID, oder erweitern Sie den Gültigkeitsbereich eines DELETE nicht, nur weil eine Antwort unerwartet ausfiel.

### Jeder Schlüssel im Zustandsbeispiel

Das JSON-Dokument ist Ihr Anwendungsschema und kein festes ALM-Statusmodell. Diese Beispieltasten veranschaulichen nützliche Lebenslaufdaten. Ihre Anwendung muss sie interpretieren.

| JSON-Taste/Pfad | Typ | Zweck |
| --- | --- | --- |
| `schemaVersion` | Tage | Version des Anwendungsdokumentschemas nicht die ALM- oder xAPI-Version. |
| `resumePosition` | Einspruch | Die gespeicherte Anwendungsposition. Eine POST mit dieser Taste auf der obersten Ebene ersetzt das gesamte Objekt. |
| `resumePosition.page` | Tage | Anwendungsdefinierte Seiten-/Indexwerte. Legen Sie die Indexkonvention in Ihrem eigenen Player fest. |
| `resumePosition.offsetSeconds` | Tage | Optionale Position innerhalb eines Mediums oder einer Seite, in Sekunden nicht die akkumulierte ALM-Lernzeit. |
| `visitedPages` | Zahlenfeld | Anwendungsseiten wurden bereits besucht. POST ersetzt das Array, wenn es bereitgestellt wird. |
| `answers` | Objektfeld | Anwendungsdefinierte gespeicherte Antworten keine ALM-Quizerstellung oder Grading-Payload. |
| `answers[].questionId` | Zeichenfolge | Die Identifizierung der Anwendungsfrage, keine UUID der Anweisung oder der ALM-Ressource. |
| `answers[].response` | Zeichenfolge | Die Antwort der gespeicherten Anwendung. |
| `preferences` | Einspruch | Voreinstellungen der externen Anwendung, nicht ALM-Konto-/Benutzereinstellungen. |
| `preferences.captions` | boolesch | Ihre Voreinstellung für Anwendungsbeschriftungen. |
| `preferences.textSize` | Zeichenfolge | Ihre Voreinstellung für die Textgröße der Anwendung In diesem Beispiel wird &quot;large&quot; verwendet. |
| `sessionNotes` | Zeichenfolge | Anwendungshinweis, der diesem Statusdokument zugeordnet ist. |

Werte für Identitäts- und Registrierungsabfragen in der Anwendungszuordnung beibehalten Wenn benutzerdefinierte Felder mit ähnlichen Namen in den Textkörper eingefügt werden, werden die erforderlichen Abfrageparameter nicht bereitgestellt. Vermeiden Sie das Speichern von Tokens, Geheimnissen, unnötigen persönlichen Details oder sensiblen Freitextantworten ohne einen genehmigten Zweck.

### Dokument fortsetzen, aktualisieren und beibehalten

1. Lösen Sie den angemeldeten Agenten, die genaue Aktivitäts-IRI, die optionale Registrierung und die gespeicherte Status-UUID über Ihren genehmigten Identitäts-/Zuordnungs-Flow auf.
2. Geben Sie eine GET des Dokuments ein oder listen Sie den richtigen Kontext auf, um seine UUID wiederherzustellen. Behandeln Sie ein leeres Ergebnis als keinen gespeicherten Status, nicht als Kursfehler.
3. Stellen Sie die Position/Antworten über Ihre Anwendungslogik wieder her. Gehen Sie nicht davon aus, dass sich durch State GET die Benutzeroberfläche der ALM-Teilnehmer ändert.
4. POST aller Werte der obersten Ebene, die Sie ändern möchten, in einem vorhandenen Dokument bei Bedarf vollständig verschachtelte Objekte/Arrays einschließen.
5. GET erneut, um die gespeicherten Anwendungswerte zu überprüfen. Behalten Sie die UUID- und Bereichszuordnung für die nächste Sitzung bei.
6. Bewahren Sie das Dokument gemäß Ihrer Anwendungsrichtlinie auf. Verwenden Sie DELETE nur nach ausdrücklicher Genehmigung für dieses Dokument oder diese Sammlung. Löschen des Status nicht als Möglichkeit zum Zurücksetzen eines ALM-Moduls behandeln.

Allgemeine xAPI-Konzepte finden Sie unter [Status- und Aktivitätsprofil-APIs](https://xapi.com/blog/deep-dive-state-activity/). Verwenden Sie die oben genannten Regeln für ALM-UUID, Identität, Aktualisierung und Antwort für tatsächliche Anforderungen.

## Agentenprofil

Ein Agentenprofil ist ein Anwendungsdokument, z. B. die Anzeigeeinstellungen für eine externe Lern-App. Die benutzerdefinierte JSON-Datei ändert kein ALM-Benutzerprofil, keine ALM-Rollen, keine E-Mail-Adresse oder keine Kontoeinstellungen. Verwenden Sie neue eindeutige UUIDs und verwalten Sie die Zuordnung von Agent zu Dokument in Ihrer Anwendung.

### Endpunkt 10: GET /Agents/profile

**Zweck:** ruft ein Profildokument oder eine Liste der Profil-UUIDs für den angegebenen Agent ab.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene Agent muss mit dem Aufrufer übereinstimmen. |
| Administration | `admin:xapi` Der angegebene Agent muss im Konto zugelassen sein. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine Parameter für Seite/Offset/Cursor. Lassen Sie `profileId` für die UUID-Liste aus. |
| Paginierung | Kein Sortierparameter; nicht auf die Listenbestellung angewiesen sind. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `profileId` | Nein | UUID. vorhanden: ein Dokument. Abwesend: Liste der gespeicherten Profil-UUIDs. |
| `since` | Nein | ISO-Datums-/Zeitfilter für Dokumentlisten: streng nach diesem Zeitpunkt aktualisiert. Es handelt sich nicht um einen Speicherzeitfilter für Anweisungen. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |

**Anforderung einer Bereinigungsliste:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
```

**Illustrative Listenantwort:**

```json
[
  "77153109-e065-48ab-aafb-98a88eecdc51"
]
```

Die Arraywerte sind gespeicherte Profil-UUIDs, nicht Agent- oder Benutzer-IDs. Eine Liste ohne Datensätze kann `[]` zurückgeben.

**Zurückgegebene UUID abrufen:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
```

**Illustrative Dokumentantwort:** `200 OK`, mit dem gespeicherten Dokumenttext:

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

Ein ausgefülltes Dokument kann &quot;`ETag`&quot;, &quot;`Last-Modified`&quot; und das gespeicherte Dokument &quot;`Content-Type`&quot; zurückgeben. Behalten Sie das exakt zitierte ETag für eine spätere geschützte PUT bei. kein Tag aus einer hübsch gedruckten Kopie von JSON berechnen. Die Dokumentschlüssel sind anwendungsdefiniert: `schemaVersion` identifiziert Ihr Schema. `preferredLanguage` ist eine Anwendungsvoreinstellung. `preferences.textSize` und `preferences.captions` konfigurieren die externe Anwendung, nicht ALM.

**Fehler und Einschränkungen:** Ungültige Identitäts-, UUID-, Datum-, Version- oder unbekannte Abfrageparameter können `400` zurückgeben. Eine gültige, aber fehlende Dokument-UUID kann `200` ohne Haupttext oder nützliche Dokumentkopfzeilen erzeugen. versuchen Sie nicht, einen leeren Körper mit JSON zu analysieren. [Identitätsprüfungen](#identity-course-and-activity-checks) und [Überprüfungen von Profilinhalten](#profile-preconditions-content-and-size) ausführen. Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 11 PUT /Agents/profile

**Zweck:** Erstellen oder Aktualisieren eines Profildokuments mit einer Bedingung, die dazu beiträgt, versehentliche Überschreibungen zu verhindern. Exakte `application/json`-Updates verwenden eine flache Zusammenführung auf oberster Ebene.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss im Konto zugelassen sein. |
| Anforderungstext | Raw-Dokument JSON erforderlich ist. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `profileId` | Ja | UUID für neues Dokument zur Erstellung; UUID des vorhandenen Dokuments für ein Update. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Content-Type` | Ja für diese Einrichtung | Genau `application/json`. |
| `If-None-Match` | Für Erstellung verwenden | `*` fordert eine reine Erstellungsbehandlung an. |
| `If-Match` | Für Update verwenden | Exakt zitiertes ETag aus dem Dokument GET. Verwenden Sie die entsprechende Bedingung, nicht die erratenen Werte. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| JSON-Dokument | Ja | das Dokument selbst; Es ist kein `content`-Umschlag erforderlich. |

**Voraussetzungen und Ersatz:** validiert den registrierten Agent und die Rolle. Ersetzen Sie die Profil-UUID durch eine neue eindeutige UUID für ein neues Dokument. keine UUID wiederverwenden, die einem anderen Agent oder Aktivitätsprofil zugeordnet ist. Diese Einstellungen wirken sich nur auf das Dokument der externen Anwendung aus.

**Nur-Erstellen-HTTP-Anforderung:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

**Antwort:** `204 No Content`.

**Geschütztes Update:** Lesen Sie das Dokument, bewahren Sie das aktuelle ETag genau auf, und senden Sie das beabsichtigte Dokument mit `If-Match: <quoted-etag-from-get>` anstelle der Bedingung &quot;Nur erstellen&quot;. Verschachtelte Objekte mit identischem Schlüssel werden ersetzt. Schließen Sie daher alle verschachtelten Voreinstellungen ein, die Sie beibehalten möchten, wenn Sie `preferences` aktualisieren.

**Bestätigen Sie:** GET dieselbe Agent-Profil-UUID, überprüfen Sie die gewünschten Schlüssel und alle beibehaltenen Schlüssel der obersten Ebene, und behalten Sie das neue ETag bei.

**Fehler und Einschränkungen:** PUT eines neuen Dokuments ohne Bedingung kann `400` mit `expected etag not found` zurückgeben. Eine nicht bedingte PUT eines vorhandenen Dokuments kann `409` mit `document conflict` zurückgeben. Ein veraltetes/nicht übereinstimmendes Tag oder ein vorhandenes reines Erstellungsziel kann `412` mit `precondition match failed` zurückgeben. Andere Identitäts-/UUID-/Header-/Inhaltsfehler können `400` zurückgeben. [Profiloptionen und Inhalt](#profile-preconditions-content-and-size) befolgen. Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 12: POST /Agents/profile

**Zweck:** Erstellen/Aktualisieren des Anwendungsprofildokuments ohne überwachte PUT-Bedingung. Verwenden Sie diese Option nur, wenn die Anwendung dieses Parallelitätsverhalten bewusst gewählt hat.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss im Konto zugelassen sein. |
| Anforderungstext | Raw-Dokument JSON erforderlich ist. Exakte JSON MIME Sallow-Merge-Tasten der obersten Ebene. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `profileId` | Ja | UUID dieses Dokuments. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Content-Type` | Ja für JSON-Zusammenführung | Genau `application/json`. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| JSON-Körper | Ja | Zu schreibende Dokumentenschlüssel |
| Bedingte Kopfzeilen | Hier kein Sicherheitsmechanismus | Die POST erzwingt nicht die Bereitstellung von `If-Match` oder `If-None-Match`. Verwenden Sie PUT für ein behutsames Update. |

**Voraussetzungen und Ersetzungen:** Wählen Sie den gewünschten registrierten Agent und die Dokument-UUID aus. Erstellen/lesen Sie für das Beispiel-Update zuerst das Dokument aus Abschnitt 11.2. Ersetzen Sie den benutzerdefinierten Voreinstellungswert durch einen Wert, der von Ihrer eigenen Anwendung unterstützt wird.

**HTTP-Anforderung:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "preferredLanguage": "fr-FR"
}
```

**Antwort:** `204 No Content`. `preferredLanguage` ist eine benutzerdefinierte Voreinstellung für externe Apps, nicht die Einstellung für das ALM-Teilnehmergebietsschema. Mit dieser exakten JSON-MIME bleiben vorhandene `schemaVersion` und `preferences` der obersten Ebene erhalten, wenn nur `preferredLanguage` angegeben wird.

**Bestätigen Sie:** GET des Dokuments und überprüfen Sie die neue Voreinstellung sowie die Schlüssel, die beibehalten werden sollen. Wenn kein Dokument vorhanden ist, kann der übermittelte Textkörper das neue Dokument sein. ein vom Server erstelltes Standardeinstellungsschema wird nicht vorausgesetzt.

**Fehler und Einschränkungen:** Ungültiger Agent, UUID, Version, JSON oder inkompatibler JSON-/Nicht-JSON-Inhalt kann `400` zurückgeben. Erwarten Sie keinen veralteten ETag-Schutz von der POST. [Profilinhalt/Parallelitätsprüfungen befolgen](#profile-preconditions-content-and-size). Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 13: DELETE /Agents/profile

**Zweck:** Das ausgewählte Anwendungsprofildokument entfernen. Es wird kein ALM-Benutzer gelöscht und der Lernfortschritt wird nicht gelöscht.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` Der angegebene Agent muss der Aufrufer sein. |
| Administration | `admin:xapi` Der angegebene Agent muss im Konto zugelassen sein. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `agent` | Ja | Registrierter Agent JSON mit Stringified. |
| `profileId` | Ja | UUID des zu entfernenden Dokuments; aus der Liste &quot;Profil&quot;/&quot;Gelesen&quot; oder Ihrer Anwendungszuordnung abrufen. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| Bedingte Kopfzeilen | Nicht erzwungen | Bestätigen Sie vor dem Löschen die beabsichtigte UUID. |

**HTTP-Anforderung:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Antwort:** `204 No Content`. Eine gültige UID, die bereits fehlt, kann denselben No-op-Erfolg erzeugen.

**Bestätigen:** listet die Agentprofile auf und überprüfen Sie, ob die beabsichtigte UUID nicht mehr vorhanden ist. Eine nachfolgende GET für ein einzelnes Dokument kann ein leeres `200`-Dokument sein. Benötigen Sie daher zum Bestätigen des Löschens kein `404`-Dokument.

**Fehler und Einschränkungen:** nicht angegeben `profileId`, ungültige UUID/Agent/Version oder nicht autorisierte Agentenidentität kann `400` zurückgeben. Lassen Sie die UUID nicht aus, um das Löschen aller Elemente zu versuchen, und verlassen Sie sich für den Parallelitätsschutz nicht auf ETag-Header des DELETE. [Profilprüfungen durchführen](#profile-preconditions-content-and-size). Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

## Aktivitätsprofil

Aktivitätsprofile speichern gemeinsame Anwendungsmetadaten für eine Aktivität, z. B. Ihre Ziele für externe Apps und die geschätzte Dauer. Sie ändern weder das Autorenmodul noch die Anforderungen an den Abschluss von ALM-Kursen noch die Teilnehmerbewertungen. Der kontospezifische Dokumentzugriff unterscheidet sich von einem teilnehmerspezifischen Agentenprofil.

Aktivitätsprofilanforderungen erfordern eine absolute Aktivitäts-IRI mit einem Schema wie `https:` oder `urn:`. Eine gespeicherte Modulanforderung ohne Schema kann in einer Modulabschlusserklärung akzeptiert werden, gilt jedoch nicht für eine Aktivitätsprofilanforderung. Fügen Sie kein Schema hinzu, nur um die Validierung zu bestehen: , der eine andere Aktivitätsidentität erstellt. Verwenden Sie für den Dokumenten-Workflow einen entsprechend gestalteten absoluten Aktivitäts-IRI und heben Sie ihn von der ursprünglichen Modul-Identifizierung ab.

### Endpunkt 14: GET /activities/profile

**Zweck:** Abrufen eines Aktivitätsprofildokuments oder Auflisten der gespeicherten Dokument-UUIDs.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Administration | `admin:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine Parameter für Seiten, Offsets oder Cursor. Lassen Sie `profileId` für die UUID-Liste aus. |
| Paginierung | Kein Sortierparameter; Listenbestellung ist keine Garantie. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | Genaue Aktivität-IRI aus der Modul-/Anwendungskonfiguration oder dem vorhandenen Aktivitätsdatensatz. |
| `profileId` | Nein | UUID für ein einzelnes Dokument für eine Liste weglassen. |
| `since` | Nein | Dokumentaktualisierungszeit streng nach dem ISO-Zeitstempel für den Listenabruf. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |

**Anforderung einer Bereinigungsliste:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
```

**Illustrative Listenantwort:**

```json
[
  "314accc8-88d6-4f7b-8985-819170fc0a5b"
]
```

**Aufgelistetes Dokument abrufen:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
```

**Antwort des illustrativen Dokuments:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

`schemaVersion`, `estimatedMinutes`, `difficulty` und `objectives` sind Ihr Anwendungsschema. `objectives` ist ein Array von Textwerten. Dies sind keine Identifizierungen für ALM-Kenntnisse oder eine Möglichkeit, die Autorenkursdauer zu überschreiben. Eine ausgefüllte Antwort kann den gespeicherten MIME-Typ, ETag und Last-Modified enthalten. behalten die exakt zitierten ETag für PUT.

**Fehler und Einschränkungen:** ungültige IRI/UUID/date/version oder unbekannte Abfrageschlüssel können `400` zurückgeben; Eine fehlende gültige Dokument-UUID kann ein leeres `200` zurückgeben, und eine leere Liste kann `[]` zurückgeben. Behalten Sie unabhängige UUIDs für unabhängige Agent-/Aktivitätsdokumente bei, und erzwingen Sie den Dokumentzugriff in der umgebenden App. [Profilinhaltsüberprüfungen durchführen](#profile-preconditions-content-and-size). Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 15: PUT /activities/profile

**Zweck:** Erstellen oder Aktualisieren eines freigegebenen Aktivitätsdokuments mit einer überwachten Anforderung. Exakte JSON MIME Sallow-Merge-Tasten der obersten Ebene.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Administration | `admin:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Anforderungstext | Raw-Dokument JSON erforderlich ist. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI der exakten Aktivität. |
| `profileId` | Ja | Neuer UUID-Code für die Erstellung; UUID dieses Dokuments für die Aktualisierung. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Content-Type` | Ja für JSON-Zusammenführung | Genau `application/json`. |
| `If-None-Match` | Für Erstellung verwenden | `*` für die reine Erstellungsbehandlung. |
| `If-Match` | Für Update verwenden | Exakt zitierter ETag von GET. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| JSON-Körper | Ja | Das Anwendungsdokument selbst. |

**Voraussetzungen und Ersetzungen:** identifizieren die Aktivität, verwenden eine neue unabhängige Profil-UUID für ein neues Dokument und genehmigen das benutzerdefinierte Metadatenschema in Ihrer externen Anwendung. Diese Schreibvorgänge sind kein Konfigurationsarbeitsablauf für Autoren.

**Nur-Erstellen-HTTP-Anforderung:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

**Antwort:** `204 No Content`. Wenn Sie ein Update durchführen möchten, setzen Sie das aktuelle Dokument in GET und ersetzen Sie die Bedingung &quot;Nur erstellen&quot; durch das exakt in Anführungszeichen stehende `If-Match` ETag.

**Bestätigen:** Überprüfen Sie das Dokument, überprüfen Sie die Metadaten und die beibehaltenen Schlüssel der obersten Ebene, und behalten Sie das aktualisierte ETag bei.

**Fehler und Einschränkungen:** neue PUT ohne Bedingung kann `400` mit `expected etag not found` zurückgeben; Eine vorhandene nicht bedingte PUT kann `409` mit `document conflict` zurückgeben. Ein veraltetes Tag oder ein vorhandenes reines Erstellungsziel kann `412` mit `precondition match failed` zurückgeben. Ein übergroßes Aktivitätsdokument kann `403` zurückgeben. die anwendbare Größe ist kontoabhängig und darf nicht von einem anderen Endpunkt abgeleitet werden. Andere IRI-/UUID-/Header-/JSON-Fehler können `400` zurückgeben. [Profilbedingungen und Größenprüfungen](#profile-preconditions-content-and-size) befolgen. Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 16: POST /Aktivitäten/Profil

**Zweck:** Schreiben von Anwendungsmetadaten ohne die von PUT bereitgestellte geschützte Bedingung.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Administration | `admin:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Anforderungstext | Raw JSON-Dokument erforderlich ist. Exakte JSON MIME Sallow-Merge-Tasten der obersten Ebene. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI der exakten Aktivität. |
| `profileId` | Ja | UUID dieses Anwendungsdokuments. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Content-Type` | Ja für JSON-Zusammenführung | Genau `application/json`. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| JSON-Körper | Ja | Benutzerdefinierte Dokumentwerte. |
| Bedingte Kopfzeilen | Nicht erzwungen | Verwenden Sie PUT, wenn das Update ETag-Schutz benötigt. |

**Voraussetzungen und Ersetzungen:** identifizieren zuerst die Aktivität und die Dokument-UUID. Erstellen/Lesen Sie für dieses Beispiel das Dokument aus Abschnitt 12.2. Ersetzen Sie den benutzerdefinierten Wert für die geschätzten Minuten durch den Wert, den Ihre Anwendung anzeigen möchte.

**HTTP-Anforderung:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON, das zum Einfügen bereit ist:**

```json
{
  "estimatedMinutes": 25
}
```

**Antwort:** `204 No Content`. Bei der genauen JSON MIME bleiben andere Metadatenschlüssel der obersten Ebene erhalten. Diese benutzerdefinierte Schätzung aktualisiert weder die ALM-Transkriptzeit noch die Kursdauer des Autors.

**Bestätigen Sie:** GET des gleichen Dokuments und überprüfen Sie die Schätzung und die beibehaltenen Schlüssel.

**Fehler und Einschränkungen:** Ungültige IRI/UUID/Version/JSON oder inkompatible Inhaltstypen können `400` zurückgeben. Überdimensionierte Aktivitätsprofildaten können `403` zurückgeben. Die POST erzwingt keine angegebene ETag-Bedingung. Führen Sie [Prüfungen von Profilinhalten/Parallelität/Größe aus](#profile-preconditions-content-and-size). Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

### Endpunkt 17: DELETE /activities/profile

**Zweck:** Entfernen Sie das ausgewählte Metadatendokument der Anwendung, ohne eine Aktivität, ein Modul, einen Kurs oder eine Lernanweisung zu löschen.

| Element | Regel |
| --- | --- |
| Teilnehmer | `learner:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Administration | `admin:xapi` kontobezogene Aktivitätsdokumentanforderung. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| `activityId` | Ja | IRI der exakten Aktivität. |
| `profileId` | Ja | UUID aus der Dokumentliste/dem Lesevorgang oder Ihrer Anwendungszuordnung. |
| `X-Experience-API-Version` | Ja | `1.0.3`. |
| `Authorization` | Ja | xAPI-Zuweisung. |
| Bedingte Kopfzeilen | Nicht erzwungen | Überprüfen Sie das gewünschte Dokument vor dem Löschen. |

**HTTP-Anforderung:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Antwort:** `204 No Content`, einschließlich eines No-op für eine bereits fehlende gültige UID.

**Bestätigen:** listet die Aktivitätsprofile auf und bestätigt, dass die ausgewählte UUID nicht vorhanden ist. Ein einzelner Lesevorgang kann nach dem Löschen ein leeres `200` zurückgeben.

**Fehler und Einschränkungen:** fehlende/fehlerhafte UUID, ungültige IRI/Version oder Anforderungsverarbeitung können `400` zurückgeben. Lassen Sie `profileId` nicht aus, um eine Löschaktion zu versuchen. Eine bedingte Kopfzeile wird nicht erzwungen. [Profilprüfungen durchführen](#profile-preconditions-content-and-size). Authentifizierungs- und Gewährungsfehler: Siehe [Berechtigungen](#authentication-and-permissions). Ein gültiges v2-Token allein erstellt keinen xAPI-Zugriff.

## Informationen

### Endpunkt 18: GET /about

**Zweck:** ermittelt die vom LRS unterstützte xAPI-Version. Dies ist kein Aktivitätsdetail-Lesevorgang oder ein Tokenberechtigungstest.

| Element | Regel |
| --- | --- |
| Teilnehmer | Keine teilnehmerspezifischen Daten oder erforderliche Teilnehmerzuweisung für diese öffentliche Versionshinweise. |
| Administration | Keine admin-spezifischen Daten oder erforderliche Administratorzusage für diese öffentliche Versionsantwort. |
| Anforderungstext | Nur Abfrage: keine Leiche. |
| Paginierung | Keine. |
| Paginierung | Keine. |
| Einschließen | Keine Unterstützung für eine der beiden Rollen Nur Raw-xAPI/Dokumentantwort. |
| Ratenbehandlung | hier kein fester numerischer Satz festgelegt wurde; Begrenzte Volumes verwenden und [Drosselungsleitfaden](#server-errors-and-throttling) befolgen. |

| Parameter/Kopfzeile | Erforderlich | Zweck |
| --- | --- | --- |
| Abfrageparameter | Ohne | Es ist keine Identifizierung oder Filterung erforderlich. |
| `X-Experience-API-Version` | Nein für Info | Die Versionserkennung erfordert nicht, dass zuerst die Version erraten wird. |
| `Authorization` | Nein für diese Versionsantwort | Eine erfolgreiche About-Antwort autorisiert keine geschützten xAPI-Anforderungen. |
| `Accept` | Empfohlen | `application/json`. |

**HTTP-Anforderung:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/about
Accept: application/json
```

**Antwort:** `200 OK`:

```json
{
  "version": [
    "1.0.3"
  ]
}
```

`version` ist ein Array unterstützter xAPI-Versionszeichenfolgen, keine einzelne Zeichenfolge, Anweisungs-UUID oder ALM-API-Hauptversion. Zum Analysieren dieser Antwort ist keine Anweisungsantwort, kein `included`-Graf oder kein zurückgegebener Versionsheader erforderlich.

**Bestätigen:** Verwenden Sie die gemeldete unterstützte Version für den Header der geschützten Anforderungsversion, und überprüfen Sie dann die tatsächliche xAPI-Erlaubnis durch einen geschützten Lesevorgang.

**Fehler und Einschränkungen:** Endpunkt-/Netzwerk-/Serverfehler sind von der Teilnehmerautorisierung getrennt. Überprüfen Sie die Konto-LRS-URL und die Dienstverfügbarkeit mithilfe von [Serverfehleranleitung](#server-errors-and-throttling). Zusätzliche Filter fügen keine verwandten Ressourcen hinzu oder erweitern Info in Konto-/Aktivitätsinformationen.

## Antwortnavigation und Include-Unterstützung

### Unterstützung für alle Vorgänge und Rollen einbeziehen

xAPI-Anweisungen enthalten ihre eigenen Akteur-, Verb-, Objekt-, Ergebnis- und Kontextstrukturen. Profile geben ein Dokument oder eine UUID-Liste zurück. Dies sind keine v2-Beziehungskurse, und beim Hinzufügen von `include` wird kein ALM-Graf, kein ALM-Benutzer oder keine Registrierung mit der xAPI-Antwort abgerufen.

| Vorgang | Teilnehmer einschließen | Admin Include | Richtige Antwortfamilie |
| --- | --- | --- | --- |
| POST /Anweisungen | Nicht unterstützt | Nicht unterstützt | Normalerweise UUID-Array; Verarbeitung von vorhandenen Datensätzen kann keinen Body zurückgeben. |
| PUT /Anweisungen | Nicht unterstützt | Nicht unterstützt | 204 ohne Körper. |
| GET /Anweisungen | Nicht unterstützt | Nicht unterstützt | Eine Anweisung oder eine `statements`-Auflistung mit optionaler `more`. |
| GET/Agents | Nicht unterstützt | Nicht unterstützt | Person-Objekt; Namen- und Identitätsarrays. |
| GET/Aktivitäten | Nicht unterstützt | Nicht unterstützt | Aktivitätsobjekt |
| GET /Agents/profile | Nicht unterstützt | Nicht unterstützt | Rohdokument oder UUID-Liste. |
| PUT /Agents/profile | Nicht unterstützt | Nicht unterstützt | 204 ohne Text oder einen Fehler aufweist. |
| POST /Agents/profile | Nicht unterstützt | Nicht unterstützt | 204 ohne Text oder einen Fehler aufweist. |
| DELETE /Agents/profile | Nicht unterstützt | Nicht unterstützt | 204 ohne Text oder einen Fehler aufweist. |
| GET /activities/profile | Nicht unterstützt | Nicht unterstützt | Rohdokument oder UUID-Liste. |
| PUT /activities/profile | Nicht unterstützt | Nicht unterstützt | 204 ohne Text oder einen Fehler aufweist. |
| POST /Aktivitäten/Profil | Nicht unterstützt | Nicht unterstützt | 204 ohne Text oder einen Fehler aufweist. |
| DELETE /activities/profile | Nicht unterstützt | Nicht unterstützt | 204 ohne Text oder einen Fehler aufweist. |
| GET /activities/state | Nicht unterstützt | Nicht unterstützt | Raw-Status-Dokument oder entsprechende UUID-Liste. |
| PUT /activities/state | Nicht unterstützt | Nicht unterstützt | 204 ohne Gehäuse; Eine vorhandene Status-UUID kann einen Konflikt verursachen. |
| POST /Aktivitäten/Status | Nicht unterstützt | Nicht unterstützt | 204 ohne Text nach dem Schreiben eines Dokuments. |
| DELETE /Aktivitäten/Status | Nicht unterstützt | Nicht unterstützt | 204 ohne Gehäuse; Der Bereich weicht ab, wenn stateId ausgelassen wird. |
| GET /about | Nicht unterstützt | Nicht unterstützt | `version`-Array. |

Für xAPI-GET-Endpunkte mit einer definierten Abfrage-Positivliste kann ein unbekannter `include`-Parameter `400` zurückgeben. Das Fehlen einer Include-Funktion bedeutet nicht, dass die entsprechende ALM-Ressource nicht vorhanden ist. Rufen Sie diese Ressource über einen separat autorisierten v2-Endpunkt ab.

### Entdecken Sie das Modul IRI bis v2

Dieser unterstützende Workflow verwendet **v2**, nicht die xAPI-Basis. **Teilnehmer:** `learner:read` für einen barrierefreien Kurs. **Administrator:** `admin:read` für den Kontokurs. Behalten Sie den gleichen Kontobereich bei, und überprüfen Sie beide Kontexte separat.

Die folgenden IDs veranschaulichen dies. Für Ihr Konto zurückgegebene IDs verwenden keine echte Registrierungs- oder Modulressource erstellen, indem diese Beispielsegmente verkettet werden. Die angezeigte JSON wird mit den Navigationstasten abgekürzt. Nicht zugehörige Antwortfelder werden weggelassen.

**Schritt 1: den Kurs ohne &quot;include&quot; lesen.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001
Accept: application/vnd.api+json
Authorization: Bearer <v2-access-token>
```

**Abgekürzte Antwort:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Lesen Sie `data.id` und `data.type`. `data.attributes.loType` beschreibt das ALM-Lernobjekt. `data.relationships.instances.data` ist ein Array von Verknüpfungsobjekten: jeder hat ein `id` und ein `type`. Dies ist eine Verknüpfung, nicht die vollständigen Instanzdaten.

**Schritt 2: die Instanzen einschließen.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances
```

**Abgekürzte Antwort:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Suchen Sie das eingeschlossene Objekt, dessen Typ und ID **mit der Verknüpfung für die gewünschte Instanz** übereinstimmen. Wählen Sie nicht das erste Element in &quot;`included`&quot; aus, oder vergleichen Sie es nur mit &quot;`id`&quot;. Lesen Sie diese Instanz &quot;`relationships.loResources.data`&quot;, um ihre Modulressourcen zu ermitteln.

**Schritt 3: den verschachtelten Modulpfad erweitern.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources
```

**Abgekürzte Antwort:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    }
  ]
}
```

Abgleichen der Modulverknüpfung mithilfe von `(type, id)`. Überprüfen Sie für ein xAPI-Aktivitätsmodul die zurückgegebenen Modulattribute für `resourceType: Activity` und `resourceSubType: XAPI`. Lesen Sie die `relationships.resources.data`-Datei, die mit der tatsächlichen Ressource verknüpft ist. Ein Attribut ist ein Wert für das Objekt. Eine Beziehung ist eine Verknüpfung zu einer anderen Ressource.

**Schritt 4: erweitern Sie die Ressource und kopieren Sie die Aktivität IRI.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources.resources
```

**Abgekürzte Antwort:**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1_resource",
      "type": "resource",
      "attributes": {
        "contentType": "Activity",
        "location": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111"
      }
    }
  ]
}
```

Befolgen Sie dieselben `(type, id)`, die von der Kursinstanz zum Modul zur Ressource passen. Lesen Sie für die zugeordnete Ressource **`attributes.location`**, und vergleichen Sie sie mit der gespeicherten Author-xAPI-Modul-IRI. Dies ist der Wert, der als Abschlussanweisungsaktivität `object.id` oder als `activity`/`activityId` in der relevanten xAPI-Abfrage verwendet werden soll. Eine Ressource `id` ist kein Ersatz für `location`.

Ein gepunkteter Include-Pfad ist ein Querpfad in v2. Es ist kein xAPI-Filter. Zugehörige Daten sind möglicherweise aufgrund der Ressourcenkonfiguration, des Kontos, der Rolle oder der angeforderten Ansicht nicht verfügbar oder nicht vorhanden. Das Fehlen einer Verknüpfung belegt nicht, dass es nie ein Objekt gegeben hat. Leere oder fehlende enthaltene Daten berechtigen den Anrufer nicht, ein anderes Rollentoken zu verwenden oder eine IRI herzustellen.

### Native xAPI-JSON richtig lesen

| Antwort | Weitere Informationen | Identität/Navigationsregel |
| --- | --- | --- |
| POST | UUID-Array der obersten Ebene | Jeder Wert ist eine Anweisungsidentität. Verwenden Sie es als `statementId` für einen separat autorisierten Lesevorgang. |
| Einzelanweisung GET | `id` auf oberster Ebene, `actor`, `verb`, `object`, `result`, `context` | Kein `data`-Wrapper. Lesen Sie den tatsächlichen `object.objectType`, bevor Sie `object.id` interpretieren. |
| Anweisungsauflistung | `statements[]` und optional `more` | Lesen Sie jede Raw-Anweisung. Folgen Sie der zurückgegebenen Fortsetzung. Es ist kein v2 `links.next`- oder `included`-Graf erforderlich. |
| Aktivitätsobjekt | `id`, `objectType`, optional `definition` | Die ID ist ein IRI. Die Definition enthält Sprachzuordnungen und optionale Interaktions-/Erweiterungsdaten. |
| Agent-Objekt | `objectType`, `mbox`, optional `name` | Mailbox-IFI für Teilnehmeranweisungen keine numerische ALM-Benutzer-ID. |
| StatementRef-Objekt | `objectType: StatementRef`, `id` | ID ist eine UUID der Anweisung, keine Activity IRI. |
| SubStatement-Objekt | `objectType: SubStatement`, `actor`, `verb`, `object` | Embedded-Anweisung; keine separate eigenständige LRS-Datensatz-ID. |
| Person GET /Agents | `objectType: Person`, Arrays wie `name` und `mbox` | Kombinierte Informationen, kein Agent mit skalaren Identitätseigenschaften. |
| Profil-ID-Liste | UUID-Array der obersten Ebene | Suchen und behalten Sie die UUID des gewünschten Anwendungsdokuments bei. |
| Profildokument | Body plus gespeichert `Content-Type`, ETag und Last-Modified, wenn aufgefüllt | Analysieren Sie nach MIME und Ihrem Schema. Eine 200 kann leer sein. |
| Status-UUID-Liste | UUID-Array der obersten Ebene | Verwenden Sie die richtige Agent-/Aktivitäts-/Registrierungsliste und Ihre Anwendungszuordnung. kein JSON:API-Typ/ID-Join. |
| Staatspapier | Rohkörper plus Inhaltstyp, ETag und Zuletzt geändert, wenn ausgefüllt | Anwendungsdefiniertes Schema. Leer 200 kann bedeuten, dass kein Dokument vorhanden ist. Abfrageidentitätswerte sind keine Textkörper-Hüllkurvenfelder. |
| Informationen | `version[]` | Nur unterstützte Versionszeichenfolgen. |

Verwenden Sie für ein Activity-förmiges Anweisungsobjekt ohne einen expliziten Objekttyp die Activity-Interpretation. Bei Agent- und Gruppenobjekten kann die Identität Postfachfelder und Mitglieder anstelle einer Aktivitäts-ID verwenden. Versuchen Sie keine universelle `(type, id)`-Verknüpfung über diese nativen xAPI-Modelle hinweg: Die `(type, id)`-Regel gilt für den unterstützenden v2-Beziehungs-Graf.

Optionale Eigenschaften können fehlen. Gleicht fehlende `result.success` nicht mit einem Fehler, fehlende `result.completion` mit einem Befehl zum Zurücksetzen des Fortschritts oder fehlende `definition` mit einer ungültigen Aktivitäts-ID. Lesen Sie die tatsächliche Antwort und bewahren Sie unbekannte Erweiterungstasten für Ihre Anwendung auf, wenn Sie einen vollständigen Datensatz archivieren.

## Fehler und Fehlerbehebung

Verwenden Sie den HTTP-Status, den Typ des Antwortinhalts, die verfügbare Nachricht und den aufgerufenen Vorgang/die aufgerufene Rolle. Manche Fehler haben keinen Text, und manche Nachrichten sind reiner Text. Sie müssen nicht bei jedem Fehler ein Array der Version 2 `errors` oder einen universellen benannten xAPI-Fehlercode haben. Schwärzen Sie Autorisierungswerte, persönliche Informationen, geschützte URLs und Diagnosedetails, bevor Sie einen Fehler freigeben.

Jede der folgenden Bedingungen verweist auf ein bestelltes Verfahren mit dem verantwortlichen Integrations-/Benutzeroberflächeneigentümer.

| Bedingung | HTTP/Status oder verfügbare Nachricht | Bestellte Prozedur |
| --- | --- | --- |
| Fehlende, abgelaufene oder nicht genehmigte Autorisierung | 401; Ein Gewährungsfehler kann &quot;`Approved scopes doesn't have permission to access this resource`&quot; aussagen. | [15.1 Authentifizierung und Berechtigungen](#authentication-and-permissions). |
| Falsche xAPI-Version oder fehlende obligatorische Kopfzeile | 400, möglicherweise leerer Körper. | [15.2 Anforderungsformat &#x200B;](#headers-query-values-and-json). |
| Unbekannter Abfrageschlüssel, v2-Parameter &quot;page/include/sort&quot; oder inkompatible Filter für einzelne IDs | 400, möglicherweise leerer Körper. | [15.2 Anforderungsformat &#x200B;](#headers-query-values-and-json). |
| Fehlerhaftes JSON, falscher Werttyp, ungültiger Erweiterungsschlüssel, Sprachtag, Punktzahl oder Dauer | 400, möglicherweise leerer Körper. | [15.2 Anforderungsformat &#x200B;](#headers-query-values-and-json). |
| Unbekannter/nicht qualifizierter Agent oder Teilnehmerakteur stimmt nicht überein | 400; GET /Agents können bei einem Fehler `{}` zurückgeben. | [15.3 Identität/Konfiguration](#identity-course-and-activity-checks). |
| Aktivität für das Konto nicht gespeichert | 404. | [15.3 Identität/Konfiguration](#identity-course-and-activity-checks). |
| Anweisungs-UUID fehlt, ungültig oder nicht gefunden | Ungültige Eingabe kann 400 zurückgeben; Ein nicht vorhandener normaler Datensatz kann 404 zurückgeben. | [15.4 IDs und Duplikate](#statement-ids-duplicates-and-voiding). |
| Die PUT-Body-ID unterscheidet sich von der Abfrageanweisung-ID oder doppelte IDs treten in einem Stapel auf. | 400. | [15.4 IDs und Duplikate](#statement-ids-duplicates-and-voiding). |
| Bestehende UUID kollidiert mit der übermittelten Anweisung | 409, normalerweise ohne eine ausgefüllte Anweisungsantwort. | [15.4 IDs und Duplikate](#statement-ids-duplicates-and-voiding). |
| Falsche Methode zum Lesen eines stornierten Originals oder eines gesperrten Teilnehmers, der storniert wurde | Normal-ID voided read can return 404; ungültige/eingeschränkte ungültige Lesezugriffe können 400 zurückgeben. | [15.4 Annullierung](#statement-ids-duplicates-and-voiding). |
| Neue Profil-PUT hat keine Bedingung | 400; `expected etag not found` kann zurückgegeben werden. | [15.5 Profilvorbedingungen](#profile-preconditions-content-and-size). |
| Bestehende Profil-PUT hat keine Bedingung | 409; `document conflict` kann zurückgegeben werden. | [15.5 Profilvorbedingungen](#profile-preconditions-content-and-size). |
| Profil &quot;If-Match&quot; ist veraltet oder das Ziel &quot;Nur erstellen&quot; ist bereits vorhanden | 412; `precondition match failed` kann zurückgegeben werden. | [15.5 Profilvorbedingungen](#profile-preconditions-content-and-size). |
| Profil-UUID/JSON/Inhaltstyp ist ungültig oder das DELETE hat seine UUID weggelassen. | 400. | [15.5 Profilinhalt](#profile-preconditions-content-and-size). |
| Überdimensioniertes Aktivitätsprofil | 403; In einer Nachricht zur Ablehnung der Größe kann auf Inhalte hingewiesen werden, die größer als 1 MB sind. Bestätigen Sie die tatsächlich geltende Kontobeschränkung, anstatt diese Formulierung als universellen Schwellenwert zu behandeln. | [15.5 Profilgröße](#profile-preconditions-content-and-size). |
| Serververarbeitungsfehler | 500 oder ein anderer Dienstfehler. | [15.6 Serverfehler](#server-errors-and-throttling). |
| Anforderungsdrosselung, wenn zurückgegeben | 429; auf &quot;Retry-After&quot; folgen, sofern angegeben. | [15.6 Drosselung](#server-errors-and-throttling). |
| Anweisung gespeichert, aber Modul/Kurs nicht vollständig | Kann ein HTTP-Erfolg sein, kein Fehlerumschlag. | [15.3 Identität/Konfiguration](#identity-course-and-activity-checks). |
| Status-PUT verwendet eine vorhandene UUID erneut | 409; Text aus vorhandenen Dokumenten kann zurückgegeben werden. | [Fehlerbehebung für Status](#state-errors-and-troubleshooting); POST für ein bekanntes Dokumentaktualisierungsprogramm verwenden. |
| Zustandsidentität, UUID, Textkörper, MIME oder Listenabfrage ist ungültig | 400, oft leer. | [Fehlerbehebung für Status](#state-errors-and-troubleshooting); Keine UI-Einstellung repariert Formatfehler. |
| State-DELETE lässt stateId aus oder leert es. | Es kann zu einem Löschen der Auflistung kommen, ein Wiederholungsversuch für ein einzelnes Dokument ist nicht möglich. | Bestätigen Sie vor dem Senden den beabsichtigten Umfang und die Genehmigung im [State DELETE](#endpoint-9-delete-activitiesstate). |
| Erfolgreiches leeres Ergebnis | Die Anweisungsabfrage kann `statements: []`; enthalten. Profil-/Statuslisten können `[]` sein. ein einzelnes fehlendes Dokument kann ein leeres 200-Element sein; DELETE einer fehlenden UUID kann 204 sein. | Überprüfen Sie die erwarteten Antwortformen, bevor Sie eine Fehlerprozedur anwenden. |

Ein abgekürzter Autorisierungsfehler, bei dem die sensitive Diagnose nicht ausgeführt wurde, kann wie folgt aussehen:

```json
{
  "status": "UNAUTHORIZED",
  "title": "Execution Error",
  "source": {
    "info": "Approved scopes doesn't have permission to access this resource"
  }
}
```

`status` beschreibt das Autorisierungsergebnis, `title` beschreibt die Antwort und `source.info` erklärt den Gewährungsfehler. Kopieren oder teilen Sie kein Token oder eine Diagnose-URL aus der vollständigen Antwort.

### Authentifizierung und Berechtigungen

**Eigentümer:** Integrationsentwickler für die Verarbeitung von Anforderungen/Token; Integrationsadministrator für Anwendungsberechtigungen. Ein Autor kann einen OAuth-Grant nicht reparieren, indem er ein Modul ändert.

1. Bestätigen Sie, dass für die Anforderung die richtige regionale LRS-URL und ein aktuelles Bearer-Token verwendet werden, ohne dass versehentliche Leerzeichen oder alternative Kontoanmeldeinformationen verwendet werden.
2. Bestätigen Sie, dass es sich bei der effektiven Tokenrolle um den gewünschten Teilnehmer oder Administrator handelt. Eine Rollenauswahl oder eine Rolle in der Admin-Benutzeroberfläche ist kein Beweis für einen gewährten xAPI-Umfang.
3. **Integrations-Admin-Benutzeroberfläche:** Öffnen Sie **Anwendungen**, wählen Sie die Integration aus und überprüfen Sie die beabsichtigte rollenspezifische Lese-/Schreibberechtigung für xAPI. Ersetzen Sie keinen reinen v2-Stipendium.
4. Schließen Sie den genehmigten Autorisierungsfluss für `learner:xapi` oder `admin:xapi` ab. die entsprechenden Anmeldeinformationen abzurufen und zu überprüfen. Gehen Sie nicht davon aus, dass eine Aktualisierung eine fehlende Finanzhilfe hinzufügt.
5. Wiederholen Sie einen kleinen geschützten GET, bevor Sie einen Abschluss senden oder ein Dokument schreiben. Wenn dies immer noch fehlschlägt, geben Sie nur einen geschwärzten Status/eine geschwärzte Nachricht und den Vorgang/die Rolle an Ihren Supporteigentümer weiter.

### Kopfzeilen, Abfragewerte und JSON

**Eigentümer:** Integrationsentwickler. Es gibt keine Benutzeroberflächeneinstellung für Administratoren oder Autoren, die fehlerhaftes JSON, eine falsch codierte Abfrage, einen falschen Versionsheader oder einen ungültigen Werttyp behebt.

1. Ordnen Sie die HTTP-Methode, den xAPI-Pfad, den erforderlichen Versionsheader und die Textkörperfamilie der Endpunkttabelle zu. Verwenden Sie Standardkopfzeilen zu GET-Beispielen mit Abkürzungen.
2. Entfernen Sie unbekannte Abfrageschlüssel, einschließlich v2 `page[...]`, `sort`, `ids` und `include`. Entfernen Sie bei einer einzelnen Anweisungs-ID die Erfassungsfilter, und geben Sie nicht sowohl normale als auch ungültige IDs an.
3. Überprüfen, ob Agent JSON einmal URL-codiert ist. Überprüfen Sie UUIDs, Datums-/Uhrzeiten, Grenzwerte für positive Seiten und boolesche Werte anhand der Parametertabelle.
4. Validieren der JSON-Syntax und -Werttypen: `object` anstelle eines fabrizierten Umschlags; boolesche Vervollständigung/Erfolg; numerische Werte; Arrays für Arrays; language-map-Werte als Zeichenfolgen an. Lassen Sie unbekannte optionale Werte aus, anstatt Nullebenen in normale Anweisungsfelder einzufügen.
5. Überprüfen der Punktzahlgrenzen und des skalierten Bereichs; eine verstrichene ISO-Dauer verwenden, z. B. `PT12M30S`; Vollständige IRIs für Erweiterungsschlüssel und den gewünschten JSON-Werttyp verwenden.
6. Wiederholen Sie nur die korrigierte Anforderung. Wenn ein Schreibvorgang bereits akzeptiert wurde, überprüfen Sie die ursprüngliche UUID, bevor Sie sie erneut senden.

### Überprüfung der Identität, des Kurses und der Aktivität

**Eigentümer:** Administrator für registrierte Teilnehmer und Registrierung; Autor für das Modul IRI und Publikation; Integrationsentwickler für passende Anforderungsidentitäten.

1. **Admin-Benutzeroberfläche > Benutzer > Intern/Extern:** bestätigen, dass das Postfach zu dem vorgesehenen registrierten, teilnahmeberechtigten Teilnehmer in diesem Konto gehört. Verwenden Sie keine unabhängige Test-E-Mail oder einen Benutzer aus einem anderen Konto.
2. Vergleichen Sie die Mailbox mit dem effektiven Tokeninhaber für einen Teilnehmeranruf. Überprüfen Sie die Agentenidentitäten auch in optionalen Lehrer-/Team-/Objektpositionen. Das Hinzufügen von Kontext umgeht die Identitätsvalidierung nicht.
3. **Autor-UI > Kurs > Aktivitätsmodul:** bestätigt die gespeicherte xAPI-Modul-IRI, den xAPI-Modultyp und die Veröffentlichung. Kopieren Sie die IRI genau, anstatt eine zusammengesetzte Ressourcen-ID oder die externe Start-URL zu verwenden, ohne dies zu überprüfen.
4. **Arbeitsablauf für den Administrator-Kurs/die Registrierung:** Überprüfen Sie die beabsichtigte Teilnehmerregistrierung und Kursinstanz, insbesondere, wenn mehrere Instanzen oder wiederkehrende Kurse betroffen sind. Die Registrierungs-UUID ist keine automatische Instanzauswahl. Wenn der Teilnehmer eine primäre und eine zusätzliche Registrierung hat, senden Sie die Erweiterung `courseInstanceId`. Siehe [6.11 Teilnehmer mit mehr als einer Registrierung für einen Kurs](#learners-with-more-than-one-enrollment-in-a-course).
5. Lesen Sie die gespeicherte Anweisung, vergleichen Sie den Akteur/IRI/result, und überprüfen Sie dann das Modul und andere Kursabschlussanforderungen. Ein gültiger LRS-Datensatz kann ein Informationsdatensatz bleiben, wenn die ALM-Zuordnung nicht aufgelöst wird.
6. Bestätigen Sie für Aktivität GET 404, dass eine entsprechende Aktivität tatsächlich in diesem Konto erfasst wurde. Die Modulveröffentlichung allein ist kein Beweis dafür, dass das LRS-Aktivitätsdetail vorhanden ist.
7. Wenn Sie Unterschiede melden möchten, sollte der Administrator den xAPI-Aktivitätsbericht und das Teilnehmertranskript für den richtigen Zeitraum vergleichen. Überprüfen Sie die angegebenen skalierten/Raw-/Max-Werte, bevor Sie die Autor-Einstellungen ändern.

### Anweisungs-IDs, Duplikate und Ungültigerklärung

**Eigentümer:** Integrationsentwickler; Administrator-/Supporteigentümer nur für den separat genehmigten ALM-Arbeitsablauf zur Fortschrittskorrektur. Es gibt keine UI-Einstellung, mit der eine fehlerhafte oder wiederverwendete Statement-UUID repariert wird.

1. Stellen Sie die gewünschte UUID aus der ursprünglichen POST-Antwort, einer zuvor abgerufenen Anweisung oder Ihrem ursprünglichen Ereignisjournal wieder her. Erstellen Sie es nicht aus einer Kurs-, Benutzer- oder Registrierungs-ID.
2. Vergleichen Sie zum PUT einen optionalen Textkörper `id` mit der Abfrage `statementId`. Entfernen Sie für einen Stapel doppelte IDs innerhalb dieser einen Anforderung.
3. Wenn bereits eine Ereignis-UUID vorhanden ist, rufen Sie das autorisierte Original ab, und vergleichen Sie das beabsichtigte Ereignis. Verwenden Sie zum Bearbeiten des gespeicherten Ereignisses nicht die PUT und versuchen Sie nicht, dasselbe Ereignis mit einer neuen UUID erneut zu verwenden, nur um einen Konflikt zu vermeiden.
4. Überprüfen Sie nach einem mehrdeutigen Timeout, einem gemischten Batch oder einer 204-POST-Antwort jede beabsichtigte UUID, bevor Sie entscheiden, was erneut gesendet werden muss.
5. Bei einem ungültigen Original ist seine UUID von der neuen ungültigen UUID-Anweisung zu unterscheiden. Fordern Sie sie nicht mit dem normalen `statementId`-Filter an. Der vom Administrator stornierte Abruf verwendet `voidedStatementId`; Teilnehmer liest mit diesem Filter sind eingeschränkt.
6. **Admin/Author-Benutzeroberfläche:** Keine Moduleinstellung macht eine Anweisung rückgängig oder ändert die UUID. Wenn der ALM-Fortschritt korrigiert werden muss, koordinieren Sie den separat unterstützten administrativen Arbeitsablauf. Durch das Leeren eines Datensatzes werden die bereits verarbeiteten Lernoffekte nicht rückgängig gemacht.

### Voraussetzungen, Inhalt und Größe des Profils

**Eigentümer:** Integrationsentwickler für Dokumentenidentität, Schema, Inhalt und Parallelität; Integrations-Admin für Zugriffszuschüsse ALM-Unterstützung für die anwendbare maximale Servicegröße. Diese Dokumente sind keine Autorenkurseinstellungen.

1. Rufen Sie die UUID aus der gewünschten Profilliste oder der Anwendungszuordnung ab. Unterscheiden Sie sie von allen anderen unabhängigen Agenten-/Aktivitätsdokumenten. Bestätigen Sie den Kontext und die Berechtigung für den Agent/die Aktivität, bevor Sie die Aktualisierung oder das Löschen durchführen.
2. Zum Erstellen senden Sie eine neue UUID mit `If-None-Match: *`. GET Sie bei einer PUT mit einem vorhandenen Dokument das aktuelle Dokument und kopieren Sie den exakt zitierten ETag in `If-Match`.
3. Lesen Sie das Dokument am 409/412 erneut und stimmen Sie die gewünschten Änderungen ab. Verwerfen Sie die Voraussetzung nicht, um ein Überschreiben zu erzwingen. POST und DELETE erzwingen die beworbene Bedingung nicht, verwenden Sie daher gegebenenfalls eine geschützte PUT.
4. Verwenden Sie exakte `Content-Type: application/json` für eine JSON-Objektzusammenführung. Wechseln Sie nicht unbeabsichtigt zwischen JSON und anderen Inhaltstypen. Schließen Sie alle gewünschten verschachtelten Objekt-/Arrayinhalte ein, wenn Sie diesen Schlüssel der obersten Ebene ersetzen.
5. Für ein übergroßes Aktivitätsprofil entfernen Sie unnötige Inhalte oder teilen Sie Ihr Anwendungsdesign in entsprechend unabhängige Dokumente mit eindeutigen UUIDs auf. Bitten Sie den ALM-Support, die Kontobeschränkung zu bestätigen. Ein Benutzeroberflächenfeld &quot;Administrator/Autor&quot; überschreibt keine Ablehnung der Nutzlastgröße des Diensts.
6. Bei einer leeren erfolgreichen GET sollten Sie ein fehlendes Dokument behandeln, anstatt einen nicht vorhandenen JSON-Text zu analysieren. Behalten Sie zum DELETE die erforderliche UID bei, und bestätigen Sie das Entfernen über die Liste.
7. **Die Integrations-Admin-Benutzeroberfläche:** überprüft die Anwendungsberechtigungen nur, wenn der Fehler ein Autorisierungs-/Gewährungsproblem ist. Behandeln Sie eine Tokenänderung nicht als Mittel gegen ungültiges JSON oder veraltetes ETag.

### Serverfehler und Drosselung

**Eigentümer:** Integrationsentwickler für Wiederholungsdisziplin; Integrationsadministrator für die Koordinierung des Supports ALM-Unterstützung für anhaltende Dienstausfälle oder Fragen zu Kontobegrenzungen. Für einen Serverfehler gibt es keine Korrektur der Benutzeroberfläche des Autors.

1. Aufzeichnung des HTTP-Status, des Betriebs, der Uhrzeit und der Identifizierung der sicheren Korrelation; Token, persönliche Datensätze und geschützte Diagnose-URLs schwärzen.
2. Wenn eine Antwort auf die Rate &quot;Retry-After&quot; enthält, berücksichtigen Sie sie. Verwenden Sie andernfalls einen begrenzten Backoff, und reduzieren Sie das parallele Anforderungsvolumen, anstatt es sofort zu wiederholen.
3. Wiederholen Sie den Lesevorgang, falls erforderlich. Bei einem Schreibvorgang sollten Sie zuerst die ursprüngliche UUID oder den ursprünglichen Dokumentstatus lesen/überprüfen, um zu vermeiden, dass ein weiteres Lernereignis erstellt oder eine Dauer zweimal angewendet wird.
4. Behalten Sie die UUID des Ereignisses und die beabsichtigte Payload für einen gerechtfertigten Wiederholungsversuch bei. Versuchen Sie 400, 409 oder 412 nicht erneut, als handele es sich um temporäre Serverfehler.
5. Wenn weiterhin Fehler auftreten, bitten Sie den Integrationsadministrator, sich mit dem ALM-Support abzustimmen. Geben Sie die geschwärzten Vorgänge/Rollen/Status und relevanten Konfigurationsfakten, nicht die Anmeldedaten an.

## Häufige Workflows und Startprüfungen

### Schließen Sie ein Modul ab und rufen Sie dann den Datensatz ab und melden Sie ihn.

1. Der Integrations-Admin genehmigt die rollenspezifische xAPI-Gewährung. Der Autor veröffentlicht das xAPI-Modul. Der Administrator registriert den Testteilnehmer.
2. Entdecken Sie mithilfe des autorisierten Setup-/Lese-Workflows das genaue aktuelle Modul-IRI und die registrierte Teilnehmer-Mailbox.
3. POST der Vollständigkeitsstichprobe mit den tatsächlichen Werten. Behalten Sie die UUID des zurückgegebenen Ereignisses bei.
4. Geben Sie die genaue Anweisung ein, und bestätigen Sie das Eingabeergebnis sowie die generierten Speicher-Metadaten.
5. Bestätigen Sie das Modulergebnis und die verbleibenden Kursanforderungen und generieren Sie dann den Admin xAPI-Aktivitätsbericht.
6. Archivieren Sie den Datensatz gemäß Ihrer Aufbewahrungs- und Datenschutzrichtlinie.

### Aufzeichnen einer umfassenderen Interaktion auf Fragenebene

Verwenden Sie einen separaten Aktivitäts-IRI für eine bestimmte Frage. Diese Frage-Identifizierung und die unten stehenden lokalen Option-IDs werden von Ihrem Aktivitätsanbieter definiert. Kein ALM-Endpunkt gibt sie automatisch aus. Ersetzen Sie nicht den gesamten Modul-IRI durch eine Frage-IRI und gehen Sie davon aus, dass der Modulabschluss weiterhin zugeordnet wird.

**Methode und Pfad:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Berechtigung:** Teilnehmer `learner:xapi` mit dem Anruferpostfach oder Administrator `admin:xapi` mit einem berechtigten Kontoagenten. **Voraussetzungen:** genehmigte xAPI-Autorisierung, registrierter Agent und ein vereinbartes Frage-/Antwortschema. Ersetzen Sie die Ereignis-UUID, das Postfach, den Fragen-IRI, die Optionen und den Zeitstempel.

**JSON, das zum Einfügen bereit ist:**

```json
{
  "id": "6f7cf43d-2907-4f77-a6e8-bc7b4fab2e44",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/answered",
    "display": {
      "en-US": "answered"
    }
  },
  "object": {
    "id": "https://example.com/xapi/activities/safety-check-question-1",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safety check"
      },
      "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
      "interactionType": "choice",
      "correctResponsesPattern": [
        "stop"
      ],
      "choices": [
        {
          "id": "stop",
          "description": {
            "en-US": "Stop and complete the safety check"
          }
        },
        {
          "id": "continue",
          "description": {
            "en-US": "Continue without checking"
          }
        }
      ]
    }
  },
  "result": {
    "response": "stop",
    "success": true,
    "duration": "PT8S"
  },
  "timestamp": "2026-01-15T10:20:00.000Z"
}
```

`answered` identifiziert die Aktion. `definition.type` identifiziert eine Interaktionsaktivität. `interactionType: choice` wählt das Auswahlformat aus; `correctResponsesPattern` listet die richtigen lokalen Antwortzeichenfolgen auf. `choices` definiert die Option `id` und die Sprachzuordnung `description`. `result.response: stop` ist die tatsächlich ausgewählte lokale ID. `success: true` beschreibt dieses Antwortergebnis, und `duration: PT8S` beträgt acht Sekunden. Keine dieser Option-IDs ist eine Statement-UUID oder ALM-Benutzer-ID.

**Bestätigen:** Behalten Sie die neue UUID bei, und führen Sie die GET des exakten Datensatzes durch. Überprüfen Sie die ausgewählte Antwort- und Interaktionsdefinition. Dies ist ein detaillierter Lerndatensatz, keine Kurserstellungsanforderung oder eine Garantie dafür, dass ALM entsprechende Quizfragen/Berichtsspalten erstellt.

### Benutzerdefinierte Metadaten hinzufügen, ohne eine Bewertungsanweisung zu erfinden

1. Verwenden Sie das erweiterte Abschlussdesign für ein reales Ereignis wieder. nur relevante Eigenschaften auswählen.
2. Stellen Sie Inhaltsmetadaten in `object.definition.extensions`, Umstände in `context.extensions` und Ergebnismetriken in `result.extensions` bereit.
3. Verwendet genehmigte IRI-Schlüssel und dokumentierte, stabile JSON-Wertformen. Bevorzugen Sie Standard-Ergebnis-/Kontextfelder, wenn sie bereits die Bedeutung ausdrücken.
4. Bestätigen Sie die exakt gespeicherten Schlüssel und Werte mit Statement GET. Verwendet eine nachgelagerte Reporting-Logik für eure benutzerdefinierten Metriken, anstatt anzunehmen, dass ALM jede Taste als Filter, Punktzahl, Kenntnisse oder Transkriptspalte legt.

### Anwendungsprofile verwalten

1. Wählen Sie die entsprechende Agent- oder Aktivitätsprofilfamilie aus. Verwenden Sie keines der beiden Endpunkte als nicht dokumentierten ALM-Benutzer-/Kurseinstellungen.
2. Generieren einer unabhängigen Profil-UUID für ein Dokument Speichern Sie die Zuordnung in Ihrer Anwendung.
3. Erstellen mit PUT und `If-None-Match: *`; GET und Beibehalten des aktuellen ETag.
4. Verwenden Sie für ein Update PUT mit dem exakten aktuellen `If-Match` und den beabsichtigten JSON-Schlüsseln. Schließen Sie verschachtelte Objekte/Arrays ab, bevor Sie deren Schlüssel der obersten Ebene ersetzen.
5. GET zur Bestätigung des neuen Inhalts und des ETag. Verwenden Sie POST nur, wenn die Anwendung absichtlich eine unbeaufsichtigte Zusammenführung akzeptiert.
6. Löschen Sie nur die gewünschte UUID und überprüfen Sie dann die entsprechende Profilliste.

### Ungültiger Lerndatensatz stornieren, ohne eine Fortschrittszurücksetzung anzunehmen

Ein ungültiger Datensatz macht einen vorherigen Lerndatensatz ungültig. Es handelt sich nicht um ein Zurücksetzen des ALM-Moduls. Verwenden Sie diese Option nur in einem genehmigten Korrekturarbeitsablauf. Eine Anweisung kann sich nicht selbst aufheben oder eine Anweisung aufheben, die selbst eine aufhebende Anweisung ist. Die Eigentümerprüfung für Teilnehmer gilt weiterhin.

**Methode und Pfad:** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Berechtigung:** `learner:xapi` für eine autorisierte Korrektur des Anruferdatensatzes oder `admin:xapi` für eine autorisierte Kontokorrektur. **Voraussetzungen:** ruft das Original über eine autorisierte Anweisungs-GET ab, bestätigt seine tatsächliche UUID und den Besitz und stimmt dem separaten ALM-Fortschrittskorrekturprozess zu, falls erforderlich. Beide UUIDs ersetzen: `id` auf oberster Ebene ist neu. `object.id` ist die UUID des ursprünglichen Datensatzes.

**JSON, das zum Einfügen bereit ist:**

```json
{
  "id": "07d5420b-22cb-4d55-9d42-a8b6d5ff3f42",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/voided",
    "display": {
      "en-US": "voided"
    }
  },
  "object": {
    "objectType": "StatementRef",
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
}
```

Die Aktion ist ADL `voided`. Das Objekt ist ein `StatementRef`: &#39;`id`&#39; ist die vorhandene Ziel-UUID, nicht der Modul-IRI. Die neue UUID der obersten Ebene identifiziert den Korrekturdatensatz.

**Bestätigen:** Die neue UUID wird beibehalten und der ungültige Datensatz wird gelesen. Verwenden Sie für eine autorisierte Administratorprüfung des Originals Folgendes:

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?voidedStatementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

Verwenden Sie diesen ungültigen Lesevorgang im Administratorstil nicht als uneingeschränkten Teilnehmeraufruf. Gehen Sie nicht davon aus, dass durch die Leerung ALM-Werte, Lernzeit, Abschluss, Abzeichen oder andere verarbeitete Effekte umgekehrt werden. Koordinieren Sie alle erforderlichen Fortschrittskorrekturen mit dem Administrator, indem Sie den separat unterstützten Arbeitsablauf verwenden.

### Checkliste starten

- Überprüfen Sie die genaue Kontoregion, die LRS-URL, die xAPI-Version und die effektiven Teilnehmer-/Admin-Berechtigungen.
- Testen Sie jede Rolle einzeln. die Sichtbarkeit der Teilnehmer nicht aus der Antwort eines Administrators ableiten.
- Überprüfen Sie den gespeicherten Modul-IRI, das Teilnehmer-Postfach, die Registrierung und die beabsichtigte Kursinstanz.
- Senden Sie bei Kursen, die eine mehrfache Registrierung zulassen, die numerische Erweiterung &quot;`courseInstanceId`&quot; und bestätigen Sie das Ergebnis bei der Registrierung der gewünschten Instanz.
- Ereignis-UUIDs für Wiederholungsversuche und Abgleich beibehalten Unterscheiden Sie die UUIDs des Profils für unabhängige Dokumente.
- Verwenden Sie echte Bewertungssemantik: Abschluss versus Erfolg, Raw-Grenzen versus Schwellenwert für das Bestehen, gelieferte skalierte Punktzahl versus abgeleitete Annahmen.
- Validieren Sie JSON, die Abfragecodierung, Sprachzuordnungen, Zeichenfolgen für die Dauer und Schlüssel-Wert-Shapes für Erweiterungen.
- Bestätigen Sie das Ergebnis sowohl im exakten Anweisungsdatensatz als auch im entsprechenden ALM-Modul/Kurs-Workflow.
- Überprüfen Sie die Verarbeitung leerer Körper, 204, leerer Listen, Konflikte, veralteter ETags und aller zurückgegebenen Fortsetzungen.
- Begrenzte Stapelverarbeitung und Anforderungsvolumen die anwendbare Leistungsumfang-/Ratenausrichtung bestätigen.
- Minimiert vertrauliche Daten in Datensätzen, Profilen, Anhängen, Protokollen und Support-Anfragen.

### Speichern und Fortsetzen eines Anwendungsstatusdokuments

1. Verwenden Sie den genehmigten Agenten, die absolute Aktivitäts-IRI, die optionale Registrierung und die eindeutige Zuordnungs-UUID des Status.
2. Erstellen des ersten JSON-Status mit PUT; GET des gleichen Kontexts/der UUID und Überprüfen des Hauttexts.
3. Bevor Sie eine externe Erfahrung fortsetzen, sollten Sie das gespeicherte Dokument GET haben und die Anwendung die Funktion resumePosition und die gespeicherten Antworten interpretieren lassen.
4. Verwenden Sie POST für Änderungen, einschließlich vollständig verschachtelter Objekte/Arrays, wenn diese beibehalten werden müssen. GET, um die gespeicherten Werte zu bestätigen.
5. Bewahren Sie die Daten gemäß der Anwendungsrichtlinie auf. Verwenden Sie ein DELETE mit einem Dokument oder einer Sammlung nur nach ausdrücklicher Genehmigung für diesen Bereich.

Die Statusspeicherung ist unabhängig vom Lernabschluss. Bewahren Sie den Anweisungs-Workflow für Stufen/Abschluss und den Status-Workflow für die gespeicherten Daten Ihrer Anwendung auf. Weitere Informationen finden Sie in den [vollständigen Statusanweisungen](#state).

## Häufig gestellte Fragen

**Schließt das Posten eines abgeschlossenen Verbs einen ALM-Kurs ab?**
Anzahl Verwenden Sie die beabsichtigte zugeordnete Modul-IRI, den registrierten Teilnehmer, die Registrierungs-/Kursinstanz und das entsprechende Ergebnis. Die Anforderungen an das Modulergebnis und den Kursabschluss sind unterschiedlich. Eine gespeicherte Informationsanweisung stellt keinen Kursabschluss her.

**Warum ist eine Abschlussanweisung erfolgreich, aber das Modul wurde für einen Teilnehmer mit zwei Registrierungen nicht aktualisiert?**
ALM konnte keine Kursinstanz auswählen. Wenn ein Teilnehmer eine primäre Registrierung und eine zusätzliche Registrierung für den Kurs hat, wählt ALM keine aus: speichert die Anweisung und lässt das Modulergebnis unverändert. Senden Sie die numerische Erweiterung &quot;`courseInstanceId`&quot; in &quot;`object.definition.extensions`&quot;. Siehe [Teilnehmer mit mehr als einer Registrierung für einen Kurs](#learners-with-more-than-one-enrollment-in-a-course).

**Kann ich `attributes` oder ein `extensions`-Objekt der obersten Ebene hinzufügen?**
Verwenden Sie keinen v2 `attributes`-Umschlag, und erfinden Sie keinen Speicherort für benutzerdefinierte Erweiterungen der obersten Ebene. Verwenden Sie die systemeigenen Anweisungseigenschaften und `object.definition.extensions`, `result.extensions` oder `context.extensions`.

**Macht `min: 30` 30 zum Kennzeichen?**
Anzahl Es ist die Untergrenze der Rohpunktzahl. Geben Sie das tatsächliche Ergebnis des Bestehens/Fehlens über `result.success` an und halten Sie die Punktzahl mit der Richtlinie für die externe Plattform konsistent.

**Wird 0,77 automatisch aus Raw 70 berechnet?**
Anzahl Dies ist die bereitgestellte normalisierte Punktzahl. Bei einem normalen Prozentsatz entspricht er 77 %. Nur dann beibehalten, wenn es mit der Richtlinie für die Anbieterbewertung übereinstimmt; Verwenden Sie 0,70, wenn das beabsichtigte Ergebnis einfach 70 % beträgt.

**Kann ich die Definition von Dauer, Kontext oder Aktivität auslassen?**
Ja, wenn diese optionalen Eigenschaften nicht relevant sind. Behalten Sie die Gültigkeit des Hauptdarstellers/Verbs/Objekts und das Ergebnis für den Modul-Workflow bei. Ersetzen Sie keine Nullebenen oder gefälschten Werte für unbekannte Eigenschaften. Das Hinzufügen der Dauer kann sich auf die akkumulierte Modullernzeit auswirken.

**Ändern benutzerdefinierte Fortschritts- oder Qualifikationsfelder den ALM-Fortschritt oder vergeben sie eine Qualifikation?**
Nicht nur, weil ein Schlüssel Fortschritt oder Qualifikation heißt. Ihre benutzerdefinierten Erweiterungen sind beschreibende Daten, es sei denn, es gilt eine explizit unterstützte, konfigurierte ALM-Anweisung. Erraten Sie keine reservierte IRI-Erweiterung oder verwenden Sie sie, um Registrierung oder Berechtigungen zu umgehen.

**Entspricht eine Aktivitäts-IRI der Start-URL oder der ALM-Kurs-ID?**
Nicht unbedingt. Kopieren Sie den gespeicherten Modul-IRI, vergleichen Sie ihn mit dem richtigen v2-Ressourcenspeicherort und bewahren Sie ihn exakt auf. Eine Start-URL, eine Kurs-ID und eine zusammengesetzte Ressourcen-ID haben unterschiedliche Zwecke.

**Wo erhalte ich die IDs für Agent, Verb, Anweisung, Profil und Registrierung?**
Verwenden Sie [die Identifizierung &#x200B;](#where-each-identifier-comes-from). Die Agentenidentität stammt aus dem registrierten Postfach, die Verbidentität aus dem vereinbarten Vokabular, die Aussagen-IDs aus der Erstellung/dem Abruf und die UUIDs für Profile/Registrierung aus dem entsprechenden Anwendungs-/Datensatz-Workflow. Nicht jede Identifizierung hat einen ALM-Ausgabenendpunkt.

**Kann ich den Administratorzugriff verwenden, um jede Teilnehmerressource zu lesen oder zu ändern?**
Nehmen Sie das nicht an! Jeder Vorgang hat seine eigene Grenze, und OAuth-Zuwendungen sind von den Kontorollen getrennt. Agentenprofile, Aktivitätsprofile und -anweisungen haben unterschiedliche Identitätsregeln. Verwenden Sie die Tabelle mit den Rollen pro Vorgang und testen Sie den genauen Arbeitsablauf.

**Warum funktioniert die Funktion, während die GET der Anweisung fehlschlägt?**
Informationen zur Berichtversionsfunktion. Es überprüft nicht die xAPI-Erlaubnis, die von geschützten Anforderungen benötigt wird. Überprüfen Sie die Anwendungsberechtigung und das genehmigte Rollentoken, bevor Sie Schreibvorgänge testen.

**Funktionieren das PUT und die POST von Profilen wie generische Ersatz- und Zusammenführungs-APIs?**
Verwenden Sie das dokumentierte ALM-Verhalten: Die exakte `application/json` führt für beide eine flache Zusammenführung auf oberster Ebene durch. PUT unterstützt die erforderliche Bedingung für das geschützte Erstellen/Aktualisieren. POST erzwingt die angegebene ETag-Bedingung nicht. Andere MIME-Typen verwenden das RAW-Ersetzungsverhalten.

**Warum fehlt meine Profil-UUID, aber GET hat 200 zurückgegeben?**
Ein einzelnes fehlendes Profil kann einen erfolgreichen leeren Körper zurückgeben. Verwenden Sie die Antwortform für Listen/Dokumente und analysieren Sie keine leeren Inhalte blind. Das DELETE einer fehlenden gültigen UID kann ein 204-No-op sein.

**Kann ich Include zu xAPI hinzufügen oder mehr als Synchronisationscursor beibehalten?**
Es wird hier keine v2-Funktion zum Einschließen von Ressourcen bereitgestellt. `more` ist eine auf einem Offset basierende Fortsetzung, kein dauerhafter Synchronisierungs-Prüfpunkt. Verwenden Sie den separaten v2 Discovery-Arbeitsablauf für zugehörige ALM-Ressourcen.

**Wird durch das Stornieren ein Modulabschluss rückgängig gemacht oder ein Zertifikat heruntergeladen?**
Anzahl Die Annullierung betrifft die Lernergebnisse. Ein Anhang oder ein StatementRef ist kein automatisch ausgestelltes ALM-Abzeichen, keine Baking geführt Assertion oder kein Zertifikatdownload. Verwenden Sie für diese Ergebnisse den entsprechenden genehmigten ALM-Arbeitsablauf.

**Wo kann der Administrator den Bericht herunterladen?**
Öffnen Sie **Berichte > Excel-Berichte > xAPI-Aktivitätsbericht**. Integrationsadministratoren können auch den unterstützten Workflow für FTP/Box-xAPI-Berichte für die nachgelagerte Planung verwenden.

**Ist der Status erforderlich, um ein ALM xAPI-Modul abzuschließen?**
Anzahl Der Status speichert Anwendungsdaten wie Lesezeichen und Antworten. Der Abschlussarbeitsablauf verwendet das zugeordnete Modulauszugsergebnis und die Kursanforderungen.

**Wie aktualisiere ich ein Statusdokument, wenn PUT 409 zurückgibt?**
Verwenden Sie die POST für das bekannte Statusdokument, nachdem Sie seine UUID und Identitätszuordnung überprüft haben. PUT erstellt ein neues Dokument und wird nicht aktualisiert, wenn ein ETag-Header angegeben wird. Wählen Sie keine neue UUID, nur um einen Konflikt zu vermeiden, wenn Sie beabsichtigen, den vorhandenen gespeicherten Status zu aktualisieren.

**Kann ich Lesezeichen als Status-ID verwenden oder eine UUID für jeden Versuch wiederverwenden?**
ALM-Statusanforderungen erfordern eine UUID. Generieren Sie eine eindeutige UUID für jedes unabhängige Dokument und behalten Sie die Zuordnung von Aktivität, Agent und Registrierung bei. Die Registrierung ist ein Listenfilter. Es ist keine Garantie dafür, dass eine einzelne UUID gelesen diese Zuordnung verifiziert.

**Bedeutet ein Status-DELETE ohne stateId, dass nichts passiert?**
Anzahl Wird stateId ausgelassen oder geleert, wird das Löschen der Auflistung für den Agent/die Aktivität ausgewählt und optional durch die Registrierung eingeschränkt. Bestätigen Sie zuerst die übereinstimmende Liste und die Genehmigung zum expliziten Löschen. Durch das Auslassen der Registrierung wird diese Sammlung auf alle Registrierungen ausgeweitet.

## Weitere Informationsquellen

- [ALM xAPI-Setup und Berichte](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/xapi).
- [Status- und Aktivitätsprofilkonzepte](https://xapi.com/blog/deep-dive-state-activity/), mit ALM-spezifischen Status-UUID-/Aktualisierungsregeln, die in diesem Leitfaden erläutert werden.
- [ALM-Entwicklerhandbuch](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual) für die Anwendungsregistrierung und die separate v2-API-Familie.
- [xAPI.com](https://xapi.com/) und [Übersicht über Entwickler](https://xapi.com/developer-overview/).
- [Anweisungen 101](https://xapi.com/statements-101/).
- [Aktivitätsdefinitionen](https://xapi.com/deep-dive-activity/).
- [Anweisungsobjekte](https://xapi.com/blog/deep-dive-object/).
- [Ergebnisfelder](https://xapi.com/blog/deep-dive-result/).
- [Kontextfelder](https://xapi.com/blog/deep-dive-context/).
- [Erweiterungsdesign](https://xapi.com/blog/deep-dive-extensions/).
- [Anlagenmetadaten](https://xapi.com/blog/deep-dive-attachments/).
- [ADL xAPI-Spezifikation](https://github.com/adlnet/xAPI-Spec) für die entsprechende Daten- und Kommunikationsspezifikation für xAPI 1.0.3.
- Regionale xAPI-API-Referenzen: [US](https://learningmanager.adobe.com/docs/primeapi/xapi/), [EU](https://learningmanagereu.adobe.com/docs/primeapi/xapi/), [APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/), [Frankreich](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/).
