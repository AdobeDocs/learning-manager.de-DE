---
title: Verwalten von Suchmetadaten für Lernobjekte
description: Bearbeiten Sie Meta-Titel und Meta-Beschreibungen, um zu steuern, wie Kurse, Lernpfade und Zertifizierungen in Suchergebnissen und AI-Assistenten in Adobe Learning Manager angezeigt werden.
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# Verwalten von Suchmetadaten für Lernobjekte

Mit Adobe Learning Manager können Autoren Metadaten für Kurse, Lernpfade und Zertifizierungen verwalten, um ihre Auffindbarkeit durch Such-Engine und KI-Assistenten zu verbessern. Dadurch können potenzielle Teilnehmer relevante Lernmöglichkeiten entdecken.

Als Autor können Sie Meta-Titel und Meta-Beschreibungen für Lernobjekte verwalten, um zu steuern, wie ihre Informationen in Suchergebnissen angezeigt werden.

>[!NOTE]
> 
> Lernobjekte sind nur dann öffentlich sichtbar, wenn ein Administrator den öffentlichen Katalog aktiviert und die zugehörigen Kataloge öffentlich macht. Für die Bearbeitung benutzerdefinierter Metadaten ist eine Administratorkonfiguration erforderlich. Die Suche und KI-Erkennung ist nur für Konten mit einer benutzerdefinierten Domäne verfügbar.

## Bearbeiten von Such- und AI-Metadaten für Lernobjekte

Wenn der Administrator die automatische Generierung von Metadaten aktiviert, generiert Adobe Learning Manager automatisch Metadaten für Kurse, Lernpfade und Zertifizierungen, einschließlich des Metatitels, der Metabeschreibung und der strukturierten Daten. Suchassistenten und KI-Engine verwenden diese Informationen, um Lernobjektdetails zu erkennen und anzuzeigen. Sie erhalten den Modulinhalt nicht.

Die Seite **Metadaten für Suche und AI** ist nur für veröffentlichte Kurse, Lernpfade und Zertifizierungen verfügbar, wenn ein Administrator die **Autoren aktiviert, die Daten für jedes Lernobjekt** in den Einstellungen für den **öffentlichen Katalog** eingeben. Wenn diese Option nicht aktiviert ist, verwendet Adobe Learning Manager die automatisch generierten Metadaten.

Autoren können einen Meta-Titel und eine Meta-Beschreibung für Kurse, Lernpfade und Zertifizierungen bereitstellen. Die folgenden Standardwerte sind verfügbar:

- **Meta-Titel**: Verwendet den Titel des Lernobjekts.

- **Metabeschreibung**: Verwendet die Kurzbeschreibung des Lernobjekts.

Anpassen der Metadaten für einen veröffentlichten Kurs:

1. Navigieren Sie zur Seite **Kurskatalog**.

2. Öffnen Sie den Kurs, für den Sie die Metadaten bearbeiten möchten.

   ![Metadatenseite für Kurssuche](./assets/course-search-metadata-page.png)

3. Wählen Sie **Metadaten durchsuchen** aus.

   Dadurch wird die Seite **Metadaten durchsuchen** für den Kurs mit den folgenden Details geöffnet:

   1. **Meta-Titel**: Zeigt den Titel des Lernobjekts an.

   2. **Metabeschreibung**: Zeigt die Kurzbeschreibung des Lernobjekts an.

4. Wählen Sie **Bearbeiten**.

   ![Kurssuchmetadaten bearbeiten](./assets/edit-course-search-metadata.png)

5. Geben Sie einen **Meta-Titel** und eine **Meta-Beschreibung** für den Kurs ein.

6. Wählen Sie **Speichern**.

   Suchfelder und KI-Assistenten verwenden für die Engine, die Sie bearbeiten, benutzerdefinierte Werte statt automatisch generierter Werte. Wenn Sie nur den Meta-Titel oder die Meta-Beschreibung anpassen, behält das andere Feld seinen automatisch generierten Wert bei.

### Häufige Fragen

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ Warum kann ein Autor keine Suchmetadaten hinzufügen oder bearbeiten?

Die Optionen zum Bearbeiten des Meta-Titels und der Meta-Beschreibung stehen erst nach Veröffentlichung des Lernobjekts zur Verfügung. Der Autor muss das Lernobjekt veröffentlichen, bevor er seine Suchmetadaten hinzufügt oder bearbeitet.

+++
