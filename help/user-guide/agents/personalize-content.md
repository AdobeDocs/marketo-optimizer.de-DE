---
title: Personalisieren von E-Mail-Inhalten nach Persona
description: Verwenden Sie die Personalization-Kenntnisse zu Inhalten in Marketo Optimizer, um eine E-Mail in personalbasierte, dateninformierte Varianten zu verwandeln. Personalisieren oder Analysieren von E-Mails.
TQID: 'https://experienceleague.adobe.com/9fa1wfsHH6h46jJ-slLxMpB6fud1VHgmiWxbao-bWvo'
product_v2:
  - id: a8deb403-4b0c-4f5a-95c6-5e5bedc292ed
    internal-label: Marketo Optimizer
feature_v2:
  - id: 1650dadf-b034-5ac9-a309-77ad1e2f5035
    internal-label: Chat Interface
  - id: 46e599c6-e20f-5f67-9824-93415016f66b
    internal-label: Audiences
  - id: 64b90904-e4f0-5c1b-a871-8c6a40b204a1
    internal-label: Journeys
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2c26dd06e5aad24308b3220ab2e276fbe8773730
workflow-type: tm+mt
source-wordcount: '1440'
ht-degree: 0%
---

# Personalisieren von E-Mail-Inhalten nach Persona

Die Personalization _-Kenntnisse zu_ Inhalten wandeln eine E-Mail in personalbasierte, dateninformierte Varianten um, sodass Sie nicht für jede Audience eine separate E-Mail erstellen müssen. Anstatt eine Nachricht nach einem Ereignis zu senden, löst die Kenntnis Ihre Zielgruppe in [abgeleitete Persona](../audiences/personas.md)-Kohorten auf, liefert Einblicke und generiert personalisierte Varianten. Jede Variante wird als bedingter Inhalt in einer einzigen E-Mail gespeichert, sodass jede Person automatisch die Version erhält, die ihrer Rolle entspricht, wenn eine Journey sie sendet.

* **Qualifikation** - `content-personalization`
* **Aufruf** - Beschreiben Sie in der [Chat-Oberfläche](./chat-interface.md) eine Zielgruppe für eine neue E-Mail, oder wählen Sie **[!UICONTROL E-Mail personalisieren]** oder **[!UICONTROL E-Mail analysieren]** aus dem Menü _Mehr_ einer Entwurfs-[E-Mail in der Programmstruktur](../marketing/email-channel.md#personalize-analyze)
* **Lese-/Schreibvorgänge nach**-[!DNL Marketo Optimizer]

## Schlüsselkonzepte {#key-concepts}

| Begriff | Definition |
| --- | --- |
| **Persona-Kohorte** | Eine Gruppe von Personen, die eine [abgeleitete Rolle](../audiences/personas.md) gemeinsam haben, z. B. _CXO/EVP_ oder _einzelne Mitwirkende_. |
| **Segment** | Eine Gruppe von Personen, die durch beliebige Kriterien definiert werden, z. B. Persona, Branche oder Interaktionsstufe. Eine Persona-Kohorte ist ein Segment, das speziell durch eine abgeleitete Persona definiert wird, die mit anderen geteilt wird. |
| **Zielgruppe** | Die Zielgruppe, die Sie in natürlicher Sprache beschreiben. Die Qualifikation löst sie in übereinstimmende Persona-Kohorten auf. |
| **Insight** | Ein dateninformiertes Ergebnis über die Botschaften, die Positionierung oder den Ton, der für eine persönliche Kohorte am besten funktioniert, basierend auf Ihren eigenen Daten. |
| **Variante** | Eine personalisierte Version der E-Mail-Abschnitte, die Sie personalisieren möchten, die für eine persönliche Kohorte generiert wurde. |
| Personalisierte **KI-E-Mail** | Die einzelne gespeicherte E-Mail, die jede Variante als [bedingte Inhalte](../content/conditional-content.md) bündelt, wird blockiert. |
| **E-Mail-Audit** | Eine Überprüfung einer vorhandenen E-Mail für jedes Ihrer Zielgruppensegmente, die zeigt, was bei jeder Rolle Resonanz findet und was verbessert werden muss, bevor Sie personalisieren. |

## Voraussetzungen {#prerequisites}

* Zugriff auf [!DNL Marketo Optimizer] mit aktiviertem [!DNL CX Coworker].
* [Abgeleitete Personas](../audiences/personas.md) in Ihren Daten aufgelöst. Die Qualifikation beruht auf diesen Klassifizierungen, um Personalkohorten zu erstellen. Die Unterstützung benutzerdefinierter Personas ist für eine zukünftige Version geplant.
* Genug historische Daten für Einblicke. Wenn für eine Persona-Kohorte keine Einblicke verfügbar sind, sagt Ihnen die Fähigkeit, dass die Daten unzureichend sind, und greift auf allgemeine Best Practices für diese Persona zurück.
* Eine [E-Mail-Vorlage](../content/templates.md) oder ein vorhandener Entwurf [E-Mail](../marketing/email-channel.md) in einem Programm.
* Eine [Personen-Journey](../marketing/person-journeys.md) mit dem Aktionsknoten _E-Mail senden_, der zum Versand der personalisierten E-Mail verwendet wird.

## Erstellen und Personalisieren einer E-Mail aus einer Vorlage {#create-personalize-from-template}

Dieser Fluss verfasst eine neue E-Mail und personalisiert sie im selben Gespräch.

1. **Rufen Sie die `/content-personalization`-Qualifikation auf** in der Chat-Oberfläche von [!DNL Coworker].

1. **Inhalt bereitstellen.**

   Laden Sie eine Inhaltsübersicht hoch oder beschreiben Sie die gewünschten Inhalte in natürlicher Sprache.

1. **Vorlage auswählen** aus Ihrer [Vorlagen](../content/templates.md)-Bibliothek.

1. **Entwurf überprüfen.**

   [!DNL Coworker] ordnet den Inhalt der Vorlage zu und erstellt einen E-Mail-Entwurf. Sie können grundlegende Textbearbeitungen inline vornehmen.

   >[!WARNING]
   >
   >Während des Authorings sind nur grundlegende Textbearbeitungen inline verfügbar. Für erweiterte Bearbeitungen speichern Sie die E-Mail und öffnen Sie sie im visuellen Design-Bereich [&#128279;](../content/email-authoring.md).

1. **Zielgruppe** in natürlicher Sprache beschreiben.

1. **Überprüfen Sie die aufgelösten Personalkohorten**.

   [!DNL Coworker] prüft Ihre Daten und gibt die Persona-Kohorten zurück, die Ihrer Beschreibung entsprechen. Jede Kohorte wird gezählt. Überarbeiten Sie die Beschreibung der Zielgruppe und versuchen Sie es bei Bedarf erneut.

1. **Zielgruppe bestätigen**.

   Dann ruft [!DNL Coworker] Einblicke für jede aufgelöste Persona-Kohorte ab.

1. **Auswahl der zu personalisierenden Abschnitte**, z. B. der Betreffzeile oder eines Hauptteilabschnitts, und Überprüfung der erzeugten Varianten.

   Eine Variante neu erzeugen, wenn sie nicht geeignet ist. Die Anzahl der Rollenkohorten ist nicht festgelegt. Das hängt von Ihrer Zielgruppe und Ihren Daten ab.

1. **E-Mail speichern**.

   Alle Varianten werden in einer personalisierten KI-E-Mail gespeichert, nicht als separate E-Mails.

<!-- screenshot: Coworker chat panel showing the resolved persona cohorts with counts, and the "Personalized variants" review grid -->

## Analysieren einer vorhandenen E-Mail {#analyze-existing-email}

Das Tool _Analysieren_ ist nur für Entwurfs-E-Mails verfügbar. Nachdem eine E-Mail veröffentlicht wurde, kann sie nicht mehr geändert werden. Klicken Sie in der Programmstruktur auf das Symbol _Mehr_ (**…**) neben einer Entwurfs-[E-Mail](../marketing/email-channel.md#manage-emails) einfügen und **[!UICONTROL E-Mail analysieren]** auswählen.

![Programmbaum-E-Mail-Adresse Mehr Menü](../marketing/assets/email-tree-more-menu.png){width="400"}

So führen Sie ein E-Mail-Audit durch:

1. **Beschreiben Sie die Zielgruppe**, für die Sie eine Personalisierung durchführen möchten, in Bezug auf ihre Persona.

   Zum Beispiel _Personen in Marketing-Rollen_ oder _Personen in Führungsfunktionen_.

1. **Überprüfen Sie die E-Mail-Prüfung.**

   [!DNL Coworker] löst Ihre Beschreibung in Personensegmente auf und zeigt eine **E-Mail-Prüfung** an, auf der jedes Segment aufgelistet ist, und vergleicht dann die E-Mail mit jeder einzelnen Karte, um herauszustellen, was Resonanz findet und was verbessert werden muss.

1. [!DNL Coworker] fragt, was als Nächstes zu tun ist, einschließlich **[!UICONTROL Siehe Abschnitt-für-Abschnitt-Audit]** und **[!UICONTROL Personalisieren dieser E-Mail]**.

1. Wählen Sie **[!UICONTROL eine abschnittsweise Prüfung]** aus, um eine **_E-Mail-Analyse_**-Ansicht mit einem Persona-Selektor und spezifischen Empfehlungen für jeden Abschnitt zu öffnen.

   In jedem Abschnitt wird angezeigt, wie viele Änderungen empfohlen werden, und jede Rolle zeigt eine Anzahl von Empfehlungen an, z. B. `4 recommendations for SVP/VP`. Sie können die Empfehlungen auch direkt anwenden, indem Sie _Personalisieren_ im Chat eingeben.

1. Wählen Sie aus der Prüfung **[!UICONTROL Diese E-Mail personalisieren]**, um die Einblicke anzuwenden und Varianten zu generieren.

   Siehe folgenden Abschnitt: [_Personalisieren einer vorhandenen E-Mail_](#personalize-existing-email).

<!-- screenshot: Email analysis view with persona selector, per-section "N changes" badges, and "what needs work" recommendations -->

## Vorhandene E-Mail personalisieren {#personalize-existing-email}

Wählen Sie **[!UICONTROL E-Mail personalisieren]** aus dem Menü _Mehr_ einer Entwurfs-E-Mail in der Programmstruktur aus oder fahren Sie mit einem [E-Mail-Audit](#analyze-existing-email) fort, um eine bereits erstellte E-Mail zu personalisieren.

1. **Überprüfen Sie die aufgelösten Persona-Kohorten.**

   [!DNL Coworker] prüft Ihre Daten und gibt die Persona-Kohorten zurück, die Ihrer Beschreibung entsprechen. Jede Kohorte wird gezählt. Überarbeiten Sie die Beschreibung der Zielgruppe und versuchen Sie es bei Bedarf erneut.

   Wenn Sie bei diesem Schritt von einem E-Mail-Audit angekommen sind, wird [!DNL Coworker] direkt von den Audit-Einblicken aus fortgesetzt.

1. **Wählen Sie die zu personalisierenden Abschnitte** in der E-Mail-Vorschau aus, z. B. die Betreffzeile und bestimmte Inhaltsabschnitte, und bestätigen Sie den Vorgang.

1. **Überprüfen Sie die generierten Varianten.**

   Varianten können auch nach Branche unterschiedlich sein, z. B. ein CXO im Gesundheitswesen versus Finanzdienstleistungen. [!DNL Coworker] präsentiert ein **[!UICONTROL Raster personalisierter Varianten]**, eine Karte pro Personalkohorte, mit Betreffzeile, Überschrift, Hauptteil und einer **[!UICONTROL Vorschau]**-Option.

   Wählen Sie das Symbol _Informationen_ auf einer Karte aus, um die insight für diese Variante anzuzeigen (die Rolle, auf der sie basiert, und die Interaktions-insight, die sie darüber informiert hat), und erstellen Sie bei Bedarf eine Variante neu.

   Sie können das Raster nach Persona filtern.

1. **Set speichern.**

   Klicken Sie auf **[!UICONTROL Speichern]** und bestätigen Sie. [!DNL Coworker] bestätigt, dass die E-Mail jetzt in der KI-Bibliothek verfügbar ist, und fragt dann, ob die Änderungen auch auf die ursprüngliche E-Mail angewendet werden sollen, wodurch sie an Ort und Stelle aktualisiert wird.

<!-- screenshot: "Personalized variants" grid showing persona cards with subject, headline, body, Preview, and the info-icon insight tooltip -->

## Ausgabe gespeichert und in einem Journey verwendet {#saved-output}

Unabhängig davon, von welchem Fluss aus Sie beginnen, erstellt die Personalisierung eine einzelne _KI-personalisierte E-Mail_, die in der KI-Bibliothek gespeichert ist. Die E-Mail enthält [bedingte Inhalte](../content/conditional-content.md) Blöcke, die nach Persona verschlüsselt sind. Um Abschnitte zu bearbeiten, öffnen Sie sie im visuellen Design-Bereich [&#128279;](../content/email-authoring.md) und um eine Vorschau zur Auflösung der einzelnen Blöcke mit Persona-Schlüssel anzuzeigen, verwenden Sie **[!UICONTROL Inhalt simulieren]**.

Das System fügt einer Journey eine KI-personalisierte E-Mail anders hinzu als eine E-Mail aus der Programmstruktur. Sie wählen es aus der KI-Bibliothek im Knoten _E-Mail senden_ aus, legen eine Kanalkonfiguration fest und es wird veröffentlicht, wenn Sie die Journey veröffentlichen.

1. Wählen oder fügen Sie auf der Journey-Arbeitsfläche einen [_Aktionsknoten_ hinzu](../marketing/action-nodes.md#add-an-action-node) und legen Sie **[!UICONTROL Aktionsknoten auswählen]** auf **[!UICONTROL E-Mail senden]** fest.

1. Wählen Sie unter _[!UICONTROL E-Mail-Quelle]_ **[!UICONTROL Verwenden einer KI-personalisierten E-Mail]** aus und klicken Sie dann auf **[!UICONTROL E-Mail auswählen]**.

   ![Aktion durchführen - E-Mail senden - Verwenden einer KI-personalisierten E-Mail](../marketing/assets/person-action-node-email-source-personalized.png){width="450"}

1. Aktivieren Sie im Dialogfeld _[!UICONTROL KI-generierte E-Mail auswählen]_ das Kontrollkästchen für die gewünschte E-Mail und klicken Sie auf **[!UICONTROL Auswählen]**.

   Das Dialogfeld listet die in der KI-Bibliothek gespeicherten E-Mails auf.

   ![KI-generierte E-Mail-Dialogfelder auswählen](../marketing/assets/person-action-node-email-select-ai-generated.png){width="450" zoomable="yes"}

1. Klicken Sie in den Knoteneigenschaften auf **[!UICONTROL E-Mail bearbeiten]**.

   Der Knoten zeigt jetzt den E-Mail-Namen an, und die E-Mail wird unter der Journey in der Programmstruktur mit einem roten Symbol angezeigt, da sie noch nicht veröffentlicht wurde.

1. Wählen Sie auf der Registerkarte **[!UICONTROL Aktionen]** die Konfiguration **[!UICONTROL E-Mail-Kanal]** aus.

   Diese Konfiguration ist erforderlich, bevor die Journey veröffentlicht werden kann.

   ![Registerkarte „Aktionen“ mit der E-Mail-Kanalkonfiguration und der unveröffentlichten E-Mail unter der Journey in der Programmstruktur](../marketing/assets/person-action-node-email-ai-channel-configuration.png){width="700" zoomable="yes"}

1. Kehren Sie zur Journey zurück und [veröffentlichen Sie sie](../marketing/person-journeys.md#publish).

Wenn die Journey veröffentlicht wird, wird die KI-personalisierte E-Mail damit veröffentlicht, und ihr Symbol unter der Journey in der Programmstruktur ändert sich von Rot in Grün. Wenn sich das Symbol nicht sofort ändert, aktualisieren Sie die Programmstruktur.

![Nach der Veröffentlichung der Journey wird das grüne E-Mail-Symbol angezeigt](../marketing/assets/person-action-node-email-ai-published.png){width="350"}

## Laufzeitverhalten {#run-time-behavior}

Sie wählen die einzelne personalisierte KI-E-Mail in der Journey aus, nicht eine Variante pro Zielgruppe. Wenn der Journey ausgeführt wird, wird die E-Mail automatisch auf die Variante aufgelöst, die der Persona jedes Empfängers entspricht. Es wird keine Variante pro Empfänger ausgewählt.

## Einschränkungen {#limitations}

| Einschränkung | Detail |
| --- | --- |
| **Benutzerdefinierte Personas** | Noch nicht unterstützt. Die Qualifikation klassifiziert nur Persona-Kohorten aus vorkonfigurierten [abgeleiteten Personas](../audiences/personas.md). |
| **Nicht genügend Daten für Einblicke** | Wenn Ihre Daten keine insight für eine Persona-Kohorte unterstützen, gibt die Kenntnis dies an und greift auf allgemeine Best Practices für diese Persona zurück. |
| **Inline-Bearbeitung während des Authorings** | Wenn Sie [eine E-Mail aus einer Vorlage erstellen und personalisieren](#create-personalize-from-template), sind nur grundlegende Textbearbeitungen inline verfügbar. Für erweiterte Bearbeitungen ist der [visuelle Design-Bereich](../content/email-authoring.md) erforderlich. |
| **Startpunkt erforderlich** | Zum Personalisieren einer E-Mail ist entweder eine Vorlage oder ein vorhandener E-Mail-Entwurf in einem Programm erforderlich. |
