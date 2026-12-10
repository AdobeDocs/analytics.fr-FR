---
description: Les règles relatives aux robots vous permettent de supprimer de votre suite de rapports le trafic généré par des bots et des robots d’indexation connus. La suppression du trafic de robots permet d’obtenir une mesure plus précise de l’activité des utilisateurs sur votre site web.
title: Comprendre et configurer des règles de robot
feature: Bot Removal
role: Admin
exl-id: 1c0009f6-2746-4ef1-8dcb-e2693617e91e
TQID: 'https://experienceleague.adobe.com/ppKgywVKg1ikX433Qoz2yYYBFuwjrQfow0kSE-tfQwA'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '1731'
ht-degree: 66%
---
# Comprendre et configurer des règles de robot

Les règles relatives aux robots vous permettent de supprimer de votre suite de rapports le trafic généré par des bots et des robots d’indexation connus. La suppression du trafic de robots permet d’obtenir une mesure plus précise de l’activité des utilisateurs sur votre site web.

Une fois les règles de robots définies, elles servent de critères de comparaison pour tout le trafic entrant. Le trafic qui correspond à l’une de ces règles n’est ni collecté dans la suite de rapports, ni inclus dans les mesures de trafic.

La suppression du trafic des robots réduit généralement le volume de trafic ainsi que les mesures de conversion. De nombreux clients et clientes constatent que la suppression du trafic de robots entraîne une augmentation des taux de conversion et d’autres mesures d’utilisation.

Les données de trafic de robots sont stockées dans un référentiel distinct pour être affichées dans les rapports Robots et Pages de robots .

>[!NOTE]
>
>Adobe Experience Platform Edge Network fournit un [service de détection de robots](https://experienceleague.adobe.com/fr/docs/experience-platform/datastreams/bot-detection) distinct qui ajoute un score de robots aux données envoyées via Edge Network. Les données Analytics envoyées via Edge Network passent par les deux systèmes, mais les règles de robots Analytics n’utilisent pas le score de robots. Les deux systèmes peuvent utiliser la liste de robots IAB, mais leurs résultats peuvent différer, car la détection des robots de train de données prend également en charge ses propres règles et la détection basée sur les signaux. Pour utiliser le score de robot dans les rapports Analytics, consultez [Utiliser le score de robot Edge Network](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score).

## Mise à jour ou chargement de règles de robots

>[!IMPORTANT]
>
>Avant de supprimer le trafic de robots, contactez les parties intéressées afin de vous assurer qu’elles sont en mesure d’apporter les modifications nécessaires aux indicateurs clés de performance à la suite de ce changement. Si possible, nous vous conseillons d’abord de supprimer le trafic de robots d’une petite suite de rapports afin d’évaluer l’impact potentiel.


>[!BEGINSHADEBOX]

Voir ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Configurer des règles de robots](https://experienceleague.adobe.com/en/docs/analytics-learn/tutorials/administration/manage-report-suites/configure-bot-rules-in-analytics){target="_blank"} pour une vidéo de démonstration.

>[!ENDSHADEBOX]


Pour mettre à jour ou charger des règles de robots :

1. Accédez à **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Suites de rapports]**.

1. Select la suite de rapports dans laquelle vous souhaitez mettre à jour les règles de robots, puis sélectionnez **[!UICONTROL Modifier les paramètres]** > **[!UICONTROL Général]** > **[!UICONTROL Règles de robots]**.

1. Utilisez l’une des options suivantes pour mettre à jour ou charger des règles de robots pour la suite de rapports :

   * Select [!UICONTROL **Activez les règles de filtrage des robots IAB**] pour supprimer les robots dans la liste internationale d’araignées et de robots IAB (Bureau international Advertising) pour supprimer le trafic de robots.

     Nous vous recommandons de sélectionner cette option au minimum.

     Pour plus d&#39;informations, consultez la section ci-dessous, [Règles de robots IAB standard](#standard-iab-bot-rules).

   * Select [!UICONTROL **Ajoutez une règle**] pour définir et ajouter des règles de robots personnalisées en fonction des agents utilisateurs, des adresses IP ou des plages d’adresses IP.

     Pour plus d’informations, consultez la section ci-dessous, [Règles de robots personnalisées](#custom-bot-rules).

   * En regard de la zone [!UICONTROL **Fichier de robot CSV Select à importer**], sélectionnez [!UICONTROL **Choisir un fichier**], puis sélectionnez le fichier CSV qui définit les règles de robots.

     Pour plus d’informations, consultez la section ci-dessous, [Charger des règles de robots](#upload-bot-rules).

1. Sélectionnez [!UICONTROL **Enregistrer**].

## Règles de robots IAB standard

Activez les règles de robots IAB standard en cochant la case [!UICONTROL Activer les règles de filtrage de robots IAB]. Cette sélection va supprimer les robots figurant dans la liste internationale des robots et robots d’indexation de l’IAB (International Advertising Bureau) afin d’éliminer le trafic généré par les robots. Adobe met à jour cette liste de lʼIAB tous les mois.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-iab-checkbox.png)

Adobe n’est pas en mesure de fournir la liste détaillée des robots de l’IAB aux clients. Vous pouvez cependant utiliser le rapport Robots pour consulter la liste des robots qui ont accédé à votre site. Pour soumettre un robot à la liste de l’IAB, consultez l’[IAB](https://www.iab.com).

Pour plus d&#39;informations sur l&#39;activation des règles de robots IAB standard dans une suite de rapports, consultez [Mettre à jour ou charger des règles de robots](#update-or-upload-bot-rules).

## Règles de robots personnalisées

>[!NOTE]
>
>Il est possible de définir manuellement 500 règles dans l’interface utilisateur. Au-delà de cette limite, les règles doivent être gérées en bloc au moyen des options Importer un fichier et Exporter des règles de robots.

Les règles de robots personnalisées vous permettent de filtrer les conditions basées sur le trafic que vous définissez. Pour lancer le processus d’activation des règles de robots personnalisées dans une suite de rapports, consultez [Mettre à jour ou charger des règles de robots](#update-or-upload-bot-rules).

Les règles de robots personnalisées sont définies à l’aide des types de conditions suivants :

* Agent utilisateur
* Adresse IP
* Plage IP

Plusieurs conditions peuvent être définies pour une seule règle. Dans le cas de conditions multiples, une correspondance est établie à l’aide de l’opérateur « OU ». Si vous indiquez, par exemple, une valeur pour Agent utilisateur et Adresse IP, le trafic est considéré comme du trafic de robots si l’une des conditions est remplie.

### Agent utilisateur

Une condition Agent utilisateur vérifie la valeur correspondante afin de déterminer si elle **[!UICONTROL contient]** ou **[!UICONTROL commence par]** la chaîne spécifiée. En cas de sélection de l’option **[!UICONTROL contient]**, une correspondance est établie avec la sous-chaîne si elle est présente dans l’agent utilisateur.

Des valeurs facultatives peuvent être incluses dans la liste **[!UICONTROL ne contient pas]** afin de définir les valeurs qui ne peuvent pas se trouver dans l’agent utilisateur pour qu’une correspondance soit établie. Vous pouvez inclure plusieurs valeurs, à raison d’une valeur par ligne. Si l’agent utilisateur répond aux critères spécifiés dans la chaîne de correspondance, mais contient également une chaîne reprise dans la liste « ne contient pas », il n’est pas considéré comme une correspondance.

Le champ **[!UICONTROL contient]** est limité à 100 caractères. La liste « ne contient pas » est limitée à 255 caractères, moins un caractère séparateur pour chaque nouvelle ligne. (Cela équivaut au nombre de chaînes - 1. Si vous spécifiez 4 *ne contient pas* chaînes, 3 caractères de séparation sont requis.) Toutes les correspondances de chaîne ne respectent pas la casse.

### Adresse IP (avec correspondances de caractères génériques)

Établit une correspondance avec une ou plusieurs adresses IP dans le même bloc à l’aide de caractères génériques (&#42;). Indiquez les valeurs numériques de l’adresse IP avec laquelle vous souhaitez établir une correspondance. Remplacez par &#42; toutes les valeurs que vous souhaitez faire correspondre à l’aide d’un caractère générique. La liste suivante contient des exemples de chaînes de correspondance d’adresses IP :

```
10.10.10.1
10.10.10.*
```

### Plage d’adresses IP

Indiquez les plages de début et de fin des adresses IP avec lesquelles vous souhaitez établir une correspondance. Remplacez par &#42; toutes les valeurs que vous souhaitez faire correspondre à l’aide d’un caractère générique.

### Définir une règle de robot personnalisée

1. Accédez à **[!UICONTROL Analytics]** > **[!UICONTROL Admin]**, sélectionnez une ou plusieurs suites de rapports, puis cliquez sur **[!UICONTROL Général]** > **[!UICONTROL Règles de robots]**.
1. Cliquez sur **[!UICONTROL Ajouter une règle]** et définissez ensuite une ou plusieurs conditions de correspondance.
1. Cliquez sur **[!UICONTROL Enregistrer]**. La modification doit normalement être prise en compte dans les 30 minutes.

## Télécharger des règles de robots

Pour importer en masse des règles relatives aux robots, vous pouvez charger un fichier CSV (valeurs séparées par des virgules) qui les définit.

1. Pour lancer le processus de chargement de règles de robots dans une suite de rapports, consultez [Mettre à jour ou charger des règles de robots](#update-or-upload-bot-rules).

1. Créez un fichier CSV avec les colonnes suivantes, sur la ligne 1 de la feuille de calcul et dans l’ordre présenté :

   | Colonne 1, ligne 1 | Colonne 2, ligne 1 | Colonne 3, ligne 1 | Colonne 4, ligne 1 | Colonne 5, ligne 1 | Colonne 6, ligne 1 |
   |--- |--- |---|---|---|---|
   | Nom du robot | Début de l’adresse IP | Fin IP | Règle<br>(contient ou commence par)</br> | User Agent Include | Exclure l&#39;agent utilisateur <br> (limite de 255 caractères)</br> |

   Vous pouvez définir trois types de règles de robots :

   * L’agent utilisateur contient ou commence par
   * Correspondance d’une seule adresse IP ou d’un seul caractère générique
   * Correspondance d’une plage d’adresses IP

   Chaque ligne du fichier d’importation ne peut contenir que l’une des définitions de robot suivantes :

   >[!NOTE]
   >
   >   Pour établir une correspondance avec un robot à l’aide d’une combinaison de règles associées par un opérateur « OU » (par exemple, agent utilisateur OU adresse IP), indiquez un nom identique pour toutes les règles à combiner dans le champ du nom de robot. Les correspondances « AND » ne sont pas prises en charge.


   * **L’agent utilisateur contient ou commence par** : indiquez une seule chaîne d’agent utilisateur avec laquelle établir une correspondance dans la colonne Agent - Inclure. Indiquez le type de correspondance à effectuer en indiquant *contient* ou *commence par* dans le champ Règle de correspondance de l’agent. Vous pouvez inclure une valeur facultative dans la colonne Agent - Exclure pour définir une ou plusieurs chaînes délimitées par une barre verticale (`|`) que l’agent ne contient pas. Les correspondances de chaînes ne sont pas sensibles à la casse. Les colonnes Début IP et Fin IP doivent toutes deux être vides.

   * **Correspondance d’une seule adresse IP ou d’un seul caractère générique** : pour établir une correspondance avec une seule adresse IP (`10.10.10.1`) ou une adresse IP avec un caractère générique (`10.10.*.*`), indiquez la même valeur dans les colonnes Début IP et Fin IP. Règle de correspondance de l’agent, Agent - Inclure et Agent - Exclure doivent être vides.

   * **Correspondance de plage IP** : définissez une plage d’adresses IP à l’aide des colonnes Début IP et Fin IP. Vous pouvez utiliser des caractères génériques pour faire correspondre des plages d’adresses IP ; par exemple `10.10.10.*` avec `10.10.20.*`. Règle de correspondance de l’agent, Agent - Inclure et Agent - Exclure doivent être vides.

1. Sur la page Règles de robots du Gestionnaire de suites de rapports, en regard de la zone [!UICONTROL **Fichier de robot CSV Select à importer**], sélectionnez [!UICONTROL **Choisir un fichier**], puis sélectionnez le fichier CSV qui définit les règles de robots à importer.

1. (Facultatif) Select la case **[!UICONTROL Remplacer les règles existantes]** pour supprimer toutes les règles existantes et les remplacer par les règles définies dans le fichier de chargement.

1. Select [!UICONTROL **Importer Un Fichier**].

1. Dans la zone [!UICONTROL **Ensembles de règles**], passez en revue les règles importées.

1. Sélectionnez [!UICONTROL **Enregistrer**].

## Exporter les règles de robots

Pour exporter toutes les règles définies dans l’interface utilisateur au format CSV :

1. Accédez à **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Suites de rapports]**.

1. Select la suite de rapports contenant les règles de robots à exporter, puis sélectionnez **[!UICONTROL Modifier les paramètres]** > **[!UICONTROL Général]** > **[!UICONTROL Règles de robots]**.

1. Select **[!UICONTROL Exportez les règles de robots]**, puis enregistrez le fichier CSV dans votre système de fichiers.

## Incidence des règles de robots sur la collecte de données {#section_F01A3130E7A04A9993371CF26F6586F2}

Les règles relatives aux robots s’appliquent à toutes les données analytics. Les données supprimées par les règles de robots ne sont visibles que dans les rapports Robots et Pages de robots.

Les règles VISTA sont appliquées après les règles de robots. Consultez [Ordre de traitement](/help/technotes/processing-order.md) dans le guide d’utilisation des notes techniques.

**Traitement de visites enregistrant de nombreux hits** : si plus de 100 hits se produisent au cours d’une visite, la fonction de création de rapports détermine si la durée de la visite (en secondes) est inférieure ou égale au nombre de hits. Dans ce cas, en raison du coût de traitement des visites longues et intensives, le reporting recommence avec une nouvelle visite. Les visites qui enregistrent de nombreux hits sont généralement causées par des attaques de robots et ne sont pas considérées comme ses sessions de navigation normales effectuées par des visiteurs.

>[!NOTE]
>
>Les hits marqués comme *`bots`* sont facturés comme des [appels au serveur.](/help/admin/tools/server-call-usage/overage-overview.md)

## Impact de l’obscurcissement des adresses IP sur le filtrage des robots {#section_92E60B95BE8940D983F28C79E0CD6B12}

La liste des robots de l’IAB est basée uniquement sur l’agent utilisateur. De ce fait, le filtrage basé sur cette liste n’est pas affecté par les paramètres d’obfuscation des adresses IP. Pour le filtrage des robots non IAB (règles personnalisées), l’IP peut faire partie des critères de filtrage. Si vous filtrez des robots à l’aide de l’IP, le filtrage se produit une fois que le dernier octet a été supprimé, si ce paramètre est activé, mais avant les autres options d’obscurcissement d’IP, par exemple la suppression de l’ensemble de l’IP ou son remplacement par un ID unique.

Si l’obfuscation des adresses IP est activée, l’exclusion de l’adresse IP survient avant l’obfuscation ; ainsi, les clients n’ont rien à modifier lorsqu’ils activent cette option.

Si le dernier octet est supprimé, ceci a lieu avant le filtrage IP. Par conséquent, le dernier octet est remplacé par un 0 et les règles d’exclusion IP doivent être mises à jour afin de correspondre aux adresses IP avec un zéro à la fin. Le &#42; correspondant doit correspondre à 0.
