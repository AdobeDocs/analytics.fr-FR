---
title: Notes de mise à jour actuelles d’Adobe Analytics
description: Afficher les notes de mise à jour actuelles dʼAdobe Analytics
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# Notes de mise à jour actuelles d’Adobe Analytics (octobre à décembre 2026)

**Dernière mise à jour** : 16 décembre 2026

Ces notes de mise à jour couvrent la période de publication d’octobre 2026. Les mises à jour d’Adobe Analytics fonctionnent sur un [modèle de diffusion continue](releases.md) qui permet une approche plus évolutive et plus progressive du déploiement des fonctionnalités. Par conséquent, ces notes de mise à jour sont mises à jour plusieurs fois par mois. Veuillez les vérifier régulièrement.

## Nouvelles fonctionnalités ou améliorations {#features}

| Fonctionnalité et description | [Le déploiement commence](releases.md) | [Disponibilité générale](releases.md) |
| ----------- | ---------- | ---- |
| **Autorisation en lecture seule pour le serveur MCP Adobe Analytics**<br/> Les administrateurs peuvent désormais donner aux utilisateurs un accès en lecture seule au serveur MCP Adobe Analytics. Le nouvel élément d’autorisation [!UICONTROL Accès en lecture seule MCP] donne aux utilisateurs et utilisatrices l’accès à tous les outils en lecture seule, sans leur permettre de créer des projets, des segments ou des mesures calculées.<p>L&#39;élément d&#39;autorisation [!UICONTROL Accès MCP] existant est renommé [!UICONTROL Accès MCP complet]. Les utilisateurs et utilisatrices bénéficiant de cette autorisation conservent l’accès à tous les outils, y compris ceux qui créent, modifient ou suppriment des composants.</p><p>Pour plus d’informations, voir [Configurer des autorisations](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) dans la documentation du serveur MCP Adobe Analytics.</p> | | 6 Octobre 2026 |
| **Zone de travail de Parcours : comparer des pourcentages**<br/> Lors de la comparaison d’un parcours à une période précédente, vous pouvez désormais activer la nouvelle option [!UICONTROL Comparer des pourcentages] pour afficher le changement en points de pourcentage pour chaque nœud, flèche et abandon. Cela s’avère utile pour la comparaison des taux, tels que la rétention entre les nœuds ou les abandons, car la comparaison reste précise même lorsque le nombre de personnes dans le parcours diffère entre les périodes.<p>Pour plus d’informations, voir « Comparer les pourcentages » dans [Configurer une visualisation de zone de travail de Parcours](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 Octobre 2026 |
| **Libellés de légende concis dans les visualisations**<br/> Vous pouvez désormais raccourcir les libellés de légende des visualisations, ce qui vous permet de les distinguer en un coup d’œil. Le paramètre [!UICONTROL Libellés concis] se concentre intelligemment sur les informations qui différencient un libellé d’un autre en supprimant la mesure, le segment, l’élément de dimension ou les noms de période que chaque libellé partage.<p>Sans libellés concis, chaque libellé de légende répète les noms partagés, ce qui peut entraîner des libellés longs dont les différences ne sont visibles qu’au survol.</p><p>Les libellés concis sont désactivés par défaut et sont disponibles pour les visualisations en aires, barres, zone de liste, anneau, histogramme, barre horizontale, ligne et de Venn, y compris les versions empilées.</p><p>Pour plus d&#39;informations, voir [Étiquettes concises](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 Octobre 2026 |
| **Générer automatiquement des descriptions pour les composants et les projets** <br/>Vous pouvez désormais générer automatiquement des descriptions pour les dimensions, les mesures, les mesures calculées, les segments et les périodes. Cela permet aux utilisateurs de Workspace de savoir quels composants utiliser, en particulier dans les organisations qui disposent de bibliothèques de composants volumineuses. <p>Vous pouvez générer une description pour un seul composant ou générer des descriptions pour de nombreux composants en même temps. Pour plus d&#39;informations, voir [Générer automatiquement des descriptions](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Vous pouvez également générer des descriptions pour les projets Workspace lorsque vous [enregistrez un projet](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md) ou à partir des [informations et paramètres du projet](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 Octobre 2026 | 18 Novembre 2026 |
| **Améliorations des données de classification dans les rapports Data Warehouse**<br/> Les données de classification sont désormais plus précises dans les rapports Data Warehouse. Grâce à ces améliorations, vous remarquerez peut-être les différences suivantes dans vos rapports Data Warehouse :<ul><li>**Valeurs vides là où vous voyiez auparavant les valeurs de classification** : lorsqu’une valeur de classification est supprimée d’un ensemble de classifications, Data Warehouse affiche désormais correctement un champ vide. Auparavant, une valeur de classification supprimée pouvait continuer à apparaître dans les rapports ultérieurs.</li><li>**Valeurs de classification plus complètes** : dans certains cas, Data Warehouse n’affichait auparavant qu’une seule des différentes valeurs de classification. Data Warehouse affiche désormais chaque valeur.</li><li>**Les valeurs de classification peuvent être représentées différemment dans Analysis Workspace (peu fréquent)** : Data Warehouse peut afficher toutes les valeurs de classification associées, tandis qu’Analysis Workspace présente une seule valeur. Par conséquent, les valeurs de classification peuvent parfois différer entre Data Warehouse et Analysis Workspace.</li></ul><p>Pour plus d’informations, voir [Dimensions de classification dans Data Warehouse](/help/export/data-warehouse/component-support.md#classifications).</p> | 14 Octobre 2026 | Janvier 2027 |
| **Amélioration de la gestion des espaces dans les segments Data Warehouse**<br/> Pour s’aligner plus étroitement sur Analysis Workspace, Data Warehouse conserve désormais les espaces dans les valeurs de segment. Cela inclut les espaces au début, au milieu ou à la fin d’une valeur.<p>Auparavant, les espaces gérés par Data Warehouse étaient les suivants :</p><ul><li>Les espaces au début et à la fin d’une valeur de segment ont été supprimés.</li><li>Les espaces entre les mots ont été traités comme des séparateurs pour les opérateurs « contient », de sorte que chaque mot a été évalué comme une valeur distincte.</li><li>Les valeurs contenant uniquement des espaces ont été ignorées pour les opérateurs « contains ».</li></ul><p>Suite à cette modification, certains rapports Data Warehouse qui utilisent des segments peuvent renvoyer des résultats différents. Si vos segments utilisent des valeurs qui incluent des espaces, vérifiez que ces rapports renvoient les résultats attendus.</p><p>Pour plus d’informations, voir [Espaces dans les valeurs de segment](/help/components/segmentation/seg-reference/seg-operators.md#spaces).</p> | | 4 janvier 2027 |
| **Intégration de Adobe Brand Visibility**<br/> Connectez Adobe Brand Visibility aux données Adobe Analytics de votre entreprise afin de mesurer la manière dont les découvertes basées sur l’IA se traduisent par un engagement réel sur le site web et des résultats commerciaux.<p>(Lien vers la documentation à suivre.)</p> | | À déterminer <br/>(prévu à l’origine pour octobre 2026) |
| **CX Enterprise Coworker : analyser les données d’Adobe Analytics dans la conversation avec un collègue** <br/>La conversation avec Adobe CX Enterprise Coworker peut désormais effectuer une analyse avancée des données, ce qui était auparavant possible uniquement dans Analysis Workspace. Le Module de conversation avec les collègues accède aux données de vos suites de rapports Adobe Analytics, ce qui vous permet d’explorer ces données et d’obtenir des réponses aux invites en langage naturel.<p>Pour plus d’informations, voir [Analyse des données avec la conversation de collègue](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/data-insights/analytics-overview) dans la documentation d’Adobe CX Enterprise Coworker.</p> | 2 Octobre 2026 | 29 Octobre 2026<p>(Initialement prévu pour le 25 septembre 2026)</p> |
| **CX Enterprise Coworker : l’analyse des causes premières pour les données d’Adobe Analytics**<br/> Le chat des collègues peut désormais déterminer pourquoi une mesure a été modifiée dans vos suites de rapports Adobe Analytics, au lieu de se contenter de signaler qu’elle a été modifiée. Demandez-lui s’il y a eu une modification d’une mesure connue sur une période connue, par exemple « Pourquoi le chiffre d’affaires a-t-il augmenté mardi ? », et la discussion avec les collaborateurs fait apparaître les dimensions et les segments qui ont contribué à la modification.<p>Pour plus d’informations, consultez [Présentation des performances commerciales](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance) dans la documentation d’Adobe CX Enterprise Coworker.</p> | 13 Octobre 2026 | 29 Octobre 2026 |
| **CX Enterprise Coworker : ouvrez des visualisations dans Analysis Workspace**<br/> Lorsque la conversation avec un collègue crée une visualisation à partir de vos données Adobe Analytics, vous pouvez maintenant l’ouvrir dans un nouveau projet Analysis Workspace pour une analyse plus approfondie et un contrôle plus granulaire. <p>Pour plus d’informations, voir [Ouvrir une visualisation dans Analysis Workspace](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace) dans la documentation d’Adobe CX Enterprise Coworker.</p> | 13 Octobre 2026 | 29 Octobre 2026 |
| **CX Enterprise Coworker : migrer les projets vers Customer Journey Analytics**<br/> Vous pouvez désormais utiliser Coworker pour migrer les projets Adobe Analytics et leurs composants associés vers Customer Journey Analytics. Coworker confirme que les dimensions et mesures de votre projet sont mappées à votre vue de données Customer Journey Analytics, vous aide à mapper celles qui ne le sont pas, puis recrée le projet dans Customer Journey Analytics. Les utilisateurs disposant de l’autorisation [!UICONTROL Migration des composants] peuvent migrer des projets avec Coworker, même s’ils ne sont pas administrateurs. <p>Auparavant, vous pouviez migrer des projets uniquement dans l’interface utilisateur d’Adobe Analytics ou avec les API Adobe Analytics 2.0.</p><p>Pour plus d’informations, consultez [Migration de projets Adobe Analytics vers Customer Journey Analytics avec un collègue](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja) dans la documentation d’Adobe CX Enterprise Coworker.</p> | 26 Octobre 2026 | 29 Octobre 2026 |

### Correctifs dans Adobe Analytics

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map** : AN-510096, AN-503091, AN-496222, AN-493863, AN-494351
**Analysis Workspace** : AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057
**Classifications** : AN-512607, AN-506741, AN-508162, AN-507906, AN-507909, AN-508517, AN-506222, AN-500535, AN-504169, AN-504585, AN-503092, AN-502917, AN-501788, AN-501783, AN-503575, AN-503860, AN-503165, AN-500962, AN-498807, AN-496198, AN-495622, AN-495205, AN-495819, AN-495341, AN-499745, AN-496967, AN-490948, AN-493498 AN-498821, AN-498768, AN-498556, AN-510527, AN-509709, AN-506799, AN-512661, AN-498926, AN-496836, AN-467069, AN-466014, AN-493538, AN-406222 349920 510479 514768 504243 512641 514649 496741 406130
**Flux de données et Data Warehouse** : AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-510039, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-441914, AN-512233, AN-504171, AN-502897, AN-503551, AN-
**Migration** : AN-504339, AN-505417
**Exports** : AN-505906, AN-502102, AN-497063
**Report Builder** : AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Reporting** : AN-497784, AN-502251, AN-498998, AN-493268, AN-494748, AN-451383, AN-519210
**Suites de rapports** : AN-512625, AN-506697, AN-495181, AN-499750, AN-510645, AN-502121, AN-466966
**Rapports planifiés** : AN-512029, AN-498635, AN-494373, AN-493900
**Segmentation** : AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078
**Autre** : AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399, AN-510733

### Avis importants pour les administrateurs d’Adobe Analytics {#admin}

| Avis | Date d’ajout ou de mise à jour | Description |
| --- | --- | --- |
| **Modification à venir des données DMA dans les flux de données** | 15 Décembre 2026 | Nielsen a mis à jour les conditions de licence de ses données de zone de marché désignée (DMA) en ce qui concerne les flux de données. À compter du **31 mars 2027**, les colonnes `geo_dma` et `m_geo_dma` des flux de données ne sont renseignées que pour les organisations qui ont un contrat de licence directement avec Nielsen. Pour toutes les autres organisations, ces colonnes restent dans les flux de données afin que les configurations de flux existantes continuent à fonctionner, mais elles contiennent une chaîne vide (`""`) dans les fichiers nouvellement diffusés.<p>Cette modification n’a aucune incidence sur les données DMA dans Analysis Workspace, Data Warehouse ou les rapports planifiés. Les fichiers de flux de données livrés avant le 31 mars 2027 ne sont pas modifiés.</p><p>Si votre organisation s’appuie sur les données DMA dans les flux de données, commencez le processus de licence de Nielsen bien avant le 31 mars 2027 afin d’éviter toute interruption.</p><p>Pour plus d’informations, notamment sur la manière d’activer les données DMA pour votre organisation après l’obtention d’une licence Nielsen, consultez [Données DMA dans les flux de données](/help/export/analytics-data-feed/c-df-contents/dma-data.md).</p> |

### Avis de fin de vie {#eol}

| Produit ou fonctionnalité en fin de vie | Date d’ajout ou de mise à jour | Description |
| --- | --- | --- |
| **Report Builder hérité** | 18 juin 2025 | L’ancien complément Report Builder a été retiré en juin 2026. Tous les utilisateurs et utilisatrices doivent commencer à mettre à niveau leurs anciens classeurs vers le [nouveau Report Builder](/help/analyze/report-builder/rb-overview.md). Le nouveau Report Builder est disponible pour les clientes et clients d’Adobe Analytics et de Customer Journey Analytics. Il assure la [quasi-parité des fonctionnalités](/help/analyze/report-builder/convert-workbooks.md#unsupported), et propose de nombreuses nouvelles fonctionnalités pratiques et des améliorations de l’interface d’utilisation. Pour faciliter le processus de mise à niveau, le nouveau Report Builder comprend une fonction de conversion facile des classeurs. Le nouveau Report Builder n’est disponible que sous forme de module complémentaire dans Microsoft Store. De nombreuses organisations exigent un processus d’approbation interne avant que le module complémentaire ne soit mis à la disposition des utilisateurs et utilisatrices. Prévoyez suffisamment de temps pour ce processus et commencez à travailler dès maintenant avec votre organisation afin de disposer de suffisamment de temps pour mettre à niveau vos classeurs avant la date de fin de validité. |
| **API Adobe Analytics (version 1.4)** | 17 juillet 2024 | Le **31 août 2026**, les services d’API hérités d’Analytics suivants ont atteint leur fin de vie et ont été fermés, et les intégrations créées à l’aide de ces services ne fonctionnent plus :<ul><li>API Adobe Analytics (version 1.4)</li><li>Authentification WSSE Adobe Analytics</li></ul><p>Les intégrations qui utilisent l’API Adobe Analytics (version 1.4) doivent migrer vers l’[API Adobe Analytics 2.0](https://developer.adobe.com/analytics-apis/docs/2.0/?lang=fr), tandis que les intégrations WSSE doivent migrer vers un protocole d’authentification basé sur OAuth dans [Adobe Developer Console](https://developer.adobe.com/console).</p><p>Pour obtenir des réponses aux questions courantes et d’autres conseils, reportez-vous à la [FAQ sur la fin de vie des API Adobe Analytics 1.4](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/).</p> |

## AppMeasurement

Pour connaître les dernières mises à jour des versions d’AppMeasurement, reportez-vous aux [notes de mise à jour d’AppMeasurement](https://github.com/adobe/appmeasurement/releases).

## Fonctionnalités reportées

| Fonctionnalité et description | [Le déploiement commence](releases.md) | [Disponibilité générale](releases.md) |
| -----------|-----------|-----------|
| **Services de médias en streaming : prise en charge des données de planning** <br/>Vous pouvez désormais charger des données planifiées antérieures de contenu de médias en streaming et en direct afin de suivre l’audience plus facilement et avec plus de précision.<p>Voici quelques exemples de contenu en direct pris en charge avec le chargement des données de planning :</p><ul><li>Plateformes FAST (Free Ad Supported TV)</li><li>Flux locaux</li><li>Sports en direct</li></ul><p>Le chargement des données de planning vous permet de suivre les données d’audience de chaque programme diffusé pendant la période que vous indiquez dans le fichier de chargement. Vous pouvez même recueillir des données d’audience pour des sujets ou des segments de programme spécifiques.</p><p>Ces fonctionnalités sont disponibles quelle que soit la manière dont vous avez mis en œuvre Streaming Media Collection.</p><p>Auparavant, il était difficile d’associer avec précision une session donnée à des programmes spécifiques lors de l’analyse du contenu en direct, et il était impossible de l’associer à des sujets ou à des segments de programme individuels.</p><p>Pour plus d’informations, consultez [Charger les données du planning pour suivre le contenu en direct](https://experienceleague.adobe.com/fr/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 octobre 2025 | À confirmer<p>(Initialement prévu pour le 29 octobre 2025)</p> |


>[!MORELIKETHIS]
>
>* [Notes de mise à jour précédentes pour 2026](/help/release-notes/2026.md)
>* [Notes de mise à jour de Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=fr)
>* [Notes de mise à jour des services de médias en streaming](https://experienceleague.adobe.com/fr/docs/media-analytics/using/release-notes/release-notes)
>* Dernières mises à jour des [produits Adobe CX Enterprise](https://business.adobe.com/fr/products/adobe-experience-cloud-products.html)

