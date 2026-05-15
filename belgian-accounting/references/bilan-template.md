# Schémas de bilan et compte de résultats / Balans- en resultatenrekeningschema's

Trois schémas existent en droit belge selon la taille de la société (CSA art. 1:24 à 1:26 / WVV art. 1:24-1:26). Cette référence donne les structures officielles avec les codes BNB.

## Choix du schéma / Schemakeuze

Une société applique le schéma **micro** ou **abrégé** (verkort) si elle ne dépasse pas, à la date de clôture, plus d'un des critères ci-dessous. Les seuils sont indexés périodiquement — vérifier sur `cnc-cbn.be` ou `nbb.be`.

### Seuils en vigueur (depuis exercices commençant après 31/12/2023)

Suite à la loi du 28 mars 2024 transposant la directive déléguée 2023/2775, les seuils ont été relevés (avis CNC 2024/07).

| Critère | Micro | Abrégé / Verkort | Complet / Volledig |
|---------|-------|------------------|--------------------|
| Total bilan / Balanstotaal | ≤ 450 000 € | ≤ 6 000 000 € | au-delà |
| CA HT / Omzet excl. BTW | ≤ 900 000 € | ≤ 11 250 000 € | au-delà |
| Effectif moyen ETP / Gemiddeld personeelsbestand | ≤ 10 | ≤ 50 | au-delà |

**Groupes de taille réduite** (art. 1:26 CSA) : seuils relevés à 21 250 000 € total bilan / 42 500 000 € CA / 250 ETP.

Le schéma micro n'est applicable qu'à une petite société qui ne fait pas partie d'un groupe ni n'est société mère/filiale. Si une société franchit deux critères pendant deux exercices consécutifs, elle bascule dans la catégorie supérieure (principe de cohérence).

**Règle transitoire (avis CNC 2024/07)** : pour la première clôture après le 31 décembre 2023, le principe de cohérence est ponctuellement neutralisé. Une société peut se voir qualifiée de petite pour le premier exercice concerné dès lors qu'elle ne dépasse pas plus d'un des critères majorés, sans devoir attendre la confirmation sur deux exercices consécutifs. Le principe de cohérence reprend son fonctionnement classique à partir de l'exercice suivant.

## Codes BNB — principe / NBB-codes — principe

Chaque rubrique du bilan officiel a un **code numérique** à 2-3 chiffres que la BNB utilise pour générer les ratios sectoriels. Le code est inscrit entre parenthèses en regard de la rubrique. Les codes se présentent souvent sous forme de **plage agrégée** (ex: 10/15 = somme des codes 10 à 15).

Ces codes sont différents du PCMN — par exemple, l'apport est en classe 10 PCMN et code BNB 110, le total des capitaux propres est code BNB **10/15**.

## Bilan — Structure du schéma abrégé / Verkort balansschema

### ACTIF / ACTIVA

**FRAIS D'ÉTABLISSEMENT / OPRICHTINGSKOSTEN** — code **20**

**ACTIFS IMMOBILISÉS / VASTE ACTIVA** — code **21/28**
- I. Immobilisations incorporelles / Immateriële vaste activa — code **21**
- II. Immobilisations corporelles / Materiële vaste activa — code **22/27**
  - A. Terrains et constructions — code 22
  - B. Installations, machines et outillage — code 23
  - C. Mobilier et matériel roulant — code 24
  - D. Location-financement et droits similaires — code 25
  - E. Autres immobilisations corporelles — code 26
  - F. Immobilisations en cours et acomptes versés — code 27
- III. Immobilisations financières / Financiële vaste activa — code **28**

**ACTIFS CIRCULANTS / VLOTTENDE ACTIVA** — code **29/58**
- IV. Créances à plus d'un an / Vorderingen > 1 jaar — code **29**
  - A. Créances commerciales — code 290
  - B. Autres créances — code 291
- V. Stocks et commandes en cours d'exécution / Voorraden en bestellingen in uitvoering — code **3**
  - A. Stocks — code 30/36
  - B. Commandes en cours d'exécution — code 37
- VI. Créances à un an au plus / Vorderingen ≤ 1 jaar — code **40/41**
  - A. Créances commerciales — code 40
  - B. Autres créances — code 41
- VII. Placements de trésorerie / Geldbeleggingen — code **50/53**
- VIII. Valeurs disponibles / Liquide middelen — code **54/58**
- IX. Comptes de régularisation / Overlopende rekeningen — code **490/1**

**TOTAL DE L'ACTIF / TOTAAL ACTIVA** — code **20/58**

### PASSIF / PASSIVA

**CAPITAUX PROPRES / EIGEN VERMOGEN** — code **10/15**
- I. Apport / Inbreng — code **10/11**
  - A. Capital / Kapitaal — code 110 (pour SA/NV) ou Apport disponible (pour SRL/BV) — code 110
  - B. Capital non appelé (–) — code 101
  - C. Primes d'émission — code 11
- II. Plus-values de réévaluation / Herwaarderingsmeerwaarden — code **12**
- III. Réserves / Reserves — code **13**
  - A. Réserve légale / Wettelijke reserve — code 130
  - B. Réserves indisponibles / Onbeschikbare reserves — code 131
  - C. Réserves immunisées / Belastingvrije reserves — code 132
  - D. Réserves disponibles / Beschikbare reserves — code 133

  > ⚠️ Le **code BNB 132** ci-dessus = « réserves immunisées ». Ne pas le confondre avec le **compte PCMN 132** = « réserve de liquidation » (cf. `pcmn-overview.md`). Codes BNB et numéros de comptes PCMN sont deux systèmes distincts. La réserve de liquidation (PCMN 132) est rapportée parmi les réserves indisponibles/immunisées du schéma BNB selon sa nature.
- IV. Bénéfice (Perte) reporté(e) / Overgedragen winst (verlies) — code **14**
- V. Subsides en capital / Kapitaalsubsidies — code **15**
- VI. Avance aux associés sur répartition de l'actif net — code **19** (rare)

**PROVISIONS ET IMPÔTS DIFFÉRÉS / VOORZIENINGEN EN UITGESTELDE BELASTINGEN** — code **16**
- VII. A. Provisions pour risques et charges — code 160/5
- VII. B. Impôts différés — code 168

**DETTES / SCHULDEN** — code **17/49**
- VIII. Dettes à plus d'un an / Schulden > 1 jaar — code **17**
  - A. Dettes financières — code 170/4
    - 1. Emprunts subordonnés — code 170
    - 2. Emprunts obligataires non subordonnés — code 171
    - 3. Dettes de location-financement — code 172
    - 4. Établissements de crédit — code 173
    - 5. Autres emprunts — code 174
  - B. Dettes commerciales — code 175
  - C. Acomptes reçus sur commandes — code 176
  - D. Autres dettes — code 178/9
- IX. Dettes à un an au plus / Schulden ≤ 1 jaar — code **42/48**
  - A. Dettes à plus d'un an échéant dans l'année — code 42
  - B. Dettes financières — code 43
  - C. Dettes commerciales — code 44
  - D. Acomptes reçus sur commandes — code 46
  - E. Dettes fiscales, salariales et sociales — code 45
    - 1. Impôts — code 450/3
    - 2. Rémunérations et charges sociales — code 454/9
  - F. Autres dettes — code 47/48
- X. Comptes de régularisation / Overlopende rekeningen — code **492/3**

**TOTAL DU PASSIF / TOTAAL PASSIVA** — code **10/49**

**Contrôle** : Total Actif = Total Passif (code 20/58 = code 10/49).

## Bilan — Schéma micro

Plus condensé que l'abrégé. Quelques rubriques agrégées :

- **ACTIF** : VASTE ACTIVA (20/28) inclut les frais d'établissement et les immobilisations sans détail
- **ACTIF** : Stocks et commandes (3) agrégés
- **PASSIF** : Capitaux propres restent détaillés (10/15)
- **PASSIF** : Provisions et impôts différés agrégés (16)

Pas d'annexe détaillée pour le micro, juste les règles d'évaluation et les engagements hors bilan significatifs.

## Bilan — Schéma complet

Structurellement identique à l'abrégé mais avec :
- Détail des immobilisations financières par catégorie (entreprises liées, lien de participation, autres)
- Détail des provisions par sous-catégorie
- Détail des dettes par échéance résiduelle
- **Annexe beaucoup plus détaillée** : état du capital, état des plus-values, état des amortissements, état des provisions, état des dettes garanties, etc.
- Rapport de gestion obligatoire avec analyse des risques et indicateurs non financiers

## Compte de résultats — Schéma abrégé (en liste)

Le format belge est en **liste**, présentant le résultat en cascade. C'est une différence majeure avec le PCG français (qui est en tableau).

```
I.    Ventes et prestations / Bedrijfsopbrengsten                   code 70/76A
      A. Chiffre d'affaires / Omzet                                  (70)
      B. En-cours de fabrication, produits finis et commandes
         en cours d'exécution : augmentation (réduction)             (71)
      C. Production immobilisée / Geactiveerde productie             (72)
      D. Autres produits d'exploitation / Andere bedrijfsopbrengsten (74)
      E. Produits d'exploitation non récurrents / Niet-recurrente    (76A)

II.   Coût des ventes et prestations / Bedrijfskosten                code 60/66A
      A. Approvisionnements et marchandises                          (60)
         1. Achats / Aankopen
         2. Stocks : réduction (augmentation) / Voorraadwijziging
      B. Services et biens divers / Diensten en diverse goederen     (61)
      C. Rémunérations, charges sociales et pensions                 (62)
      D. Amortissements et réductions de valeur sur frais
         d'établissement, immobilisations incorporelles et
         corporelles                                                 (630)
      E. Réductions de valeur sur stocks, commandes en cours
         et créances commerciales                                    (631/4)
      F. Provisions pour risques et charges / Voorzieningen          (635/7)
      G. Autres charges d'exploitation / Andere bedrijfskosten       (640/8)
      H. Frais d'établissement portés en charges
         et amortissements exceptionnels                             (649)
      I. Charges d'exploitation non récurrentes / Niet-recurrente    (66A)

III.  Bénéfice (Perte) d'exploitation / Bedrijfswinst (-verlies)   code 9901
      (= I − II)

IV.   Produits financiers / Financiële opbrengsten                   code 75/76B
      A. Produits financiers récurrents — code 75
      B. Produits financiers non récurrents — code 76B

V.    Charges financières / Financiële kosten                        code 65/66B
      A. Charges financières récurrentes — code 65
      B. Charges financières non récurrentes — code 66B

VI.   Bénéfice (Perte) de l'exercice avant impôts                  code 9903
      (= III + IV − V)

VII.  Prélèvements (Transferts) aux impôts différés                  code 780/680

VIII. Impôts sur le résultat / Belastingen op het resultaat          code 67/77
      (+ régularisations)

IX.   Bénéfice (Perte) de l'exercice / Winst (verlies) van het      code 9904
      boekjaar (= VI − VII − VIII)

X.    Prélèvements (Transferts) aux réserves immunisées              code 789/689

XI.   Bénéfice (Perte) de l'exercice à affecter / Te bestemmen      code 9905
      winst (verlies) van het boekjaar
```

**Note** : depuis l'AR du 18 décembre 2015, la distinction « résultat exceptionnel » a disparu — remplacée par les « produits / charges non récurrents » intégrés au résultat d'exploitation et au résultat financier.

## Compte de résultats — Schéma micro

Encore plus condensé. Suppression des sous-rubriques A/B (récurrent/non récurrent) — un seul total par catégorie. Pas de production immobilisée détaillée.

## Compte de résultats — Schéma complet

Toutes les sous-rubriques détaillées. Annexes obligatoires : ventilation du chiffre d'affaires par zone géographique, détail des charges de personnel, état des résultats par activité.

## Affectations et prélèvements / Resultaatbestemming

Après le compte de résultats vient la section **Affectations et prélèvements** :

```
A. Bénéfice (Perte) à affecter / Te bestemmen winst (verlies)        code 9906
   1. Bénéfice (Perte) de l'exercice à affecter                       (9905)
   2. Bénéfice (Perte) reporté(e) de l'exercice précédent             (14P)

B. Prélèvements sur les capitaux propres / Onttrekkingen aan EV       code 791/2
   1. sur le capital et les primes d'émission
   2. sur les réserves

C. Affectations aux capitaux propres / Toevoegingen aan EV            code 691/2
   1. au capital et aux primes d'émission
   2. à la réserve légale
   3. aux autres réserves

D. Bénéfice (Perte) à reporter / Over te dragen winst (verlies)       code 14

E. Intervention d'associés dans la perte / Tussenkomst van vennoten   code 794

F. Bénéfice à distribuer / Uit te keren winst                         code 694/6
   1. Rémunération du capital (dividendes)                            (694)
   2. Administrateurs ou gérants (tantièmes)                          (695)
   3. Autres allocataires                                             (696)
```

## Codes BNB de synthèse — récapitulatif des principaux

| Code BNB | Rubrique |
|----------|----------|
| 20/28 | Total actifs immobilisés |
| 29/58 | Total actifs circulants |
| 20/58 | TOTAL ACTIF |
| 10/15 | Total capitaux propres |
| 16 | Total provisions et impôts différés |
| 17/49 | Total dettes |
| 10/49 | TOTAL PASSIF |
| 70/76A | Total ventes et prestations |
| 60/66A | Total coût des ventes et prestations |
| 9901 | Résultat d'exploitation |
| 9903 | Résultat avant impôts |
| 9904 | Résultat de l'exercice |
| 9905 | Résultat à affecter |
| 67 | Impôts sur le résultat |

## Production de fichiers

Quand l'utilisateur veut un bilan ou un compte de résultats sous forme de document :

- **Tableur (.xlsx)** : produire un fichier si un outil tableur est disponible dans l'environnement ; sinon rendre le tableau en Markdown. Une colonne pour les libellés, une pour l'exercice N, une pour N–1, une colonne pour le code BNB optionnelle.
- **Document (.docx)** : produire un document si un outil de ce type est disponible ; sinon rendre le tableau en Markdown. Le format BNB préfère une présentation en tableau aligné.
- **Pour dépôt BNB** : ne pas générer le fichier XBRL final — c'est la responsabilité du logiciel comptable agréé. Produire un brouillon préparatoire est utile.

## Unités et conventions

- Montants en euros avec deux décimales
- Séparateur de milliers convention belge : espace ou point (`1 234,56` ou `1.234,56`)
- Séparateur décimal : virgule (français/néerlandais)
- Date de clôture standard : 31 décembre (mais certaines sociétés clôturent au 30 juin)
- Comparaison toujours sur deux exercices : N et N−1
- En NL : utilisation de « EUR » ou « € » ; date en format `DD/MM/JJJJ`

## Annexe — éléments obligatoires (schéma abrégé)

1. **Règles d'évaluation** — résumé des méthodes utilisées (amortissements, stocks, provisions)
2. **État des frais d'établissement**
3. **État des immobilisations** par catégorie : valeur d'acquisition, mouvements, amortissements
4. **État des dettes garanties**
5. **Engagements hors bilan significatifs** (cautions, leasings opérationnels, options)
6. **Relations avec entreprises liées**
7. **Informations sur les administrateurs et commissaires**
8. **Bilan social** (si > 20 ETP)

L'annexe doit représenter environ 3 à 5 pages pour une PME en schéma abrégé.

## Annexe XBRL — codes machine

Pour le dépôt électronique, chaque cellule porte un identifiant XBRL conforme au schéma BNB (ex: `bnb-be:Capital`, `bnb-be:RetainedEarnings`). Le logiciel comptable génère le XBRL automatiquement, mais en cas de production manuelle, télécharger le schéma XBRL sur `nbb.be`.
