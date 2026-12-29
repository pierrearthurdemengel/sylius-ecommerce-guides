<!-- Version texte du diaporama « Quitter Magento 2 en 2027 : le guide du dirigeant ». Diaporama : ../decks/quitter-magento-2-en-2027.html · PDF : ../pdf/quitter-magento-2-en-2027.pdf -->

**Magento 2 · Adobe Commerce · 2027**

# Quitter Magento 2 en 2027 : le guide du dirigeant

Les dates d'Adobe, ce qu'elles imposent à votre socle, les options possibles, et comment migrer vers Sylius sans que vos clients ni Google s'en aperçoivent.

*Pierre-Arthur Demengel, développeur Symfony et Sylius, Strasbourg. Faits vérifiés le 29 décembre 2026.*

---

**Le calendrier d'Adobe**

## Version par version

| Version | Support standard | Ensuite |
|---|---|---|
| 2.4.4 | Terminé le 12/04/2025 | Étendu terminé le 14/04/2026, sécurité seule jusqu'au 31/05/2027 |
| 2.4.5 | Terminé le 12/08/2025 | Étendu terminé le 11/08/2026, sécurité seule jusqu'au 31/05/2027 |
| 2.4.6 | Terminé le 11/08/2026 | Étendu jusqu'au 31/08/2027, puis sécurité seule jusqu'au 31/05/2028 |
| 2.4.7 | Jusqu'au 31/05/2027 | Étendu jusqu'au 31/05/2028 |
| 2.4.8 | Jusqu'au 31/05/2028 | Non annoncé |
| 2.4.9 | Jusqu'au 31/05/2029 | Non annoncé |

*Source : experienceleague.adobe.com, Lifecycle policy (consulté le 29/12/2026).*

---

**Open Source ou Adobe Commerce**

## Les mêmes versions, pas les mêmes droits

- Le support étendu et la période « sécurité seule » sont réservés aux clients Adobe Commerce.
- Magento Open Source n'y a pas droit, et Adobe ne publie pas de dates propres à Open Source sur sa page de cycle de vie.
- Adobe Commerce sur le cloud d'Adobe : versions minimales imposées sous peine de suspension de l'administration, puis du trafic. Échéance au 1er juin 2027 pour 2.4.4 et 2.4.5, au 1er juin 2028 pour 2.4.6 et 2.4.7.

*Sources : Lifecycle policy et Security enforcement policy, experienceleague.adobe.com (consultés le 29/12/2026).*

---

**Le socle**

## PHP, base de données, recherche : chacun a sa date

| Composant | Fait |
|---|---|
| PHP 8.1 | Seul PHP de 2.4.4 et 2.4.5. Sans correctifs de sécurité depuis le 31/12/2025 |
| PHP 8.2 | Fin de la sécurité le 31/12/2026 |
| MySQL 8.0 | Fin de support le 30/04/2026 ; MySQL plus récent non supporté par Adobe de 2.4.4 à 2.4.7 |
| 2.4.9 | Exige PHP 8.5 et OpenSearch 3 |

Monter de version, c'est souvent changer aussi de PHP, de base de données et de moteur de recherche.

*Sources : php.net ; experienceleague.adobe.com, System requirements.*

---

**Le marché**

## Les boutiques Magento actives

**97 257**

dans le monde au T4 2026, contre un pic de 163 714 au T4 2022

**2 548**

en France, 7e pays mondial

**1 128**

en Belgique, contre 1 548 au T1 2026

*Source : Store Leads, rapports Magento mis à jour le 25/12/2026.*

---

**Les options**

## Trois chemins, sans parti pris

**Monter de version**

En 2.4.8 ou 2.4.9, si la boutique est saine, les extensions compatibles et l'équipe à l'aise. Magento reste solide pour les gros catalogues.

**Migrer vers Sylius**

Open source (MIT), sur Symfony, sans licence liée au volume d'affaires. Si chaque montée de version devient un projet.

**Tenir un temps**

Seulement si la décision est datée, et en sachant que la période « sécurité seule » ne concerne pas Open Source.

---

**Dans Sylius**

## Ce que devient votre Magento

| Magento 2 | Sylius 2 |
|---|---|
| Websites, stores, store views | Canaux, langues, devises |
| Produits configurables | Produits, options et variantes |
| Produits bundle | Plugin officiel `sylius/product-bundle-plugin` |
| Attributs EAV | Attributs, options ou champs sur mesure, selon l'usage |
| Règles de prix catalogue et panier | Promotions catalogue et panier, coupons |
| Réécritures d'URL | Redirections 301 |
| Extensions | Cœur Sylius, plugin, sur mesure ou abandon |

*Correspondance établie sur la documentation Adobe et le code de Sylius 2.3 : Sylius n'en publie pas d'officielle.*

---

**Ce qui ne doit pas se voir**

## Mots de passe, URL, historique

- **Mots de passe** : Magento stocke « hash:sel:version » (SHA256 salé ou Argon2id). Un module de vérification dédié, déclaré dans `migrate_from` de Symfony, les reconnaît puis les re-hache à la première connexion. Une approche que je valide sur une copie de votre base avant toute bascule.
- **URL** : la table de réécritures (produits, catégories, pages CMS) devient le plan de redirections 301.
- **Historique** : commandes complètes ou archive consultable dans l'espace client, selon l'usage.

---

**Ma méthode**

## Ce que je vérifie avant de m'engager

1. Édition, version, PHP, base de données, OpenSearch.
2. Types de produits et attributs réellement utilisés, store views, règles de prix.
3. Extensions, une par une : couverte, plugin, sur mesure, abandon.
4. Liaisons avec l'ERP, le PIM, les transporteurs.
5. Imports rejouables depuis une copie de la base : aucun outil public de migration Magento vers Sylius n'existe au 29/12/2026.

---

**Honnêtement**

## Quand je vous déconseille de quitter Magento

- La boutique est à jour, votre équipe la maîtrise et le coût de maintenance vous convient.
- Vous utilisez à fond des fonctions propres à Adobe Commerce (staging de contenus, cartes cadeaux, outils B2B avancés) sans budget pour les reconstruire.
- Un autre grand chantier est en cours : mieux vaut les séquencer.

---

**Pour aller plus loin**

## Un diagnostic sur votre boutique

Votre version et sa date de fin de support, l'inventaire de ce qui est à reprendre, vos extensions et leur équivalent dans Sylius, le plan de redirections et un planning qui part de votre budget.

Diagnostic offert, réponse sous 24 heures ouvrées : [creation-site-pro.fr/migration-magento-sylius](https://creation-site-pro.fr/migration-magento-sylius?utm_source=github&utm_campaign=magento-2027)

*Je ne revendique aucune migration Magento que je n'ai pas faite : la méthode est décrite, les faits sont sourcés.*

---

Diaporama : [decks/quitter-magento-2-en-2027.html](https://pierrearthurdemengel.github.io/sylius-ecommerce-guides/decks/quitter-magento-2-en-2027.html) · PDF : [pdf/quitter-magento-2-en-2027.pdf](../pdf/quitter-magento-2-en-2027.pdf)

Auteur : Pierre-Arthur Demengel, développeur Symfony et Sylius indépendant, Strasbourg. Licence du texte : CC BY 4.0.
