<!-- Version texte du diaporama « PrestaShop à bout de souffle : migrer vers Sylius en 2027 ». Diaporama : ../decks/prestashop-migrer-vers-sylius-2027.html · PDF : ../pdf/prestashop-migrer-vers-sylius-2027.pdf -->

**PrestaShop · Sylius · 2027**

# PrestaShop à bout de souffle : migrer vers Sylius en 2027

Où en sont les branches PrestaShop, quand une montée en 9 suffit, et comment reprendre une boutique qui a grandi sur Sylius.

*Pierre-Arthur Demengel, développeur Symfony et Sylius, Strasbourg. Faits vérifiés le 29 décembre 2026.*

---

**Les branches**

## Seule la branche 9 tourne sur un PHP maintenu

| Branche | Statut | PHP maximum |
|---|---|---|
| 1.7 | Plus maintenue depuis le 10/06/2025, dernière version 1.7.8.11 | 7.4, fin de vie le 28/11/2022 |
| 8.2 | Sécurité seule jusqu'à la sortie de PrestaShop 10, dernière version 8.2.9 | 8.1, fin de vie le 31/12/2025 |
| 9.x | Branche active, 9.2.2 publiée le 17/12/2026 | 8.5, sécurité jusqu'au 31/12/2029 |

*Sources : build.prestashop-project.org ; devdocs.prestashop-project.org ; php.net (consultés le 29/12/2026).*

---

**Les signaux**

## Ce que PrestaShop a annoncé

- 5 janvier 2023 : la 1.7.8 passe en support étendu, jusqu'à la sortie de 9.0.0.
- 10 juin 2025 : PrestaShop 9.0.0 sort, la 1.7 n'est plus maintenue.
- 4 juillet 2025 : la 8.2 passe en support étendu, critique et sécurité uniquement.
- 10 février 2026 : suppression des branches 1.7.7.x, 1.7.8.x, 8.0.x et 8.1.x du dépôt.

*Source : build.prestashop-project.org, annonces citées.*

---

**Le marché**

## Les boutiques PrestaShop actives

**135 854**

dans le monde au T4 2026

**21 243**

en France, soit 15,6 % du total

**1 694**

en Belgique

*Source : Store Leads, rapports PrestaShop mis à jour le 25/12/2026.*

---

**Option 1**

## Passer à PrestaShop 9, souvent la suite logique

- 9.0 : Symfony 6.4, PHP 8.1 minimum, Guzzle et SwiftMailer retirés.
- Tous les hooks de l'ancienne page produit sont supprimés : chaque module doit exister en version compatible.
- 9.2 : tunnel de commande sur une page en module natif, champs supplémentaires sur les entités du cœur.
- Le bon choix pour un catalogue simple et des modules bien maintenus.

*Sources : devdocs.prestashop-project.org, 9.0 core updates ; annonce de 9.2.0.*

---

**Option 2**

## Les signes qu'il faut changer d'outil

- Les overrides s'accumulent : selon la documentation officielle, un override est exclusif et un autre module ne peut plus surcharger le même comportement de façon prévisible.
- Les modules s'empilent, et chacun est une surface de risque à mettre à jour.
- Tarifs par client, comptes société, plusieurs boutiques : l'organisation s'adapte à l'outil.
- Les commandes se recopient dans l'ERP.

*Source : devdocs.prestashop-project.org, Overrides.*

---

**Dans Sylius**

## Ce que devient votre PrestaShop

| PrestaShop | Sylius 2 |
|---|---|
| Déclinaisons (`product_attribute`) | Variantes, avec un prix absolu par canal |
| Groupes d'attributs et valeurs | Options et valeurs d'option |
| Caractéristiques | Attributs produit |
| Catégories | Taxons |
| Multiboutique (tables `*_shop`) | Canaux, prix par canal (`ChannelPricing`) |
| Prix spécifiques, groupes | Promotions, plugins de tarifs ou sur mesure |
| Modules et overrides | Cœur Sylius, plugin, sur mesure ou abandon |

---

**Les pièges**

## Prix, mots de passe, sécurité

- **Prix** : PrestaShop stocke un impact de prix par déclinaison ; Sylius un prix par variante et par canal. Chaque prix est recalculé, boutique par boutique.
- **Mots de passe** : bcrypt depuis la 1.7, vérifié tel quel par Symfony. Les anciens MD5 sont reconnus avec la clé de la boutique, puis re-hachés à la connexion.
- **Modules** : CVE-2025-61922, faille critique du module officiel de paiement PrestaShop Checkout, corrigée en 4.4.1 et 5.0.5.

*Sources : schéma db_structure.sql et classe Hashing de PrestaShop ; security.friendsofpresta.org.*

---

**Ma méthode**

## Ce que je vérifie avant de m'engager

1. Volumes, déclinaisons, multiboutique, règles de prix.
2. Modules et overrides, un par un : couvert, plugin, sur mesure, abandon.
3. Ce que les boutiques partagent : clients, commandes, stocks.
4. Plan de redirections 301 et reprise des métadonnées.
5. Imports rejouables : aucun outil public mature ne migre vers Sylius 2 au 29/12/2026.

---

**Honnêtement**

## Quand rester sur PrestaShop

- Catalogue simple, volumes stables : la montée en 9 coûte moins cher qu'un changement de plateforme.
- Quelques modules bien maintenus, sans override, sans règles métier particulières.
- Pas de budget pour une maintenance après la mise en ligne : toute boutique open source en a besoin.

---

**Pour aller plus loin**

## Un diagnostic sur votre boutique

L'inventaire de ce qui est à reprendre, vos modules et leur équivalent dans Sylius, les risques pour le référencement et un planning qui part de votre budget. Et si PrestaShop 9 vous suffit, je vous le dis.

Diagnostic offert, réponse sous 24 heures ouvrées : [creation-site-pro.fr/migration-prestashop-sylius](https://creation-site-pro.fr/migration-prestashop-sylius?utm_source=github&utm_campaign=prestashop-sylius-2027)

*Je ne revendique aucune migration PrestaShop que je n'ai pas faite : la méthode est décrite, les faits sont sourcés.*

---

Diaporama : [decks/prestashop-migrer-vers-sylius-2027.html](https://pierrearthurdemengel.github.io/sylius-ecommerce-guides/decks/prestashop-migrer-vers-sylius-2027.html) · PDF : [pdf/prestashop-migrer-vers-sylius-2027.pdf](../pdf/prestashop-migrer-vers-sylius-2027.pdf)

Auteur : Pierre-Arthur Demengel, développeur Symfony et Sylius indépendant, Strasbourg. Licence du texte : CC BY 4.0.
