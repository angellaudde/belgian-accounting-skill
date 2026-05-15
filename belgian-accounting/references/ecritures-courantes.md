# Écritures comptables courantes / Veelvoorkomende boekingen

Catalogue d'écritures-types selon le PCMN / MAR belge. Chaque exemple suit le format standard (date / compte / libellé / débit / crédit). Les comptes sont indiqués à 3 chiffres ; ajouter une 4e décimale si la précision est utile (taux de TVA différents, classes analytiques).

> 📋 **Rappel Peppol** : depuis le 1/1/2026, toute facture B2B émise ou reçue entre assujettis TVA belges doit l'être au format électronique structuré via le réseau Peppol. Les écritures comptables sont inchangées, mais la pièce justificative à conserver n'est plus un PDF mais le XML Peppol (norme EN 16931). Voir `peppol-e-invoicing.md`.

## 1. Cycle achats / fournisseurs — Aankoopcyclus

### 1.1 Réception d'une facture d'achat de services avec TVA 21 %

Facture de consulting : 1 000 € HT + 210 € TVA = 1 210 € TVAC.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 613 | Honoraires consulting / Consultancy | 1 000,00 | |
| date | 411 | TVA à récupérer 21 % / Aftrekbare BTW 21 % | 210,00 | |
| date | 440 | Fournisseurs / Leveranciers | | 1 210,00 |

### 1.2 Paiement d'une facture fournisseur par banque

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 440 | Fournisseurs / Leveranciers | 1 210,00 | |
| date | 550 | Banque / Bank | | 1 210,00 |

### 1.3 Achat de marchandises destinées à la revente

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 604 | Achats de marchandises / Aankopen handelsgoederen | x | |
| date | 411 | TVA à récupérer / Aftrekbare BTW | x | |
| date | 440 | Fournisseurs | | x |

### 1.4 Achat intracommunautaire B2B (autoliquidation)

Achat de 1 000 € à un fournisseur français (B2B intracom, n° TVA validé via VIES) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 604 | Achats marchandises intracom | 1 000,00 | |
| date | 411 | TVA à récupérer 21 % (autoliquidation) | 210,00 | |
| date | 440 | Fournisseurs FR | | 1 000,00 |
| date | 451 | TVA à payer 21 % (autoliquidation) | | 210,00 |

La TVA est à la fois déductible (411) et collectée (451) : impact net nul, mais déclaration intracom obligatoire (grille 86 + listing intracom).

### 1.5 Achat hors UE (importation) avec TVA payée à la douane

Achat de marchandises 5 000 € en provenance des États-Unis. La douane facture la TVA séparément (sauf régime ET14000).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 604 | Achats marchandises hors UE | 5 000,00 | |
| date | 440 | Fournisseur US | | 5 000,00 |
| date | 411 | TVA à récupérer (document douanier) | 1 050,00 | |
| date | 550 | Banque (paiement douane) | | 1 050,00 |

### 1.6 Note de crédit reçue d'un fournisseur

Avoir de 200 € HT + TVA 21 % pour retour marchandises défectueuses.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 440 | Fournisseurs | 242,00 | |
| date | 604 | Achats de marchandises (–) | | 200,00 |
| date | 411 | TVA à récupérer (–) | | 42,00 |

## 2. Cycle ventes / clients — Verkoopcyclus

### 2.1 Émission d'une facture de vente B2B avec TVA 21 %

Vente de service 5 000 € HT.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 400 | Clients / Klanten | 6 050,00 | |
| date | 705 | Prestations de services / Dienstprestaties | | 5 000,00 |
| date | 451 | TVA à payer 21 % / Verschuldigde BTW 21 % | | 1 050,00 |

### 2.2 Encaissement d'un client

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 550 | Banque | 6 050,00 | |
| date | 400 | Clients | | 6 050,00 |

### 2.3 Vente intracommunautaire B2B (exonérée art. 39 bis CTVA)

Vente de 5 000 € à un client allemand (n° TVA validé via VIES).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 400 | Clients DE | 5 000,00 | |
| date | 700 | Chiffre d'affaires intracom | | 5 000,00 |

Pas de TVA collectée, mais déclaration au listing intracom obligatoire (grille 46 de la déclaration TVA).

### 2.4 Vente à un particulier UE (B2C) — guichet OSS

Si seuil OSS de 10 000 €/an dépassé : TVA du pays du client appliquée. En-dessous : TVA belge. Déclaration via OSS trimestriel.

Vente 100 € à particulier français (OSS activé, TVA française 20 %) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 400 | Clients particuliers FR | 120,00 | |
| date | 700 | Ventes OSS — TVA FR | | 100,00 |
| date | 451 | TVA française à reverser via OSS | | 20,00 |

### 2.5 Vente à l'exportation (hors UE)

Vente 3 000 € à un client suisse (hors UE, exonération art. 39 CTVA).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 400 | Clients CH | 3 000,00 | |
| date | 700 | Chiffre d'affaires exportation | | 3 000,00 |

### 2.6 Note de crédit émise au client

Avoir de 500 € HT + TVA 21 % pour erreur de facturation.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 704 | Réductions sur ventes (–) | 500,00 | |
| date | 451 | TVA à payer (–) | 105,00 | |
| date | 400 | Clients | | 605,00 |

### 2.7 Provision pour créance douteuse

Client en retard significatif de paiement, créance 1 210 € TVAC dont 1 000 € HT. Transfert + réduction de valeur de 50 % :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 407 | Créances commerciales douteuses | 1 210,00 | |
| 31/12 | 400 | Clients | | 1 210,00 |
| 31/12 | 634 | Réductions de valeur sur créances commerciales | 500,00 | |
| 31/12 | 409 | Réductions de valeur actées | | 500,00 |

La réduction de valeur se calcule sur la **base HT** de la créance (ici 50 % de 1 000 € = 500 €), la TVA étant récupérable séparément auprès de l'administration sur attestation. Le transfert en 407 porte en revanche sur le montant TVAC (1 210 €).

### 2.8 Perte définitive sur créance (faillite confirmée)

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 642 | Moins-values sur réalisation de créances | 1 000,00 | |
| date | 451 | TVA à régulariser (récupération) | 210,00 | |
| date | 409 | Reprise de RV actées | 500,00 | |
| date | 407 | Créances douteuses | | 1 210,00 |
| date | 634 | Reprise de RV (–) | | 500,00 |

La TVA peut être récupérée auprès de l'administration sur attestation de perte définitive.

## 3. Trésorerie — Geldverkeer

### 3.1 Apport en capital initial (SRL/BV)

Constitution avec apport de 18 600 €. Depuis le CSA, plus de capital minimum pour les SRL — l'apport est libre mais doit suffire à l'activité.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 550 | Banque | 18 600,00 | |
| date | 100 | Apport disponible / Beschikbare inbreng | | 18 600,00 |

Pour une SA/NV, capital minimum 61 500 €.

### 3.2 Virement entre comptes bancaires

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 580 | Virement interne / Interne overboeking | x | |
| date | 5500 | Banque compte courant | | x |
| date | 5501 | Banque compte épargne | x | |
| date | 580 | Virement interne | | x |

Le compte 580 sert de pivot pour éviter les croisements directs entre comptes bancaires (utile pour reconstituer les extraits).

### 3.3 Encaissement par caisse et dépôt en banque

Caisse reçoit 200 € en espèces, puis dépôt à la banque :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 570 | Caisse | 200,00 | |
| date | 400 | Clients | | 200,00 |
| date | 580 | Virement interne | 200,00 | |
| date | 570 | Caisse | | 200,00 |
| date | 550 | Banque | 200,00 | |
| date | 580 | Virement interne | | 200,00 |

### 3.4 Frais bancaires mensuels

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6190 | Frais bancaires / Bankkosten | 15,00 | |
| date | 550 | Banque | | 15,00 |

### 3.5 Intérêts débiteurs (découvert)

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 656 | Frais de débit et autres frais financiers | 50,00 | |
| date | 550 | Banque | | 50,00 |

## 4. Immobilisations — Vaste activa

### 4.1 Acquisition d'une immobilisation corporelle

Matériel informatique 1 000 € HT + TVA 21 %.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 240 | Mobilier et matériel informatique | 1 000,00 | |
| date | 411 | TVA à récupérer 21 % | 210,00 | |
| date | 440 | Fournisseurs | | 1 210,00 |

### 4.2 Dotation aux amortissements (clôture annuelle)

Amortissement linéaire sur 3 ans d'un matériel de 1 000 €. Dotation annuelle 333,33 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6302 | Dotations aux amortissements sur immo. corporelles | 333,33 | |
| 31/12 | 2409 | Amortissements actés sur mobilier et matériel info | | 333,33 |

### 4.3 Acomptes versés sur immobilisation en cours

Acompte de 5 000 € + TVA pour une installation en construction.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 270 | Immobilisations en cours et acomptes | 5 000,00 | |
| date | 411 | TVA à récupérer | 1 050,00 | |
| date | 440 | Fournisseur | | 6 050,00 |

À la livraison, basculement de 270 vers 23X.

### 4.4 Cession d'une immobilisation amortie (avec moins-value)

Vente 200 € HT d'un matériel ayant valeur d'origine 1 000 € et amortissements cumulés 600 €. Valeur nette comptable 400 €. Moins-value 200 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 416 | Créances diverses (acquéreur) | 242,00 | |
| date | 2409 | Amortissements actés | 600,00 | |
| date | 663 | Moins-values sur réalisation d'actifs immobilisés | 200,00 | |
| date | 240 | Mobilier et matériel | | 1 000,00 |
| date | 451 | TVA à payer 21 % | | 42,00 |

### 4.5 Cession avec plus-value

Vente 800 € HT (mêmes données initiales). Plus-value 400 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 416 | Créances diverses | 968,00 | |
| date | 2409 | Amortissements actés | 600,00 | |
| date | 240 | Mobilier et matériel | | 1 000,00 |
| date | 763 | Plus-values sur réalisation d'actifs immobilisés | | 400,00 |
| date | 451 | TVA à payer 21 % | | 168,00 |

### 4.6 Mise au rebut d'une immobilisation totalement amortie

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 2409 | Amortissements actés | 1 000,00 | |
| date | 240 | Mobilier et matériel | | 1 000,00 |

Aucun impact sur le résultat.

## 5. Personnel — Personeel

### 5.1 Salaire d'un employé (mensuel)

Salaire brut 3 000 €, ONSS travailleur 13,07 % = 392,10 €, salaire imposable 2 607,90 €, précompte professionnel ~600 €, ONSS patronal ~27 % du brut = 810 €.

Comptabilisation de la dépense :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/M | 620 | Rémunérations brutes / Brutobezoldigingen | 3 000,00 | |
| 31/M | 621 | Cotisations patronales ONSS / Patronale RSZ | 810,00 | |
| 31/M | 454 | ONSS à payer / RSZ | | 1 202,10 |
| 31/M | 453 | Précompte professionnel / Bedrijfsvoorheffing | | 600,00 |
| 31/M | 455 | Rémunérations à payer / Te betalen bezoldigingen | | 2 007,90 |

Paiement du net au salarié :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 455 | Rémunérations à payer | 2 007,90 | |
| date | 550 | Banque | | 2 007,90 |

Versement ONSS au trimestre suivant :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 454 | ONSS à payer | 1 202,10 | |
| date | 550 | Banque | | 1 202,10 |

Versement précompte professionnel (mensuel ou trimestriel selon volume) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 453 | Précompte professionnel | 600,00 | |
| date | 550 | Banque | | 600,00 |

### 5.2 Pécule de vacances — provision et paiement

À la clôture, provision pour pécule de vacances dû l'année suivante (~15,38 % du brut N pour les employés) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6202 | Pécule de vacances / Vakantiegeld | x | |
| 31/12 | 456 | Pécule de vacances à payer | | x |

Paiement mai N+1 :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| mai N+1 | 456 | Pécule de vacances à payer | x | |
| mai N+1 | 550 | Banque | | x |

### 5.3 Rémunération du dirigeant SRL

Dirigeant non salarié percevant 4 000 € de rémunération mensuelle (statut indépendant — pas d'ONSS travailleur, juste cotisations sociales indépendant payées par lui).

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 6181 | Rémunération mensuelle dirigeant | 4 000,00 | |
| date | 453 | Précompte professionnel dirigeant | | 1 200,00 |
| date | 489 | C/C dirigeant | | 2 800,00 |

Versement net au dirigeant :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 489 | C/C dirigeant | 2 800,00 | |
| date | 550 | Banque | | 2 800,00 |

## 6. TVA — BTW

### 6.1 Liquidation trimestrielle de la TVA

À chaque clôture de période TVA, solder les comptes 411 et 451 pour faire apparaître le net à payer/récupérer en compte 4567.

Exemple : sur le trimestre, TVA à payer 8 000 €, TVA à récupérer 3 000 €. Net à payer 5 000 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/M | 451 | TVA à payer (solde) | 8 000,00 | |
| 31/M | 411 | TVA à récupérer (solde) | | 3 000,00 |
| 31/M | 4567 | TVA à payer à l'Administration | | 5 000,00 |

Paiement (avant le 20 du mois suivant) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 4567 | TVA à payer à l'Administration | 5 000,00 | |
| date | 550 | Banque | | 5 000,00 |

### 6.2 Régularisation TVA — révision après 5 ans (biens d'investissement)

Pour les immobilisations, la TVA déduite est révisable sur 5 ou 15 ans selon nature. Si l'usage professionnel change, régularisation.

Exemple : voiture achetée avec 50 % TVA déduite. Après 2 ans, vente. Aucune régularisation si maintien usage mixte. Si l'usage devient 100 % privé : reverser la quote-part de TVA initialement déduite pour les années restantes. L'écriture rétrocède la TVA via le compte de TVA (411 en négatif ou 451 « TVA à reverser ») avec, en contrepartie, une charge en **640 « Charges fiscales d'exploitation »** (et non 6404, qui est réservé à la taxe de circulation) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 640 | TVA non déductible régularisée (révision) | x | |
| date | 451 | TVA à reverser à l'Administration | | x |

## 7. Opérations de clôture — Afsluitingsverrichtingen

### 7.1 Régularisation — charge à reporter (charge constatée d'avance)

Facture d'assurance annuelle de 1 200 € payée le 1er octobre N (couvre oct N → sept N+1). Au 31/12/N, 9 mois sont à reporter en N+1.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 490 | Charges à reporter / Over te dragen kosten | 900,00 | |
| 31/12 | 614 | Assurances / Verzekeringen | | 900,00 |

Réouverture N+1 (réimputation en charge) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 01/01 | 614 | Assurances | 900,00 | |
| 01/01 | 490 | Charges à reporter | | 900,00 |

### 7.2 Régularisation — produit acquis non encore facturé

Prestation réalisée en décembre mais facturée en janvier, 2 000 € HT.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 404 | Produits à recevoir / Verkregen opbrengsten | 2 000,00 | |
| 31/12 | 705 | Prestations de services | | 2 000,00 |

(Pas de TVA tant que la facture n'est pas émise — exigibilité à la facturation.)

### 7.3 Régularisation — charge à imputer (facture pas encore reçue)

Loyer décembre 800 € + TVA 21 % dont la facture n'arrivera qu'en janvier.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 610 | Loyers / Huur | 800,00 | |
| 31/12 | 444 | Factures à recevoir / Te ontvangen facturen | | 800,00 |

La provision est comptabilisée **hors TVA** : le droit à déduction (compte 411) ne naît qu'au moment où l'on détient la facture conforme (XML Peppol / EN 16931). Ne pas porter de 411 sur une facture non encore reçue (cf. `regles-evaluation.md`, section « Provisions vs dettes certaines »). À la réception de la facture en N+1, contre-passation du 444 et imputation définitive (610 pour 800 € + 411 pour la TVA + 440 pour le TVAC).

### 7.4 Régularisation — produit à reporter (avance client)

Encaissement en N de 6 000 € + TVA pour prestations N+1.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date encaiss. | 550 | Banque | 7 260,00 | |
| date encaiss. | 493 | Produits à reporter | | 6 000,00 |
| date encaiss. | 451 | TVA à payer (exigible à l'encaissement) | | 1 260,00 |

À la prestation en N+1 :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| N+1 | 493 | Produits à reporter | 6 000,00 | |
| N+1 | 705 | Prestations de services | | 6 000,00 |

### 7.5 Provision pour impôt des sociétés estimé

Bénéfice imposable estimé 50 000 €, ISOC PME 20 % = 10 000 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 670 | Impôt belge sur le résultat | 10 000,00 | |
| 31/12 | 450 | Dettes fiscales estimées | | 10 000,00 |

Lors du paiement de l'avis d'imposition l'année suivante :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 450 | Dettes fiscales estimées | 10 000,00 | |
| date | 550 | Banque | | 10 000,00 |

Si écart entre estimation et impôt définitif : régularisation via 671 (charge) ou 770 (produit).

### 7.6 Inventaire et variation de stocks

Stocks initiaux 5 000 €, stocks finaux à l'inventaire 7 000 €. Variation positive de 2 000 € :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 34 | Marchandises (stock final) | 2 000,00 | |
| 31/12 | 609 | Variations de stocks (–) | | 2 000,00 |

Le compte 609 vient en déduction des achats au compte de résultats — quand les stocks augmentent, c'est qu'on a acheté plus que consommé.

### 7.7 Versements anticipés ISOC

Versements trimestriels (VA1 à VA4) pour éviter la majoration.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 412 | Impôts et précomptes à récupérer | 2 500,00 | |
| date | 550 | Banque | | 2 500,00 |

À la clôture, ces VA viennent en déduction de la dette ISOC :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 450 | Dettes fiscales estimées | 10 000,00 | |
| 31/12 | 412 | VA versés (déduction) | | 10 000,00 |

Si VA > ISOC dû : solde restant en 412 récupérable.

## 8. Capitaux propres — Eigen vermogen

### 8.1 Affectation du résultat — réserve légale

Bénéfice de l'exercice 50 000 €. La réserve légale doit atteindre 10 % du capital (pour SA — pour SRL, plus d'obligation depuis CSA mais reste recommandé). Affectation de 5 % du bénéfice = 2 500 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| AG | 14 | Bénéfice reporté | 2 500,00 | |
| AG | 130 | Réserve légale / Wettelijke reserve | | 2 500,00 |

### 8.2 Constitution d'une réserve de liquidation (PME)

Bénéfice après ISOC 40 000 €. Affectation de 20 000 € en réserve de liquidation. Cotisation 10 % à payer.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| AG | 672 | Cotisation distincte 10 % sur réserve de liquidation | 2 000,00 | |
| AG | 450 | Cotisation à payer | | 2 000,00 |
| AG | 14 | Bénéfice reporté | 20 000,00 | |
| AG | 132 | Réserve de liquidation | | 20 000,00 |

Compte **672 « Cotisation distincte / Afzonderlijke aanslag »** (cf. `pcmn-overview.md`), distinct du 670 (impôt sur le résultat). Délais, taux de précompte à la distribution et régime de grandfathering : voir le bloc **« Chiffres-clés volatils — source de vérité unique »** de `SKILL.md` (lignes RL : statut `⚠️ PROJET 2026` pour les RL ≥ exercice 2026, `✅` pour l'ancien régime). 0 % en cas de liquidation effective de la société.

### 8.3 Distribution de dividendes ordinaires (taux 30 %)

Décision de l'AG : distribution de 20 000 € bruts. Précompte mobilier 30 % = 6 000 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| AG | 694 | Rémunération du capital (dividendes) | 20 000,00 | |
| AG | 471 | Dividendes à payer | | 14 000,00 |
| AG | 472 | Précompte mobilier à payer / Roerende voorheffing | | 6 000,00 |

Paiement :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 471 | Dividendes à payer | 14 000,00 | |
| date | 550 | Banque | | 14 000,00 |
| date | 472 | Précompte mobilier / Roerende voorheffing | 6 000,00 | |
| date | 550 | Banque (versement SPF Finances) | | 6 000,00 |

### 8.4 Distribution VVPRbis (taux réduit)

Conditions VVPRbis : parts nominatives, apport en numéraire après 1/7/2013, parts libérées intégralement, statut petite société, détention ≥ 3 ans ; distribution avant 3 ans → taux standard 30 %.

> **Taux : voir le bloc « Chiffres-clés volatils — source de vérité unique » de `SKILL.md`.** Le taux VVPRbis y est listé avec le statut `⚠️ PROJET 2026` (18 %, vs 15 % auparavant ; question du grandfathering non tranchée tant que la loi-programme n'est pas publiée au Moniteur belge). Présenter ce taux comme hypothèse de travail et le confirmer avant tout conseil engagé.

Mécanique de l'écriture (exemple avec le taux d'hypothèse 18 %), distribution 20 000 € bruts, précompte 3 600 € :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| AG | 694 | Rémunération du capital | 20 000,00 | |
| AG | 471 | Dividendes à payer | | 16 400,00 |
| AG | 472 | Précompte mobilier / Roerende voorheffing | | 3 600,00 |

### 8.5 Augmentation de capital par apport en numéraire

Apport supplémentaire 50 000 € en SRL :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| acte | 550 | Banque | 50 000,00 | |
| acte | 100 | Apport disponible | | 50 000,00 |

### 8.6 Incorporation de réserves au capital

Décision de l'AG : 30 000 € de réserves disponibles incorporés au capital.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| acte | 133 | Réserves disponibles | 30 000,00 | |
| acte | 100 | Apport disponible | | 30 000,00 |

## 9. Opérations diverses (OD) — Diverse boekingen

### 9.1 Avantage de toute nature (ATN) voiture — comptabilisation

L'ATN voiture n'a généralement pas d'écriture comptable directe ; il est ajouté au revenu imposable via la fiche fiscale. Mais si le bénéficiaire paie une cotisation personnelle, comptabilisation :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 416 | Créances diverses (utilisateur voiture) | x | |
| date | 743 | Récupération frais voiture | | x |

### 9.2 Apport en compte courant associé (CCA)

Dirigeant verse 20 000 € sur le compte de la société (apport en CCA, à rembourser) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 550 | Banque | 20 000,00 | |
| date | 489 | C/C dirigeant créditeur | | 20 000,00 |

### 9.3 Intérêts sur CCA

Calcul d'intérêts annuels (taux marché + 2,5 %) sur CCA dirigeant :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 650 | Intérêts sur emprunts (CCA dirigeant) | 600,00 | |
| 31/12 | 472 | Précompte mobilier 30 % / Roerende voorheffing | | 180,00 |
| 31/12 | 489 | C/C dirigeant | | 420,00 |

### 9.4 Tantièmes attribués au dirigeant

L'AG attribue 10 000 € de tantièmes au dirigeant.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| AG | 618 | Tantièmes administrateurs | 10 000,00 | |
| AG | 453 | Précompte professionnel | | 3 000,00 |
| AG | 489 | C/C dirigeant | | 7 000,00 |

### 9.5 Frais d'établissement activés

Frais de constitution d'une SRL 1 500 € HT + TVA 21 %, activés.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 200 | Frais de constitution | 1 500,00 | |
| date | 411 | TVA à récupérer | 315,00 | |
| date | 440 | Notaire | | 1 815,00 |

Amortissement sur 5 ans (300 €/an) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 6300 | Dotation aux amortissements sur frais d'établissement | 300,00 | |
| 31/12 | 2009 | Amortissements actés frais d'établissement | | 300,00 |

### 9.6 Subside en capital reçu

Subside de 10 000 € pour acquisition d'une machine amortie sur 10 ans.

À la réception :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 550 | Banque | 10 000,00 | |
| date | 15 | Subsides en capital | | 10 000,00 |

Étalement annuel (1 000 € par an pendant 10 ans) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 15 | Subsides en capital | 1 000,00 | |
| 31/12 | 753 | Quote-part de subsides en capital | | 1 000,00 |

### 9.7 Refacturation intragroupe

Société mère facture 5 000 € de services à filiale :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| date | 401 | Créances entreprises liées | 6 050,00 | |
| date | 7060 | Refacturation intragroupe | | 5 000,00 |
| date | 451 | TVA à payer 21 % | | 1 050,00 |

### 9.8 Constatation d'une perte de change à la clôture

Créance client US de 10 000 USD au cours d'émission 0,95 €/USD (9 500 €), cours au 31/12 0,90 €/USD (9 000 €). Perte latente 500 €.

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 654 | Différences de change | 500,00 | |
| 31/12 | 400 | Clients USD | | 500,00 |

À l'inverse, gain de change latent : non comptabilisé (prudence).

## 10. Écritures de réouverture et de clôture annuelle

### 10.1 Clôture des comptes de résultats

Pour les sociétés qui passent par le bilan d'ouverture/clôture (logiciel ne le faisant pas automatiquement), tous les comptes de classes 6 et 7 sont soldés en fin d'exercice par le compte de résultats à affecter.

Solde charges (classes 6) au débit du compte 9 (résultat) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 9 | Résultat à affecter | total charges | |
| 31/12 | 60 à 67 | Comptes de charges | | total charges |

Solde produits (classes 7) au crédit du compte 9 :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 31/12 | 70 à 77 | Comptes de produits | total produits | |
| 31/12 | 9 | Résultat à affecter | | total produits |

Le solde du compte 9 représente le bénéfice (créditeur) ou la perte (débiteur) et est transféré au compte 14 (bénéfice reporté).

### 10.2 Réouverture des comptes de bilan en N+1

Le 1er janvier (ou date de réouverture), réimputation des soldes par le compte 890/891 (bilan d'ouverture) :

| Date | Compte | Libellé | Débit | Crédit |
|------|--------|---------|-------|--------|
| 01/01 | 2X, 3X, 4X, 5X (actifs) | Comptes d'actif | soldes | |
| 01/01 | 890 | Bilan d'ouverture | | soldes |
| 01/01 | 890 | Bilan d'ouverture | soldes | |
| 01/01 | 1X, 4X, 5X (passifs) | Comptes de passif | | soldes |

Le compte 890 se solde à zéro après cette opération.

## Règle générale pour toutes les écritures

1. Identifier la nature économique de l'opération en premier
2. Choisir les comptes PCMN/MAR appropriés (voir `pcmn-overview.md`)
3. Traiter la TVA séparément si elle existe
4. Vérifier que Σ débits = Σ crédits
5. Dater au jour de l'opération (pas du paiement, sauf pour les écritures TVA basées sur l'encaissement)
6. Conserver la pièce justificative (la facture est la base de l'écriture)
7. Pour les cas particuliers belges (voiture, chèques-repas, CCA, tantièmes), consulter `cas-particuliers.md`
