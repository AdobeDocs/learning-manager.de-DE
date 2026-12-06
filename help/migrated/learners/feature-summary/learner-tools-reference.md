---
description: Erfahren Sie, was die Teilnehmer mit dem Adobe Learning Manager Model Context Protocol-Server tun können und welche Tools die einzelnen Funktionen unterstützen.
jcr-language: en_us
title: Teilnehmer-Tools für den Model Context Protocol-Server
exl-id: 4509b984-d0ba-4b7e-a0bb-803aa235fd1e
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '469'
ht-degree: 0%
---

# Teilnehmer-Tools für den Model Context Protocol-Server

## Übersicht

Jede Funktion wird als angemeldeter Teilnehmer ausgeführt, nachdem der Teilnehmer eine Verbindung hergestellt hat. Eine Anforderung gibt nur den Inhalt zurück, auf den dieser Teilnehmer in Adobe Learning Manager zugreifen kann. Weitere Informationen finden Sie unter [Verbinden Ihres AI-Clients](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md).

## Teilnehmerfunktionen

| **Funktion** | **Welche Möglichkeiten Teilnehmer haben** | **Beispielanforderung** |
|----|----|----|
| Lerninhalte suchen | Kurse, Zertifizierungen und Lernpfade finden | Welche Führungskurse gibt es? |
| Registrierungen anzeigen | Anmeldungen und ordnungsgemäße Lerninhalte prüfen | Welche meiner Kurse laufen demnächst ab? |
| Lernfragen stellen | Antworten auf Fragen zu Lerninhalten | Was bedeutet Management von Lieferkettenrisiken in FedRAMP? |
| Lernpfade generieren | Erstellen personalisierter Lernpfade | Helfen Sie mir, Kurse zu finden, die Kenntnisse im Projektmanagement erweitern. |
| Speichern von Lernpfaden | Generierte Lernpfade speichern | Speichern Sie diesen Lernpfad. |

## Unterstützte MCP-Werkzeuge

Der Adobe Learning Manager MCP-Server legt die folgenden Teilnehmerwerkzeuge.

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 84%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>Name des Tools</strong></p></th>
<th style="text-align: center;"><p><strong>Beschreibung</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>search_learning_items</p></td>
<td><p>Suchen Sie im Katalog nach Kursen, Lernpfaden, Zertifizierungen, Arbeitshilfen, Abzeichen, Kenntnissen, Katalogen und Tags. Filtern Sie nach Teilnehmerstatus, Kenntnissen, Tag, Katalog, Bereitstellungsformat, Preis und Sprache. Verwenden Sie für Themenfragen "answer_learning_content_question". Beispiel: "Python-Anfängerkurse."</p></td>
</tr>
<tr>
<td><p>list_my_learning_enrollments</p></td>
<td><p>Listen Sie die registrierten, laufenden und abgeschlossenen Kurse, Lernpfade, Zertifizierungen und Arbeitshilfen des Teilnehmers mit Status, Fortschritt und Termin auf. Filtern Sie nach Lernobjekttyp oder Abschlussstatus. Die Ergebnisse zeigen zuerst die letzten Registrierungen an. Beispiel: "Was ist bald fällig?"</p></td>
</tr>
<tr>
<td><p>get_learning_object</p></td>
<td><p>Erhalten Sie die vollständigen Details eines Kurses, eines Lernpfads, einer Zertifizierung oder einer Arbeitshilfe nach ID, optional mit Instanzen, Kenntnissen und Sub-Lernobjekten. Rufen Sie die ID aus search_learning_items oder list_my_learning_enrollments ab.</p></td>
</tr>
<tr>
<td><p>get_my_learning_profile</p></td>
<td><p>Rufen Sie das Profil des Teilnehmers ab, einschließlich Konto- und Managerdetails. Verwenden Sie für Registrierungen und den Fortschritt list_my_learning_enrollments.</p></td>
</tr>
<tr>
<td><p>answer_learning_content_question</p></td>
<td><p>Beantworten Sie Fragen zu Lerninhalten, die auf dem Lern-Material basieren und in den Quell-Lernobjekten zitiert werden. Fassen Sie ein Lernobjekt zusammen, oder vergleichen Sie zwei nebeneinander, um die Abdeckung, die Tiefe, die Voraussetzungen und die Zielgruppe zu ermitteln. Um Inhalte zu suchen oder aufzulisten, verwenden Sie search_learning_items oder list_my_learning_enrollments. Beispiel: "Erläutern Sie TCP und UDP, wie in meinem Netzwerkkurs beschrieben."</p>
<p>Der AI-Client erstellt die angezeigte Antwort aus der Antwort des Tools. Das Sprachenmodell, Ihre Präferenzen, Projektanweisungen und der Wortlaut Ihrer Frage können den Wortlaut, die Formatierung und den Detailgrad der Antwort ändern. Eine Antwort in Claude oder ChatGPT kann sich daher in der Präsentation von einer Antwort auf dieselbe Frage im Adobe Learning Manager Learning Assistant unterscheiden. Dieses Verhalten ist zu erwarten; Adobe Learning Manager steuert nicht die endgültige Präsentation des AI-Clients.</p></td>
</tr>
<tr>
<td><p>personalized_learning_path</p></td>
<td><p>Empfehlen Sie Kurse, die den Zielen, Themen und Bedürfnissen eines Teilnehmers entsprechen. Speichern Sie einen genehmigten Pfad im Konto des Teilnehmers. Listen Sie gespeicherte Pfade auf, oder rufen Sie Details und Kurse eines Pfades nach ID ab.</p></td>
</tr>
</tbody>
</table>

>[!IMPORTANT]
>
>Tool-Namen werden als Referenz angezeigt und können je nach Client-Implementierung variieren.
