---
description: Découvrez comment utiliser les opérateurs du créateur de segments pour comparer et contraindre des valeurs.
title: Opérateurs
feature: Segmentation
exl-id: 1ec1ff05-03a9-4151-8fcb-a72ebbce87dd
TQID: 'https://experienceleague.adobe.com/5FYLEO96F94w5Zbu8fVvqQ3qPpsJpES-EFdDShY0jMY'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: f836f655-eebe-4b76-82bc-697955ec1ce3
    internal-label: Calculated Metrics
  - id: c47a19a5-f47b-4e53-afe0-e230da195ebe
    internal-label: Segmentation
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 9a50beeb0aa51cf9f4baf212566947c14029ce8e
workflow-type: tm+mt
source-wordcount: '1213'
ht-degree: 38%
---
# Opérateurs de comparaison pour les segments

Le créateur de segments vous permet de comparer et de contraindre des valeurs à l’aide d’opérateurs sélectionnés. Il existe trois catégories d&#39;opérateurs : [Standard](#standard-operators), [Data Warehouse](#data-warehouse-operators) et [Comptage distinct](#distinct-count-operators).

Selon l’opérateur sélectionné :

* Vous pouvez saisir une valeur.
* Vous pouvez saisir une partie d’une valeur et sélectionner dans un menu déroulant (le cas échéant).
* Sélectionnez immédiatement une valeur dans le menu déroulant (le cas échéant).

Lorsque vous saisissez une valeur pour un opérateur qui valide les valeurs disponibles, telles que **[!UICONTROL égal à]**, et que la valeur ne correspond pas aux valeurs disponibles pour le composant, une icône ![AlertRed](/help/assets/icons/AlertRed.svg) s’affiche. Vous pouvez sélectionner une valeur dans le menu déroulant ou appuyer sur **[!UICONTROL _Entrée_]** pour la saisir.

![Segment égal à](assets/segment-operator-equals.png)

## Caractères génériques

Le seul caractère générique pris en charge pour les opérateurs qui prennent en charge les caractères génériques est l’astérisque : `*`. Si vous devez rechercher le caractère &#42; spécifique, vous pouvez l’échapper avec une barre oblique inverse, comme `\*`.

Par exemple, vous avez un nom de page appelé *Mon produit cool*.

* Le nom de la page **[!UICONTROL Nom de la page]** **[!UICONTROL correspond]** `* product` au nom de la page ci-dessus.
* Cependant, la règle **[!UICONTROL Nom de page]** **[!UICONTROL correspond]** `My \* product` uniquement au nom de page *Mon* Produit*.

## Opérateurs standard

| Opérateur | La dimension, le segment ou l’événement de mesure sélectionné... |
|--- |--- |
| **[!UICONTROL est égal à]** | Renvoie des éléments qui correspondent exactement à une valeur numérique ou de chaîne. Remarque : si vous utilisez des caractères génériques, utilisez l’opérateur **[!UICONTROL correspondances]**. |
| **[!UICONTROL n&#39;est pas égal à]** | Renvoie les éléments qui ne comportent pas une correspondance exacte avec la valeur saisie.  Remarque : si vous utilisez des caractères génériques, utilisez l&#39;opérateur **[!UICONTROL ne correspond pas à]**. |
| **[!UICONTROL est égal à l’un des]** | Renvoie les éléments qui correspondent exactement à n’importe quelle valeur du champ de saisie (jusqu’à 500 éléments). Par exemple, la saisie de `Search Results, Homepage` pour la dimension **[!UICONTROL Nom de page]** avec cet opérateur correspondrait à *Résultats de recherche* et *Page d’accueil*, et compterait comme 2 éléments. Le champ de saisie de cet opérateur est délimité par des virgules. |
| **[!UICONTROL n&#39;est égal à aucun(e)]** | Identifie les éléments qui correspondent exactement à n’importe quelle valeur du champ de saisie (jusqu’à 500 éléments), puis renvoie uniquement les éléments sans ces valeurs. Par exemple, la saisie de `Search Results, Homepage` avec cet opérateur pour la dimension **[!UICONTROL Nom de page]** identifierait *Résultats de recherche* et *Page d’accueil*, puis **les exclurait** des éléments renvoyés. Cet exemple serait considéré comme deux éléments. Le champ de saisie de cet opérateur est délimité par des virgules. |
| **[!UICONTROL contient]** | Renvoie les éléments qui sont comparés aux sous-chaînes des valeurs saisies. Par exemple, si la règle est **[!UICONTROL Nom de page]** **[!UICONTROL contient]** `Search`, cette règle correspond à toute page qui contient la sous-chaîne `Search`, y compris *Résultats de la recherche*, *Recherche* et *Recherche*. La condition « contient » ne respecte pas la casse dans Adobe Analytics, mais elle la respecte dans Customer Journey Analytics. |
| **[!UICONTROL ne contient pas]** | Renvoie l’inverse de la règle **[!UICONTROL contains]**. Plus précisément, tous les éléments qui correspondent à la valeur entrée seront exclus des valeurs entrées. Par exemple, si la règle est **[!UICONTROL Nom de page]** **[!UICONTROL ne contient pas]** `Search`, elle ne correspond à aucune page qui contient la sous-chaîne `Search`, y compris *Résultats de la recherche*, *Rechercher* et *Recherche*. Ces valeurs seront exclues des résultats. |
| **[!UICONTROL contient tous les]** | Renvoie les éléments qui contiennent les sous-chaînes indiquées, y compris lorsque plusieurs valeurs sont associées. Par exemple, la saisie de `Search Results` avec cet opérateur pour la dimension **[!UICONTROL Nom de page]** correspondrait à *Résultats de recherche* et *Résultats de recherche*, mais pas à *Résultats de recherche* ou *Résultats* individuellement. La règle correspondrait à *Recherche* ET *Résultats* trouvés ensemble. Le champ de saisie de cet opérateur est délimité par des espaces (100 mots). |
| **[!UICONTROL ne contient pas tous les]** | Identifie les éléments comparés à des sous-chaînes, y compris plusieurs valeurs jointes, puis renvoie uniquement les éléments sans ces valeurs. Par exemple, la saisie de `Search Results` avec cet opérateur pour la dimension **[!UICONTROL Nom de page]** identifierait *Résultats de recherche* et *Résultats de la recherche* (mais pas *Recherche* ou *Résultats* individuellement), puis exclurait ces éléments. Le champ de saisie de cet opérateur est délimité par des espaces (100 mots). |
| **[!UICONTROL contient n&#39;importe lequel]** | Renvoie les éléments comparés aux sous-chaînes, notamment plusieurs valeurs associées ou identifiées indépendamment. Par exemple, la saisie de `Search Results` avec cet opérateur doit correspondre à *Résultats de la recherche*, *Résultats de la recherche*, *Recherche* et *Résultats*. Il correspondrait à *Recherche* OU *Résultats* trouvés ensemble ou indépendamment. Le champ de saisie de cet opérateur est délimité par des espaces (100 mots). |
| **[!UICONTROL ne contient aucun]** | Identifie les éléments d’après les sous-chaînes, puis renvoie les valeurs qui ne contiennent pas ces sous-chaînes. Il peut y avoir plusieurs valeurs jointes ou des valeurs identifiées individuellement. Par exemple, la saisie de `Search Results` pour la dimension **[!UICONTROL Nom de page]** correspondrait à *Résultat de recherche*, *Résultats de recherche*, *Recherche* et *Résultats* où *Recherche* ou *Résultat* sont trouvés ensemble ou indépendamment. Les éléments qui contiennent ces sous-chaînes seraient ensuite exclus. Le champ de saisie de cet opérateur est délimité par des espaces (100 mots). |
| **[!UICONTROL commence par]** | Renvoie les éléments qui commencent par la valeur de chaîne saisie. |
| **[!UICONTROL ne commence pas par]** | Renvoie tous les éléments qui ne commencent pas par la valeur de chaîne saisie. Il s&#39;agit de l&#39;inverse de l&#39;opérateur **[!UICONTROL commence par]**. |
| **[!UICONTROL se termine par]** | Renvoie les éléments qui se terminent par une valeur de chaîne saisie. |
| **[!UICONTROL ne se termine pas par]** | Renvoie tous les éléments qui ne se terminent pas par la valeur de chaîne saisie. Il s&#39;agit de l&#39;inverse de l&#39;opérateur **[!UICONTROL se termine par]**. |
| **[!UICONTROL correspondances]** | Renvoie des éléments qui correspondent exactement à une valeur numérique ou de chaîne donnée. La clause **[!UICONTROL matches]** est sensible à la casse dans Adobe Analytics et dans Customer Journey Analytics. **Remarque** : utilisez cet opérateur lors de l’utilisation des fonctionnalités de [caractère générique](#wildcards) (extension métacaractère). Exemples d’« extension métacaractère » :<ul><li>`a*e` correspondrait à `ae`, `abcde`, `adobe` et `a whole sentence`.</li><li>`adob*` correspondrait à `adobe`, `adobe analytics` et `adobo recipe`.</li><li>`*dobe` correspondrait à `dobe`, `adobe` et `cute little dobe`.</li></ul> |
| **[!UICONTROL ne correspond pas à]** | Renvoie les éléments qui ne comportent pas une correspondance exacte avec la valeur saisie. Remarque : utilisez cet opérateur lors de l&#39;utilisation des fonctionnalités [de caractère générique](#wildcards) (extension métacaractère). |
| **[!UICONTROL existe]** | Renvoie le nombre d’éléments existants. Par exemple, si vous évaluez la dimension **[!UICONTROL Pages introuvables]** à l’aide de l’opérateur **[!UICONTROL exists]**, le nombre de pages d’erreur existantes est renvoyé. |
| **[!UICONTROL n&#39;existe pas]** | Renvoie tous les éléments qui n’existent pas. Par exemple, si vous évaluez la dimension **[!UICONTROL Pages introuvables]** à l’aide de l’opérateur **[!UICONTROL n’existe pas]**, le nombre de pages où cette page d’erreur n’existait pas est renvoyé. |

## Opérateurs Data Warehouse

| Opérateur | La dimension, le segment ou l’événement de mesure sélectionné... |
| --- | --- |
| **[!UICONTROL est inférieur à]** | Renvoie les éléments dont le nombre est inférieur à la valeur saisie. |
| **[!UICONTROL est inférieur ou égal à]** | Renvoie les éléments dont le nombre est inférieur ou égal à la valeur saisie. |
| **[!UICONTROL est supérieur à]** | Renvoie les éléments dont le nombre est supérieur à la valeur saisie. |
| **[!UICONTROL est supérieur ou égal à]** | Renvoie les éléments dont le nombre est supérieur ou égal à la valeur saisie. |

## Opérateurs Comptage distincts

Vous pouvez créer un segment basé sur un nombre d’éléments distincts au sein d’une dimension. Exemples : *Visiteurs et visiteuses ayant consulté plus de 5 produits distincts*, ou *Visites ayant affiché plus de 5 pages distinctes*.

| Opérateur | La dimension, le segment ou l’événement de mesure sélectionné... |
| --- | --- |
| **[!UICONTROL est égal à]** | Renvoie les éléments de dimension dont le nombre de valeurs uniques est égal à la valeur saisie. |
| **[!UICONTROL n&#39;est pas égal à]** | Renvoie les éléments de dimension dont le nombre de valeurs uniques n’est pas égal à la valeur saisie. |
| **[!UICONTROL est supérieur à]** | Renvoie les éléments de dimension dont le nombre de valeurs uniques est supérieur à la valeur saisie. |
| **[!UICONTROL est inférieur à]** | Renvoie les éléments de dimension dont le nombre de valeurs uniques est inférieur à la valeur saisie. |
| **[!UICONTROL est supérieur ou égal à]** | Renvoie les éléments de dimension dont le nombre de valeurs uniques est supérieur ou égal à la valeur saisie. |
| **[!UICONTROL est inférieur ou égal à]** | Renvoie les éléments de dimension dont le nombre de valeurs uniques est inférieur ou égal à la valeur saisie. |


>[!BEGINSHADEBOX]

Voir ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Comptages de dimensions distincts](https://experienceleague.adobe.com/fr/docs/analytics-learn/tutorials/components/segmentation/segmentation-on-distinct-dimension-counts){target="_blank"} pour une vidéo de démonstration.

>[!ENDSHADEBOX]
