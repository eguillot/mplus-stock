CAHIER DES CHARGES – Extension navigateur M+ Matériaux

Filtrage des produits selon leur disponibilité dans l'agence de Saillagouse (66)

1. Objectif du projet

Développer une extension de navigateur permettant de filtrer les produits du catalogue en ligne M+ Matériaux selon leur disponibilité réelle dans une agence précise : Saillagouse (66).

Site concerné : https://www.mplus-materiaux.fr/

L'extension doit s'intégrer directement dans les pages de résultats de recherche du catalogue et permettre de distinguer les produits réellement disponibles dans l'agence des produits indisponibles.

L'objectif est de faciliter la recherche de matériaux disponibles localement, sans avoir à ouvrir manuellement chaque fiche produit.

Il ne s'agit pas de modifier le site M+, mais de lui ajouter une fonctionnalité complémentaire côté navigateur.

2. Environnement technique

Développer une extension compatible avec :

Google Chrome.
Microsoft Edge.
Manifest V3.
Technologies privilégiées :

JavaScript.
HTML.
CSS.
L'extension doit :

Réutiliser la session de connexion M+ déjà ouverte dans le navigateur.
Ne jamais demander ni enregistrer les identifiants de connexion.
Respecter les mécanismes de sécurité et les protections du site.
Ne pas modifier le panier, les commandes ou les données du compte utilisateur.
Ne pas nécessiter de serveur externe pour son fonctionnement normal.
3. Périmètre fonctionnel

L'extension doit fonctionner sur :

Les pages de résultats de recherche M+.
Les recherches par mots-clés.
Les recherches filtrées par catégorie.
Les pages suivantes des résultats (pagination).
Les éventuels chargements dynamiques de produits.
Exemple de page de référence :

https://www.mplus-materiaux.fr/catalogsearch/result/?q=panneau%20ctp&categories_without_path=Panneau%20contreplaqué

Agence de référence : M+ Matériaux – Saillagouse (66)

4. Identification de la disponibilité

L'extension doit analyser chaque produit présent dans les résultats de recherche.

Trois cas principaux doivent être gérés.

Cas A : Produit indiqué « En stock »

Lorsque le catalogue indique qu'un produit est en stock, l'extension doit vérifier que cette disponibilité correspond bien à l'agence de Saillagouse.

Attention : un statut général « En stock » ne suffit pas à confirmer la disponibilité dans cette agence.

La disponibilité doit être déterminée à partir des informations de stock propres à l'agence, si elles sont accessibles.

Cas B : Produit indiqué « Stock selon déclinaison »

Certains produits présentent plusieurs déclinaisons :

Dimensions.
Épaisseurs.
Longueurs.
Finitions.
Variantes ou autres caractéristiques.
Dans ce cas, l'extension doit automatiquement analyser la fiche produit correspondante.

Elle doit :

Ouvrir ou consulter la fiche produit sans intervention de l'utilisateur.
Identifier toutes les déclinaisons disponibles.
Vérifier la disponibilité de chaque déclinaison dans l'agence de Saillagouse.
Déterminer si au moins une déclinaison est réellement disponible.
Conserver le produit dans les résultats si au moins une déclinaison est disponible.
Identifier le produit comme indisponible si aucune déclinaison ne possède de stock dans cette agence.
Il ne faut pas considérer qu'un produit est disponible simplement parce qu'une déclinaison existe ou parce que le site indique « Stock selon déclinaison ».

Cas C : Disponibilité impossible à déterminer

Si les informations de stock ne sont pas accessibles, si une erreur survient ou si les données sont ambiguës, le produit doit être marqué :

« Non vérifié »

Il ne doit jamais être automatiquement considéré comme disponible ou indisponible.

5. Règles de classification

Chaque produit doit recevoir un des trois statuts suivants :

DISPONIBLE : au moins une déclinaison est confirmée en stock à Saillagouse, ou le stock de la référence simple est confirmé dans cette agence.
INDISPONIBLE : aucune disponibilité n'est constatée à Saillagouse après vérification complète.
NON VÉRIFIÉ : les données sont insuffisantes ou la vérification a échoué.
Aucune quantité de stock ne doit être affichée.

Seul le statut de disponibilité est nécessaire.

6. Interface utilisateur

Ajouter une interface de filtrage directement dans la page de résultats M+.

L'interface doit comporter :

Agence sélectionnée : Saillagouse (66).

L'agence peut être affichée comme une information fixe dans cette première version.

Deux modes de consultation :

Mode 1 : TOUT AFFICHER

Tous les produits restent visibles.
Les produits disponibles sont identifiés visuellement.
Les produits indisponibles sont identifiés visuellement.
Les produits non vérifiés sont identifiés visuellement.
L'ordre initial du catalogue doit être strictement conservé.
Aucun produit ne doit être déplacé ou supprimé.
Mode 2 : STOCK UNIQUEMENT

Afficher uniquement les produits confirmés disponibles à Saillagouse.
Masquer les produits indisponibles.
Masquer les produits non vérifiés.
Conserver l'ordre relatif initial des produits restants.
Le changement de mode doit être immédiat, sans rechargement complet de la page.

7. Identification visuelle des produits

Afficher un indicateur discret et lisible sur chaque fiche produit dans les résultats de recherche.

Statuts proposés :

Vert : DISPONIBLE À SAILLAGOUSE.
Rouge : INDISPONIBLE À SAILLAGOUSE.
Gris ou orange : NON VÉRIFIÉ.
L'indicateur doit être ajouté sans dégrader la présentation graphique du catalogue.

Il ne doit pas masquer :

Le nom du produit.
La référence.
Le prix.
Les photographies.
Les autres informations commerciales.
8. Analyse automatique

Dès l'ouverture d'une page de résultats, l'extension doit :

Détecter les produits présents.
Récupérer leurs références et leurs liens vers les fiches produits.
Identifier les statuts de disponibilité.
Analyser automatiquement les fiches produits nécessitant une vérification des déclinaisons.
Mettre à jour les indicateurs visuels.
Appliquer le filtre sélectionné.
L'analyse doit fonctionner également lorsque :

L'utilisateur change de page.
L'utilisateur effectue une nouvelle recherche.
Les résultats sont actualisés dynamiquement.
L'utilisateur modifie les filtres du catalogue.
9. Performances et gestion des requêtes

Le catalogue peut contenir de nombreux produits.

Il est donc indispensable de limiter les requêtes vers M+.

Exigences :

Analyse automatique par lots.
Limitation du nombre de consultations simultanées.
Éviter les consultations répétées d'une même fiche produit.
Ne pas surcharger le serveur M+.
Ne pas bloquer l'utilisation normale du catalogue pendant les vérifications.
Les fiches produits doivent être consultées de manière non intrusive, en utilisant les mécanismes autorisés par le site.

10. Cache des disponibilités

Mettre en place un système de mémorisation temporaire des disponibilités.

Durée du cache : 5 minutes.

Fonctionnement :

Une disponibilité vérifiée est conservée pendant 5 minutes.
Si l'utilisateur revient sur une fiche produit ou une recherche déjà analysée, les données en cache sont réutilisées.
Une fois le délai dépassé, les informations peuvent être vérifiées à nouveau.
Un bouton permet de forcer une nouvelle vérification.
Le cache doit distinguer les produits et leurs différentes déclinaisons.

Les erreurs de consultation ne doivent pas être mémorisées comme des indisponibilités.

11. Bouton d'actualisation

Ajouter un bouton :

« Actualiser les stocks »

Ce bouton doit permettre de :

Forcer une nouvelle vérification des disponibilités.
Ignorer les données en cache pour les produits concernés.
Actualiser les indicateurs visuels.
Mettre à jour le filtrage.
Pendant l'opération, afficher un indicateur de progression.

12. Bilan des vérifications

Afficher un petit récapitulatif des résultats de l'analyse.

Exemple :

32 produits analysés.
8 disponibles.
19 indisponibles.
5 non vérifiés.
Les chiffres doivent être calculés à partir des produits réellement analysés sur la page concernée.

Ils ne doivent pas inclure des produits encore en attente de vérification comme s'ils étaient déjà analysés.

13. Robustesse et gestion des erreurs

L'extension doit gérer :

Les erreurs réseau.
Les pages produits indisponibles.
Les changements de structure HTML du catalogue.
Les produits sans référence exploitable.
Les déclinaisons impossibles à identifier.
Les informations de stock absentes.
Les sessions expirées.
Les éventuelles restrictions d'accès du site.
En cas de doute, toujours privilégier le statut NON VÉRIFIÉ.

Ne jamais afficher un produit comme disponible si cette information n'est pas confirmée pour Saillagouse.

14. Ergonomie

L'extension doit être :

Simple à utiliser.
Discrète.
Rapide.
Intégrée visuellement au catalogue.
Utilisable sans connaissances techniques.
L'utilisateur doit pouvoir effectuer une recherche normalement sur M+ et utiliser le filtre sans changer ses habitudes.

15. Cas de test de référence

Utiliser notamment la fiche produit suivante pour les premiers tests :

https://www.mplus-materiaux.fr/m007459-panneau-contreplaque-peuplier-interieur-poply-b-bbx2500x1220mm.html

Référence : M007459.

Ce produit constitue un cas de test pour vérifier la logique de disponibilité et l'analyse des déclinaisons.

Il faudra également tester :

Un produit simple indiqué « En stock ».
Un produit avec plusieurs déclinaisons dont au moins une est disponible.
Un produit avec plusieurs déclinaisons mais aucune disponible.
Un produit dont les informations de stock sont inaccessibles.
Un produit dont la fiche ne répond pas.
Une page de résultats contenant plusieurs dizaines de produits.
Les résultats des tests doivent être comparés aux informations réellement visibles sur le site M+ avec une session connectée.

16. Critères de validation

L'extension sera considérée comme fonctionnelle si :

Elle détecte correctement les produits dans les résultats M+.
Elle identifie correctement la disponibilité propre à Saillagouse.
Elle sait analyser les produits « Stock selon déclinaison ».
Elle conserve les produits possédant au moins une déclinaison disponible.
Elle identifie correctement les produits sans aucune déclinaison disponible.
Elle ne classe jamais une information incertaine comme disponible.
Le mode « Tout afficher » conserve tous les produits dans leur ordre initial.
Le mode « Stock uniquement » ne conserve que les produits confirmés disponibles.
Le cache de 5 minutes fonctionne.
L'actualisation manuelle fonctionne.
Le catalogue reste utilisable pendant les vérifications.
L'extension fonctionne sur Chrome et Edge.
17. Méthodologie de développement demandée

Avant de commencer le développement :

Étape 1 – Audit technique du site M+

Analyser le fonctionnement réel du catalogue avec une session utilisateur connectée.

Identifier précisément :

La structure HTML des résultats.
La structure des fiches produits.
Le mécanisme de sélection des agences.
La source réelle des informations de stock.
La façon dont les déclinaisons sont chargées.
La manière dont la disponibilité par agence est présentée.
Les éventuelles requêtes réseau utilisées par le site.
Ne pas supposer que le statut « En stock » est identique au stock de l'agence.

Étape 2 – Validation de faisabilité

Avant toute programmation, présenter les conclusions de l'audit.

Confirmer que la disponibilité par agence peut être déterminée de manière fiable.

Identifier les éventuelles limites techniques ou fonctionnelles.

Si une information essentielle est inaccessible, le signaler et proposer une solution avant de poursuivre.

Étape 3 – Développement

Développer l'extension uniquement après validation de la méthode de récupération des stocks.

Étape 4 – Tests

Tester les différents cas de disponibilité et les deux modes d'affichage.

Étape 5 – Livraison

Fournir :

Le code source complet.
Une extension installable dans Chrome et Edge.
Une procédure d'installation.
Une procédure de mise à jour.
Une documentation succincte.
Un compte rendu des tests effectués.
18. Consigne générale au développeur

La priorité absolue du projet est la FIABILITÉ DE LA DISPONIBILITÉ PAR AGENCE.

Il vaut mieux afficher un produit comme « Non vérifié » plutôt que de fournir une fausse information de disponibilité.

Ne pas développer un simple filtre basé sur le texte « En stock » présent dans les résultats de recherche.

L'extension doit réellement déterminer si le produit ou au moins une de ses déclinaisons est disponible dans l'agence M+ de Saillagouse (66).

Ne pas commencer par coder une solution supposée fonctionner : auditer d'abord le fonctionnement réel du site, valider la faisabilité, puis développer.

Fin du cahier des charges.
