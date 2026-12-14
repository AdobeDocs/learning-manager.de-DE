---
description: Versionshinweise zu Adobe Learning Manager
jcr-language: en_us
title: Versionshinweise zu Adobe Learning Manager
contentowner: mmanuel
exl-id: ae9251b6-5326-42c2-881e-2ab3393d9e17
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '40498'
ht-degree: 55%
---
# Versionshinweise zu Adobe Learning Manager

<!--
<table>
 <tbody>
  <tr>
   <td><img src="assets/cp-prime-appicon-88x84.png"></td>
   <td>
    <p><a href="https://business.adobe.com/de/products/learning-manager/adobe-learning-manager.html">Adobe Learning Manager</a> was launched in August 2015. As part of our continuous improvement efforts to enhance the product, we have been rolling out regular updates. Read on to know the features enhanced/issues fixed in update releases.<br></p></td>
  </tr>
 </tbody>
</table>

-->

+++ Update 14: Adobe Learning Manager Version vom 5. Dezember 2026

## Besonderheiten dieser Version

Die Version Dezember 2026 von Adobe Learning Manager bietet Charts und Dashboards im Report Builder, Integration mit Adobe Experience Manager Assets und erweiterte Funktionen für die Dateiübermittlung, einschließlich Teamübermittlungen und Evaluierungsplan. Die Version bietet außerdem Unterstützung von Email Builder für E-Mails auf Kurs- und Instanzebene, die Integration des sicheren Prüfungsbrowsers für Tests, einen Model Context Protocol (MCP)-Server für den Teilnehmerassistenten und kontrollierten Zugriff auf Lerninhalte, ohne dass sich Benutzer anmelden müssen.

Der Live Hub unterstützt jetzt Sessions mit bis zu 5.000 Teilnehmern, mehrsprachige Untertitel und eine lokalisierte Benutzeroberfläche. Der Live Hub ist jetzt in der Regel für Ultimate -Kunden verfügbar, während die Kanäle in der Regel für alle Kunden verfügbar sind.

## Funktionen in dieser Version

**Report Builder-Diagramme und Dashboards:** Administratoren können jetzt Berichtsdaten im Report Builder anzeigen. Erstellen Sie große Zahlen-, Linien-, Balken- und Kreisdiagramme sowie Pivot-Tabellen aus Berichtsspalten mit Aggregation und Filterung in jedem Diagramm. Ein Berichts-Dashboard enthält Diagramme, die aus einem einzigen Bericht erstellt wurden. Ein benutzerdefiniertes Dashboard kombiniert Diagramme aus mehreren Berichten und unterstützt bis zu 20 Widgets. Diagramme, die zu einem Bericht gehören, werden freigegeben, wenn Sie den Bericht freigeben. Dashboards können nicht exportiert werden.

[Weitere Informationen](/help/migrated/administrators/feature-summary/report-builder-visualization.md)

**Insights Agent-Berichte im Report Builder:** Administratoren können eine Antwort des Insights Agent öffnen, überprüfen, bearbeiten und als Report Builder-Bericht speichern und dann Report Builder-Funktionen wie z. B. Abonnements verwenden. Wenn ein Teil einer Frage nicht mit Report Buildern ausgedrückt werden kann, wird dieser Teil im Bericht als Lücke aufgelistet.

[Weitere Informationen](/help/migrated/administrators/feature-summary/insights-agent.md#create-report-insights-agent)

**Adobe Experience Manager Assets-Integration:** Autoren können genehmigte Lerninhalte und Bildelemente aus Experience Manager Assets durchsuchen und auswählen, ohne Adobe Learning Manager zu verlassen. Wenn sich ein Asset im Digital Asset Manager ändert, kann die Aktualisierung in die Kurse fließen, die es verwenden. Autoren sehen in Experience Manager Assets nur die Assets, auf die sie bereits Zugriff haben.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/aem-assets-integration.md)

**Verbesserungen bei der Dateiübermittlung:** Dateiübermittlungsmodule unterstützen jetzt Folgendes:

* **Teamübermittlungen:** Kursleiter erstellen Teams mit bis zu 100 Mitgliedern. Jedes Team übermittelt eine Datei, und die Bewertung des Kursleiters gilt für jedes Mitglied. Die Kursleiter verwalten die Teams auf der neuen Seite **Teamverwaltung**.

  [Weitere Informationen](/help/migrated/learners/feature-summary/submit-assignment-as-team.md)

* **Evaluierungsplanbewertungen:** Autoren definieren einen Evaluierungsplan mit objektiven Fragen, die Optionen und subjektive Fragen bewertet haben, die eine Überprüfung erstellt haben. Ein Evaluierungsplan umfasst bis zu 100 Fragen.

* **Genehmigung des Kursleiters oder automatische Vervollständigung:** Autoren wählen, ob eine Übermittlung eine Genehmigung des Kursleiters erfordert oder automatisch abgeschlossen wird. Diese Einstellung ist unabhängig vom Evaluierungsplan.

[Weitere Informationen](/help/migrated/administrators/feature-summary/team-submissions-and-rubrics.md)

**Model Context Protocol-Server für den Teilnehmerassistenten:** Teilnehmer können über einen Model Context Protocol (MCP)-Server auf den Learning Manager über Tools zugreifen, die sie bereits verwenden, z. B. ChatGPT, Claude und benutzerdefinierte Agenten. Administratoren konfigurieren den Server in der Integrationsadministrator-App. Es bietet Such- und Listenregistrierungen, Lernobjektabrufen, Benutzerprofil abrufen, Fragen zu Lerninhalten beantworten und Funktionen für personalisierte Lernpfade.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/configure-alm-mcp-server.md)

**LTI-Unterstützung für NRPS:** Adobe Learning Manager liest jetzt benutzerdefinierte Teilnehmerattribute über den optionalen Endpunkt der Names and Role Provisioning Services der Interoperabilität von Lernwerkzeugen. Sie werden auch von der Startanforderung gelesen. Attribute wie Land oder Stadt werden in gruppierbaren Profilfeldern gespeichert. Startparameter benötigen ein erforderliches Präfix, damit Adobe Learning Manager sie erkennt. Einige Lernsysteme, z. B. Moodle, unterstützen diesen Endpunkt nicht. Weitere Informationen finden Sie in der Integrationsdokumentation.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

**Email Builder für Kurse und Instanzen:** Das vollständige Email Builder-Erlebnis ist jetzt für E-Mails auf Kurs- und Instanzebene verfügbar. Administratoren definieren Kontolayouts und Vorlagen, und Autoren passen Kurs- und Instanz-E-Mails an, während sie das Layout und die Formatierung übernehmen. Eine Vorlage wird mit dem nächstgelegenen verfügbaren Layout verknüpft, und Sie können die Verknüpfung einer Vorlage aufheben, um sie unabhängig voneinander zu bearbeiten. Die Einstellungen für **Banner** und **Signatur** wurden von der Registerkarte **Einstellungen**, die entfernt wurde, in **Globales Layout** verschoben. Wenn Email Builder bereits für Ihr Konto aktiviert ist, erhalten Sie diese Änderungen automatisch.

[Weitere Informationen](/help/migrated/authors/feature-summary/customize-course-instance-emails.md)

**Integration des sicheren Prüfungsbrowsers für Tests:** Administratoren können die Integration auf Kontoebene aktivieren und eine Konfigurationsdatei für den sicheren Prüfungsbrowser (.seb) hochladen, um Bewertungseinschränkungen zu definieren. Autoren wählen aus, für welche Tests ein sicherer Prüfungsbrowser erforderlich ist. Teilnehmer, die ein solches Quiz versuchen, werden aufgefordert, den abgesicherten Prüfungsbrowser zu starten oder herunterzuladen.

[Weitere Informationen](/help/migrated/administrators/feature-summary/safe-exam-browser.md)

**Verbesserungen der nicht angemeldeten Benutzeroberfläche:** Adobe Learning Manager führt Public Catalog ein, eine zentrale Konfigurationsseite, mit der Administratoren den öffentlichen Zugriff auf Lerninhalte verwalten und steuern können, wie Lernangebote von nicht angemeldeten Besuchern, Such-Engine und KI-Assistenten erkannt werden.

Die Verbindung für den Zugriff auf Schulungsdaten (TDA), die früher für Integrationsadministratoren verfügbar war, wurde verworfen und ihre Funktionalität ist jetzt in den Einstellungen für den öffentlichen Katalog verfügbar.  Administratoren können in den Einstellungen für den öffentlichen Katalog zugelassenen Domänen und Datenabrufe sowie Endpunkte von Suchdiensten über die Datenbereitstellung verwalten.

**Funktionsweise öffentlicher Kataloge**

* Administratoren können den öffentlichen Katalog in den erweiterten Einstellungen aktivieren, die Kataloge auswählen, die in der öffentlichen Akademie angezeigt werden sollen, und steuern, wie Such-Engine und KI-Assistenten öffentliche Lernseiten erkennen. Adobe Learning Manager unterstützt außerdem die Auffindbarkeit durch automatisch generierte Sitemaps, robots.txt-Dateien und strukturierte Daten. Weitere Informationen finden Sie unter [Nicht angemeldetes Erlebnis](../administrators/feature-summary/non-logged-in-experience.md).
* Autoren können Lerninhalte erstellen und verwalten, die über öffentliche Kataloge zur Verfügung gestellt werden können. Weitere Informationen finden Sie unter [Erstellen eines nicht angemeldeten Kurses](/help/migrated/authors/feature-summary/non-logged-in-course.md).
* Teilnehmer können öffentlich verfügbare Lerninhalte ohne Anmeldung erkunden und über Suchmaschinen-Engine und KI-Assistenten relevante Lernmöglichkeiten erkunden. Weitere Informationen finden Sie unter [Kurse durchsuchen, ohne sich anzumelden](../learners/feature-summary/non-logged-in-course-learners.md).

**Virtueller Coach:** Virtueller Coach ist eine KI-gestützte Rollenspiel- und Coaching-Lösung, die es Teilnehmern ermöglicht, realistische Unterhaltungen am Arbeitsplatz zu üben. Es unterstützt neun Sprachen und kann als eigenständige Arbeitshilfe verwendet oder in einen Kurs eingebettet werden.

[Weitere Informationen](../authors/feature-summary/virtual-coach/what-virtual-coach-is.md)

**Live Hub:** Live Hub ist jetzt allgemein für Ultimate-Kunden verfügbar und bleibt für Prime-Kunden in der Beta-Version.

[Weitere Informationen](../administrators/feature-summary/billing-management.md)

**Unterstützung für bis zu 5000 Teilnehmer im Live-Hub**: Autoren können jetzt eine Kapazität von bis zu 5.000 Teilnehmern auswählen, wenn sie ein virtuelles Klassenzimmermodul hinzufügen. Bei großen Sitzungen sind der Zugriff auf die Kamera, die Bildschirmfreigabe und die Whiteboard-Funktionen auf Kursleiter beschränkt. Für diese Sitzungen sind keine Arbeitsräume verfügbar.

[Weitere Informationen](../getting-started-with-live-hub/create-a-live-hub-session.md#create-a-course-for-large-session-create-large-session)

**Mehrsprachige Untertitel im Live-Hub**: Kursleiter können jetzt die Untertitelsprache aus **Raumeinstellungen** auswählen. Alle Teilnehmer zeigen Untertitel in der vom Kursleiter ausgewählten Sprache an.

[Weitere Informationen](../getting-started-with-live-hub/closed-captions-in-live-hub.md)

**Gruppenregistrierungsreservierung und Wartelistenverwaltung:** Autoren können bestimmten Benutzergruppen Lizenzen in Klassenzimmer- und virtuellen Klassenzimmerkursen zuweisen, separate Daten für die offene Registrierung für diese Gruppen und für alle anderen Teilnehmer festlegen und die automatische Wartelistenheraufstufung mit einem Stichtag aktivieren.

[Weitere Informationen](../authors/feature-summary/courses.md#configure-enrollment-window-and-seat-allocation-for-a-classroom-course)

**Unterstützung für mehrere Zoom-Verbindungen:** Integrationsadministratoren können mehrere Zoom-Verbindungen in einem einzigen Konto konfigurieren und sie bestimmten Rollen oder Benutzergruppen zuweisen. Autoren wählen aus den Verbindungen, die ihnen zur Verfügung stehen, wenn sie eine Sitzung erstellen oder bearbeiten.

[Weitere Informationen](../integration-admin/feature-summary/zoom-connector.md)

**Kanäle:** Kanäle sind im Allgemeinen für alle Kunden verfügbar.

[Weitere Informationen](../administrators/feature-summary/create-channels.md)

## Verbesserungen in dieser Version

**Personalisierte Bearbeitung des Lernpfads und Branding-Streifen:** Teilnehmer können vorgeschlagene Themen oder Kurse in einem einzigen Schritt entfernen. Administratoren können den Streifen &quot;Personalisierte Lernpfade&quot; auf der Teilnehmer-Startseite auf der Seite **Branding** neu positionieren.

[Weitere Informationen](/help/migrated/administrators/feature-summary/customize-learner-homepage.md#add-reorder-homepage-strips)

**Zitate zu Lernpfaden im Teilnehmerassistenten:** Antworten führen jetzt den Lernpfad an, der einen Quellkurs zusammen mit dem Kurs enthält. Antworten auf eine Arbeitshilfe enthalten einen Download-Link.

[Weitere Informationen](/help/migrated/learners/feature-summary/learner-ai-assistant.md#learning-path-citations)

**AI Assistant-Konfigurationen:** Der Administrator Assistant bietet zwei Agenten, Insights Agent und Knowledge Agent. Der Teilnehmer-Assistent bietet drei Agenten: Knowledge Agent, Answer Agent und Learning Path Agent. Sie können jeden Agenten einzeln konfigurieren.

[Weitere Informationen](/help/migrated/learners/feature-summary/learner-ai-assistant.md#configure-la-agents)

**Einladungen zur Sitzung im virtuellen Klassenzimmer erneut senden:** Administratoren mit Kursbearbeitungsberechtigung können eine Einladung zur Sitzung erneut von der Instanzseite senden. Die Option ist für aktuelle und zukünftige Sitzungen verfügbar.

[Weitere Informationen](/help/migrated/instructors/feature-summary/resend-session-invite.md)

**Automatische Teilnahme von Adobe Connect-Aufnahmeansichten:** Der Learning Manager markiert die Anwesenheit, wenn ein Teilnehmer die Aufzeichnung einer verpassten virtuellen Klassenzimmersitzung abspielt. Eine geplante Integration vergleicht die tatsächliche Anzeigezeit mit den für das Konto festgelegten Abschlusskriterien.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/track-attendance-through-adobe-connect.md)

**Spaltenkopfänderungen in heruntergeladenen Report Builder-Berichten:** Die Standardspaltenüberschriften in heruntergeladenen Report Builder-Berichten enthalten jetzt den Datasetnamen. Beispiel: **Name** aus dem Lernobjektdataset wird als **Lernobjekt - Name** angezeigt. Bei aggregierten Spalten enthält die Überschrift auch die Funktion, z. B. **Anzahl Lernobjekte - ID**. Überschriften, die einen benutzerdefinierten Namen im Feld **Alias** verwenden, bleiben unverändert.

**Kurse mit mehreren Registrierungen im Kompatibilitäts-Widget:** Das Kompatibilitäts-Widget listet jede Instanz eines Kurses mit mehreren Registrierungen auf, den ein Teilnehmer abschließen muss. Wenn eine Instanz einen Abgabetermin hat, werden Instanzen ohne Abgabetermin ausgeblendet.

[Weitere Informationen](/help/migrated/learners/feature-summary/multi-enrolled-learner-compliance-widget.md)

**Relevanzranking in der Administrator-Katalogsuche:** Die Katalogsuche in der Administratoransicht stuft die Ergebnisse nach Relevanz ein. Es werden zuerst exakte Übereinstimmungen angezeigt, gefolgt von Teilübereinstimmungen.

[Weitere Informationen](/help/migrated/administrators/feature-summary/catalogs.md#search-catalogs)

**Kurs einstellen, ohne einen Lernpfad unzugänglich zu machen:** Ein eingestellter Kurs oder ein verschachtelter Lernpfad wird aus dem übergeordneten Lernobjekt entfernt, das für neue Registrierungen geöffnet bleibt.

[Weitere Informationen](/help/migrated/administrators/feature-summary/settings/basic-settings.md#retiral-impact-ho-lo)

**Synchronisierung des Sitzungsabbruchs aus Adobe Workfront:** Sitzungen, die in Adobe Workfront abgebrochen wurden, werden über die Migration auf den Lernmanager übertragen. Die Migration fügt eine optionale **Statusspalte** hinzu, die **Aktiv** oder **Abgebrochen** akzeptiert.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/alm-workfront-cancellation.md)

**Zeichenbeschränkung für Vornamen:** Das Feld für den Vornamen akzeptiert jetzt bis zu 255 Zeichen, von 63 Zeichen. Dieser Grenzwert gilt für Benutzer, die über den CSV-Import, die Selbstregistrierung und als externe Benutzer in der Benutzeroberfläche hinzugefügt wurden. Bestehende Benutzer sind davon nicht betroffen. Lange Namen werden in Tabellenzellen, Dropdown-Listenelementen und Suchergebnissen verkürzt. Bewegen Sie den Mauszeiger über einen verkürzten Namen, um ihn vollständig anzuzeigen.

[Weitere Informationen](/help/migrated/deployment-guide/user-setup.md#character-limit-username)

**Lokalisierte Live-Hub-Schnittstelle und Aufzeichnungsplayer**: Der Live-Hub zeigt die Benutzeroberfläche jetzt in der für Adobe Learning Manager ausgewählten Sprache an und unterstützt dieselben 18 Sprachen. Der Aufnahme-Player wird basierend auf der Kurssprache lokalisiert.

**Kachelinformationen für Kurse und Lernpfade:** Wenn Autoren einen Kurs oder einen Lernpfad hinzufügen, werden im Fenster vorhandene Kurse und Lernpfade mit Kachelinformationen, Veröffentlichungsstatus und Kursformat wie &quot;Selbststudium&quot;, &quot;Virtuell&quot;, &quot;Klassenzimmer&quot; oder &quot;Gemischt&quot; aufgeführt.

[Weitere Informationen](/help/migrated/authors/feature-summary/create-learning-path.md) Siehe Schritt 24.

**URL für nicht angemeldete Seiten für Selbstregistrierungsprofile:** Jedes Selbstregistrierungsprofil kann über eine eigene freigegebene, nicht angemeldete Menü-URL verfügen, die in Experience Builder integriert ist. Benutzer, die **Registrieren** über diese URL auswählen, werden dem Profil hinzugefügt, zu dem sie gehört.

[Weitere Informationen](/help/migrated/administrators/feature-summary/experience-builder/non-logged-in-menu-url-self-registration.md)

**Benutzerdefinierte Teilnehmerattribute in der Interoperabilität der Lernwerkzeuge:** Der Lern-Manager liest benutzerdefinierte Teilnehmerattribute über den optionalen Endpunkt der Namen- und Rollenbereitstellungsdienste und von der Startanforderung. Einige Lernsysteme, z. B. Moodle, unterstützen diesen Endpunkt nicht.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

**Benachrichtigungen für Diskussions-Dashboard-Kursleiter:** Headless-Kunden können Kursleitern und Kohortenmanagern über die API einen Überblick über die Diskussions-Dashboard-Aktivität senden.

[Weitere Informationen](/help/migrated/discussion-board-instructor-notifications.md)

**Webhooks für Kursleiterbearbeitungen an Lernobjektinstanzen:** Das Webhook zur Änderung der Lernobjektinstanz wird jetzt auch ausgelöst, wenn ein Kursleiter eine Sitzung im virtuellen Klassenzimmer bearbeitet.

[Weitere Informationen](/help/migrated/integration-admin/feature-summary/webhook-instructor-edits.md)

**Letztes Zugriffsdatum für Lernpfadregistrierungen:** Sie können über die API benutzerdefinierte Metadaten, wie z. B. das Datum des letzten Zugriffs, an eine Lernpfadregistrierungen anhängen.

[Weitere Informationen](/help/migrated/api-changes-dec-2026.md#last-access-date-lp-enrollment)

## API-Änderungen

* **Reihenfolge von Lesezeichen-APIs und Behandlung eingestellter Inhalte:** Lesezeichen werden jetzt zuerst zurückgegeben, und Lesezeichen für eingestellte Lernobjekte werden nicht mehr zurückgegeben. Es werden keine Endpunkte, Parameter oder Antwortattribute hinzugefügt.

  [Weitere Informationen](/help/migrated/api-changes-dec-2026.md#bookmark-api-ordering-retired-content)

* **APIs für Diskussions-Dashboard-Kursleiterbenachrichtigungen:** Neue APIs abonnieren Kursleiter und Kohorten-Manager für Diskussions-Dashboards und steuern, welche Aktivität in ihren Auswahl-E-Mails angezeigt wird.

  [Weitere Informationen](/help/migrated/api-changes-dec-2026.md#api-discussion-board-instructors)

* **API-Unterstützung für Instanzen mit mehreren Registrierungen in der Teilnehmer-App:** Fügen Sie den optionalen `includeMultiInstanceEnrollments=true`-Parameter zu `GET /enrollments` hinzu, um Instanzen mit mehreren Registrierungen einzuschließen. Der Standardwert ist `false`.

  [Weitere Informationen](/help/migrated/api-changes-dec-2026.md#api-multienrolled-instances-lc-widget)

* **Letztes Zugriffsdatum für die Lernpfadregistrierung:** Legen Sie benutzerdefinierte Metadaten für eine Lernpfadregistrierung mit einem Administratortoken fest. Lesen Sie es mit einem Administrator- oder Teilnehmer-Token.

  [Weitere Informationen](/help/migrated/api-changes-dec-2026.md#api-last-access-date-lp-enrollment)

* **Job-API-Auftragstyp für Report Builder-Exporte:** Der neue `generateCustomReport`-Auftragstyp exportiert einen gespeicherten Bericht des Report Builders nach Bericht-ID. Vorhandene Auftragstypen, einschließlich `generateQuizReport`, bleiben unverändert.

  [Weitere Informationen](/help/migrated/api-changes-dec-2026.md#api-job-report-builder-exports)

* **APIs für die Zoom-Verbindung:** Neue APIs rufen und verwalten Zoom-Verbindungen ab, speichern Zoom-Anmeldedaten und legen Benutzergruppen und benutzerdefinierte Rollen fest, die eine Verbindung verwenden können. Die APIs verwenden die sitzungsbasierte Authentifizierung und erfordern die Anmeldung als Integrationsadministrator.

  [Weitere Informationen](../api-changes-dec-2026.md#apis-to-create-and-manage-the-zoom-connector)

## Änderungen in dieser Version durchbrechen

### Arbeitsablauf für den Export von Salesforce-Verbindungen für Teilnehmertranskripte

Der Primärschlüssel für die Teilnehmertranskripttabelle in der Salesforce-Verbindung wird aktualisiert, um mehrere Registrierungsszenarien zu unterstützen. Dies ist eine umwälzende Änderung, die erfordert, dass vorhandene LT-Daten im Salesforce-Kundenobjekt mit der Version vom Dezember 2026 geleert werden. Wenn die Daten nicht geleert werden, kann dies zu doppelten Datensätzen führen.

### Einführung von Email Builder für alle Kunden

Die E-Mail-Builder-Funktion, die mit der Version vom August 2026 eingeführt wurde, wird jetzt für alle Kunden bereitgestellt. Kunden wird empfohlen, die Funktion in ihren Sandbox- oder Produktionskonten zu erkunden.

>[!NOTE]
>
> Sobald ein Konto zum neuen E-Mail-Generator-Editor migriert wurde, kann es nicht mehr zum vorherigen E-Mail-Editor zurückgesetzt werden. Wenn Email Builder in Ihrem Produktions- oder Sandbox-Konto noch nicht aktiviert ist, wenden Sie sich an Ihren Customer Success Manager (CSM) oder den Adobe-Support, um Unterstützung zu erhalten.

### Nicht angemeldete Katalogauswahländerungen verursachen Unterbrechungen

Ab der Version vom 5. Dezember 2026 exportiert Adobe Learning Manager deaktivierte Kataloge nicht mehr über die TDA-Verbindung. Früher konnten Kunden deaktivierte Kataloge verwenden, um nicht angemeldete Erlebnisse zu erstellen.

Diese Änderung betrifft Kunden, die deaktivierte Kataloge für nicht angemeldete Erlebnisse verwenden. Inhalte aus diesen Katalogen sind nicht mehr über die TDA-Verbindung verfügbar.

**Problemumgehung**: Aktivieren Sie alle deaktivierten Kataloge, die vor der Version vom 5. Dezember 2026 für nicht angemeldete Erlebnisse verwendet werden, um einen kontinuierlichen Zugriff auf ihre Inhalte zu gewährleisten.

## In dieser Version behobene Fehler

**Videogrößenanpassung des Aktivitätsmoduls:** Die Größe von in einem Aktivitätsmodul eingebetteten Vimeo- oder YouTube-Videos wurde nicht geändert, als der Teilnehmer die Browserfenstergröße im Internet änderte. Das Video zeigt schwarze Streifen um es herum an, oder die Videosteuerelemente waren hinter der Player-Symbolleiste ausgeblendet, bis das Modul erneut geöffnet wurde. Teilnehmer können jetzt Videos des Aktivitätsmoduls mit dem vollständigen Bild und den Steuerelementen anzeigen, die in jeder Fenstergröße sichtbar sind.

**SCORM 2004-Modulabschlussstatus:** Teilnehmer, die ein SCORM 2004-Modul bestanden haben (z. B. Inhalte, die in Articulate Storyline erstellt wurden), wurden manchmal als bestanden aufgezeichnet, aber nicht als abgeschlossen. Daher blieben der Kurs und alle zugehörigen Lernpfade in Bearbeitung. Dies trat auf, wenn der Inhalt seinen Status &quot;Bestanden&quot; und &quot;Abgeschlossen&quot; fast zum gleichen Zeitpunkt meldete. Kurse und Lernpfade werden jetzt in den Status Abgeschlossen verschoben, sobald die Teilnehmer alle erforderlichen Module abgeschlossen haben.

**AEM-Widgets:** Das Widget &quot;Kurse und Pfade&quot; zeigte keine Kurse an, bei denen ein Teilnehmer über einen Lernpfad registriert wurde, selbst wenn die Kontoeinstellung zum Anzeigen aller registrierten Kurse aktiviert war. Teilnehmer, die sich über einen Lernpfad registriert haben, haben nur wenige oder keinen der erwarteten Kurse gesehen. Teilnehmer sehen jetzt alle Kurse, für die sie registriert sind, einschließlich der Kurse, die über einen Lernpfad zugewiesen wurden.

**Autor:** Auf der Übersichtsseite von Kursen, Lernpfaden, Zertifizierungen und Arbeitshilfen wurde der Standardkatalog unter seinem ursprünglich gespeicherten Namen anstelle des lokalisierten Namens angezeigt. Dies betraf Konten, die in einer anderen Sprache als Englisch erstellt wurden. Im Feld &quot;Kataloge auswählen&quot; wurde beispielsweise &quot;Standardkatalog&quot; anstelle von &quot;Standardkatalog&quot; angezeigt. Der Standardkatalogname wird in der Sprache des angemeldeten Benutzers angezeigt, entsprechend der Seite &quot;Kataloge&quot; im Administrator.

**Berichte:** Berichte, die nach einem Benutzergruppennamen gefiltert wurden, der nicht-englische Zeichen enthält, wie z. B. Japanisch, konnten nicht heruntergeladen werden und zeigten den Fehler &quot;Die Vorschau konnte nicht geladen werden. Versuchen Sie es erneut&quot; an. Die Berichterstellung verwendet jetzt die UTF-8-Zeichenkodierung. Berichte mit Filtern für Benutzergruppen, deren Namen nicht englischsprachige Zeichen enthalten, können jetzt erfolgreich heruntergeladen werden.

**Berichte:** Im Teilnehmertranskriptbericht war die Spalte &quot;Credits&quot; auf Kurs-, Lernpfad- und Zertifizierungsstufen leer, als der Bericht ohne Informationen auf Modulebene generiert wurde. Credits werden für alle Ebenen korrekt berechnet, unabhängig davon, ob Details auf Modulebene in den Bericht aufgenommen werden oder nicht.

**Allgemein:** Konsolenfehler traten auf, wenn Benutzer auf Adobe Learning Manager-spezifische Workflows und Funktionen wie soziale Boards zugegriffen haben. Diese Workflows werden jetzt ohne Konsolenfehler geladen.

**Lernpfade:** Auf der Teilnehmerseite eines Lernpfads war die Option &quot;Registrierung aufheben&quot; verfügbar, wenn ein untergeordneter Kurs oder Lernpfad ausgewählt wurde. Durch die Auswahl wurde die Registrierung des Teilnehmers aus dem gesamten Lernpfad anstatt aus dem einzelnen Kurs entfernt. Die Aufhebung der Registrierung ist jetzt deaktiviert, wenn ein untergeordneter Kurs oder Lernpfad ausgewählt ist, was dem Verhalten für Zertifizierungen entspricht.

**Kenntnisse:** Kenntnisse, die gelöscht wurden, werden weiterhin auf Schulungskarten der Teilnehmer, im Katalog und in Suchergebnissen unter einem geänderten Namen angezeigt, z. B. &quot;Allgemein gelöscht&quot;. Gelöschte Kenntnisse werden ausgeschlossen, wenn den Teilnehmern Kenntnisse angezeigt werden. Teilnehmer sehen jetzt nur aktive Kenntnisse.

**Lernpfade:** Teilnehmer konnten das Feedback-Formular für Stufe 1 nicht senden, nachdem sie einen Kurs absolviert hatten, der Teil eines Lernpfads ist. Die Auswahl von **Senden** hat anscheinend nichts bewirkt und es wurde kein Fehler angezeigt. Dies trat auf, wenn Feedback für den Kurs, aber nicht für den Lernpfad aktiviert wurde. Teilnehmer können Feedback basierend auf der Einstellung auf Kursebene senden, und jeder Fehler bei der Einreichung wird dem Teilnehmer jetzt gemeldet.

**E-Mail-Vorlagen:** Auf der Seite &quot;E-Mail-Vorlagen&quot; wurden unter &quot;Erinnerungen und Updates&quot; die Benachrichtigungskanäle für externes Lernen manchmal als unformatierte Lokalisierungsschlüssel angezeigt, z. B. &quot;notification.externalLearning::submissionApproved.name&quot;. Diese Kanäle sind nur in der App verfügbar und senden keine E-Mails.Nur in der App verfügbare Kanäle werden nicht mehr auf der Seite &quot;E-Mail-Vorlagen&quot; angezeigt.

**Anwesenheit und Punktzahl:** Beim Markieren der Anwesenheit in großen Mengen durch Einfügen von E-Mail-IDs wurden E-Mails mit Großbuchstaben mit dem Fehler &quot;Bei Zeilennummer Null ist keine gültige Benutzer-E-Mail für die Anwesenheit markieren&quot; abgelehnt, und keine Teilnehmer wurden als anwesend markiert. E-Mail-IDs werden unabhängig von Groß- und Kleinschreibung, zusätzlichen Leerzeichen oder Duplikaten zugeordnet. Fehlermeldungen zeigen jetzt die richtige Zeilennummer an. Die Teilnahme an Massenmarkierungen mit eingefügten E-Mail-IDs verhält sich jetzt genauso wie die Option zum Hochladen einer CSV-Datei.

**E-Mail-Generator:** Leere Zeilen, die zwischen Absätzen in einem Textblock hinzugefügt wurden, wurden entfernt, wenn die Vorlage gespeichert, in der Vorschau angezeigt oder gesendet wurde. Vorsätzliche Leerzeilen werden beibehalten. In E-Mails wird der Abstand von Absätzen jetzt genau so angezeigt, wie er in der E-Mail-Erstellung erstellt wurde.

**Teilnehmer:** Die fette Formatierung im Abschnitt &quot;Detaillierte Übersicht&quot; eines Kurses war in der Autoren- und Administratorvorschau sichtbar, verschwand jedoch nach der Veröffentlichung in der Teilnehmeransicht. Fett formatierter Text wird den Teilnehmern so angezeigt, wie er verfasst wurde, und kursive und unterstrichene Formatierung bleiben unberührt.

**Kurse:** Wenn ein Autor ein vorhandenes Modul bearbeitet hat, um einen zusätzlichen Bereitstellungstyp zu unterstützen, z. B. das Ändern eines Moduls von einem virtuellen Klassenzimmer in ein virtuelles Klassenzimmer und ein virtuelles Klassenzimmer, wurde in der Teilnehmeransicht weiterhin der frühere Bereitstellungstyp angezeigt. In der Admin- und Autor-Ansicht wurde die Überblendung korrekt angezeigt. Der den Teilnehmern angezeigte Bereitstellungstyp wird aktualisiert, wenn das Modul bearbeitet wird. Teilnehmer sehen jetzt denselben Bereitstellungstyp wie Administratoren und Autoren.

**Suche:** Wenn ein Katalogfilter angewendet wurde, enthielten die Suchergebnisse keine Kurse, bei denen sich der Teilnehmer indirekt registriert hat, z. B. über einen Lernpfad, eine Gruppe oder eine Managerzuweisung. Die Suche ergab keine Ergebnisse, obwohl die Kurse dem Teilnehmer zur Verfügung standen. Die kataloggefilterte Suche enthält jetzt sowohl direkte als auch indirekte Registrierungen.

**Benutzerdefinierte Zertifikate:** Wenn ein Kurs, ein Lernpfad oder eine Zertifizierung gelöscht wurde, wurde die Zuordnung zu einer benutzerdefinierten Zertifikatdesignvorlage nicht entfernt. Daher schlug das Löschen der Vorlage mit dem Fehler &quot;Dieses Zertifikat kann nicht gelöscht werden, da es an ein Lernobjekt oder eine Instanz angehängt ist&quot; fehl, obwohl das Lernobjekt nicht mehr vorhanden war. Verknüpfungen werden entfernt, wenn das Lernobjekt gelöscht wird. Administratoren können jetzt nicht verwendete benutzerdefinierte Zertifikatvorlagen fehlerfrei löschen.

**Benutzerdefinierte Rollen:** Benutzer mit einer konfigurierten benutzerdefinierten Rolle haben beim Öffnen des Dialogfelds &quot;Untertitel überprüfen&quot; für eine automatisch generierte Untertiteldatei (VTT) den Fehler &quot;Untertiteldatei konnte nicht geladen werden&quot; erhalten. Das Herunterladen der Datei funktionierte wie erwartet, und Benutzer ohne benutzerdefinierte Rolle waren nicht betroffen. Benutzer mit einer benutzerdefinierten Rolle können automatisch generierte Untertitel öffnen und überprüfen.

**QR-Codes:** Nachdem die URL des benutzerdefinierten Teilnehmers für ein Konto aktualisiert wurde, werden für vorhandene Kurse generierte QR-Codes weiterhin auf die zuvor konfigurierte URL umgeleitet. QR-Codes für Registrierung, Abschluss und die exportierte Teilnehmerliste verwenden die aktuelle benutzerdefinierte Teilnehmer-URL.

**Mobile App:** Module wurden zwischen Versuchen gesperrt, obwohl die Abschlusskriterien nicht erfüllt wurden. Dies trat auf, wenn ein Teilnehmer ein Quiz im immersiven Modus schloss, bevor er es abschloss. Module werden nicht mehr gesperrt, wenn die Abschlusskriterien nicht erfüllt sind. Teilnehmer können das Quiz jetzt erneut durchführen.

**Barrierefreiheit des Live-Hubs:** Verbesserungen der Barrierefreiheit beheben Probleme im Zusammenhang mit Bildschirmlesehilfen, Tastaturnavigation, Untertiteln, Farbkontrast sowie Zoom und Reflow und verbessern die Benutzerfreundlichkeit der Teilnehmer.

## Bekannte Probleme in der Version

**Kursübersichtsseite zeigt falsche Instanzdetails für Kurse mit mehreren Instanzen an**
Auf der Kursübersichtsseite werden möglicherweise die Deadline, die Sitzungen oder die Anzahl der Registrierungen für eine frühere Instanz anstelle der aktuellen aktiven Instanz angezeigt.

Dies kann für Kurse mit zwei oder mehr aktiven Instanzen auftreten, wenn der Benutzer nicht für den Kurs registriert ist, z. B. wenn ein Autor den Kurs als Teilnehmer in der Vorschau anzeigt oder wenn ein Teilnehmer einen Kurs durchsucht, bevor er sich registriert. Infolgedessen kann es vorkommen, dass Teilnehmern ein bereits abgelaufener Abgabetermin oder eine bereits durchgeführte oder abgebrochene Sitzung angezeigt wird. Teilnehmer, die registriert sind, sehen die Details ihrer eigenen Instanz und sind nicht betroffen. Für eine zukünftige Version ist eine Korrektur geplant.

**Änderungen an einer E-Mail-Vorlage auf Kursebene können auch die Vorlage auf Kontoebene ändern**
Bearbeiten des Kurses - Die E-Mail-Vorlage für die Selbsteinschreibung auf Kursebene kann ebenfalls die Vorlage auf Kontoebene ändern.

Dies kann auftreten, wenn die E-Mail-Einstellungen des Kurses zum ersten Mal von einem Administrator gespeichert werden, dessen Benutzeroberflächensprache sich von der Sprache unterscheidet, in der die Vorlage auf Kontoebene angepasst wurde. Nachfolgende Änderungen an der Vorlage auf Kursebene werden dann auch auf die Vorlage auf Kontoebene angewendet. Für eine zukünftige Version ist eine Korrektur geplant.

**Die Anzahl der Direktregistrierungen umfasst Lernplanregistrierungen**
Im Abschnitt &quot;Teilnehmer&quot; eines Kurses sind Teilnehmer, die über einen Lernplan registriert sind, in der Anzahl der direkten Registrierungen enthalten. In der QuickInfo auf der Instanzkarte werden die Registrierungen für Lernpläne jedoch als indirekt aufgeführt.

Die Anzahl und die QuickInfo-Beschreibung sind inkonsistent. Die QuickInfo wird aktualisiert, damit sie der Anzahl in einer zukünftigen Version entspricht.

**In SCORM-Inhalt eingebettete YouTube-Videos werden in Chrome nicht wiedergegeben**
Ein in SCORM-Inhalt eingebettetes YouTube-Video wird möglicherweise nicht in der Teilnehmererfahrung abgespielt, wenn der Inhalt in Google Chrome geöffnet wird.

In dieser Version ist keine Korrektur enthalten und das Problem wird für eine zukünftige Version bewertet.

Die **Autor-Seite in der Teilnehmer-App lädt keine weiteren Kurse auf hochauflösenden Bildschirmen**
Auf der Autorenseite in der Teilnehmer-App werden nur die ersten sechs Raster in der Kursansicht auf hochauflösenden Bildschirmen angezeigt, und die Teilnehmer können keine zusätzlichen Kurse laden.

Zusätzliche Kurse werden geladen, wenn der Teilnehmer zum Ende der Seite scrollt. Auf hochauflösenden Bildschirmen passt der erste Satz von Kursen vollständig auf den Bildschirm, sodass es nichts zu scrollen gibt und der nächste Satz nie angefordert wird. Für eine zukünftige Version ist eine Korrektur geplant.

**Der Quizbericht der Ebene 2, der aus der Benutzeroberfläche exportiert wird, enthält weniger Zeilen als der Bericht aus der Job-API.**
Wenn ein Quizbericht der Stufe 2 von der Benutzeroberfläche exportiert wird, enthält die exportierte Datei eine begrenzte Anzahl von Zeilen, z. B. 3.000 Benutzer. Der gleiche Bericht, der über die Job-API generiert wurde, enthält alle Zeilen.

Der UI-Export hat eine niedrigere Zeilenbeschränkung als die Job-API. Dies wird in einer zukünftigen Version behoben. Verwenden Sie die Job-API , um den vollständigen Bericht in der Zwischenzeit zu exportieren.

**Dashboard- und heruntergeladener Excel-Bericht unterscheiden sich für einen gelöschten Kurs**
Wenn ein Kurs eingestellt und gelöscht wird, wird der Teilnehmer in einem Dashboard-Bericht, in dem &quot;Daten für aktuelle Werte anzeigen&quot; ausgewählt ist, weiterhin als registriert und abgeschlossen aufgeführt. Der Excel-Bericht, der von demselben Dashboard heruntergeladen wurde, enthält keine Teilnehmerdetails.

Das Dashboard und der heruntergeladene Bericht sind für gelöschte Kurse nicht konsistent. Für eine zukünftige Version ist eine Korrektur geplant.

**Spaltennamen werden in der exportierten CSV-Datei für Klassenzimmerspeicherorte nicht lokalisiert**
Wenn das Gebietsschema der Benutzeroberfläche auf eine andere Sprache als Englisch festgelegt ist, zeigt die CSV-Datei, die von der Seite &quot;Speicherorte für Klassenzimmer&quot; exportiert wird, ihre Spaltennamen (die Kopfzeile) nicht in der ausgewählten Sprache, sondern auf Englisch an.

Dieses Verhalten tritt beim Exportieren von Speicherorten für Klassenzimmer aus dem Administratorprofil > Einstellungen > Speicherorte für Klassenzimmer auf. Während die Speicherortdaten in der Datei korrekt zurückgegeben werden, werden die Spaltenüberschriften nicht entsprechend dem vom Administrator ausgewählten Gebietsschema der Benutzeroberfläche Kamera bewogen. Infolgedessen sieht ein Administrator, der in einem nicht englischen Gebietsschema arbeitet, englische Spaltennamen in einer ansonsten lokalisierten Umgebung.

Nur die Kopfzeile ist betroffen. Die zugrunde liegenden Speicherortdaten in der exportierten Datei sind davon nicht betroffen. In dieser Version ist keine Korrektur enthalten und das Problem wird für eine zukünftige Version bewertet.

**Kursleiter kann nicht am virtuellen Klassenzimmer zwischen Modulen teilnehmen**
Kursleiter können nicht am virtuellen Klassenzimmer teilnehmen, wenn sie versuchen, einen Raum außerhalb der geplanten Zeit des zugewiesenen Kursmoduls zu betreten.

Adobe Learning Manager verwendet einen einzelnen virtuellen Klassenzimmerraum für alle Module innerhalb eines Kurses. Wenn ein Kursleiter den Raum startet, wird die Sitzung mit dem Modul verknüpft, das mit der Teilnehmer-URL dieses Kursleiters verknüpft ist. Jede nachfolgende Join-Anforderung muss mit dem aktiven Modul übereinstimmen, das dem Raum zugeordnet ist. Wenn ein anderer Kursleiter versucht, mit dem Join-Link eines anderen Moduls teilzunehmen, während ein anderes Modul aktiv ist, wird der Zugriff auf den Raum verweigert. Im freigegebenen Raum kann jeweils nur ein Modul aktiv sein.

Dieses Verhalten wird in der aktuellen Version erwartet. Verbesserungen, die Kursleitern die Teilnahme am Raum unabhängig vom aktiven Modul ermöglichen, sind für eine zukünftige Version geplant.

**Audio wird unterbrochen, wenn Mikrofon und Lautsprecher auf macOS unterschiedlich sind**
Wenn sich Mikrofon und Lautsprecher auf unterschiedlichen Geräten befinden, kann es passieren, dass während einer virtuellen Klassenzimmersitzung in macOS zeitweise Audiosignale unterbrochen werden oder der Ton verstümmelt. Dieses Verhalten kann auftreten, wenn verschiedene Geräte für die Audioeingabe und -ausgabe verwendet werden, z. B. AirPods für das Mikrofon und der integrierte Lautsprecher für die Wiedergabe. Da jedes Gerät eine eigene Audioverzögerung einführt, ist die Echokompensation weniger effektiv, und die Unterdrückung von Hintergrund-Rauschen kann gelegentlich Teile der Sprache fälschlicherweise als Rauschen identifizieren. Dies kann zu kurzen Audiounterbrechungen führen. Das Problem tritt deutlicher auf, wenn die Stimme des Sprechers bei geringer Lautstärke aufgenommen wird, z. B. wenn das Mikrofon weiter entfernt positioniert ist.

Dies ist eine bekannte Plattformbeschränkung und nicht spezifisch für Adobe Learning Manager. Ähnliches Verhalten wurde in anderen Konferenzanwendungen beobachtet. In dieser Version ist keine Korrektur enthalten und das Problem wird für eine zukünftige Version bewertet.

Verwenden Sie dasselbe Gerät für das Mikrofon und die Lautsprecher, um dieses Verhalten zu vermeiden.

**Freigegebenes Video friert in Chrome ein, nachdem der Fokus verloren wurde**
Wenn ein Kursleiter ein Chrome-Fenster freigibt, in dem ein Video wiedergegeben wird, und dann den Fokus davon entfernt, können die Teilnehmer sehen, dass der freigegebene Inhalt einfriert, oder einen schwarzen Bildschirm anzeigen. Das Video wird weiterhin lokal für den Kursleiter abgespielt, aber Remote-Teilnehmer sehen möglicherweise nicht, dass der Inhalt aktualisiert wird, während das freigegebene Fenster nicht den Fokus hat. Das Verhalten ist je nach Betriebssystem unterschiedlich:

* Unter Windows sehen die Teilnehmer einen schwarzen Bildschirm.
* In macOS wird den Teilnehmern der zuletzt angezeigte Rahmen angezeigt.

Die Videowiedergabe für Teilnehmer wird in der Regel fortgesetzt, wenn der Fokus wieder auf das freigegebene Browserfenster verlagert wird.

Dies ist eine Browser- und Betriebssystembeschränkung und ist nicht spezifisch für Adobe Learning Manager. Für diese Version ist keine produktspezifische Korrektur verfügbar.

Behalten Sie den Fokus des freigegebenen Browserfensters bei der Präsentation von Videoinhalten. Vermeiden Sie es, während der Wiedergabe zum Fenster &quot;Virtuelles Klassenzimmer&quot; zurückzukehren.

**Teilnehmer können vor dem zulässigen 15-Minuten-Fenster mit einer direkten URL an einer Live Hub-Sitzung teilnehmen**
In Adobe Learning Manager können Teilnehmer einer Live Hub -Sitzung über das Portal nur innerhalb von 15 Minuten nach der geplanten Startzeit beitreten. Teilnehmer mit einer direkten Sitzungs-URL, z. B. eine, die von einem Kursleiter freigegeben wurde, können jedoch früher an der Sitzung teilnehmen, sofern sie bei Adobe Learning Manager angemeldet sind. Dies ist eine bekannte Einschränkung und kann in einer zukünftigen Version behoben werden.

**Kursleiter kann einem bereits verwendeten Modul nicht beitreten**
Wenn Kursleiter versuchen, zwei Kursmodule zu starten, die dasselbe virtuelle Klassenzimmer gleichzeitig verwenden, kann nur der erste Kursleiter den Raum erfolgreich betreten.

Adobe Learning Manager verwendet ein einzelnes freigegebenes virtuelles Klassenzimmer für eine Kursinstanz. Wenn der erste Kursleiter den Raum betritt, wird der Raum dem Modul dieses Kursleiters zugeordnet. Zusätzliche Join-Anforderungen werden mit dem aktiven Modul verglichen. Wenn ein anderer Kursleiter versucht, mit einem anderen Modullink teilzunehmen, wird der Zugriff verweigert. Daher können parallele Sitzungen mit Kursleiter nicht innerhalb derselben Kursinstanz mit separaten Modulen durchgeführt werden, die einen Raum gemeinsam nutzen.

Dieses Verhalten wird in der aktuellen Version erwartet und stimmt mit der vorhandenen Raumarchitektur überein. Die Funktionalität wird derzeit auf zukünftige Verbesserungen basierend auf Kundenfeedback überprüft.

**Der Vollbildmodus funktioniert nicht in Firefox unter iPad**
Wenn Teilnehmer über den Firefox-Browser auf einem iPad auf eine Live-Hub-Sitzung zugreifen, wechselt die Auswahl der Schaltfläche &quot;Vollbild&quot; nicht in den Vollbildmodus. Die Sitzung bleibt in der Standard-Browseransicht, anstatt sie zu erweitern, um den Bildschirm zu füllen.

Dies ist eine bekannte Browserbeschränkung, die spezifisch für Firefox unter iPad ist. Vollbildfunktionen sind in dieser Kombination aus Browser und Gerät nicht verfügbar. Dies ist eine bekannte Einschränkung und kann in einer zukünftigen Version behoben werden.

**Qualitätseinschränkungen für Untertitel im Live-Hub**

Untertitel im Live-Hub können über unterstützte Sprachen hinweg unterschiedliche Genauigkeitsstufen aufweisen. Die Qualität der Untertitel hängt von der Sprache ab und kann sich auf die Genauigkeit des generierten Texts während Live-Sitzungen auswirken.

Adobe Learning Manager unterstützt Live-Untertitel in mehreren Sprachen mit unterschiedlichen Word-Fehlerraten (WER). Die Genauigkeit der Untertitel variiert in den folgenden Sprachen:

| Fehlerrate | Untertitelqualität | Sprachen |
|---|---|---|
| Bis zu 5 % | Gute Genauigkeit | Englisch, Spanisch, Japanisch, Deutsch, Italienisch, Koreanisch, Portugiesisch |
| Über 5 % und unter 10 % | Geringe Ungenauigkeiten | Französisch, Niederländisch, Russisch, Türkisch, Chinesisch, Schwedisch, Finnisch |
| 10 % und mehr | Reduzierte Genauigkeit | Norwegisch, Dänisch |

Dies ist eine bekannte Einschränkung in der aktuellen Version. Verbesserungen der Genauigkeit und Qualität von Untertiteln in allen unterstützten Sprachen sind für eine zukünftige Version geplant.

+++

+++Update 13: Adobe Learning Manager Version vom 27. Oktober 2026

## Verbesserungen in dieser Version

Go1-Integration: Die Go1-Integration in Adobe Learning Manager wurde verbessert, um die Verfolgung des Kursabschlusses zuverlässiger zu gestalten. Die Go1-Abschlüsse von Teilnehmern werden jetzt korrekt aufgezeichnet, auch wenn sie den Kurs-Player direkt nach Abschluss verlassen. Diese Korrektur trägt dazu bei, dass Teilnehmertranskripte und Administratorberichte vollständig und aktuell bleiben. Es ist keine Konfiguration erforderlich und bestehende Go1-Kurse funktionieren weiterhin wie bisher. [Weitere Informationen](/help/migrated/integration-admin/feature-summary/go1-webhooks.md).

## Behobene Fehler

**Mobilgerät:** Starten Sie auf iPhones mit iOS Safari einen Kurs im Hochformat aus dem Katalog, oder suchen Sie nach CTA, in dem die Eingabeaufforderung &quot;Bitte drehen Sie Ihr Gerät&quot; angezeigt wird. Die Eingabeaufforderung blieb auch nach dem Drehen in die Landschaft, sodass der Kurs nicht starten konnte. Dieses Problem wurde behoben, und der Player erholt sich jetzt beim Drehen und startet den Kurs wie erwartet.

**Teilnehmer:** Teilnehmer konnten in Dateiübermittlungsmodulen keine Excel-, PowerPoint-, Video-, ZIP- und anderen Dateitypen übermitteln und haben einen generischen Fehler erhalten. Dieses Problem wurde behoben, und Teilnehmer können diese Dateitypen jetzt wie erwartet hochladen und übermitteln.

**E-Mail-Vorlage:** In Kalendereinladungs-E-Mails wurde ein leerer Textkörper und eine leere ICS-Ereignisbeschreibung angezeigt, wenn die Verknüpfung von Sitzungsvorlagen mit dem globalen Layout aufgehoben wurde. Dieses Problem wurde behoben, und nicht verknüpfte Vorlagen zeigen nun die konfigurierten Sitzungsdetails und den Layoutinhalt in der E-Mail- und Kalenderereignisbeschreibung wie erwartet an.

+++

+++Update 12: Adobe Learning Manager Version vom 30. September 2026

## Funktionen in dieser Version

**Virtueller Coach:** Der virtuelle Coach ist eine KI-gestützte Coaching-Lösung in Adobe Learning Manager, die die Teilnehmer dabei unterstützt, Fertigkeiten durch realistische Rollenspielszenarien, personalisiertes Feedback und On-Demand-Übungen zu entwickeln, bevor sie diese Fertigkeiten in realen Situationen anwenden. [Weitere Informationen](/help/migrated/authors/feature-summary/virtual-coach/what-virtual-coach-is.md).

**Sitzfreigabe:** Die Sitzfreigabe ermöglicht es einem Konto, einen Teil seiner lizenzierten Lizenzen für ein anderes Konto freizugeben, sodass Teilnehmer im Empfängerkonto über die freigegebenen Lizenzen auf Adobe Learning Manager zugreifen können. Die Freigabe von Lizenzen ist nur für Ultimate -Konten verfügbar. Prime-Konten können weder Lizenzen teilen noch erhalten, und Konten mit Kreditkartenabrechnung sind standardmäßig im Prime-Abo enthalten. Testkonten sind eine Ausnahme und können gemeinsam genutzte Lizenzen von einem Ultimate -Konto erhalten. Während einer aktiven Beziehung zur gemeinsamen Nutzung von Lizenzen erhält das Testkonto Zugriff auf die Funktionen auf Ultimate-Ebene. [Weitere Informationen](/help/migrated/administrators/feature-summary/tiering-seat-sharing.md).

**Verbesserungen des Learning Path Agent:** Der Learning Path Agent bietet jetzt mehr Flexibilität beim Erstellen und Verfeinern personalisierter Lernpfade, bevor diese gespeichert werden.

* **Weitere Lernpfade erstellen:** Teilnehmer können jetzt bis zu 20 Lernpfade erstellen, die gegenüber dem vorherigen Grenzwert von 10 erhöht wurden.
* **Verfeinern Sie einen Pfad vor dem Speichern:** Teilnehmer können den Agenten in natürlicher Sprache bitten, Kurse hinzuzufügen, zu entfernen oder zu ersetzen, bevor ein Lernpfad gespeichert wird. Der Agent aktualisiert nur den angeforderten Kurs, während der Rest des Pfads unverändert bleibt, sodass die Teilnehmer den Pfad weiter verfeinern können, bis er ihren Bedürfnissen entspricht.
* **Verbesserte Handhabung vollständiger Lernpfade:** Ein Lernpfad kann bis zu fünf Kurse enthalten. Wenn ein Teilnehmer bittet, einen weiteren Kurs zu einem vollständigen Pfad hinzuzufügen, fordert der Agent ihn auf, einen vorhandenen Kurs auszuwählen, der ersetzt werden soll.
* **Intelligentere Anleitung für Kursänderungen:** Wenn die Anforderung eines Teilnehmers unklar ist, bittet der Agent um Klärung, bevor der Pfad geändert wird. Wenn kein geeigneter Ersatzkurs verfügbar ist, erläutert der Support-Mitarbeiter die Einschränkung und empfiehlt die am ehesten passende Alternative.

[Weitere Informationen](/help/migrated/learners/feature-summary/learning-path-agent.md).

**Administrator-Audit-Bericht:** Der Administrator-Audit-Bericht enthält einen historischen Datensatz mit Konfigurationsänderungen, anhand dessen Sie Folgendes ermitteln können:

* Wer hat die Änderung vorgenommen?
* Wann wurde die Änderung vorgenommen?
* Wie war die Einstellung vor der Änderung?
* Die Einstellung nach der Änderung

Der Bericht behandelt Änderungen an:

* Grundlagen
* Erweitert
* Integrationen

Dieser Bericht kann auch von der Job-API generiert werden. Siehe [Administrator Audit Trail Report](/help/migrated/administrators/feature-summary/reports.md#adminaudittrailreport) und [Job API für Administrator Audit Trail Report](/help/migrated/api-changes-sep-2026.md#apiaudittrailreport)

## Verbesserungen in dieser Version

### Agent für Einblicke

Der Insights Agent wurde um zwei Verbesserungen erweitert. Sie sind:

* **Produktterminologie-Unterstützung:** Wenn Ihr Administrator Standardbegriffe mithilfe der Produktterminologie unter &quot;Einstellungen&quot; > &quot;Allgemein&quot; angepasst hat, erkennt und verwendet der Insights Agent diese Begriffe anstelle der Standardterminologie. Wenn Ihr Unternehmen beispielsweise Kurs in Kapitel umbenannt hat, können Sie fragen: &quot;Wie viele Kapitel wurden im letzten Monat abgeschlossen?&quot; Insights Agent interpretiert den benutzerdefinierten Begriff und verwendet &quot;chapter&quot; in den Antwort- und Spaltenüberschriften.

* **Kursregistrierung, standardmäßig ohne Warteliste:** Bei direkten und indirekten Registrierungsanfragen ohne Filter umfasst die direkt registrierte Anzahl Teilnehmer mit dem Status &quot;Wartet&quot;, obwohl sie auf der Warteliste stehen und nicht aktiv teilnehmen. Standardmäßig zeigt das Bedienfeld &quot;Ansatz&quot; nicht an, dass Teilnehmer auf der Warteliste in die Anzahl aufgenommen werden. Teilnehmer auf der Warteliste werden nur ausgeschlossen, wenn der Administrator den Ausschluss explizit anfordert. In diesem Fall wird die angewendete Regel offen gelegt.

[Weitere Informationen](/help/migrated/administrators/feature-summary/insights-agent.md).

### Benutzerdefiniertes Zertifikat - Designer

Wenn einem Zertifikatdesign ein Abzeichen hinzugefügt wurde, unterstützte das Zertifikatgenerierungssystem nur das textbasierte Abzeichenfeld. Infolgedessen fehlte das Abzeichenbild des Teilnehmers oder wurde auf der generierten PDF falsch angezeigt. Mit dieser Korrektur erkennt das System jetzt den Platzhalter für das Abzeichenbild und ersetzt ihn durch das Abzeichenbild des Teilnehmers, wobei die im Zertifikat-Designer konfigurierte Position und Größe beibehalten wird.

## API

* **API für den Katalogzugriff für Lernobjekte:** Mit der Katalogzugriff-API für Lernobjekte können Sie bestimmen, ob ein oder mehrere Lernobjekte einem Teilnehmer direkt über einen zugewiesenen Katalog zugänglich sind. Verwenden Sie die Antwort, um UI-Elemente zu steuern, die sich auf die Registrierung beziehen. Zeigen Sie z. B. die Option &quot;Registrieren&quot; nur an, wenn der direkte Katalogzugriff bestätigt wurde, während Sie Teilnehmern die Anzeige der Kursseite unabhängig vom Katalogzugriff erlauben.
Weitere Informationen

* **Job-API für Administratorprüfprotokollbericht:** Diese API wird zum Arbeiten mit Prüfprotokollberichtsaufträgen verwendet. Es wird ein Auftrag erstellt, der einen Konfigurationsänderungsprüfprotokollbericht für einen bestimmten Datumsbereich und eine Reihe von Einstellungstypen generiert.

[Weitere Informationen](/help/migrated/api-changes-sep-2026.md).

## Fehlerbehebungen

**Lernpfadinstanz:** Start- und Enddaten des Lernpfads (LP) wurden falsch angezeigt, wenn sich die Zeitzone der LP-Instanz von der System- oder Browserzeitzone des Administrators unterschied. Das Bearbeiten von Datumsangaben verursachte, dass das Startdatum den falschen Kalendertag anzeigte, und dasselbe Problem mit der Zeitzonenkonvertierung betraf Benachrichtigungswarnungen im Kalender.

**Mobile App:** Die Größe des Players wurde in Safari und Edge nicht korrekt geändert, wenn Teilnehmer zwischen Querformat- und Hochformat-Ausrichtung wechselten. Dies führte zu Anzeigeproblemen wie einer weißen Linie im Abschnitt &quot;Übersicht&quot; und verhinderte den Zugriff auf das Inhaltsverzeichnis und die Notizen.

**Gamification:** Teilnehmer haben keine Gamification-Punkte erhalten, wenn sie einen abgeschlossenen Kurs aus dem Abschnitt &quot;Lesezeichen&quot; erneut aufrufen.

+++

+++Update 11: Adobe Learning Manager Version vom 31. August 2026

## Verbesserungen in dieser Version

**Von mir-Widget gespeichert**

* **Administrator:** Administratoren können das Widget &quot;Von mir gespeichert&quot; auf einer Seite platzieren, sodass Teilnehmer Inhalte, die sie mit einem Lesezeichen versehen haben, leicht finden können. Dadurch können Teilnehmer zu Kursen zurückkehren, die sie zuvor gespeichert haben, ohne sie erneut suchen oder dorthin navigieren zu müssen. Erfahren Sie mehr über [Von mir gespeicherte Widgets](/help/migrated/administrators/feature-summary/experience-builder/add-a-widget.md#bookmark-widget).

* **Teilnehmer:** Das Widget **Gespeichert von mir** zeigt Kurse, Lernpfade, Zertifizierungen und Arbeitshilfen an, für die Sie ein Lesezeichen gesetzt haben. Verwenden Sie dieses Widget, um schnell an einem Ort auf Ihre gespeicherten Inhalte zuzugreifen, ohne den Katalog erneut zu durchsuchen. Erfahren Sie mehr über [Von mir gespeicherte Widgets](/help/migrated/learners/feature-summary/saved-by-me-widget.md).

**Kanaldesignfarbe:** Wenn Sie einen Kanal erstellen, stehen Ihnen weitere Kanaldesignfarben zur Auswahl. Die Designfarben werden kontextbezogen angewendet, um den Kontrast nach der Auswahl hervorzuheben. Wenn Sie eine Designfarbe für den Kanal auswählen, wird die ausgewählte Farbe auf die Kanaloberfläche angewendet und ist so konzipiert, dass der Kontrast zu Miniaturansichten und Text des Kanals erhalten bleibt. Beim Erstellen eines Kanals wird automatisch eine Standardfarbe zugewiesen, Sie können jedoch jederzeit eine andere Farbe aus den verfügbaren Optionen auswählen.

**Video-Miniaturansichten:** Der Teilnehmer kann ein Video jetzt schnell anhand seiner Kachel identifizieren, die wiederum eine Miniaturansicht anzeigt, um den Inhalt auf einen Blick zu identifizieren. Wenn das Quellvideo kein eigenes Miniaturbild bereitstellt, generiert Adobe Learning Manager automatisch ein Bild unter Verwendung der Kanaldesignfarbe, eines abstrakten Musters und des Videotitels.

**Kanäle:** Die Navigationsoption &quot;Kanäle&quot; ist für die Teilnehmer nur sichtbar, wenn mindestens ein Kanal erstellt wurde, mindestens ein Video aus seiner Quelle enthält und für die Teilnehmer sichtbar ist. Weitere Informationen zu [Kanälen](/help/migrated/administrators/feature-summary/create-channels.md).

## Behobene Fehler

**Adobe Experience Manager-Komponente:** Nach dem Upgrade auf das Adobe Learning Manager Reference Site-Paket v2.0.1 konnte das Benachrichtigungsfenster nicht geladen werden, als die Benutzer auf die Benachrichtigungsglocke geklickt haben. Das Ladeprogramm drehte sich endlos weiter, sodass keine Benachrichtigungen mehr angezeigt wurden. Das Problem führte auch zu wiederholten Aufrufen des /userNotifications-Endpunkts, was schließlich zu HTTP 429-Antworten führte. Der Arbeitsablauf zum Laden von Benachrichtigungen wurde behoben, um übermäßige API-Anforderungen zu verhindern und das Ladeproblem zu beheben. Benachrichtigungen werden jetzt korrekt geladen und das Bedienfeld wird ohne unnötige API-Drosselung wie erwartet geöffnet.

**Adobe Learning Manager-Mobilanwendung > Lernpfad:** Kurse, die innerhalb eines Lernpfads in der Adobe Learning Manager-Mobilanwendung abgeschlossen wurden, wurden fälschlicherweise mit einer gelben Markierung und einem roten Punkt angezeigt, obwohl ihr Status als abgeschlossen markiert wurde. Diese visuelle Inkonsistenz trat nur für Kurse innerhalb von Lernpfaden auf, während abgeschlossene Module korrekt angezeigt wurden. Die Statusindikatorlogik wurde für Lernpfadkurse in der mobilen App behoben. Für abgeschlossene Kurse wird jetzt die richtige grüne Abschlussanzeige angezeigt. Dies stellt eine konsistente Abschlusserfahrung in der mobilen App und im Desktop-Browser sicher.

+++


+++Update 10: Adobe Learning Manager Version vom 16. August 2026

## Besonderheiten dieser Version

Die Version August 2026 von Adobe Learning Manager bietet deutliche Fortschritte bei personalisiertem Lernen, KI, Reporting und Integrationen.

Das Kursbuch mit vollem Funktionsumfang fügt Kursen gewichtete Punktzahlen und die Berechnung von Bestehen/Nichtbestehen hinzu und bietet Organisationen eine präzise, konfigurierbare Messung der Teilnehmerleistung, die über die einfache Abschlussverfolgung hinausgeht.

Auf der AI-Front erhält der AI Assistant für Teilnehmer Kurszusammenfassungen, Lernobjektvergleiche, Adobe Experience League-Antworten und Content-Abfragen von Drittanbietern aus den Go1- und LinkedIn-Lernkatalogen; Ein neuer Learning Path-Agent führt die Teilnehmer durch eine Konversation, um automatisch einen benutzerdefinierten Lernpfad zu erstellen. und der Insights Agent liefert Anfragen in natürlicher Sprache an Administrator-Berichte. Alle KI-Funktionen werden von einem KI-Abspann-System der neuen Generation auf der Abrechnungsseite gesteuert, das Administratoren Nutzungsbeschränkungen und Verbrauchswarnungen pro Funktion bietet.

Das Content-Management wird durch einen komponentenbasierten E-Mail-Vorlagen-Generator auf WYSIWYG-Basis, eine hierarchische Struktur von Inhaltsordnern mit rollenbasiertem Zugriff, eine externe Lernfunktion zum Einreichen und Genehmigen von plattformunabhängigen Schulungen und eine neue Kanal-Funktion gestärkt, die Videoinhalte von Unternehmens-Web-Seiten und Confluence-Seiten aggregiert.

Erfahren Sie mehr über die [Neuerungen und Änderungen in der Version August 2026 von Adobe Learning Manager](/help/migrated/whats-new.md).

## Änderungen in der Version durchbrechen

### Externe Lernfunktion: Neue Spalten im Teilnehmertranskript

Durch diese werden dem LT-Bericht kundenspezifische benutzerdefinierte Felder für externes Lernen hinzugefügt. In Admin LT werden neue Spalten für benutzerdefinierte Felder am Ende angehängt. in Teilnehmer LT werden der Name des externen Lernprogramms und der Abschlusskommentar in der Nähe der Felder für das entsprechende Modul und für Reviewer eingefügt, wobei die verbleibenden benutzerdefinierten Felder am Ende hinzugefügt werden.

Erfahren Sie mehr über die [Berichterstellungsänderungen in der Version August 2026 von Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Stammtrainings-ID für Zertifizierungen im Teilnehmertranskript

Dadurch wird sowohl Admin LT als auch Teilnehmer LT eine neue Spalte &quot;Root Training ID&quot; hinzugefügt. Die Spalte wird am Ende des Berichts angezeigt und hilft dabei, den übergeordneten Zertifizierungskontext für den Teilnehmerdatensatz zu identifizieren.

Erfahren Sie mehr über die [Berichterstellungsänderungen in der Version August 2026 von Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Ausrichtung des Datums-/Uhrzeitformats mit dem Teilnehmertranskript im Webhook

Dadurch werden die Datums- und Zeitwerte von Webhook-Datenobjekten auf die Minutengenauigkeit standardisiert. Sekunden werden immer als 00 ausgegeben, wodurch die Webhook-Zeitstempel dem Format des LT-Berichts angeglichen werden.

Erfahren Sie mehr über die [Berichterstellungsänderungen in der Version August 2026 von Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Gewichtungsspalte im Teilnehmertranskript

Dem LT-Bericht für Module in Gradebook-fähigen Kursen wird eine Spalte &quot;Stärke&quot; hinzugefügt. Dadurch wird die Modulstärke direkt in der Berichtsausgabe gelegt.

Erfahren Sie mehr über die [Berichterstellungsänderungen in der Version August 2026 von Adobe Learning Manager](/help/migrated/reporting-changes-august-2026.md).

### Details zum freigegebenen Kursverfasser in der learningObjects-API

Mit den Details wird die LO-Antwort der learningObjects-API für freigegebene Kurse aktualisiert, sodass für empfangende Konten der akzeptierende Administrator nicht mehr als Autor angezeigt wird. Nur die ursprünglichen externen Autorendetails werden in Peer-Konten gelegt. Das Verhalten des übergeordneten Kontos bleibt unverändert.

### Absichtserkennung in AI Orchestrator Agent

Der AI Orchestrator-Agent verschiebt die Absichtserkennung für Anfragen mit nur einer Abfrage in den Orchestrierer und entfernt manuelle Umschalter der Benutzeroberfläche. Das Abfrage-Routing kann sich je nach erkannter Absicht zwischen Fragen-und-Antworten- und PLP-Flows ändern.

## In der Version behobene Fehler

**Teilnehmertranskript:** Die Datumsangaben im Teilnehmertranskriptbericht wurden in Sekunden als 00 aufgezeichnet, während die Sekunden im Webhook wie gewünscht angezeigt wurden - in zwei Ziffern. Dieses Problem wurde behoben. Das Teilnehmertranskript zeigt jetzt auch die zweistelligen Sekunden korrekt an.

**Instanz:** Wenn eine Microsoft Teams- oder Adobe Connect VC-Sitzung von der Instanzseite abgebrochen wurde, blieben einige zugeordnete Sitzungsdetails nach einer Seitenaktualisierung erhalten. Dieses Problem wurde behoben und abgebrochene Sitzungen entfernen jetzt korrekt alle zugehörigen Details, einschließlich der Einstellungen für den Teams-Organizer und die Lobby-Umgehung und des primären Connect-Kursleiters.

**API:** Ein Problem in einem automatisierten AWS-Workflow führte dazu, dass wiederholte Download-Anforderungen an die CMS-HTTP-API nicht ordnungsgemäß codierte URLs verwendeten. Dies führte zu zeitweiligen HTTP-500-Fehlern und einem hohen Volumen an ungültigem Datenverkehr. Der Workflow wurde aktualisiert, sodass Leerzeichen und andere Sonderzeichen in Download-Anforderungs-URLs korrekt mit der URL codiert werden. Infolgedessen werden Anfragen zum Herunterladen von Kontoinhalten erfolgreich verarbeitet, wodurch Fehler reduziert und die Zuverlässigkeit des automatischen Abrufs von Assets verbessert wird.

**Teilnehmer:** Ein Problem verursachte, dass die im Abschnitt &quot;Detaillierte Übersicht&quot; eines Kurses angewendete Kursivformatierung während der Erstellung korrekt angezeigt wurde, jedoch nicht auf der den Teilnehmern zugewandten Kursübersichtsseite nach der Veröffentlichung. Die Rendering-Logik wurde aktualisiert, um die kursive Textformatierung beizubehalten, wenn Kursinhalte veröffentlicht werden. Infolgedessen werden Kursivschrift, die im Abschnitt &quot;Detaillierte Übersicht&quot; angewendet wird, für die Teilnehmer auf der veröffentlichten Kursübersichtsseite korrekt und konsistent angezeigt.

**Benutzerdefinierte Zertifizierungen:** In der Zertifikatvorschau wurde ein leerer weißer Hintergrund angezeigt, als ein SVG-Image als Zertifikatshintergrund für ein Leistungszertifikat hochgeladen wurde. Der Rendervorgang für die Zertifikatvorschau wurde aktualisiert, um hochgeladene SVG-Hintergrundbilder korrekt zu unterstützen und anzuzeigen. Aus diesem Grund wird der konfigurierte SVG-Hintergrund jetzt wie erwartet in der Zertifikatvorschau gerendert, sodass das endgültige Zertifikat exakt dargestellt wird.

**Autor:** Bei der Generierung von VTT-Dateien für lange interaktive Videos kann es zu erheblichen Verzögerungen kommen, wobei die Verarbeitungszeit für einige Uploads zwei Stunden überschreiten könnte. Dieses Problem wurde untersucht und optimiert, um die Leistung und Zuverlässigkeit der VTT-Generierung für große Videodateien zu verbessern. Daher werden VTT-Dateien jetzt effizienter generiert und bieten einen schnelleren und konsistenteren Untertitel-Workflow für interaktive Video-Uploads.

**API:** Einige Teilnehmerabschlussdatensätze wurden von der Berichtsexport-API nicht zurückgegeben, obwohl die Abschlussdaten im Backend vorhanden waren, dem angegebenen Datumsbereich und den Benutzergruppenfiltern entsprachen und alle Berichtskriterien erfüllten. Der Berichtsexportprozess für Teilnehmerabschlüsse über mehrere Jobs und die Datenabruflogik wurde verbessert, um sicherzustellen, dass Datensätze für berechtigte Abschlüsse konsistent in API-Exporten enthalten sind. Die API-Antworten für den Export von Berichten geben jetzt vollständige Teilnehmerabschlussdaten für Benutzer zurück, deren Abschlusszeitstempel innerhalb des angeforderten Datumsbereichs und Filterbereichs liegen, wodurch präzisere und zuverlässigere Berichterstellungsergebnisse bereitgestellt werden.

**Webhook:** Wenn ein Teilnehmer sich für eine Sitzung registriert hat, die später abgebrochen wurde, löste die Registrierung in einer anderen Sitzung desselben Kurses kein neues Webhook-Ereignis für die Registrierung aus, es sei denn, der Teilnehmer wurde zuerst von der abgebrochenen Sitzung abgemeldet. Dadurch versäumten nachgelagerte Systeme gültige Registrierungsaktualisierungen für abgebrochene oder zuvor abgeschlossene Instanzen. Der Webhook-Flow wurde aktualisiert, sodass ein neues Registrierungsereignis ausgelöst wird, wenn sich ein Teilnehmer nach dem Abbruch oder Abschluss der vorherigen Sitzung für eine andere Sitzung desselben Kurses registriert, wodurch sichergestellt wird, dass die Registrierungsaktivität konsistent gemeldet wird.

**API:** Bei Admin-API-Anforderungen für Lernpfade, die umfangreiche zugehörige Daten (wie Instanzen, Registrierungen, Ressourcen und Stufen) enthielten, kam es zu erheblichen Leistungseinbußen, wobei die Reaktionszeiten von typischen fünf bis acht Sekunden auf bis zu 45 bis 60 Sekunden anstiegen, was sich auf die Integrations-Workflows und die nachgelagerten Systeme auswirkt. Leistungsoptimierungen wurden implementiert, um umfangreiche Lernobjektanforderungen einzubeziehen und die Effizienz beim Datenabruf zu verbessern. API-Aufrufe von Lernpfaden, die komplexe verschachtelte Beziehungen enthalten, geben jetzt Ergebnisse konsistenter und mit verbesserten Antwortzeiten zurück, wodurch eine zuverlässige Integrationsleistung gewährleistet wird.

**E-Mails und Benachrichtigungen:** Teilnehmer, die wiederkehrende Zertifizierungskurse abschließen, haben E-Mails zum Abschluss von Kursen erhalten, selbst wenn die E-Mail-Vorlage für den Abschluss für den ursprünglichen Kurs deaktiviert wurde. Dies ist darauf zurückzuführen, dass mit wiederkehrenden Zertifizierungen neue Kurse und Instanzen erstellt wurden, ohne die ursprünglichen Benachrichtigungseinstellungen der Kursebene zu kopieren, was dazu führte, dass für die duplizierten Kurse Standard-E-Mail-Konfigurationen verwendet wurden. Der Wiederholungsprozess wurde aktualisiert, um die Einstellungen für Kursbenachrichtigungen beim Duplizieren von Kursen beizubehalten. Daher werden Abschluss-E-Mails jetzt nur gesendet, wenn sie explizit in der ursprünglichen Kurskonfiguration aktiviert sind.

**Teilnehmer:** Mastertitel-Ankündigungen, für die Videos konfiguriert sind, die nur den ersten Video-Rahmen auf der Teilnehmerstartseite anzeigen, und die Wiedergabe wurde nicht automatisch wie erwartet gestartet. Das Videowiedergabeverhalten wurde aktualisiert, um sicherzustellen, dass unterstützte Mastertitel-Videos beim Laden der Ankündigung korrekt wiedergegeben werden. Teilnehmer können jetzt videobasierte Ankündigungen von Mastertiteln ohne manuelle Wiedergabe anzeigen und so ein ansprechenderes Erlebnis bieten.

**Teilnehmer:** Das **Trending in Your Network**-Widget hat fälschlicherweise eine leere **Start Learning**-Karte in beiden horizontalen Zeilen angezeigt. Dieses Problem wurde behoben, indem für jede Zeile die entsprechende Karte mit leerem Status gerendert wurde. In der ersten Zeile wird jetzt ein Link **Gehe zum Katalog** angezeigt, während in der zweiten Zeile die Karte **Lernen beginnen** wie vorgesehen weiterhin angezeigt wird.

**API:** Wenn Teilnehmer den Katalog in aufsteigender Reihenfolge (A-Z) nach Namen sortierten, gab die öffentliche API Ergebnisse mithilfe der Sortierung nach Groß- und Kleinschreibung zurück. Dadurch wurden Kursnamen in Großbuchstaben (AA, BB, CC) vor Kleinbuchstaben (aa, bb) angezeigt, anstatt in der folgenden alphabetischen Standardreihenfolge. Die Sortierlogik wurde aktualisiert, sodass die Groß- und Kleinschreibung nicht berücksichtigt wird. Die Katalogergebnisse werden jetzt unabhängig von der Groß-/Kleinschreibung in der erwarteten alphabetischen Reihenfolge angezeigt, wodurch eine konsistente Reihenfolge der Kursnamen gewährleistet wird.

**CR-VC:** Wenn einem VC-Kurs ein neuer Kursleiter hinzugefügt wurde, wurde keine E-Mail mit einer Sitzungseinladung gesendet, wenn die E-Mail-Vorlage &quot;Sie wurden als Kursleiter/Organisator/Co-Organizer hinzugefügt&quot; deaktiviert war, sodass Kursleiter keine Sitzungsdetails erhalten konnten. Die Benachrichtigungslogik wurde korrigiert, um sicherzustellen, dass Einladungen zu Kursleitersitzungen unabhängig von der Vorlage generiert werden.

**Client-Allgemein:** Wenn die Dauer eines Aktivitätsmoduls aktualisiert wurde, nachdem der Kurs zu einem AET-Lernplan (Auto Enrollment Trigger) hinzugefügt wurde, zeigte die Teilnehmervorschau weiterhin die Dauer aus der AET-Instanz anstelle der aktualisierten Dauer aus der Standardkursinstanz an. Dieses Problem wurde behoben, indem sichergestellt wurde, dass die Teilnehmervorschau die Moduldauer aus der richtigen Kursinstanz abruft. In der Teilnehmervorschau wird die neueste veröffentlichte Moduldauer jetzt korrekt angezeigt, was Aktualisierungen des Kursinhalts widerspiegelt.

**Teilnehmer:** In einer bestellten Zertifizierung können Teilnehmer einen fehlgeschlagenen ersten Kurs umgehen und auf einen gesperrten zweiten Kurs zugreifen, indem sie dessen Voraussetzung abschließen, sodass die Zertifizierung als abgeschlossen markiert werden kann, wenn die Anforderung auf einen beliebigen Kurs festgelegt wurde. Die Validierung wurde aktualisiert, um die Kursreihenfolge und Sperrregeln konsistent durchzusetzen. Teilnehmer können Zertifizierungsanforderungen jetzt nur in der definierten Reihenfolge abschließen, sodass gesperrte Kurse nicht zum Abschluss der Zertifizierung beitragen.

**API:** Wenn eine Ressource zu einem Kurs ohne Beschreibung hinzugefügt wurde, hat die GET /learningObject/{id}-API keine neu hinzugefügte Beschreibung zurückgegeben, wenn die Ressource zu einem späteren Zeitpunkt aktualisiert wurde. Dies führte dazu, dass veraltete Ressourcen-Metadaten über die API gelegt wurden. Das Synchronisierungsproblem wurde behoben, und die API gibt jetzt die neueste Ressourcenbeschreibung zurück, unabhängig davon, wann sie hinzugefügt wurde.

**API:** Wenn ein Modul mit einer Beschreibung migriert und die Beschreibung später aktualisiert wurde, wurde der aktualisierte Wert korrekt in der Modultabelle gespeichert, jedoch nicht in der Benutzeroberfläche widergespiegelt. Die ältere Beschreibung wurde weiterhin auf der Benutzeroberfläche angezeigt, da sie aus dem Datensatz content_group bezogen wurde, der während der Änderung nicht aktualisiert wurde. Dieses Synchronisierungsproblem wurde behoben und aktualisierte Modulbeschreibungen werden jetzt nach der Migration konsistent auf der Benutzeroberfläche widergespiegelt.

**E-Mail-Vorlagen und Konfiguration:** Als Administratoren das E-Mail-Banner in den E-Mail-Vorlageneinstellungen aktualisiert haben, wurde das neue Banner in Outlook Desktop korrekt angezeigt, jedoch nicht in Outlook Web angezeigt, was zu einem inkonsistenten E-Mail-Erlebnis auf allen Clients führte. Das Rendering der E-Mail-Vorlage wurde aktualisiert, um die Bannerkompatibilität zwischen Outlook-Plattformen sicherzustellen. Aktualisierte E-Mail-Banner werden jetzt sowohl in Outlook Desktop als auch in Outlook Web korrekt angezeigt.

## Bekannte Probleme in der Version

### Kursleiter kann nicht am virtuellen Klassenzimmer zwischen Modulen teilnehmen

Kursleiter können nicht am virtuellen Klassenzimmer teilnehmen, wenn sie versuchen, einen Raum außerhalb der geplanten Zeit des zugewiesenen Kursmoduls zu betreten.

Adobe Learning Manager verwendet einen einzelnen virtuellen Klassenzimmerraum für alle Module innerhalb eines Kurses. Wenn ein Kursleiter den Raum startet, wird die Sitzung mit dem Modul verknüpft, das mit der Teilnahme dieses Kursleiters verknüpft ist
URL. Jede nachfolgende Join-Anforderung muss mit dem aktiven Modul übereinstimmen, das dem Raum zugeordnet ist. Wenn ein anderer Kursleiter versucht, mit dem Join-Link eines anderen Moduls teilzunehmen, während ein anderes Modul aktiv ist, können Sie auf die
Zimmer wird verweigert. Im freigegebenen Raum kann jeweils nur ein Modul aktiv sein.

Dieses Verhalten wird in der aktuellen Version erwartet. Verbesserungen, die Kursleitern die Teilnahme am Raum unabhängig vom aktiven Modul ermöglichen, sind für eine zukünftige Version geplant.

### Audio bricht auf, wenn Mikrofon und Lautsprecher auf dem macOS unterschiedlich sind

Wenn sich Mikrofon und Lautsprecher auf unterschiedlichen Geräten befinden, kann es passieren, dass während einer virtuellen Klassenzimmersitzung in macOS zeitweise Audiosignale unterbrochen werden oder der Ton verstümmelt.

Dieses Verhalten kann auftreten, wenn verschiedene Geräte für die Audioeingabe und -ausgabe verwendet werden, z. B. AirPods für das Mikrofon und der integrierte Lautsprecher für die Wiedergabe. Da jedes Gerät eine eigene Audioverzögerung einführt, kann echo
Die Absage ist weniger effektiv, und die Unterdrückung von Hintergrund-Rauschen kann gelegentlich Teile der Sprache als Rauschen falsch identifizieren. Dies kann zu kurzen Audiounterbrechungen führen. Das Problem tritt deutlicher auf, wenn die
Die Stimme des Sprechers wird mit geringer Lautstärke aufgenommen, z. B. wenn das Mikrofon weiter entfernt positioniert ist.

Dies ist eine bekannte Plattformbeschränkung und nicht spezifisch für Adobe Learning Manager. Ähnliches Verhalten wurde in anderen Konferenzanwendungen beobachtet. In dieser Version ist keine Korrektur enthalten und das Problem wird für eine zukünftige Version bewertet.

Verwenden Sie dasselbe Gerät für das Mikrofon und die Lautsprecher, um dieses Verhalten zu vermeiden.

### Freigegebenes Video friert in Chrome ein, nachdem es den Fokus verloren hat

Wenn ein Kursleiter ein Chrome-Fenster freigibt, in dem ein Video wiedergegeben wird, und dann den Fokus davon entfernt, können die Teilnehmer sehen, dass der freigegebene Inhalt einfriert, oder einen schwarzen Bildschirm anzeigen.

Das Video wird weiterhin lokal für den Kursleiter abgespielt, aber Remote-Teilnehmer sehen möglicherweise nicht, dass der Inhalt aktualisiert wird, während das freigegebene Fenster nicht den Fokus hat. Das Verhalten ist je nach Betriebssystem unterschiedlich:

- Unter Windows sehen die Teilnehmer einen schwarzen Bildschirm.
- In macOS wird den Teilnehmern der zuletzt angezeigte Rahmen angezeigt.

Die Videowiedergabe für Teilnehmer wird in der Regel fortgesetzt, wenn der Fokus wieder auf das freigegebene Browserfenster verlagert wird.

Dies ist eine Browser- und Betriebssystembeschränkung und ist nicht spezifisch für Adobe Learning Manager. Für diese Version ist keine produktspezifische Korrektur verfügbar.

Behalten Sie den Fokus des freigegebenen Browserfensters bei der Präsentation von Videoinhalten. Vermeiden Sie es, während der Wiedergabe zum Fenster &quot;Virtuelles Klassenzimmer&quot; zurückzukehren.

### Kursleiter kann einem bereits verwendeten Modul nicht beitreten

Wenn Kursleiter versuchen, zwei Kursmodule zu starten, die dasselbe virtuelle Klassenzimmer gleichzeitig verwenden, kann nur der erste Kursleiter den Raum erfolgreich betreten.

Adobe Learning Manager verwendet ein einzelnes freigegebenes virtuelles Klassenzimmer für eine Kursinstanz. Wenn der erste Kursleiter den Raum betritt, wird der Raum dem Modul dieses Kursleiters zugeordnet. Weitere Join-Anfragen sind
mit dem aktiven Modul abgeglichen. Wenn ein anderer Kursleiter versucht, mit einem anderen Modullink teilzunehmen, wird der Zugriff verweigert. Daher können parallele Sitzungen mit Kursleiter nicht innerhalb derselben
Kursinstanz mithilfe separater Module, die einen Raum gemeinsam nutzen.

Dieses Verhalten wird in der aktuellen Version erwartet und stimmt mit der vorhandenen Raumarchitektur überein. Die Funktionalität wird derzeit auf zukünftige Verbesserungen basierend auf Kundenfeedback überprüft.

### Bei freigegebenen Inhalten wird nach der Rückkehr zum Fenster &quot;Live Hub&quot; ein Tunneleffekt angezeigt

Wenn ein Kursleiter seinen gesamten Bildschirm freigibt und dann zum Fenster &quot;Live-Hub&quot; zurückkehrt, kann es bei den Teilnehmern zu einem Tunneleffekt im freigegebenen Inhalt kommen. Wenn du deinen gesamten Bildschirm freigibst, enthält der freigegebene Feed alle Elemente, die auf deinem Desktop angezeigt werden. Der Wechsel zurück zum Fenster &quot;Live Hub&quot; kann dazu führen, dass freigegebene Inhalte die Oberfläche des Live Hub wiederholt erfassen und anzeigen. Dies kann zu unerwartetem visuellen Verhalten führen. Dies ist eine bekannte Einschränkung der Vollbildfreigabe und wird für eine zukünftige Version bewertet.

Geben Sie eine bestimmte Anwendung oder ein bestimmtes Fenster anstelle des gesamten Bildschirms frei. Geben Sie beispielsweise das Präsentations- oder Dokumentfenster frei, das die Teilnehmer anzeigen sollen. Wenn Sie nur eine Anwendung freigeben, bleibt der freigegebene Inhalt isoliert und der Tunneleffekt wird verhindert.

### Der Sitzungs-Dashboard-Bericht ist nicht unmittelbar nach dem erneuten Beitritt zu einer beendeten Sitzung verfügbar

Der Sitzungs-Dashboard-Bericht ist nicht unmittelbar nach dem erneuten Beitritt zu einer beendeten Sitzung verfügbar
Wenn ein Kursleiter das Sitzungs-Dashboard anzeigt, nachdem eine Sitzung beendet wurde, und dann dieselbe Sitzung unter Verwendung ihrer URL erneut verbindet, ist der vorhandene Sitzungs-Dashboard-Bericht möglicherweise nicht mehr verfügbar. Die Aktualisierung des Berichts kann etwa fünf bis sieben Minuten dauern und ist dann wieder verfügbar, während die vorherige Sitzungsinstanz verarbeitet wird. Dies ist eine bekannte Einschränkung und wird für eine zukünftige Version ausgewertet.

Warten Sie fünf bis sieben Minuten nach dem Schließen der Sitzung, bevor Sie die Dashboard-URL erneut öffnen. Dadurch kann die vorherige Sitzungsinstanz die Verarbeitung abschließen, woraufhin der Bericht &quot;Sitzungs-Dashboard&quot; wieder verfügbar wird.

### Spaltennamen werden in der exportierten CSV-Datei für Klassenzimmerspeicherorte nicht lokalisiert

Wenn das Gebietsschema der Benutzeroberfläche auf eine andere Sprache als Englisch festgelegt ist, zeigt die CSV-Datei, die von der Seite &quot;Speicherorte für Klassenzimmer&quot; exportiert wird, ihre Spaltennamen (die Kopfzeile) nicht in der ausgewählten Sprache, sondern auf Englisch an.

Dieses Verhalten tritt beim Exportieren von Speicherorten für Klassenzimmer aus dem Administratorprofil > Einstellungen > Speicherorte für Klassenzimmer auf. Während die Speicherortdaten in der Datei korrekt zurückgegeben werden, werden die Spaltenüberschriften nicht entsprechend dem vom Administrator ausgewählten Gebietsschema der Benutzeroberfläche Kamera bewogen. Infolgedessen sieht ein Administrator, der in einem nicht englischen Gebietsschema arbeitet, englische Spaltennamen in einer ansonsten lokalisierten Umgebung.

Nur die Kopfzeile ist betroffen. Die zugrunde liegenden Speicherortdaten in der exportierten Datei sind davon nicht betroffen. In dieser Version ist keine Korrektur enthalten und das Problem wird für eine zukünftige Version bewertet.

### Feld &quot;Kreditdauer&quot; begrenzt die Eingabe bei 9999.99

Wenn ein Benutzer einen Wert für die Kreditdauer von mehr als 9999,99 eingibt, z. B. 999999, wird der Wert im Formular für die Sitzungsbearbeitung beim Speichern im Hintergrund auf 9999,99 begrenzt, ohne dass dem Benutzer ein Validierungsfehler oder eine Warnung angezeigt wird. Das HTML-Max-Attribut des Felds ist auf 9999.99 festgelegt, wodurch diese Begrenzung auf Browserebene erzwungen wird, ohne den Benutzer darüber zu informieren, dass seine Eingabe abgelehnt oder geändert wurde. Für diese Version wurde keine Korrektur angewendet, da bestätigt wird, dass dieses Verhalten wie vorgesehen funktioniert.

### Fehlermeldung zeigt keine fehlende Standardsprachenzeile in CSV-Uploads an

Wenn ein CSV-Upload für einen strukturierten Speicherort Zeilen nur in nicht standardmäßigen Gebietsschemas enthält, z. B. fr,de, und keine Zeile in der Standardsprache des Kontos, lautet die zurückgegebene Fehlermeldung &quot;Gebietsschema in CSV-Zeile 1 und -Spalte 2&quot; ist ungültig oder wird nicht unterstützt. Dies weist nicht darauf hin, dass das eigentliche Problem eine fehlende Zeile in der Standardsprache ist. Dadurch wird verhindert, dass Benutzer CSVs mit mehreren Gebietsschemas hochladen und das Problem nur anhand von Fehlermeldungen diagnostizieren. Dieses Problem wurde für diese Version ohne Korrektur gelöscht.

### Das Feld &quot;Sitzgrenze&quot; erlaubt unrealistische Werte bis zu 4.294.967.295

Das Feld &quot;Seat Limit&quot; im Modell &quot;Classroom Location&quot; akzeptiert einen beliebigen Wert von bis zu 4.294.967.295 (~4,3 Milliarden). Dabei handelt es sich um eine Obergrenze, die technisch vom zugrunde liegenden Datentyp und nicht von einer realistischen Geschäftseinschränkung bestimmt wird. Benutzer können unrealistische Lizenzen (z. B. 1.000.000.000) eingeben und speichern, ohne dass sie bei einer Validierung auf Unternehmensebene abgelehnt werden.
Für diese Version wurde keine Korrektur angewendet. ein realistisches Geschäftshöchstwert wurde noch nicht vereinbart oder durchgesetzt.

+++

+++Update 109: Adobe Learning Manager Version Juli 2026

Freigabedatum: 16. Juli 2026

## Behobene Fehler

**E-Mail-Vorlagen:** Erinnerungs-E-Mails für bevorstehende Sitzungen wurden ohne Sitzungsdatum- und -uhrzeitinformationen für Teilnehmer gesendet, die sich für Kursinstanzen registriert haben. Dieses Problem wurde behoben, um Details zur Sitzungsplanung korrekt in die E-Mail-Vorlage einzufügen. Die Teilnehmer erhalten jetzt E-Mails mit Sitzungserinnerungen, die das Datum und die Uhrzeit der jeweiligen Sitzung enthalten und vollständige Informationen zur Planung enthalten.

**Verbindungen:** Bei Autoren sind beim Duplizieren oder Bearbeiten von auf Verbindungen basierenden Klassenzimmern/virtuellen Klassenzimmerkursen zeitweise HTTP 400-Fehler aufgetreten. Nach dem Auslösen blieb das Problem bestehen und blockierte die nachfolgenden Kurserstellungs- oder -bearbeitungsaktionen, bis die Sitzung aktualisiert wurde. Dieses Problem wurde behoben, um eine zuverlässige Duplizierung und Bearbeitung von Kursen auf Basis von Verbindungen zu gewährleisten. Autoren können jetzt Klassenzimmer-/virtuelle Klassenzimmerkurse duplizieren, erstellen und ändern, ohne dass wiederkehrende 400 Fehler auftreten.

**CMS-API-Anfragecodierung:** Ein automatisierter Plattform-Workflow hat wiederholte Download-Anforderungen an die CMS-HTTP-API mit falsch codierten URLs generiert, was zu zeitweiligen HTTP-500-Fehlern und manchmal zu Tausenden ungültiger Anforderungen pro Sekunde führte. Die URL-Codierungslogik wurde korrigiert, um sicherzustellen, dass Asset-Pfade, die Sonderzeichen wie Leerzeichen enthalten, ordnungsgemäß codiert werden, bevor Anforderungen gesendet werden. Download-Anfragen für NetStorage werden jetzt erfolgreich ausgeführt, wodurch die wiederkehrenden API-Fehler und Request Spikes eliminiert werden.

**Resilienz des Übersetzungsworkflows:** Übersetzungsanforderungen vom englischen ins norwegische Bokmål sind fehlgeschlagen, da das Sprachpaar vom zugrunde liegenden Übersetzungsdienst nicht unterstützt wird, was zu einer Unterbrechung des gesamten Übersetzungsworkflows führt. Die Übersetzungsbehandlungslogik wurde verbessert, um nicht unterstützte Sprachpaare ordnungsgemäß zu verwalten und einzelne Übersetzungsfehler zu isolieren. Übersetzungsanforderungen für nicht unterstützte Sprachen werden jetzt übersprungen und entsprechend gemeldet, während die Übersetzungen für alle verbleibenden unterstützten Zielsprachen weiterhin erfolgreich verarbeitet werden.

+++

+++Update 108: Adobe Learning Manager Version Juni 2026

Freigabedatum: 17. Juni 2026

## Neue Funktionen in dieser Version

**Registrierung mit einem Klick:** Mit einer Registrierung mit einem Klick können Teilnehmer einen Deep-Link zu einem von Administratoren freigegebenen Modul öffnen und sofort auf den Inhalt zugreifen, ohne sich zuerst anmelden und dann den Kurs separat starten zu müssen. Dies vereinfacht den Zugriff, spart Zeit und verbessert das allgemeine Lernerlebnis. Weitere Informationen finden Sie unter [Registrierung mit einem Klick](/help/migrated/administrators/feature-summary/admin-one-click-enrollment.md).

**Verfügbarkeit erworbener Kurse in wiederkehrenden Zertifizierungen:** Zuvor konnten erworbene Kurse nur zu unbefristeten Zertifizierungen hinzugefügt werden. Bei wiederkehrenden Zertifizierungen wurden die erworbenen Kurse nicht in der Kursauswahlanzeige angezeigt, wodurch Empfängerkonten daran gehindert wurden, freigegebene Inhalte für Programme zu verwenden, die regelmäßig erneuert werden müssen. Erworbene Kurse sind jetzt sowohl mit unbefristeten als auch mit wiederkehrenden Zertifizierungen verfügbar. Weitere Informationen finden Sie unter [Freigegebene Katalogfunktionen in der Empfängeranwendung](/help/migrated/administrators/feature-summary/catalogs.md#sharedcatalogfeaturesinreceiverapplication).

**Migration der VILT-Sitzung zu Adobe Learning Manager:** Adobe Learning Manager unterstützt jetzt die Massenmigration und Aktualisierung von VILT-Sitzungsdaten (Virtual Instructor-Led Training, virtuelle Schulung) über CSV-Dateien. Verwenden Sie diesen Arbeitsablauf, um die Startdaten der Instanz zu konfigurieren, Lernpfadinstanzen mit Kursinstanzen zu verknüpfen und virtuelle Klassenzimmersitzungen für Microsoft Teams, Adobe Connect und Zoom einzurichten. Weitere Informationen finden Sie unter [Migrationshandbuch](/help/migrated/integration-admin/feature-summary/migration-manual.md#migrationofviltsessiontoalm).

## Verbesserungen in dieser Version

**Umkehrung der Likert-Skalierreihenfolge:** In Adobe Learning Manager wird die Likert-Skala verwendet, um die Erfahrung des Teilnehmers mit Lernobjekten zu bewerten. Die Likert-Skala im Formular für das Teilnehmererlebnis-Feedback wurde entsprechend der Standardreihenfolge von links nach rechts umgekehrt. Zuvor hatte die Likert-Skala eine Rechts-nach-Links-Reihenfolge - im Gegensatz zur standardmäßigen Links-nach-Rechts-Reihenfolge. Die Punktzahl beginnt jetzt mit Strongly Disagree auf der linken Seite und endet mit Strongly Agree auf der rechten Seite.

**Ad-hoc-E-Mails von Kursleitern an Teilnehmer:** Zuvor hat die Option &quot;E-Mail an alle senden&quot; nur Kursleiter aktiviert, um die E-Mail-Adressen der Empfänger zu kopieren. Jetzt können Kursleiter mit derselben Option Ad-hoc-E-Mails direkt an Teilnehmer senden. Die Option &quot;E-Mails kopieren&quot; kann nur zum Kopieren von E-Mail-Adressen von Empfängern verwendet werden.

### Schritte

1. Melden Sie sich als Kursleiter an.
2. Navigieren Sie im linken Navigationsbereich zu Ältere Sitzungen . Auf der Seite wird eine Liste der früheren Sitzungen angezeigt.
3. Wählen Sie einen Sitzungsnamen aus der Liste der früheren Sitzungen aus.
4. Navigieren Sie im linken Navigationsbereich zu Teilnehmer .
   ![](assets/instructor-send-email1.png)
5. Wählen Sie einen Teilnehmer aus der Teilnehmerliste aus.
6. Oben rechts wird die Dropdownliste **Aktionen** geöffnet, um weitere Optionen anzuzeigen (einschließlich der ausgegrauten). Die Option **E-Mail an alle senden** ist eine der Optionen.
   ![](assets/instructor-send-email2.png)

**Automatische Bereinigung gelöschter Benutzer:** Die automatische Bereinigung gelöschter Benutzer wurde auf ein Jahr als Mindestdauer für das Löschen festgelegt. Dies wurde verbessert, um auch eine Anzahl von &quot;Tagen&quot; zu berücksichtigen. Administratoren können diese Änderung jetzt anfordern, indem sie sich an ihren Customer Success Manager wenden und sie vom Backend ändern lassen.

## Behobene Fehler

**Authoring**

1. Gebietsschemas mit schlechten Ergebnissen bei der Übersetzungsqualität werden nicht mehr im Untertitelgenerierungsmodus angezeigt, wenn VTT-Untertiteldateien automatisch generiert werden. Dadurch wird verhindert, dass qualitativ minderwertige Übersetzungen, wie z. B. ungenaues chinesisches Zeichenrendering, an die Teilnehmer geliefert werden.

2. Die Vorlage für Begrüßungs-E-Mails (intern) verfügt jetzt über unabhängige Konfigurationen für Adobe ID- und SSO-Anmeldemethoden. Zuvor teilten sich beide Anmeldemethoden einen einzelnen Vorlagenkanal, wodurch sich die Vorlage wieder aktivierte, wenn SSO konfiguriert wurde, nachdem die Vorlage deaktiviert wurde, was dazu führte, dass unbeabsichtigte Begrüßungs-E-Mails an die Teilnehmer gesendet wurden.

**Zertifizierung**

Wiederkehrende Zertifizierungen beziehen jetzt Kurse aus der neuesten (übergeordneten) Version der Zertifizierung und nicht aus der ursprünglichen (Stamm-)Version. Dadurch wird sichergestellt, dass aktualisierte Kursinhalte korrekt in jeden Zertifizierungszyklus einbezogen werden.

**Inhaltsbibliothek und benutzerdefinierte Rollen**

1. Benutzerdefinierte Autoren mit Zugriffsbeschränkungen auf ausgewählte Inhaltsordner können jetzt AICC- und Tincan-Kursmodule in der Vorschau mithilfe der Option &quot;Vorschau als Teilnehmer&quot; testen, ohne den Fehler &quot;Inhalt nicht verfügbar&quot; zu erhalten.

2. Benutzerdefinierte Autoren mit Zugriff auf ausgewählte Inhaltsordner und Kataloge können jetzt Kursressourcen in der Vorschau als Teilnehmer öffnen, ohne dass ein 403-Zugriffsfehler auftritt.

**Daten und Berichte**

Die Datensynchronisierung für die Registrierung wurde durch das Beheben eines Fehlers bei der Verbindung der Datenbank und überdimensionierter Datensatz-Nutzlasten in der Datenpipeline stabilisiert. Anmeldungsdatensätze werden nun zuverlässig an nachgelagerte Meldesysteme übertragen.

**Veröffentlichung und APIs**

Die öffentlichen **Such**- und **Kategorien**-APIs geben jetzt Katalog-IDs im richtigen numerischen Format zurück. Zuvor wurden Katalog-IDs im falsch formatierten Zeichenfolgenformat &quot;catalog123&quot; anstelle der erwarteten numerischen ID zurückgegeben.

**Benutzeroberfläche und Verwaltung**

1. Auf der Seite &quot;Kursinstanz&quot; für vom Manager nominierte Kurse wird kein fehlerhaftes Layout für Benutzer vom Typ &quot;Administrator&quot; und &quot;Benutzerdefinierter Administrator&quot; mehr angezeigt. Eine CSS-Regression, die dazu führte, dass Elemente ohne Umbruch überlaufen wurden, wurde korrigiert.

2. Externe Benutzer, die auf VILT-Sitzungseinladungs-Links in ihrer E-Mail klicken, werden jetzt korrekt zu ihrer konfigurierten Anmeldemethode (z. B. Adobe ID) weitergeleitet, anstatt fälschlicherweise zur internen SSO-Anmeldeseite weitergeleitet zu werden.

**AI-Assistent**

Der AI-Assistent bietet jetzt eine richtige Antwort auf die Frage, ob einer Zertifizierung ein Lernpfad hinzugefügt werden kann. Die Assistenzkraft gab zuvor eine ungenaue positive Antwort zurück; Jetzt wird korrekt angegeben, dass Zertifizierungen in Adobe Learning Manager nur Kurse hinzugefügt werden können.

## Bekanntes Problem

**Zeitaufwand im Teilnehmertranskript für die QR-basierte Teilnahme am Klassenzimmer:** Die Zeit, die für die Anzeige von 0 Minuten für Teilnehmer aufgewendet wurde, die sich selbst als anwesend über den QR-Code gekennzeichnet haben, wird als &quot;wie vorgesehen&quot; ausgeführt. Die im Teilnehmertranskript aufgezeichnete Sitzungsdauer wird von den xAPI-Daten abgeleitet, die zur Abschlusszeit ausgegeben werden. In Fällen, in denen die Sitzungsplandaten zum Zeitpunkt der Verarbeitung noch nicht in die Datenbank übernommen wurden, wird eine Dauer von Null aufgezeichnet. Für diese Version wurde keine Korrektur angewendet.

+++

+++Update 107: Adobe Learning Manager Version vom Mai 2026

Freigabedatum: 26. Mai 2026

## Verbesserungen in dieser Version

**Startdatum für eine Instanz:** Als Administrator oder Autor können Sie jetzt ein Startdatum für eine Instanz angeben, wenn Sie eine Instanz erstellen oder bearbeiten. Das Startdatum kann nur in der Teilnehmeroberfläche über die API angezeigt werden.

**E-Mail-Erinnerungen vor dem Startdatum:** Dies hängt mit dem neu eingeführten Feld **Startdatum** in einer Instanz zusammen. Als Administrator oder Autor können Sie jetzt zwei E-Mail-Erinnerungen zu verschiedenen Zeitpunkten vor dem Startdatum einer Instanz mit verschiedenen Arten von Wiederholungen festlegen.

Weitere Informationen finden Sie unter [Instanz erstellen](/help/migrated/administrators/feature-summary/courses.md#createinstanceofacourse) für den Administrator und [Instanz erstellen](/help/migrated/authors/feature-summary/courses.md#createaninstance) für den Autor.

**E-Mail für Sitzungseinladung:** Wenn ein Benutzer als Kursleiter für eine CR/VCR-Sitzung hinzugefügt wird, erhält der Kursleiter eine automatische Benachrichtigungs-E-Mail. Das Erscheinungsbild dieser E-Mail wurde ästhetisch verbessert. Weitere Informationen finden Sie unter [Kalendereinladungen](/help/migrated/instructors/feature-summary/learners.md#calendarinvites).

## API-Änderungen

### Verfügbarkeit in der getLO-API starten

**GET /learningObjects-API-Erweiterung**

Die GET/learningObjects-API enthält jetzt ein neues startDate-Attribut in der learningObjectInstance-Ressource, wenn die Instanzbeziehung einbezogen wird.

**Endpunkt**

GET /learningObjects/{id}?include=instances

**Änderung**

Ein neues Feld, startDate, wurde hinzugefügt unter:
included[].attributes.startDate

**Beschreibung**

startDate stellt das geplante Startdatum und die geplante Startzeit einer Lernobjektinstanz dar.

Weitere Informationen [finden Sie unter API-Änderungen in der Version vom Mai &#x200B;](/help/migrated/api-changes-alm-may.md).


+++


+++Update 106: Adobe Learning Manager Version vom April 2026

Freigabedatum: 30. April 2026

## Fehler behoben

**VTT-Überschreiben blockiert durch Zeichenbeschränkung:** Es wurde ein Problem behoben, bei dem der Benutzer die von ALM automatisch generierte VTT-Datei aufgrund der Zeichenbeschränkung im Überprüfungs-/Bearbeitungsmodus nicht überschreiben konnte. Die Zeichenbeschränkung wurde jetzt im VTT-Bearbeitungsmodus auf eine Million erhöht.


+++


+++Update 105: Adobe Learning Manager Version vom April 2026

Freigabedatum: 11. April 2026

## Neue Funktionen und Änderungen

Die Version April 2026 von Adobe Learning Manager bietet Verbesserungen für das gesamte Teilnehmererlebnis, die Verwaltung, das Erstellen von Inhalten und das Reporting. Einige Funktionen sind bereits in der Beta-Version verfügbar und können sich jederzeit ändern.

**Verbesserungen des Teilnehmererlebnisses**

* Verbesserte Fluidic Player-Navigation mit klarer Beschriftung &quot;Nächstes Modul&quot; und einer dedizierten Exitaktion für einen besseren Kursablauf.
* Unterstützung mehrerer Sprachen, erweitert auf Arbeitshilfen, Checklisten und Videobeschriftungen.
* AI Assistant integriert in das Lernerlebnis, um kontextbezogene Hilfe bereitzustellen.
* Verbessertes Erlebnis beim Captivate von Inhalten mit vereinheitlichten Inhaltsverzeichnissen, Abschlussanzeigen und verbessertem Notizenexport.
* Unterstützung für die Einstellung der Player-Sprache über LTI für ein konsistentes plattformübergreifendes Erlebnis.

**Administrator- und Autor-Updates**

* Die Zoom-Verbindung unterstützt jetzt mehrere gleichzeitige virtuelle Sitzungen, wodurch die Planungseffizienz verbessert wird.
* Möglichkeit, die Startzeit des Moduls einzuschränken und den Ablauf von Lernobjekten über APIs besser sichtbar zu machen.
* Checklistenmodule, die durch gewichtete Punktzahl, mehrsprachige Unterstützung und Optionen für Reviewer-Feedback erweitert wurden.
* Benutzerdefinierte Zertifikate, die mit einem Drag-and-Drop-Editor, dynamischen Feldern und KI-generierten Hintergründen aktualisiert wurden.
* Einführung eines nicht angemeldeten Experience Builder zum Erstellen öffentlicher Lernseiten.
* Freigegebene Kurse zeigen jetzt den ursprünglichen Autor korrekt an.

**Kursleiterfunktionen**

* QR-Code-Generierung für Sitzungsregistrierung und Anwesenheitsverfolgung.
* Möglichkeit, während der Checklistenauswertung Kommentare und Feedback abzugeben.

**Verbesserungen bei Berichterstellung und Analyse**

* SCORM-Berichterstellung wurde verbessert, um mehrere Quizversuche zu erfassen.
* Genauere Berechnung der Lernzeit in Teilnehmertranskripten.
* Aktualisierungen der Transkriptberichte für Administratoren.
* Verbesserte erweiterte Suchfunktion.

**Entsprechungen und Alternativen**

* Verbesserungen an Entsprechungen und Alternativen verbessern die Flexibilität bei Lernpfaden, indem eine genauere Substitution und Zuordnung von Kursen ermöglicht wird.

**Wichtige Auswirkungen**
Diese Updates verbessern die Benutzerfreundlichkeit, Skalierbarkeit und Automatisierung und konzentrieren sich auf KI-gestütztes Lernen, mehrsprachige Unterstützung, optimiertes virtuelles Schulungsmanagement und präziseres Reporting.

Weitere Informationen finden Sie unter [Neue Funktionen und Änderungen in der Version April 2026 von Adobe Learning Manager](/help/migrated/whats-new.md).

## In dieser Version behobene Fehler

**Erweiterte Suche:** Bei der erweiterten Suche wurde der LO-Zugriff basierend auf der Benutzerregistrierung nicht berücksichtigt, wenn der Katalogzugriff fehlte. Die erweiterte Suche führt nun dieselben einschreiberbasierten Zugriffsprüfungen durch wie die lexikalische Suche, sodass eingeschriebene Benutzer ohne Katalogzugriff auf das LO zugreifen können.

**Adobe Experience Manager:** Die Katalogwidget-Überschrift hat den ausgewählten Katalog nicht beibehalten und die Katalogseite mit allen Lernobjekten anstelle des gefilterten Katalogs geöffnet. Wenn Sie auf eine Katalog-Widget-Überschrift klicken, wird jetzt die Katalogseite mit dem entsprechenden vorausgewählten Katalog geöffnet und die Lernobjekte werden korrekt in diesen Katalog gefiltert.

**Geräte-App Mobile:** Auf Mobilgeräten konnten die Teilnehmer alle Elemente im ersten Abschnitt eines geordneten Lernpfads abschließen, der zweite Abschnitt wurde jedoch auch nach erfolgreichem Abschluss nicht entsperrt. Nachdem alle Elemente in einem Abschnitt auf Mobilgeräten abgeschlossen sind, wird der nächste Abschnitt in einem geordneten Lernpfad jetzt für den Teilnehmer korrekt entsperrt.

**LMS-Migration:** Wenn eine Kursinstanz, die über die Migration erstellt wurde, über eine alphanumerische Instanz-ID verfügte, wurde beim erneuten Ausführen der Migration zum Aktualisieren einer VC-Sitzung eine neue Sitzung erstellt, anstatt die vorhandene zu aktualisieren. Bei der Migration werden vorhandene VC-Sitzungen für Kursinstanzen jetzt korrekt mit alphanumerischen IDs aktualisiert, anstatt doppelte Sitzungen zu erstellen.

**Kursdauer:** Bei VILT-Kursen wurde die Dauer auf Kursebene immer von einer statischen LO_DURATION in der Standardinstanz übernommen. Diese wurde zu 0, wenn Sitzungen eingestellt wurden, und wurde nicht aus den eigentlichen Instanzmodulen neu berechnet. Die VILT-Kursdauer spiegelt jetzt die tatsächlichen Instanzmodule wider, anstatt sich nur auf einen veralteten oder null LO_DURATION-Wert von der Standardinstanz zu verlassen.

**Verbindungen:** Da der Ember-Moduldetailcontroller modulübergreifend wiederverwendet wurde, wurde vcHostingSystem nicht konsistent aktualisiert. Dies führte zu gemischtem VC/F2F-Verhalten und zu einem falschen Löschen von InstructorIds, die nur auf vcHostingSystem basieren. Die Modulbehandlung hält vcHostingSystem jetzt konsistent und löscht nur instructorIds für echte VC-Sitzungen, sodass die Kursleiter für konvertierte F2F-Sitzungen korrekt aktualisiert werden.

**LMS-Migration:** Die CSV-Spalte &quot;LearningProgramCourse&quot; für die Kursreihenfolge wurde vom Backend nicht berücksichtigt, sodass die Kursreihenfolge in LP-Abschnitten ignoriert wurde, selbst wenn &quot;orderEnforce&quot; auf &quot;true&quot; gesetzt war. Die nicht verwendete CSV-Spalte für die Kursreihenfolge wurde entfernt, um das Backend-Verhalten abzugleichen und zu vermeiden, dass eine nicht unterstützte Bestellung über CSV erfolgt.

**Leistung:** Ein AWS-Automatisierungs-Workflow hat wiederholt falsch codierte Download-Anforderungen (mit einem nicht codierten Speicherplatz) an die Akamai CMS HTTP API gesendet, was zu Bursts mit 500 Fehlern und zu viel ungültigem Traffic führte. Der automatisierte Workflow codiert jetzt Leerzeichen in der Download-URL ordnungsgemäß mit der URL, sodass ungültige Anforderungen verhindert und die zugehörigen 500 Fehlerspitzen beseitigt werden.

**Registrierung und Aufhebung der Registrierung:** In einigen Admin-Registrierungsflüssen für Lernprogramme, Zertifizierungen und Kurse wurde die Registrierungsquelle fälschlicherweise als SELF_ENROLL statt als ADMIN_ENROLL aufgezeichnet. Admin-gesteuerte Registrierungen werden jetzt konsistent mit der Quelle ADMIN_ENROLL über die betroffenen Flows hinweg gespeichert.

**Registrierung und Aufhebung der Registrierung:** Bei Registrierungen auf Schwellenwertbasis in einer Wiederholungskette von Zertifizierungen wurden Teilnehmer für eine spätere Wiederholung registriert, auch wenn sie die vorherige Wiederholung nicht abgeschlossen hatten. Bei der Schwellenwertregistrierung wird jetzt die Wiederholungskette berücksichtigt, und die Teilnehmer werden nicht für eine spätere Zertifizierung registriert, es sei denn, sie haben die erforderliche vorherige Wiederholung abgeschlossen.

**Administratoreinstellungen:** Administratoren konnten kein Peer-Konto hinzufügen, dessen Unterdomäne mit einer Nummer begonnen hat, da für die Unterdomäne eine Validierungsregel erforderlich ist, dass sie mit einem Buchstaben beginnt. Peer-Konten mit Unterdomänen, die mit einer Zahl beginnen, werden jetzt akzeptiert, sofern sie andernfalls die zulässigen Zeichenregeln erfüllen.

**Kurs - Quizpunktzahl:** Beim Headless-Start zeigte der Player nach dem Zurücksetzen eines Quizmoduls durch einen Administrator insgesamt 12 falsche Fragen anstelle der eigentlichen 3 Fragen an. Beim Headless-Start zeigt der Quiz-Player jetzt die richtige Gesamtzahl von Fragen nach einem Zurücksetzen des Moduls an.

**Autor:** Wenn eine Inhaltsgruppe von SCORM auf CAPI aktualisiert wurde, wurden die Berichterstattungsinformationen und Abschlusskriterien nicht aktualisiert, sodass die Inhaltsgruppe ohne Abschlusskriterien blieb. Beim Aktualisieren einer Inhaltsgruppe von SCORM auf CAPI werden die Berichtsinformationen jetzt korrekt aktualisiert und die entsprechenden Abschlusskriterien für die Inhaltsgruppe festgelegt.

**Geräteanwendung Mobil:** In der Captivate Prime-Mobilanwendung wurden herunterladbare Ressourcen, die auf einer neuen Registerkarte über target=&quot;_blank&quot; geöffnet wurden, nicht heruntergeladen, wenn sie angetippt wurden. Wenn Sie in der mobilen App auf eine herunterladbare Ressource tippen, wird der Download jetzt auch dann korrekt initiiert, wenn der Inhalt target=&quot;_blank&quot;-Links verwendet.

**Rich-Text-Editor:** Zeilenumbrüche in Rich-Text-LO-Beschreibungen wurden nach der Veröffentlichung in der Autorenansicht entfernt, obwohl die Teilnehmer die Zeilenumbrüche noch sahen. Rich-Text-LO-Beschreibungen behalten jetzt Zeilenumbrüche sowohl in der Autoren- als auch in der Teilnehmeransicht korrekt bei und zeigen sie an.

## Bekanntes Problem/Design

### Versionsverwaltungsverhalten für Ressourcen der zweiten Natur

Adobe Learning Manager (ALM) erhöht die Version von Second Nature (SN)-Ressourcen während der Bearbeitung nicht. Dieses Verhalten spiegelt wider, wie ALM SN-Inhaltsaktualisierungen behandelt, anstatt eine Authoring-Option zu wählen.

Second Nature unterstützt kein Versionsmanagement in seinem Quellsystem. Wenn ein Autor Szenariodaten im SN-Portal aktualisiert, verweisen ALM-Ressourcen und die zugehörigen Lernobjekte (LOs) automatisch auf den aktualisierten Inhalt, ohne eine neue Version zu erstellen.

ALM unterstützt dagegen die Versionskontrolle für dateibasierte und LTI-basierte Ressourcen, bei denen Autoren Dateien ersetzen oder Startverknüpfungen aktualisieren können. Da diese Steuerelemente für SN-Integrationen nicht verfügbar sind, unterstützt ALM kein Versions-Bumping für Second-Nature-Inhalte.


+++


+++Update 104: AI Assistant für Teilnehmer in Adobe Learning Manager

Freigabedatum: 2. März 2026

## KI-Assistent für Teilnehmende

Ein KI-gestütztes Konversationstool der Generation, das es Ihren Teilnehmern ermöglicht, Antworten, Ressourcen und relevante Kurse mit Anfragen in natürlicher Sprache sofort zu finden.

**Wichtigste Highlights**

* Verwendet Retrieval-Augmented Generation (RAG) zur intelligenten Suche in Kursinhalten, Arbeitshilfen und Lernressourcen, um präzise und kontextbezogene Antworten Material.
* Versteht den Kontext, bewahrt frühere Interaktionen und stellt zitierungsbasierte Antworten als Wahrheitsquelle für Boden bereit, die bei Bedarf später verbraucht werden können.
* Ermöglicht es Teilnehmern, personalisierte Skripte, Diskussionspunkte und Zusammenfassungen anzufordern, die auf ihre individuellen Lernanforderungen zugeschnitten sind.
* Sucht in allen unterstützten Inhaltsformaten, einschließlich PDF, DOCX, PPTX, Audio, Videos und SCORM 1.2 &amp; 2004.

[Weitere Informationen](/help/migrated/learners/feature-summary/learner-ai-assistant.md)

+++

+++Update 103: Adobe Learning Manager Version November 2025

Freigabedatum: 25. November 2025

## Neue Funktionen in dieser Version

### Experience Builder

Experience Builder ist jetzt für alle Adobe Learning Manager-Konten verfügbar, sodass Kunden vollständig markenkonforme Lernerlebnisse mit Low-Code-Komponenten und flexiblen Layouts erstellen können. Mit Experience Builder können Administratoren benutzerdefinierte Lernportale und -Seiten erstellen, die auf Mobilgeräten vollständig responsiv sind.

Bei vorhandenen Konten wird das Experience Builder-Update automatisch bereitgestellt. Die Experience Builder-Funktion ist nicht für Konten verfügbar, die weiterhin die alte Benutzeroberfläche oder die klassische Benutzeroberfläche verwenden.

Weitere Informationen finden Sie unter [Experience Builder](/help/migrated/administrators/feature-summary/experience-builder/overview.md).

### Adobe Learning Manager-Webschnittstelle für Mobilgeräte

Die mobile Weboberfläche wurde auf einer modernen Code-Basis umgebaut, um schnellere Ladezeiten, eine verbesserte Reaktionsfähigkeit und ein intuitiveres Lernerlebnis für alle Geräte zu bieten.

Das aktualisierte mobile Weberlebnis ist standardmäßig für alle neuen Konten aktiviert. Bestehende Konten erhalten das Upgrade ebenfalls automatisch, es sei denn, Soziales Lernen ist aktiviert. In diesen Fällen bleibt die vorherige mobile Erfahrung aktiv, bis Soziales Lernen auf das neue kompatible Framework migriert wird.

>[!NOTE]
>
>Soziales Lernen wird in der neuen mobilen Adobe Learning Manager-Webschnittstelle nicht unterstützt.

### Verbesserungen für Fluidic Player

Zuvor wurde auf der Schaltfläche &quot;Weiter&quot; im Fluidic Player der Titel des bevorstehenden Moduls nicht angezeigt, wodurch es für die Teilnehmer schwierig wurde, den nächsten Schritt auf ihrem Lernweg vorherzusehen.

Mit dieser Verbesserung enthält die Schaltfläche &quot;Weiter&quot; jetzt den Titel des nächsten Moduls, sodass die Teilnehmer Folgendes tun können:

* Informieren Sie sich, welche Inhalte demnächst verfügbar sind, bevor sie fortgesetzt werden.
* Profitieren Sie von mehr Klarheit und Zuverlässigkeit bei der Navigation durch Module.
* Halten Sie während des gesamten Kursablaufs einen besseren Kontext aufrecht.

![](assets/fluidic-player-next.png)
_Der Fluidic Player zeigt jetzt die Schaltfläche &quot;Weiter&quot; mit dem Titel des bevorstehenden Moduls an_

### L1-Feedbackformular

L1-Feedback konnte nur innerhalb einzelner Lernobjekte konfiguriert werden, was die Flexibilität beschränkte und Administratoren daran hinderte, verschiedene Formulare im gesamten Katalog zu verwenden. Administratoren können jetzt mehrere L1-Feedback-Formulare erstellen und verwenden und jedes Feedback-Formular kann bestimmten Kursen, Lernpfaden und Zertifizierungen zugewiesen werden. Das Formular unterstützt jetzt mehrere Fragetypen, einschließlich Kurseffektivität, NPS, Likert-Skalierung und Fragen zu Freitext.

Feedbackformulare können in weitere Sprachen Kamera bewogen werden, wobei die gleiche Fragenstruktur über alle Gebietsschemas hinweg beibehalten wird. Berichte enthalten jetzt den Namen des Feedback-Formulars und die Version des Feedback-Formulars, um zu identifizieren, welches Formular jede Antwort erfasst hat.

**Anwendungsfälle**

* Weisen Sie den verschiedenen Schulungsprogrammen maßgeschneiderte Feedback-Formulare zu. So können z. B. bei Vertriebskursen Fragen im NPS-Fokus beantwortet werden, während Compliance-Kurse Fragen in den Bereichen Kurseffektivität und Likert-Skala beantworten, um Klarheit und Richtlinienverständnis zu messen.
* Verwenden Sie separate Feedbackformulare basierend auf Lernmodulen. Beispiel: drei verschiedene Formulare für angeglichene Module, Module zum Selbststudium und Klassenzimmermodule.

Weitere Informationen finden Sie im [L1-Feedbackformular &#x200B;](/help/migrated/administrators/feature-summary/l1-feedback-form.md).

+++

+++Update 102: Adobe Learning Manager Version Oktober 2025

**Freigabedatum**: 12. Oktober 2025

## Neue Funktionen in dieser Version

Weitere Informationen finden Sie unter [Neue Funktionen in Adobe Learning Manager Version Oktober 2025](/help/migrated/whats-new.md).
+++

+++Update 101: Die Adobe Learning Manager Version vom Juli 2025

## Rollenbasierte E-Mail-Vorlagen

### Zielgruppe

Administratoren und Autoren, die E-Mail-Vorlagen verwalten

### Übersicht

Sie (Administrator oder Autor) können E-Mail-Vorlagen basierend auf der Rolle des Empfängers, des Teilnehmers, des Managers oder des Kursleiters aktivieren oder deaktivieren. Sie erhalten so mehr Kontrolle über die Art und Häufigkeit der Kommunikation mit Ihren Teilnehmern.

### Anwendungsfall

* Administratoren und Autoren müssen Teilnehmer per E-Mail benachrichtigen, ohne Manager zu benachrichtigen (z. B. Teilnehmerregistrierungen).
* Die Option, E-Mails für eine bestimmte Rolle gesammelt zu aktivieren oder zu deaktivieren (z. B. alle E-Mails an Manager zu deaktivieren).

### Bestehender Arbeitsablauf

Wenn die Absicht darin besteht, E-Mails an Teilnehmer, aber nicht an Manager zu senden (z. B. Kursregistrierung), sendet die aktuelle Vorlage E-Mails an alle Rollen.

### Neue Funktionen

* Rollenbasierte Umschalter auf der E-Mail-Vorlagen-Benutzeroberfläche.
* Massenaktivierung/Deaktivierung für eine bestimmte Rolle.
* Sichtbarkeit in Rollen pro Vorlage.

Weitere Informationen finden Sie in diesem [Artikel](/help/migrated/administrators/feature-summary/email-templates.md#enable-or-disable-email-at-a-role-level).

## Verbesserte Versionskontrolle der Inhalte für Teilnehmer, die einen Kurs abgeschlossen haben

### Übersicht

Wenn das Inhaltsmodul eines abgeschlossenen Kurses auf eine neuere Version aktualisiert wurde, erhielten Teilnehmer, die den Kurs bereits abgeschlossen hatten, immer noch die aktualisierte Modulversion im Hintergrund. Dies führte zu unerwartetem Verhalten, wenn versucht wurde, den Kurs erneut aufzurufen, da der aktualisierte Inhalt nicht für sie bestimmt war.

### Bestehendes Verhalten

Wenn Autoren den Kursinhalt auf eine neue Version aktualisiert haben und ihn nur auf Teilnehmer anwenden, die den Kurs noch nicht gestartet haben, hat Adobe Learning Manager die Modulversion für Teilnehmer, die ihn bereits abgeschlossen haben, trotzdem aktualisiert. Daher konnten diese Teilnehmer nicht wie erwartet auf den ursprünglichen Inhalt zugreifen.

Diese Verbesserung stellt sicher, dass Teilnehmer, die den Kurs bereits abgeschlossen haben, ununterbrochenen Zugriff auf die Originalversion behalten, wenn ein Kursmodul aktualisiert und so eingestellt wird, dass es nur für Teilnehmer gilt, die noch nicht angefangen haben.

### Was hat sich verändert

Adobe Learning Manager bietet Autoren jetzt klarere Optionen zur Verwaltung von Inhaltsaktualisierungen. Autoren können den Inhalt aktualisieren, der bereits in einem Kurs verfügbar ist. Wenn eine neue Version hinzugefügt wird, wird die Versionsnummer neben dem Inhalt angezeigt.

Wenn ein Administrator einen Kurs besucht, der aktualisierte Inhalte enthält, wird ihm die Schaltfläche Aktualisieren neben der neuen Version angezeigt. Administratoren sehen auch klare Aktualisierungsoptionen, um auszuwählen, wie die neue Inhaltsversion auf die Teilnehmer angewendet wird.

| Teilnehmerstatus | Jetzt aktualisieren | Eventuell aktualisieren | Update nicht gestartet |
|---|---|---|---|
| Nicht registriert | V2 | V2 | V2 |
| Noch nicht begonnen | V2 | V2 | V2 |
| Wird ausgeführt | V2 * | V1 → V2 * | V1 |
| Abgeschlossen | V2 * | V2 * | V1 (beibehalten) |

(*) Gibt an, dass das Modul zurückgesetzt wird, wenn die Version aktualisiert wird.

Mit &quot;Update nicht gestartet&quot; sehen Teilnehmer, die den Kurs bereits abgeschlossen haben, weiterhin die ursprüngliche Inhaltsversion (V1). Dies verhindert unerwartete Wiedergabeprobleme und stellt eine konsistente Erfahrung für Teilnehmer sicher, die abgeschlossene Kurse erneut aufrufen.

### Optionen für Inhaltsaktualisierungen

Wenn ein Administrator auf **[!UICONTROL Update]** klickt, kann er aus den folgenden Optionen auswählen:

* **[!UICONTROL Alle Teilnehmer jetzt aktualisieren]**: Wenden Sie die Inhaltsaktualisierung sofort für alle Teilnehmer an. Nicht gestartet, In Bearbeitung und Abgeschlossen Teilnehmer wechseln sofort zur neuen Version.
* **[!UICONTROL Letztendlich alle Teilnehmer aktualisieren]**: Wenden Sie das Update für alle Teilnehmer in Phasen an. Nicht gestartet und Abgeschlossen Teilnehmer erhalten jetzt die neue Version. In Bearbeitung befindliche Teilnehmer erhalten das Update, nachdem sie die aktuelle Version abgeschlossen haben.
* **[!UICONTROL Nur nicht gestartete Teilnehmer aktualisieren]**: Wenden Sie das Update nur auf Teilnehmer an, die den Kurs noch nicht gestartet haben. In Bearbeitung und Abgeschlossene Teilnehmer bleiben bei der ursprünglichen Version.

### Änderungen in der Benutzeroberfläche

| Altes Etikett | Neue Option |
|---|---|
| Inhaltsaktualisierung auf alle Teilnehmer anwenden | Alle Teilnehmer jetzt aktualisieren:Apply Inhaltsupdate für alle Teilnehmer |
| Aktualisierung auf Teilnehmer anwenden, die noch nicht gestartet wurden | Nur nicht gestartete Teilnehmer aktualisieren: Inhaltsaktualisierung nur für nicht angefangene Teilnehmer anwenden |
| In Bearbeitung befindliche Teilnehmer erhalten nach Abschluss eine Aktualisierung | Aktualisieren Sie gegebenenfalls alle Teilnehmer: Letztendlich Inhaltsaktualisierungen für alle Teilnehmer anwenden |

<!--
![](assets/version-control-options.png)
_Content update options_
-->

Weitere Informationen zur Inhaltsbibliothek finden Sie in diesem [Artikel](/help/migrated/authors/feature-summary/content-library.md#content-version-control-for-learners-who-have-completed-a-course).

## Verbesserungen beim Fluidic Player

Diese Version bietet einen aktualisierten Fluidic Player in Adobe Learning Manager mit einem modernen Look und einem intuitiveren Lernerlebnis. Der aktualisierte Player bietet eine übersichtlichere Oberfläche, verbesserte Navigationssteuerungen und ein konsistentes Design auf Desktop- und Mobilgeräten. Die Teilnehmer können auf Inhalte in jedem Bildschirmmodus, einschließlich Hochformat, Querformat, Vollbild oder Standardansicht, zugreifen und damit interagieren.

* **Aktualisierte Fluidic Player-Skin**: Modernisierter Look mit aktualisierten UI-Elementen.
* **Verbesserte Navigationssteuerelemente**: Rufen Sie eine reibungslosere und intuitivere Navigation für ein besseres Lernerlebnis auf.
* **Optimiertes Design**: Das verbesserte Erscheinungsbild und die verbesserte Benutzerfreundlichkeit auf Desktop- und Mobilgeräten unterstützt die Modi Hochformat, Querformat, Vollbild und Standardbildschirm.

Alle Teilnehmer, die über Adobe Learning Manager auf Inhalte zugreifen, unabhängig davon, ob sie das native oder das Headless-Erlebnis nutzen, werden automatisch diese neuen Verbesserungen an der Benutzeroberfläche und der Navigation sehen. Aufgrund des aktualisierten Layouts und der aktualisierten Steuerelemente kann es zu geringfügigen Änderungen bei der Interaktion mit dem Player kommen.

>[!NOTE]
>
>Diese Verbesserung ist nur für statische Inhalte verfügbar.

Weitere Informationen zum Fluidic Player finden Sie in diesem [Artikel](/help/migrated/learners/feature-summary/fluidic-player.md).

## In dieser Version behobener Fehler

* Es wurde ein Problem behoben, durch das Teilnehmer, die einen Kurs abgeschlossen hatten, einen weißen Bildschirm sahen, wenn sie ihn erneut besuchten, nachdem das Inhaltsmodul auf eine neue Version aktualisiert wurde.

Weitere Informationen zu bevorstehenden Änderungen an Adobe Learning Manager finden Sie in diesem [Artikel](https://experienceleague.adobe.com/de/docs/learning-manager/using/introduction/upcoming-changes-in-adobe-learning-manager).

+++

+++Update 10: Adobe Learning Manager Version vom Mai 2025

**Freigabedatum**: 10. Mai 2025

## Neue Funktionen in dieser Version

Unter [Neue Funktionen in Adobe Learning Manager](/help/migrated/whats-new-may-2025.md) finden Sie weitere Informationen.
+++

+++Update 99 Die Adobe Learning Manager-Version vom Februar 2025

## Benutzeroberflächensprache über SAML einrichten

Adobe Learning Manager (ALM) akzeptiert jetzt ein SAML-Attribut für die Sprache. Dieses Attribut wird dann der Benutzeroberfläche und den Spracheinstellungen des Inhalts zugeordnet, um eine reibungslose Interaktion mit dem LMS in der gewünschten Sprache zu gewährleisten. Die Konfiguration dieser Spracheinstellungen wird über die Plattform Identity and Access Management (IAM) verwaltet und verwendet SAML für Single-Sign-on (SSO). Dies unterstützt sowohl vom Service Provider (SP) initiierte als auch vom Identity Provider (IdP) initiierte Anmeldungen, sodass Benutzer die Oberfläche und den Inhalt in der gewünschten Sprache sehen können.

Weitere Informationen finden Sie in diesem [Artikel](/help/migrated/administrators/feature-summary/set-up-interface-language-through-saml.md).

## Verbesserungen bei Migrations-APIs

Bisher wurde in Aktivitätsmodulen mit externen Links, die mithilfe von APIs (`GET /bulkimport/cansync` und `POST /bulkimport/startrun`) migriert wurden, die Option **[!UICONTROL Als abgeschlossen markieren]** für Teilnehmer nach dem Zugriff auf den Link nicht angezeigt. Dieses Problem wurde behoben. Jetzt zeigen Aktivitätsmodule mit externen Links, die über APIs migriert wurden, die Option **[!UICONTROL Als abgeschlossen markieren]** für Teilnehmer korrekt an.

## Sortierfunktion in der Teilnehmer-App

Die Sortierfunktion in der Teilnehmer-App bietet personalisierte Kursempfehlungen basierend auf Inhalt und Sprache der Benutzeroberfläche. &#x200B; Diese Verbesserung vereinfacht es Teilnehmern, Kurse in ihrer bevorzugten Sprache zu finden und intelligentere Sortieroptionen zu verwenden.

Weitere Informationen finden Sie in diesem [Artikel](/help/migrated/learners/feature-summary/catalogs.md#sorting-functionality-in-the-learner-app).

+++

+++Update 98: Die Adobe Learning Manager Version vom November 2024

**Freigabedatum**: 16. November 2024

## Neue Funktionen in dieser Version

Unter [Neue Funktionen in Adobe Learning Manager](/help/migrated/whats-new-nov-24.md) finden Sie weitere Informationen.
+++

+++Update 97: Die Adobe Learning Manager Version vom Juli 2024

**Freigabedatum:** 13. Juli 2024

## Neue Funktionen in dieser Version

Unter [Neue Funktionen in Adobe Learning Manager](/help/migrated/whats-new-july-2024.md) finden Sie weitere Informationen.
+++

+++Update 96: Adobe Learning Manager Version März 2024

**Freigabedatum:** 16. März 2024

## Neue Funktionen in dieser Version

Unter [Neue Funktionen in Adobe Learning Manager](/help/migrated/whats-new-march-2024.md) finden Sie weitere Informationen.
+++

+++Update 95: Die Version November 2023 von Adobe Learning Manager

**Freigabedatum:** 18. November 2023

## Neue Funktionen in dieser Version

Unter [Neue Funktionen in Adobe Learning Manager](/help/migrated/whats-new-november-2023.md) finden Sie weitere Informationen.
+++

+++Update 94

**Freigabedatum:** 23. August 2023

## Was ist neu in diesem Update?

* Wählen Sie das Zahnrad-Symbol des Players, um die Qualität des Videos zu ändern.
* Ändern Sie die Qualität und Geschwindigkeit eines Videos in sozialen Medien.
+++

+++Update 93: Die Adobe Learning Manager Version vom Juli 2023

**Freigabedatum:** 10. Juli 2023

Neue Funktionen in dieser Version

### Verbesserte Empfehlungen

Adobe Learning Manager hat ein neues und überarbeitetes Empfehlungssystem für Kurse eingeführt. Diese Empfehlungsfunktion nutzt KI-Algorithmen und Nutzerinteressen wie Produkte, Rollen und Stufen, um personalisierte Inhaltsempfehlungen bereitzustellen.

### Mehrfacheinschreibung

In dieser Version von Adobe Learning Manager führen wir eine Mehrfachregistrierung für Teilnehmende ein, die Teilnehmenden ermöglicht, sich in mehr als einer Instanz eines Kurses in einem oder verschiedenen Zeiträumen zu registrieren.

### Verfall der ExaVault-Verbindung

Diese Version von Adobe Learning Manager enthält einen neuen Connector, der das SFTP-Protokoll der AWS Transfer-Familie verwendet.

Weitere Informationen finden Sie unter [Neue Funktionen in der Version Juli 2023 von Adobe Learning Manager](/help/migrated/whats-new-2023-july.md).
+++

+++Update: 92

**Freigabedatum:** 23. Juni 2023

**In diesem Update behobene Fehler**

* Nach Abschluss eines Moduls wird die Grade-API nicht automatisch ausgelöst, was dazu führt, dass das grüne Häkchen nicht wie erwartet auf der Benutzeroberfläche angezeigt wird.
* Nach Abschluss einiger Module in einem Lernpfad oder einer Zertifizierung wird das grüne Häkchen, das auf einen erfolgreichen Abschluss hinweist, nicht wie erwartet angezeigt.
* Adobe Learning Manager wird nach dem Hochladen einer Benutzer-CSV mit falschen Feldern nicht wie erwartet gestartet.
* In der Warnmeldung zur Kontaktaufnahme mit dem Administrator werden auch andere E-Mail-Adressen angezeigt.
* Alle Abzeichen, die ein Teilnehmer erworben hat, werden nicht in der Antwort angezeigt.
* Bei der Benutzerregistrierung muss ein Benutzername mit &quot; &quot; akzeptiert werden.

#### Player

* Es wurde ein Menü zur Auswahl der Bildschirmauflösung bei der Wiedergabe eines Videos hinzugefügt.
+++

+++Update 91

**Freigabedatum:** 1. Juni 2023

### Connectors

* Der Adobe Connect-Connector benötigt APIs zum Senden von CSRF-Token. Weitere Informationen finden Sie unter Verbessern der Kontosicherheit für Adobe Connect.

### Zeichenfolgenänderung

* Wir haben die Zeichenfolge „Bewerten Sie diese Schulung“ basierend auf der Schulung, die ein(e) Teilnehmer(in) absolviert, in „Bewerten Sie diesen Kurs“, „Bewerten Sie diesen Lernpfad“ oder „Bewerten Sie diese Zertifizierung “ umbenannt. Je nach Schulungstyp sieht ein Teilnehmer die Zeichenfolge entsprechend.

### In diesem Update behobene Fehler

* In der Beschreibung der mobilen Adobe Learning Manager-App des Play Store steht fälschlicherweise, dass ein Teilnehmer einen Kurs offline absolvieren kann.
* Bei der Migration von Inhalten (module_version.csv und course_module.csv) von LinkedIn zu Adobe Learning Manager sind Probleme aufgetreten.
* Wenn ein Konto inaktiv ist und vor mehr als drei Jahren erstellt wurde, werden alle Benutzer des Kontos DSGVO-gelöscht, unabhängig vom Status der Benutzer.
* Wenn Sie in der Kursleiter(innen)-App das Limit für die Warteliste in einer Sitzung auf null setzen und die Sitzung speichern, wird in der Benutzeroberfläche fälschlicherweise „Nicht zutreffend“ anstelle von null angezeigt.
* Beim Generieren von Teilnehmertranskripts für den Power BI-Connector zeigt die Spalte „Schulung“ oder “Moduldauer (Minuten)“ für bestimmte Klassenzimmer- oder VC-Module Nullwerte an.
* Nachdem Sie einen Kurs für Teilnehmende in einer Instanz oder mehreren Instanzen als abgeschlossen markiert haben, wird die Markierung „Abgeschlossen“ auf alle Teilnehmenden im Kurs angewandt, nicht nur die Teilnehmenden in der aktuellen Instanz oder den aktuellen Instanzen.
+++

+++Update 90

**Freigabedatum:** 04. April 2023

### In diesem Update behobene Fehler

Die SAML-Anmeldung schlägt fehl, wenn die SSO-Anmelde-URL die Entity_id enthält.
+++

+++Update 89: Adobe Learning Manager Version März 2023

**Freigabedatum:** 1. April 2023

### Was ist neu in diesem Update?

**Verbesserungen an der ILT-Schulung (Instructor Led Training)**

Mehrere Verbesserungen wurden an der ILT-Schulung (Instructor-Led Training) vorgenommen. Zu den wichtigsten Verbesserungen gehören die Möglichkeit, Klassenzimmersitzungen basierend auf dem Standort zu filtern, die Möglichkeit, Instanzen zu wechseln (VILT), ohne den Fortschritt zu verlieren, ein neuer &quot;Planungsassistent&quot; zum Verwalten von Konflikten bei der Buchung von Kursleitern und Klassenzimmern, die Möglichkeit, &quot;Kenntnisse&quot; an Kursleiter anzuhängen und &quot;Kursleiter&quot; basierend auf den Kenntnissen auszuwählen.

**Verbesserungen an der Beobachtungs-Checkliste**:

Autoren können jetzt &quot;Manager&quot; und &quot;Store Manager&quot; als Beobachter für Checklisten auswählen. Manager(innen) können die Checklisten in der Manager-Benutzeroberfläche anzeigen und abschließen, ohne zur Kursleiter(innen)-Rolle wechseln zu müssen. Eine Benachrichtigung wird an Manager(innen) gesendet, wenn ihnen eine Checkliste zugewiesen wurde.

**QR-Codes für Learning Manager mit einer beliebigen App/Smartphone-Kamera scannen**

Teilnehmer können jetzt jede QR-Code-Scan-App oder ihre Smartphone-Kamera verwenden, um vom Learning Manager generierte QR-Codes auf Kursanmeldung, Abschluss und mehr zu scannen.

**Berichterstellungsverbesserungen**

Ein neuer Bericht zur Auslastung von Kursleitern, ein Bericht zu Schulungsüberarbeitungen, ein Bericht zu Arbeitshilfen und andere Berichterstattungsverbesserungen.

**Unterstützung für Hybrid-Sitzungen**

Adobe Learning Manager unterstützt jetzt die Möglichkeit, &quot;hybride&quot; ILT-Sitzungen (Instructor Led Training) zu erstellen. Virtuelle ILT-Sitzungen können mit optionalen Standortinformationen erstellt werden, sodass Teilnehmende die Sitzung auch persönlich besuchen können, wenn sie vor Ort sind.

**Bessere Fortschrittsverfolgung für Klassenzimmer und virtuelles ILT**

Klassenzimmer- und virtuelle ILT-Module bieten jetzt die Möglichkeit, den Quizstatus eines Teilnehmers (Bestanden oder Nicht bestanden) zusammen mit dem Teilnahmestatus zu melden. Daher können sowohl die Anwesenheit als auch der Quizerfolg berücksichtigt werden, um den Fortschritt Teilnehmender zu bestimmen.

**Adobe Learning Manager-App für Microsoft Teams**

Die neue Adobe Learning Manager-App für Microsoft Teams soll das Lernen im Arbeitsfluss fördern und das soziale Lernen steigern. Teilnehmende können auf der Microsoft Teams-Plattform auf die Lerninhalte zugreifen, ohne zu einem Browser wechseln zu müssen. Wenden Sie sich an Ihren CSAM, um die Betaversion der Adobe Learning Manager-App für MS Teams zu erhalten.

### In diesem Update behobene Fehler

**Kurs**

* Benutzerdefinierte Autor(inn)en können keine Vorschau eines Moduls anzeigen, wenn sich der Kurs im Status „UNDER_CONSTRUCTION“ befindet. Die Antwort zeigt Fehler 404 an.
* Der Kurstitel auf der Kurs-/Add-Seite einer Autoren-App läuft über, wenn der Kurstitel bestimmte Zeichenbeschränkungen überschreitet.

**Autor**

* In der Autoren-App überschreitet der Titel des Kurses (sofern er lang ist) beim Erstellen eines Kurses die Seitenbegrenzungen.
* Manchmal wird ein Kurs hinzugefügt, obwohl kein(e) Autor(in) ausgewählt ist.

**Dashboard-Berichte**

* QuickInfos werden in Ordnung angezeigt, wenn die Benutzeroberflächensprache Englisch ist, aber es wird ein Konsolenfehler ausgegeben, wenn die Benutzeroberflächensprache unterschiedlich ist.
* Benennen Sie &quot;Erforderlich&quot; im Teilnehmer-Dashboard in &quot;Erforderlich&quot; um.

**Kursleiter-App**

* Das Zeitformat in der Kursleiter-App ist nicht mit den anderen Apps konsistent.

**Social**

* Bei bestimmten Arten von Beiträgen wird das soziale Board nach dem Posten nicht wie erwartet geöffnet.

**Administration**

* Benutzende mit einer benutzerdefinierten Rolle können bei der Vorschau eines Kurses keine Ressourcen herunterladen.

**E-Mail-Vorlagen**

* Wenn Teilnehmende die Registrierung für ein Lernprogramm widerrufen, das einen Klassenzimmer-/VC-Kurs enthält, erhalten sie keine Stornierungs-E-Mail.

**Arbeitshilfen**

* Der Name des Kurses wird im Widget &quot;Arbeitshilfe&quot; nicht angezeigt.

**Veröffentlichen**

* Die in Adobe Captivate hinzugefügte Modulbeschreibung wird in Learning Manager nicht angezeigt, wenn das Modul in ALM veröffentlicht wird.

**Aktive Felder**

* Wenn eine CSV-Datei mit einer großen Anzahl von Datensätzen verarbeitet wird, dauert es sehr lange. Wenn sich währenddessen ein Benutzer anmeldet und einen Wert für eines der Attribute eingibt, kann eine neue Benutzergruppe erstellt werden, die zu CSV-Fehlern führen kann. Um dies zu beheben, wenn der CSV-Import ausgeführt wird, wird die Popup-Meldung &quot;Attribut für aktive Felder&quot; deaktiviert und erneut aktiviert, sobald der CSV-Upload abgeschlossen ist.
* Wenn die Spalte in der CSV-Datei &quot;Benutzer&quot; denselben Namen wie das aktive Feld für externe Benutzer hat, schlägt der CSV-Upload fehl.

**API-bezogene Fehlerbehebungen**

* In der learningObjects-Antwort fehlt das Lesezeichenattribut.
* Beim Generieren eines OAuth-Aktualisierungstokens für gelöschte Benutzende wird ein Zugriffseintrag erstellt.
* Die LO-API gibt ein falsches loFormat zurück, da Vorbereitungsmodule für die Berechnung des Kurstyps zusammen mit dem Kerninhalt in Betracht gezogen wurden.

**Bekannte Probleme in diesem Update**

* Die Schaltfläche &quot;Freigeben&quot; im Teilnehmerkatalog funktioniert im Safaribrowser, in der Mobile App und in der iPad MS Teams-App nicht wie erwartet.
* Benachrichtigungen werden nicht auf der Registerkarte „Aktivität“ angezeigt, wenn die App auf anderen Computern entfernt wurde.
Wenn Sie auf iPhone 14 auf die Benachrichtigungen auf der Registerkarte „Aktivität“ der App klicken, passiert nichts.
* In der MS Teams-App zeigen die Learning Manager-Benachrichtigungen (abgeschlossen, registriert, Frist und überfällig) den Status und den Namen des Kurses nicht auf der Registerkarte „Aktivität“ an.
* Wenn Integrationsadministrator(inn)en die MS Teams-App nicht genehmigen, wird ein Popup mit XML-Inhalt angezeigt.
* Die Benutzeroberflächensprache in der Adobe Learning Manager-App in MS Teams ändert sich manchmal nicht wie erwartet, wenn die Sprache geändert wird.
* Sie können nicht mit der ersten Benachrichtigung interagieren, wenn der Fokus auf dem iFrame liegt (Registerkarten &quot;Startseite&quot; und &quot;Katalog&quot;).

**Einschränkungen der mobilen Adobe Learning Manager-App**

* Anzeigen von Offline-Inhalten.
* Raster-/Listenansicht auf der Seite &quot;Katalog/Meine Lernprogramme&quot;.
* Mehrere Versuche, einen Kurs zu belegen.
* Registrierungsfrist für eine Kurskarte.
* Auf iOS-Geräten werden Push-Benachrichtigungen nicht angezeigt, wenn sich die App im Vordergrund befindet.
* Deep-Links in Push-Benachrichtigungen leiten nicht zur gewünschten Landingpage weiter.
* Wenn Sie auf die Schaltfläche &quot;Interesse registrieren&quot; klicken, werden Sie zum Internet weitergeleitet.
* Beim Antworten oder Kommentieren in Social Learning können Sie keine Datei anhängen.
* Sie können sich nicht bei LinkedIn Learning anmelden.
+++

+++Update 88

**Freigabedatum:** 7. März 2023

### Leistungsverbesserungen in dieser Version

Wenn eine Massenregistrierung von Teilnehmenden durchgeführt wird, wird nicht für alle Teilnehmenden eine Protokolldatei generiert.
Wir haben die Verarbeitung von Lernplänen für große Konten optimiert. Dadurch werden Suchprobleme und Verzögerungen vermieden.
+++

+++Update 87

**Freigabedatum:** 1. März 2023

## In diesem Update behobene Fehler

* Ein Teilnehmer erhält die E-Mail zum Abbruch der Sitzung nicht, wenn das CR/VC-Modul aus dem registrierten Kurs entfernt wird.
* Ändern Sie GetNotificationData von GET in POST. Die ursprüngliche Implementierung hat den Fehler **IllegalArgumentException: Der Anforderungsheader ist zu groß**, was zu Fehlbenachrichtigungen geführt hat.
+++

+++Update: 86

**Freigabedatum:** 17. Februar 2023

### In dieser Version behobener Fehler

In der Teilnehmenden-App tritt bei der Suche nach Benutzern und Benutzergruppen aufgrund einiger Probleme mit den Gebietsschemaeinstellungen ein Fehler auf.
+++

+++Update 85

**Freigabedatum:** 13. Februar 2023

### Änderungen in diesem Update

Unterstützung für vierbuchstabigen Sprachcode beim Filterung von Sprachen in GET learningManagerapi/v2/learningObjects hinzugefügt.

### In diesem Update behobene Fehler

Bei einigen Gebietsschemas gibt die Suche falsche Ergebnisse zurück.
Die Kurs-Metadaten werden überschrieben, wenn der Kurs mehrere Varianten desselben Gebietsschemas enthält.
+++

+++Update 84

**Freigabedatum:** 2. Februar 2023

### Änderungen in diesem Update

**Bericht über Arbeitshilfe**

Dieses Update enthält einen neuen Bericht zu Arbeitshilfen, der alle Arbeitshilfen im Konto auflistet.

**Versionskontrolle**

Wir haben beim Hinzufügen der Ressourcen beim Erstellen eines Kurses eine Versionskontrolle für Ressourcen hinzugefügt.

**Bericht für Versuche**

Sie können einen Bericht zu allen erneuten Versuchen und Besuchen von Teilnehmenden für jede Schulung anzeigen.

**API zum Zurücksetzen des Moduls**

Ein Administrator kann jetzt ein Modul mithilfe der API zur Modulzurücksetzung zurücksetzen. Weitere Informationen finden Sie in der [Adobe Learning Manager-API-Referenz](https://captivateprime.adobe.com/docs/primeapi/v2/).

**E-Mail-Vorlage**

Bei einigen E-Mail-Vorlagen können Sie der Vorlage jetzt eine Voraussetzung hinzufügen.

**Weitere Änderungen**

* Sie können einen vom Manager genehmigten Kurs als Voraussetzung hinzufügen.
* Leistungsverbesserung beim Aktualisieren des Dashboards für die Lernzusammenfassung.
* E-Mail-IDs und Konto-IDs werden vor dem Senden eines Unzustellbarkeitsberichts überprüft.

### IN DIESEM UPDATE BEHOBENE FEHLER

* Doppelte Autorennamen werden auf der Seite “Kursübersicht“ angezeigt.
* Ein Hyperlink auf der Seite zur Kontoerstellung führte zu Fehler 404.
* Das tschechische Gebietsschema wurde in den Player-Einstellungen nicht wie erwartet dargestellt.
* In einigen Fällen werden Kenntnisse für Teilnehmer, die gerade bearbeitet werden und noch nicht angefangen haben, als nicht definiert angezeigt.
* Die über mehrere Tage aufgewendete Zeit zeigt die unterschiedliche Zeit, die in den Teilnehmertranskript- und Registrierungsberichten verbracht wurde.
* Die Schaltfläche Zurück reagiert nicht für Administrator- und Manager-Profile in Kurs > L2 Quizpunktzahl > Registerkarte &quot;Nach Frage&quot; bzw. Anwesenheit und Punktzahl .
* Bei einigen Gebietsschemas fehlt in einer E-Mail-Vorlage der Inhalt im E-Mail-Text und die Sprachübersetzung in der Vorlage ist nicht konsistent.
+++

+++Update 83

**Freigabedatum:** 18. Januar 2023

### Änderungen in diesem Update

**Neue Spalte**

Die neue Spalte **unenrollmentAllowed** wird zu &quot;course.xlsx&quot; hinzugefügt. Laden Sie die Datei aus diesem Handbuch herunter.

**LinkedIn Learning-Verbindung**

Für den LinkedIn Learning-Connector gibt es ein neues Kontrollkästchen auf der Seite „Filter“, über das Teilnehmende die Registrierung widerrufen können. Weitere Informationen finden Sie unter [LinkedIn Learning Verbindung](/help/migrated/integration-admin/feature-summary/connectors.md).

### In diesem Update behobene Fehler

* Wenn Sie den Mauszeiger über die Balkendiagramme bewegen, wird die QuickInfo für den Dashboard-Bericht wie erwartet angezeigt.
* In Berichten unter Benutzeraktivität zeigt der Bericht Zeitaufwand zum Lernen falsche Daten für tägliche/monatliche Daten an.
* In einigen Fällen werden im Diagramm mit der Quizpunktzahl falsche Werte angezeigt.
* In einem Kurs mit SCORM-Inhalten, für den mehrere Versuche festgelegt sind, ist die Schaltfläche “Erneut aufrufen“ deaktiviert, wenn ein Teilnehmer versucht, den Kurs zu absolvieren.
* In einigen Fällen wird die E-Mail zugestellt, nachdem ein Teilnehmer sich für einen Kurs registriert und ein E-Mail-Überwachungsprotokoll heruntergeladen hat, aber sie wird nicht im Protokoll angezeigt.
* Die Kalendereinladung für einen Kursleiter muss den Textlehrer in das Thema aufnehmen.
* Das Symbol für die Schulungskarte wird nicht in den Empfehlungen für verwandte Kurse und Lernpfadkarten auf der Kursübersichtsseite angezeigt.
* Fügen Sie auf der Teilnehmer-Startseite den Abschnitt Gespeichert von mir hinzu.
* Bei bestimmten Konten wird ein Benutzer zur SSO-Anmeldung für ein Konto aufgefordert, für das eine Adobe-ID erforderlich ist.
* In Zeitzonen mit Sommerzeit wird das Feld „start_time“ auf der Grundlage der aktuellen Zeitdifferenz berechnet, nicht basierend auf der Zeitdifferenz des tatsächlichen Startdatums und der aktuellen Startzeit. Dies führte zu Einladungen mit falschen Zeiten.
* Wenn eine Zertifizierung erneut erfolgt, wird eine Kopie der zugrunde liegenden Kurse intern in der Datenbank erstellt. Diese Kurse erscheinen dann auf der Suche, entgegen dem erwarteten Verhalten.
* Wenn beim Hochladen einer CSV ein Fehler auftritt, erhalten Sie keine E-Mail-Benachrichtigung.
* Wenn die Namen der Aktiv-Felder lang sind, werden die Namen ausgeblendet, wenn sie gezogen und abgelegt werden. Im Anschluss daran funktioniert die Schaltfläche Speichern ebenfalls nicht wie erwartet.
* Ein Sitzungsbericht wird nicht über die Anwesenheits- und Bewertungsseite eines Kurses exportiert, wenn die Aktivitätsbewertungstabelle des ersten Benutzers im Bericht einen Eintrag mit dem Kommentar Null enthält.
* Wenn Sie die Abzeichen mit dem Administratorkonto abrufen, können Sie die Liste in erwarteter Sortierung erhalten. Wenn Sie jedoch dasselbe für einen Teilnehmer ausführen, werden die Ergebnisse nicht sortiert.
* Wenn Sie einen Kurs aus Ihren Suchergebnissen auswählen und dann versuchen, mithilfe der Schaltfläche &quot;Zurück&quot; zu den Suchergebnissen zurückzukehren, werden die Suchergebnisse ausgeblendet.
* Nicht alle Benutzer werden einer Benutzergruppe in einer Sitzung als Kursleiter hinzugefügt.
* Vorlagen, in denen mehrere Benutzervorlagen enthalten sind, deren Betreff mit einigen Werten überschrieben wird.
+++

+++Update 82

**Freigabedatum:** 15. Dezember 2022

* Die GET LO-API enthält jetzt Preisinformationen, sofern verfügbar.
* Die neue Spalte Abgeschlossen von wird den LT-Berichten hinzugefügt. Dadurch kann der Administrator die Abschlussquelle eines LO identifizieren.
* Wir haben ein neues ILT-Modul hinzugefügt, das den Status „Bestanden/Nicht bestanden“ von Teilnehmern zusammen mit der Anwesenheit aufzeichnen kann. Kursleiter können einen Teilnehmer jetzt mit der Option “Teilgenommen und bestanden“ oder “Teilgenommen und nicht bestanden“ markieren.
* Ein Administrator kann jetzt von den Teilnehmern Abschluss und Bestehen verlangen, bevor sie das nächste Modul/den nächsten Kurs absolvieren. Dies gilt für Voraussetzungen, bestellte Kurse und LPs.

**Fehlerbehebungen**

* Probleme mit immersiven Mobilgeräte-Benutzeroberflächen in Bahasa-Sprache auf der Seitenleiste und Fußzeile.
* Korrekturen für immersive Ansichten im Zusammenhang mit der Modulvorschau.
* Eine Kurssuche nach Administrator und Autor gibt Ergebnisse in einem anderen als dem eingegebenen Gebietsschema zurück.
* Änderungen an Willkommens-E-Mail-Vorlagen wurden nach der Bearbeitung nicht gespeichert.
* Benutzer mit unterschiedlichen E-Mail-IDs und Adobe-IDs konnten sich nicht bei der mobilen App anmelden.
* Benutzer wurden während der Teilnahme an Zoom-/BJ VC-Sitzungen falsch identifiziert.
+++

+++Update 81 - Version von Adobe Learning Manager von November 2022

**Freigabedatum:** 05. November 2022

**Hinweis:** Mit dieser Version von Adobe Learning Manager können Benutzer mit inaktiven Konten nicht mehr über Unterdomänen auf ihre Konten zugreifen. Der Zugriff auf die Konten erfolgt über die Konto-ID oder über die Seite acapindex.html und die Eingabe der E-Mail-ID.

### Neue Funktionen in dieser Version

Die Version November 2022 von Adobe Learning Manager umfasst Folgendes:

* Konfiguration mehrerer SSO-Methoden
* Unterstützung für die Funktion ohne Anmeldung
* Verbesserungen der Schulungsübersichtsseite
* Player-Anpassung
* Annehmen der Identität eines Teilnehmers und Managers

**Hinweis:** Mit der Adobe Learning Manager-Version vom November 2022 verwirft Zoom die [JWT-Authentifizierung bis Juni 2023](https://marketplace.zoom.us/docs/guides/auth/jwt/). Dementsprechend funktioniert der Zoom-Connector mit JWT noch bis zum erwähnten Datum, aber wir empfehlen Benutzern die Erstellung einer Server-zu-Server-OAuth-App, um die Funktionalität in ihrem Konto zu ersetzen. Alle neuen Verbindungen haben standardmäßig eine Zoom-OAuth-Authentifizierung.

### In diesem Update behobene Fehler

* Wenn Sie als Teilnehmer versuchen, auf Mobilgeräten auf ein Lernprogramm mit mehr als 10 Kursen zuzugreifen, wird eine Fehlermeldung angezeigt.
* Wenn ein Kurs eine Erinnerung so festgelegt hat, dass sie n Tage nach Ablauf der Frist gesendet wird, wird die E-Mail wie erwartet nach n Tagen gesendet, aber die Anzahl der Tage, um die die Frist versäumt wurde, ist n-1 anstelle von n.
* Ein Video wird nicht im Player geladen, wenn L1-Feedback für den Kurs in der Teilnehmer-App aktiviert ist und der Benutzer nur eine Teilnehmerrolle hat.
* In einer E-Mail mit einer Abschlusserinnerung wird die Zeit in der Zeitzone des Benutzers nicht wie erwartet angezeigt.
* Teilnehmertranskripte, die über Dashboard-Berichte generiert werden, berücksichtigen die Filter nicht und zeigen mehr Informationen an als erforderlich.
* Sie können keinen Inhalt auswählen, bei dem die Sprache der Benutzeroberfläche nicht als Inhaltssprache hinzugefügt wurde.
* Bei der zweiten Selbstregistrierung für einen Kurs war die angezeigte URL falsch.
* Wenn ein Kursleiter aus einer VC-Sitzung entfernt wird, erhält er keine E-Mail, in der er über den Abbruch der Sitzung informiert wird.
* Der Text &quot;minute&quot; auf einer Kachel auf der Teilnehmerschulungsseite wird nicht wie erwartet ins Bahasa-Indonesische übersetzt.
* Das Kompatibilitäts-Dashboard zeigt falsche Daten für nicht kompatible Teilnehmer an.
* Beim Hinzufügen eines Berichts können Sie keine Kurse oder Kataloge auswählen, deren Benutzeroberflächensprache nicht die Inhaltssprache hinzugefügt wurde.
* Wir haben in dieser Version die folgenden Inhaltssprachen hinzugefügt:
  * Bulgarisch
  * Flämisch
  * Portugiesisch (Brasilien)

### Bekannte Probleme in diesem Update

* In einigen Fällen wird das Diagramm mit der Quizpunktzahl nicht wie erwartet angezeigt. Wenn Sie die Größe des Diagramms ändern, wird am Anfang ein leerer Bereich angezeigt. Außerdem werden nicht alle Fragen angezeigt, und zeitweise werden falsche Daten angezeigt.
+++

+++Update 80

**Freigabedatum:** 20. September 2022

* Probleme beim Anmelden in der mobilen App auf iOS wurden jetzt behoben.
* Es wurde ein Problem mit unzustellbaren E-Mails behoben.
* Kursleiter wurden fälschlicherweise benachrichtigt, bevor die Teilnehmer Einreichungen machten.
* Ein Kursleiter erhält eine E-Mail-Benachrichtigung, obwohl ein Teilnehmer keine Aktivität eingereicht hat.
* Nach dem Erstellen einer VC-Sitzung in MS Teams oder Adobe Connect erhalten die Kursleiter keine Sitzungseinladungen.
* Falscher Status in einem Lernpfad.
* Leistung der App wurde verbessert.
+++

+++Update 79

**Freigabedatum:** 18. August 2022

* Die Kalendereinladungsbestätigung für ILT-/VILT-Sitzungen funktioniert jetzt mit dem Google-Kalender.
* Ein Filialleiter kann jetzt Benachrichtigungen für darunter liegende Benutzer anzeigen, auch wenn sie als Personalleiter entfernt wurden.
* In einigen Fällen tritt bei der Kursregistrierung der Fehler 500 auf.
* In einigen Fällen können Sie eine virtuelle Kursinstanz für Teams nicht ändern.
* Administratoren und Kursleiter können Kommentare für Benutzer hinzufügen, die nicht an ILT-/VILT-Sitzungen teilgenommen haben.
* Leistungsverbesserungen beim Herunterladen umfangreicher Berichte.
* Wenn die E-Mail eines Benutzers mit einer Unzustellbarkeitsnachricht beantwortet wird, erhält der Administrator eine E-Mail-Benachrichtigung. Die E-Mail enthält einen Link. Beim Klicken auf den Link wird eine CSV-Datei mit der Liste der Benutzer heruntergeladen, deren E-Mails mit einer Unzustellbarkeitsnachricht beantwortet wurden. Der Administrator kann dann die erforderlichen Maßnahmen ergreifen.
  * Die E-Mail wird gesendet, wenn eine E-Mail unzustellbar ist.
  * Die E-Mail wird einmal täglich an alle Administratoren gesendet, die der Liste hinzugefügt werden.
  * Der Link läuft in sieben Tagen ab.
* Beim Versuch, ein bereits integriertes Adobe Connect-Konto in ein anderes Learning Manager-Konto zu integrieren, wird eine Fehlermeldung angezeigt.
+++

+++Update 78

**Freigabedatum:** 4. August 2022

### In diesem Update behobene Fehler

* Wenn Sie über einen Kurs verfügen, der ein Modul mit einer Vorschau enthält, und anschließend eine API zum Abrufen der Ressourcen aus dem Kurs verwenden, enthält die Antwort keine Daten von &quot;location&quot;, &quot;contentZipUrl&quot; und &quot;contentStructureInfoUrl&quot;.
* Falsche Antwort nach dem Senden einer XAPI-Anforderung aus einem Swagger-Dokument, bei dem der Domänenname LearningManager ist.
* In der /boards/{id}/posts API-Antwort wird die Eigenschaft &quot;post.attributes.myPoll&quot; als leeres Objekt angezeigt.
* In einigen Fällen ist die Schaltfläche &quot;In den Warenkorb&quot; für einen nicht angemeldeten Benutzer für einige Kurse oder Lernpfade deaktiviert.
* Falsche URL der Unterdomäne auf der Branding-Seite.
+++

+++Update 77

**Freigabedatum:** 24. Mai 2022

**In diesem Update behobene Probleme:**

* Neue Kurse berücksichtigen die Sequenz in der Salesforce-App nicht. Wenn Sie die Sequenz ändern, wird der Kurs nicht in der gewünschten Sequenz angezeigt.
* Nachdem Sie die Einstellungen auf der Classic-Startseite geändert und gespeichert haben, werden die Änderungen nicht wie erwartet gespeichert. Dies geschieht zeitweise.
* HTML-Code wird angezeigt, wenn Teilnehmer ihre Benachrichtigungen überprüfen, was sich nachteilig auf die Erfahrung auswirkt.
* Im Dashboard wird die verbrachte Lernzeit fälschlicherweise als null Stunden angezeigt.

## UPDATE: Adobe Learning Manager wird in Adobe Learning Manager umbenannt

Dies ist ein Update zu einer bevorstehenden Änderung und hilft Ihnen, sich darauf vorzubereiten.

**Adobe Learning Manager als Produkt wird im Juli 2022 in Adobe Learning Manager umbenannt**. Dies ist eine strategische Maßnahme, um die Ausrichtung des Produkts auf bestimmte geschäftliche Prioritäten genauer widerzuspiegeln.

Das Produktteam stellt mit allen erforderlichen Maßnahmen sicher, dass Ihre Nutzung der Plattform nicht beeinträchtigt wird. Sie können das Produkt weiterhin wie gewohnt verwenden. Den Administratoren der Plattform wird der neue Markenname im Juli möglicherweise in bestimmten Bildschirmen auffallen.

Als Teil dieser Änderung sind die Zugriffs-URLs für den Lern-Manager betroffen.

Wenn die Zugriffs-URL für Ihr Konto beispielsweise `https://learningmanager.adobe.com/XYZ` lautet, lautet die neue URL `https://learningmanager.adobe.com/XYZ`.

Alle vorhandenen URLs funktionieren weiterhin.

Wenden Sie sich zum Abschließen dieser Aktion an die IT-Abteilung Ihres Unternehmens. Weitere Informationen erhalten Sie unter `learningmanagersupport@adobe.com`.
+++

+++Update 76

**Freigabedatum:** 20. April 2022

* Korrekturen der Produktterminologien in einigen Dashboard-Berichten.
* Ein doppelter Schrägstrich (&#39;&#39;//&#39;&#39;) in der URL eines Endpunkts führte zu Validierungsfehlern.
* Nach dem Aktualisieren einer Seite werden in den Feldern für das prozentuale Absolvieren und die zuletzt besuchten Felder falsche Informationen angezeigt.
* Wir haben einige Änderungen an der Berechnung des Werts &#39;Zertifikat&#39; oder des &#39;Lernplans&#39; vorgenommen.
* Ein benutzerdefinierter Administrator konnte alle Benutzer als Kursleiter hinzufügen, obwohl er nur einen Benutzer hinzufügen durfte.
* Auf einer Abzeichen-PDF wurde ein falsches Abschlussdatum angezeigt.
+++

+++Update 75

**Freigabedatum:** 29. März 2022

* In einigen Konten findet der Benutzerimport nach dem Kopieren der Raw-CSV in den FTP-Speicherort nicht wie erwartet statt, und es werden mehrere Fehlerbenachrichtigungen angezeigt.
* In früheren Versionen von Learning Manager mussten Sie zum Konfigurieren eines Zoom-Connectors zunächst Exavault FTP für das Kopieren der CSV-Datei konfigurieren. In dieser Version wird der FTP-Connector nicht mehr für die CSV-Datei verwendet, daher müssen Sie FTP nicht zuerst konfigurieren.
+++

+++Update 74: Learning Manager AWS India-Instanz

**Freigabedatum:** 15. Februar 2022

### Übersicht

Eine [Instanz](https://learningmanagerapac.adobe.com/acapindex.html) von Learning Manager wird jetzt auf AWS in Mumbai (ap-south-1) gehostet. Für Kunden, die diese Indien-Instanz verwenden, werden die personenbezogenen Informationen (PII) des Benutzers und die Lerndatensätze des Benutzers nur in der Region Indien gespeichert.

### Was wird unterstützt

Die Adobe Learning Manager India-Instanz ist in Bezug auf die Funktionalität der Features mit anderen Instanzen wie EU- und US-Regionen gleichwertig. Einige Features werden in der India-Instanz nicht unterstützt. Dies sind:

* Kreditkartenzahlung für den Kauf von Lizenzen
* Creative Cloud des Inhaltskatalogs
* Slack-App
* **&#42;** Warten auf Zertifizierung für SOC2-Konformität

### Häufig gestellte Fragen

**Inwiefern unterscheidet sich diese Instanz in Mumbai von anderen reinen AWS-Umgebungen?**

Es gibt keinen Unterschied. Die Instanz in Mumbai ist mit den Instanzen wie [AWS US](http://learningmanager.adobe.com/) oder [AWS EU](http://learningmanagereu.adobe.com/) identisch. Diese Instanz wird in Indien gehostet, und alle Lerndatensätze und Benutzerdaten bleiben in Indien. Die folgenden Features werden in der India-Instanz nicht unterstützt:

* Kreditkartenzahlung für den Kauf von Lizenzen
* Creative Cloud des Inhaltskatalogs
* Slack-App
* **&#42;** Warten auf Zertifizierung für SOC2-Konformität

**Ist diese Umgebung mit dem Common Controls Framework (CCF) kompatibel?**

Ja. Die neue Instanz ist mit dem Common Control Framework (CCF) konform.
+++

+++Update 73

Freigabedatum: 05. Februar 2022

* Unterstützung für E-Mail-Vorlagen ist jetzt für Inhaltssprachen einschließlich Ungarisch und Finnisch verfügbar.
+++

+++Update 72 – Version von Januar 2022 von Learning Manager

Freigabedatum: 15. Januar 2022

### Neue Funktionen und Änderungen

* Standorte für Klassenzimmer hinzufügen
* Gamification-Änderungen
* Microsoft Teams-Connector
* API-Änderungen
* Änderungen für immersive Web-Umgebung auf Mobilgeräten

<!--
For more information, see What's new in the [**January 2022 release of Adobe Learning Manager**](../whats-new.md).

-->

### In dieser Version behobene Fehler

**Inhaltsbibliothek**

* Das Durchsuchen von Inhaltsdateien in Ordnern für private Inhalte funktionierte nicht für Benutzer mit benutzerdefinierten Rollenberechtigungen. Dieses Problem wurde nun behoben.

**Kurse**

* Das Löschen eines Kurses oder Lernpfads war nicht möglich, wenn eine historische Zuordnung zu einem Lernplan bestand. Dieses Problem wurde nun behoben. Benutzer können jetzt einen Kurs oder einen Lernpfad löschen, wenn sie derzeit nicht mit einem Lernplan verknüpft sind.
* Wenn die Ressourcendatei einen langen Namen ohne Leerzeichen aufweist, wird der Dateiname bei der Vorschau eines Kurses oder Lernpfads nicht erwartungsgemäß umbrochen und läuft in die nächste Zeile über. Dieses Problem wurde nun behoben.
* Bei einem virtuellen Klassenzimmer konnten Sie früher ein Modul erstellen, ohne ein VC-Konferenzsystem auszuwählen. Daher enthielt die VC-URL in einer neuen Instanz nicht die erforderlichen Informationen. Dies wird jetzt durch eine Fehlermeldung beim Erstellen des Moduls vermieden, in der Sie aufgefordert werden, das VC-Konferenzsystem anzugeben, bevor Sie das Modul speichern können.
* Auf der Wartelistenseite wurde eine irreführende Bannermeldung für registrierte Benutzer angezeigt, die jetzt entfernt wird.
* Bei einer Massenabmeldung für Kurse wurde das Popup zur Eingabe von E-Mail-IDs nicht angezeigt, was jetzt behoben ist.
* Bei der Option zum Senden von E-Mails an Teilnehmer über die Registerkarte „Anwesenheit und Punkteanzahl“ in der App für Administratoren und Kursleiter wurden nicht aktivierte Teilnehmer nicht ausgeschlossen, wenn vorher der Vorgang „Alle auswählen“ durchgeführt wurde. Learning Manager hat daher E-Mails an alle Teilnehmer gesendet. Dieses Problem wurde nun behoben.
* Der Registrierungsbericht wird als &quot;Nicht gestartet&quot; angezeigt, obwohl ein Teilnehmer den Kurs bereits abgeschlossen hat.

**SSO**

* Wenn in der SSO-Einrichtung die Entitäts-ID führende oder Schulungsbereiche hatte und die Anmeldekonfiguration nicht funktionierte, wird dies jetzt im Rahmen der Korrektur behandelt.

**Ankündigungen**

* Für Administratoren wurden das Start- und das Enddatum für eine Ankündigung nicht gespeichert, wenn die Sprache für Benutzeroberfläche und Inhalte auf Deutsch/Español festgelegt war. Dieses Problem wurde nun behoben.

**E-Mail-Vorlage**

* Sitzungseinladungen über mehrere Tage wurden in einigen E-Mail-Clients blockiert, wenn die Einladungen nicht die korrekten Informationen zu den Tagen enthielten. Dieses Problem wurde nun behoben.
* Die Variable &quot;Veranstaltungsort&quot; fehlte in der E-Mail-Vorlage &quot;Erinnerung an die kommende Sitzung&quot; für Teilnehmer mit dem deutschen Gebietsschema. Dies wird jetzt hinzugefügt.
* Beim Link zum Erstellen eines Kontos im Rahmen der Willkommens-E-Mail an den Benutzer wurde das Gebietsschema des Benutzers nicht berücksichtigt. Dies wurde jetzt korrigiert.

**E-Mail-Erinnerungen**

* Wenn Teilnehmer sich über einen Lernplan bei einer Schulung eingeschrieben haben, wurden die Erinnerungs-E-Mails für den Abschluss mehrmals gesendet, je nachdem, wie oft das Abschlussdatum desselben Lernplans geändert wurde. Dieses Problem wurde nun behoben.

**Benutzer**

* Die Meldung, die dem Benutzer angezeigt wird, wenn sein Konto inaktiv/gesperrt ist, wurde verbessert. Dies weist darauf hin, dass er sich an seinen Administrator wenden muss, damit seine Konten wieder aktiviert werden.

**Aktivität**

* Ein Kursleiter konnte die Einreichungen von Teilnehmern nicht anzeigen, wenn der Dateiname der Einreichung Sonderzeichen enthielt. Dieses Problem wurde nun behoben.

**Bericht**

* Ein Administrator konnte den Bericht zur Kursregistrierung nicht herunterladen, wenn dieser einen Teilnehmer umfasste, der indirekt über einen flexiblen Lernpfad beim Kurs registriert war, aber noch eine Instanz für diesen Kurs im Lernpfad auswählen musste. Dieses Problem wurde nun behoben.
* Durch die Neuanordnung von Berichten im Berichts-Dashboard für die Rollen „Administrator“ und „Manager“ wurde der Status der Berichtsreihenfolge nicht beibehalten. Dieses Problem wurde nun behoben.

**Inhalt**

* Die Audiowiedergabe in Schulungsinhalten erfolgte im Modus „Vorschau als Teilnehmer“ nicht automatisch aufgrund der Browser-Richtlinien für die automatische Wiedergabe. Dieser Fehler wurde jetzt für unterstützte Browser mit Ausnahme von Safari behoben.

**Gamification**

* Wenn ein externer Teilnehmer in einen internen Teilnehmer in demselben Konto umgewandelt wurde, konnte er in der Teilnehmer-App nicht mehr auf das Gamification-Leaderboard zugreifen. Dieses Problem wurde nun behoben.

**Player**

* Der Player zeigte keine Warnmeldung an, wenn ein Benutzer in einem geordneten Kurs mit dem AICC-Modultyp versuchte, Module zu überspringen. Dieses Problem wurde nun behoben.
* Für bestimmte erworbene Kurse mit Videomodulen in Headless-LMS funktionierte die Wiedergabe für bestimmte Benutzer nicht. Dieses Problem wurde nun behoben.

**Manager-Dashboard**

* Ein Manager konnte den Bericht für sein direktes Team nicht von der Kenntnisseite des Manager-Dashboards exportieren. Dieses Problem wurde nun behoben.

**Publish**

* In der europäischen Instanz von Learning Manager wurden Inhalte, die direkt über Adobe Captivate in Adobe Learning Manager veröffentlicht wurden, standardmäßig im Gebietsschema „Deutsch“ veröffentlicht. Dieses Problem wurde nun behoben.

**API**

* Das Feld &quot;Dauer&quot; wird jetzt dem Modell &quot;Arbeitshilfe&quot; hinzugefügt.
* Bei den Empfehlungs-APIs gibt eine Fehleranforderung manchmal GET 500 zurück.
* Wenn Sie Schulungen über Exavault migriert haben und der Text Zeichen enthielt, die nicht dem englischen Alphabet entsprachen, wurden nach der Aktualisierung sinnlose Zeichen im Text angezeigt. Dieses Problem wurde nun behoben.

**Lokalisierung**

* `NormalTextRun  BCX0 SCXW38820519 For the`Admin-, Autoren- und Teilnehmer-Apps: Einige Inhalte in deutscher Sprache werden nicht wie erwartet angezeigt.

## Bekannte Probleme in dieser Version

* Auf der Seite „Soziales Lernen“ konnten Sie beim Erstellen eines Beitrags nach dem Tippen auf die Mikrofonschaltfläche keine Audiodaten aufzeichnen oder die Audiodaten nicht hochladen. Dies ist auf eine Browser-Einschränkung zurückzuführen.
* Unter iOS werden H264- und WMA-Audiodateien nicht im mobilen Browser unterstützt.
* Für Teilnehmer mit einem Pluszeichen (+) in der E-Mail-Adresse wird der Fortschritt nicht markiert. Dies ist der Fall, wenn sie an einem VC-Kurs in Microsoft Teams teilnehmen.
* Im mobilen Safari-Browser können Teilnehmer keine Dateien von mehr als 200 MB unter „Soziales Lernen“ hochladen. Dies ist auf eine Browser-Einschränkung zurückzuführen.
+++

+++Update 71

Freigabedatum: 17. November 2021

### Schulungen für Manager freigeben

Learning Manager bietet allen Administratoren und Managern ein Kompatibilitäts-Dashboard. Manager finden es sehr nützlich, die Compliance ihrer Teammitglieder für eine bestimmte Schulung zu verfolgen. Gleichzeitig möchten Administratoren, dass alle Manager ihrem Dashboard Compliance-Schulungen hinzufügen und diese nachverfolgen.

Im Lern-Manager ermöglicht der Arbeitsablauf **Für Manager freigeben** Administratoren, Schulungen für Manager freizugeben, sodass sie dem Kompatibilitäts-Dashboard eines Managers hinzugefügt werden können. Daher müssen Manager keine Maßnahmen ergreifen und können sofort mit der Überwachung der Compliance beginnen.

Weitere Informationen finden Sie unter [**Schulung für Manager freigeben**](../administrators/feature-summary/reports.md#share_training_managers).

### In diesem Update behobene Fehler

* Wenn zwei Konten vorhanden sind, die verbesserte Lernplan-Funktion deaktiviert und ein freigegebener Katalog vom ersten zum anderen Konto vorhanden ist, dann enthält der Lernplan im zweiten Konto auf der Kursseite doppelte Abschnitte.
* Ein benutzerdefiniertes FTP unterstützt jetzt zusätzlich zu http:// und https:// auch sftp://
* Der ExaVault-Anschluss verwendet jetzt V2-APIs.
* In einigen Fällen war die Qualität der Videos nicht optimal. Dieses Problem wurde nun behoben.
* Selbst nachdem ein Teilnehmer einen obligatorischen Kurs abgeschlossen hat und vom Manager genehmigt ist, bleibt die Zertifizierung im Status „Ausstehende Genehmigung“.
* Wenn die Namen von Autoren Zeichen mit Akzenten enthalten, tritt bei der Migration des Kurses ein Fehler auf.
* Wenn das Feld „Aktiv“ Werte in Großbuchstaben aufweist, wird das Feld „Aktiv“ nicht wie erwartet gespeichert.
* Lernpfade können nicht nach Kenntnissen gefiltert werden.
* Wenn ein Administrator eine Instanz erstellt und eine neue Sitzung hinzufügt, erhält der Kursleiter keine E-Mail mit der Einladung zur Sitzung. Dieses Problem tritt in Zoom-VC-Kursen auf.
+++

+++Update 70

Freigabedatum: 28. Oktober 2021

### In diesem Update behobene Fehler

* In einigen Fällen werden Informationen über einen Lernpfad nicht in einem Teilnehmertranskript angezeigt.
* Der Text im Dialogfeld **Als abgeschlossen markieren** wird aktualisiert, um darauf hinzuweisen, dass der Vorgang nicht rückgängig gemacht werden kann.
* Die Lernobjekt-API gab in einigen Fällen einen Metadatenfehler zurück.
+++

+++Update 69 – Version von Learning Manager Oktober 2021

**Freigabedatum:** 09. Oktober 2021

### Lernplan

Die **Adobe Learning Manager-Version von Oktober 2021** führt das Konzept der Lernpläne ein.

>[!NOTE]
>
>Die Seite **Einstellungen > Allgemein** verfügt über eine neue Option zum Aktivieren erweiterter Funktionen von Lernpfaden. Wenn diese Option aktiviert ist, können Sie Lernpläne in einen anderen Lernplan einfügen. Sie können die Option nicht mehr ändern, nachdem sie aktiviert wurde.

Lernpläne ersetzen unsere bestehende Funktion von Lernprogrammen. Stellen Sie sich vor, dass die Lernprogramme leistungsstarke Verbesserungen erhalten, ohne ihre vorhandenen Funktionen zu verlieren. Darüber hinaus wird die Funktion jetzt als „Lernplan“ bezeichnet.

Weitere Informationen finden Sie unter [***Lernpläne***](../administrators/feature-summary/learning-paths.md).

### Weitere Änderungen

* Neue Salesforce-App
* Materialien-Hub
* Änderungen bei Berichten
* Sitzungsübersicht – Bericht
* Änderungen am Player-Inhaltsverzeichnis
* API-Änderungen
* Connektor-bezogene Änderungen

Weitere Informationen finden Sie unter [***Neue Funktionen in Version Oktober 2021 von Learning Manager***](../whats-new.md).

### In diesem Update behobene Fehler

* E-Mail-Vorlagen, wie z. B. „Aufhebung der Registrierung für Kurs“, „Aufhebung der Registrierung für Lernprogramm“ oder „Aufhebung der Registrierung für Zertifizierung“ spiegeln nicht die neuesten Produktterminologien wider, die in der CSV definiert sind. Der Standardtext in E-Mail-Vorlagen unterstützt jetzt benutzerdefinierte Terminologie.
* Die Benutzersprache in Learning Manager wird im Arbeitsablauf „In Learning Manager veröffentlichen“ nicht unterstützt. Wenn die Benutzersprache abweicht, wird „In Learning Manager veröffentlichen“ auf Englisch angezeigt.
* Wenn Sie einer benutzerdefinierten Rolle viele Kataloge hinzufügen, tritt beim Aktualisieren der Rolle ein Fehler auf. Jetzt ist die Anzahl der Kataloge auf bis zu 50 erhöht.
* In einigen Fällen sind gelöschte Schulungen in einem Katalog weiterhin sichtbar. Dieses Problem trat nur in der Admin-App auf und wurde jetzt behoben.
* Wenn die Manager-Rolle von einem Benutzer zu einem anderen geändert wird, wurde die Manager-Rolle des vorherigen Benutzers weiterhin in der Benutzeroberfläche angezeigt. Dieses Problem wurde nun behoben. Dieses Problem trat nur bei externen Benutzern auf, nicht bei internen.
* In bestimmten Szenarien für eine große Gruppe von Benutzern, die über die Benutzer-CSV importiert werden, ist der Import fehlgeschlagen. Dieses Problem wurde nun behoben.
* Ein Teilnehmertranskript zeigt das Abschlussdatum für ein externes Zertifikat nicht an, wenn ein obligatorischer Kurs hinzugefügt wird, nachdem ein externes Zertifikat erstellt wurde und ein Benutzer sich für dieses registriert hat. Dieses Problem wurde nun behoben.
* Ein Zertifikat zeigt den lokalisierten Namen des Teilnehmers nicht wie erwartet an. Dieses Problem wurde nun behoben.
* Bei Zoom-VC-Sitzungen erhält ein Kursleiter nicht immer die Einladung zur Sitzung. Dieses Problem wurde nun behoben. Der Kursleiter erhält jetzt die erforderliche Kommunikation.
* Ein Teilnehmer erhält keine Einladungen für eine Sitzung, wenn Vorlagen auf Kursebene aktiviert sind, Vorlagen auf Kontoebene jedoch deaktiviert sind. Dieses Problem wurde nun behoben.
* Für bestimmte Zeitzonen wurden E-Mail-Erinnerungen einen Tag später als erwartet gesendet. Dieses Problem wurde nun behoben.
* Teilnehmer erhalten keine E-Mail-Benachrichtigungen für Sitzungen, wenn bestimmte E-Mail-Vorlagen deaktiviert sind.
* Falls ein BlueJeans-Meeting von Autoren, Administratoren aktualisiert wird, wurde die URL des BJ-Meetings unbrauchbar. Dieses Problem wurde nun behoben.
* Beim Ausführen der GET/LO-API werden in einigen Fällen die Kurse, die Teil eines Lernprogramms sind, nicht zurückgegeben.
* Wenn der Teilnehmer versucht, Inhalte hochzuladen, deren Name leer ist, tritt ein interner Serverfehler auf.
* Abzeichen-PDF, die für Teilnehmer generiert wurden, hatten Formatierungsprobleme, wenn sie in nicht englischen Sprachen generiert wurden. Solche Probleme wurden nun behoben.
+++

+++Update 68

Freigabedatum: 28. September 2021.

### In diesem Update behobene Fehler

* Im mobilen Browser wurden Deep Links für Folgendes aktiviert:

  * Alle Boards
  * Öffentliches Board und Beitrag
  * Privates Board und Beitrag mit Zugriff
  * Privates Board und Beitrag ohne Zugriff
  * Eingeschränktes Board und Beitrag
  * Kommentar zu Beitrag
  * Antwort auf Kommentar
  * Sozial-Benutzerprofil

* Bei Konten, die eine benutzerdefinierte Domäne verwenden, zeigt die Teilnehmer-App das Favicon nicht an.
* Bei AEM löscht die Learning Manager-Komponente die Konfiguration anderer Komponenten.
* Die Hilfeseite für die AEM-Komponente leitet zu einem falschen Ort weiter.
* Das Abrufen und Speichern von Benutzer-E-Mails/-Tokens wurde ausgelagert, sodass Benutzer ihre eigenen Speicher-Backends implementieren können, statt AEM-Benutzerknoten zu verwenden.
* Beim Bearbeiten einer einfachen Textbeschreibung in Kursen, Lernprogrammen, Zertifikaten und Arbeitshilfen wird eine Warnmeldung angezeigt.
* Die Berichte vom Manager-Dashboard werden nicht heruntergeladen, wenn ein Benutzer sowohl benutzerdefinierte Rollen als auch Managerrollen hat.
* Eine E-Mail-Auswahl zeigt einen falschen Wert der Schulungsaktivität an.
* Manchmal zeigt Learning Manager unerwartetes Verhalten, wenn Sie vom Inhalts-Marketplace zur Teilnehmerseite wechseln.
* In der Sozial-App funktionieren die Filter in der Listenansicht nicht wie erwartet.
* Die Begrüßungs-E-Mail, die interne Benutzer erhalten, wird auch an externe Benutzer gesendet.
* Fügen Sie das Learning Manager-Widget in der Seitenvorlage in AEM hinzu.
* Wenn Sie ein Zertifikat erneut veröffentlichen möchten, nachdem Sie einen Kurs entfernt haben, können Sie dies nicht tun.
* Teilnehmer erhalten keine E-Mails, die Details einer Sitzung enthalten.
+++

+++Update 67 – Updates für Azure

Mit diesem Update wird eine neue Instanz von Azure eingeführt.

>[!NOTE]
>
>Folgendes wird in der Instanz nicht unterstützt:
>
>* [Benutzerdefinierte Domäne](../custom-domain.md)
>* [Kreditkartenkauf](../administrators/feature-summary/billing-management.md)
>* [Inhaltskatalog](../administrators/feature-summary/content-catalogs.md)

+++

+++Update 66 – Version von August 2021 von Learning Manager

Bei der **Adobe Learning Manager-Version vom** **August 2021** stand die Verbesserung der Teilnehmererfahrung, der Berichterstellung und der Administrator-Workflows im Vordergrund. Zu den Highlights gehören:

* **Inhalts-Marketplace:** Learning Manager bietet jetzt mehr als 70.000 Kurse aus verschiedenen Bereichen wie Technologie, Management, Führung usw. an.
* **Verbesserte Barrierefreiheit:** Die Barrierefreiheit für die Teilnehmerrolle wird durch verbesserte Tastaturnavigation, Bildschirmlesehilfen und Einhaltung der Kontrastverhältnisvorgaben verbessert.
* **Rich-Text-Formatierung:** Learning Manager bietet jetzt Rich-Text-Bearbeitung für Beschreibungen in Kursen, Programmen, Zertifikaten und Arbeitshilfen. Auf diese Weise können Autoren Beschreibungen in Rich Text angeben (u. a. Hyperlinks, Bilder und andere Formatierungsoptionen für Text) statt in einfachem Text.
* **Sternebewertung:** Ein Teilnehmer kann einen Kurs jetzt auf einer 5-Punkte-Skala bewerten. Ein Administrator kann zwischen einer bestehenden Effektivitätsbewertung oder einer 5-Sterne-Bewertung wählen.
* **Badgr-Integration:** Teilnehmer können Learning Manager jetzt autorisieren, die in Learning Manager erworbenen Abzeichen automatisch in ihr Badgr-Konto zu übertragen, von wo aus sie ihre Abzeichen in den sozialen Netzwerken teilen können.
* **Lernobjekte in Salesforce exportieren:** Der Learning Manager bietet jetzt die Möglichkeit, bestimmte Ereignisse in Learning Manager zu exportieren, z. B. Hinzufügen eines neuen Benutzers, Registrierung und Abschluss als Salesforce-Mandant, und bietet die Möglichkeit, diese mit dem entsprechenden Benutzerobjekt oder Kontaktobjekt in Salesforce zu verknüpfen.

Weitere Informationen finden Sie unter [***Neue Funktionen und Änderungen in Version August 2021 von Learning Manager***](../whats-new.md).


**Freigabedatum:** 7. August 2021

### In diesem Update behobene Fehler

**Teilnehmererlebnis**

* Nachdem ein Teilnehmer zu zwei Benutzergruppen und ein Lernplan hinzugefügt wurde, wird der Teilnehmer für eine andere Instanz desselben Kurses registriert.
* In einigen Fällen wird der Kurs nach der Registrierung und dem Start des Kurses nicht wie erwartet wiedergegeben.
* In der Kursbeschreibung werden HTML-Tags angezeigt, was jetzt behoben ist.
* Wenn Sie einen Beitrag in einem sozialen Board kommentieren, der mehrere Zeilen umfasst, wird der Kommentar in einer einzelnen Zeile angezeigt. Dieses Problem wurde nun behoben.

**Authoring**

* Bei automatischen Registrierungen erhalten Teilnehmer manchmal mehrere Registrierungs-E-Mails.

**Berichte**

* Bei manchen nicht englischen Gebietsschemas, die für die Benutzeroberfläche festgelegt sind, werden die Teilnehmertranskripte nicht wie erwartet generiert.
* Möglichkeit, den Fortschritt eines Kurses innerhalb eines Lernprogramms und einer Zertifizierung zurückzusetzen.
* Wenn eine CSV-Datei aktive Felder mit demselben Namen, aber mit unterschiedlicher Beachtung der Groß-/Kleinschreibung enthält, erzeugt die CSV-Datei eine Ausnahme.

**Sonstiges**

* Die Option zum Bearbeiten von Punktzahlen und Kommentaren muss deaktiviert sein, wenn kein Teilnehmer ausgewählt ist oder wenn die Anwesenheit des ausgewählten Teilnehmers nicht markiert ist.
* Werte in aktiven Feldern werden im Dialogfeld „Benutzer bearbeiten“ in Kleinbuchstaben angezeigt, obwohl ein Benutzer zuvor die Werte in Großbuchstaben hinzugefügt hat.
* Möglichkeit für Administratoren und Management, ausstehende Genehmigungen für Kurse anzuzeigen. So kann das Management sicherstellen, dass Manager den Lernfortschritt und die Schulungen von Mitarbeitern nachverfolgen, und Learning Manager-Administratoren ermöglichen, die Kursregistrierung nach Bedarf zu genehmigen.
* Ein Benutzer, der über eine Autorenberechtigung oder eine benutzerdefinierte Administrator-/Autorenberechtigung verfügt, kann keine Arbeitshilfe bearbeiten, die von einem anderen Benutzer erstellt wurde.
* Wenn der Benutzer in der Administratorrolle unter &quot;Kurs&quot; > &quot;Instanz&quot; für eine beliebige Instanz die Option &quot;Registrierte Teilnehmer&quot; auswählt, wurden früher die Teilnehmer der &quot;Standardinstanz&quot; angezeigt. Der Administrator musste die Instanz manuell über die Dropdownliste ändern. Jetzt leitet der Lern-Manager den Benutzer korrekt zur Teilnehmerseite, wobei die richtige Instanz ausgewählt ist.

**Geräteanwendung**

* Auf Android- und iPhone-Geräten kann ein Teilnehmer Kursmodule willkürlich nicht starten. Dabei wird der Fehler 401 für die fehlende Autorisierung angezeigt.
* Ein Teilnehmer kann zwei QR-Codes scannen, aber beim Scannen des dritten QR-Codes wird eine Fehlermeldung angezeigt.
* Auf einigen Android- und iOS-Geräten wird eine Datei für einige heruntergeladene Kurse nicht wie erwartet geöffnet.
* Beim Öffnen einer Arbeitshilfe wird eine Fehlermeldung angezeigt.
* Die Geräte-App verhält sich unerwartet, wenn ein Lernprogramm offline genutzt wird.
* Wenn ein Teilnehmer wieder online geht und die App öffnet, bleibt die App auf dem Startbildschirm hängen.
* Wenn ein Benutzer wieder online ist, wechselt die App manchmal zur klassischen Ansicht.
* Wenn ein Kurs offline genutzt wird, wird der Fortschritt manchmal nicht gespeichert.
* Manchmal wird ein Kursname von Anfang an nicht wie erwartet angezeigt, wenn der Name lang ist.
* Auf der Katalogseite werden die Kurse nicht wie erwartet sortiert.
+++

+++Update 65

Freigabedatum: Juli 2021

### In diesem Update behobene Fehler

* Probleme bei Anmeldungen für Benutzer.
* Die E-Mail-Vorlage für die Kursregistrierung für Manager zeigt keinen Fristablauf für den Kurs an, wenn die Variable zur Vorlage hinzugefügt wird.
* TLS 1.0 und TLS 1.1 sind veraltet.
* Probleme beim Löschen von DS-GVO-Daten für einen Benutzer.
+++

+++Update 64

Freigabedatum: Juli 2021

### In diesem Update behobene Fehler

* An Teilnehmer, die bereits für einen Kurs registriert sind, wird eine Registrierungsbenachrichtigung gesendet.
* Wenn ein benutzerdefiniertes Zertifikat als Abzeichen generiert wird, wird das Datumsformat nicht in deutscher Sprache unterstützt.
+++

+++Update 63

Freigabedatum: Juni 2021

### In diesem Update behobene Fehler

* Sie können einen Benutzer mit einem leeren Namen in einer CSV-Datei erstellen.
* Wenn im aktiven Feld ein „/“-Zeichen vorhanden ist, nachdem ein Auftrag zum Herunterladen von user.csv erstellt wurde, wird der Status des Auftrags nicht von „Gesendet“ zu „Abgeschlossen“ geändert.
* Geordnete Module berücksichtigen die Reihenfolge nicht.
* Wenn ein externer Autor gelöscht wird, ist der Kurs, den der Autor erstellt hat, nicht mehr verfügbar.
* Das Durchsuchen eines Lernobjekts mit mehreren Kenntnissen führt zu unerwarteten Ergebnissen.
+++

+++Update 62

Freigabedatum: Juni 2021

### In diesem Update behobene Fehler

* Anmeldung bei der App nicht möglich, wenn das Konto mit SP-Anmeldung initiiert wurde.
* Videos werden nicht wie erwartet in Brightcove gerendert.
* Die userGroupInfo-API ist beim Besuch des Lernprogramms in einer der Applikationen nicht sichtbar.
* Beim Erstellen eines Dashboard-Berichts ist es nicht möglich, nach einem eingestellten Lernprogramm und einer Zertifizierung zu suchen.
* Ein Autor kann eine von einem anderen Autor erstellte Arbeitshilfe nicht bearbeiten oder aktualisieren.
* Die API für die Dateiübermittlung funktioniert im EU-Cluster nicht wie erwartet.
+++

+++Update 61

Freigabedatum: Mai 2021

### In diesem Update behobene Fehler

* Leistungssteigerung bei userGroupInfo-Aufrufen.
* Nachdem Sie neue Brightcove-Profile aktiviert haben, unterstützt Learning Manager Inhalte mit Video- und Audiomodulen.
* Teilnehmertranskripte können die Daten nicht erfassen, wenn ein zu kleiner Datumsbereich ausgewählt ist.
* Eine Sitzungseinladung wird an die registrierten Teilnehmer für alle Sitzungen gesendet, selbst wenn nur eine neue Sitzung hinzugefügt wird.
* Audiomodule werden nicht wie erwartet hochgeladen.
+++

+++Update 60

Freigabedatum: April 2021

### In diesem Update behobene Fehler

**Bericht**

* Wenn Sie nach dem Erstellen eines Berichts nach einem eingestellten Kurs suchen, ist dies nicht möglich.
* Fehler in einem Bericht übertragen sich auf andere Berichte. Dadurch kam es durch diese Berichte zu Fehlern.

**Arbeitshilfen**

* Nach dem Herunterladen einer Arbeitshilfe können Sie die Arbeitshilfe nicht löschen.

**Player**

* WebVTT-Beschriftungen werden nicht wie erwartet angezeigt.

**Teilnehmer-App**

* Auf der Seite „Zertifizierungsübersicht“ zeigt die externe Zertifizierung nicht die von einem Autor hinzugefügte Dauer an.
* Fügen Sie die Option **Alle** im Kenntnisfilter hinzu.
* Teilnehmer erhielten mehrere Auswahl-E-Mails.
* Die Anzahl der ausgewählten Zeilen wird nicht wie erwartet auf einer Seite angezeigt.

**AEM Komponente**

* Widgets werden nach einem erneuten Laden der Seite nicht wie erwartet aktualisiert.

**Lokalisierung**

* Einige deutsche Strings sind nicht wie erwartet lokalisiert.
* Die Übersetzung von Strings wird standardmäßig auf Englisch festgelegt, wenn ein Teilnehmer keine Sprache für die Benutzeroberfläche und den Inhalt ausgewählt hat.

**Zertifizierung**

* Die Anordnung des Moduls kann umgangen werden, wenn die Voraussetzungen nicht durchgesetzt werden.

**Browser**

* Autoren-, Manager- oder Teilnehmer-Apps werden in IE 11 nicht wie erwartet angezeigt.

**Gamification**

* Gamification-Punkte können nicht wie erwartet eingelöst werden.

**Inhaltsbibliothek**

* Kurse für die Testversion von Anwendungsinhalten funktionieren nicht wie erwartet.

**Player**

* Der Player wird nur in dem Bereich geladen, in dem sich das Widget befindet.
* Videos in einem Captivate-Modul werden nicht wie erwartet abgespielt.

**Connector**

* In einigen Fällen werden Dateien aus einem FTP-/Box-Connector gelöscht.
* Dateien werden aus FTP gelöscht, wenn die Dateien mit denselben Namen aktualisiert werden.
* Ein BlueJeans-Ereignis unterstützt Paginierung, bei der die Anzahl der Ereignisse größer ist als 100.

**Mobile App Update 3.3 – März 2021**

Freigabedatum: 26. März 2021

### Neue Funktionen und Änderungen {#whatsnewandchanged}

Mit Captivate Learning Manager Mobile App Update 3.3 wird eine brandneue Startseite eingeführt, die Mastertitel und AI-basierte Schulungsempfehlungen unterstützt. Diese Startseite ist für alle Konten verfügbar, in denen die neue Option für das immersive Layout konfiguriert ist. Bei Konten, die mit dem klassischen Layout konfiguriert sind, wird weiterhin die klassische/alte Startseite angezeigt. Hier sollten keine Änderungen auf der Startseite zu sehen sein.

Darüber hinaus können Teilnehmer mit diesem Update ihr Abzeichen als PDF und als Bilddatei herunterladen. Das Update enthält auch ein Popup-Fenster für Feedback, in dem Teilnehmer anonym Feedback zur App abgeben können.

Weitere Informationen finden Sie unter [Learning Manager-Geräte-App](../learners/feature-summary/ipad-android-tablet-users.md).

Lesen Sie weiter, um mehr zu erfahren.

#### Neue Startseite

Für alle Konten, für die die Option für das immersive Layout aktiviert ist, gibt es eine brandneue Startseite, auf der die Konfiguration des immersiven Layouts unterstützt wird.

#### Feedback-Bewertung

In dieser Version fordert Learning Manager den Benutzer auf, Feedback zu seiner Erfahrung mit der Mobilanwendung abzugeben.

#### Abzeichen herunterladen

Mit diesem Update können Teilnehmer ihre Abzeichen im PDF- und Bildformat herunterladen.

<!--## Previous update releases {#previousupdatereleases}-->
+++

+++Update 60 – Version von Learning Manager von Februar 2021

Freigabedatum: 20. Februar 2021

### Neue Funktionen und Änderungen {#Whatsnewandchanged-1}

* Board-Ansicht in Soziales Lernen.
* Anpassen des sozialen Banners.
* Katalogfilter in der Teilnehmer-App.
* Aufhebung der Registrierung für die Schulung.
* Importieren von Benutzern aus Salesforce-Kontakten.
* ... und vieles mehr.

Weitere Informationen finden Sie unter „Neue Funktionen“ im [Update von Learning Manager vom Februar 2021](../whats-new.md).

### In diesem Update behobene Fehler {#bug-fixes}

**Zertifizierung**

* In einigen Fällen konnten Teilnehmer trotz der Festlegung der maximalen Anzahl an Wiederholungsversuchen auf „Unbegrenzt“ einen Kurs nicht wiederholen, was Bestandteil einer Zertifizierung ist. Dieses Problem wurde nun behoben.
* In einigen Fällen kann sich ein Teilnehmer nicht für eine Zertifizierung registrieren, da die Schaltfläche **Registrieren** nicht wie erwartet angezeigt wird.

**Inhaltsbibliothek**

* Falsche Hilfe-URL auf der Seite **Neuen Inhalt hinzufügen**. Es wurde eine Aktualisierung auf die richtige URL vorgenommen.

**Kurs**

* Ein für ein AICC-Inhaltsmodul heruntergeladener Bericht mit der L2-Quizpunktzahl zeigt eine falsche Punktzahl in der Spalte „Gesamtpunktzahl des Benutzers/Quizpunktzahl“ an. Dieses Problem wurde behoben.
* Das Herunterladen von Ressourcen aus einem Kurs funktionierte nicht, wenn er aus einem anderen Kurs kopiert wurde und der Teilnehmer keinen Zugriff auf den ursprünglichen zum Erstellen des duplizierten Kurses verwendeten Kurs hat.
* Bannerbilder wurden nicht gelöscht, wenn der Autor sie entfernt, während sich der Kurs im Entwurfsstatus befindet. Dieses Problem wurde behoben.

**AEM &#x200B;**

* Nach dem Einfügen der Learning Manager-Komponente in AEM dauerte das Laden der Seite lange und der Zugriff auf die anderen Komponenten war nicht möglich. Dieses Problem wurde behoben.

**Administration**

* Eingestellte Kurse werden in den Suchergebnissen nicht wie erwartet angezeigt. Dieses Problem wurde behoben.
* Der Administrator konnte in **Admin-App** -> **Benutzerdefinierte Berichte** -> **Excel-Berichte** -> **Kursberichte** nicht nach eingestellten Kursen suchen. Dieses Problem ist jetzt behoben.

* Das Herunterladen eines Quizberichts als Excel-Datei funktioniert nicht, wenn die Datei Teilnehmer enthält, die die Schulungen vor und nach der Inhaltsaktualisierung absolviert haben. Dieses Problem wurde behoben.
* Ein CSV-Upload schlägt fehl, wenn die aktiven Felder Sonderzeichen enthalten. Dieses Problem wurde behoben.
* Wenn ein Teilnehmer ein Quiz absolviert, das in Captivate erstellt wurde, werden die Antworten in einigen Fällen nicht wie erwartet erfasst.
* Nachdem Sie ein Abonnement erstellt und versucht haben, das Abonnement zu bearbeiten, werden die Schaltflächen **Speichern** und **Abbrechen** nicht wie erwartet angezeigt. Dieses Problem wurde behoben.

**Player**

* Für einen bestimmten Inhaltstyp von SCORM-2004 funktionierte das Fortsetzungsszenario nicht. Folglich mussten die Teilnehmer zu dem Punkt navigieren, an dem sie unterbrochen hatten. Dieses Problem wurde nun behoben. Der Inhalt sollte jetzt an dem Punkt fortgesetzt werden, an dem er zuvor verlassen wurde.
* Nach der Registrierung für einen Kurs werden Inhalte in einigen Fällen nicht erwartungsgemäß wiedergegeben. Dieses Problem wurde behoben.

**Registrierung aufheben**

* In einem Registrierungsbericht werden nur 20 nicht registrierte Teilnehmer aufgelistet, selbst wenn mehr Teilnehmer die Registrierung für den Kurs/die Zertifizierung zurückgezogen haben. Dieses Problem wurde behoben.
* Beim Exportieren der Liste der nicht registrierten Teilnehmer im Registrierungsbericht trat in einigen Fällen ein Problem auf. Dieses Problem wurde nun behoben.

**Lernprogramm**

* Wenn sich ein Teilnehmer für einen flexiblen Lernplan nur für eine Kursinstanz registriert und dann auf den Kurslink der anderen Kurse klickt, deren Instanzen nicht ausgewählt wurden, wird eine leere Seite geöffnet.

**Teilnehmer**

* Einige wenige Teilnehmer, deren Benutzernamen Sonderzeichen enthalten, erhalten keine E-Mail-Benachrichtigungen wie erwartet.
* In der immersiven Ansicht zeigt das Kalender-Widget in einigen Fällen die bevorstehenden VC-Sitzungen nicht erwartungsgemäß an.
* In der Teilnehmer-App funktionierte der Filter **Kenntnisse** nicht wie erwartet. Dieses Problem wurde behoben.

**Suche**

* In einem bestimmten Szenario konnte der Manager zuvor nicht nach der Benutzergruppe eines Managers suchen. Dieses Problem wurde jetzt für die Managerrolle behoben.

**Benutzergruppe**

* Beim Exportieren von Benutzergruppenberichten mit mehr als 500 Benutzern stimmten die Datenwerte und Spaltenüberschriften im Bericht nicht überein. Dies wurde jetzt behoben.
* Wenn der Administrator die E-Mail-Signatur in den E-Mail-Vorlagen bearbeitet und mehrere Zeilen hinzufügt, wurden ihm bisher nur HTML-Tags auf der Administratoroberfläche angezeigt. Dieses Problem wurde nun behoben.
* Unter **Administrator-App > Katalog > nach Katalog suchen** kann keine Suche durchgeführt werden.

**Benutzer**

* Einige aktive externe Benutzer wurden gelöscht. Wir haben einige Änderungen vorgenommen, und das Problem ist jetzt behoben.

**Importieren**

* Das Importieren einer CSV-Datei schlägt fehl, wenn die CSV-Kopfzeile nachgestellte Leerzeichen enthält oder die E-Mail eines Benutzers Akzente oder diakritische Zeichen enthält.

**Aktivitätsübermittlung**

* In der Kursleiter-App auf der Seite für Aktivitätsübermittlungen überschnitt sich der Wert für das Sendedatum mit dem Dateinamen, wenn dieser lang war. Dieses Problem auf der Benutzeroberfläche wurde nun behoben.

**Kursleiter**

* Ein Kursleiter erhält Sitzungseinladungen für alle seine Sitzungen, obwohl nur eine neue Sitzung hinzugefügt wird. Dieses Problem wurde behoben.

**SCORM**

* Bei bestimmten SCORM-Inhalten treten einige Probleme im Browser, in Bezug auf die Playernavigation und Inkonsistenzen bei der Aufzeichnung von Quizpunktzahlen auf. Diese Probleme wurden behoben.

**SAML und SSO**

* Die Fehlermeldung, die angezeigt wird, wenn die SSO-Anmeldeinformationen abgelaufen sind, wurde aktualisiert.

**Learning Manager-API**

* Die getlearningObject-API gab aufgrund von Problemen beim Speichern von Daten im Cache falsche Registrierungsdaten zurück. Dieses Problem wurde behoben.
* In einer VC-Sitzung wird die Meeting-URL in Meetingeinladungen jetzt im Feld „Ort“ angezeigt.
* Wenn Sie mehrere VC-Anbieterintegrationen eingerichtet haben und eine dieser Integrationen nicht wie erwartet funktioniert, wurde im Dropdownmenü für die VC-Auswahl bisher eine leere Liste angezeigt. Dieses Problem wurde nun behoben. Die verbleibende VC-Integration wird jetzt korrekt aufgeführt.
* Connect VC-Vorlagen werden nicht wie erwartet geladen, wenn ein Kursleiter an der Sitzung teilnimmt.
* Auf der Benutzeroberfläche wird nach der Migration von Modulen eine falsche Dauer in der CSV-Datei „module_version“ angezeigt.
* Bei einigen Konten funktioniert das Aktualisieren von Benutzern nicht wie erwartet. Dieses Problem wurde behoben.

### Bekannte Probleme in diesem Update {#known-issues}

* Wenn Sie den Filter **Dauer** in der Teilnehmer-App verwenden, sind Inhalt und Filter möglicherweise nicht synchron, wenn der Teilnehmer ein anderes Inhaltsgebietsschema verwendet und in Bezug auf die Registrierung nicht Teil der Standardinstanz ist.

>[!NOTE]
>
>Die Filter &quot;**Dauer**&quot; und &quot;**Format**&quot; für die Schulung werden anhand der Schulungsinhalte identifiziert, die für die Standardinstanz und für das von einem Konto bevorzugte Gebietsschema verfügbar sind.

+++

+++Update 59

## Update 59

Freigabedatum: 18. Dezember 2020.

### BlueJeans-Veranstaltungs-Connector {#bluejeanseventconnector}

Der BlueJeans-Veranstaltungen-Connector stellt eine Verbindung zwischen den Learning Manager- und BlueJeans-Systemen her, um die Datensynchronisierung zu automatisieren. Der Connector ermöglicht Ihnen:

* **Einrichten virtueller Sitzungen mit BlueJeans-Veranstaltungen:** Konfigurieren Sie eine neue Veranstaltung in BlueJeans und richten Sie eine VC-Sitzung im Learning Manager ein, indem Sie die entsprechende BlueJeans-Veranstaltung auswählen. Datums- und Uhrzeitangaben werden automatisch aus den BlueJeans-Veranstaltungen ausgewählt.
* **Automatisierte Benutzerabschlusssynchronisation:** Bei der Synchronisierung eines automatisierten Benutzerabschlusses kann der Learning Manager-Administrator Abschlussdatensätze für BlueJeans-Veranstaltungen automatisch abrufen.

Für diesen neuen Connector ist ein separater Satz von Anmeldedaten erforderlich, um den Connector zu konfigurieren.

Weitere Informationen finden Sie unter [***BlueJeans-Veranstaltungs-Connector***](../integration-admin/feature-summary/connectors.md#bj-events).

+++

+++Update 58 – Version von Learning Manager von Dezember 2020

## Update 58 – Version von Learning Manager von Dezember 2020

Freigabedatum: 05. Dezember 2020.

### Neue Funktionen und Änderungen {#Whatsnewandchanged-2}

Diese Version konzentriert sich auf Folgendes:

* Brandneue Benutzeroberfläche für die Teilnehmer-Startseite
* Layout mit automatischer Anpassung für Mobilgeräte für Teilnehmerrolle
* AI-basierte Empfehlung für Teilnehmer
* Wöchentliche Auswahl-E-Mails
* Checkliste
* Integration von Marketo Engage
* Benutzerdefinierte Domäne
* Importieren von Quizpunktzahlen aus Adobe Connect
* Deep-Link zum Katalog für Teilnehmer
* Verbesserungen für LinkedIn Learning
* ...und vieles mehr

Weitere Informationen finden Sie unter [***Neue Funktionen in Version Dezember 2020 von Adobe Learning Manager***](../whats-new.md).

### In immersiven Mobilgeräte-Benutzeroberflächen nicht unterstützte Funktionen {#unsupportedfeaturesinmobileimmersiveexperience}

Die folgenden Funktionen werden nicht unterstützt:

* Sozial-App: Ein Teilnehmer wird zur klassischen Benutzeroberfläche umgeleitet, wenn er auf der Startseite auf das Sozial-Widget klickt
* Profileinstellungen/Profil bearbeiten
* Abzeichen/Kenntnisse anzeigen
* Leaderboard: Ein Teilnehmer wird zur klassischen Benutzeroberfläche umgeleitet, wenn er auf der Startseite auf das Leaderboard-Widget klickt
* Arbeitshilfen werden heruntergeladen.
* Filteroptionen in der Suche.

### In diesem Update behobene Fehler {#bug-fixes-1}

* Sie können einen Inhaltsordner nicht löschen, wenn der Inhaltsordner gelöschten Inhalt enthält.
* Mit dem Lernplan können Administratoren einen Kurs mit automatischer Instanz einrichten. Für einen Kurs mit dem Modul zum Einreichen von Aktivitäten wurden die Kursleiterinformationen früher nicht korrekt eingerichtet. Jetzt weist Learning Manager dieser automatischen Instanz automatisch den Kursleiter aus der Standardinstanz zu.
* Wegen eines benutzerdefinierten Abzeichens mit einer Katalogbeschriftung mit einem Leerzeichen kann die PDF-Datei nicht wie erwartet heruntergeladen werden.
* Ein vom Dashboard heruntergeladener Bericht unterscheidet sich von der Abonnement-E-Mail, die für den Dashboard-Bericht empfangen wurde.
* Ein Teilnehmertranskript verfügt nicht über aktualisierte Daten für eine wiederkehrende Zertifizierung.
* Wenn Sie nach dem Starten eines Kurses die Kurszeit ablaufen lassen, wird die Anzahl der Versuche nicht wie erwartet angezeigt. Manchmal wird auch ein leerer Bildschirm angezeigt, wenn Sie einen Kurs mehrmals versuchen.
* Nach dem Hochladen eines Moduls ist Fehler 5xx aufgetreten.
* Ein privates soziales Board ist nicht für alle Teilnehmer sichtbar.

### Bekannte Probleme in diesem Update {#known-issues-1}

Nach Abschluss eines Kurses oder einer Zertifizierung wird das Feedback-Popup nicht sofort angezeigt. Dieses Problem tritt nur auf, wenn Sie den Kurs in der immersiven Benutzeroberfläche absolvieren. Wenn Sie den Kurs in der klassischen Benutzeroberfläche absolvieren, wird das Feedback-Popup wie erwartet angezeigt.

+++

+++Update 57

## Update 57

Freigabedatum: 23. September 2020.

**Inhaltsbibliothek**

* Wenn Sie in der Inhaltsbibliothek einen Inhalt einstellen, wird der Inhalt nicht aus der Registerkarte **Veröffentlicht** entfernt. Wenn Sie die Seite aktualisieren, wird der eingestellte Inhalt nicht mehr angezeigt.
* Beim Erstellen eines Inhaltsordners wird das Feld &quot;**Name**&quot; nicht als obligatorisch gekennzeichnet, obwohl dieses Feld ein Pflichtfeld ist.

**Kundenanfrage**

* Wenn Sie feststellen möchten, für welche Kurse sich die einzelnen Teilnehmer registriert haben und ob sie diese Kurse abgeschlossen haben, nehmen Sie die folgenden Felder in den Dashboard-Abonnementbericht auf:

  * UUID
  * E-Mail-Adresse

**Teilnehmertranskript**

* Das Generieren eines Teilnehmertranskripts im indonesischen Gebietsschema führte zu Fehlern.

**Suche**

* Sie können nicht nach einem bestimmten Kurs suchen. Dieses Problem wurde behoben.

+++

+++Update 56 – Mobile App

Freigabedatum: 25. August 2020

### Aufrufen von Kursen aus LinkedIn Learning {#takecoursesfromlinkedinlearning}

Learning Manager unterstützt bereits LinkedIn Learning-Kurse innerhalb der Lernplattform. Jetzt können Teilnehmer solche LinkedIn Learning-Kurse in der mobilen Learning Manager-App absolvieren. Suchen Sie in der Geräte-App nach einem Kurs und starten Sie ihn.

Weitere Informationen finden Sie unter „Aufrufen von Kursen aus [***LinkedIn Learning***](../learners/feature-summary/ipad-android-tablet-users.md#linkedin)“.

### Push-Benachrichtigung für Administratorregistrierungen {#pushnotificationforadminenrollments}

Wenn der Administrator Teilnehmer für Schulungen registriert, erhalten die Teilnehmer Benachrichtigungen zu den Registrierungen.

Push-Benachrichtigungen werden jetzt auch für Ankündigungen unterstützt.

### Obligatorisches L1-Feedback {#mandatoryl1feedback}

In der neuesten Version von August 2020 ermöglicht Learning Manager Administratoren, L1-Feedback so zu konfigurieren, dass alle Fragen obligatorisch sind. Dies wird jetzt aus der Perspektive des Teilnehmers in der mobilen App unterstützt.

### Verbesserungen der Benutzeroberfläche {#userinterfaceenhancements}

**Fußzeilenlinks**

Der Administrator kann in der Administratoransicht im Internet mehrere Fußzeilenlinks einrichten. Teilnehmer können jetzt auf diese Links zugreifen, indem sie auf das Hamburger- und Hilfesymbol tippen.

Zwei Links sind Standard, und der Administrator kann (über die Administratoransicht im Internet) weitere drei Links hinzufügen, die in der App angezeigt werden.

**Kartenansicht für Lernobjekte**

Standardmäßig werden die Schulungen in den Abschnitten „Eigenes Lernen“ und „Katalog“ der App als Karten und nicht als Listen angezeigt. Dies ist eine Änderung für Teilnehmer, da die Standardansicht zuvor &quot;Listenansicht&quot; war.

Teilnehmer können jedoch zwischen Listen- und Kartenansicht wechseln.

+++

+++Update 55 – Version von Learning Manager von August 2020

Freigabedatum: 23. August 2020

### Neue Funktionen und Änderungen {#Whatsnewandchanged-3}

Diese Version konzentriert sich auf Folgendes:

* Verbesserte Berichterstellung
* Ordner für private Inhalte
* Benutzerdefiniertes FTP
* Untertitelunterstützung für Videos
* Power BI-Verbesserungen
* Feedbackverbesserungen
* Neue und geänderte APIs
* Änderungen der Datenaufbewahrungsrichtlinie
* ...und vieles mehr

Weitere Informationen finden Sie unter [***Neue Funktionen in Version August 2020 von Adobe Learning Manager***](../whats-new.md).

### Hinweise zu dieser Version {#notes}

* Das Generieren eines Teilnehmertranskripts (~1 GB) dauert weniger als 15 Minuten.
* In früheren Versionen von Learning Manager wurden die Spalten „Quizpunktzahl“ und „Höchste Quizpunktzahl“ des Teilnehmertranskripts verwendet, um die Punktzahl und die Höchstpunktzahl im Format 25/100 anzugeben. Um Lesbarkeit und Analyse zu erleichtern, wird die Quizpunktzahl jetzt auch in Form separater Spalten exportiert – **Quiz_score, Quiz_score_max, Highest_Quiz_score und Highest_Quiz_score_max**. Dadurch können Administratoren schnelle Berechnungen und Analysen durchführen.

### In diesem Update behobene Fehler {#bug-fixes-2}

**Connector**

* Ein Teilnehmer kann nicht gleichzeitig an zwei verschiedenen Meetings teilnehmen, die von zwei verschiedenen Autoren erstellt werden.
* Wenn Sie auf die Option „Verbindungen verwalten“ der Adobe Connect-Karte klicken, wird die Seite für die FTP-Verbindung geöffnet.
* Eine geplante FTP-Synchronisierung wird mit einer Ausnahme beendet.
* Bei der Verbindung mit Exavault treten Probleme mit dem Kennwort auf.

**Kurs**

* Sie können ein VC-Modul erstellen, ohne ein Konferenzsystem auszuwählen. Als Nebeneffekt wird beim Erstellen eines Kurses Fehler 500 ausgegeben.
* Ein Teilnehmer kann keine Ressourcen herunterladen, obwohl der Teilnehmer für einen Kurs registriert ist, der dupliziert wurde.
* Wenn sie die Vorschau eines Kurses als Teilnehmer anzeigen, können Administratoren oder Autoren keine Ressourcen herunterladen, es sei denn, sie sind für den Kurs registriert.

**Geräteanwendung**

* In bestimmten Registrierungsfällen zeigt das Kreisdiagramm unter „Eigenes ausstehendes Lernen“ verschiedene Werte der Teilnehmer-App vom Browser bis zur mobilen App an.

**Zertifizierung**

* Der Berichtsfilter „Status“ funktioniert nicht wie erwartet, wenn versucht wird, einen Dashboard-Bericht zur Zertifizierung herunterzuladen.

**Suche**

* Wenn Sie auf der Teilnehmerkatalogseite versuchen, einen Kurs anhand der Anmerkung zu suchen, werden keine Suchergebnisse angezeigt.

**SCORM**

* Bei einigen Inhalten zeigt der SCORM-Player einen leeren Bildschirm an.
* Ein Storyline-Inhalt wird als Captivate-Inhalt identifiziert, wenn das veröffentlichte Storyline-Projekt ein Webobjekt enthält, das auf die veröffentlichte Captivate-Ausgabe verweist.
* SOCRM-Inhalt kann aufgrund einer falschen URL nicht gestartet werden.

**Benutzerdefinierte Rolle**

* In bestimmten Fällen kann ein benutzerdefinierter Administrator die vollständige Liste der Lernobjekte nicht sehen.
* Ein benutzerdefinierter Administrator kann in den Dashboard-Berichten nicht nach einem Lernprogramm oder einer Zertifizierung suchen.
* Ein benutzerdefinierter Administrator kann in einem Dashboard nicht nach einem Manager suchen.
* Teilnehmertranskripte, die von einem benutzerdefinierten Administrator generiert wurden, enthalten keine Daten gelöschter Benutzer.
* Ein benutzerdefinierter Autor oder ein benutzerdefinierter Administrator kann ein Lernprogramm, einen Kurs oder eine Zertifizierung nicht duplizieren.

**Berichte**

* Die Spalte „Typ“ in einem Teilnehmertranskript zeigt den Wert als Kurs für die Kurse an, die Teil einer Zertifizierung sind, wenn die Registrierung des Teilnehmers für die Zertifizierung aufgehoben wurde.

**Kenntnisse**

* Beim Hinzufügen von Kenntnissen für einen Kurs treten Probleme auf, wenn nach Kenntnissen gesucht wird.

**Gamification**

* Wenn viele Benutzer vertraulich behandelt werden, dann verhält sich der Browser unerwartet, wenn Sie beispielsweise bei Verwendung von Edge und dem Internet auf die Registerkarte „Vertrauliche Teilnehmer“ klicken.
* Wenn die Häufigkeit eines Kriteriums geändert wird, werden die mit der älteren Häufigkeit berechneten Punkte der aktuellen Berechnung hinzugefügt.

**Administrator**

* Teilnehmer können nicht als „Anwesend“ markiert werden, wenn die Kursinstanz, die einem Lernprogramm zugeordnet ist, geändert wird.

**E-Mail-Vorlagen**

* Bei Lernprogrammen und Zertifizierungen fehlt die Umschaltfläche in der E-Mail-Vorlage.

**Inhaltsbibliothek**

* SCORM-Inhalt wird aufgrund einer falschen URL nicht wie erwartet gestartet.

**Teilnehmertranskripte**

* Wenn Sie beim Generieren von Teilnehmertranskripten einen gelöschten Teilnehmer im Eingabefeld „Teilnehmer wählen“ hinzufügen und dann die Option „Daten von gelöschten Teilnehmern einbeziehen“ in „Erweitert“ aktivieren, verhält sich die Seite unerwartet.

**Suche**

* Sie können nicht anhand der Anmerkungen nach einem Kurs suchen.

**Excel-Berichte**

* Wenn der Download eines Berichts zum Benutzerprüfpfad aufgrund umfangreicher Daten oder langsamer Verarbeitung mehr als eine Stunde dauert, wird die Verbindung unterbrochen und der Bericht wird nicht heruntergeladen.
* In einem Teilnehmertranskript wird die Spalte „Typ“ für die Kurse, die Teil der Zertifizierung sind, als „Kurs“ anstelle von „Zertifizierung“ angezeigt, wenn die Registrierung des Teilnehmers für die Zertifizierung aufgehoben wurde.

**Teilnehmer-App**

* Ein Teilnehmer kann einen geordneten Kurs in ungeordneter Weise absolvieren, indem er über eine E-Mail oder eine Benachrichtigung zum Aufheben der Registrierung auf Kurse zugreift.
* Ein Teilnehmer erhält keine E-Mails zur Sitzungserinnerung wie erwartet.
* Ein Kurs wird nicht wie erwartet gestartet, wenn ein bestimmtes Modul fehlt.

**Ankündigungen**

* Wenn eine Ankündigung das Tag &quot;`<a>`&quot; enthält, wird die Ankündigung nicht wie erwartet erstellt.

**Konto**

* In manchen Fällen werden Konten auch dann deaktiviert, wenn sie eine gültige Bestellung enthalten.

**API**

* Wenn Sie auf der Adobe Connect-Karte auf „Verbindungen verwalten“ klicken, werden Sie zur Seite für die FTP-Verbindung weitergeleitet.
* In einigen Fällen erhält der Connect-Administrator falsche Warnungen.
* Die LinkedIn Learning-Migration führt zu Fehlern.

### Bekannte Probleme in diesem Update {#known-issues-2}

**Dashboard-Berichte**

* Wenn ein Lernprogramm für die Zertifizierung gelöscht wird, zeigt der Bericht „Aktive Schulungen“ die Kurse des Lernprogramms oder der Zertifizierung an, obwohl keine Registrierungen für das Lernprogramm oder die Zertifizierung vorlagen.

+++

+++Update 54 – Mobile App

## Update 54 – Mobile App

Freigabedatum: 16. April 2020

Um die neuesten Funktionen, Updates und ein besseres Erlebnis zu erhalten, empfehlen wir Ihnen, die Geräte-App auf die neueste Version zu aktualisieren. Das Update ist **obligatorisch**.

### Neue und verbesserte Funktionen {#newandenhancedfeatures}

Ein Administrator kann allen Benutzern der App wichtige Informationen mitteilen. Ankündigungen können in Form eines Videos oder Bilds oder eine einfache Textnachricht sein. Mit dieser Version unterstützen wir jetzt Ankündigungen in der Geräte-App. Sobald die App gestartet wird, wird eine neue Ankündigung angezeigt, damit die Teilnehmer keine wichtige Nachricht der Administratoren verpassen. Die Teilnehmer können sie sofort oder später lesen, indem sie die Registerkarte **Ankündigungen** aufrufen.

Wenn eine Ankündigung oder mehrere Ankündigungen vorliegen, können Sie die Ankündigungen im Abschnitt **Ankündigungen** anzeigen.

Tippen Sie auf **Ankündigungen**, um eine Ankündigung anzuzeigen. Die neueste Ankündigung wird auf dem Bildschirm angezeigt.

Um die nächste Ankündigung anzuzeigen, tippen Sie auf **Nach links wischen für Weiter**.

### Ankündigungen {#announcements}

![](assets/read-later.png)

Wenn Sie die Ankündigung in dem Moment nicht lesen möchten, können Sie sie jederzeit zu einem späteren Zeitpunkt lesen. Tippen Sie in der Ankündigung auf **Später lesen** und die Ankündigung wird wieder als ungelesenen markiert.

### In diesem Update behobene Fehler {#bugsfixedinthisupdate}

* Unter iOS wird ein Podcast nicht mehr wiedergegeben, wenn der Bildschirm gesperrt ist. Das Problem wurde behoben und der Ton wird auch dann wiedergegeben, wenn der Bildschirm gesperrt ist.
* Wenn Sie einen Kurs in der Geräte-App belegen, wird die Ergebnisfolie manchmal leer angezeigt. Dieses Problem wurde in diesem Update behoben.

+++

+++Update 53 – Version von Learning Manager von April 2020

Freigabedatum: 04. April 2020

Die Version von Adobe Learning Manager vom April 2020 umfasst Folgendes:

* [Leistungssteigerung](../whats-new.md#performance)
* [Klassenzimmerschulung](../whats-new.md#classroom)
* [Manager-Arbeitsabläufe](../whats-new.md#manager)
* [Soziales Lernen](../whats-new.md#social)
* [Berichte](../whats-new.md#reporting)
* [Teilnehmererlebnis](../whats-new.md#learner)
* [API-Änderungen](../whats-new.md#api)

Weitere Informationen finden Sie unter [***Version von Adobe Learning Manager vom April 2020***](../whats-new.md).

+++

+++Update 52 - Mobile App

## Update 52 - Mobile App

Freigabedatum: 20. Dezember 2019

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-1}

#### Firmen-Branding-Logo {#companybrandinglogo}

Die App kann jetzt entweder den Markennamen, das Markenlogo oder beides in der Geräte-App anzeigen, abhängig von den vom Administrator festgelegten Einstellungen.

#### Tiefe Links {#deeplinks}

Learning Manager startet jetzt die Geräte-App, sobald Sie auf einen von Learning Manager unterstützten Link/eine URL klicken. Falls die App nicht auf dem Gerät installiert ist, wird die URL im Browser geöffnet.

Hier einige Anwendungsfälle, die in diesem Update unterstützt werden.

* Klicken Sie auf eine Schulungs-URL, die Sie per E-Mail erhalten haben.
* Standard-Trainings-URLs, die in den E-Mail-Vorlagen angezeigt werden.
* Konto-URL, die in den E-Mail-Vorlagen angezeigt wird.
* Meine Lern- und Katalog-go-URLs.

Darüber hinaus wird jede URL mit der Domäne *learningmanager.adobe.com* in der Geräte-App geöffnet.

#### Laden Sie Assets in externes Zertifikat als Nachweis der Fertigstellung {#uploadassetsinexternalcertificateasproofofcompletion}

In diesem Update kann ein Teilnehmer Assets als Abschlussnachweis für ein externes Zertifikat hochladen.

Ein Teilnehmer kann ein externes Zertifikat öffnen und Assets wie PDF-, Text- oder Bilddateien hochladen.

Weitere Informationen finden Sie unter [***Hochladen von Assets in externes Zertifikat***](../learners/feature-summary/ipad-android-tablet-users.md#externalcert).**&#x200B;**

### In diesem Update behobene Probleme {#issuesfixedinthisrelease}

* Ein Benutzer kann sich nicht bei der Geräte-App anmelden, wenn die E-Mail Sonderzeichen enthält.
* Während des Bildlaufs flackert das Lernobjektsymbol, wenn Sie sich in einer Listenansicht befinden.
* Sie können jetzt alle Push-Benachrichtigungen anzeigen, ohne auf den Abwärtspfeil tippen zu müssen, und die Nachrichten einzeln anzeigen.
* Wenn Sie auf eine Benachrichtigung für einen Beitrag klicken, der in der Kuration angenommen oder abgelehnt wurde, wird in der App eine leere Seite geöffnet. In diesem Update wird die Board-Seite geöffnet.

+++

+++Update 51

In diesem Update können Sie auch das Bannerbild für ein Lernobjekt ändern.

Sie können das Banner auch auf einer Seite für soziales Lernen anpassen.

## Update 51

Freigabedatum: 17. Dezember 2019

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-2}

### Lernpläne nach konfigurierbaren Rollen {#learningplansscopedbyconfigurableroles}

Sie können benutzerdefinierte Rollen für Lernpläne erstellen, mit denen Benutzer und Lernobjekte festgelegt werden können. Mit anderen Worten, Lernpläne können mit einem begrenzten Bereich erstellt werden, der vom Rollenbereich eines benutzerdefinierten Administrators abgeleitet wird.

Jetzt kann ein Administrator den Bereich definieren oder einschränken, während er Zugriff auf die Lernplanverwaltung gewährt.

Weitere Informationen finden Sie unter [***Lernpläne nach konfigurierbaren Rollen***](../administrators/feature-summary/custom-role.md#scopeconfigure).

### Beschränken Sie aktive Felder in Berichten {#restrictactivefieldsinreports}

Für aktive Felder haben wir zwei neue Optionen hinzugefügt: **Bericht** und **Exportfähig**.

Wenn für CSV-Felder und manuell hinzugefügte Felder ein aktives Feld als **Bericht** markiert ist, kann das aktive Feld in einem Filter in einem Dashboard-Bericht gesucht werden.

Weitere Informationen finden Sie unter [***Aktive Felder in Berichten einschränken***](../administrators/feature-summary/add-users-user-groups.md#restrictactivefields)***.***

### Beschreibung des Inhaltsmoduls anzeigen {#viewdescriptionofcontentmodule}

Als Autor können Sie die Beschreibung der Module anzeigen, während Sie das Modul zu einem Kurs hinzufügen.

Fügen Sie beim Erstellen eines Moduls dessen Beschreibung hinzu. Weitere Informationen zum Erstellen eines Kurses finden Sie unter [***Erstellen eines Kurses***](../authors/feature-summary/courses.md).

### Kurs- und Sitzungsnamen anzeigen {#displaycourseandsessionnames}

Als Kursleiter können Sie die Namen der Sitzungen und Kurse in der Anwesenheitsansicht anzeigen. Sie können die Sitzungen verfolgen, die geändert werden.

### Ankündigung für Teilnehmer {#announcementforlearners}

Die Teilnehmer können jetzt eine Ankündigung in Vollansicht anstelle einer Listenansicht anzeigen. Dies passiert, wenn der Teilnehmer eine ungelesene Ankündigung hat. Dies verbessert die Lernerfahrung der Teilnehmer beim Anzeigen der Ankündigung.

Mit Adobe Learning Manager können Sie jetzt Ihr Konto anpassen, um Ihren Benutzenden ein besseres Lernerlebnis zu bieten. Hier ist eine Liste von Elementen, die angepasst werden können. Wenden Sie sich an den [Learning Manager-Support](mailto:learningmanagersupport@adobe.com), um diese Änderungen vorzunehmen.

* Farben der Schulungskarte.
* Fortschrittssymbol
* Bild des Mauszeigers
* Schrift

Weitere Informationen finden Sie unter [***Passen Sie Ihr Konto an***](../administrators/feature-summary/themes.md#customize).

### Bannerbilder hochladen {#uploadbannerimages}

In diesem Update können Sie auch das Bannerbild für ein Lernobjekt ändern.

Sie können das Banner auch auf einer Seite für soziales Lernen anpassen.

### API-Unterstützung {#apisupport}

Dieses Update von Learning Manager enthält eine API für die folgenden Vorgänge:

**Abzeichen-PDF herunterladen**

Dieses Update enthält eine Teilnehmer-API zum Herunterladen von PDF-Dateien eines Abzeichens.

**Teilnehmertranskript herunterladen**

Dieses Update enthält Teilnehmer-API, mit der das Herunterladen von Teilnehmertranskripten ermöglicht wird.

**Quizbericht herunterladen**

Dieses Update enthält die Admin-API, mit der Quizberichte heruntergeladen werden können.

**Paginierte Gamification**

Die Teilnehmer-API ermöglicht jetzt das Abrufen aller Teilnehmer und Gamification-Punkte im Teilnehmerbereich. Dies hilft beim Erstellen einer Gamification-Bestenliste.

**API:** `GET /users`

**Anforderung:** `GET\\ users?page[offset]=0&page[limit]=10&sort=id&filter=gamification`

**Antwort:** *Die Antwort enthält die Benutzer, sortiert nach Gamification-Punkten.*

**Bitte nicht stören**

Derzeit können nur Administratoren Benutzer über die Benutzeroberfläche zu einer Liste „Nicht stören“ hinzufügen. Nach dieser Version kann ein Teilnehmer diese Berechtigungen über die API für sich selbst festlegen, sofern diese API von Admin aktiviert wird. Das Aktivieren dieser API für ein Konto erfordert eine Backend-Einstellung. Mit dieser API kann der Teilnehmer die folgenden Berechtigungen für E-Mails bearbeiten.

* Direkte E-Mails an Teilnehmer
* Eskalations-E-Mails an Manager der Teilnehmer
* Über direkte Berichte
* Über Berichte der übernächsten Stufe

### In diesem Update behobene Probleme {#Issuesfixedinthisrelease-1}

* Nur Benutzer, die zu einer bestimmten Benutzergruppe gehören, müssen Ankündigungen erhalten, die für sie bestimmt sind. Andere Benutzer dürfen die Ankündigungen nicht erhalten.
* Der Player zeigt einen Ladespinner an, bevor der Inhalt angezeigt wird.
* Benutzermetadaten in Berichten verursachen eine „Nullzeigerausnahme“.
* Wenn Sie einen Kursleiter für eine Standardinstanz für einen Connect VC-Kurs hinzufügen, wird die Meldung *Keine Sitzung für dieses Modul* auf der Seite „Kursinstanz“ in der Admin-App angezeigt.

* Das Exportieren eines Lernprotokolls führt zu unerwartetem Verhalten während einer FTP-Übertragung.
* Der Name eines Autors wird in Kursen in einem Lernprogramm falsch angezeigt.
* Die Änderungen in der Produktterminologie von Arbeitshilfen entsprechen nicht den Erwartungen.
* Der Name eines Moduls wird abgeschnitten, wenn der Name lang ist und im mobilen Hochformat angezeigt wird.
* Es kann keine Instanz für einen älteren Connect-Kurs erstellt werden, nachdem die Standardinstanz mit einer älteren Connect-Implementierung aktualisiert wurde.
* Ein Kursleiter erhält bereits vor Veröffentlichung des Kurses eine Kalendereinladung.

+++

+++Update 50

## Update 50

Veröffentlichung: 24. Okt., 2019

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-3}

#### Erstellen Sie eine benutzerdefinierte Rolle mit mehreren Katalogbereichen {#createcustomrolewithmultiplecatalogscopes}

Als Administrator können Sie eine benutzerdefinierte Rolle basierend auf Katalogen und Benutzergruppen einschränken. Alle Benutzer, die zu solchen Rollen gehören, können Lernobjekte aus dem Katalog nur in ihrem Bereich anzeigen. Diese Benutzer können nur Aktionen ausführen, die im Rahmen ihrer Benutzergruppen definiert wurden.

Bisher konnte in Learning Manager eine benutzerdefinierte Rolle auf mehrere Kataloge für eine einzelne Benutzergruppe mit vollständigen Berechtigungen erweitert werden.

In diesem Update von Learning Manager können Sie eine benutzerdefinierte Rolle erstellen, die auf mehrere Kataloge beschränkt werden soll, wobei jedem Katalog unterschiedliche Berechtigungen erteilt werden. Weitere Informationen finden Sie unter [***Custom role scoping over multiple catalogs (Benutzerdefiniertes Rollen-Scoping für mehrere Kataloge)***](../administrators/feature-summary/custom-role.md#multi-scope).

### Verbesserungen für die Suche {#enhancementstosearch}

**Lernplan**

Auf der Seite „Lernpläne“ für Administratoren und Autoren gibt es jetzt eine Suchleiste, mit der Sie jeden Lernplan durchsuchen können.

![](assets/search-for-as-learningplan.png)

**Administrator- und Autoren-Apps**

In diesem Update von Learning Manager können Sie als Administrator oder Autor zusätzlich zur Ausführung einer Type-Ahead-Suche auch eine freie Suche durchführen, um ein beliebiges Lernobjekt zu suchen.

### Suchfilter bleibt erhalten {#searchfilterispreserved}

Dies gilt nur für ein Teilnehmerprofil.

auf den Seiten **Katalog** und **Meine Lernprogramme** kann ein Teilnehmer einen filter im linken Bereich anwenden, z.B. **Kurse** oder **Lernprogramme** und dann kann er auf das Kurs- oder Katalogelement klicken.

![](assets/choose-learning-objects.png)

Wenn der Teilnehmer über die Schaltfläche „Zurück“ des Browsers zu den Seiten **Katalog** oder **Meine Lernprogramme** zurückkehrt, bleibt der Filter erhalten. Der Filter, den ein Teilnehmer zuvor angewendet hat, wird nicht mehr zurückgesetzt.

### Kontrollieren der Sichtbarkeit von suchfiltern {#controlvisibilityofsearchfilters}

In früheren Versionen von Learning Manager hatten Administratoren keine Kontrolle über die Sichtbarkeitsoptionen eines Katalogfilters, sodass den Teilnehmern die Kenntnisse und Tags nicht angezeigt wurden. In dieser Version von Learning Manager kann der Admin Typen, Kenntnisse und Tags eines Katalogs filtern.

Wenn Sie auf der Seite **Einstellungen** für die Kategorie „Filterfelder anzeigen“ auf **[!UICONTROL Bearbeiten]** klicken, werden die folgenden Optionen angezeigt. Die Optionen legen fest, welche Filterfelder für die Teilnehmer sichtbar sind, damit die Teilnehmer die Suchergebnisse optimieren können.

Weitere Informationen finden Sie unter [***Filterfelder anzeigen***](../administrators/feature-summary/settings.md#filter-panels).

### Laden Sie den QR-Code von der Administrator-App herunter {#downloadqrcodefromadministratorapp}

In früheren Updates von Learning Manager hatte ein benutzerdefinierter Administrator Probleme beim Herunterladen eines QR-Codes. In diesem Update kann ein benutzerdefinierter Administrator, der Zugriff auf **alle Teilnehmer** und die Berechtigung zur **Kursregistrierung** hatte, den QR-Code herunterladen.

Der QR-Code ist für Benutzer mit benutzerdefinierten Rollen weiterhin nicht verfügbar, wenn sie Berechtigungen für einen begrenzten Benutzerbereich haben.

### Fügen Sie Kommentare hinzu, während Sie Teilnehmer registrieren {#addcommentswhileenrollinglearners}

Als Administrator oder Manager können Sie Kommentare hinzufügen, während Sie Teilnehmer für einen Kurs registrieren. Sie können zusätzliche Informationen über die Kohorte der angemeldeten Benutzer angeben. Diese Daten werden in Kursberichten exportiert.

Weitere Informationen finden Sie unter [***Hinzufügen von Kommentaren während der Registrierung von Teilnehmern***](../administrators/feature-summary/courses.md#enroll-comments).

### Unterstützung für dauerhaften Adobe Connect-Meetingraum {#supportforadobeconnectpersistentmeetingroom}

In Adobe Connect verwenden Kunden vorhandene Meetingräume, die sie bereits in Connect erstellt haben. Alle Meetingräume in Connect sind dauerhaft und die Meetingraumvorlagen wurden sorgfältig eingerichtet, um eine einheitliche Erfahrung für jeden dauerhaften Raum zu bieten.

In dieser Version von Learning Manager wurde die Integration in Adobe Connect verbessert, um auch dauerhafte Räume zu unterstützen. Dies bedeutet, dass Sie jetzt eine virtuelle Klassenzimmersitzung mit einem der in Adobe Connect bereits erstellten Räume erstellen können.

Mit Learning Manager können Teilnehmende jetzt auch mithilfe der SSO-Authentifizierung den Connect-Raum für ihre virtuelle Sitzung betreten.

Weitere Informationen finden Sie unter [***Unterstützung für dauerhafte Räume in Adobe Connect***](../integration-admin/feature-summary/connectors.md#persistent).

### Warnung vor dem Markieren der Anwesenheit, wenn die Sitzungsdauer Null ist {#warningbeforemarkingattendanceifthesessiondurationiszero}

Ein Autor oder Administrator kann eine Sitzung mit einer Dauer von 0 erstellen. Das passiert unter folgenden Bedingungen:

* Start- und/oder Enddatum sind leer.
* Start- und/oder Endzeit sind leer.

In diesem Update wird dem Administrator oder Manager oder Kursleiter eine **Warnmeldung angezeigt, die besagt, dass die Dauer einer Sitzung null beträgt**.

### Warnung, wenn ein Klassenzimmermodul erstellt wird, ohne dass Sitzungsdaten hinzugefügt werden {#warningifaclassroommoduleiscreatedwithoutaddingsessiondata}

Wenn ein Autor einen Kurs durch Hinzufügen eines Klassenzimmers oder eines VC-Moduls erstellt, kann der Autor Folgendes auswählen:

* Fügen Sie kein Start-/Enddatum und keine Start-/Endzeit hinzu.
* Fügen Sie ein Datum hinzu, jedoch keine Start-/Endzeit.
* Fügen Sie ein Datum und eine Startzeit hinzu.

Wenn ein Administrator, ein Verwalter oder ein Kursleiter die Teilnahme oder den Abschluss markiert, stimmen die Werte für das Startdatum und das Enddatum der Sitzung überein. Dies bedeutet, dass in einem Lernprotokoll der Wert für die aufgewendete Lernzeit als angezeigt wird Null.

In diesem Update wird dem **Autor eine Warnmeldung angezeigt, die besagt, dass die Sitzungsdaten unvollständig sind**.

### In diesem Update behobene Probleme {#Issuesfixedinthisrelease-2}

**Teilnehmer-App**

* Ein Teilnehmer kann einen Kurs in einem Lernprogramm nicht anzeigen, wenn der Kurs von einem externen Autor erstellt wurde.
* Wenn ein Administrator einem externen Board einen Beitrag hinzufügt, geht die Kurationsanfrage an ein internes KMU, das dieser Fähigkeit zugeordnet ist.
* Ein Teilnehmer kann die Schaltfläche „Start“ oder „Weiter“ nicht anzeigen, nachdem er sich für LinkedIn-Kurse angemeldet hat.

**E-Mail**

* Wenn sich eine große Anzahl von Benutzern in einer E-Mail-DND-Liste befand, wurde die Seite **Einstellungen** sehr langsam geladen. In diesem Update wird die Paginierung zu einer Liste von E-Mail-DNDs hinzugefügt.
* Ein Kursleiter erhält Aktualisierungen/E-Mails für Sitzungen, an denen er nicht teilnimmt. In diesem Update wurde dies behoben.

**Kenntnisse**

* In einem Lernprotokoll wird der Werttyp von Kenntnissen fälschlicherweise als Text angezeigt.

**Mobile App**

* In der mobilen App konnte ein Teilnehmer eine Lernplaninstanz anzeigen und registrieren, was nicht das beabsichtigte Verhalten war. In diesem Update wurde dies behoben.

**Benutzerdefinierte Rollen**

* Als benutzerdefinierter Administrator können Sie in einem Dashboard-Bericht nicht nach einem Manager suchen.

**Mehrere Versuche**

* In einigen Szenarien werden einige Kursmodule den Teilnehmern nicht angezeigt.

**Externe Registrierung**

* Sie können das externe Profil eines Benutzers nicht ändern, wenn Plätze für Top-Profile belegt sind.

### Bekannte Probleme in dieser Version {#knownissuesinthisrelease}

* Wenn Sie in den unten genannten Browsern mit der Maus über den linken Bereich fahren, wird der Text nach einer leichten Verzögerung angezeigt.

  * Edge 42.17134.1.0
  * Edge 44.17763.1.0
  * Internet Explorer 11.1006
  * Internet Explorer 11.615

* Ein Teilnehmer darf vor und nach der Sitzung einen Connect-Meetingraum betreten.

+++

+++Update 49

## Update 49

Veröffentlichung: 26. Aug, 2019

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-4}

**Leistungssteigerung**

* Das Importieren von Benutzern in das System ist im Vergleich zu früheren Versionen schneller. Beim Importieren großer Benutzerdaten sind erhebliche Verbesserungen zu verzeichnen.
* Für Manager und Administratoren wurden die Optionen in der Dropdown-Liste Berichtskonfiguration geändert, um die Daten bei Bedarf zu laden.
* Die API-Leistung wurde verbessert. Viele APIs sollten jetzt eine verbesserte Antwortzeit haben.
* Der Zeitaufwand für die Erstellung von Lernprotokollen wurde verbessert.
* Es gibt keine Verzögerung auf den Seiten, auf denen interne und externe Teilnehmer aufgelistet sind, insbesondere wenn eine große Anzahl von Benutzern vorhanden ist.

**Besondere Benutzerrechte**

Ein Administrator kann einer Benutzergruppe spezielle Berechtigungen erteilen, mit denen Mitglieder der Gruppe an allen Boards teilnehmen können. Alle Einschränkungen, die im Abschnitt Bereichseinstellungen festgelegt wurden, werden von der speziellen Benutzergruppe umgangen. Weitere Informationen finden Sie unter [***Besondere Benutzerrechte***](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#privilege).

**Änderungen in der Benutzeroberfläche**

* Im Dialogfeld **Bericht hinzufügen** werden die Auswahlfelder **Zeitspanne** und **Filter** standardmäßig als separate Abschnitte angezeigt, die im reduzierten Zustand sind. Weitere Informationen finden Sie unter [***Berichte erstellen***](../administrators/feature-summary/reports.md#report).

* Im Dialogfeld **Bericht hinzufügen** können Sie für eine Benutzergruppe eine Type-Ahead-Suchfunktion verwenden, um eine einzelne oder mehrere Benutzergruppen auszuwählen. Weitere Informationen finden Sie unter [***Berichte zu Benutzergruppen***](../administrators/feature-summary/reports.md#user-group-reporting).

**Wertänderungen in Zeitspalten**

In den Lernprotokollen werden in den Zeitspalten die Minuten auf die nächste Minute gerundet und der Wert der Sekunde ist 00. Weitere Informationen finden Sie unter [***Zeitspalten***](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md).

### In diesem Update behobene Probleme {#Issuesfixedinthisrelease-3}

**Teilnehmer-Dashboard**

* In einem Lernkalender wurde der Status **Sitzung registriert** angezeigt, auch wenn ein Manager die Registrierung noch nicht genehmigt hatte. Nun wird dem Teilnehmer der korrekte Status **Ausstehend** angezeigt, bis der Manager die Registrierung genehmigt.

* In einem bestimmten Fall zeigte der Lernkalender für eine Sitzung den Status **Registriert** an, obwohl der Teilnehmer einen Kurs abgeschlossen hat.

**Manager-Dashboard**

* Manager konnten die Compliance-Schulungen ihres Teams nicht nachverfolgen, wenn die Teammitglieder über Lernpläne angemeldet sind.

**Suche**

* In der Kursleiteransicht konnten Sie keinen Teilnehmer finden.

**Benutzeroberfläche**

* Bei einem Konto mit angewendeten Taxonomieänderungen wurden die Änderungen in den Benachrichtigungen nicht wie erwartet berücksichtigt.

### Bekannte Probleme in dieser Version {#Knownissuesinthisrelease-1}

* Mithilfe der Suchleiste können Sie in der Liste „Externe Benutzer“ nicht nach gelöschten Benutzern suchen. Scrollen Sie als Umgehungsmaßnahme nach unten, um die Liste aller Benutzer anzuzeigen und den gewünschten Benutzer manuell zu suchen.
* Wenn ein spezieller Benutzerin einem externen Board einen Bericht veröffentlicht, wird der Kurationsantrag vom SME in seinem Bereich entgegengenommen.

+++

+++Update 48

## Update 48

Veröffentlichung: 02. Aug, 2019

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-5}

**Trennung des Bereichs des Sozialen Lernens für interne und externe Benutzer** Ein Administrator kann separate Bereiche für interne und externe Teilnehmer definieren. Für interne und externe Benutzer gibt es zwei neue Abschnitte. In beiden Abschnitten können Sie die Bereiche für die Teilnehmergruppen definieren. Für interne Benutzer können Sie die Werte des Benutzermerkmals definieren. Für externe Benutzer können Sie das externe Profil definieren, innerhalb dessen die Teilnehmer denselben sozialen Raum gemeinsam nutzen können. Weitere Informationen finden Sie unter [***Bereichseinstellungen***](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#scopesettings).  **Soziale Einschränkungs-Erstellung von sozialen Boards** Um die Erstellung von Boards durch alle Teilnehmer einzuschränken und die Boards effektiv zu moderieren, kann ein Administrator einer ausgewählten Gruppe von Benutzern Berechtigungen zum Erstellen von Boards erteilen. Der Administrator kann die Erstellung eines Boards auf eine ausgewählte Gruppe beschränken und nicht auf jeden Teilnehmer, der am sozialen Lernen teilnimmt. Weitere Informationen finden Sie unter [***Berechtigungen zum Erstellen von Boards***](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#permission).  **Nur leere aktive Felder für Teilnehmer anzeigen** Ein Administrator kann die aktiven Felder anzeigen oder die Felder ausblenden, nachdem die Werte aufgefüllt wurden. Weitere Informationen finden Sie unter [***Benutzeranzeige***](../administrators/feature-summary/add-users-user-groups.md#activefields).  **Interne Benutzer werden nach einer festgelegten Inaktivitätsdauer gelöscht** Ein Administrator kann die Dauer (in Tagen) festlegen, innerhalb derer ein interner Teilnehmer gelöscht wird, wenn der Teilnehmer für die angegebene Dauer inaktiv bleibt. Weitere Informationen finden Sie unter ***[Benutzer automatisch löschen](../administrators/feature-summary/settings.md#autodelete)***.  **Links in der Fußzeile anpassen** Ein Administrator kann Links in der Fußzeile hinzufügen und anpassen. Die Links können auch für verschiedene Ländereinstellungen angepasst werden. Die vorhandene Methode zum Hinzufügen des Links „Administrator kontaktieren“ in der Fußzeile ist auch im Abschnitt **Fußzeilenlinks** verfügbar. Weitere Informationen finden Sie unter [***Links der Fußzeile anpassen***](../administrators/feature-summary/settings.md#footer).

### Bekannte Probleme in dieser Version {#Knownissuesinthisrelease-2}

* Benutzerdefinierte Links in der Fußzeile werden für Rollen des Integrationsadministrators nicht angezeigt.

+++

+++Update 47 - Mobile App

## Update 47 - Mobile App

Freigabedatum: 24. Juli 2019

Android-Benutzer:

Dieses Update unterstützt auch die erforderlichen Änderungen, um die überarbeiteten Empfehlungen von Google zur Implementierung von Push-Benachrichtigungen einzuhalten. Daher werden Sie nicht mehr **Benachrichtigungen erhalten**, wenn Sie Version 2.7.4 oder älter verwenden.

Um Benachrichtigungen zu erhalten, empfehlen wir ein Upgrade auf Version 2.8.

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-6}

**Soziales Lernen**

Teilen Sie Ihr Fachwissen mit Kollegen in Form von benutzergenerierten Inhalten, die in themenbasierten Diskussionsrunden veröffentlicht werden. Andere Teilnehmer, die an ähnlichen Kenntnissen interessiert sind, können diesen Foren folgen, um das Thema zu erlernen und sogar einen Beitrag zu leisten, ähnlich einer Social-Media-Plattform.

Tauschen Sie Ideen und wichtige Erkenntnisse in einem informellen Umfeld aus. Einen Beitrag mögen, ablehnen, Inhalte hochladen und Beiträge kommentieren. Weitere Informationen finden Sie unter [***Soziales Lernen auf Mobilanwendungen***](../learners/feature-summary/ipad-android-tablet-users.md#socialmobile).

**Medien auf einem Board teilen**

Geben Sie Bilder, Dokumente oder Audio- oder Videodateien an ein beliebiges Board weiter, damit andere Board-Mitglieder Ihren Beitrag anzeigen und eine Interaktion starten können.  Weitere Informationen finden Sie unter [***Beitrag veröffentlichen***](../learners/feature-summary/ipad-android-tablet-users.md#socialmobile).

**Datei für Unterrichts- und Aktivitätsmodule einreichen**

Senden Sie Ihrem Kursleiter Dateien als Nachweis für die Vervollständigung des Kurses. Der Kursleiter kann dann Ihre Einreichung basierend auf dem Inhalt der Datei genehmigen oder ablehnen. Weitere Informationen finden Sie unter [***Datei zur Genehmigung einreichen***](../learners/feature-summary/ipad-android-tablet-users.md#submitfile).

**Aktualisierte Plattform-Unterstützung**

Die mobile Learning Manager-App wird jetzt auf Geräten mit Android 7 und höher sowie iOS 10 und höher unterstützt. Weitere Informationen finden Sie unter [***Systemanforderungen***](../system-requirements.md).

### Bekannte Probleme in dieser Version {#Knownissuesinthisrelease-3}

1. Unter Android können Sie keine GIF-Datei in einem Beitrag, Kommentar oder während der Beantwortung eines Kommentars hochladen.
1. Als Moderator eines Forums können Sie den Beitrag, den Kommentar oder die Antwort eines Benutzers nicht löschen. Sie können jedoch dasselbe über die Web-App ausführen.
1. In der App können Sie keinen Fragentyp markieren.
1. Nachdem Sie Soziales Lernen in der App aktiviert haben, starten Sie die App neu, um die Registerkarte **Soziales Lernen** anzuzeigen. Wenn Soziales Lernen nicht angezeigt wird, beenden Sie die App und starten Sie sie neu. Die Registerkarte „Soziales Lernen“ wäre sichtbar.

+++

+++Update 46

### Neue und verbesserte Funktionen {#Newandenhancedfeatures-7}

## Update 46

Freigabedatum: 20. Juni 2019

**Automatische Kuration des Inhalts**

Mit Soziales Lernen können von Teilnehmern gepostete Inhalte auf zwei Arten kuratiert werden: **Keine Kuration** und **Manuelle Kuration**. In dieser Version hat Adobe Learning Manager das Soziale Lernen verbessert, indem AI-fähige Funktionen zur automatischen Kuration bereitgestellt wurden. Sobald der Inhalt veröffentlicht wurde, wird der Inhalt analysiert, um festzustellen, ob der Inhalt zu den Kenntnissen gehört, für die er veröffentlicht wurde. Basierend auf dem Confidence-Ergebnis wird der Inhalt entweder live veröffentlicht oder zur manuellen Kuration gesendet. Weitere Informationen finden Sie unter *[**&#x200B; Automatische Kuration &#x200B;**](../administrators/feature-summary/social-learning-configurations-as-an-admin.md#autocuration)**.***

**Zuordnen von Kenntnissen zu Kenntnisdomänen**

Ordnen Sie Kenntnisse in Ihrem Konto den in Learning Manager LMS vorhandenen Kenntnisdomänen zu. Auf diese Weise können Sie Ihre Kontokenntnisse mit den Kenntnisdomänen verknüpfen, die Learning Manager für die automatische Kuration unterstützt. Weitere Informationen finden Sie unter [***Kenntnisse Kenntnisdomänen zuordnen***](../administrators/feature-summary/curation-skills.md).

**CSV-Spezifikationen und Beispiel-CSVs**

Im Folgenden finden Sie die CSV-Standardspezifikationen, die zur Verknüpfung mit Ihren vorhandenen LMS-Migrationsdaten verwendet werden können. Verwenden Sie die aktuellen herunterladbaren CSV-Dateien und Beispiel-CSV-Dateien, um das für einzugebende Daten vorgeschriebene Format zu verstehen. Weitere Informationen finden Sie unter [***Migrationshandbuch***.](../integration-admin/feature-summary/migration-manual.md).

### In diesem Update behobene Probleme {#Issuesfixedinthisrelease-4}

**Learning Manager-API**

* Wenn ein externes Profil mit der POST-Methode der API *externalProfile* hinzugefügt wird, wird die Begrüßungsnachricht nicht angezeigt.

**Manager-Dashboard**

* Wenn ein Manager die Option **In diesem Quartal** ausgewählt hat, wurden die Details zu Registrierung, Fortschritt und Abschluss eines Lernobjekts nicht angezeigt. In dieser Version werden diese Details nun wie erwartet angezeigt.

**Teilnehmer auf Warteliste**

* In früheren Versionen von Learning Manager wurde nach der Registrierung von Teilnehmenden durch einen Manager eine Fehlermeldung angezeigt, wenn ein Kursleiter auf der Warteliste nach Teilnehmenden suchen wollte. In dieser Version kann ein Kursleiter die Liste der auf die Warteliste gesetzten Teilnehmer durchsuchen, ohne dass eine Fehlermeldung angezeigt wird.

**Zertifizierungsübersicht**

* Nachdem ein Autor einen Kurs und eine Bescheinigung mit einer Beschreibung und einem Übersichtsinhalt erstellt hat, wurde der Übersichtsinhalt beim Aufrufen der Kursseite nicht wie erwartet angezeigt. Der Inhalt war jedoch auf den Seiten mit der Vorschau für Teilnehmer in den Apps „Admin“ und „Autor“ sichtbar. In dieser Version wird der Übersichtsinhalt wie erwartet in der Teilnehmer-App angezeigt.

**Katalog**

* Für jeden Katalog kann ein Teilnehmer alle Lernobjekte anzeigen. Wenn in früheren Versionen ein Katalog kein Lernobjekt enthielt, wurde der Katalog immer noch am Anfang anderer Kataloge angezeigt. In dieser Version werden alle Kataloge, die keine Lernobjekte enthalten, am unteren Rand der Kataloge angezeigt.

+++

+++Update 45

Freigabedatum: 30. Mai 2019

**Neue und verbesserte Funktionen**

* Konsolidierte Suche in allen Instanzen nach eingeschriebenen Teilnehmern im Lernabschnitt des Lernobjekts. Suchen Sie im Lernbereich des Lernobjekts nach angemeldeten Benutzern, indem Sie die Type-Ahead-Suche verwenden. Weitere Informationen finden Sie unter [***suche nach registrierten Benutzern***](../administrators/feature-summary/courses.md#searchforusers).
* Vollständige Bearbeitungsmöglichkeiten von Lernobjekten, die über einen gemeinsam genutzten Katalog erworben wurden. Weitere Informationen finden Sie unter [***Freigegebene Katalogsteuerung***](../administrators/feature-summary/shared-catalog-full-control.md). Wenden Sie sich an den nach Learning Manager-Support, um die Funktion zu aktivieren.
* Kursleiter können jetzt die Sitzungen und Module mit ausstehenden Überprüfungen leicht identifizieren. Weitere Informationen finden Sie unter [***Ausstehende Überprüfungen***](../instructors/feature-summary/learners.md#pending).

* Kenntnisse unterstützen nun die Vergabe von Kreditwerten im Dezimalformat. Auf diese Weise können Autoren einem bestimmten Kurs einen Kreditwert auf Dezimalebene zuweisen. Weitere Informationen finden Sie unter [***Dezimalunterstützung***](../administrators/feature-summary/skills-levels.md#decimal).
* Automatisieren Sie die Erstellung benutzerdefinierter Rollen. Weitere Informationen finden Sie unter [***Konfigurieren Sie Rollen über CSV-Dateien.***](../integration-admin/feature-summary/configure-role-csv-files.md)
* Für externe Zertifizierungen und Aktivitätsmodule erforderliche Einreichungen sind jetzt optional. Dies ermöglicht Managern und Ausbildern, ohne Einreichung zu bewerten. Weitere Informationen finden Sie unter [***Optionale Einreichung***](../managers/feature-summary/learning-objects.md#optional).
* Laden Sie Lernprotokolle für gelöschte Benutzer herunter. Weitere Informationen finden Sie unter [***Teilnehmertranskripte***](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md).
* Unterstützung für folgende Sprachen:

  * Koreanisch
  * Türkisch
  * Niederländisch
  * Polnisch

**Bekannte Probleme**

* Dezimalunterstützung in Kenntnisse-Credits wird nur für Englisch unterstützt.
* Für Koreanisch, Japanisch und Russisch wird der Wert des Sitzungszeitmeridians nicht wie erwartet angezeigt.

**In diesem Update behobene Probleme**

* Die Quizergebnisse werden nicht für ein Lernprogramm oder eine Zertifizierung auf den Registerkarten Teilnahme und Bewertung gespeichert.
* Ein Administrator oder Manager kann eine externe Zertifizierung nicht als abgeschlossen markieren.
* Ein Administrator kann im Dialogfeld „Teilnehmer-Transkripte“ keinen benutzerdefinierten Datumsbereich auswählen, wenn die Sprache auf Portugiesisch oder Spanisch eingestellt ist.
* Ein Administrator kann kein externes Profil erstellen, wenn die Profilsprache Französisch ist.
* Aktive Felder werden im Dialogfeld „Benutzer bearbeiten“ nicht angezeigt, wenn sich das Gebietsschema in einer anderen Sprache als Englisch befindet.

+++

+++Update 44 - Mobile App

Freigabedatum: 26. April 2019

* **Änderungen an der Benutzeroberfläche:** In der App werden die Optionen ![](assets/hamburger.jpg) und ![](assets/search-magnifying-glass-icon.png) jetzt oben angezeigt.

![](assets/1.png)

* **QR-Code zum Registrieren scannen:** Die QR-Code-Funktionen wurden verbessert. Neben der Anwesenheitskennzeichnung mithilfe von QR-Code wird jetzt auch die Anmeldung zu einem Kurs sowie die Durchführung eines Kurses mithilfe von QR-Code unterstützt.

  Um sich für einen Kurs zu registrieren und den Kurs abzuschließen, können Sie einen QR-Code scannen, den Ihr Administrator bereitgestellt hat. <!-- For more information on scanning QR codes in the web version of Learning Manager, see  [***Scan QR code***](https://helpx.adobe.com/captivate-Learning>Manager/whats-new.html#QRcodetoenrollcompleteenrollcompleteacourse) -->.

* **Mehrere Versuche im Kurs:** Mit der Learning Manager-App kann der Teilnehmer Kurse mit mehreren aktivierten Versuchen absolvieren. 2<!-- For more information on setting up multiple attempts, see  [***Multiple attempts***](<https://helpx.adobe.com/captivate-Learning>Manager/authors/feature-summary/courses.html#Multiattempts). -->

<!-- NOTE TO AUTHORS: Above URLs are 404s -->

+++

+++Update 43

## Update 43

Freigabedatum: 28. Januar 2019

* Die Lernzeit, die ein Teilnehmer für ein Modul braucht, kann mehrmals gezählt werden, wenn die Teilnahme mehr als einmal erfolgt. Dieses Problem wurde nun behoben.
* Wenn Sie die Anwesenheit für ein Lernobjekt innerhalb einer mehrtägigen Sitzung markieren, wird möglicherweise das falsche Startdatum der Sitzung für einen Teilnehmer in einem Lernprotokoll angezeigt. Dieses Problem wurde nun behoben.
* Benutzer können einen Kurs möglicherweise nicht anzeigen, wenn der Kurs einem abgeschlossenen Lernprogramm oder einer Zertifizierung hinzugefügt wird. Dieses Problem wurde nun behoben.
* Die Registrierung von Benutzern kann falsch erfolgen, wenn sie aus einer Benutzergruppe verschoben werden. Dieses Problem wurde nun behoben.
* Teilnehmer und Kursleiter erhalten möglicherweise keine E-Mail, wenn die Sitzungsdetails in der Kursleiter-App geändert werden. Dieses Problem wurde nun behoben.
* Die Adobe Connect-URL funktioniert möglicherweise nicht ordnungsgemäß, wenn am Ende der URL &quot;/&quot; angegeben ist. Dieses Problem wurde nun behoben.
* Bei Auswahl mindestens eines obligatorischen Moduls für einen bereits veröffentlichten Kurs kann eine Fehlermeldung angezeigt werden. Dieses Problem wurde nun behoben.
* Wenn ein Teilnehmer einen Kurs abgeschlossen hat und dieser vom Autor als obligatorisch markiert wird, wird der Abschluss des Kurses möglicherweise nicht als abgeschlossen markiert. Dieses Problem wurde nun behoben.
* Der überprüfte Wert eines ausgewählten Moduls für einen doppelten Kurs wird möglicherweise nicht sofort angezeigt. Es wird nur als Duplikat angezeigt, wenn die Seite aktualisiert wird. Dieses Problem wurde nun behoben.
* Nach der Veröffentlichung eines Kurses werden alle Module im Bearbeitungsmodus als ungeprüft angezeigt. Die Seite muss aktualisiert werden, um die Änderungen anzuzeigen. Dieses Problem wurde nun behoben.
* Die Auswahl eines Pflichtmoduls war möglicherweise für einen bestellten Kurs verfügbar, wenn das nicht der Fall hätte sein sollen. Dieses Problem wurde nun behoben.
* Ein obligatorisches Modul wird weiterhin im Dropdown-Kontrollkästchen angezeigt, auch wenn es während der Bearbeitung des Kurses entfernt wurde. Dieses Problem wurde nun behoben.
* Vorarbeits- und Test-Module sind möglicherweise standardmäßig als obligatorisch gekennzeichnet. Dieses Problem wurde nun behoben.
* Wenn Sie auf den L3-Feedback-Link in Ihrer E-Mail klicken, wird der Feedback-Modus möglicherweise nicht geöffnet. Dieses Problem wurde nun behoben.
* Die Zertifizierung fehlt in der Dropdownliste des Dashboard-Berichts, obwohl sie in der Manager-App und in der Daten-API-Liste angezeigt werden. Dieses Problem wurde nun behoben.
* Nur wenige Lernobjekte konnten vom Administrator aufgrund fehlender Berechtigungen nicht eingestellt werden, obwohl freigegebene Kataloge von Learning Manager-Konten unabhängig sind. Dieses Problem wurde nun behoben.

+++

+++Update 42

Update 42

Freigabedatum: 11. Januar 2019.

* Das Einfügen von Benutzerbenachrichtigungen kann zufällig fehlschlagen, was dazu führt, dass zugehörige E-Mails nicht zugestellt werden. Dieses Problem wurde nun behoben.
* `If a Learner is enrolled in Learning Program 1 and a Course in Learning Program 2, when the Learning Transcript is downloaded for a user group or more than one individual, the Learning Transcript may have missing data. This issue is fixed.`

+++

+++Update 41

Update 41 Freigabedatum: 1. Dezember 2018.

* Administratoren können die Berechtigung für die Teilnehmer zum Anzeigen von Quizwerten in Lernprotokollen steuern. Dies kann auf der Einstellungsseite aktiviert/deaktiviert werden.
* Das Einfügen von Benutzerbenachrichtigungen kann zufällig fehlschlagen, was dazu führt, dass zugehörige E-Mails nicht zugestellt werden. Dieses Problem wurde nun behoben.
* Zeitaufwand zum Lernen wird möglicherweise nicht im Teilnehmertranskript und Dashboard-Berichten angezeigt. Dieses Problem wurde nun behoben.
* Informationen zu Aktivitäten wie Registrierung/Abschluss sind möglicherweise nicht in dem Teilnehmerprotokoll enthalten, das von einem Manager heruntergeladen wird. Dies wurde behoben.
* Module, die Teil eines noch laufenden Kurses sind, werden möglicherweise als abgeschlossen im Teilnehmertranskript angezeigt. Dieses Problem wurde nun behoben.
* Das Teilnehmertranskript zeigt die heruntergeladenen Daten möglicherweise nicht entsprechend dem ausgewählten Datumsbereich an. Dieses Problem wurde nun behoben.
* Für Benutzer, denen nur die Rolle „Autor“ zugewiesen ist, werden Kataloge möglicherweise nicht angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein Administrator für benutzerdefinierte Rollen das Teilnehmertranskript herunterlädt, enthält der heruntergeladene Bericht keine Informationen über die LOs, die nur Teil von Standardkatalogen waren. Dieses Problem wurde nun behoben.
* Es kann zu Unstimmigkeiten bei der Gesamtzahl der Benutzer und der Benutzerliste auf der Seite „Benutzergruppe“ kommen. Dies wurde behoben.
* Das Lernprogramm-Popup wird möglicherweise nicht angezeigt, auch wenn es aktiviert ist, und Benutzer werden möglicherweise zur LO-Seite weitergeleitet. Dieses Problem wurde nun behoben.
* Wenn die Warteliste gelöscht wird und die Teilnehmer für einen Kurs angemeldet sind, erhält der Administrator möglicherweise eine E-Mail-Benachrichtigung mit dem Namen, der anstelle des Namens des Teilnehmers angegeben wurde. Dieses Problem wurde nun behoben.
* Der Nachname wird möglicherweise nicht auf der Benutzeroberfläche eines Benutzers angezeigt, der über die POST-Benutzer-API hinzugefügt wurde. Dieses Problem wurde nun behoben.

+++

+++Update 40

Update 40

Freigabedatum: September 2018.

Leistungssteigerung

* Beim Herunterladen großer Teilnehmertranskriptsätze treten möglicherweise Zeitüberschreitungsprobleme auf. Dieses Problem wurde nun behoben.
* Bei Benutzern kann es zu Verzögerungen kommen, wenn ein umfangreicher Anmeldebericht heruntergeladen wird, in dem der Quizpunkt des Teilnehmers aufgezeichnet wird. Dieses Problem wurde nun behoben.
* Das Herunterladen einer großen Anzahl von Berichten zu Quizpunktzahlen kann länger als gewöhnlich dauern. Dies wurde behoben.
* Wenn der Teilnehmer ein Lernprogramm abschließt, wird das L1-Feedback-Formular möglicherweise nicht automatisch angezeigt, auch wenn das automatische Popup-Fenster vom Administrator aktiviert wird. Dieses Problem wurde nun behoben.
* In den heruntergeladenen Berichten des Benutzerprüfprotokolls und des Inhaltsprüfprotokolls sind die nach Benutzernamen geänderten und von Benutzer-E-Mails geänderten Spalten möglicherweise nicht aufgezeichnet. Der Bericht zeigt „System“ in solchen Fällen. Dies wurde aktualisiert, um als „unbekannt“ gekennzeichnet zu werden.

+++

+++Update 39

Freigabedatum: 19. Mai 2018.

* Diese Version von Adobe Learning Manager bietet neue Funktionen und Verbesserungen. Sie haben jetzt die Möglichkeit, benutzerdefinierte Rollen zu erstellen, Katalogbeschriftungen hinzuzufügen, Benutzer zu bereinigen, Tags zu verwalten, Lernobjekte umzubenennen, Slack-Integration, neue Connector-Integrationen, Unterstützung für xAPI und vieles mehr. Weitere Informationen zu den neuen Funktionen und Verbesserungen finden Sie in der [Zusammenfassung der neuen Funktionen](../whats-new.md#main-pars_text).

* Learning Manager ist mit der DSGVO konform. Weitere Informationen finden Sie unter [Learning Manager-Konformität mit der DSGVO](/help/migrated/kb/prime-gdpr.md).

## Bekanntes Problem {#knownissue}

* Der Hyperlink zu der Anzahl von Kursen und Zertifizierungen in Modal-Tags beinhaltet Schattenkurse und wiederkehrende Zertifizierungen. Wenn Sie auf den Hyperlink klicken, werden diese Kurse und Zertifizierungen möglicherweise nicht aufgelistet, was zu nicht übereinstimmenden Zahlen führt.

+++

+++Update 38

* Teilnehmer mit dem Status &quot;Ausstehend&quot; oder dem Status &quot;Warten auf Annahme&quot; wurden als abgeschlossen markiert. Dieses Problem wurde nun behoben.
* Wenn ein Kursleiter alle Teilnehmer durchsucht und auswählt, gibt es Diskrepanzen zwischen der Anzahl der ausgewählten Teilnehmer und der angezeigten Anzahl. Dieses Problem wurde nun behoben.
* Wenn Sie eine(n) Teilnehmer(in) suchen und auswählen und die Anwesenheit markieren, hat Learning Manager die Anwesenheit für alle Teilnehmenden markiert. Dies wurde behoben.
* Learning Manager zeigte die Zeit in E-Mails im 24-Stunden-Format an. Dieses Problem wurde behoben. Die Uhrzeit wird jetzt im 12-Stunden-Format angezeigt.
* Wenn ein Manager einen Teilnehmer für einen Kurs über die entsprechende Schaltfläche auf der Benachrichtigungsseite nominiert, wurde das Nominierungsmodal nicht geladen. Dieses Problem wurde behoben.
* In exportierten Excel-Berichten wurde das Fristablaufdatum, das das Registrierungsdatum + Tage bis zum Abschluss sein sollte, als Wert in der automatischen Instanz der LOs festgelegt und falsch angezeigt. Dieses Problem wurde nun behoben.

* Die Ergebnisse der Benutzersuche wurden leer angezeigt, wenn in der durchsuchten Gruppe keine Benutzer vorhanden sind. Dieses Problem wurde nun behoben.
* Manager konnten nicht gelöscht werden, auch wenn keine direkten Berichte vorhanden sind. Dieses Problem wurde nun behoben. Manager können jetzt gelöscht werden.
* Die Funktion zum Zurücksetzen des Modulfortschritts reagierte möglicherweise nicht mehr. Dieses Problem wurde nun behoben.
* Gelöschte Zertifizierungen können im Widget für Teilnehmer angezeigt werden. Dieses Problem wurde nun behoben.
* Das Problem mit der Berechnung der Kurseffektivität wurde behoben.

* Das Problem mit der Integration eines neuen Connect-Kontos wurde behoben.
* Ein automatisches Popup mit L1 Feedback wurde möglicherweise nicht angezeigt, wenn es bei nicht standardmäßigen Instanzen aktiviert war. Dieses Problem wurde behoben.
* Kursleiter(innen) konnten möglicherweise nicht die Anwesenheit für alle Benutzenden auf einmal für Sitzungen markieren, die Teil des Lernprogramms/der Zertifizierung sind. Dies wurde behoben.

+++

+++Update 37

Freigabedatum: 25. März 2018

Die im März 2018 veröffentlichte Version von Adobe Learning Manager bietet attraktive neue Funktionen und Verbesserungen. Sie können jetzt Berichte zum Benutzerprüfpfad sowie zu Anmelde-/Zugriffsberichten erstellen und erhalten die Teilnehmer die Möglichkeit, Kursinstanzen zu wählen. Hinzu kommen Verbesserungen für Klassenzimmer und virtuelle Klassenzimmer und vieles mehr. Diese Version enthält darüber hinaus Fehlerbehebungen und Leistungsverbesserungen.

Informationen zum Lesen aller neuen Funktionen in dieser Version finden Sie unter [Neue Funktionen in Adobe Learning Manager](../whats-new.md).

### Bekanntes Problem {#KnownIssue-1}

**Problem:** Der Zugriff auf einige bestimmte Lernobjekte mit Internet Explorer v11.1478.10586.0 kann einen Absturz von Learning Manager verursachen.

**Problemumgehung:** Aktualisieren Sie Internet Explorer 11 auf die neueste Version. Bitten Sie dazu das IT-Team in Ihrem Unternehmen um Unterstützung.

+++

+++Update 36

Freigabedatum: 22. Januar 2018

### Probleme behoben {#issuesfixed}

* Änderungen an der E-Mail-Vorlageneinstellung können zum Ausblenden des E-Mail-Banners führen. Dieses Problem wurde nun behoben.
* Die Teilnehmer können möglicherweise keine privaten Arbeitshilfen hinzufügen/starten. Dies wurde behoben.
* Benutzerdefinierte Benutzergruppen, die in einem Konto vorhanden sind, werden möglicherweise nicht unter dem Benutzergruppenfeld im „Berichtsmodul hinzufügen/bearbeiten“ aufgelistet. Dieses Problem wurde nun behoben.
* Wenn ein Abzeichenbild Platz in seinem Namen hat, wird es dem Teilnehmer möglicherweise nicht auf der Startseite angezeigt.
* Wenn ein registrierter Benutzer aus einem Kurs gelöscht wird, werden der Kursbericht und der Quizbericht möglicherweise nicht für diesen bestimmten Kurs generiert. Dieses Problem wurde nun behoben.
* Wenn der Administrator die Anzahl der nominierten Plätze für einen Manager ändert, kann die Anzahl in der Nominierungsanfrage falsch erscheinen, wenn er von verschiedenen Orten aus geöffnet wird. Dieses Problem wurde nun behoben.
* Wenn ein externer Benutzer in einen internen Benutzer konvertiert wird, wird der Benutzer möglicherweise nicht zur Gruppe „Alle internen Teilnehmer“ hinzugefügt. Dieses Problem wurde nun behoben.
* Wenn Sie nach einem einzelnen Teilnehmer suchen, ihn auswählen und die Aktion zum Aufheben der Registrierung ausführen, kann dies dazu führen, dass alle Teilnehmer abgemeldet werden, nicht nur der ausgewählte Teilnehmer. Dieses Problem wurde nun behoben.
* Als Administrator können Sie das Kontrollkästchen möglicherweise nicht verwenden, um einen Teilnehmer innerhalb von Zertifizierungen auszuwählen. Dieses Problem wurde nun behoben.
* Das Erstellen und Aktualisieren von Benutzergruppen mit mehr als 600 einzelnen Benutzern schlägt möglicherweise fehl. Dieses Problem wurde nun behoben. Sie können jetzt Benutzergruppen mit mehr als 600 einzelnen Benutzern erstellen.
* Wenn Sie eine benutzerdefinierte Benutzergruppe löschen, die Teil einer anderen benutzerdefinierten Benutzergruppe ist, kann die Überschneidungsregel die Benutzernummer an die höhere Gruppe übergeben. Dieses Problem wurde nun behoben.
* Wenn der Standardkatalog deaktiviert ist und ein neuer Katalog erstellt wird und der Manager Zugriff auf diesen neu erstellten Katalog hat, kann er möglicherweise keinen Kurs in diesem Katalog suchen. Dieses Problem wurde nun behoben.
* Benutzer von mobilen Anwendungen erhalten möglicherweise kein L1-Feedback als Push-Benachrichtigungen. Dieses Problem wurde behoben.

+++

+++Update 35

Freigabedatum: 7. Januar 2018

Diese Version von Learning Manager bietet Ihnen Leistungsoptimierungen zur Verbesserung von Skalierbarkeit, Leistung und Sicherheit.

### Verbesserungen {#enhancements}

* Erleben Sie eine elastische Suche während der Suche nach Kursen und Benutzern über alle Anwendungen hinweg. Dies umfasst die Suche nach Kursen, Benutzern und Benutzergruppen.
* Unterstützung der Verwendung des Box-Connectors zur Integration von Learning Manager in externe Systeme zur Automatisierung der Datensynchronisation. Weitere Informationen finden Sie unter [Box-Connector](../integration-admin/feature-summary/connectors.md#main-pars_header_302653946).
* Im Folgenden finden Sie die CSV-Standardspezifikationen, die zur Verknüpfung mit Ihren vorhandenen LMS-Migrationsdaten verwendet werden können. Verwenden Sie die aktuellen herunterladbaren CSV-Dateien und Beispiel-CSV-Dateien, um das für einzugebende Daten vorgeschriebene Format zu verstehen. Weitere Informationen finden Sie unter [Manuelle Migration.](../integration-admin/feature-summary/migration-manual.md)

+++

+++Update 34

### Probleme behoben {#IssuesFixed-1}

* Benachrichtigungen schlagen möglicherweise fehl, wenn die Anzahl der Benutzer hoch ist. Dieses Problem wurde nun behoben.
* Der Zugriff auf das Learning Manager-Konto über die URL in EU könnte Benutzer auf eine andere Seite umleiten. Dieses Problem wurde nun behoben.
* Wenn ein LP bestellt wird, sollte ein Teilnehmer das LP nur in der angegebenen Reihenfolge absolvieren können. Die Teilnehmer konnten Kurse belegen, die nicht zuerst über die Kurs-Hyperlinks aufgelistet wurden. Dieses Problem wurde nun behoben. Die Teilnehmer können einen Kurs erst beginnen, wenn sie den vorherigen beendet haben.

* Eine nicht unterstützte Browserversionsfehlermeldung wird möglicherweise nicht in einer nicht unterstützten Version von Internet Explorer und Safari Version 7 angezeigt (IE 7, IE 8, IE 9 und IE 10) und Safari (Version 7, 8 und 9). Dieses Problem wurde nun behoben.



+++

+++Update 33

Freigabedatum: 5. Oktober 2017.

### Probleme behoben {#IssuesFixed-2}

* Änderungen an freigegebenen Kursen werden möglicherweise nicht an das freigegebene Konto weitergegeben, wenn der Autor im übergeordneten Konto den Kurs automatisch speichert, indem er zur nächsten Registerkarte wechselt. Dieses Problem wurde nun behoben.
* Manchmal wurden Inhalte für bestimmte Learning Manager-Projekte im Fluidic Player eingefroren. Dieses Problem wurde nun behoben.

* Die Kalenderauflistung unter dem Teilnehmerkalender-Widget im Teilnehmer-Dashboard könnte in zufälliger Reihenfolge angezeigt werden. Dieses Problem wurde nun behoben. Die Liste wird nun in einem übersichtlichen Format angezeigt.
* Wenn Sie die Anwesenheit mittels der Option „Alle auswählen“ markieren, werden Teilnehmer als anwesend in den lernobjekten für dieselbe Sitzung markiert. Dieses Problem wurde nun behoben.
* Auf bestimmten HD-Bildschirmen traten bei von Learning Manager empfangener E-Mail Probleme bezüglich Ausrichtung und Abschneidung bei Bannerbildern und Text auf. Dieses Problem wurde behoben.
* Bestimmte E-Mails von Learning Manager wie E-Mails ohne Benachrichtigungsdaten wurden nicht ausgelöst. Beispiel - E-Mail zum Erstellen und Aktivieren eines externen Profils und eine E-Mail zum Konfigurieren des Connect-Kontos. Dieses Problem wurde behoben.
* Wenn Sie ein LP erstellen, eine Erinnerung festlegen, Benutzer registrieren und dann den Fristablauf der Instanz ändern, wird der geänderte Fristablauf möglicherweise nicht für die Erinnerungen angezeigt. Dies wurde behoben. Die Erinnerungen enthalten jetzt die geänderte Frist.
* In bestimmten Fällen waren bei Inhalten, die mit Adobe Presenter erstellt wurden, die Gesamtzeit und die verstrichene Zeit im Fluidic Player nicht mit dem Inhalt synchronisiert. Dieses Problem wurde nun behoben.
* In bestimmten Fällen, nachdem ein Lernprogramm zu einem Katalog hinzugefügt wurde, ist die Option zum Hinzufügen möglicherweise noch aktiviert. Dieses Problem wurde behoben.
* Wenn Sie Learning Manager in einem Gerätebrowser öffnen, wird eine Option angezeigt, mit der Sie Learning Manager in der Geräte-App nutzen können. Wenn Sie auf “Ja“ klicken, sollte der Play Store (Android) gestartet werden, wenn die App nicht installiert ist, oder die App sollte gestartet werden, wenn sie installiert ist (in Android und iOS). Bei diesem Arbeitsablauf gab es Probleme und diese wurden behoben.

+++

+++Update 32

Freigabedatum: 17. August 2017

### Probleme behoben {#IssuesFixed-3}

**Kurse mit mehreren Modulversionen werden beim Löschen der Aktion auf die vorherige Version zurückgesetzt.**

Wenn ein Kurs mehrere Modulversionseinträge für bestimmte Module hat, wird er beim Löschen des Moduls auf die vorherige Version zurückgesetzt und nicht vollständig gelöscht. Dieses Problem wurde behoben.

**Änderungen an einem freigegebenen Kurs werden nicht weitergegeben, wenn er automatisch gespeichert wurde, indem zu einer anderen Registerkarte gewechselt wurde.**

Änderungen an freigegebenen Kursen werden möglicherweise nicht an das untergeordnete Konto weitergegeben, wenn der Autor im übergeordneten Konto den Kurs speichert, indem er zur nächsten Registerkarte wechselt. Dieses Problem wurde behoben.

**Benutzer konnten den Fristablauf von Instanzen für einen Kurs mit Aktivitäten nicht ändern.**

Benutzer konnten den Fristablauf von einer Instanz in einem Kurs mit Aktivitäten nicht ändern, da er auf das vorherige Fristablaufdatum zurückgesetzt wurde. Dieses Problem wurde behoben.

**Eindeutige ID kann nicht verwendet werden, nachdem sie von einem Lernobjekt entfernt wurde.**

Wenn Sie einem Kurs eine eindeutige ID zuweisen und sie entfernen, können sie die ID nicht mehr verwenden. Dieses Problem wurde behoben.

**Ein Lernprogramm, das bereits als Teil eines Lernplanereignisses registriert ist, kann es möglicherweise noch einmal als Teil eines anderen Ereignisses in der Teilnehmer-App angezeigt werden.**

Wenn ein Lernprogramm bereits als Teil eines Lernplanereignisses registriert ist, kann es möglicherweise noch einmal als Teil eines anderen Ereignisses in der Teilnehmer-App angezeigt werden. Dieses Problem wurde behoben.

**Teilnehmer erhalten Erinnerungs-E-Mails mit einem/einer falschen Fristablaufdatum/Sitzungszeit.**

Teilnehmer erhalten aufgrund von Zeitzonenkorrekturen oft E-Mails mit falschen Erinnerungen für einen/eine Fristablauf/Sitzungszeit. Dieses Problem wurde behoben.

**Gamification-Leaderboard-Zeitleiste zeigt externen Teilnehmer an, wenn er von einem externen Teilnehmer in einen internen Teilnehmer konvertiert wird.**

Eine Gamification-Leaderboard-Zeitleiste eines internen Teilnehmers zeigt möglicherweise einen externen Teilnehmer an, wenn er von einem externen in einen internen Teilnehmer konvertiert wird. Dieses Problem wurde behoben.

**UUID-Feld für einen Teilnehmer wird als editierbar angezeigt, wenn ein einzelner und CSV-Benutzer in einem UUID-aktiviertem Konto erstellt werden.**

UUID-Feld wurde für den Teilnehmer angezeigt, wenn er sein Profil fertiggestellt hat, selbst dann, wenn der Administrator die UUID für einzelne und CSV-Benutzer bereitgestellt hat. Dieses Problem wurde nun behoben.

**Zeitaufwand wird nicht in den Berichten in bestimmten Fällen erfasst.**

Daten für Zeitaufwand wurden nicht in den Berichten für einen Teilnehmer angezeigt,

* Wenn seine/ihre Teilnahme vom System für Connect-Module automatisch markiert wird.
* Wenn ein QR-Code für CR- und VC-Module mit der Learning Manager-Geräteanwendung gescannt wird.

**Diese Version von Learning Manager enthält auch Verbesserungen und Fehlerbehebungen für den Geräte-Player.**

* Probleme in Bezug auf den Abschluss von Aktivitätsmodulen. Dieses Problem wurde behoben.
* Wenn der Teilnehmer ein Video im Hochformatmodus abspielt, funktionieren möglicherweise die Schaltflächen +10 und -10 nicht. Dieses Problem wurde behoben
* Wiedergabe von bestimmten Beispielprojekten wurde verbessert, wenn sie auf einem Android-Gerät (Mobil und Registerkarte) abgespielt wurden, die zuvor geflimmert haben.
* Wenn Sie eine neue Anmerkung hinzufügen, sollte das Bedienfeld „Anmerkungen“ sich schließen und die Wiedergabe sollte im Player fortfahren. Das funktioniert möglicherweise in einigen Fällen nicht. Dieses Problem wurde behoben.
* Wenn Sie die Anmerkungen, die dem Modul hinzugefügt wurden, öffnen, wird die Schaltfläche „Schließen“ möglicherweise nicht angezeigt. Dieses Problem wurde behoben.
* Wenn ein Teilnehmer das Bedienfeld „Anmerkungen“ mit dem Marker für Anmerkungen öffnet, müssen sie möglicherweise zweimal auf das Symbol „Anmerkungen“ klicken, um das Bedienfeld zu schließen.
* Wenn auf das Inhaltsverzeichnis geklickt wurde, wird es möglicherweise nicht automatisch reduziert und muss manuell geschlossen werden, um den Inhalt anzuzeigen. Dieses Problem wurde nun behoben.
* Ein Kurs, der ein Modul mit mehreren Sprachen enthält, zeigt möglicherweise nicht alle verfügbaren Sprachen an, da die Scrollleiste nicht entsprechend skaliert wird. Dieses Problem wurde behoben.
* Wenn Sie ein Kursmodul mit Aktivitäten von einem Drittanbieter in einem Player in Querformat öffnen, passt sich die Textausrichtung möglicherweise nicht an und das Scrollen ist schwierig. Dieses Problem wurde behoben.
* Größerer Bereich zum Tippen für die Schaltfläche „Schließen“ im Online- und Offline-Modus.
* Das Inhaltsverzeichnis schließt sich nicht automatisch, wenn die Ausrichtung des Gerätes geändert wird. Dieses Problem wurde behoben.
* Einige kleinere Probleme in Bezug auf die Benutzeroberfläche wie die Ausrichtung der Wiedergabeschaltfläche, des Optionsfelds und anderer Einstellungen im Quer- und Hochformat wurden behoben.

* Das Problem, dass die Suchleiste auch dann angezeigt wird, wenn die Option &quot;Wiedergabesteuerung einblenden&quot; im Inhalt deaktiviert ist, wurde behoben.
* Die Schaltfläche „Schließen“ des Players war nicht sichtbar für bestimmte Projekte, wenn die Geräteausrichtung geändert wurde. Dieses Problem wurde behoben.
* Das Problem bezüglich des Inhaltsbereichsabschnitts des Moduls, der im Querformat auf dem Geräte-Player abgeschnitten wurde, wurde behoben. In bestimmten Fällen war das Inhaltsverzeichnis für den Inhalt im Geräte-Player nicht sichtbar. Dies wurde korrigiert.

**Diese Version von Learning Manager enthält auch Verbesserungen und Fehlerbehebungen für die Geräteanwendung, wie unten angezeigt**.

* Push-Benachrichtigungen bezüglich der Abschlussfristen wird möglicherweise auf bestimmten Geräten nicht bereitgestellt. Dieses Problem wurde behoben.
* Wir unterstützen jetzt auch den Lernobjektlebenszyklus auf der Geräteanwendung. Teilnehmer können jetzt auf die neuesten Inhalte in den Lernobjekten zugreifen, wenn sie vom Autor bearbeitet wurden.

* Probleme bei der Anwendungsausrichtung (einschließlich Standardausrichtung – Hochformat) der Learning Manager-Anwendung wurde behoben.
* Es gibt möglicherweise keine Option zum Aktualisieren des Inhalts, wenn Benutzer vom Offline- in den Online-Modus wechselt.
* Modulanordnung wird jetzt für Kurse in der Geräteanwendung im Online-Modus unterstützt.

* Wenn ein Benutzer keine Arbeitshilfen hat, stürzt die App in IOS möglicherweise ab, wenn auf „Meine Arbeitshilfen“ geklickt wird, und eine Nachricht wird angezeigt, dass ein Fehler beim Laden der Daten in Android aufgetreten ist. Dieses Problem wurde behoben.
* Learning Manager-Anwendung wird geschlossen oder gibt einen Fehler zurück, wenn auf den Kurs gleich nach dem Ausschalten des Internets zugegriffen wird, selbst dann, wenn es ein Kurs ist, der heruntergeladen wurde. Dieses Problem wurde nun behoben.
* Wenn Sie den QR-Code scannen, wird manchmal ein erfasstes Bild des vorherigen QR-Code-Scans angezeigt. Dieses Problem wurde behoben.
* Wenn Sie versuchen, eine Arbeitshilfe zu entfernen, die bereits von der Registerkarte „Meine Arbeitshilfen“ hinzugefügt wurde, wird manchmal eine Fehlermeldung angezeigt. Dieses Problem wurde behoben.

+++

+++Update 31

Freigabedatum: 16. Juli 2017

### Verbesserungen {#Enhancements-1}

**Gamification**

In dieser Version wurde der Gamification-Bereich verbessert. Externe Benutzer können jetzt an Gamification teilnehmen. Als Administrator können Sie den Umfang von Gamification definieren, indem Sie die Umfangseinstellungen ändern. Sie können die Gamification selektiv für Benutzer, Gruppen oder Standorte mit ähnlichem Profil aktivieren.

**Verbesserungen für den externen Benutzer**

Mit dieser Verbesserung können Sie einen Zeitraum festlegen, nach dem Benutzer automatisch nach einer gewissen Zeitspanne von Inaktivität gelöscht werden. Durch die Verbesserung kann der Administrator auch Benutzer als externen Teilnehmer für die automatisch gelöschten und manuell gelöschten Teilnehmern wieder-hinzufügen.

**Bericht für Arbeitshilfe, Ankündigungen und Aufhebung der Registrierung**

Arbeitshilfen sind Schulungsmaterialien, auf die ein Teilnehmer zugreifen kann, ohne dass sie sich für spezifische Lernobjekte wie beispielsweise für einen Kurs oder ein Lernprogramm registrieren müssen. Dank dieser Verbesserung können Administratoren extrahieren und den Bericht zu Arbeitshilfen herunterladen. Als Administrator können Sie auch einen Bericht aller Ankündigungen generieren, der von Ihnen gesendet wurde. Administratoren und Manager können auch einen Bericht der Teilnehmer extrahieren, deren Registrierung aufgehoben wurde.

**Learning Manager-Verbindungen**

Sie können die Kenntnisse der Benutzer in einen FTP-Speicherort exportieren, um mit einem beliebigen Drittparteisystem mithilfe der Option zum Exportieren der Daten, zu integrieren. Sie können den Verbindungsnamen für die Integration angeben und auswählen, ob Sie interne Benutzer importieren oder Benutzerkenntnisse exportieren möchten, indem Sie sie konfigurieren oder sie nach Bedarf aufrufen.

**Kursinstanzen kopieren**

Sie können die URL der Instanz jetzt kopieren, indem Sie auf den Dropdown-Pfeil in der oberen rechten Ecke einer Instanz klicken.

### Probleme behoben {#IssuesFixed-4}

**Benutzer erhalten keine Kalendereinladung, wenn sie bei einem Lernprogramm registriert werden**

Benutzer erhielten manchmal keine Kalendereinladung (-ics), wenn sie sich bei Lernprogrammen, Zertifikaten mit Klassenzimmer und Connect-Sitzungen registriert haben. Dieses Problem wurde behoben. Benutzer erhalten jetzt -ics-Dateien als Anhänge, die die Sitzungsdetails und Registrierungs-E-Mail enthalten.

**Aktivitätsbeschreibung selbst dann, wenn in mehreren Sprachen bereitgestellt, wird noch immer auf Englisch angezeigt**

Ein Benutzer, dessen Präferenz für die Inhaltssprache auf Englisch festgelegt ist, sieht noch immer die Aktivitätsmodulbeschreibung auf Englisch. Dieses Problem wurde behoben.

+++

+++Update 30

Freigabedatum: 30. Juni 2017

### Verbesserungen {#Enhancements-2}

**Support für mehrere Lernobjekte beim Lernplan**

Als Administrator oder Autor können Sie jetzt mehrere Lernobjekte zu einem Lernplan zuweisen. Wenn eine Instanz des Lernobjekts eingestellt wird oder abgelaufen ist, wird der gesamte Lernplan automatisch deaktiviert. Dank dieser Verbesserung können Sie unter Verwendung der eindeutigen Lernobjekt-IDdas Feld **[!UICONTROL Abgeschlossenes Lernen]** und **[!UICONTROL Lernen zuweisen]** durchsuchen.

**Eingabehilfen**

Mit diesem Update unterstützt Learning Manager jetzt Abschnitt 508 Standard für die Eingabehilfen. Learning Manager ist auch mit der neuesten Version von **[!UICONTROL JAWS]** kompatibel. Diese Funktion wird nur für Teilnehmer-Anwendung unterstützt. Verwenden Sie Internet Explorer 11, Windows Chrome oder Mac OS Safari, um diese Funktion nutzen zu können.

### Probleme behoben {#IssuesFixed-5}

**Falsche Informationen in bestimmten Zeitzonen**

Terminerinnerungen für Anzahl der verbleibenden Tage falsch für Teilnehmer in bestimmten Zeitzonen. Dieses Problem wurde behoben.

**Lernprogrammprobleme im Fall der abgelaufenen Programminstanz**

Bei der Ausführen von Modulen vom Lernprogramm aus gab es Probleme, als die Programminstanz abgelaufen ist. Das führte dazu, dass die Erweiterung des Moduls nicht funktionierte und Teilnehmer den Player nicht starten und den Inhalt nicht sehen konnten. Dieses Problem wurde behoben.

**Übersetzungsprobleme in der Teilnehmeranwendung**

Learning Manager-Benutzern fielen einige Übersetzungsprobleme in der Lern-App auf. Diese Probleme wurden behoben.

**Probleme mit Abonnement von Kenntnissen**

In bestimmten Fällen konnten die Teilnehmer keine neuen Kenntnisse abonnieren. Dieses Problem wurde behoben.

+++

+++Update 29

Freigabedatum: 9. April 2017

### Neue Funktionen {#newfeatures}

Eine Liste der neuen Funktionen und Verbesserungen in der April-Version von Learning Manager finden Sie unter [Neue Funktionen](../whats-new.md).

**Widget-basierte Teilnehmer-App**

Verwenden Sie Widgets auf der Startseite, um Ihrer Kurse, Kenntnisse und Leistungen zu verwalten. Verwenden Sie die Suchleiste, um eine Suche in Ihrem gesamten LMS durchzuführen, die alle Lernobjekte, Kataloge, Kenntnisse, Hinweise und Diskussionen umfasst.

Ausführliche Informationen zur neuen Startseite finden Sie unter [Teilnehmer-Startseite im Learning Manager](../learners/feature-summary/getting-started-learner.md).

**Administratoreinstellungen für das Teilnehmer-Dashboard**

Als Administrator können Sie die Startseite des Teilnehmers steuern, indem Sie verschiedene Widgets aktivieren bzw. deaktivieren.

**Learning Manager-App für Teilnehmer**

Die neue mobile App von Learning Manager können Teilnehmende verwenden, um sich bei Kursen zu registrieren und sie durchzuführen. Die App kann auch verwendet werden, um Dashboards zu verwalten.

Weitere Informationen zur Verwendung von Learning Manager auf Mobilgeräten finden Sie unter [Learning Manager-Teilnehmer-App für Mobilgeräte](../learners/feature-summary/ipad-android-tablet-users.md#main-pars_header_1451175907).

**Teilnahme per QR-Code vermerken**

Verwenden Sie QR-Scancode, um Ihre Anwesenheit bei Sitzungen mithilfe Ihres Mobilgeräts zu vermerken.

**Kursleiterrolle**

In Learning Manager gibt es jetzt Kursleiter für Module. Die Kursleiter können Modulsitzungen verwalten, einschließlich Zeit, Ort und Lizenzbeschränkung für die Module, die ihnen zugewiesen wurden.

Ausführliche Informationen zu Kursleitern finden Sie unter [Kursleiter im Learning Manager](../instructors/feature-summary/getting-started.md#main-pars_header).

**Peer-Konto**

Als Administrator können Sie Peer-Konten erstellen, mit denen Sie Ihre erworbenen Lizenzen weitergeben können.

Informationen zum Erstellen und Verwalten von Peer-Konten finden Sie unter [Peer-Konten](../administrators/feature-summary/peer-account.md#main-pars_text).

**Angebote zur Kursäquivalenz**

Verwenden Sie die Option **[!UICONTROL Neue Sprache hinzufügen]**, wenn Sie ein Modul oder einen Kurs hinzufügen, um ihn in mehreren Sprachen und Formaten verfügbar zu machen.

**Teilnehmertranskript**

Learning Manager bietet Managern und Administratoren die Möglichkeit, Transkriptdaten herunterzuladen, um den Lernverlauf sowohl für Einzelpersonen als auch für Teams zu verfolgen.

**Integration anderer Inhaltsanbieter**

Der Lern-Manager hat in dieser Version drei neue Verbindungen eingeführt, sodass Teilnehmer auf Kurse der folgenden Inhaltsanbieter zugreifen und diese absolvieren können: Lynda.com, getAbstract und Harvard ManageMentor.

Informationen zum Konfigurieren und Verwenden dieser Verbindungen finden Sie unter [Verbindungen](../integration-admin/feature-summary/connectors.md#main-pars_header).

**Eindeutige ID für Lernobjekte**

Beim Erstellen von Lernobjekten können Autoren und Administratoren jetzt eindeutige IDs für die Kurse, Lernprogramme oder Zertifizierungen angeben. Wenn Sie beim Erstellen eines Lernobjekts die eindeutige ID aktivieren möchten, klicken Sie auf „Einstellungen“ > „Allgemein“. Aktivieren Sie neben der Option „Eindeutige Lernobjekt-ID“ das Kontrollkästchen „Aktivieren“.

**Diskussions-Dashboard für Teilnehmer**

Verwenden Sie das Diskussions-Dashboard in den Kursen, um mit Ihren Peers und Kursleitern zu interagieren. Als Teilnehmer können Sie jetzt alle Beiträge für Kurse anzeigen. Sie können jedoch auch Beiträge löschen, die Sie eingegeben haben. Weitere Informationen zum Diskussions-Dashboard finden Sie unter [Anzeigen von und Teilnehmen an Diskussionen](../learners/feature-summary/courses.md#main-pars_header_1772461149).

### Verbesserungen {#Enhancements-3}

**X von Y Kursen**

Die Abschlusskriterien für Lernobjekte wie Kurse, Zertifizierungen und Lernpläne können so festgelegt werden, dass Teilnehmer nur X von Y Modulen oder Kursen abschließen müssen. Auf ähnliche Weise können Autoren auch die Abschlusskriterien für Zertifizierungen und Lernpläne festlegen.

Weitere Informationen zu dieser Funktion finden Sie unter [Kursabschlusskriterien](../learners/feature-summary/courses.md#main-pars_image_1164377098).

**Kursmoderation**

Administratoren erhalten jetzt eine Benachrichtigung, sobald ein Autor Module bearbeitet oder aktualisiert und einen Kurs erneut veröffentlicht.

**Administratoreinstellungen zum Wiederherstellen von Modulen**

Jetzt können Administratoren die Option zum Zurücksetzen des Moduls so konfigurieren, dass Teilnehmer einen nicht bestandenen oder nicht abgeschlossenen Kurs zurücksetzen können.

**Berichts-Katalog**

Wenn Sie Berichte in Learning Manager erstellen, können Sie jetzt Berichte und Diagramme für Kataloge generieren.

**Verbesserungen für Lernpläne**

Administratoren können jetzt Lernpläne vom Typ „Datum“ erstellen. Mit dem Lernplan „Datum“ kann ein Administrator den Ereignisnamen festlegen, das Datum für das Ereignis wählen und die Benutzergruppe wählen, zu der das Ereignis gehört.

**Kursspezifische Registrierungsmeldungen**

Administratoren können jetzt kursspezifische Registrierungsnachrichten konfigurieren und per E-Mail an die Teilnehmer senden.

**Ankündigungsnotizen**

Als Administrator können Sie jetzt die Funktion „Kurznotiz“ für Ankündigungen aktivieren.

**Unterstützung für URLs in Ankündigungen**

Sie können URLs als Ankündigungen hinzufügen, indem Sie die URL in HTML einfügen.

**Fügen Sie neue Bereitstellungstypen hinzu (Kurse) hinzu**

Jetzt können Sie in Adobe Learning Manager Bereitstellungsarten für Ihre Kurse hinzufügen.

**Verbesserungen für Autorenrolle**

Frühere Autoren konnten nur Module und Kurse erstellen. Jetzt haben Autoren die Möglichkeit, Zertifizierungen und Lernprogramme für Teilnehmer zu erstellen.

**Autorenrolle für externe Benutzer**

Als Administrator können Sie jetzt externen Benutzern Autorenrollen zuweisen.

**Mehrere Autoren**

Jetzt können mehrere Autoren gleichzeitig dieselbe Inhaltsgruppe in Learning Manager bearbeiten.

**Verbesserungen für Adobe Connect**

Sie können jetzt eine einzelne Adobe Connect-URL mit mehreren Learning Manager-Konten konfigurieren.

**Unterstützung für weitere Sprachen**

Unterstützung für Japanisch, Portugiesisch (Brasilien), Italienisch steht in dieser Version zur Verfügung.



+++

+++Update 28

Freigabedatum: 30. Januar 2017

### Probleme behoben {#IssuesFixed-6}

#### Kontoeinstellungen {#accountsettings}

Wenn Sie als Administrator auf „Externes Profil“ klicken und „Aktionen“ > Profil ändern“ wählen, sind keine Profile aufgeführt. Dieses Problem wurde nun behoben.

#### Lebenszyklus von Kursen {#courselifecycle}

* Wenn Sie einen Kurs starten, der mit dem Biz-Bibliotheks-E-Learning-Tool erstellt wurde, funktioniert die Aktion &quot;Fortsetzen&quot; nicht. Dieses Problem wurde nun behoben.
* Einige Benutzer konnten einen Kurs nicht auf dem iPad mithilfe des Kurslinks in „Ankündigungen“ starten. Dieses Problem wurde nun behoben.
* Wenn Sie im Teilnehmerprogramm auf die Schaltfläche &quot;Weiter&quot; klicken, können Sie nicht nacheinander auf die Kurse zugreifen. Dieses Problem wurde nun behoben.
* Die Beschriftung für die Kursübersicht für Kurse im Teilnehmerprogramm war zuvor falsch platziert. Dieses Problem wurde nun behoben.

#### Teilnehmer-App {#learnerapp}

* Wenn Sie ein Ankündigungsbild im Vollbildmodus öffnen, können Sie in der Anwendung nicht zurücknavigieren. Dieser Fehler wurde nun behoben.
* Tincan-Inhalt, der von Captivate hochgeladen wurde, wurde in Android und iOS nicht im Offlinemodus wiedergegeben. Dieses Problem wurde nun behoben.

#### Kursberichte {#coursereports}

Falsche Berichte für Teilnehmertranskripte werden in Learning Manager generiert, wenn der Kurs verschiedene Versionen von Modulen hat. Dieses Problem wurde nun behoben.

#### API-Ebene {#apilayer}

Bei jedem Versuch, die Modulversionsinformationen mit AP/courses/{coursesid} abzurufen, tritt ein Fehler auf. Dieser Fehler wurde behoben.

+++

+++Update 27

Freigabedatum: 23. Dezember 2016.

### Neue Funktionen {#Newfeatures-1}

Adobe ermöglicht Unternehmen, die Schulungsdaten und Schulungsinhalte von ihrem vorhandenen Learning Management Systemen (LMS) auf die Learning Manager-LMS Anwendung zu migrieren.

Learning Manager bietet die erforderlichen Tools und Vorlagen, mit denen der Integrationsadministrator des Unternehmens die Migrationsaufgaben einrichten und durchführen kann.

Weitere Informationen zur Migrationsfunktion finden Sie in der Hilfe zum [Migrationshandbuch](../integration-admin/feature-summary/migration-manual.md).

### Verbesserungen {#Enhancements-4}

**Benutzerregistrierung**

Als Administrator können Sie beim Hinzufügen externer Benutzer jetzt auch bestimmte Domänennamen hinzufügen. Wenn sich Teilnehmer bei dem Konto registrieren, können sie E-Mail-Adressen nur von diesen Domänennamen eingeben.

Wenn sich Benutzer bei dem Konto registrieren, können Sie auch Bestätigungs-E-Mail-Links an ihre E-Mail-Adressen senden. Weitere Informationen zu dieser Verbesserung finden Sie unter [Benutzer/Benutzergruppen hinzufügen](../administrators/feature-summary/add-users-user-groups.md#main-pars_header_1217981931).

**Fluidic Player**

Im Fluidic Player können Sie jetzt die Wiedergabegeschwindigkeit ändern. Sie können aus fünf zur Verfügung stehenden Geschwindigkeitsvarianten auswählen. Beim Absolvieren eines Kurses können Sie mit dem Fluidic Player auch die Lautstärke-Einstellungen steuern.

Als Teilnehmer können Sie über die neuen Symbole auf beiden Seiten der Schaltfläche „Abspielen“ im Fluidic Player auch 10 Sekunden vor- oder zurückspringen. Weitere Informationen zu diesen Verbesserungen finden Sie unter [Fluidic Player](../learners/feature-summary/fluidic-player.md).

Die Fluidic Player-Verbesserungen gelten nur für Video.

+++

+++Update 26

Freigabedatum: 06. Dezember 2016.

### Verbesserungen {#enhancement}

Als Teil dieses Updates stellt der Lern-Manager einen Endpunkt <!-- [PATCH/users/{id}](<https://learningmanager.adobe.com/docs/Learning>Managerapi/v1/#!/user/patch_users_id) --> bereit, um Benutzer in einer Anwendung zu aktualisieren. Sie können auf diesen API-Endpunkt in der Administratorrolle zugreifen. Unter Verwendung **&#x200B;**&#x200B;Endpunkts können Sie die folgenden Informationen von Learning Manager-Benutzern aktualisieren:

* Name
* E-Mail
* Profil
* Rolle
* Manager

### Problem behoben {#issuefixed}

**Fluidic Player**

Wenn Sie einen Kurs nutzen, der auf der Captivate mit der `code cpQuizInfoStudentName`-Variable entwickelt wurde, wurde der Teilnehmername nicht wie erwartet angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 25

Freigabedatum: 17. November 2016.

### Verbesserungen {#Enhancements-5}

**Freigegebene Kataloge**

Mithilfe der Funktion für gemeinsam genutzte Kataloge können Administratoren kontoübergreifend Kataloge mit Lernobjekten weitergeben oder übernehmen. Als Erweiterung zu dieser Funktion für gemeinsam genutzte Kataloge wird auch die Weitergabe von Aktualisierungen von Lernobjekten, etwa von Abzeichen, Kenntnissen, Modulen, Kursen, Lernprogrammen, Zertifizierungen und Arbeitshilfen unterstützt.

Weitere Informationen zu dieser Funktion finden Sie in der Hilfe zu [freigegebenen Katalogen](../administrators/feature-summary/catalogs.md#propagation).

**L1- und L3-Feedback**

* Dialogfeld „L1-Feedback“ erscheint, sobald ein Teilnehmer Kursinhalte abschließt. Der Teilnehmer erhält eine Benachrichtigung über den Abschluss von L1-Feedback.
* Eine Option zum Hinzufügen von beschreibenden Fragen wurde in der L1- und L3-Feedback-Funktion bereitgestellt. Administratoren können Teilnehmern diese beschreibenden Fragen zuweisen. Dies ergänzt den Standardsatz der Fragen von Learning Manager. Sie können zwei beschreibende Fragen für L1-Feedback und eine beschreibende Frage für L3-Feedback hinzufügen.\
  Weitere Informationen zu dieser Funktion finden Sie in der Hilfe zu beschreibenden Fragen von [L1- und L3-Feedback](../administrators/feature-summary/courses.md#descriptive)

**Benutzerdaten exportieren**

* Basierend auf der Anforderung einiger großer Unternehmensbenutzer wird eine neue Option zum Herunterladen der Liste aller Benutzer in Learning Manager bereitgestellt. Klicken Sie in der Administratoranmeldung im linken Bereich auf **[!UICONTROL Benutzer]** und klicken Sie auf **[!UICONTROL Benutzerdaten exportieren]**, um die Benutzerliste als Excel-Liste herunterzuladen.

### Probleme behoben {#Issuesfixed-1}

**Kursregistrierungen**

* Wenn ein Administrator versucht, Kursregistrierungen mithilfe der Teilnehmerregisterkarte anzuzeigen, werden einige der registrierten Teilnehmernamen in einigen Fällen nicht angezeigt. Dieses Problem wurde nun behoben.

**Kurse hinzufügen**

* Wenn ein Autor Kenntnisse hinzufügt, die einen Leerraum am Ende des Namens haben, wird beim Hinzufügen von Kenntnissen ein Fehler angezeigt und der Kurs wird nicht gespeichert. Dieses Problem wurde nun behoben.

**Kurse nutzen**

* In einem geordneten Kurs konnten einige Teilnehmer beim Nutzen des Kurses nicht von einem Modul in ein anderes verschoben werden, da die Module nicht als abgeschlossen markiert wurden. Dieses Problem wurde nun behoben.
* In einem geordneten Kurs konnten Teilnehmer nicht durch die Module im Inhaltsverzeichnissen im normalen und neu aufgerufenen Modus navigieren. Dieses Problem wurde nun behoben.

**Fluidic Player**

* Wenn ein Benutzer Modulinhalte mit ausgeblendeten Rahmen/Folien hochgeladen hat, zeigte in einigen Fällen das Inhaltsverzeichnis auf der linken Seite die ausgeblendeten Rahmen/Folien an. Dieses Problem wurde nun behoben.

**Berichte**

* Die Zeit, die benötigt wird, um die Berichte zu laden, ist im aktuellen Update von Learning Manager länger. Dieses Problem wurde nun behoben.

+++

+++Update 24

Freigabedatum: 12. Oktober 2016.

### Verbesserungen {#Enhancements-6}

**Kursberichte**

* Bei Learning Manager-Konten, bei denen der Universal Unique Identifier (UUID) aktiviert ist, wird UUID im Kursregistrierungsbericht, in Teilnehmertranskripten und in den Punktzahlergebnissen für Quiz angezeigt.

### Probleme behoben {#Issuesfixed-2}

**Arbeitshilfen**

* Wenn ein Benutzer versuchte, über „Lernen“ > Arbeitshilfen zum Lernen“ > „Kurse“ zu navigieren, wurden in einigen Fällen Kurse nicht wie erwartet auf der Registerkarte „Lernen“ > „Kurse“ geladen. Dieses Problem wurde nun behoben.

**Benutzer hinzufügen**

* Wenn ein einziger Benutzer zur Learning Manager-Anwendung hinzugefügt wurde, erhielten einige Benutzer keine E-Mail-Benachrichtigung. Dieses Problem wurde nun behoben.
* Administratoren konnten die CSV-Datei nicht herunterladen, wenn der CSV-Upload-Prozess fehlschlägt. Dieses Problem ist behoben. Administratoren können die neueste CSV herunterladen, selbst wenn der CSV-Upload-Prozess fehlschlägt.
* Wenn die CSV-Datei importiert wird, nachdem selbstregistrierte Benutzerinformationen mit Groß- und Kleinbuchstaben geändert wurden, dann wurden selbstregistrierte Benutzerangaben nicht auf der Administrator-Benutzeroberfläche angezeigt. Dieses Problem wurde nun behoben.

**Kursberichte**

* In einigen Fällen wurden Quizergebnisse für Kurse nicht angezeigt, obwohl die Punktzahlen in den Teilnehmertranskripten angezeigt werden. Dieses Problem wurde nun behoben.

**Registrierungsberichte**

* In einigen Fällen wurden die Teilnehmereinschreibung-Berichte im Excel-Format nicht für Lernobjekte heruntergeladen. Dieses Problem trat auf, als nicht ASCII- oder Sonderzeichen in Lernobjektnamen verwendet wurden. Dieses Problem wurde nun behoben.

**Anmeldung für Benutzer**

* Bei der Einrichtung eines Kennworts während der Registrierung oder während der Zurücksetzung wurde keine Fehlermeldung angezeigt, obwohl das eingegebene Kennwort nicht der Kennwortrichtlinie entspricht. Dieses Problem wurde nun behoben.

**Kurseffektivität**

* In der lernrolle wurde die Kurseffektivität als eine der Filteroptionen **Sortieren nach** angezeigt, auch wenn ein Administrator die Kurseffektivität für Teilnehmer deaktiviert hat. Dieses Problem wurde nun behoben.

**Zertifizierungen**

* Wenn ein Administrator Teilnehmende aus einer sich wiederholenden Zertifizierung entfernt hat, wurde ein Fehler angezeigt und die Learning Manager-Anwendung funktionierte nicht mehr. Dieses Problem wurde nun behoben.

**Berichte**

* Wenn ein Administrator versucht, einen Zertifizierungsbericht mit der Option **Bis Datum** zu generieren, wurden die inaktiven Benutzer nicht im Bericht angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein Administrator auf den Link „Kursberichte“ auf der Registerkarte „Berichte“ > „Eigene Berichte“ klickt, wurde ein Dialogfeld ohne Schaltfläche zum Schließen angezeigt. Dieses Problem wurde nun behoben.

**Fluidic Player**

* Wenn ein Benutzer bei der Vorschau von Kursen als Administrator oder Autor den Vollbildmodus im Fluidic Player auswählt, wird der Bildschirm leer angezeigt. Dieses Problem wurde nun behoben.

**Unterstützung mehrerer Sprachen**

* Fragezeichen wurden anstelle von chinesischen Schriftzeichen in Reaktion auf API-Aufrufe vom Benutzer angezeigt. Dieses Problem wurde nun behoben.

**API-Ebene**

* Ein Fehler trat auf, wenn ein Benutzer versuchte, die Standardkatalog-ID mit der get/catalog/catalogId-API abzurufen. Eine Standardkatalog-ID kann z. B. „970_default“ lauten. Dieses Problem wurde nun behoben.

**Benutzeroberfläche**

* Einige kleinere Rechtschreibfehler wurden in der Learning Manager-Benutzeroberfläche für die Teilnehmerrolle behoben.

+++

+++Update 23

Freigabedatum: 19. September 2016.

### Probleme behoben {#Issuesfixed-3}

**Teilnehmertranskripte**

* Wenn mehr als zwanzig inaktive/gelöschte Teilnehmer in einem Konto vorhanden sind, wurden in einigen Fällen inaktive Teilnehmer über zwanzig nicht in der Suchdropdownliste des Dialogfelds „Teilnehmertranskripte“ angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein externes Benutzerkonto abgelaufen ist, wurden die Teilnehmer nicht im erstellten Teilnehmertranskript aufgeführt. Dieses Problem wurde nun behoben.

**Kataloge**

* Einige Kunden hatten ein Problem mit der Anzeige von Benutzergruppen in einem Katalog. Selbst wenn es mehr als zwanzig Benutzergruppen in einem Katalog gibt, wurden nur 20 Benutzergruppen angezeigt. Wir haben dieses Problem behoben, indem wir 200 Benutzergruppen auf einer Seite anzeigen.

+++

+++Update 22

Freigabedatum: 13. September 2016.

In dieser aktualisierte Version haben wir einige Backend-Probleme für Produkttechniker behoben, um das Kundenerlebnis zu verbessern.

### Probleme behoben {#Issuesfixed-4}

* Es ist ein Problem beim Moduldatenexport bei Teilnehmertranskripten aufgetreten, wobei falsche Daten exportiert wurden. Dieses Problem wurde nun behoben.
* Wenn ein Benutzer eine E-Mail-ID-Erweiterung mit mehr als vier Zeichen verwendet, wurde sie nicht unterstützt. Wenn beispielsweise eine E-Mail-ID <abcd@company.world> lautet, wurde sie nicht unterstützt, da die Erweiterung &quot;world&quot; länger als vier Zeichen umfasst hat. Jetzt haben wir das Problem behoben, um die Erweiterung, die länger als vier Zeichen ist, zu unterstützen.

+++

+++Update 21

Freigabedatum: 1. September 2016.

### Verbesserungen {#Enhancements-7}

**Kurseffektivität**

Jetzt können Administratoren die Funktion für die Effektivität des Kurses oder des Lernprogramms anpassen, um die Punktzahl für die Effektivität in der Teilnehmeransicht auszublenden.

**Benutzer hinzufügen**

Learning Manager hat die Höchstgrenze der externen Selbstregistrierungen auf 5 Ziffern erhöht.

**Berichte**

Alle heruntergeladenen Bericht- und Teilnehmerlisten für alle Lernobjekte zeigen gelöschte Benutzer jetzt mit einer deutlichen Markierung für gelöschte Benutzer an.

### Probleme behoben {#Issuesfixed-5}

**Lebenszyklus von Kursen**

Wenn ein Autor einen gemeinsam genutzten Kurs bearbeitet, um geänderte Modulinformationen zu aktualisieren, wurde in einigen Fällen eine Warnmeldung angezeigt, das Benutzer keine Bearbeitung durchführen können, da vorherige Änderungen gerade verarbeitet werden. Dieses Problem wurde nun behoben.

**Unterstützung mehrerer Sprachen**

In einigen der Funktionen der Learning Manager-Benutzeroberfläche wurden die Nachrichten für den Benutzer nicht in die entsprechende Sprache übersetzt oder angezeigt. Dieses Problem wurde nun behoben.

**Benutzer hinzufügen**

* Wenn ein gelöschter Benutzer als einzelner Benutzer hinzugefügt wird, wurde der Benutzer nicht auf die Benutzergruppe „Alle Benutzer“ standardmäßig hinzugefügt. Dieses Problem wurde nun behoben.
* Eine begrenzte Anzahl von Profilen wurde in den Dialogfeldern der externen Registrierungs- und Selbstregistrierungsprofiländerungen angezeigt. Seitenumbruch ist jetzt implementiert.

**Arbeitshilfen**

Wenn ein Teilnehmer auf die Registerkarte „Arbeitshilfen“ im Teilnehmerkonto zugriff, wurde eine Fehlermeldung angezeigt: „Diese Arbeitshilfe ist nicht mehr in Ihrer Liste vorhanden“, bevor der Inhalt geladen wurde. Dieses Problem wurde nun behoben.

**Kataloge**

Beim Hinzufügen von Kursen als Inhalte in den Katalog, funktionierte während der Katalogerstellung der Filter „Sortieren nach“ nicht wie erwartet. Dieses Problem wurde nun behoben.

**Einstellungen**

Wenn ein Administrator eine Unterdomäne verwendet, die bereits über ein anderes Konto verwendet wurde, wurde in den Kontoeinstellungen dem Administrator keine Fehlermeldung angezeigt. Dieses Problem wurde nun behoben.

**API-Ebene**

* Wenn „Manager einbeziehen“ beim Abrufen von Benutzern verwendet wird, wird die vollständige Hierarchie von Managern sofort abgerufen, anstelle des Managers des Benutzers. Dieses Problem wurde nun behoben.
* Wenn ein Benutzer mit Teilnehmerautorisierungsberechtigungen versucht, Benutzer hinzuzufügen, wurde eine allgemeine Fehlermeldung angezeigt. Dieses Problem wurde behoben und eine Nachricht „Unberechtigter Zugriff“ wird dem Teilnehmer jetzt angezeigt.
* Wenn ein Benutzer versucht, einen vorhandenen Benutzer in einer Benutzergruppe zu löschen, wurde die Fehlermeldung 204 angezeigt. Dieses Problem wurde jetzt behoben, indem eine entsprechende Fehlermeldung für den Benutzer angezeigt wird, dass die Gruppe mindestens einen Benutzer umfassen muss.
* Wenn der Bereich am Anfang des Namens vorhanden ist, wurde er beim Anzeigen des Benutzernamens in GET/Benutzer-API zugeschnitten. Dieser Fehler wurde nun behoben.
* Die Entwurfskurse wurden auch zurückgegeben, wenn der Administrator versuchte, alle Kurse abzurufen.Diese Entwurfskurse sollen für den Autor privat sein. Dieses Problem ist nun behoben, Entwurfskurse werden nicht zurückgeben.

**Adobe Connect-Integration**

* Bei einigen virtuellen Klassenzimmer-Sitzungen von Adobe Connect wurde die Teilnahme nach der Sitzung nicht automatisch vermerkt. Das Problem trat nur auf, wenn eine Anmelde-ID anstatt einer E-Mail-ID vom Kursleiter für die Anmeldung verwendet wurde. Dieser Fehler wurde nun behoben.
* In einigen Fällen wurde der Kursleitername mehrmals in der Kursleiter-Dropdownliste bei der Erstellung eines virtuellen Klassenzimmermoduls in Adobe Connect angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 20

Freigabedatum: 22. August 2016.

### Verbesserungen {#Enhancements-8}

**API-Ebene**

Im Rahmen dieses Updates haben wir folgende neue APIs hinzugefügt, um einige unserer Kunden-Anforderungen zu erfüllen:

1. Benutzer VERÖFFENTLICHEN
1. Benutzer LÖSCHEN
1. Benutzergruppen ABRUFEN
1. GET userGroups /{id}
1. Benutzergruppen im DELETE /{id}/Users
1. POST userGroups /{id}/Users
1. /users/userId/userGroups ABRUFEN

Wir haben auch das vorhandene Benutzermodell mit folgenden Zusätzen erweitert:

1. Managermodell wurde als Verhältnis zum Benutzermodell hinzugefügt
1. userGroupId wurde als neuer Parameter GetUsers hinzugefügt

**Teilnehmertranskript**

Wenn ein Benutzer ein Teilnehmertranskript für einen Teilnehmer erstellt, wurde das Popupdialogfeld nur sehr kurz angezeigt und wurde ohne Aufforderung nach einer Benutzeraktion wieder ausgeblendet. Wir haben die Benutzererfahrung verbessert indem wir ein Popupmenü bereitgestellt haben, in dem der Benutzer aufgefordert wird, auf „OK“ zu klicken.

**Adobe Connect-Integration**

Anmelde-ID wird als neues optionales Feld in den Adobe Connect-Integrationseinstellungen für die Benutzer bereitgestellt, die nicht ihre E-Mail-ID zur Anmeldung verwenden.

### Probleme behoben {#Issuesfixed-6}

**Kursberichte**

* Wenn ein Kursmodul aus Fragen des offenen Typs oder nur Umfragefragen besteht, wurde ein leerer Quizergebnisbericht angezeigt, wenn er exportiert wurde. Dieses Problem wurde nun behoben.
* In einigen Fällen wurde der Quizergebnisbericht nicht heruntergeladen, wenn ein Benutzer den Link „Quizergebnisse exportieren“ verwendet hat. Dieses Problem wurde nun behoben.

**Kurse erstellen**

Die Seite „Einstellungen“ in der Autorenrolle wurde nicht angezeigt, wenn Kenntnisse, die mit diesem Kurs verknüpft waren, vom Administrator eingestellt wurden. Dieses Problem wurde nun behoben.

**Intelligente Registrierung**

Das Suchfeld unterstützte keine Sonderzeichen und damit wurden die Suchergebnisse nicht angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 19

Freigabedatum: 11. August 2016.

### Verbesserungen {#Enhancements-9}

**Intelligente Registrierung**

Die Leistung der Suchmaschine wurde verbessert, um genauere Suchergebnisse bereitzustellen.

**Adobe Connect-Integration**

Der Vorgang für die Integrationsanforderungsbestätigung/-authentifizierung wurde in der Learning Manager-Anwendung verbessert.

### Probleme behoben {#Issuesfixed-7}

**Benutzer hinzufügen**

* Bei einer großen Zahl von Learning Manager-Benutzern kam es zu einer Verzögerung beim Laden der Seite mit Benutzern und Benutzergruppen. Dieses Problem wurde nun behoben.
* Nachdem der Administrator das Hochladen der CSV-Datei mit neuen Benutzern abgeschlossen hat, wurde die Liste von Benutzern auf der Seite nicht mit neuen Benutzern aktualisiert, bis die Seite aktualisiert wurde. Dieses Problem wurde nun behoben.
* Wenn Sie mithilfe der CSV Benutzer importiert haben, wurde der Benutzer-ID-Wert auf der Seite durch die E-Mail-ID ersetzt. Dieses Problem wurde nun behoben.

**Benutzergruppen erstellen**

In einigen Fällen wurde die Anzahl von Benutzern nicht auf der Seite der Standardbenutzergruppen in Learning Manager angezeigt. Dieses Problem wurde nun behoben.

**Teilnehmertranskript**

Attributwerte der aktiven Felder wurden in den Teilnehmertranskripten für Zertifizierungen falsch angezeigt. Dieses Problem wurde nun behoben.

**Kontoübergreifende gemeinsame Nutzung**

In einem Szenario, in dem ein Kontoadministrator einen Kurskatalog mit dem Empfänger und dem aktualisierten Test oder dem Vorbereitungsmodul freigegeben hat, wurden der Inhalt des Vorbereitungs- oder Testmoduls im Inhaltsmodul für den Empfänger abgespielt. Dieses Problem wurde nun behoben.

**Designs und Marken**

Wenn ein Administrator ein Design der Anwendung mithilfe des Live-Vorschau-Widgets ändert und seine/ihre Rolle ändert, funktionierte das Live-Vorschau-Widget nicht wie erwartet in einer neuen Rolle. Dieses Problem wurde nun behoben.

**Unterstützung mehrerer Sprachen**

Wenn ein Administrator die Sprache der Anwendung auf vereinfachtes Chinesisch oder Spanisch änderte, wurden einige Menüinhalte im linken Bereich, in den Online-Anweisungen und Popupmenümeldungen nicht in aussagekräftigen Wörter oder Sätzen angezeigt. Dieses Problem wurde nun behoben.

**Fluidic Player**

* Wenn ein Autor einen Kurs mit AICC- oder Tin Can-Inhalt erstellte und versuchte, den Inhalt in der Vorschau anzuzeigen, wurde der Inhalt nicht abgespielt. Dieses Problem wurde nun behoben.
* Modulvorschau funktionierte nicht beim Erstellen eines Kurses oder beim Bearbeiten des Kurses von einem Autor. Dieses Problem wurde nun behoben.

**Kataloge**

Wenn ein Teilnehmer, auf Kataloge/Lernprogramme-URLs direkt im Browser zugreifen wollte, wurde er zu Kursen umgeleitet. Dieses Problem wurde nun behoben.

**Salesforce-Integration**

* Nach dem Herstellen einer Verbindung zu Salesforce oder FTP, wurden auf der Seite „Attribute zuordnen“ die Dropdown-Pfeile für die Felder nicht in IE, Edge und Safari angezeigt. Es wurden auch einige Popupmenümeldungen nicht in Arbeitsabläufen angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein Administrator versuchte, die .csv-importierten Daten im FTP-Connector zu synchronisieren, schlug in einigen Fällen die Synchronisierung mit replizierten Einträgen fehl. Dieses Problem wurde nun behoben.

**API-Ebene**

* Wenn ein Administrator einen externen Teilnehmer autorisierte, die OAuth-Authentifizierung zu verwenden, konnten sich die externen Teilnehmer manchmal nicht bei der Anwendung anmelden. Dieses Problem wurde nun behoben.
* Wenn es einen API-Aufruf für Teilnehmer-Arbeitshilfen gibt, wurden manchmal nicht autorisierte Zugriffsfehler angezeigt. Dieses Problem wurde nun behoben.

**Einstellungen**

Wenn ein automatischer Zeitplan auf der Seite „In Datenquellen“ festgelegt und gespeichert wird, wird er manchmal auf den alten Status zurückgesetzt. Dieses Problem wurde nun behoben.

**Berichterstellung für Benutzergruppe**

Benutzergruppewerte im Filter wurden nicht befüllt, wenn Berichtstyp als „Benutzerdefiniert“ gewählt wurde. Dieses Problem wurde nun behoben.

**Adobe Connect-Integration**

Ungeeigneter Überschriftenname wurde für Adobe Connect-Integration angezeigt, nachdem die Verbindung erfolgreich abgeschlossen wurde. Der Text für die Seitenüberschrift wurde korrigiert.

**Berichte**

Manchmal Selbst wenn die Option &quot;Daten für die aktuellen Werte&quot; ausgewählt wurde, wurden die neuesten Daten manchmal nicht in den Berichten angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 18

Freigabedatum: 31. Juli 2016.

## Neue Funktionen und Verbesserungen {#newfeaturesandenhancements}

Eine Liste der neuen Funktionen und Verbesserungen im Juli-Update von Learning Manager finden Sie unter [Neue Funktionen](../whats-new.md).

Einige der Verbesserungsfunktionen werden als Referenz nachfolgend aufgeführt.

**Teilnehmertranskript**

Learning Manager bietet eine Funktion zum Generieren von Transkripten für die Learning Manager-Teilnehmenden in Ihrem Unternehmen. Weitere Informationen finden Sie im Hilfeinhalt zur [Funktion für Teilnehmertranskripte](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md).

**Abzeichen als PDF exportieren**

In Learning Manager können Sie Ihre Abzeichen als PDF-Dateien exportieren. Weitere Informationen finden Sie im [Inhalt der Abzeichenfunktion](../administrators/feature-summary/badges.md).

**Quizpunktzahl für Module**

Sie können Quizpunktzahlen für Klassenzimmer, virtuelle Klassenzimmer und Aktivitätsmodule hinzufügen.

**Benutzer hinzufügen**

* Sie können Teilnehmer von einer Selbstregistrierungsgruppe in eine andere Gruppe verschieben.
* Sie können Benutzer aus einer externen Gruppe in eine andere externe Gruppe verschieben.
* Sie können einen Benutzer der externen Gruppe als Manager der gleichen dynamischen Gruppe erstellen.
* Nachdem Sie Learning Manager eine externe Benutzergruppe hinzugefügt haben, können Sie auch den Registrierungsprozess für externe Benutzer anhalten. Sie können zu jedem beliebigen Zeitpunkt die Sperre (Pause) wieder aufheben, indem Sie die Option „Fortsetzen“ wählen.
* Jetzt können Sie den Namen und die E-Mail-Adresse der Teilnehmer bearbeiten.

**Selbstregistrierung**

Teilnehmer können auch die Registrierung für sich selbst in den Lernobjekten wie Kurs, Lernprogramm oder Zertifizierung aufheben. Teilnehmer können jedoch nicht die Registrierung in einem Lernobjekt aufheben, nachdem sie ein Lernobjekt abgeschlossen haben.

**Verwenden von Lernobjekten**

Jetzt können Administratoren eine Lernaktivität von Teilnehmern als abgeschlossen markieren.

**Berichte**

* Sie können Kurse, Lernprogramme oder Zertifikatberichte abonnieren. Sie können auch einzelne Kursberichte für Daten wie Quizpunktzahlen und Teilnehmerstatus abonnieren. Diese Abonnements werden an Ihre E-Mail-ID, wie im Learning Manager-Konto registriert, gesendet. Sie können diese E-Mail-Adresse ändern.
* Wenn Sie einen Zertifizierungsregistrierungsbericht exportieren, wird eine neue Spalte mit dem Namen **Fälligkeitsdatum** exportiert. Durch diese Spaltendaten wissen Administratoren, welche Teilnehmer ihre Lernobjekttermine verpasst haben.

**E-Mail-Vorlagen**

Jetzt können Sie die Kopfzeile von E-Mail-Vorlagen bearbeiten.

+++

+++Update 17

Freigabedatum: 15. Juni 2016.

### Probleme behoben {#Issuesfixed-8}

**Benutzer hinzufügen**

Bei einer großen Zahl von Learning Manager-Benutzern kam es zu einer Verzögerung beim Laden der Seite mit Benutzern und Benutzergruppen. Dieses Problem wurde nun behoben.

**Benutzergruppen erstellen**

In einigen Fällen wurde die Anzahl von Benutzern nicht auf der Seite der Standardbenutzergruppen in Learning Manager angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 16

Freigabedatum: 10. Juni 2016.

## Problem behoben {#Issuefixed-1}

Einige Kunden haben Probleme bei der Verwendung der Funktion zur einmaligen Anmeldung in Learning Manager. Dieses Problem wurde behoben, indem die entityId des Learning Managers auf eine URL (<https://learningmanager.adobe.com>) verweist anstatt auf ein Schlüsselwort. Learning Manager entspricht der SAML 2.0-Spezifikation.

+++

+++Update 15

Freigabedatum: 25. Mai 2016

### Verbesserungen {#Enhancements-10}

**Zertifizierungen/Lernprogramme**

* In der Teilnehmerregistrierungsliste für Zertifizierungen und Lernprogramme, wird der vollständige Name (Vor- und Nachname) von Teilnehmern angezeigt. Früher wurden nur Vorname von Teilnehmern angezeigt.
* Kenntnisse mit den höchsten Credits für eine Stufe werden aus der Liste der Kurse in den Zertifizierungen/Lernprogrammen ausgewählt und auf Karten als Kenntnisse für Zertifizierungen/Lernprogramme angezeigt. Wenn mehrere Kurse mit demselben Wert für Credits vorhanden sind, werden sie in alphabetischer Reihenfolge angezeigt. Früher wurden die Namen der Kenntnisse für Zertifizierungen/Lernprogramme nach dem Zufallsprinzip aus einer Liste der entsprechenden Kurse ausgewählt.

**CSV importieren**

Für die Funktion „Auto Upload“ (automatisch hochladen) von CSV unter Verwendung von FTP erhalten Administratoren eine E-Mail-Benachrichtigung, wenn ein Fehler beim Hochladen der CSV auftritt.

**Externe Partner hinzufügen**

Wenn externe Teilnehmer die Registrierungsseite mit einer externen Profils-URL besuchen, wird der Name des externen Profils auf der Registrierungsseite zur besseren Identifizierung angezeigt.

### Probleme behoben {#Issuesfixed-9}

**Kurse in der Vorschau anzeigen und veröffentlichen**

* Wenn Sie einen Kurs in der Vorschau anzeigen, der von der Captivate als SCORM+SWF-Inhalt mit der Variablen `code $$cpQuizInfoStudentName$$` hochgeladen wurde, wurde in der Autorenrolle ein Nullwert für die Variable angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein Presenter-Kurs mit einem Titel, der ein Apostroph (&#39;) enthält im Lern-Manager veröffentlicht und angezeigt wird, werden Fragezeichen (???) wurde früher im Inhaltsverzeichnis angezeigt. Dieses Problem wurde nun behoben.

**Zertifizierungen**

* Wenn eine Zertifizierung mit einem Katalog verknüpft ist, und wenn die Zertifizierung sich wiederholt, wird sie in allen zugehörigen Katalogen angezeigt. Früher gab es einige Fälle, in denen Benutzer die wiederkehrenden Zertifizierungen in ihren Katalogen nicht angezeigt konnten.
* Wenn ein Administrator beim Erstellen von Zertifizierungen den Wert **Tage bis zum Abschluss** eingibt, der größer als oder gleich der Gültigkeitsdauer der Zertifizierung ist, wird eine Warnmeldung angezeigt. Früher wurde dem Administrator die Warnung nicht angezeigt.
* Die Zertifizierungs **gültigkeit** wird für Benutzern in Monaten angezeigt. Früher wurde der Basiswert in Jahren angezeigt.

**Lernprogramme definieren**

Das Datum wird nicht für standardmäßige Lernprogramminstanzen angezeigt. Früher wurde ein vordefiniertes Datum angezeigt, das für die Benutzer möglicherweise nicht relevant ist.

**Kurse mit Modulen erstellen**

* Wenn ein Autor ein Modul eines gemischten Kurses aktualisierte, wurde die Anwesenheitsseite nicht in der Administratorrolle angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein Name einer Kursinstanz einen Doppelpunkt (:) enthält, schlug die Exportaktion für die Teilnehmerliste fehl. Dieses Problem wurde nun behoben.

+++

+++Update 14

Freigabedatum: 4. Mai 2016

### Verbesserungen {#Enhancements-11}

**Kataloge**

Wenn ein Teilnehmer auf einen Katalog zugriff, wechselt der Standardfokus zwischen den Registerkarten je nach der Verfügbarkeit von Lernobjekten in der folgenden Reihenfolge: 1. Kurse 2. Programme 3. Zertifizierungen und 4. Arbeitshilfen. Beispiel: Wenn die Kurse nicht auf der Registerkarte „Kurse“ für diesen Teilnehmer verfügbar sind, wechselt der Fokus zum nächsten Lernobjekt, was „Programme“ lautet, wenn es Lernprogramme gibt.

**Kontoeinstellungen**

Eine Feedbackoption wird im Bestätigungsdialogfeld der Kontodeaktivierung bereitgestellt, wenn ein Administrator ein Konto deaktivieren will.

### Probleme behoben {#Issuesfixed-10}

**Berichte exportieren**

* Export der Teilnehmerliste schlug fehl, wenn sich viele Benutzern bei einem Lernprogramm angemeldet haben. Dieses Problem wurde nun behoben.
* Wenn ein Kurs zwei Instanzen mit demselben Namen hat und der Name der Instanz lang ist, wurden zwei Arbeitsblätter nicht in der exportierten Excel-Datei erstellt. Dieses Problem wurde nun behoben.

**Massenregistrierung**

Wenn sich viele Teilnehmer bei den Lernobjekten wie Lernprogrammen, Kursen, Zertifizierungen, Arbeitshilfen und Lernplänen registrierten, schlug die Registrierung fehl. Dieses Problem wurde nun behoben.

+++

+++Update 13

Freigabedatum: 20. April 2016

### Probleme behoben {#Issuesfixed-11}

**Kurse mit Modulen erstellen**

Wenn ein Modulinhalt mit einem langen Dateinamen hochgeladen wurde, gab es Probleme mit dem Erscheinungsbild von Schaltflächen. Die Option zur Modulaktualisierung und zum Löschen funktionierten nicht wie erwartet. Dieses Problem wurde nun behoben.

**CSV importieren**

Entsprechend der Anforderung von Kunden aus den USA, wurde die automatische Upload-Zeit für FTP CSV von Mitternacht GMT auf Mitternachts PST geändert.

**Berichte exportieren**

Das Exportieren von Registrierungsdaten schlug fehl, wenn einer der registrierten Teilnehmer gelöscht wurde, nachdem er den Kurs genutzt hatte. Dieses Problem wurde nun behoben.

**E-Mail-Vorlagen**

* Die Wort **partner,** die verwendet wurden, um externe Gruppen zu repräsentieren **&#x200B;**&#x200B;wurden **&#x200B;**&#x200B;aus dem Text und dem Titel der E-Mail-Vorlagen entfernt. Externe Gruppen werden nicht unbedingt Partner genannt.\
  **Hinweis:** Diese aktualisierte Vorlage wird nicht angezeigt, wenn die Standardvorlage bereits geändert wurde. Um die aktualisierte Vorlage anzuzeigen, klicken Sie auf **Auf Original zurücksetzen** im Dialogfeld **Vorlagenvorschau**.

* URL kann in der E-Mail, die von den Administratoren erhalten wird, nicht angeklickt werden, wenn E-Mail-Vorlagen **Profil erstellt (Selbstregistrierung)** und **Profil erstellt (Externe/Partner)** bearbeitet werden. Dieses Problem wurde nun behoben.

+++

+++Update 12

Freigabedatum: 7. April 2016

### Verbesserungen {#Enhancements-12}

**Arbeitshilfen**

Arbeitshilfen mit einer URL erstellen Sie können einen URL-Namen bei der Erstellung von Arbeitshilfen erwähnen und Arbeitshilfen erstellen, wenn Sie einen vorhandenen Onlineinhalt in Form von Aufgabenhilfen verwenden möchten.

**Teilnehmer hinzufügen**

Die Bearbeitung der Daten von einem einzelnen Benutzer, wie Name, E-Mail-Adresse, Profil und die Bearbeitung des Namens des Managers sind zulässig. Alle entsprechenden Benutzergruppen werden mit den neuesten Benutzerdaten aktualisiert.

**Berichte exportieren**

Name des Managers, Name des Lernobjekts und benutzerdefinierte nicht eindeutige Wertspalten aus CSV werden der exportierten Teilnehmerliste für Lernobjekte hinzugefügt. Früher wurden nur die grundlegenden Informationen von Teilnehmern wie Name, Datum, E-Mail und Status angezeigt.

**Externe Partner hinzufügen**

In der Learning Manager-Anwendung können sich externe Teilnehmer nicht bei der Anwendung anmelden, nachdem ihr Konto abgelaufen ist. Externe Partner können ihren Kontostatus in der Anwendung angezeigt.

**Zertifizierungen**

Sie können Zertifizierungen in Monaten verlängern, indem Sie den Wert im Feld **Gültigkeit** verwenden. Früher war die Zertifizierungserneuerung nur in Jahre zulässig.

### Probleme behoben {#Issuesfixed-12}

**Ankündigungen**

Bei der Anmeldung als Administrator funktionierte der Seitenumbruch nicht auf der Seite „Ankündigungen“. Dieses Problem wurde nun behoben.

**Lernprogramme und Pläne**

* Wenn ein Benutzer versucht, ein Kursmodul in einem Lernprogramm zu überspringen wurde keine Fehlermeldung angezeigt. Dieses Problem wurde nun behoben. Eine Fehlermeldung **Module können nicht übersprungen werden** wird angezeigt.
* Kurse wurden nicht zu Lernprogrammen hinzugefügt, wenn Seitenumbruch in der Kursliste durchgeführt wird. Dieses Problem wurde nun behoben.
* **Registerkarte &quot;Eingestellt**&quot; wurde zweimal in &quot;Lernprogramme&quot; > &quot;Instanzen&quot; angezeigt. Dieses Problem wurde nun behoben.

**Arbeitshilfen**

* Wenn ein Teilnehmer Arbeitshilfen von der Registerkarte **Lernen** entfernt, funktionierte die **Namens** sortierung nicht wie erwartet, bis die Seite aktualisiert wurde. Dieses Problem wurde nun behoben.

* Wenn eine Arbeitshilfe Teil mehrerer Kurse war, wurden die Kurse nicht in der Liste „Arbeitshilfen“ angezeigt. Dieses Problem wurde nun behoben.
* Wenn ein Teilnehmer mit dem Browser ein- oder auszoomt, funktionierte der Seitenumbruch für die Liste „Arbeitshilfen“ nicht wie erwartet. Dieses Problem wurde nun behoben.

**Kurse nutzen**

* Wenn ein Teilnehmer mit dem Browser ein- oder auszoomt, funktionierte der Seitenumbruch für die Liste „Arbeitshilfen“ nicht wie erwartet. Dieses Problem wurde nun behoben.

**Kenntnisse erstellen**

Bei der Teilnehmeranmeldung hat die Quickinfo des Kenntnisnamens in **Kenntniskarte** nicht den vollständigen Namen angezeigt. Dieses Problem wurde nun behoben.

**Externe Partner hinzufügen**

* Eine Textnachricht wurde auf der Seite für die Registrierung für externe Benutzer als hinzugefügt. **Benutzer müssen sich zuerst registrieren und für spätere Anmeldungen einen Benutzernamen und ein Kennwort erstellen**.

**Benutzerbenachrichtigungen**

* Wenn ein externer Teilnehmer auf den Link **Anmerkungen öffnen** in der E-Mail-Benachrichtigung &quot;Kurs erneut aufrufen&quot; klickte, wurde der Player geöffnet, aber das Bedienfeld &quot;Anmerkungen&quot; funktionierte nicht. Dieses Problem wurde nun behoben.
* Wenn ein externer Teilnehmer versuchte, die Vorbereitungs- oder Testmodule mit dem Link **Anmerkungen öffnen** in der E-Mail-Benachrichtigung „Kurs erneut aufrufen“ öffnet, war der Inhalt für Anmerkungen nicht sichtbar. Dieses Problem wurde nun behoben.

**Kurse mit Modulen erstellen**

Wenn ein Administrator versuchte, Teilnehmer bei einem gemischten Kurs zu registrieren, der ein abgelaufenes Klassenzimmermodul enthält, wurde das Dialogfeld für die Registrierung nicht geöffnet. Dieses Problem wurde nun behoben.

**Berichte exportieren**

Wenn der Fragentext länger als 255 Zeichen enthält und für Format SCORM 1.2 aktiviert ist, dann hat die Quizweitergabe dieser Fragen nicht funktioniert. Dieses Problem wurde nun behoben.

+++

+++Update 11

Freigabedatum: 15. März 2016

### Probleme behoben {#Issuesfixed-13}

**Kurse mit Modulen erstellen**

* Wenn Sie bei der Administratoranmeldung eine neue Instanz für Kurse von der Registerkarte **Eingestellt** erstellen, wurde ein Fehler angezeigt. Dieses Problem wurde nun behoben.
* Bei der Administratoranmeldung von lokalisiertem Inhalt waren bei der Registrierung von Teilnehmern die Aktionen- und Registrierungsbildschirm-Layouts verzerrt. Dieses Problem wurde nun behoben.
* Wenn ein Autor Klassenzimmer oder virtuelle Klassenzimmermodule erstellt, wurde der Standardmonat des Kalenders als Januar 2015 angezeigt. Dieses Problem wurde behoben, um das aktuelle Datum standardmäßig anzuzeigen.
* Wenn ein Kursinstanzname aus einen Vorwärts- oder Rückwärtsschrägstrich besteht, schlug die Exportaktion der Teilnehmerliste fehl. Dieses Problem wurde nun behoben.

**Ankündigungen**

Wenn ein Teilnehmer die Maus über eine Videoankündigung bewegt, änderte sich der Cursor nicht in einen Zeigefinger wie erwartet. Dieses Problem wurde nun behoben.

**Benutzerbenachrichtigungen**

Wenn ein externer Teilnehmer auf den Link **Anmerkungen öffnen** in der E-Mail-Benachrichtigung &quot;Kurs erneut aufrufen&quot; klickte, funktionierte das nicht. Dieses Problem wurde nun behoben. Dieser Link öffnet den Player mit Anmerkungen, selbst wenn der Benutzer nicht bei Learning Manager angemeldet ist.

**Unterstützung für Deutsch und Französisch**

Die Hilfe-URLs in der CSV-Upload-Funktion gingen in den englischen Hilfe-Inhalt über. Dieses Problem wurde nun behoben.

**Kurse in der Vorschau anzeigen und veröffentlichen**

Wenn Sie Presenter 10 und 11 TinCan API (SWF/HTML) in der Autorenanmeldung in der Vorschau anzeigen, funktionierte der Inhalt nicht. Dieses Problem wurde nun behoben.

**Anpassbare E-Mails**

Die Titelnamen in den E-Mail-Vorlagen waren nicht geeignet. Der Inhalt wird in den Vorlagentiteln aktualisiert, damit sie lesbar waren.

**Arbeitshilfen**

Im Internet Explorer 11 wurden der Arbeitshilfename und das Symbol verzerrt in der Vorschau für Autoren und Administratoren angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 10

Freigabedatum: 28. Februar 2016.

## Neue Funktionen {#Newfeatures-2}

### Arbeitshilfen

Die Arbeitshilfen sind ein Repository mit Schulungsinhalten, das den Teilnehmern ohne Registrierung oder Abschlusskriterien zur Verfügung steht. Die Teilnehmer können auf diese Arbeitshilfen zurückgreifen, wenn sie bei Aktivitäten oder Aufgaben im Unternehmen Unterstützung benötigen. Administrator kann die Anzahl der Downloads pro Arbeitshilfe verfolgen.

Weitere Informationen zu dieser Funktion finden Sie in der [Hilfe zu Arbeitshilfen](../learners/feature-summary/job-aids.md).

### Ankündigungen

Eine Ankündigung ist eine Multimedia-Nachricht (Text, Bild oder Video), die ein Administrator erstellen und an eine definierte Gruppe von Benutzern übermitteln kann. Sie können Ankündigungen verwenden, um Teilnehmer zu Schulungen zu motivieren und damit eine Lernkultur zu erzeugen.

Weitere Informationen zu dieser Funktion finden Sie in der Hilfe zu [Ankündigungen](../learners/feature-summary/announcements.md).

### Unterstützung für Tin Can API

Adobe Learning Manager unterstützt die Tin Can API-Spezifikation (auch als Experience API oder xAPI bezeichnet). Sie können mit Tin Can API kompatiblen Inhalt in ähnlicher Weise hochladen und verfolgen, wie Sie SCORM- und AICC-Inhalt verfolgen.

Weitere Informationen erhalten Sie beim Adobe Support-Team.

### Abfolge von Kursen

Sie können einen Lernpfad erstellen, indem Sie automatisch einen Anschlusskurs oder eine beliebige andere Lernaktivität zuweisen.

Ereignisse für Lernpläne wurden aktualisiert. Eine Reihe neuer Ereignisse wurde hinzugefügt. Weitere Informationen finden Sie unter [Lernpläne](../learners/feature-summary/learning-programs.md).

### Anmerkungserinnerung

Wenn Sie bei der Bearbeitung eines Kurses Anmerkungen verfassen, erinnert Learning Manager Sie nach 15 Tagen mit einer entsprechenden Benachrichtigung daran, Ihre Anmerkungen zu überprüfen.

### Gamification für Gruppen

Administratoren können den Umfang der Gamification definieren, indem sie die Bereichseinstellungen ändern. Sie können die Gamification selektiv für Benutzer, Gruppen oder Standorte mit ähnlichem Profil aktivieren. Weitere Informationen finden Sie unter [Gamification](../learners/feature-summary/gamification.md)-Funktion.

### Unterstützung für Deutsch und Französisch

Die Learning Manager-Anwendung steht auf Deutsch und Französisch zur Verfügung. Sie können die Sprachen für Feedback, Kursinstanzen und Kommunikation anpassen.

### Verbesserungen {#Enhancements-13}

Für die bestehenden Funktionen von Learning Manager wurden erhebliche Verbesserungen vorgenommen. Zu den wichtigsten Verbesserungen gehören:

### CSV importieren

Wenn Sie Benutzer entfernen, können Sie nicht dieselben Benutzer wieder der Anwendung hinzufügen. Sie können jedoch den gelöschten Benutzer mithilfe des CSV-Upload-Prozesses hinzufügen. An der Einschränkung für obligatorische Felder in der Funktion für den CSV-Upload wurden erhebliche Änderungen vorgenommen. Weitere Informationen finden Sie unter [Häufige Fragen zu CSV](/help/migrated/administrators/feature-summary/add-users-user-groups.md#bulk-upload-internal-users).

### Kurslistenansicht

Standardmäßig können Sie Kurse als Karten anzeigen. In dieser Version wurde eine Listenansicht eingeführt. Durch Klicken auf das Symbol mit den drei Linien neben dem Suchfeld können Sie die Ansicht wechseln.

### Kurse löschen

Sie können jetzt Kurse im Entwurfs- und eingestellten Zustand löschen. Weitere Informationen finden Sie unter [Kurse](../administrators/feature-summary/courses.md). Wenn ein Lernobjekt gelöscht wird, werden alle Berichtsdaten ebenfalls gelöscht. Wenn ein Kurs gelöscht wird, der Bestandteil eines anderen Lernobjekts war, wird dem Benutzer eine entsprechende Meldung angezeigt.

**Lernprogramme und Pläne**

Sie können die Reihenfolge festlegen, in der Teilnehmer Kurse innerhalb von Lernprogrammen nutzen dürfen. Sie können jetzt Kurse im Entwurfs- und eingestellten Zustand löschen. Wenn ein Lernobjekt gelöscht wird, werden alle Berichtsdaten ebenfalls gelöscht.

**Zertifizierungen**

Sie können Zertifizierungen im Entwurfs- und eingestellten Zustand löschen. Wenn ein Lernobjekt gelöscht wird, werden alle Berichtsdaten ebenfalls gelöscht.

**Bewertung für Kurseffektivität**

Bei der Administratoranmeldung können Sie L1- und L3-Feedback für alle Kurse exportieren.

**Kurse mit Modulen erstellen**

Sie können zwingend festlegen, dass Teilnehmer vor der Bearbeitung eines Kurses zunächst alle Voraussetzungen erwerben.

**Benutzerbenachrichtigungen**

Teilnehmer erhalten eine Benachrichtigung, wenn sie sich bei einem Lernprogramm selbst registrieren.

**Klassenzimmermodule (ILT)**

Sie können Klassenzimmerkurse für ein Datum in der Vergangenheit erstellen. Mit dieser Funktion können Unternehmensadministratoren ältere Kursinformationen zu Klassenzimmern in Learning Manager eingeben und Berichte generieren.

**Berichte exportieren**

Teilnehmerbericht wurde verbessert. Sie können Name, E-Mail, Status des Lernobjekts, Registrierungskriterien, Registrierungsdatum, Abschlussdatum und Startdatum im Bericht anzeigen.

**Externe Partner hinzufügen**

Nachdem Sie die externen Teilnehmenden beim Learning Manager-Konto registriert haben, können Sie gegebenenfalls auch die Anzahl der Teilnehmenden verkleinern. Sie können jedoch die Teilnehmer nicht soweit reduzieren, dass die verwendete Anzahl von Lizenzen überschritten wird. Als Behelfslösung können Sie die registrierten Teilnehmer zunächst löschen und mit der erforderlichen Anzahl von Lizenzen melden Sie sich erneut an.

### Probleme behoben {#Issuesfixed-14}

**Teilnehmeranwesenheit**

Anwesenheitsblatt in der Administratoransicht zeigt den vollständigen Namen des Mitarbeiters, wenn er verfügbar ist. Früher wurde nur der Vorname von Teilnehmern angezeigt.

**Lernprogramme und Pläne**

Alle Kurse in Lernprogrammen werden in der erwarteten Reihenfolge angezeigt. Früher gab es Probleme mit der Reihenfolge von Kursen in einem Lernprogramm. Dieses Problem wurde nun behoben.

**Teilnehmer hinzufügen**

Wenn ein vorhandener selbstregistrierter Benutzer versucht, sich mithilfe des Selbstregistrierungsvorgangs erneut anzumelden, wird eine entsprechende Meldung angezeigt. Das Format und der Inhalt der Nachricht wurde behoben.

**Berichte**

Wenn der Inhalt die Zeit identifizieren soll, die der Benutzer beim Verwenden des Inhalts verbracht hat, können Sie ihn mithilfe einer Variablen, `code cmi.core.session_time`, identifizieren. Die Variable wurde nicht vorher festgelegt. Dieses Problem wurde nun behoben.

**Kurse mit Modulen erstellen**

Wenn ein vorhandenes Kursmodul durch ein anderes Modul ersetzt wird, wird eine neue Version generiert. Wenn das Quiz dieses neuen Moduls exportiert wurde, wurde eine Ausnahme angezeigt und der Quizbericht wurde nicht generiert. Dieses Problem wurde nun behoben.

**E-Mail-Vorlagen**

Die Schreibfehler in den E-Mail-Vorlagen wurden behoben.

+++

+++Update 9

Freigabedatum: 9. Februar 2016.

## Aktualisiertes Abmeldeverhalten {#signoutbehaviorupdated}

Wenn Benutzer in Learning Manager auf **[!UICONTROL Abmelden]** klicken, werden sie jetzt von der Learning Manager-Anwendung und auch von ihrer Adobe ID abgemeldet.

+++

+++Update 8

Freigabedatum: 20. Januar 2016

### Verbesserungen {#Enhancements-14}

**Anpassbare E-Mails**

* Benutzer können den Fußzeilenbereich der E-Mail-Vorlagen ändern. Sie können die Fußzeile in einer E-Mail-Vorlage mit dem Text Ihrer Wahl anpassen. Die angepasste Fußzeile wird automatisch auf alle Arten von E-Mail-Vorlagen angewendet.

**Kurse nutzen**

* Die Ressourcenobjekte im Vorschaumodus eines Kurses werden eins dem anderen in einer neuen Zeile aufgeführt. Früher gab es Instanzen, in denen die Ressourcen in einem Kurs nebeneinander in einer einzelnen Zeile angezeigt wurden.

**Direkter Link zu den Lernobjekten**

* Sie können auf die Lernobjekte (außer Zertifizierungen) mithilfe einer direkten URL zugreifen. Die Option **[!UICONTROL URL kopieren]** wird auf den Kacheln von Lernobjekten angezeigt. Benutzer können auf **[!UICONTROL URL kopieren]** klicken und den Link in eine separate Browserseite einfügen, um direkt auf das Lernobjekt zuzugreifen.

**Kurse mit Modulen erstellen**

* Beim Erstellen eines Kurses können Autoren Voraussetzungskurse in beliebiger Reihenfolge anordnen. In früheren Versionen war diese Option nicht in Learning Manager verfügbar.

* Autoren können Voraussetzungskurse zu veröffentlichten Kurse hinzufügen oder diese löschen. Bisher stand diese Funktion nur in Entwurfskursen zur Verfügung.

**Benutzerregistrierung**

* Benutzer können sich ohne zusätzliche URL-Überprüfung bei Learning Manager anmelden, wenn ihre Adobe ID mit der Learning Manager-E-Mail übereinstimmt. Beim Hinzufügen von Benutzern zum Konto stellt der Administrator eines Unternehmens die Learning Manager-E-Mail-ID zur Verfügung.

**Katalog erstellen**

* Beim Erstellen von Katalogen mithilfe des Dialogfelds **Lernobjekte hinzufügen** wurden die Kurse in der Administratorrolle nicht in der Liste der Kurse angezeigt.

**Andere Problembehebungen**

* In der Rolle des Administrators wird der vollständige Name der Teilnehmer auf der Registerkarte **Teilnehmer** angezeigt. Früher wurde nur der Vorname von Teilnehmern angezeigt.

+++

+++Update 7

Freigabedatum: 13. Januar 2016

### Probleme behoben {#Issuesfixed-15}

**Kurse nutzen**

* Beim Zugriff auf Kursinhalte wird die Wiedergabeleiste immer auf dem Bildschirm angezeigt. Es ist ein Problem mit dem Inhalt der Wiedergabeleiste aufgetreten, da sie sofort vom Bildschirm ausgeblendet wurde.
* Beim Zugreifen auf den Kursinhalt, wenn der Inhalt ein Popup-Dialogfeld enthält, das den Benutzer fragt, ob er wirklich die Seite verlassen will, wird der Benutzer, wenn er auf in dem Dialogfeld auf „Ja“ klickt, zurück zum Inhalt geleitet. In einigen Fällen wurde der Benutzer weg vom Kursinhalt geleitet, wenn auf eine derartige Schaltfläche geklickt wurde.

**Andere Problembehebungen**

* Einige Probleme im Zusammenhang mit der Wiedergabe wurden behoben.

+++

+++Update 6

Freigabedatum: 22. Dezember 2015.

### Verbesserungen {#Enhancements-15}

**Persönliches Dashboard**

* Beim Zugriff auf Kurse, Kataloge und Lernprogramme in den Administrator- und Autorenrollen wurde die Anordnung der Registerkarten verändert, und zwar zu **Veröffentlicht - Entwurf - Alle- Eingestellt**. Die Standardauswahl ist **Veröffentlicht.**

### Probleme behoben {#Issuesfixed-16}

**Kurse nutzen**

* In der Teilnehmerrolle, während Sie einen Kurs nutzen, wenn der Player mithilfe der Schaltfläche „Zurück“ im Browser oder mit der Rücktaste auf der Tastatur geschlossen wird, wird die verbrachte Lernzeit in den Berichten erfasst. In einigen Fällen gab es ein Problem, bei dem diese Zeitdauer in den Berichten nicht aufgezeichnet wurde.

**Benutzerregistrierung**

* Wenn ein Benutzer ein Learning Manager-Konto mit SSO-aktivierter Selbstregistrierung registriert, wird der Benutzername in der Benutzerliste korrekt angezeigt. Es gab mehrere Instanzen, bei denen der Benutzername falsch angezeigt wurde.

**Kurse mit Modulen erstellen**

* Wenn ein Autor einen Kurs kopiert hat, können die Ressourcendateien des duplizierten Kurses entfernt oder aktualisiert werden. In einigen Fällen hatten Benutzer Probleme bei der Aktualisierung oder Entfernung von Ressourcen aus kopierten Kursen.

**Erstellen von benutzerdefinierten Katalogen für Benutzergruppe**

* Bei Verwendung des Dialogfelds &quot;**Lernobjekte hinzufügen**&quot; in der Administratorrolle können Sie Kurse filtern, einen Kurs auswählen und hinzufügen, indem Sie die Schaltfläche &quot;**Hinzufügen**&quot; am unteren Rand des Dialogfelds verwenden. In einigen Instanzen wurde die Schaltfläche **Hinzufügen** nicht für einige Benutzer angezeigt.

+++

+++Update 5

Freigabedatum: 11. Dezember 2015.

### Probleme behoben {#Issuesfixed-17}

**Anmeldung für Benutzer**

* Wenn ein Benutzer versucht, sich bei der Learning Manager-Anwendung anzumelden, ohne den Aktivierungslink zu verwenden, wurde die Fehlermeldung im falschen Format angezeigt. Dieses Problem wurde nun behoben.

**App für Tablets**

* Nachdem Sie Learning Manager auf Android- oder iPhone-Tablets installiert haben, wird die Browserkompatibilitätsmeldung nicht angezeigt. Früher wurde eine Browserkompatibilitätsmeldung für Benutzer angezeigt. Dieses Problem wurde nun behoben.

+++

+++Update 4

Freigabedatum: 9. Dezember 2015.

### Verbesserungen {#Enhancements-16}

**Benutzer hinzufügen**

* In der Administratorrolle, wenn der Administrator oder Benutzer registriert ist oder einen einzelnen Benutzer hinzufügt, wird eine Meldung angezeigt, in der der erfolgreiche Abschluss des Arbeitsablaufs bestätigt wird und der nächste Schritt folgen wird.
* Wenn ein Benutzer versucht, sich bei der Learning Manager-Anwendung direkt anzumelden, ohne den Aktivierungslink zu verwenden, wurde die Fehlermeldung angezeigt, dass der Benutzer den Aktivierungslink verwenden soll.

**Unterstützte Browser**

* Wenn ein Benutzer in einem nicht unterstützten Browser auf eine Learning Manager-Anwendung zugreift, erhält der Benutzer eine Warnmeldung mit einer Liste der Browser.

### Probleme behoben {#Issuesfixed-18}

**Berichte**

* In der Administrator- oder Managerrolle, wenn Sie einen Bericht mit sekundärer Achse als Zeitaufwand erstellen, den Filter „Manager“ anwenden und den Bericht speichern, war der Benutzer nicht in der Lage, diese Berichte herunterzuladen. Sie können alle Berichtstypen herunterladen.

**Benutzer hinzufügen**

* Es gab mehrere Rechtschreibfehler in der angezeigten Warnmeldung beim Aktivieren von externen Teilnehmern in der Administratorrolle. Dieses Problem wurde nun behoben.
* In der Administratorrolle wird eine entsprechende Fehlermeldung angezeigt, wenn das Feld „Manager“ nicht ordnungsgemäß während des Hinzufügens eines einzelnen Benutzer ausgewählt wurde.

**Benutzerregistrierung**

* Die Begrüßungs-E-Mail, die neue Benutzende erhalten haben, unterstreicht die Bedeutung der Verknüpfung der Adobe ID mit der Learning Manager-ID für eine erfolgreiche Anmeldung.

**Anpassbare E-Mails**

* Wenn Sie mehrere Teilnehmer den Klassenzimmerkursen hinzufügen, die Sitzungen als Anlagen haben, erhielten einige Teilnehmer keine E-Mail-Benachrichtigungen. Dieses Problem wurde nun behoben.
* E-Mails an die Teilnehmer in Bezug auf Lernobjektregistrierungen und andere Ereignisse enthalten den spezifischen Lernobjektnamen im Betreff der E-Mail.

**Andere Problembehebungen**

* Das Problem, das sich auf URL-Links in E-Mail-Vorlagen bezieht, werden behoben.
* Unterstützung für

  * Publish an Learning Manager
  * Support für schnellere Inhaltsaktualisierung für CP8-Version (CP803-Patch ist erforderlich)

+++

+++Update 3

Freigabedatum: 26. Oktober 2015.

### Verbesserungen {#Enhancements-17}

**Benutzer hinzufügen**

* Online-Hilfe-Link wurde im Dialogfeld „Benutzer hinzufügen“ > „CSV-Upload“ bereitgestellt, um die Benutzer beim Hochladen der CSV-Datei besser zu verstehen.

**Fluidic Player**

* Wenn Sie Captivate-Kursinhalte mit mehr als 500 MB hochgeladen haben, wurde der Inhalt nicht im Fluidic Player wiedergegeben. Diese Einschränkung wurde entfernt. Derzeit wurde die maximale Größe auf 2 GB geändert.

**Rechnungen**

* Wenn ein Benutzer in der Administratorrolle eine Anzahl von Kursteilnehmern eingibt und auf **Bestellung abschicken** klickt, erscheint ein Dialogfeld mit Details über die Gebühren von Monats- und Jahres-Abo pro Benutzer.

### Probleme behoben {#Issuesfixed-19}

**Kurse mit Modulen erstellen**

* Beim Erstellen von Kursen mit Aktivitätsmodulen können Autoren gültige externe URLs auswählen, selbst wenn diese Ordnerpfade enthalten. Früher wurden die URLs mit Ordnerpfaden nicht unterstützt. Dieses Problem wurde nun behoben.
* Wenn der Kursinhalt ein Projekt ist, das mit einer Zip-Datei in Learning Manager hochgeladen wurde, und wenn diese ZIP-Datei Ordnerpfade wie Zip > Ordner > Inhalt enthält, wurde dieser Inhaltstyp nicht unterstützt. Dieses Problem wurde nun behoben.

**App für Tablets**

* Wenn ein Benutzer versucht, die Ressourcendateien eines Kurses in der Learning Manager-Android-App herunterzuladen, wurden die Ressourcendateien nicht heruntergeladen. Dieses Problem wurde nun behoben.
* Wenn ein Benutzer bei der Nutzung eines Kurses mithilfe von Fluidic Players Anmerkungen aufzeichnet und versucht, diese vom Kurs später herunterzuladen, war dies nicht möglich. Dieses Problem wurde nun behoben.

+++

+++Update 2

Freigabedatum: 28. September 2015.

### Verbesserungen {#Enhancements-18}

**Kurse mit Modulen erstellen**

* Die Learning Manager-Anwendung unterstützt das Hochladen von SCORM-Inhalten, selbst wenn die Version nicht in der manifest.xml-Datei erwähnt wird. Standardmäßig wird die Version 1.2 verwendet.
* Wenn Sie Captivate-Kursinhalte mit mehr als 500 MB hochgeladen haben, wurde der Inhalt nicht im Fluidic Player wiedergegeben. Als Teil des Updates 2, wurde die maximale Größe auf 800 MB geändert.

**Rechnungen**

* Beim Kauf eines Abonnements mit einer Kreditkarte, kann der Benutzer in der Administratorrolle die erste Bestellung auswählen, die bei 10 Teilnehmern beginnt. Die Mindestanzahl von Teilnehmern, die für die Erstbestellung erforderlich ist, wurde von 100 auf 10 reduziert.

**Benutzerregistrierung**

* Ein URL-Link zum Erstellen einer Adobe ID wurde in der Begrüßungs-E-Mail bereitgestellt, die von den Teilnehmern nach der Registrierung erhalten wurde.

**Benutzer hinzufügen**

* Das Hinzufügen von Benutzern mithilfe der CSV-Upload-Option direkt vom Exavault-Konto funktioniert für einige Kunden in der Administratorrolle nicht. Dieses Problem wurde nun behoben.

### Probleme behoben {#Issuesfixed-20}

**Lernprogramme und Pläne**

* Die Teilnehmer können für dasselbe Lernprogramm als Teil mehrerer Lernpläne automatisch registriert werden. Früher gab es jedoch einige Ausnahmen für diesen Arbeitsablauf. Dieses Problem wurde nun behoben.

**Leaderboard und Abzeichen anzeigen**

* Nachdem der Benutzer einen Kurs in der Teilnehmerrolle genutzt hat, der ein Abzeichen beinhaltet, wurde das Abzeichenbild nicht in der Abzeichenkarte des Teilnehmer-Dashboards und in der heruntergeladenen Datei angezeigt. Dieses Problem wurde nun behoben.

**App für Tablets**

* Ein Popupfenster wird angezeigt, um Teilnehmer-App-Verfügbarkeit anzugeben, wenn die Teilnehmer App-URL in einem Browser auf einem Android Gerät geöffnet wird.

**Andere Problembehebungen**

* Ein Problem mit der Benutzerkontoerstellung aufgrund der Unterstützung für Akamai-Netzspeicherung wurde behoben.
* Ein Problem, das sich auf SCORM 1.2-Inhalt-Uploads mit einer ZIP-Datei mit mehreren Ordnern bezieht, wurde behoben.

+++
