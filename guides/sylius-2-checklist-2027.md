<!-- Version texte du diaporama « Sylius 1.14 vers Sylius 2 : la checklist 2027 ». Diaporama : ../decks/sylius-2-checklist-2027.html · PDF : ../pdf/sylius-2-checklist-2027.pdf -->

**Migration Sylius · 2027**

# Sylius 1.14 vers Sylius 2 : la checklist 2027

Ce qui change au 1er janvier 2027, quelle version viser, et les étapes pour migrer sans interrompre les ventes.

*Pierre-Arthur Demengel, développeur Symfony et Sylius, auteur de Sylius Upgrade Analyzer (open source).*

---

**L'échéance**

## 31 décembre 2026 : fin des correctifs de sécurité de Sylius 1.14

- La maintenance de la 1.14, dernière version 1.x, s'est arrêtée le 31 décembre 2025.
- Le 1er janvier 2027, la boutique continue de vendre : rien ne casse le jour J.
- Mais une faille découverte ensuite n'aura plus de correctif officiel.
- PHP, Symfony et les plugins vieillissent sans mise à jour possible.

---

**L'écosystème au 14 novembre 2026**

## Vos plugins sont-ils prêts ?

**59,4 %**

des 404 plugins publics actifs ont une version stable compatible Sylius 2

**83 %**

des téléchargements mensuels vont à des plugins prêts : 17 % restent sur des plugins qui ne le sont pas sous leur nom actuel

**65**

plugins ont publié leur première version compatible entre le 1er octobre et le 14 novembre 2026

*Source : étude de 802 plugins Packagist, données et scripts ouverts, https://doi.org/10.5281/zenodo.24224419*

---

**Plugins**

## Trois situations à repérer

| Situation | Exemples | Conséquence |
|---|---|---|
| Repris sous un autre nom | CMS et wishlist de BitBag (désormais `sylius/cms-plugin`, `sylius/wishlist-plugin`), Stripe Payum, Mollie | Changer de paquet, pas seulement de version |
| Déprécié sans successeur | `sylius/admin-order-creation-plugin` | Remplacer ou réécrire la fonction |
| Pas encore prêt | Mondial Relay (branche de travail), Alma (branche de développement), Google Tag Manager (préversion) | Attendre, contribuer ou contourner |

---

**Version cible**

## Viser Sylius 2.2 LTS, ou 2.3 pour les dernières fonctions

| Version | Sécurité | Conseil |
|---|---|---|
| 2.0 | Terminée le 28 février 2026 | À ne pas viser |
| 2.1 | Terminée le 30 septembre 2026 | À ne pas viser |
| 2.2 LTS | Jusqu'en décembre 2028 | Cible stable conseillée, PHP 8.2 ou plus |
| 2.3 | Jusqu'en décembre 2027 | Pour les dernières fonctions : PHP 8.3, Symfony 6.4, 7.4 ou 8 |

*Source : docs.sylius.com, release cycle (consulté le 29/12/2026).*

---

**Ce qui change dans le code**

## Les postes de travail

| Domaine | Sylius 1.x | Sylius 2 |
|---|---|---|
| Interface | Semantic UI et jQuery | Bootstrap 5, Symfony UX et Stimulus |
| Gabarits | Surcharge de fichiers Twig | Twig Hooks (souvent le poste le plus lourd) |
| Commandes | winzou/state-machine | Symfony Workflow |
| Paiement | Payum | Payment Requests (Payum reste possible) |
| API | API Platform 2.7 | API Platform 4 |
| Socle | PHP 8.1, Symfony 5.4 ou 6.4 | PHP 8.2 ou plus, Symfony 6.4, 7.4 ou 8 |

---

**Étape 1**

## Faire l'inventaire avant de décider

1. Liste des plugins et de leur statut pour la version visée.
2. Gabarits Twig surchargés et événements de gabarit.
3. Code branché sur les états de commande, de paiement et d'expédition.
4. Passerelles de paiement, API, e-mails personnalisés.
5. Estimation en jours, poste par poste, avant tout engagement.

---

**Étapes 2 et 3**

## Préparer sur la 1.14, migrer sur une branche

- Dernier correctif 1.14, montée de PHP, traitement des dépréciations : une grande partie du travail se fait sans toucher à la boutique en ligne.
- Corrections automatiques appliquées par l'outil, puis relues.
- Migration sur une branche dédiée : Twig Hooks, thème, transitions de commande, paiements.
- Les parcours qui rapportent sont testés à chaque étape : recherche, panier, paiement, e-mails, factures.

---

**Étape 4**

## Basculer sans interrompre les ventes

- Recette sur une copie de la production, avec les vraies données.
- Bascule à l'heure la plus calme, retour arrière prêt.
- Surveillance des commandes et des erreurs après la mise en ligne.
- Mises à jour régulières sur les versions 2.x suivantes.

---

**Si la migration attend**

## Rester un temps sur 1.14, sous surveillance

- Seulement si la migration est décidée et datée.
- Dernier correctif 1.14 et PHP à jour.
- Accès à l'administration restreint.
- Sauvegardes testées et veille sur les failles annoncées.

Ces mesures réduisent le risque, elles ne le suppriment pas.

---

**Pour aller plus loin**

## Mesurer votre propre chantier

Sylius Upgrade Analyzer (licence MIT) détecte les changements bloquants et vérifie chaque plugin, quelle que soit la version de PHP du projet :

`docker run --rm -v "$PWD:/project" ghcr.io/pierrearthurdemengel/sylius-upgrade-analyzer`

Diagnostic de migration offert, estimation en jours poste par poste : [creation-site-pro.fr/migration-sylius-2](https://creation-site-pro.fr/migration-sylius-2?utm_source=github&utm_campaign=checklist-2027)

*Étude des plugins : https://doi.org/10.5281/zenodo.24224419*

---

Diaporama : [decks/sylius-2-checklist-2027.html](https://pierrearthurdemengel.github.io/sylius-ecommerce-guides/decks/sylius-2-checklist-2027.html) · PDF : [pdf/sylius-2-checklist-2027.pdf](../pdf/sylius-2-checklist-2027.pdf)

Auteur : Pierre-Arthur Demengel, développeur Symfony et Sylius indépendant, Strasbourg. Licence du texte : CC BY 4.0.
