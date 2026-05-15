# PCMN / MAR — Plan Comptable Minimum Normalisé / Minimum Algemeen Rekeningenstelsel

Structure officielle du plan comptable belge, organisée en 7 classes. Identique en français (PCMN) et en néerlandais (MAR — Minimum Algemeen Rekeningenstelsel). Cette référence donne les comptes les plus courants à 3-4 chiffres ; pour les détails fins, consulter l'AR du 12 septembre 1983 ou la CNC.

## Logique d'ensemble

- **Classes 1 à 5** : comptes de bilan / balansrekeningen
  - 1 : Capitaux propres, provisions, dettes > 1 an / Eigen vermogen, voorzieningen, schulden op meer dan één jaar
  - 2 : Frais d'établissement, actifs immobilisés, créances > 1 an / Oprichtingskosten, vaste activa, vorderingen op meer dan één jaar
  - 3 : Stocks et commandes en cours / Voorraden en bestellingen in uitvoering
  - 4 : Créances et dettes à 1 an au plus / Vorderingen en schulden op ten hoogste één jaar
  - 5 : Placements de trésorerie et valeurs disponibles / Geldbeleggingen en liquide middelen
- **Classes 6 et 7** : comptes de résultats / resultatenrekeningen
  - 6 : Charges / Kosten
  - 7 : Produits / Opbrengsten

Logique mnémotechnique : classes 1-2-3-4-5 suivent le bilan du long terme au court terme ; 6 et 7 sont les flux de l'exercice.

## Classe 1 — Capitaux propres, provisions, dettes > 1 an / Eigen vermogen, voorzieningen, schulden > 1 jaar

### 10 Capital / Inbreng
- **100** Capital souscrit / Geplaatst kapitaal
- **101** Capital non appelé (–) / Niet-opgevraagd kapitaal (–)

Depuis le CSA (2019), la notion de capital a été remplacée par celle d'**apport** pour les SRL/BV (la SA conserve le capital). Le compte 10 s'appelle désormais « Apports » pour les SRL.

### 11 Primes d'émission / Uitgiftepremies
Différence entre la valeur d'émission des parts et leur valeur nominale (ou pair comptable).

### 12 Plus-values de réévaluation / Herwaarderingsmeerwaarden
- **120** Plus-values de réévaluation sur immo. incorporelles
- **121** Plus-values de réévaluation sur immo. corporelles
- **122** Plus-values de réévaluation sur immo. financières

### 13 Réserves / Reserves
- **130** Réserve légale / Wettelijke reserve (obligatoire jusqu'à 10 % du capital, dotation 5 % du bénéfice)
- **131** Réserves indisponibles / Onbeschikbare reserves
  - 1310 Réserve pour actions propres
  - 1311 Autres réserves indisponibles
- **132** Réserve de liquidation / Liquidatiereserve (PME — voir `independants.md` ; taux/délais dans le bloc SOT de `SKILL.md`)
- **133** Réserves disponibles / Beschikbare reserves

> ⚠️ **Ne pas confondre numéro de compte PCMN et code BNB.** Le compte PCMN **132** est la « réserve de liquidation » ; or, dans le schéma de dépôt BNB (voir `bilan-template.md`), le **code BNB 132** désigne les « réserves immunisées ». Ce sont deux systèmes de numérotation distincts — toujours préciser si l'on parle d'un compte PCMN ou d'un code BNB.

### 14 Bénéfice (perte) reporté(e) / Overgedragen winst (verlies)
Solde reporté des exercices précédents non encore affecté.

### 15 Subsides en capital / Kapitaalsubsidies
Pour les subsides liés à l'acquisition d'immobilisations. Étalé en compte 753 sur la durée d'amortissement de l'immo financée.

### 16 Provisions et impôts différés / Voorzieningen en uitgestelde belastingen
- **160** Provisions pour pensions et obligations similaires / Voorzieningen voor pensioenen
- **161** Provisions pour charges fiscales / Voorzieningen voor belastingen
- **162** Provisions pour grosses réparations et gros entretiens / Voorzieningen voor grote herstellings- en onderhoudswerken
- **163** Provisions pour risques inhérents à l'exécution de marchés / Voorzieningen voor risico's eigen aan de uitvoering van opdrachten
- **164** Provisions pour autres risques et charges — litiges / Voorzieningen voor procesrisico's
- **165** Provisions pour autres risques et charges / Andere voorzieningen
- **168** Impôts différés / Uitgestelde belastingen

### 17 Dettes à plus d'un an / Schulden op meer dan één jaar
- **170** Emprunts subordonnés / Achtergestelde leningen
  - 1700 Convertibles en parts
  - 1701 Non convertibles
- **171** Emprunts obligataires non subordonnés / Niet-achtergestelde obligatieleningen
- **172** Dettes de location-financement / Leasingschulden
- **173** Établissements de crédit / Kredietinstellingen
- **174** Autres emprunts / Overige leningen (inclut CCA si > 1 an)
- **175** Dettes commerciales à plus d'un an / Handelsschulden > 1 jaar
- **176** Acomptes reçus sur commandes / Ontvangen vooruitbetalingen op bestellingen
- **178** Cautionnements reçus en numéraire / Ontvangen borgtochten in contanten
- **179** Autres dettes / Diverse schulden

## Classe 2 — Actifs immobilisés / Vaste activa

### 20 Frais d'établissement / Oprichtingskosten
Spécificité belge — peuvent être activés et amortis sur 5 ans max :
- **200** Frais de constitution / Kosten van oprichting
- **201** Frais d'émission d'emprunts / Kosten bij uitgifte van leningen
- **202** Autres frais d'établissement / Andere oprichtingskosten
- **204** Frais de restructuration / Herstructureringskosten

### 21 Immobilisations incorporelles / Immateriële vaste activa
- **210** Frais de recherche et de développement / Kosten van onderzoek en ontwikkeling
- **211** Concessions, brevets, licences, marques / Concessies, octrooien, licenties, merken
- **212** Goodwill / Goodwill
- **213** Acomptes versés / Vooruitbetalingen

Amortissement : 5-10 ans selon nature.

### 22 Terrains et constructions / Terreinen en gebouwen
- **220** Terrains / Terreinen (NON amortissables)
- **221** Constructions / Gebouwen
- **222** Terrains bâtis / Bebouwde terreinen
- **223** Autres droits réels sur immeubles / Andere zakelijke rechten op onroerende goederen
- **229** Amortissements actés / Geboekte afschrijvingen (en déduction de 221/222)

### 23 Installations, machines et outillage / Installaties, machines en uitrusting
- **230** Installations, machines et outillage / Installaties, machines en uitrusting
- **239** Amortissements actés

### 24 Mobilier et matériel roulant / Meubilair en rollend materieel
- **240** Mobilier et matériel de bureau (incl. matériel informatique) / Meubilair en informaticamateriaal
- **241** Matériel roulant / Rollend materieel (voitures, camions)
- **249** Amortissements actés

> **Convention amortissements actés.** Le poste « Amortissements actés » à 3 chiffres (229, 239, **249**, 259, 2009 pour les frais d'établissement) est l'agrégat. Dans les écritures, on l'éclate par sous-classe d'actif amorti : **2409** (sur 240, mobilier/matériel informatique), **2419** (sur 241, matériel roulant), etc. — soit le n° du compte d'actif + « 9 ». `ecritures-courantes.md` utilise ces sous-comptes 2XX9.

### 25 Immobilisations détenues en location-financement / Vaste activa in leasing
Crédit-bail / leasing financier, à distinguer de la location simple.
- **250** Terrains et constructions en leasing
- **251** Installations, machines et outillage en leasing
- **252** Mobilier et matériel roulant en leasing
- **259** Amortissements actés

### 26 Autres immobilisations corporelles / Overige materiële vaste activa
- Œuvres d'art, autres biens non couverts par 22-25.

### 27 Immobilisations en cours et acomptes versés / Vaste activa in aanbouw en vooruitbetalingen
Pour les immo non encore mises en service. Transférées vers 22-26 à la mise en service.

### 28 Immobilisations financières / Financiële vaste activa
- **280** Participations dans des entreprises liées / Deelnemingen in verbonden ondernemingen
- **281** Créances sur des entreprises liées / Vorderingen op verbonden ondernemingen
- **282** Participations dans des entreprises avec lien de participation / Deelnemingen in ondernemingen waarmee een deelnemingsverhouding bestaat
- **283** Créances sur des entreprises avec lien de participation
- **284** Autres actions et parts / Overige aandelen en deelnemingen
- **285** Autres créances / Overige vorderingen
- **288** Cautionnements versés en numéraire / Betaalde borgtochten in contanten
- **289** Réductions de valeur actées (–)

### 29 Créances à plus d'un an / Vorderingen op meer dan één jaar
- **290** Créances commerciales / Handelsvorderingen
- **291** Autres créances / Overige vorderingen

## Classe 3 — Stocks et commandes en cours / Voorraden en bestellingen in uitvoering

### 30 Approvisionnements — matières premières / Grondstoffen
### 31 Approvisionnements — fournitures / Hulpstoffen
### 32 En-cours de fabrication / Goederen in bewerking
### 33 Produits finis / Gereed product
### 34 Marchandises / Handelsgoederen
Le compte le plus utilisé pour les sociétés de négoce.
### 35 Immeubles destinés à la vente / Onroerende goederen bestemd voor verkoop
### 36 Acomptes versés sur stocks / Vooruitbetalingen op aankopen voor de voorraad
### 37 Commandes en cours d'exécution / Bestellingen in uitvoering
Pour les sociétés de services en mode projet.

Sous-comptes de **réduction de valeur** : 3X9 pour chaque sous-classe.

## Classe 4 — Créances et dettes à 1 an au plus / Vorderingen en schulden op ten hoogste één jaar

### 40 Créances commerciales / Handelsvorderingen
- **400** Clients / Klanten
- **401** Effets à recevoir / Te ontvangen wissels
- **404** Produits à recevoir — commerciaux / Verkregen opbrengsten (factures de vente à émettre à la clôture)
- **406** Acomptes versés / Vooruitbetaalde bedragen
- **407** Créances douteuses / Dubieuze debiteuren (transfert depuis 400 quand client est en difficulté)
- **409** Réductions de valeur actées (–) / Geboekte waardeverminderingen

### 41 Autres créances / Overige vorderingen
- **411** TVA à récupérer / Aftrekbare BTW
- **412** Impôts et précomptes à récupérer / Terug te vorderen belastingen
- **414** Produits à recevoir — autres (non commerciaux) / Andere verkregen opbrengsten
- **416** Créances diverses / Diverse vorderingen
- **418** Cautionnements versés en numéraire / Betaalde borgtochten
- **419** Réductions de valeur actées (–)

### 42 Dettes à plus d'un an échéant dans l'année / Schulden op meer dan één jaar die binnen het jaar vervallen
Reclassement annuel des dettes long terme dont l'échéance arrive à moins d'un an.

### 43 Dettes financières / Financiële schulden
- **430** Établissements de crédit — emprunts en compte / Kredietinstellingen — leningen op rekening
- **431** Établissements de crédit — promesses / Promessen
- **432** Établissements de crédit — créditeurs en effets / Crediteuren in wisselbrieven
- **433** Établissements de crédit — autres dettes / Andere schulden
- **439** Autres emprunts / Overige leningen

### 44 Dettes commerciales / Handelsschulden
- **440** Fournisseurs / Leveranciers
- **441** Effets à payer / Te betalen wissels
- **444** Factures à recevoir / Te ontvangen facturen (charges à la clôture sans facture)
- **446** Acomptes reçus sur commandes / Ontvangen vooruitbetalingen

### 45 Dettes fiscales, salariales et sociales / Fiscale, loon- en sociale schulden
- **450** Dettes fiscales estimées / Geraamde belastingschulden (provision ISOC)
- **451** TVA à payer / Verschuldigde BTW
- **4510** Compte de la TVA due 21 %
- **4511** Compte de la TVA due 6 %
- **4512** Compte de la TVA due 12 %
- **4567** TVA à régler à l'Administration (solde net période TVA)
- **452** Impôts et taxes à payer / Te betalen belastingen en taksen
- **453** Précompte professionnel / Bedrijfsvoorheffing
- **454** ONSS / RSZ
- **455** Rémunérations à payer / Te betalen bezoldigingen
- **456** Pécules de vacances / Vakantiegeld
- **459** Autres dettes sociales / Overige sociale schulden

### 46 Acomptes reçus sur commandes / Ontvangen vooruitbetalingen op bestellingen

### 47 Dettes découlant de l'affectation du résultat / Schulden uit bestemming van het resultaat
- **470** Coupons à payer / Te betalen coupons
- **471** Dividendes et tantièmes des exercices antérieurs / Dividenden en tantièmes van voorgaande boekjaren
- **472** Précompte mobilier / Roerende voorheffing
- **473** Bénéfice de l'exercice à distribuer / Te bestemmen winst

### 48 Dettes diverses / Diverse schulden
- **480** Cautionnements reçus / Ontvangen borgtochten
- **489** Autres dettes diverses / Overige diverse schulden (souvent utilisé pour CCA à court terme)

### 49 Comptes de régularisation et d'attente / Overlopende rekeningen en wachtrekeningen
- **490** Charges à reporter (ACTIF) / Over te dragen kosten (ACTIVA)
- **491** Produits acquis (ACTIF) / Verkregen opbrengsten (ACTIVA)
- **492** Charges à imputer (PASSIF) / Toe te rekenen kosten (PASSIVA)
- **493** Produits à reporter (PASSIF) / Over te dragen opbrengsten (PASSIVA)
- **499** Comptes d'attente / Wachtrekeningen (à solder avant clôture)

## Classe 5 — Placements de trésorerie et valeurs disponibles / Geldbeleggingen en liquide middelen

### 50 Actions propres / Eigen aandelen
### 51 Actions et parts / Aandelen en deelnemingen
### 52 Titres à revenu fixe / Vastrentende effecten
### 53 Dépôts à terme / Termijndeposito's
### 54 Valeurs échues à l'encaissement / Vervallen waarden ter incasso
### 55 Établissements de crédit / Kredietinstellingen (comptes bancaires)
- **5500** BNP Paribas Fortis compte principal
- **5501** ING compte épargne
- (numérotation libre par banque)
### 56 Office des chèques postaux (historique, plus utilisé)
### 57 Caisses / Kassen
### 58 Virements internes / Interne overboekingen (compte pivot pour transferts banque-banque ou banque-caisse)

## Classe 6 — Charges / Kosten

### 60 Approvisionnements et marchandises / Handelsgoederen, grond- en hulpstoffen
- **600** Achats de matières premières / Aankopen van grondstoffen
- **601** Achats de fournitures / Aankopen van hulpstoffen
- **602** Achats de services, travaux et études / Aankopen van diensten, werk en studies
- **604** Achats de marchandises / Aankopen van handelsgoederen
- **605** Achats d'immeubles destinés à la vente
- **608** Remises, ristournes et rabais obtenus (–) / Toegestane kortingen
- **609** Variations de stocks (+ ou –) / Voorraadwijzigingen

### 61 Services et biens divers / Diensten en diverse goederen
Compte très dense pour une PME — typiquement la moitié des charges.
- **610** Loyers et charges locatives / Huur en bijbehorende kosten
- **611** Entretien et réparation / Onderhoud en herstellingen
- **612** Fournitures et services divers
  - 6120 Eau / Water
  - 6121 Gaz / Gas
  - 6122 Électricité / Elektriciteit
  - 6123 Combustibles / Brandstoffen
  - 6124 Fournitures de bureau / Kantoorbenodigdheden
- **613** Rémunérations de tiers / Vergoedingen aan derden
  - 6130 Honoraires comptable / Boekhoudkosten
  - 6131 Frais de restaurant / Restaurantkosten
  - 6132 Frais de réception / Receptiekosten
  - 6133 Cadeaux d'affaires / Relatiegeschenken
- **614** Assurances non liées au personnel / Verzekeringen niet personeelsverbonden
- **615** Transports et frais de déplacement / Vervoer en reiskosten
  - 6150 Carburants véhicules / Brandstoffen voertuigen
  - 6151 Entretien et réparation véhicules / Onderhoud voertuigen
  - 6152 Assurance véhicules
  - 6155 Indemnités kilométriques / Kilometervergoedingen
  - 6156 Remboursement frais propres employeur / Terugbetaling eigen kosten werkgever
- **616** Personnel intérimaire / Uitzendkrachten
- **617** Personnel mis à disposition / Ter beschikking gesteld personeel
- **618** Rémunérations administrateurs / Bezoldigingen bestuurders
  - 6181 Rémunération mensuelle dirigeant SRL
  - 6182 Tantièmes
- **619** Autres services et biens divers / Andere diensten en diverse goederen
  - 6190 Frais bancaires / Bankkosten
  - 6191 Téléphone et internet / Telefoon en internet
  - 6192 Marketing et publicité / Marketing en reclame

### 62 Rémunérations, charges sociales et pensions / Bezoldigingen, sociale lasten en pensioenen
- **620** Rémunérations brutes / Brutobezoldigingen
- **621** Cotisations patronales ONSS / Patronale RSZ-bijdragen
- **622** Primes d'assurance pension / Pensioenpremies (EIP, groupe)
- **623** Autres frais de personnel / Andere personeelskosten
  - 6230 Chèques-repas part patronale / Maaltijdcheques werkgeversbijdrage
  - 6231 Eco-chèques / Ecocheques
  - 6232 Médecine du travail / Arbeidsgeneeskunde
- **624** Pensions de retraite et de survie / Rust- en overlevingspensioenen

### 63 Amortissements, réductions de valeur et provisions / Afschrijvingen, waardeverminderingen en voorzieningen
- **6300** Dotation aux amortissements sur frais d'établissement
- **6301** Dotation aux amortissements sur immo. incorporelles
- **6302** Dotation aux amortissements sur immo. corporelles
- **631** Réductions de valeur sur stocks / Waardeverminderingen op voorraden
- **633** Réductions de valeur sur commandes en cours / Op bestellingen in uitvoering
- **634** Réductions de valeur sur créances commerciales / Op handelsvorderingen
- **635** Provisions pour pensions / Voorzieningen voor pensioenen
- **636** Provisions pour grosses réparations
- **637** Provisions pour autres risques et charges

### 64 Autres charges d'exploitation / Andere bedrijfskosten
- **640** Charges fiscales d'exploitation / Bedrijfsbelastingen
  - 6401 Précompte immobilier / Onroerende voorheffing
  - 6404 Taxe de circulation / Verkeersbelasting
- **641** Moins-values sur réalisation courante d'immo / Minderwaarden op courante realisatie van vaste activa
- **642** Moins-values sur réalisation de créances / Minderwaarden op realisatie van vorderingen
- **643** Pertes diverses d'exploitation

### 65 Charges financières / Financiële kosten
- **650** Charges d'intérêts / Rentelasten
- **651** Réductions de valeur sur actifs circulants autres que stocks et créances
- **652** Moins-values sur réalisation d'actifs circulants
- **653** Escomptes accordés / Toegestane disconto
- **654** Différences de change / Wisselresultaten
- **655** Écarts de conversion des devises / Verschillen uit omzetting van vreemde valuta
- **656** Frais de débit et autres frais financiers / Debetinteresten en andere financiële kosten

### 66 Charges non récurrentes / Niet-recurrente kosten
(Remplace l'ancien « exceptionnel » depuis 2015.)
- **660** Amortissements et réductions de valeur exceptionnels
- **661** Réductions de valeur sur immo. financières
- **663** Moins-values sur réalisation d'actifs immobilisés
- **664** Charges non récurrentes diverses
- **669** Affectation au transfert aux réserves immunisées

### 67 Impôts sur le résultat / Belastingen op het resultaat
- **670** Impôt belge sur le résultat de l'exercice
- **671** Régularisations d'impôts dus / Regularisering verschuldigde belastingen
- **672** Cotisation distincte / Afzonderlijke aanslag
- **673** Impôts étrangers / Buitenlandse belastingen

## Classe 7 — Produits / Opbrengsten

### 70 Chiffre d'affaires / Omzet
- **700** Ventes / Verkopen
- **704** Réductions sur ventes (–) / Verkoopkortingen
- **705** Prestations de services / Dienstprestaties
- **706** Vente de matières premières et de matières secondaires
- **707** Travaux en cours d'exécution
- **708** Remises, ristournes et rabais accordés (–) / Toegestane kortingen op verkopen

### 71 Variations des stocks et commandes en cours / Voorraadwijzigingen
(+ ou – selon que les stocks augmentent ou diminuent)

### 72 Production immobilisée / Geactiveerde productie
Pour les sociétés qui produisent en interne des immobilisations (logiciel développé en interne, par ex.).

### 73 Cotisations, dons, legs et subsides
**(spécifique ASBL — voir `asbl-vzw.md`)**
- **730** Cotisations / Lidgelden
- **731** Dons et legs / Schenkingen en legaten
- **732** Subsides d'exploitation / Werkingssubsidies

### 74 Autres produits d'exploitation / Andere bedrijfsopbrengsten
- **740** Subsides d'exploitation et montants compensatoires / Bedrijfssubsidies
- **741** Plus-values sur réalisation courante d'immo. corporelles
- **743** Récupérations de frais et indemnités / Recuperatie van kosten en vergoedingen
- **744** Récupération de frais voiture / Bedrijfswagen
- **746** Diverses récupérations / Diverse recuperaties

### 75 Produits financiers / Financiële opbrengsten
- **750** Produits des immobilisations financières / Opbrengsten van financiële vaste activa
- **751** Produits des actifs circulants / Opbrengsten van vlottende activa
- **752** Plus-values sur réalisation d'actifs circulants
- **753** Subsides en capital portés au résultat / Kapitaalsubsidies overgeboekt naar resultaat
- **754** Différences de change positives / Positieve wisselresultaten
- **756** Escomptes obtenus / Verkregen disconto

### 76 Produits non récurrents / Niet-recurrente opbrengsten
- **760** Reprise d'amortissements et de réductions de valeur
- **761** Reprise de réductions de valeur sur immo. financières
- **763** Plus-values sur réalisation d'actifs immobilisés
- **764** Autres produits non récurrents
- **769** Prélèvement sur réserves immunisées

### 77 Régularisations d'impôts / Regularisering belastingen
- **770** Régularisations d'impôts dus
- **771** Reprise de provisions fiscales

## Comptes spéciaux à connaître / Bijzondere rekeningen

### 89 Bilan d'ouverture / de clôture / Openings- en afsluitingsbalans
- **890** Bilan de réouverture — actif / Heropeningsbalans — activa
- **891** Bilan de réouverture — passif / Heropeningsbalans — passiva
- **892** Bilan de clôture — actif
- **893** Bilan de clôture — passif

Utilisés uniquement lors des écritures de réouverture et de clôture annuelles.

### Comptes d'attente (499) / Wachtrekeningen

Pour les opérations dont l'imputation définitive est temporairement incertaine. **DOIVENT être soldés avant la clôture** — sinon refus du bilan.

## Convention de notation

Le PCMN définit les comptes au minimum à 3 chiffres. Les entreprises peuvent les détailler à 4, 5 ou 6 chiffres selon leurs besoins (ex: 400000 Clients, 400001 Client Acme SA, 400002 Client Beta SRL). Dans les écritures, utiliser 3 chiffres par défaut sauf si la précision a une valeur informative (typiquement pour distinguer TVA 21 % vs 6 %, ou différents types de charges 612).

## Codes BNB pour le dépôt

Pour le dépôt à la BNB, chaque rubrique du bilan officiel a un **code BNB à 2-3 chiffres** distinct des codes PCMN. Voir `bilan-template.md` pour la table de correspondance complète.

Exemples : code BNB **10/15** = total capitaux propres (correspond aux comptes 10 à 15 du PCMN), code **20/28** = total actifs immobilisés.
