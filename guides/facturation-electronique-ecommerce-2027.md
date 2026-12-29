<!-- Version texte du diaporama « Facturation électronique et e-commerce : ce qui change en 2027 ». Diaporama : ../decks/facturation-electronique-ecommerce-2027.html · PDF : ../pdf/facturation-electronique-ecommerce-2027.pdf -->

**Facturation électronique · 2027**

# Facturation électronique et e-commerce : ce qui change en 2027

Le calendrier, les deux flux à distinguer, et ce qu'une boutique en ligne doit préparer.

*Pierre-Arthur Demengel, développeur e-commerce à Strasbourg. J'ai raccordé ma propre facturation à une plateforme agréée.*

---

**Le calendrier**

## Trois dates à retenir

| Date | Qui | Quoi |
|---|---|---|
| 1er septembre 2026 | Toutes les entreprises assujetties à la TVA | Recevoir les factures électroniques |
| 1er septembre 2026 | Grandes entreprises et ETI | Émettre et transmettre l'e-reporting |
| 1er septembre 2027 | PME et micro-entreprises | Émettre et transmettre l'e-reporting |

*Source : impots.gouv.fr, guide pratique et FAQ. Le moratoire PME voté le 3 novembre 2026 est tombé dès le 4 novembre, et la loi de finances pour 2027, adoptée en décembre 2026, ne prévoit pas de report. Un décret peut encore décaler l'échéance, au plus tard au 1er décembre 2027 (point au 29 décembre 2026).*

---

**Le point clé pour l'e-commerce**

## Deux flux, pas un

- **Vente à une entreprise française** : facture électronique, transmise par une plateforme agréée.
- **Vente à un particulier ou à l'étranger** : pas de facture électronique, mais l'e-reporting des données de transaction.
- Une boutique qui vend surtout à des particuliers est donc d'abord concernée par l'e-reporting, en septembre 2027.

---

**Les données**

## Savoir, pour chaque commande, de quel côté elle tombe

- Le client est-il un professionnel ? Avec quel SIREN ?
- Dans quel pays est-il établi ?
- Les montants par taux de TVA sont-ils fiables ?

C'est souvent là que le chantier se joue : une donnée mal tenue aujourd'hui devient une transmission fausse demain.

---

**Les acteurs**

## Passer par une plateforme agréée

- Plus de 150 plateformes figurent sur la liste officielle, mise à jour le 9 novembre 2026.
- Formats de base : Factur-X (un PDF avec les données structurées embarquées), UBL et CII.
- Une facture transmise a des statuts : déposée, reçue, mise à disposition, refusée, encaissée.

*Source : impots.gouv.fr, « Je consulte la liste des plateformes agréées ».*

---

**Les sanctions**

## Ce que coûte le retard

- 50 € par facture non émise sous forme électronique, dans la limite de 15 000 € par an.
- 500 € par transmission d'e-reporting manquante, dans la limite de 15 000 € par an.
- Pas d'amende pour une première infraction réparée dans les 30 jours.

*Sources : articles 1737 et 1788 D du Code général des impôts, Légifrance.*

---

**Selon votre boutique**

## Shopify, PrestaShop, WooCommerce, Sylius

- Les solutions du marché passent par un module ou une application : vérifier ce qu'il couvre vraiment (e-reporting, statuts, réception).
- Une boutique Sylius ou sur mesure se raccorde par l'API d'une plateforme agréée : les données de commande sont à vous.
- Dans tous les cas, le logiciel comptable doit suivre.

---

**Retour d'expérience**

## Ce que j'ai appris en raccordant ma facturation

1. Trier les ventes dès l'émission : facture électronique ou e-reporting.
2. Envoyer un fichier structuré à la plateforme, garder un PDF Factur-X pour le client.
3. Stocker et afficher les statuts : une facture refusée qu'on ne voit pas ne sera pas payée.
4. Prévoir un interrupteur pour tester sans rien transmettre.
5. Commencer par la réception, déjà obligatoire.

---

**Par où commencer**

## Quatre étapes cette semaine

1. Vérifier que vous recevez vos factures fournisseurs par une plateforme agréée.
2. Faire le tri de votre clientèle : particuliers, professionnels français, étrangers.
3. Lister ce que votre plateforme e-commerce sait produire.
4. Garder une marge : septembre 2027 arrive vite quand il faut aussi tester.

---

**Pour aller plus loin**

## Un avis sur votre cas

Je pars de votre budget, tous les accès restent à votre nom, et le premier diagnostic est offert.

Facturation électronique pour boutique en ligne : [creation-site-pro.fr/solutions/integration-facturation-electronique](https://creation-site-pro.fr/solutions/integration-facturation-electronique?utm_source=github&utm_campaign=facturation-2027)

---

Diaporama : [decks/facturation-electronique-ecommerce-2027.html](https://pierrearthurdemengel.github.io/sylius-ecommerce-guides/decks/facturation-electronique-ecommerce-2027.html) · PDF : [pdf/facturation-electronique-ecommerce-2027.pdf](../pdf/facturation-electronique-ecommerce-2027.pdf)

Auteur : Pierre-Arthur Demengel, développeur Symfony et Sylius indépendant, Strasbourg. Licence du texte : CC BY 4.0.
