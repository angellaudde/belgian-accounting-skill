# Règles d'évaluation / Waarderingsregels

Les règles d'évaluation sont définies dans le CSA (art. 3:1 et suivants) et l'AR du 29 avril 2019. Chaque société doit publier ses règles d'évaluation dans l'annexe aux comptes annuels (art. 3:14 AR exécution CSA).

## Principes généraux

Quatre principes guident l'évaluation en BE GAAP :

1. **Continuité d'exploitation** (going concern) — sauf décision contraire de l'AG
2. **Permanence des méthodes** — pas de changement arbitraire d'une année à l'autre
3. **Prudence, sincérité et bonne foi** — anticiper les charges et pertes probables, ne pas anticiper les profits
4. **Spécialisation des exercices** — rattacher les charges et produits à l'exercice qui les concerne (cut-off)

Tout changement de méthode doit être justifié dans l'annexe.

## Amortissements / Afschrijvingen

### Méthodes

Deux méthodes principales acceptées en BE GAAP :

- **Linéaire** : même dotation chaque année (valeur d'acquisition / durée d'utilisation)
- **Dégressif** (comptable) : dotation décroissante, plafonnée à 2× la dotation linéaire

> ⚠️ **Dégressif fiscal supprimé depuis 2020.** L'amortissement **dégressif fiscalement accéléré** n'est **plus admis pour les actifs acquis à partir du 1/1/2020** (réforme de l'ISOC, loi du 25/12/2017). Le dégressif reste autorisé **comptablement** en BE GAAP, mais sans avantage fiscal : fiscalement, ces actifs s'amortissent en linéaire. Pour les actifs acquis avant 2020, l'ancien régime dégressif fiscal reste applicable jusqu'à leur fin d'amortissement.

Pour les bâtiments, seul le linéaire s'applique. Pour les sociétés non-PME, la première annuité est un prorata temporis (les PME peuvent prendre l'annuité complète l'année d'acquisition — art. 196 CIR/92).

### Durées d'amortissement fiscales usuelles

| Immobilisation | Durée fiscale usuelle | Taux linéaire |
|----------------|----------------------|---------------|
| Bâtiments commerciaux | 33 ans | 3 % |
| Bâtiments industriels | 20 ans | 5 % |
| Bâtiments d'habitation | 33 ans | 3 % |
| Frais accessoires bâtiment | 5–10 ans | 10–20 % |
| Installations et machines | 10 ans | 10 % |
| Mobilier de bureau | 10 ans | 10 % |
| Matériel roulant (voiture) | 5 ans | 20 % |
| Matériel informatique (hardware) | 3 ans | 33,33 % |
| Software | 3–5 ans | 20–33 % |
| Frais d'établissement | 5 ans max | 20 % min |
| Goodwill | 5–10 ans | 10–20 % |

Les durées doivent refléter la durée probable d'utilisation économique. L'administration accepte des durées plus courtes si justifiées par l'usage réel (ex: smartphones professionnels en 2 ans).

### Écriture type

Dotation annuelle d'amortissement d'un matériel informatique de 1 200 € sur 3 ans :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6302 | Dotation aux amortissements sur immo. corporelles | 400,00 | |
| 31/12 | 2409 | Amortissements actés sur matériel informatique | | 400,00 |

Le compte 2409 (ou 24X9 selon la sous-classe) vient en déduction du 240 au bilan.

### Amortissement accéléré et pro rata temporis

- **Pro rata temporis** : pour les sociétés non-PME, l'amortissement de la première année est calculé au prorata des jours réellement écoulés depuis l'acquisition.
- **PME (art. 1:24 CSA)** : peuvent amortir l'année complète quelle que soit la date d'acquisition dans l'exercice.

## Stocks / Voorraden

### Méthodes de valorisation autorisées

- **Prix d'acquisition individualisé** (specific identification) — uniquement pour articles non substituables
- **FIFO** (First In First Out) — méthode la plus courante
- **Prix moyen pondéré** (PMP / Gewogen gemiddelde) — recalculé à chaque entrée

**LIFO interdit** en BE GAAP depuis l'AR de 2015 (autorisé en certaines circonstances avant cette date, et toujours autorisé en US GAAP).

### Réduction de valeur sur stocks

Si la valeur de marché à la clôture est durablement inférieure au coût d'acquisition, acter une réduction de valeur :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6310 | Réductions de valeur sur stocks | x | |
| 31/12 | 3X9 | Réductions de valeur actées sur stocks | | x |

Si la valeur remonte ultérieurement, reprise par le compte 6311 (charges) en négatif ou directement par un compte 7X.

## Créances commerciales — réductions de valeur

Au 31/12, identifier les créances douteuses (clients en retard de paiement significatif, en procédure, en faillite) et acter une réduction de valeur :

1. **Transfert vers le compte 407** :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 407 | Créances commerciales douteuses | x | |
| 31/12 | 400 | Clients | | x |

2. **Réduction de valeur** :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6340 | Réductions de valeur sur créances commerciales | x | |
| 31/12 | 409 | Réductions de valeur actées sur créances commerciales | | x |

### Déductibilité fiscale

Les réductions de valeur sur créances sont déductibles fiscalement si :
- La créance est individualisée et identifiée
- Le caractère douteux est documenté (rappels, mise en demeure, procédure)
- La perte est probable mais pas encore certaine

En cas de perte définitive (faillite clôturée, abandon de créance documenté), acter une perte définitive en compte 642 ou 670 et solder le compte 407.

## Provisions / Voorzieningen

### Conditions d'enregistrement

Une provision peut être enregistrée si :
- L'événement générateur est antérieur ou concomitant à la date de clôture
- L'obligation est probable (pas seulement possible)
- Le montant peut être estimé de manière fiable

### Catégories principales

- **160 Provisions pour pensions et obligations similaires** — engagements de pension (pension complémentaire, primes de fin de carrière)
- **161 Provisions pour charges fiscales** — risques de redressement, contestations
- **162 Provisions pour grosses réparations et gros entretiens** — réparations cycliques majeures (peinture, toiture)
- **163 Provisions pour risques inhérents à l'exécution de marchés** — garanties, pénalités
- **164 Provisions pour risques de procès** — litiges en cours
- **165 Provisions pour autres risques et charges**

### Écriture type

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6350 | Dotation aux provisions pour pensions | x | |
| 31/12 | 160 | Provisions pour pensions | | x |

### Différence provision vs réduction de valeur

- **Réduction de valeur** : porte sur un actif identifié (créance, stock, immobilisation) dont la valeur est durablement diminuée. Comptes 3X9, 409, 2X9.
- **Provision** : porte sur une obligation future probable, sans actif identifié à diminuer. Compte 16X.

C'est une distinction technique cruciale — la confusion donne lieu à des erreurs courantes.

## Provisions vs dettes certaines

Si l'obligation est **certaine et chiffrée** à la clôture, ce n'est pas une provision mais une **dette** : utiliser un compte de classe 44, 45 ou 48 selon la nature, pas un 16X.

Exemple : facture du comptable pour l'établissement des comptes annuels reçue en mars N+1 mais portant sur N. La dépense est certaine, le montant est connu (cf. devis ou facture). On utilise :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6132 | Honoraires comptables | x | |
| 31/12 | 444 | Factures à recevoir | | x |

Pas une provision 16X. **Règle TVA :** la charge à imputer / facture à recevoir se comptabilise **hors TVA** (montant HT). Le droit à déduction (compte 411) ne naît qu'au moment où l'on **détient la facture conforme** (XML Peppol / EN 16931) : ne jamais porter de 411 sur une facture non encore reçue. C'est la méthode de référence à laquelle renvoie `ecritures-courantes.md` (section 7.3).

## Réévaluations / Herwaarderingen

Pour les immobilisations corporelles et financières dont la valeur a durablement et significativement augmenté au-dessus de leur valeur comptable, le CSA autorise (mais n'oblige pas) une réévaluation.

### Écriture

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 22X/28X | Immobilisation | x | |
| date | 12X | Plus-values de réévaluation | | x |

### Conditions

- Réévaluation à appliquer à tous les éléments de la catégorie
- Mention dans l'annexe avec méthode utilisée
- Si l'immobilisation est amortissable, l'amortissement est recalculé sur la nouvelle base
- La plus-value ne peut être distribuée tant qu'elle n'est pas réalisée (vente) ou incorporée au capital

### Précautions

La réévaluation est rare en pratique car :
- Elle complique le suivi comptable
- Elle augmente la base imposable au moment de la réalisation
- Elle peut être perçue comme un signal négatif (besoin d'embellir le bilan)

À déconseiller sauf cas spécifique (préparation de cession, exigence de covenant bancaire).

## Conversion des opérations en devises

### Opérations courantes

Les achats/ventes en devises sont comptabilisés au cours du jour de la facture (ou au cours douanier pour les imports).

### Évaluation à la clôture

Au 31/12, les créances et dettes en devises sont réévaluées au cours de clôture :
- **Gains de change latents** : non comptabilisés (principe de prudence) sauf compensation avec pertes
- **Pertes de change latentes** : comptabilisées en charges financières

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 654 | Différences de change | x | |
| 31/12 | 400/440 | Clients/Fournisseurs en devises | | x |

### Réalisation effective

Les différences de change réalisées (à l'encaissement / au paiement) passent par 654 (perte) ou 754 (gain).

## Subsides en capital / Kapitaalsubsidies

Subsides reçus pour acquisition d'immobilisations :

1. **À la réception** :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 550 | Banque | x | |
| date | 15 | Subsides en capital | | x |

2. **Étalement** sur la durée d'amortissement de l'immobilisation financée, en compte 753 (produits) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 15 | Subsides en capital | x/N | |
| 31/12 | 753 | Quote-part de subsides en capital portée au résultat | | x/N |

Le subside d'exploitation (lié à des charges courantes) passe directement en 740 sans étalement.

## Goodwill et badwill

### Goodwill / Goodwill

Acquis lors d'un rachat d'entreprise au-delà de la valeur nette comptable des actifs/passifs identifiés.

- Comptabilisé en compte 212 (immobilisations incorporelles)
- Amorti sur sa durée d'utilité estimée, généralement 5 à 10 ans
- En cas de durée > 10 ans, justifier dans l'annexe
- Test de réduction de valeur (impairment) si indices

### Badwill

Acquisition à un prix inférieur à la valeur nette des actifs identifiés. Rare. Comptabilisé en produit selon les règles d'avis CNC.

## Frais d'établissement (compte 20)

Spécificité belge — ces frais peuvent être :

- **Activés en compte 20** et amortis sur 5 ans max (ce qui les fait apparaître au bilan)
- **Pris directement en charge** (compte 6X) — plus prudent

Les sociétés en croissance privilégient l'activation pour ne pas peser sur le résultat des premiers exercices. À mentionner dans les règles d'évaluation publiées en annexe.

Catégories couvertes : frais de constitution, augmentation de capital, frais d'émission d'emprunts, frais de restructuration majeurs.

## Permanence des méthodes — changements

Tout changement de règle d'évaluation doit :
1. Être justifié (changement de norme, meilleure image fidèle)
2. Être mentionné dans l'annexe
3. Avoir son impact chiffré présenté
4. Être appliqué de manière cohérente

Cas typique acceptable : changement de méthode d'amortissement quand la nouvelle reflète mieux l'usure réelle.
Cas problématique : changement sans justification claire, ou répété — l'administration peut requalifier.

## Liens avec le résultat fiscal

Le résultat comptable et le résultat fiscal diffèrent par les **dépenses non admises (DNA)** et autres correctifs :

- **DNA classiques** : amendes, partie non déductible voiture, partie non déductible repas, certaines pertes
- **Réserves immunisées** : permettent de différer l'imposition de plus-values
- **Pertes fiscales reportables** : déduction limitée à 1 M€ + 70 % de la base au-delà
- **Déduction RDT** : 100 % des dividendes reçus de filiales qualifiées

La compta belge produit le résultat « avant DNA », et la déclaration fiscale (ISOC) ajoute les retraitements.
