# Facturation électronique — obligation B2B depuis 2026

Depuis le **1er janvier 2026**, toutes les transactions B2B entre entreprises belges assujetties à la TVA doivent se faire par **facture électronique structurée conforme à la norme européenne EN 16931**. Base légale : **loi du 6 février 2024** modifiant le Code de la TVA (texte voté et publié — statut `✅`, contrairement aux mesures de la loi-programme 2026 ; cf. le bloc « Chiffres-clés volatils » de `SKILL.md` pour les éléments fiscaux volatils éventuellement cités ici).

En pratique, le **canal standard attendu en Belgique est Peppol** (format Peppol BIS 3.0, transmission via le réseau Peppol). C'est l'option par défaut couverte par tous les logiciels et plateformes belges. Des formats alternatifs conformes EN 16931 peuvent théoriquement être convenus entre parties (par exemple via un EDI propriétaire), mais cela reste marginal et requiert un accord explicite entre émetteur et destinataire. Pour une PME ou un indépendant lambda, **Peppol-BIS via Peppol est la seule voie pratique**.

## Périmètre de l'obligation

### Sont concernées

- Toutes les **entreprises belges assujetties à la TVA**, quelle que soit leur taille (TPE, PME, grandes entreprises)
- Les **ASBL/VZW** qui ont un numéro de TVA actif et facturent en B2B
- Les **indépendants en personne physique** (activité principale ou complémentaire)
- Les **professions libérales** (médecins, avocats, architectes, consultants…) si elles facturent en B2B et sont assujetties
- Les **succursales belges** de sociétés étrangères assujetties à la TVA belge

### Ne sont pas concernées

- Les transactions **B2C** (factures aux particuliers) — peuvent rester en papier/PDF, mais les sociétés concernées doivent **être capables de recevoir** des factures électroniques de leurs fournisseurs
- Les transactions **B2G** (Business-to-Government) — déjà obligatoires depuis 2022 pour les montants > 3 000 €
- Les **opérations exonérées article 44 CTVA** (certains services médicaux, éducatifs, etc.)
- Les **assujettis au régime forfaitaire TVA**
- Les **transactions transfrontalières** (intracom et hors UE) — non concernées par l'obligation belge actuelle, mais une obligation e-Reporting est prévue pour janvier 2028

## Ce qu'est (et n'est pas) une facture électronique structurée

### Une e-facture, c'est

- Un fichier **XML structuré** conforme à la norme européenne **EN 16931** (format Peppol BIS 3.0 en Belgique)
- Émis et reçu via le réseau **Peppol** (Pan-European Public Procurement OnLine)
- Lisible automatiquement par un logiciel comptable, sans intervention manuelle
- Identifié par l'**ID Peppol** du destinataire (en Belgique : numéro d'entreprise précédé de `0208:`)

### Ce qui n'est PAS une facture électronique structurée

- ❌ Un PDF envoyé par email (même si lisible, ce n'est pas un format **structuré**)
- ❌ Un document Word ou Excel
- ❌ Un scan ou une photo de facture papier
- ❌ Une image dans un email

Ces formats ne sont **plus suffisants** pour le B2B domestique entre assujettis TVA depuis 2026 — ils ne respectent pas l'exigence de format structuré EN 16931.

## Comment se mettre en conformité

Trois options techniques principales :

1. **Logiciel comptable intégré** — La plupart des logiciels belges (Yuki, Horus, Octopus, BOB, Sage, Odoo, Billit, Exact…) intègrent Peppol nativement. Vérifier l'activation auprès du fournisseur.

2. **Plateforme Peppol dédiée** — Services tiers comme Peppol Box, Edicom, Doccle, qui jouent le rôle de point d'accès Peppol et s'intègrent au logiciel comptable existant. Tarifs typiques 5-15 €/mois.

3. **Comptable / fiduciaire** — Le bookkeeper peut gérer l'émission/réception Peppol pour la société. À négocier dans le contrat.

L'**enregistrement auprès du réseau Peppol** se fait via un point d'accès certifié (Access Point), pas directement par l'entreprise. Le SPF BOSA assume le rôle d'autorité Peppol en Belgique depuis 2016.

## Période de tolérance

Une **période de tolérance de 3 mois** (janvier-mars 2026) a été annoncée par l'administration TVA : pas de pénalités automatiques pour les entreprises pouvant démontrer une préparation rapide et raisonnable. **Cette tolérance est terminée depuis le 31/3/2026** — les sanctions sont désormais appliquées au cas par cas.

## Impact comptable

L'**écriture comptable elle-même est inchangée** — la mécanique débit/crédit reste celle décrite dans `ecritures-courantes.md`. Ce qui change :

### Côté pièces justificatives

- La **pièce probante** à conserver n'est plus le PDF mais le **XML Peppol** (ou éventuellement sa représentation lisible humaine générée par le logiciel)
- Durée de conservation : **10 ans** (art. 60 CTVA depuis loi du 17/3/2019)
- L'authenticité et l'intégrité sont garanties par Peppol (signature, traçabilité du réseau)

### Côté flux

- Une **facture reçue** arrive directement dans le logiciel comptable, parsée automatiquement → possibilité d'imputation pré-remplie
- Une **facture émise** est envoyée instantanément au destinataire via Peppol, qui doit l'avoir reçue avant qu'elle soit considérée comme « émise » fiscalement
- Délai d'émission : la règle des 15 jours du mois suivant la prestation reste

### Côté date d'émission

La date d'émission fiscale est celle de la **transmission via Peppol** (acceptée par le point d'accès du destinataire), pas celle de la création du XML. À vérifier avec l'éditeur du logiciel comptable comment cette horodatation est gérée.

## Mentions obligatoires sur la facture Peppol

Les **mentions obligatoires belges** (numéro de facture, date, identification émetteur/destinataire, n° TVA, description, base imposable, taux TVA, TVA, total TVAC) restent les mêmes que pour une facture papier. Le format XML les structure dans des balises dédiées.

Spécificités Peppol BIS 3.0 :
- **Identifiant unique de facture** dans le réseau
- **Identifiant Peppol** du destinataire (ex: `0208:0123456789`)
- **Codes UNTDID** pour les types d'unités, codes pays, codes taxes
- **Référence à la commande** ou au bon de livraison si applicable

## Sanctions

Depuis fin de la période de tolérance, l'administration peut sanctionner les manquements selon le barème TVA (art. 70 CTVA) : **amendes administratives de 50 € à 5 000 € par infraction** selon la gravité, la récidive et la coopération. Il s'agit d'une appréciation au cas par cas, pas d'un automatisme.

Les conséquences possibles pour le destinataire qui accepterait régulièrement des factures non conformes (PDF au lieu d'XML structuré) peuvent inclure des difficultés à justifier la déduction TVA en cas de contrôle, mais **il n'y a pas de refus automatique et systématique de déduction** prévu par les textes ; c'est l'administration qui apprécie dans le cadre de son pouvoir de contrôle. Pour l'émetteur, les amendes s'appliquent par facture non conforme.

En pratique, à mai 2026, l'administration TVA privilégie l'accompagnement et la régularisation rapide plutôt que la sanction sèche, mais le risque est réel pour les retards prolongés ou la mauvaise foi.

## Formats de fichiers

- **.docx / .pdf** : restent valides pour les autres usages (rapports, contrats, factures B2C), mais **pas** pour les factures B2B domestiques entre assujettis
- **.xlsx** : peut servir d'export comptable intermédiaire que le logiciel transforme ensuite en XML Peppol
- Produire ces formats lorsqu'un outil adéquat est disponible dans l'environnement ; sinon, fournir le contenu en Markdown

## Roadmap après 2026

- **2028** : introduction prévue de l'obligation d'**e-Reporting** vers l'administration TVA (transmission des données de facturation en quasi-temps réel)
- **À moyen terme** : intégration avec le **ViDA** européen (VAT in the Digital Age, paquet de réformes UE)

## Sources

- Loi du 6 février 2024 (Moniteur belge)
- Site officiel : `efacture.belgium.be`
- SPF BOSA : `bosa.belgium.be` (autorité Peppol)
- SPF Finances : `finances.belgium.be/fr/entreprises/tva/declaration/efacturation`
- Wiki Peppol BIS 3.0 : `docs.peppol.eu`

## Quand renvoyer vers un professionnel

- Choix du point d'accès Peppol et intégration avec le logiciel comptable existant
- Cas de factures complexes (auto-facturation, factures de regroupement, notes de crédit liées)
- Gestion des factures transfrontalières (régime distinct, e-Reporting à venir)
- Mise en conformité d'un ERP métier non standard

Pour les écritures comptables courantes une fois Peppol mis en place, les règles de comptabilisation décrites dans `ecritures-courantes.md` restent applicables normalement (la mécanique débit/crédit est inchangée).
