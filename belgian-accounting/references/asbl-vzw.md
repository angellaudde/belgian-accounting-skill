# ASBL et VZW — Comptabilité des associations sans but lucratif

Le régime comptable des ASBL (Associations sans but lucratif) / VZW (Verenigingen zonder Winstoogmerk) est défini par le CSA livre 9 et l'AR du 29 avril 2019. Différences importantes avec les sociétés commerciales.

## Catégories d'ASBL

L'AR du 29 avril 2019 distingue trois catégories selon la taille :

### Très petite ASBL (microschéma)

Critères (au moins 2 des 3) à dépasser pour sortir de la catégorie :
- Total bilan ≤ 350 000 €
- Recettes annuelles (autres que dons exceptionnels) ≤ 700 000 €
- Salariés ≤ 5 ETP en moyenne annuelle

→ Peut tenir une **comptabilité simplifiée** : livre des recettes et dépenses, livre de patrimoine, livre des droits et engagements. Pas obligation d'établir un bilan complet.

### Petite ASBL (schéma abrégé)

Critères (au moins 2 des 3) :
- Total bilan ≤ 4 500 000 €
- Recettes annuelles ≤ 9 000 000 €
- Salariés ≤ 50 ETP

→ Comptabilité en partie double obligatoire, schéma abrégé pour les comptes annuels.

### Grande ASBL (schéma complet)

Dépasse les seuils ci-dessus → comptabilité complète + schéma complet + dépôt à la BNB + dans certains cas commissaire-réviseur.

## Spécificités comptables

### Apports vs ventes

Les **dons, legs, subsides, cotisations** sont des produits spécifiques à l'ASBL :

| Compte | Libellé |
|--------|---------|
| 73 | Cotisations, dons, legs et subsides |
| 730 | Cotisations des membres |
| 731 | Dons et legs |
| 732 | Subsides d'exploitation |

Pas de classe 70 « chiffre d'affaires » sauf pour la part d'activité économique éventuelle.

### Fonds associatifs

L'équivalent du capital pour une ASBL :

| Compte | Libellé |
|--------|---------|
| 10 | Fonds associatifs |
| 11 | Réserves |
| 13 | Fonds affectés |
| 14 | Résultats reportés |

Les **fonds affectés** (compte 13) correspondent à des montants que l'AG a décidé de réserver à un usage spécifique (projet, fonds de réserve dédié).

### Patrimoine constitué de dons

Les biens reçus en donation ou legs entrent au bilan à leur valeur de marché à la date de réception, en contrepartie d'un compte 731 (dons et legs reçus).

## Activité économique d'une ASBL

Une ASBL peut avoir une **activité économique accessoire** (ventes, services payants) à condition que :
- Elle ne soit pas l'objet principal de l'association
- Le bénéfice ne soit pas distribué aux membres

### Conséquences fiscales

Selon l'ampleur de l'activité économique, l'ASBL est soumise à :

- **Impôt des personnes morales (IPM)** : régime de droit commun pour les ASBL — taxation uniquement sur revenus immobiliers, mobiliers, plus-values exceptionnelles
- **Impôt des sociétés (ISOC)** : si l'activité économique dépasse le caractère accessoire, requalification possible et imposition à 25 % (ou 20 % PME) sur l'ensemble du résultat

Le choix entre IPM et ISOC est un risque fiscal majeur à anticiper. L'administration peut requalifier rétroactivement.

### TVA pour les ASBL

L'ASBL peut être :
- **Non assujettie** (pas d'activité économique)
- **Assujettie exonérée** (activités culturelles, sociales, éducatives — art. 44 CTVA)
- **Assujettie ordinaire** (activité économique soumise à TVA)
- **Assujettie mixte** (combinaison)

Pour une ASBL assujettie exonérée, pas de déclaration TVA et pas de récupération sur les achats — la TVA grevée s'inclut dans le coût (compte 6X) sans passer par 411.

## Comptabilisation type d'une ASBL

### Réception d'une cotisation

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 5500 | Banque | x | |
| date | 730 | Cotisations des membres | | x |

### Don sans contrepartie

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 5500 | Banque | x | |
| date | 731 | Dons et legs | | x |

Si don ≥ 40 € avec demande d'attestation fiscale, l'ASBL doit être agréée par le SPF Finances. Sans agrément, pas de déduction fiscale pour le donateur.

### Subside reçu

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 5500 | Banque | x | |
| date | 732 | Subsides d'exploitation | | x |

Si subside pour acquisition d'immobilisation, comptabiliser en 15 (subsides en capital) et étaler sur la durée d'amortissement.

### Affectation à un fonds

Décision de l'AG de mettre 5 000 € en réserve pour un projet futur :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 14 | Résultats reportés | 5 000,00 | |
| date | 13 | Fonds affectés — projet X | | 5 000,00 |

### Utilisation du fonds affecté l'année suivante

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 13 | Fonds affectés — projet X | 5 000,00 | |
| date | 14 | Résultats reportés | | 5 000,00 |

Puis enregistrer la dépense normalement en charge.

## Schéma adapté pour les comptes annuels d'ASBL

Le schéma comptable des grandes ASBL est dérivé du schéma de société mais avec :

- **Actif** : structure identique
- **Passif** : « Fonds associatifs » (10) à la place du « Capital ». « Fonds affectés » (13) en plus des réserves.
- **Compte de résultats** : classes 73 (revenus spécifiques ASBL) prééminentes vs classe 70

### Dépôt à la BNB

Les **grandes ASBL** doivent déposer leurs comptes à la BNB Centrale des bilans, comme les sociétés.
Les **petites et très petites ASBL** déposent au greffe du tribunal de l'entreprise (avec le numéro BCE).

## Comptabilité simplifiée pour très petite ASBL

Les très petites ASBL peuvent tenir leur comptabilité en **partie simple**, sans grand-livre :

### Livre des recettes et dépenses

Chronologique, par caisse et banque, avec ventilation par catégorie (cotisations, dons, achats, salaires, etc.). Pas de notion de débit/crédit.

### Livre du patrimoine (état au 31/12)

Inventaire des avoirs et dettes : biens immobiliers, mobilier, créances, dettes, comptes financiers. Au moins une fois par an.

### Livre des droits et engagements

Engagements de l'ASBL hors bilan : promesses de dons attendues, conventions, garanties.

## Modèle de comptes annuels simplifié (très petite ASBL)

État des recettes et dépenses + état du patrimoine sur formulaire fourni par la BNB (et déposé au greffe).

## Commissaire-réviseur

Une ASBL est obligée de nommer un commissaire (réviseur d'entreprise IRE) si à la clôture du dernier exercice elle dépasse au moins 2 des 3 critères :
- Total bilan > 4 500 000 €
- Recettes > 9 000 000 €
- Plus de 50 ETP en moyenne

## Bonnes pratiques

- Tenir un fichier des membres avec dates de cotisation
- Conserver les preuves des subsides reçus (conventions)
- Préparer un budget annuel approuvé par l'AG
- Distinguer clairement les fonds affectés des fonds libres
- Pour activité économique : tenir une comptabilité analytique séparée pour démontrer le caractère accessoire en cas de contrôle

## Documentation à conserver

- Statuts publiés au Moniteur belge
- PV d'AG et de CA
- Registre des membres
- Livre comptable (10 ans)
- Pièces justificatives (10 ans depuis loi du 17/3/2019, art. 60 CTVA — délai le plus long prévaut sur les 7 ans CDE)
- Conventions de subsides

## Quand renvoyer vers un professionnel

- Constitution de l'ASBL (passage chez le notaire pour les fondations)
- Doutes sur la qualification ISOC vs IPM
- Activité économique significative
- Agrément fiscal pour attestations fiscales aux donateurs
- Restructurations (fusion, scission, transformation)
