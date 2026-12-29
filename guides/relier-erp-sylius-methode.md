<!-- Version texte du diaporama « Relier son ERP à Sylius : la méthode ». Diaporama : ../decks/relier-erp-sylius-methode.html · PDF : ../pdf/relier-erp-sylius-methode.pdf -->

**ERP · Sylius 2 · 2027**

# Relier son ERP à Sylius : la méthode

Ce qui existe, ce qu'il faut construire, et les règles qui évitent les commandes perdues ou créées deux fois.

*Pierre-Arthur Demengel, développeur Symfony et Sylius, Strasbourg. Faits vérifiés le 29 décembre 2026.*

---

**Le constat**

## Pas de connecteur Sylius 2 sur étagère

- Odoo : deux plugins publics, en version 1.0.0 d'avril 2023, qui exigent Sylius 1.10. Incompatibles avec Sylius 2.
- Sage, Business Central, SAP, Exact, Cegid : aucun connecteur sur Packagist.
- Un plugin générique d'échange de fichiers CSV, récent, d'un seul mainteneur.
- Côté PIM, des connecteurs Akeneo compatibles Sylius 2 sont maintenus.

*Source : packagist.org, recherches « sylius » + nom de l'ERP (29/12/2026).*

---

**Les flux**

## Ce qui circule, et dans quel sens

| Donnée | Sens habituel |
|---|---|
| Produits, variantes, références | ERP vers Sylius |
| Stocks par entrepôt | ERP vers Sylius |
| Prix, tarifs par client | ERP vers Sylius |
| Clients et comptes société | Dans les deux sens, avec une règle de priorité écrite |
| Commandes | Sylius vers ERP, une seule fois |
| Expéditions et suivis | ERP vers Sylius |
| Factures et avoirs | ERP vers Sylius |

---

**Règle 1**

## Chaque donnée a un maître, écrit noir sur blanc

- L'ERP pour les articles, les stocks, les prix et les factures.
- La boutique pour les commandes en ligne et les comptes clients web.
- Une règle claire quand les deux côtés modifient la même fiche.
- Validée par vous et, si vous en avez un, par votre intégrateur ERP.

---

**Dans Sylius 2**

## Les points d'accroche existent déjà

- **Symfony Messenger** et son transport Doctrine sont inclus : si l'ERP ne répond pas, le message attend et repart.
- **Symfony Workflow** gère les états de commande : la commande part vers l'ERP quand elle est payée ou validée.
- **API Platform** sous `/api/v2`, authentification JWT, pour les échanges entrants.

*Sources : composer.json de Sylius 2.3 ; UPGRADE-2.0.md (github.com/Sylius/Sylius).*

---

**Règle 2**

## Une commande envoyée deux fois n'est créée qu'une fois

- Symfony : « A message can be delivered more than once under normal operating conditions. »
- Chaque message porte une clé stable tirée de l'événement métier, par exemple « commande 123 payée ».
- « A UUID generated at dispatch time is not suitable as an idempotency key. »
- Avant de créer, la liaison demande à l'ERP si la commande existe déjà.

*Source : symfony.com/doc/current/messenger.html.*

---

**Règle 3**

## Respecter les contraintes de chaque ERP

| ERP | Ce qu'il faut gérer |
|---|---|
| Odoo 19 | API JSON-2, un appel égale une transaction. XML-RPC et JSON-RPC supprimés en Online 21.1 (hiver 2027) et Odoo 22 (automne 2028) |
| Business Central | Webhooks à renouveler sous 3 jours, groupés au-delà de 1 000 changements, réessayés 36 h ; champs propres via une API en AL |
| SAP Business One | Service Layer en OData v4 |
| Exact Online | API REST par division |
| Sage 100, Cegid | Voie d'intégration à vérifier avec votre revendeur ou intégrateur |

*Sources : documentations Odoo, Microsoft Learn, SAP Help, Exact Online.*

---

**Règle 4**

## Mettre en service flux par flux, et contrôler

1. Tests à blanc sur un environnement de test de l'ERP : on voit ce qui serait envoyé, sans rien écrire.
2. D'abord la lecture : articles, stocks.
3. Puis les commandes, puis les expéditions et les factures.
4. Une commande de contrôle compare stocks et prix des deux côtés.
5. Journal des échanges et alerte en cas d'échec répété.

---

**Facture électronique**

## L'ERP émet, la boutique transmet une commande juste

- France : réception obligatoire pour toutes les entreprises depuis le 1er septembre 2026, émission pour les PME et micro-entreprises au 1er septembre 2027.
- Belgique : factures électroniques structurées entre entreprises depuis le 1er janvier 2026.
- Client, taxes, adresses : une commande juste donne une facture juste du premier coup.

*Sources : entreprendre.service-public.gouv.fr (A18953) ; efacture.belgium.be.*

---

**Honnêtement**

## Quand je vous déconseille une intégration

- Quelques commandes par jour et un seul entrepôt : un export planifié coûte moins cher qu'un connecteur.
- ERP en cours de remplacement : on attend le nouveau, sinon vous payez deux fois.
- Personne pour valider les règles de gestion : aucune synchronisation n'est alors fiable.

---

**Pour aller plus loin**

## Une carte de vos flux

Ce qui est automatique, ce qui est ressaisi, ce que votre ERP permet réellement, qui est maître de quoi, et un plan par étapes qui part de votre budget.

Diagnostic offert, réponse sous 24 heures ouvrées : [creation-site-pro.fr/integration-erp-sylius](https://creation-site-pro.fr/integration-erp-sylius?utm_source=github&utm_campaign=erp-methode)

*Je ne revendique aucune intégration ERP que je n'ai pas faite : la méthode est décrite, les faits sont sourcés.*

---

Diaporama : [decks/relier-erp-sylius-methode.html](https://pierrearthurdemengel.github.io/sylius-ecommerce-guides/decks/relier-erp-sylius-methode.html) · PDF : [pdf/relier-erp-sylius-methode.pdf](../pdf/relier-erp-sylius-methode.pdf)

Auteur : Pierre-Arthur Demengel, développeur Symfony et Sylius indépendant, Strasbourg. Licence du texte : CC BY 4.0.
