# Indépendants et professions libérales / Zelfstandigen en vrije beroepen

Régime comptable des personnes physiques exerçant une activité indépendante en Belgique. Diffère sensiblement du régime des sociétés.

## Régimes comptables possibles

### Comptabilité simplifiée

Régime par défaut pour la plupart des indépendants. Pas de bilan ni de compte de résultats au sens strict, mais quatre livres obligatoires.

**Critères pour rester en simplifiée** : CA HT < 500 000 € (seuil 2024 — à vérifier). Au-delà, comptabilité complète obligatoire.

**Livres obligatoires** :
1. **Livre des recettes** — chronologique, total journalier
2. **Livre des achats** (livre des achats et frais)
3. **Livre des inventaires** — au moins annuel
4. **Livre financier** (banque + caisse)

### Comptabilité complète

Mêmes obligations qu'une société : journaux, grand-livre, balance, comptes annuels (mais pas de dépôt à la BNB).

Volontaire dans tous les cas, obligatoire au-delà du seuil. Préférable dès qu'il y a investissements significatifs, salariés, ou prévision de transformation en société.

## Statut social du dirigeant indépendant

### Cotisations sociales

Versées trimestriellement à une caisse d'assurances sociales (Acerta, Securex, Liantis, etc.).

**Base de calcul** : revenu net professionnel de l'avant-dernier exercice (N-3 pour les cotisations N), indexé.

**Taux indicatifs (valeurs 2024 — vérifier annuellement sur la caisse d'assurances sociales)** :
- Cotisation principale : ~20,5 % sur revenus jusqu'à ~71 270 €
- Cotisation réduite : ~14,16 % sur la tranche ~71 270 € à ~105 000 €
- Plafond : revenus au-delà non cotisés
- Frais de gestion caisse : ~3 à 4 %

Ces seuils sont indexés. **Pour un conseil engagé, vérifier les valeurs en vigueur sur le site de la caisse choisie** (Acerta, Securex, Liantis, Partena, UCM).

Première installation : cotisations provisoires sur base d'estimation, régularisation 3 ans après.

### Comptabilisation des cotisations

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6210 | Cotisations sociales indépendant | x | |
| date | 5500 | Banque | | x |

100 % déductibles fiscalement. Si l'indépendant fait sa compta dans une société (gérant d'une SRL), ces cotisations sont versées par la société et déductibles à ce niveau, après imposition de l'ATN.

## Plan comptable adapté

Le PCMN s'applique aussi aux indépendants en comptabilité complète, mais avec quelques adaptations :

### Capitaux propres simplifiés

Pas de capital social. Le compte de **capital de l'exploitant** remplace les classes 10-13 :

| Compte | Libellé |
|--------|---------|
| 101 | Compte de l'exploitant — apports initiaux |
| 108 | Compte de l'exploitant — prélèvements personnels |
| 109 | Compte de l'exploitant — résultats incorporés |
| 14 | Résultats reportés |

> ⚠️ **Réaffectation propre aux indépendants en personne physique.** Dans `pcmn-overview.md`, les codes 101/108/109 ont un sens « société » (101 = capital non appelé, etc.). Pour un indépendant PP, ces numéros sont **réutilisés** comme sous-comptes du « compte de l'exploitant ». Cette convention ne s'applique qu'aux indépendants PP, pas aux sociétés.

### Prélèvements privés

L'indépendant qui retire de l'argent pour ses besoins personnels :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 108 | Compte de l'exploitant — prélèvements | x | |
| date | 5500 | Banque | | x |

Ce n'est **pas une rémunération** (l'indépendant en personne physique ne se paie pas), mais une diminution du capital.

## Régime fiscal des indépendants

### Impôt des personnes physiques (IPP)

Le bénéfice net de l'activité (recettes – frais professionnels) s'ajoute aux autres revenus du contribuable et est imposé au barème progressif. **Barème EI 2026 (revenus 2025)** :

| Tranche EI 2026 | Taux marginal |
|------------------|---------------|
| 0 – 16 320 € | 25 % |
| 16 320 – 28 800 € | 40 % |
| 28 800 – 49 840 € | 45 % |
| > 49 840 € | 50 % |

À cela s'ajoutent les centimes additionnels communaux (~7 % en moyenne sur l'impôt). La **quotité exemptée d'impôt** est de 10 910 € (EI 2026), 11 180 € (EI 2027).

Les tranches et la quotité sont **indexées annuellement** — vérifier pour l'exercice concerné.

### Frais professionnels

Deux options :
- **Forfait légal** (EI 2026) :
  - Salariés et indépendants : 30 % du bénéfice brut, plafonné à **5 930 €**
  - Dirigeants d'entreprise : 3 % plafonné à **3 130 €**
- **Frais réels** : sur justificatifs, généralement plus avantageux dès que les frais réels dépassent le forfait. Conserver les pièces 10 ans.

### Versements anticipés

Pour éviter une majoration (~6 % de l'impôt dû), verser des acomptes trimestriels :
- VA1 : 10 avril
- VA2 : 10 juillet
- VA3 : 10 octobre
- VA4 : 20 décembre

Le bonus VA1 (à 9 %) compense largement la majoration et donne un crédit d'impôt.

## TVA pour indépendants

### Régime de la franchise TVA

CA annuel ≤ **25 000 € HT** : franchise possible. Pas de TVA facturée, pas de récupération sur achats. Régime déclaratif simple.

### Régime forfaitaire TVA

Pour certaines activités (boulangers, libraires, coiffeurs, etc.) avec CA ≤ 750 000 €. TVA calculée sur base forfaitaire selon coefficients sectoriels. En voie de disparition.

### Régime normal

Tous les autres. Déclarations trimestrielles ou mensuelles selon CA.

## Cas spécifique — l'indépendant en société (SRL)

C'est le cas le plus courant pour optimiser fiscalement : l'indépendant constitue une SRL et devient son dirigeant.

### Avantages

- Taux ISOC (20 % PME jusqu'à 100 k€, 25 % au-delà) souvent < taux marginal IPP
- Possibilité de constituer une réserve dans la société
- Distribution de dividendes (taux standard 30 %, ou taux VVPRbis réduit sous conditions — voir le bloc « Chiffres-clés volatils » de `SKILL.md`)
- Limitation de responsabilité

### Inconvénients

- Coût de constitution (notaire ~1 500 €) et de fonctionnement
- Compta plus lourde (souvent professionnel obligatoire)
- Double imposition économique (société + dividende)
- Régulation accrue (CSA, dépôt BNB)

### Rémunération du dirigeant en SRL

Le dirigeant SRL peut recevoir :

1. **Rémunération mensuelle** (équivalent salaire) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6181 | Rémunération du dirigeant | x | |
| date | 4530 | Précompte professionnel à payer | | y |
| date | 489 | C/C dirigeant | | x – y |

2. **Tantième** (cf. `cas-particuliers.md`)

3. **Dividende** (après ISOC, taxé 30 %)

4. **Avantages en nature** (voiture, GSM, logement)

5. **Remboursement frais propres** (sur note de frais)

L'optimisation passe par un mix de ces leviers, à calibrer avec un expert-comptable.

## Seuil de rémunération minimale pour bénéficier du taux ISOC PME

Pour bénéficier du taux réduit ISOC PME, la SRL/BV doit verser une rémunération de dirigeant minimale. **Montant du seuil, plafond ATN et taux de la cotisation distincte de sanction : voir le bloc « Chiffres-clés volatils — source de vérité unique » de `SKILL.md`** (ligne « Rémunération min. dirigeant ISOC PME », statut `✅`). Règles structurelles (non volatiles) :

- Si le bénéfice imposable de la société est inférieur au seuil, la rémunération doit au moins égaler ce bénéfice
- La condition s'apprécie au niveau d'**au moins un dirigeant individuellement** — pas la somme (deux dirigeants à mi-seuil chacun ne suffisent pas)
- **Exemption starter** : les 4 premiers exercices comptables sont exemptés de cette condition
- Société créée en cours d'exercice : prorata temporis

Sanction si non-respect : retour au taux ISOC normal sur l'ensemble du bénéfice **+** cotisation distincte sur la différence entre le seuil requis et la rémunération versée (taux : voir le bloc SOT de `SKILL.md`).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6181 | Rémunération du dirigeant | montant seuil | |
| 31/12 | 4530 | Précompte professionnel | | y |
| 31/12 | 489 | C/C dirigeant | | seuil – y |

## Réserve de liquidation

L'outil n°1 d'optimisation fiscale du dirigeant de SRL/BV PME belge. **Deux régimes coexistent** ; les taux et délais exacts (ancien régime ✅ vs régime projeté ⚠️ PROJET 2026) sont dans le bloc « Chiffres-clés volatils — source de vérité unique » de `SKILL.md`. Ne pas recopier de chiffres ici.

### Régime « ancien » — RL au titre d'exercices clôturés au plus tard le 31/12/2025

- Cotisation distincte à la constitution + précompte mobilier réduit après un délai d'attente (taux/délai : bloc SOT, statut `✅`)
- 0 % en cas de liquidation effective de la société (peu importe le délai)
- Taux standard 30 % si distribution avant la fin du délai d'attente

### Régime « nouveau » — RL au titre d'exercices à partir de 2026

- Cotisation distincte à la constitution + précompte mobilier après un délai d'attente raccourci, aligné sur le VVPRbis (taux/délai : bloc SOT, **statut `⚠️ PROJET 2026`** — hypothèse de travail, à confirmer)
- 0 % en cas de liquidation effective
- Taux standard 30 % si distribution avant la fin du délai d'attente

### Constitution de la réserve (RL 2026)

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 672 | Cotisation distincte sur réserve de liquidation | x | |
| date | 4500 | Cotisation à payer | | x |
| date | 14 | Bénéfice reporté | y | |
| date | 132 | Réserve de liquidation 2026 | | y |

(Compte **672 « Cotisation distincte / Afzonderlijke aanslag »**, cf. `pcmn-overview.md` — distinct du 670. Taux de la cotisation : bloc SOT de `SKILL.md`.)

Tip : continuer à dater les sous-comptes de RL par année de constitution (132/2024, 132/2025, 132/2026…) pour suivre proprement les délais et le régime applicable.

## Documents à conserver

- Pièces justificatives (factures émises et reçues) : **10 ans** (depuis loi du 17/3/2019, art. 60 CTVA et art. III.86 CDE — le délai le plus long prévaut)
- Livres comptables : **10 ans**
- Documents sociaux (cotisations) : **5 ans**
- Documents bancaires : **10 ans** en pratique
- Documents biens immobiliers : **15 ans** (révision TVA)

## Quand renvoyer vers un professionnel

- Choix du statut (PP vs SRL) — simulation IPP vs ISOC
- Optimisation rémunération dirigeant SRL
- TVA mixte / régime spécial
- Acquisition d'un fonds de commerce
- Cessation d'activité (avec ou sans liquidation)
- Pension complémentaire (PLCI, EIP, INAMI)
