---
title: Suppression de robots dans Adobe Analytics
description: Comment supprimer des robots dans Adobe Analytics ?
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# Suppression de robots dans Adobe Analytics

Adobe Analytics propose plusieurs options pour supprimer le trafic de robots des rapports :

## Utiliser des règles de robots

Les méthodes de filtrage de robots standard et personnalisées sont prises en charge dans **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Suites de rapports]** > **[!UICONTROL Modifier les paramètres]** > **[!UICONTROL Général]** > **[!UICONTROL Règles de robots]** :

| Type de règle | Description |
|--- |--- |
| Règles standard relatives aux robots IAB | En sélectionnant l’option **[!UICONTROL Activer les règles de filtrage de robots IAB]**, vous utilisez la liste internationale des robots (International Spiders &amp; Robots List) fournie par l’[IAB](https://www.iab.com/) (Bureau international de la publicité) pour supprimer le trafic de robots. La plupart des clients sélectionnent au moins cette option. |
| Règles de robots personnalisées | Vous pouvez définir et ajouter des règles de robots personnalisées basées sur des agents utilisateur, des adresses IP ou des plages d’adresses IP. |

Pour plus d’informations, voir [Comprendre et configurer les règles de robots](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md).

## Utiliser le score de robots d’Edge Network {#edge-bot-score}

Si vous envoyez des données à Adobe Analytics via Adobe Experience Platform Edge Network, vous pouvez également utiliser la [détection des robots de flux de données](https://experienceleague.adobe.com/fr/docs/experience-platform/datastreams/bot-detection). La détection des robots des flux de données ajoute un score de robots de `0` à `1` à chaque événement, où `0` signifie que l’événement n’est pas considéré comme du trafic de robots. Selon la configuration de votre flux de données, le score peut inclure des valeurs décimales qui reflètent le degré de confiance de l’Edge Network dans le fait qu’un événement provient d’un robot.

Les données Analytics envoyées via Edge Network passent par les deux systèmes : la détection des robots des trains de données ajoute le score de robots, puis Analytics applique les [règles de robots de votre suite de rapports](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md). Les règles de robots Analytics n’utilisent pas le score de robots. Par conséquent, le score ne supprime aucune donnée des rapports de manière isolée. Comme les règles de robots Analytics suppriment déjà les accès qu’elles correspondent, le score de robots est plus utile pour le trafic que ces règles n’attrapent pas, comme les événements signalés par la détection basée sur un signal ou par les règles de détection de robots des trains de données. Pour utiliser le score de robots dans vos rapports :

1. Créez une [règle de traitement](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md) qui copie la variable de données contextuelles `a.x.botdetection.score` dans eVar. Le score est obtenu en tant que variable de données contextuelles, car `botDetection.score` ne fait pas partie des [champs XDM mappés automatiquement par Analytics](/help/implement/aep-edge/xdm-var-mapping.md).
1. Dans les [paramètres](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md) d’eVar, définissez **[!UICONTROL Expire après]** sur **[!UICONTROL Accès]** afin que chaque score s’applique uniquement à l’événement d’où il provient.
1. [Créez un segment](/help/components/segmentation/segmentation-workflow/seg-build.md) qui exclut les valeurs de score de robots que vous considérez comme du trafic de robots. Appliquez le segment à vos projets Analysis Workspace ou utilisez-le dans une [suite de rapports virtuelle](/help/components/vrs/vrs-about.md) pour supprimer ce trafic de tous les rapports.

>[!TIP]
>
>Les valeurs d’eVar sont au format texte. Les segments ne peuvent donc pas comparer numériquement les scores des robots. Utilisez plutôt des opérateurs de texte, tels que **[!UICONTROL égal à]** `1` ou **[!UICONTROL commence par]** `0.9`.

Pour générer des rapports également sur le nom du robot ou de la règle qui correspond, mappez `a.x.botdetection.name` à une seconde eVar.

## Utiliser une combinaison d’outils Adobe

En outre, comme les robots se transforment rapidement, Adobe propose plusieurs autres fonctionnalités performantes qui, lorsqu’elles sont combinées correctement et régulièrement, peuvent contribuer à venir à bout de ces ennemis de la qualité des données. Ces fonctionnalités sont les suivantes : service d’identification des visiteurs, segmentation, Data Warehouse, attributs du client et suites de rapports virtuelles. Voici un aperçu de la manière dont vous pouvez utiliser ces outils.

### Étape 1 : transmettre l’ECID de vos visiteurs dans un nouvel identifiant déclaré {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

Pour commencer, créez un nouvel ID déclaré dans le [Service principal People](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=fr). Transmettez l’ECID de votre visiteur à ce nouvel ID déclaré. Cela peut s’effectuer rapidement et facilement à l’aide des [balises dans Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=fr). Utilisons le nom « ECID » pour l’ID déclaré.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

Voici comment cet identifiant peut être capturé via l’élément de données. Veillez à renseigner correctement votre identifiant de l’organisation IMS dans l’élément de données.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

Une fois cet élément de données configuré, suivez [ces instructions](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=fr) pour transmettre les identifiants déclarés à l’outil ECID à l’aide des balises dans Adobe Experience Platform.

### Étape 2 : utiliser la segmentation pour identifier les robots

Maintenant que l’ECID de votre visiteur est transmis dans un ID déclaré, vous pouvez utiliser la [segmentation dans Analysis Workspace](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md) pour identifier les visiteurs qui se comportent comme des robots. Les robots sont souvent définis par leur comportement : visites à accès unique, agents utilisateurs inhabituels, informations inconnues de l’appareil ou du navigateur, aucun référent, nouveaux visiteurs, pages de destination inhabituelles, etc. Utilisez les puissances des analyses en profondeur et de la segmentation de Workspace pour identifier les robots qui ont échappé au filtrage IAB ainsi que les règles de robots de votre suite de rapports. Par exemple, voici une capture d’écran d’un segment que vous pouvez utiliser :

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### Étape 3 : exporter tous les [!DNL ECIDs] du segment via Data Warehouse {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

Maintenant que vous avez identifié les robots à l’aide de segments, l’étape suivante consiste à utiliser Data Warehouse pour extraire tous les ECID associés à ce segment. La copie d’écran montre comment vous devez configurer votre demande [Data Warehouse](/help/export/data-warehouse/data-warehouse.md) :

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

N’oubliez pas d’utiliser [!UICONTROL l’identifiant visiteur Experience Cloud] comme dimension et d’appliquer le segment « Robots ».

### Étape 4 : renvoyer cette liste à Adobe en tant qu’attribut du client

Une fois le rapport Data Warehouse généré, vous disposez d’une liste des ECID qui doivent être filtrés à partir des données historiques. Copiez et collez ces ECID dans un fichier .CSV vide avec seulement deux colonnes, ECID et Indicateur de robot.

* **ECID** : assurez-vous que cet en-tête de colonne correspond au nom que vous avez donné au nouvel ID déclaré ci-dessus.
* **Indicateur de robot** : ajoutez « Indicateur de robot » en tant que dimension de schéma d’attribut du client.

Utilisez ce fichier .CSV comme fichier d’importation d’attributs du client, puis abonnez vos suites de rapports à l’attribut du client, comme décrit dans cet [article de blog](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers).

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### Étape 5 : créer un segment qui utilise le nouvel attribut du client

Une fois votre jeu de données traité et intégré dans Analysis Workspace, créez un segment supplémentaire qui tire parti de votre nouvelle dimension d’attribut client « Indicateur de robot » et un conteneur [!UICONTROL Exclure] :

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### Étape 6 : utiliser ce segment comme filtre de suite de rapports virtuelle

Enfin, créez une [suite de rapports virtuelle](/help/components/vrs/vrs-about.md) qui utilise ce segment pour filtrer les robots identifiés :

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

Cette suite de rapports virtuelle récemment segmentée se caractérise désormais par un ensemble de données plus propre, les robots identifiés étant supprimés.

### Étape 7 : répéter régulièrement les étapes 2, 3 et 4

Définissez au moins un rappel mensuel pour identifier et filtrer les nouveaux robots, peut-être avant l’analyse régulièrement programmée.

>[!MORELIKETHIS]
>
>* [Amélioration Du Blocage Des Robots (Partie 1) : Principes De Base](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=fr)
>* [Amélioration du blocage des robots (partie 2) : identification des robots et utilisation de CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=fr)
>* [Amélioration Du Blocage Des Robots (Partie 3) : Le Gouverneur D’Accès](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=fr)

