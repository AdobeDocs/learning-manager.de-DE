---
description: Erläutert, wie Administratoren öffentlich zugängliche Lernseiten und Kataloge für anonyme Besucher veröffentlichen können, einschließlich Schlüsselfunktionen, unterstützter Widgets, Voraussetzungen (Verbindung für den Zugriff auf Schulungsdaten), Einschränkungen und Anleitungen zur Konfiguration, Skalierbarkeit und Migration von der älteren, nicht angemeldeten Startseite.
jcr-language: en_us
title: Konfigurieren und Verwalten von nicht angemeldeten Seiten
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2946'
ht-degree: 4%
---

# Nicht angemeldeter Kurs in Adobe Learning Manager

Das nicht angemeldete Erlebnis in Adobe Learning Manager ermöglicht es Unternehmen, ihre Lerninhalte und Portalseiten für Besucher zugänglich zu machen, ohne dass sie sich anmelden müssen. Dies hilft Unternehmen, externe Zielgruppen zu erreichen, Schulungsprogramme zu fördern und potenziellen Teilnehmern, Kunden und Partnern Zugriff auf öffentlich verfügbare Lernressourcen zu gewähren.

Administratoren können öffentlich zugängliche Seiten über eine Drag-and-Drop-Benutzeroberfläche erstellen und anpassen. Sie können Kurse, Lernpfade, Kategorien und Werbeinhalte mithilfe unterstützter Widgets darstellen. Branding- und Lokalisierungsoptionen helfen Unternehmen dabei, das Lernerlebnis auf ihre Markenidentität und die Anforderungen ihrer Zielgruppe abzustimmen.

Besucher können öffentliche Kataloge durchsuchen, nach Lerninhalten suchen und diese filtern und Übersichtsseiten für Kurse, Lernpfade und Zertifizierungen anzeigen.

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

Auf der Seite &quot;Öffentlicher Katalog&quot; unter &quot;Einstellungen&quot; können Administratoren auswählen, welche Kataloge öffentlich zugänglich sind, und verwalten, wie Suchkataloge und AI-Assistenten öffentliche Lernseiten entdecken. Administratoren können auch Seitenmetadaten konfigurieren und die Datenbereitstellung für benutzerdefinierte oder Headless-Lernerlebnisse einrichten.

>[!NOTE]
>
> Die Funktionen im öffentlichen Katalog unter den Administratoreinstellungen ersetzen die TDA-Verbindung (Training Data Access), die zuvor in der Integrationsverwaltung verfügbar war. Für bestehende Kunden werden Konfigurationen beibehalten und zuvor aktivierte Kataloge werden automatisch in den Einstellungen für den öffentlichen Katalog ausgewählt.

## Nutzungsszenarien, bei denen kein Benutzer angemeldet ist

- **Marketing und Kontaktaufnahme**: Organisationen können ihre Schulungsprogramme für externe Zielgruppen wie potenzielle Kunden, Partner oder Stellenbewerber fördern, indem sie Kurskataloge und Programmdetails öffentlich zugänglich machen.
- **Schulungsportale für Unternehmen**: Unternehmen können ein öffentlich zugängliches Portal für Compliance- oder Onboarding-Informationen bereitstellen, über das neue Mitarbeiter oder Auftragnehmer sehen können, welche Schulungen verfügbar sind, bevor sie ihre Anmeldeinformationen erhalten.
- **Zielseiten für Events oder Kampagnen**: Organisationen, die Lernkampagnen oder Veranstaltungen durchführen, können spezielle öffentliche Seiten erstellen, um Kurse, Zeitpläne oder Ressourcen hervorzuheben und so die Sichtbarkeit und Interaktion zu verbessern.
- **Suche und AI-Auffindbarkeit**: Machen Sie öffentliche Lernseiten für unterstützte Such-Engine und KI-Assistenten sichtbar.
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## Wichtige Konzepte für nicht angemeldete Benutzer

Wenn Sie nicht angemeldet sind, können Sie Lerninhalte und Portalseiten öffentlich präsentieren und Besuchern das Durchsuchen ohne Anmeldung ermöglichen.

- **Öffentlichen Katalog konfigurieren:** Aktivieren Sie den öffentlichen Katalog unter **Einstellungen > Öffentlicher Katalog**, und wählen Sie die Kataloge aus, die Sie öffentlich zugänglich machen möchten.
- **Öffentlich zugängliche Seiten anpassen:** Erstellen Sie Seiten und Menüs, fügen Sie unterstützte Widgets hinzu, konfigurieren Sie Branding und Lokalisierung und zeigen Sie sowohl signierte als auch nicht angemeldete Erlebnisse in der Vorschau an. Die Widget-Sichtbarkeit passt sich je nach Anmeldestatus des Besuchers an.
- **Lerninhaltsermittlung aktivieren:** Ermöglichen Sie es Besuchern, öffentliche Kataloge zu durchsuchen, Lerninhalte zu suchen und zu filtern und Übersichtsseiten für Kurse, Lernpfade und Zertifizierungen anzuzeigen, ohne sich anzumelden.
- **Suche und AI-Auffindbarkeit konfigurieren:** Steuern Sie, wie Engine und AI-Assistenten öffentliche Lernseiten aufspüren. Konfigurieren Sie Standard- und individuelle Lernobjektmetadaten, um die Auffindbarkeit zu unterstützen.
- **Konfigurieren Sie die Datenbereitstellung:** Verwalten Sie zugelassenen Domänen und Dienstendpunkte für benutzerdefinierte oder Headless-Lernerlebnisse. 2<!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## Nicht angemeldetes Erlebnis in Native ALM

### Voraussetzungen für nicht angemeldetes Erlebnis

Bevor Sie das nicht angemeldete Erlebnis in Adobe Learning Manager konfigurieren, stellen Sie Folgendes sicher:

- Sie haben Administratorzugriff auf Adobe Learning Manager.
- Die Kataloge, die Sie nicht angemeldeten Besuchern zugänglich machen möchten, sind als öffentliche Kataloge konfiguriert.
- Ihr Adobe Learning Manager-Konto ist mit einer benutzerdefinierten Domäne konfiguriert, wenn Sie die öffentliche Auffindbarkeit über Such-Engine und KI-Assistenten aktivieren möchten.

### Was Besucher ohne Anmeldung tun können

Je nach Konfiguration des öffentlichen Katalogs haben Besucher folgende Möglichkeiten:

- Durchsuchen Sie öffentliche Kataloge und filtern Sie verfügbare Lernobjekte.
- Suchen Sie nach öffentlich verfügbaren Lerninhalten.
- Zeigen Sie Übersichtsseiten für Kurse, Lernpfade und Zertifizierungen an.
- Entdecken Sie Werbeinhalte, Banner und unterstützte Widgets auf öffentlichen Seiten.
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- Besucher müssen sich anmelden, um Lernobjekte zu registrieren oder auf Funktionen zuzugreifen, für die ein authentifizierter Benutzer erforderlich ist.

### Was ohne Anmeldung nicht verfügbar ist

Auf einer nicht angemeldeten Website können Besucher nicht auf Funktionen oder Inhalte zugreifen, für die eine Benutzerauthentifizierung erforderlich ist. Sie können sich nicht für Schulungen registrieren, Kurse starten oder nutzen oder auf personalisierte Widgets wie &quot;Eigenes Lernen&quot;, &quot;Kalender&quot;, &quot;Konformität&quot;, &quot;Leaderboard&quot; oder &quot;Soziales Lernen&quot; zugreifen. Diese Widgets hängen von benutzerspezifischen Daten ab und sind nur nach der Anmeldung verfügbar.

### Unterstützte Widgets im nicht angemeldeten Modus

Im nicht angemeldeten Modus werden nur Widgets unterstützt, die keine benutzerspezifischen Daten benötigen. Dazu gehören:

- Widget &quot;Kategorien&quot;, das verfügbare Schulungskategorien anzeigt.
- Widget &quot;Kurse und Pfade&quot;, das Kurse und Lernpfade aus dem öffentlichen Katalog anzeigt.
- Feld &quot;Inhalt&quot; zum Hinzufügen von statischem Text, Bildern oder Werbeinhalten.
- HTML-Widget zum Einbetten von benutzerdefiniertem HTML-Inhalt.
- Iframe-Widget zur Anzeige externer Sites, Videos oder Werkzeuge auf der Seite.
- Widgets, für die Benutzerkontext erforderlich ist, z. B. &quot;Eigenes Lernen&quot;, &quot;Kalender&quot;, &quot;Konformität&quot;, &quot;Leaderboard&quot; und &quot;Soziales Lernen&quot;, sind im nicht angemeldeten Modus nicht verfügbar.

Widgets, für die Benutzerkontext erforderlich ist, z. B. &quot;Eigenes Lernen&quot;, &quot;Kalender&quot;, &quot;Konformität&quot;, &quot;Leaderboard&quot; und &quot;Soziales Lernen&quot;, sind im nicht angemeldeten Modus nicht verfügbar.

### Starten der Optionen für die Startseite

Wählen Sie auf der Adobe Learning Manager-Homepage **Branding** aus. Wählen Sie dann im linken Bereich Nicht angemeldete Startseite aus.

![Homepage-Optionen](assets/non-logged-in-homepage.png)

*Wählen Sie die Option &quot;Nicht angemeldete Homepage&quot; aus*

### Hinzufügen eines Banners

Fügen Sie ein Banner hinzu, um Marketing-Ankündigungen anzuzeigen oder das Trendthema des Tages vorzustellen. Wählen Sie **Banner hinzufügen**.

![Banner](assets/add-banner-image.png)

*Banner hinzufügen*

Navigieren Sie zum Speicherort des Bildes, das als Banner verwendet werden soll. Geben Sie dann einen Link als Aktionsschaltfläche auf dem Bannerbild an.

### Kategorien hinzufügen

Diese Komponente kann verwendet werden, um den Katalog nach Tags, Kenntnissen und Katalog zu filtern. Dieser Abschnitt enthält einen Titel und eine Beschreibung für jede Kategorie. Durch Klicken wird der Benutzer zu der Katalogseite mit den angewendeten Filtern weitergeleitet.

Wählen Sie **[!UICONTROL Kategorie hinzufügen]**. Geben Sie dann die Details für die Kategorie ein.

![Kategorie hinzufügen](assets/add-category.png)

*Kategorien hinzufügen*

Speichern Sie die Kategorie. Die Kategorie wird dem Abschnitt hinzugefügt.

### Hinzufügen eines Katalogs

Fügen Sie einen Katalog für nicht angemeldete Benutzer hinzu, damit sie die gesamte Schulung auf der Plattform durchsuchen können.

![Katalog hinzufügen](assets/add-catalog.png)

*Katalog hinzufügen*

Alle exportierten Schulungen werden aufgeführt.

## Öffentlichen Katalog in Adobe Learning Manager aktivieren {#activate-public-catalog}

Die **Einstellungen für den öffentlichen Katalog** ersetzen die TDA-Verbindung, die zuvor in **Integrations-Admin** verfügbar war. Diese war erforderlich, um nicht angemeldeten Besuchern Lerninhalte zugänglich zu machen. Sie können den öffentlichen Zugriff auf Lerninhalte jetzt direkt über **Einstellungen** > **Öffentlicher Katalog** verwalten, ohne eine separate Verbindung zu konfigurieren.

>[!NOTE]
>
> Ab der Version vom Dezember 2026 ist die TDA-Verbindung nicht mehr in **Integrationsadministrator** verfügbar. Für bestehende Kunden bleiben Konfigurationen erhalten, und zuvor aktivierte Kataloge werden automatisch in den Einstellungen für den **Öffentlichen Katalog** ausgewählt.

Vor der Aktivierung wird auf der Seite **Öffentlicher Katalog** ein Banner mit der Schaltfläche **Öffentlichen Katalog aktivieren** angezeigt. Die Einstellungen unter dem Banner sind so lange nicht verfügbar, bis Sie den öffentlichen Katalog aktivieren. Nach der Aktivierung können Sie den Katalogzugriff, die <!--content playback -->-Suche und die Auffindbarkeit von KI, Übersichtsseitenmetadaten und die Datenbereitstellung konfigurieren.

So aktivieren Sie den **Öffentlichen Katalog**:

1. Melden Sie sich bei Adobe Learning Manager als **Administrator** an.

2. Wählen Sie im linken Navigationsbereich **Einstellungen** aus.

   ![Navigation der Administratoreinstellungen](./assets/administrator-settings-navigation.png)

3. Wählen Sie **Öffentlicher Katalog** aus.

   Die Seite **Öffentlicher Katalog** wird geöffnet.

   ![Seite mit den Einstellungen für öffentliche Kataloge](./assets/public-catalog-settings-page.png)

4. Wählen Sie **Öffentlichen Katalog aktivieren**.

   Das Popupfenster **Öffentlichen Katalog aktivieren** wird angezeigt.

   >[!NOTE]
   > 
   > Die Aktivierung des öffentlichen Katalogs für ein Konto kann nicht rückgängig gemacht werden.

   ![Bestätigung des öffentlichen Katalogs aktivieren](./assets/activate-public-catalog-confirmation.png)

5. **Fortfahren** auswählen.

   Eine Bestätigungsmeldung wird angezeigt, dass **Öffentlicher Katalog** aktiviert wurde. Sie können jetzt die Einstellungen für den **öffentlichen Katalog** konfigurieren.

   ![Aktivierung des öffentlichen Katalogs erfolgreich](./assets/public-catalog-activation-success.png)

Auf der Seite **Öffentlicher Katalog** werden auch die Einstellungen für die **TDA (Training Data Access)**-Verbindung angezeigt, die zuvor in **Integrations-Admin** verfügbar waren, einschließlich der zulässigen Domänen und Dienst-URLs im Abschnitt **Datenübermittlung**. Weitere Informationen finden Sie unter [Datenübermittlung](#update-training-data-access-integrations-for-public-catalog).

## Kataloge für den öffentlichen Zugriff auswählen

Wählen Sie die Kataloge aus, die Besucher durchsuchen können. Nur Lernobjekte in diesen Katalogen werden öffentlich angezeigt und sind für die Suche in Engine und KI-Assistenten verfügbar. Nur aktivierte Kataloge sind für nicht angemeldete Erlebnisse berechtigt.

So aktivieren Sie den Katalogzugriff:

1. Wählen Sie **Kataloge bearbeiten** aus **Katalogzugriff**.

   Das Dialogfeld &quot;**Öffentliche Kataloge auswählen**&quot; wird angezeigt.

   ![Dialogfeld &quot;Öffentliche Kataloge auswählen&quot;](./assets/select-public-catalogs-dialog.png)

2. Verwenden Sie die folgenden Optionen, um die Kataloge auszuwählen, die Sie veröffentlichen möchten:

   | Option | Beschreibung |
   | --- | --- |
   | Kataloge suchen | Suchen Sie anhand des Namens nach einem bestimmten Katalog. |
   | Alle Kataloge veröffentlichen | Machen Sie alle aktivierten Kataloge öffentlich. Alle Kataloge, die später hinzugefügt oder aktiviert werden, werden automatisch veröffentlicht. |
   | Alles auswählen | Wählen Sie alle derzeit im Dialogfeld aufgeführten Kataloge aus. |
   | Einzelne Kataloge auswählen | Aktivieren Sie die Kontrollkästchen neben den Katalogen, die Sie veröffentlichen möchten. <br> **Hinweis**: Bei neuen Konten wird die Auswahl aller Kataloge standardmäßig aufgehoben. Bei vorhandenen Konten werden zuvor aktivierte Kataloge automatisch ausgewählt. |

3. Wählen Sie **Anwenden**.

   Lernobjekte aus den ausgewählten Katalogen werden auf der öffentlichen Website angezeigt.

   ![Zusammenfassung der öffentlichen Katalogauswahl](./assets/public-catalog-selection-summary.png)

4. Wählen Sie **Speichern**.

## Konfigurieren der Suche nach öffentlichen Kursen

Die Such- und AI-Erkennungseinstellungen gelten für Akademien, die von Adobe Learning Manager gehostet werden und auch als native Akademien bezeichnet werden und eine benutzerdefinierte Domäne erfordern. Headless-Akademien verwalten das Rendering und Crawling im eigenen Frontend und verwenden die Metadaten, die Adobe Learning Manager über die öffentliche API bereitstellt.

Adobe Learning Manager kann Ihre öffentlichen Kursseiten für Kurse, Lernpfade und Zertifizierungen in Suchmaschinen-Engine und KI-Assistenten auffinden lassen. Als Administrator wählen Sie aus, welche Crawler auf Ihre öffentlichen Seiten zugreifen können und welche Titel und Beschreibungen sie anzeigen.

### Informationen zur Entdeckung öffentlicher Kurse

Suchprogramme und KI-Assistenten verwenden automatisierte Engine, so genannte Crawler, zum Lesen von Webseiten. Mit Adobe Learning Manager können Sie zwei Gruppen von Crawlern für die Kataloge zulassen oder blockieren, die Sie veröffentlicht haben. Für jeden öffentlichen Kurs generiert Adobe Learning Manager einen Meta-Titel aus dem Kurstitel, eine Meta-Beschreibung aus der Kurzbeschreibung und strukturierte Daten.

Wenn ein Crawler das Dokument besucht, stellt Adobe Learning Manager eine vorab gerenderte Version der Seite bereit, die den Titel, die Beschreibung, die Kursdetails und die Modulliste enthält. Adobe Learning Manager generiert außerdem eine Siteübersicht und eine robots.txt-Datei für jede Akademie basierend auf Ihren Einstellungen. Die Siteübersicht listet nur Kurse in den ausgewählten Katalogen auf und verwendet lesbare URLs, die den Kurstitel enthalten.

Crawler sehen nur das, was ein Besucher sehen kann, ohne sich anzumelden. Das Zulassen eines Crawlers garantiert nicht, dass ein Such-Engine oder ein AI-Assistent Ihre Seiten indiziert, rangiert oder zitiert.

>[!NOTE]
> 
> Wenn **Öffentliche Auffindbarkeit** aktiviert ist, können AI-Crawler Kurs-Metadaten wie Titel, Beschreibung, Kurs-ID, Lerntyp, Dauer, Kenntnisse und Abschlussinformationen lesen. Crawler erhalten den Modulinhalt nicht.

So aktivieren Sie die öffentliche Auffindbarkeit:

1. **Öffentliche Auffindbarkeit aktivieren**.

   Die **zulässigen Crawler** und die **Standardseitenmetadaten** werden angezeigt.

   >[!NOTE]
   > 
   > Die öffentliche Sichtbarkeit kann nur für Konten mit einer benutzerdefinierten Domäne aktiviert werden.

   ![Einstellungen für die öffentliche Auffindbarkeit](./assets/public-discoverability-settings.png)

2. Wählen Sie einen oder beide Crawlertypen aus den **zulässigen Crawlern** aus:

   1. **Crawler durchsuchen**: Ermöglicht den Suchmaschinen-Enginen wie Googlebot, Bingbot und anderen Crawlern, öffentliche Kursseiten zu entdecken.

   2. **AI-Crawler**: Ermöglicht es KI-Assistenten wie OAI-SearchBot, Claude-SearchBot, PerplexityBot und anderen, öffentliche Kurse zu entdecken und zu referenzieren.

   >[!NOTE]
   > 
   > Adobe Learning Manager aktualisiert die Datei &quot;**robots.txt**&quot; basierend auf Ihrer Crawlerauswahl. Wenn **Öffentliche Auffindbarkeit** deaktiviert ist, bleiben öffentliche Seiten über direkte Links zugänglich, aber Crawler, die von diesen Einstellungen gesteuert werden, können nicht auf sie zugreifen.

3. Geben Sie in den **Standardseitenmetadaten** Folgendes ein:

   1. **Meta-Titel**: Geben Sie den Titel ein, der als Überschrift in den Suchergebnissen angezeigt wird. Sie können bis zu 60 Zeichen eingeben.

   2. **Metabeschreibung**: Geben Sie die Beschreibung ein, die unter dem Titel in den Suchergebnissen angezeigt wird. Sie können bis zu 160 Zeichen eingeben.

      Adobe Learning Manager verwendet diese Metadaten für Katalog- und Suchseiten sowie als Fallback für Lernobjekte ohne generierte oder vom Autor angegebene Metadaten.

4. Wählen Sie **Speichern**.

### Steuern von Metadaten für einzelne Lernobjekte

Im Abschnitt **Metadaten der Übersichtsseite** können Sie Metadaten, wie z. B. Meta-Titel und Meta-Beschreibungen, für einzelne Lernobjekte konfigurieren. Sie können festlegen, dass Adobe Learning Manager automatisch Metadaten generiert, oder den Autoren erlauben, Metadaten für jeden Kurs, jeden Lernpfad und jede Zertifizierung anzugeben.

So konfigurieren Sie die Metadaten der Übersichtsseite:

1. Wenn die öffentliche Auffindbarkeit aktiviert ist, aktivieren Sie **Metadaten pro Lernobjekt**, um einzelne Metadaten für Kurse, Lernpfade und Zertifizierungen zu verwenden. Wenn diese Option deaktiviert ist, verwenden alle Übersichtsseiten die Standardseitenmetadaten.

   **Hinweis:** Adobe Learning Manager generiert automatisch strukturierte Daten (JSON-LD), unabhängig von der Metadateneinstellung. Die Metadaten sind über öffentliche APIs sowohl für von Adobe gehostete als auch für Headless-Akademien verfügbar.

   ![Einstellungen für Übersichtsseitenmetadaten](./assets/overview-page-metadata-settings.png)

2. Wählen Sie eine der folgenden Optionen aus:

   | **Option** | **Beschreibung** |
   |----|----|
   | **Automatisch für jedes Lernobjekt generieren** | Der Lern-Manager schreibt die Metadaten für jeden Kurs, jeden Lernpfad und jede Zertifizierung aus seinem Inhalt. |
   | **Autoren füllen jedes Lernobjekt aus** | Autoren schreiben den Meta-Titel und die Meta-Beschreibung. |

   >[!NOTE]
   > 
   > Adobe Learning Manager generiert automatisch strukturierte Daten (JSON-LD), unabhängig davon, ob die Seitenmetadaten automatisch generiert oder manuell vom Autor eingegeben werden. Es fügt die JSON-LD zum HTML-Head-Bereich der Seite hinzu, um Suchmaschinen und andere Crawler dabei zu unterstützen, den Inhalt und die Struktur von öffentlichen Lernseiten zu verstehen.
   >
   > Wenn der Administrator die Option aktiviert, können Autoren Metadaten wie den Metatitel und die Beschreibung bereitstellen, sie müssen JSON-LD jedoch nicht manuell erstellen.

3. Wählen Sie **Speichern**.

   >[!NOTE]
   > 
   > Änderungen am Kurstitel, der Kursbeschreibung, dem Meta-Titel oder der Meta-Beschreibung werden auf der nicht angemeldeten Website in etwa 10 bis 15 Minuten angezeigt.

## Schulungsdatenzugriff-Integrationen für öffentlichen Katalog aktualisieren

Im Abschnitt **Datenbereitstellung** können Sie die Service-Endpunkte und zugelassenen Domänen für die Bereitstellung und Suche öffentlicher Lerninhalte über ein benutzerdefiniertes oder Headless-Frontend konfigurieren.

Wenn Sie zuvor die TDA-Verbindung (Training Data Access) verwendet haben, um Lerninhalte über eine Headless-Website oder ein nicht angemeldetes Erlebnis bereitzustellen, bestimmt Adobe Learning Manager jetzt anhand der **Einstellungen für den öffentlichen Katalog**, welche Kataloge gelegt werden sollen. Überprüfen Sie Ihre ausgewählten Kataloge, zugelassenen Domänen und Service-Endpunkte, um sicherzustellen, dass Ihr bestehendes öffentliches Lernerlebnis weiterhin funktioniert.

### Kataloge für Ihre Integration überprüfen

Der Abschnitt **Datenübermittlung** enthält die Abruf- und Suchendpunkte, die erforderlich sind, um öffentlichen Kataloginhalt in einem benutzerdefinierten oder Headless-Frontend bereitzustellen und zu durchsuchen. Adobe Learning Manager generiert diese Endpunkte automatisch, wenn Sie **Public Catalog** aktivieren. Verwenden Sie die generierten Endpunkte, um Ihre Integration zu konfigurieren.

Führen Sie die folgenden Schritte für jeden Katalog aus, den Sie in der öffentlichen Erfahrung verwenden:

1. Geben Sie die Domänen unter **Aufgeführte Domänen zulassen** unter **Endpunkte** ein. **Aufgeführte Domänen zulassen** gibt die Domänen an, die die Endpunkte aufrufen dürfen. Dieses Feld ist für benutzerdefinierte oder Headless-Frontends erforderlich. Andernfalls ist sie optional.

   ![Einstellungen für Datenübermittlungsendpunkte](./assets/data-delivery-endpoints-settings.png)

2. Wählen Sie **Kopieren** aus, um die zu verwendenden Dienst-URLs zu kopieren:

   1. **URL für Datenabrufdienst**: Der CDN-Endpunkt, der Schulungsinhalte und Assets an Ihr Frontend liefert.

   2. **URL des Suchdiensts**: Ein Endpunkt, der die Suche und Filterung über Ihren öffentlichen Katalog ermöglicht.

3. Wählen Sie **Speichern**.

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### Erfahren Sie, wann Änderungen auf der öffentlichen Website angezeigt werden.

Änderungen an Lernobjekten, Katalogen und Einstellungen für den öffentlichen Katalog in Adobe Learning Manager können einige Zeit dauern, bis sie auf der öffentlichen Website angezeigt werden. In der folgenden Tabelle wird die erwartete Zeit für jede Änderung angegeben, die wirksam werden soll.

| **Aktion** | **Verarbeitung von Änderungen** | **Anzeigedauer** |
|----|----|----|
| Erstellen, Aktualisieren oder Löschen von Lernobjekten | Die Synchronisierung läuft alle 15 Minuten, gefolgt von einer Verarbeitungsdauer von 1 bis 5 Minuten. | 15 bis 20 Minuten |
| Lernobjekte zu einem Katalog hinzufügen oder daraus entfernen | Die Synchronisierung läuft alle 15 Minuten, gefolgt von einer Verarbeitungsdauer von 1 bis 5 Minuten. | 15 bis 20 Minuten |
| Kataloge unter **Einstellungen** > **Öffentlicher Katalog** > **Kataloge bearbeiten** hinzufügen oder entfernen | Die Synchronisierung läuft alle 30 Minuten, gefolgt von 5 bis 30 Minuten Verarbeitung. Es kann bis zu einem Tag dauern, bis die Änderungen angezeigt werden. | Bis zu 1 Tag |
| Öffentliche Auffindbarkeit aktivieren oder deaktivieren | Die Änderungen werden einmal täglich angewendet. | Bis zu 1 Tag |

## Öffentlichen Katalog auf AEM verwenden

Erfahren Sie, wie Sie Lernobjekte und Kursmodule anonymen Besuchern auf Adobe Experience Manager-Sites (AEM) mithilfe der Funktion &quot;Öffentlicher Katalog&quot; in Adobe Learning Manager zur Verfügung stellen.

Adobe Learning Manager erweitert die Funktionen des öffentlichen Katalogs auf unterstützte AEM Lernerfahrungen. Anonyme Besucher können Lernobjekte entdecken, die mit öffentlichen Katalogen verknüpft sind. <!-- and access eligible course modules that authors have enabled for public consumption. -->

### Öffentliche Katalogsichtbarkeit

AEM respektiert die Konfiguration des öffentlichen Katalogs in Adobe Learning Manager. Zur Unterstützung AEM Lernerlebnisse:

- Nur als öffentlich konfigurierte Kataloge stehen anonymen Besuchern zur Verfügung.
- Anonyme Besucher können nur Kurse und Lernpfade anzeigen, die mit öffentlichen Katalogen verknüpft sind.
- Lernobjekte, die nicht mit einem öffentlichen Katalog verknüpft sind, werden Besuchern, die sich nicht angemeldet haben, nicht angezeigt.

Administratoren können die Sichtbarkeit öffentlicher Kataloge verwalten, indem sie in Adobe Learning Manager zu **Einstellungen** > **Öffentlicher Katalog** navigieren.

>[!NOTE]
>
> Nur mit öffentlichen Katalogen verknüpfte Lernobjekte stehen anonymen Besuchern in unterstützten AEM Lernerfahrungen zur Verfügung.

### Zugriff auf Lerninhalte auf AEM Websites

Anonyme Besucher können öffentliche Kataloge durchsuchen und die Details der zugehörigen Lernobjekte anzeigen, ohne sich bei Adobe Learning Manager anzumelden.

Auf der Lernobjektseite in AEM:

- Besucher können Lernobjektdetails und verfügbare Module anzeigen, ohne sich anzumelden.
- Besucher müssen sich anmelden, um Module zu starten und auf Lerninhalte zuzugreifen.

Organisationen können Lernobjektinformationen öffentlich zugänglich machen und gleichzeitig den Zugriff auf Lerninhalte auf angemeldete Teilnehmer beschränken.

>[!NOTE]
>
> Wenn Sie einen Katalog öffentlich machen, können Besucher zugeordnete Lernobjekte erkennen, aber es wird kein Zugriff auf die zugrunde liegenden Lerninhalte gewährt.

## Häufige Fragen

+++ Warum werden Änderungen an Lernobjekten nicht sofort auf der öffentlichen Website widergespiegelt?

Änderungen an Lernobjekten und den zugehörigen Metadaten können einige Zeit dauern, bis sie in der nicht angemeldeten Benutzeroberfläche angezeigt werden. Die Aktualisierungen erfolgen in etwa 10 bis 15 Minuten, verglichen mit dem vorherigen täglichen Exportzyklus.

Wenn die letzten Änderungen auf der öffentlichen Site nicht sichtbar sind, müssen Administratoren und Autoren den Abschluss des Synchronisierungsprozesses zulassen, bevor sie es erneut überprüfen.

>[!NOTE]
>
>Das 10- bis 15-minütige Synchronisationsintervall wurde während der Funktionsdemonstration beobachtet. Informationen zum unterstützten Produktionszeitrahmen finden Sie in der veröffentlichten Service Level Agreement (SLA) für die Adobe Learning Manager-Synchronisierung.

+++

+++ Warum kann ein Administrator den Crawlerzugriff nicht aktivieren?

Für den Crawlerzugriff zur öffentlichen Auffindbarkeit muss das Adobe Learning Manager-Konto eine benutzerdefinierte Domäne verwenden. Der Administrator muss überprüfen, ob eine benutzerdefinierte Domäne für das Konto konfiguriert ist, bevor er den Crawlerzugriff aktiviert.

+++
