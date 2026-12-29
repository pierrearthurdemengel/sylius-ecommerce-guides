<!-- Version texte du diaporama « Agent IA sur une boutique Sylius : l'état des lieux 2027 ». Diaporama : ../decks/agent-ia-sylius-2027.html · PDF : ../pdf/agent-ia-sylius-2027.pdf -->

**Agents IA · Sylius · 2027**

# Agent IA sur une boutique Sylius : l'état des lieux 2027

Ce que proposent les plugins officiels au 14 novembre 2026, leurs limites, et par où commencer.

*Pierre-Arthur Demengel, développeur Symfony et Sylius.*

---

**Le prérequis**

## Tous les plugins IA officiels exigent Sylius 2.1 ou plus

- `sylius/mcp-server-plugin` et `sylius/admin-mcp-server-plugin` : Sylius 2.1 ou plus.
- `sylius/ask-ai-plugin` : Sylius 2.2 ou plus.
- Une boutique encore en 1.x commence donc par la migration.
- Le support de sécurité de Sylius 1.14 s'arrête le 31 décembre 2026.

---

**Vue d'ensemble**

## Trois plugins officiels, tous en version 0.x

**Boutique · 0.3.1**

Serveur MCP de la boutique : recherche de produits, panier, commande. 15 outils, mode invité uniquement.

**Administration · 0.2.1**

Serveur MCP de l'API d'administration, authentification OAuth 2.0 PKCE, 171 outils en 34 groupes.

**Ask AI · 0.1.0**

Panneau de discussion dans l'administration. Preuve de concept, licence BUSL 1.1.

*Versions relevées sur Packagist le 14 novembre 2026.*

---

**Plugin boutique**

## Un assistant d'achat branché sur le catalogue

- Point d'accès `/mcp/shop`, ou transport stdio.
- Outils : recherche de produits et de variantes, panier, adresse, livraison, paiement, validation de commande.
- Mode invité uniquement : une commande rattachée à un compte client n'est pas accessible.
- Le README ne décrit pas d'authentification : à protéger avant toute ouverture.

---

**Plugin administration**

## Un copilote pour l'équipe, avec des garde-fous

- Seuls les administrateurs avec `ROLE_API_ACCESS` peuvent autoriser l'accès.
- Jeton d'accès d'une heure, jeton de rafraîchissement de 30 jours.
- Chaque groupe d'outils peut être désactivé : n'ouvrir que le nécessaire.
- La télémétrie Sylius est obligatoire avec ce plugin.

---

**Ask AI**

## Une preuve de concept à tester, pas encore à déployer partout

- Agit sur la boutique au moyen des outils du plugin d'administration.
- Exige Sylius 2.2, Symfony 7.4 et un worker Messenger.
- Licence BUSL 1.1 : code consultable, usage en production gratuit tant que la télémétrie reste active.

---

**Méthode**

## Par où commencer

1. Choisir une seule tâche qui coûte du temps chaque semaine : « où est ma commande ? », fiches produit, recherche dans l'administration.
2. Mesurer la situation actuelle : nombre de demandes, temps passé.
3. Garder un humain dans la boucle au début : l'agent propose, quelqu'un valide.
4. Ne donner à l'agent que les droits dont il a besoin.

---

**Garde-fous**

## Ce que je vérifie avant toute mise en service

- Droits minimaux et groupes d'outils désactivés par défaut.
- Journal de chaque action de l'agent.
- Données clients : ce qui sort de la boutique, vers quel fournisseur de modèle.
- Un plan de repli simple si l'agent se trompe.

---

**Pour aller plus loin**

## Un agent utile commence par une boutique à jour

Si votre boutique est en 1.x, la migration vers Sylius 2 est le premier chantier : elle rend ces plugins installables.

Agents IA pour Sylius : [creation-site-pro.fr/agent-ia-sylius](https://creation-site-pro.fr/agent-ia-sylius?utm_source=github&utm_campaign=agent-ia-2027)

Migration Sylius 2, diagnostic offert : [creation-site-pro.fr/migration-sylius-2](https://creation-site-pro.fr/migration-sylius-2?utm_source=github&utm_campaign=agent-ia-2027)

---

Diaporama : [decks/agent-ia-sylius-2027.html](https://pierrearthurdemengel.github.io/sylius-ecommerce-guides/decks/agent-ia-sylius-2027.html) · PDF : [pdf/agent-ia-sylius-2027.pdf](../pdf/agent-ia-sylius-2027.pdf)

Auteur : Pierre-Arthur Demengel, développeur Symfony et Sylius indépendant, Strasbourg. Licence du texte : CC BY 4.0.
