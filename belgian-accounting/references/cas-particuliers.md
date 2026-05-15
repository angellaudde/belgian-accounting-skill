# Cas particuliers belges / Bijzondere gevallen

Catalogue des situations comptables propres au contexte belge qui demandent un traitement spécifique : voitures de société, chèques-repas, eco-chèques, comptes courants associés, tantièmes, frais de représentation.

## 1. Voitures de société / Bedrijfswagens

C'est le cas particulier le plus complexe en Belgique, transformé en profondeur par le **verdissement fiscal de la mobilité** (loi du 25 novembre 2021), complété par les mesures Arizona (loi-programme 18/07/2025 et lois suivantes). Triple dimension :
- **Comptable** : amortissement, frais d'usage
- **Fiscale** : déductibilité dépendant désormais surtout de la date de commande et du type de motorisation
- **Sociale** : avantage de toute nature (ATN) pour usage privé + cotisation CO₂ patronale

### Déductibilité fiscale ISOC — régime applicable selon date de commande

C'est la **règle pivot** : trois régimes coexistent selon la date du bon de commande (ou de signature du leasing). Toujours commencer par identifier cette date avant tout calcul.

**Régime A — commandes ≥ 1/1/2026** (régime cible verdissement) — **statut `⚠️ PROJET 2026`** : ce régime découle de la loi-programme 2026 non encore publiée au Moniteur belge à la date du bloc SOT de `SKILL.md`. Traiter les % ci-dessous comme hypothèse de travail et confirmer avant tout conseil engagé.

| Type | Déductibilité société | Déductibilité indépendant IPP |
|------|----------------------|-------------------------------|
| 100 % électrique / hydrogène | **100 %** en 2026, dégressif (95 % en 2027, 90 % en 2028, 82,5 % en 2029, 75 % en 2030, 67,5 % en 2031) | idem |
| Plug-in hybride (PHEV) | **0 %** | 75–100 % selon CO₂ (≤ 50 g) ou 75 % max (51–75 g) |
| Hybride non rechargeable | **0 %** | 0 % |
| Thermique essence/diesel | **0 %** | 0 % |
| Camionnette / utilitaire léger ≤ 3,5 t | 100 % (régime spécifique) | 100 % |

Pour les PHEV en usage IPP : frais d'électricité 100 % déductibles, frais de carburant fossile max 50 % en 2026-2027, 0 % à partir de 2028.

**Régime B — commandes 1/7/2023 → 31/12/2025** (régime transitoire)

Formule maintenue mais avec plafond annuel dégressif :

```
% déductible = 120 % - (0,5 % × coefficient × g CO₂/km)
```

Coefficients : diesel 1,0 ; essence 0,95 ; gaz naturel (< 12 CV) 0,90.

Plafonds annuels : max **75 %** en 2025, max **50 %** en 2026, max **25 %** en 2027, **0 %** à partir de 2028 (sauf véhicules zéro émission).

**Régime C — commandes ≤ 30/6/2023** (ancien régime préservé)

Formule `120 % - (0,5 % × coef × CO₂)`, plancher 50 % et plafond 100 %. Reste d'application jusqu'à fin de vie du véhicule chez le même contribuable.

**Faux hybrides** : depuis la norme Euro 6e bis (1/1/2025), un PHEV est qualifié de « faux hybride » au-dessus de **75 g CO₂/km** (avant : 50 g). Pour un faux hybride, l'émission retenue est celle d'un modèle thermique équivalent, ou à défaut l'émission réelle × 2,5.

### Acquisition d'une voiture électrique en société (cas type 2026)

Achat d'une voiture 100 % électrique 40 000 € HT + TVA 21 %.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 241 | Matériel roulant — voiture électrique | 40 000,00 | |
| date | 411 | TVA à récupérer (selon % usage pro, max 50 %) | x | |
| date | 241 | TVA non déductible activée | (8 400 – x) | |
| date | 440 | Fournisseurs | | 48 400,00 |

**Règle TVA voiture** (inchangée) : pour les voitures à usage mixte, la déduction TVA est limitée à max 50 % et au % d'usage professionnel réel. Trois méthodes au choix : méthode 1 (registre des trajets), méthode 2 (formule semi-forfaitaire avec distance domicile-travail), méthode 3 (forfait 35 %). La TVA non déductible est activée avec le prix d'acquisition. Cette règle s'applique aussi aux véhicules électriques.

### Amortissement

Linéaire sur 5 ans (taux 20 %), inchangé par la réforme.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6302 | Dotation aux amortissements | x/5 | |
| 31/12 | 2419 | Amortissements actés sur matériel roulant | | x/5 |

### Frais d'usage (carburant/électricité, entretien, assurance, taxes)

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6150 | Carburants véhicules / Électricité de recharge | x | |
| date | 6151 | Entretien et réparation véhicules | x | |
| date | 6152 | Assurance véhicules | x | |
| date | 6404 | Taxe de circulation et taxe mise en circulation | x | |
| date | 411 | TVA à récupérer (selon règle 50 %) | x | |
| date | 440 | Fournisseurs | | x |

Pour un véhicule électrique en société (2026) : ces frais sont **100 % déductibles ISOC**. Pour un thermique commandé en 2026 : ces frais sont **0 % déductibles**, donc à reprendre en intégralité comme dépenses non admises (DNA) dans la déclaration ISOC.

### Avantage de toute nature (ATN)

Pour l'usage privé d'une voiture de société par un employé/dirigeant, un ATN annuel est imposé. Formule :

```
ATN = Valeur catalogue × % CO₂ × 6/7 × coefficient d'ancienneté
```

Le **% CO₂ minimum** et la **valeur d'émission de référence** sont indexés annuellement (AR annuel). Vérifier la valeur de l'année concernée via la recherche web si l'environnement la fournit (sinon le signaler), source `finances.belgium.be`. Pour une électrique, on tombe au pourcentage CO₂ minimum (~4 %), ce qui donne un ATN faible mais non nul.

Aucune écriture comptable directe en général : l'ATN est ajouté au revenu imposable de l'utilisateur via la fiche fiscale 281.10 (employé) ou 281.20 (dirigeant). Si l'utilisateur paie une cotisation personnelle (qui diminue l'ATN imposable), comptabilisation :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 416 | Créances diverses (utilisateur voiture) | x | |
| date | 743 | Récupération frais voiture | | x |

Dépense non admise (DNA) liée à l'ATN : 17 % de l'ATN principal si pas de carte carburant/recharge ; **40 %** dans tous les autres cas.

### Cotisation CO₂ patronale (ONSS)

Cotisation due par l'employeur pour chaque voiture mise à disposition. Le **multiplicateur** appliqué à la formule de base augmente fortement avec la réforme :

| Année | Multiplicateur | Minimum mensuel zéro émission |
|-------|----------------|-------------------------------|
| 2024 | 2,25 | 20,83 € |
| 2025 | 2,75 | 23,41 € |
| **2026** | **4** | **25,99 €** |
| 2027 | 5,5 | 28,57 € |
| 2028 | — | 31,15 € |

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 621 | Cotisations patronales ONSS — cotisation CO₂ | x | |
| date | 454 | ONSS à payer | | x |

### Borne de recharge à domicile

Quand la société prend en charge l'installation d'une borne de recharge chez le dirigeant ou employé, le traitement peut générer un ATN supplémentaire selon les modalités (propriété de la borne, restitution à la fin du contrat, électricité refacturée ou pas). Règles évolutives — vérifier la circulaire en vigueur.

## 2. Chèques-repas / Maaltijdcheques

Avantage extra-légal le plus répandu en Belgique. Exonéré de cotisations sociales et fiscales sous conditions.

### Conditions d'exonération

> **Valeur faciale max, part patronale max, part employé min et seuil de déductibilité : voir le bloc « Chiffres-clés volatils — source de vérité unique » de `SKILL.md`** (ligne « Chèques-repas », **statut `⚠️ PROJET 2026`** : revalorisation issue de la loi-programme 2026 non publiée au Moniteur belge — hypothèse de travail, à confirmer).

Règles structurelles (non volatiles) :
- Maximum 1 chèque par jour effectivement presté
- Part employé retenue sur le salaire net (montant min : bloc SOT)
- Pas cumulable avec indemnité repas pour déplacement

### Comptabilisation côté employeur

Achat de chèques pour 1 000 € (part patronale) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6230 | Chèques-repas — part patronale | 1 000,00 | |
| date | 440 | Fournisseur émetteur (Edenred, Pluxee, Monizze) | | 1 000,00 |

**Déductibilité fiscale ISOC** : seule une fraction par chèque est déductible (montant exact et condition sur la part patronale : bloc « Chiffres-clés volatils » de `SKILL.md`, statut `⚠️ PROJET 2026`). Le solde non déductible est à reprendre en DNA dans la déclaration ISOC.

### Quote-part employé

La part employé (min 1,09 €/chèque) est retenue sur le salaire net :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 455 | Rémunérations à payer | x | |
| date | 440 | Fournisseur émetteur | | x |

### Pour le dirigeant indépendant en société

Un dirigeant de SRL/BV peut s'octroyer des chèques-repas à lui-même (au même titre que les employés), sans personnel obligatoire. Mêmes plafonds, mêmes règles (cf. bloc SOT de `SKILL.md`). L'avantage net annuel exonéré dépend des plafonds en vigueur.

## 3. Eco-chèques / Ecocheques

Plafond annuel **250 € par employé**. Utilisables pour produits écologiques uniquement.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6231 | Eco-chèques | x | |
| date | 440 | Fournisseur émetteur | | x |

100 % exonéré de cotisations sociales et fiscales si respect plafond.

⚠️ **Suppression progressive annoncée** dans l'accord gouvernemental Arizona — les eco-chèques, chèques sport et culture sont en cours de réforme/suppression. Vérifier le statut au moment de la mise en place.

## 4. Frais de représentation et de restaurant

### Frais de restaurant (cas pro)

Restaurant 100 € HT + TVA 12 % = 112 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6131 | Frais de restaurant | 112,00 | |
| date | 5500 | Banque | | 112,00 |

**TVA non déductible** sur les frais de restaurant (sauf personnel pour son travail). Le HT et la TVA sont donc tous deux mis en charge.

**Déductibilité ISOC** : 69 % seulement. Les 31 % non déductibles sont à reprendre en DNA. Pas d'écriture comptable, juste un retraitement fiscal.

### Frais de réception (clients, événements)

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6132 | Frais de réception | x | |
| date | 5500 | Banque | | x |

**TVA non déductible**, **ISOC déductibilité 50 %**.

### Cadeaux à la clientèle

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6133 | Cadeaux d'affaires | x | |
| date | 5500 | Banque | | x |

**Déductible 50 %** si valeur unitaire ≤ 50 € HT. Cadeaux > 125 € HT : 100 % non déductibles.

## 5. Comptes courants associés (CCA) / Rekening-courant van vennoten

Le CCA est la dette/créance d'une société envers son dirigeant ou associé pour des avances ou retraits.

### Le dirigeant prête à la société

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 5500 | Banque | x | |
| date | 174 | C/C associé (passif si > 1 an) | | x |

ou si à court terme :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 5500 | Banque | x | |
| date | 489 | C/C associé créditeur | | x |

### La société paie pour le dirigeant

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 416 | C/C associé débiteur | x | |
| date | 5500 | Banque | | x |

### Intérêts sur CCA

Si le CCA est en faveur du dirigeant (créancier), la société doit lui payer un intérêt **raisonnable** (référence : taux du marché monétaire à long terme + 2,5 %, voir circulaire).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6500 | Intérêts sur emprunts | x | |
| 31/12 | 489 | C/C associé créditeur | | x |

**Attention** : les intérêts sont soumis au précompte mobilier au taux standard 30 % (compte 472). Le taux réduit VVPRbis ne concerne que les **dividendes**, pas les intérêts (taux VVPRbis : bloc SOT de `SKILL.md`). Si le CCA est anormalement élevé ou rémunéré à un taux excessif, l'administration peut requalifier en dividende.

### CCA débiteur — risque fiscal

Quand la société prête à son dirigeant (CCA débiteur), un intérêt fictif (ATN) est calculé sur la moyenne du solde, imposé au dirigeant. Taux indicatif : taux référence légal + 1 % (à vérifier chaque exercice). Si la société n'enregistre pas cet intérêt, l'ATN est néanmoins imposable côté dirigeant.

## 6. Tantièmes / Tantièmes

Rémunération du dirigeant d'entreprise non salarié, attribuée par décision de l'AG. À distinguer du dividende.

### Comptabilisation

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 618 | Tantièmes administrateurs | x | |
| date | 453 | Précompte professionnel à payer | | y |
| date | 489 | C/C administrateur | | x – y |

### Régime fiscal

- **Côté société** : déductible comme rémunération de dirigeant
- **Côté dirigeant** : imposé comme revenu professionnel (taux progressif IPP)
- **Précompte professionnel** : retenue à la source obligatoire

### Différence tantième vs dividende

| Critère | Tantième | Dividende ordinaire | Dividende VVPRbis |
|---------|----------|---------------------|---------------------|
| Bénéficiaire | Dirigeant en activité | Tout actionnaire | Actionnaire de parts éligibles |
| Côté société | Charge déductible (compte 618) | Affectation du résultat (non déductible) | Idem |
| Précompte | Bedrijfsvoorheffing à la source (compte 453) | Roerende voorheffing **30 %** (compte 472) | Roerende voorheffing au taux VVPRbis réduit (compte 472) — voir bloc SOT |
| Côté bénéficiaire | IPP progressif (jusqu'à 50 % + add. com.) | Libératoire 30 % | Libératoire au taux VVPRbis (bloc SOT) |
| Charges sociales | Cotisations indépendant | Aucune | Aucune |

Taux VVPRbis exact (et statut `⚠️ PROJET 2026`) : **bloc « Chiffres-clés volatils — source de vérité unique » de `SKILL.md`**. Le choix tantième vs dividende est un classique d'optimisation pour le dirigeant d'une PME ; l'arbitrage dépend du taux VVPRbis effectivement en vigueur — à confirmer avant tout conseil engagé. Réserver le tantième aux cas spécifiques (compensation de pertes professionnelles, optimisation des cotisations sociales).

## 7. Indemnités kilométriques

Pour utilisation de la voiture personnelle d'un employé/dirigeant à des fins professionnelles. Forfait kilométrique fiscalement avantageux, **réindexé semestriellement** (le 1er juillet de chaque année).

Valeur réindexée semestriellement (≈ 0,42 €/km à titre indicatif, plafond ~24 000 km/an). **Confirmer la valeur du semestre concerné** via la recherche web si l'environnement la fournit (sinon signaler qu'elle doit être vérifiée manuellement), source `finances.belgium.be` (mot-clé « indemnité kilométrique fonctionnaire fédéral »).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6155 | Indemnités kilométriques | x | |
| date | 5500 | Banque | | x |

**100 % déductible ISOC**, **non imposable côté bénéficiaire** si dans les plafonds.

## 8. Remboursement de frais propres à l'employeur

Frais professionnels supportés par l'employé (parking, train, taxi pro) et remboursés sur note de frais.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6156 | Remboursements frais propres employeur | x | |
| date | 5500 | Banque | | x |

Non imposable côté bénéficiaire si correspond à des dépenses réelles documentées.

## 9. Avantages de toute nature (ATN) divers

Les ATN courants en plus de la voiture :

- **GSM / abonnement** : forfait ATN annuel ~3 €/mois si privé
- **Logement** : formule basée sur revenu cadastral × multiplicateur
- **Chauffage / électricité** : forfait annuel selon catégorie
- **Prêt sans intérêt** : différence avec taux référence

Ces ATN sont déclarés via la fiche fiscale 281.10 (employés) ou 281.20 (dirigeants).

## 10. Réduction de cotisations sociales — bonus à l'emploi

Le bonus à l'emploi réduit les cotisations sociales personnelles des bas salaires. Côté société, le brut est inchangé mais l'employé reçoit un net supérieur. Pas d'écriture spécifique côté société sauf pour ajuster le montant ONSS dû.

## 11. Pécule de vacances / Vakantiegeld

Le pécule de vacances est constitué progressivement et payé typiquement en mai-juin (employés) ou via l'ONVA (ouvriers).

### Provision en cours d'année

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6202 | Pécule de vacances | x | |
| 31/12 | 456 | Pécule de vacances à payer | | x |

### Paiement effectif

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| mai N+1 | 456 | Pécule de vacances à payer | x | |
| mai N+1 | 5500 | Banque | | x |

Une provision pour pécule de vacances doit obligatoirement être constituée à la clôture pour couvrir la part du pécule de l'année écoulée qui sera payée l'année suivante.

## 12. Refacturation intragroupe

Refacturation de services entre sociétés liées (transfer pricing). Doit respecter le principe de pleine concurrence (arm's length).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 401 | Créances société liée | x | |
| date | 7060 | Refacturation intragroupe | | x – TVA |
| date | 451 | TVA à payer | | TVA |

Documentation transfer pricing obligatoire pour les groupes au-dessus de certains seuils (CA conso > 50 M€, ou total bilan > 1 Md€).

## 13. Tax shelter / Investeringsaftrek

### Tax shelter audiovisuel et arts de la scène

Investissement dans une production audiovisuelle agréée, avec exonération fiscale de 421 % du montant investi.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 51 ou 28 | Placement tax shelter | x | |
| date | 5500 | Banque | | x |

Le retraitement fiscal est complexe et passe par la déclaration ISOC, sans écriture comptable spécifique au-delà.

### Déduction pour investissement

Pour les PME, déduction pour investissement de 8 % (taux base) à 20,5 % (R&D, sécurisation) du prix d'acquisition de certaines immobilisations. Pas d'écriture comptable — retraitement fiscal uniquement.

## 14. Acomptes et avances

### Acompte versé à un fournisseur (sur immobilisation à venir)

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 27 | Acomptes versés sur immobilisations en cours | x | |
| date | 411 | TVA à récupérer | x | |
| date | 5500 | Banque | | x |

Au moment de la livraison, transfert du 27 vers le compte d'immobilisation définitif.

### Acompte reçu d'un client

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 5500 | Banque | x | |
| date | 451 | TVA à payer (exigible à l'encaissement de l'acompte) | | x |
| date | 46 | Acomptes reçus sur commandes | | x – TVA |

À la facturation finale, le compte 46 est soldé et le compte 400 (clients) prend le relais pour le solde.
