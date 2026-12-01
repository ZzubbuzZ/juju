# Questions à relever à bord

La liste à emporter lors de la prochaine visite.

**Pour répondre**, écrire la réponse juste sous la question, en retrait, précédée de `→` :

```
- **Q21** Disjoncteur du guindeau : cabine de proue ou cabine de poupe ? …
  → 12/10 : cabine de poupe, fixé sous l'ouverture. Calibre 80 A. Photo : disj-guindeau.jpg
```

Une réponse partielle ou un « je ne sais pas » est utile aussi. Les photos vont dans `photos/`. Ensuite, demander à Claude d'« intégrer les réponses » : les données, les schémas et cette liste sont mis à jour, et les questions traitées passent dans « Réponses ».

Format d'une question (lu par `outils/verifier.py`) : `- **Qn** texte`.

## Ouvertes

### Câblage existant

- **Q42** Boîtier de distribution 230 V du cabinet de toilette : quatre disjoncteurs Legrand DNX3, numérotés 1 à 4 : C10, C10, C16, C16 (photo Boitier-230v-cabinet-toilette.jpg). Quel circuit sur chacun ? Le relevé connaît l'éclairage (10 A), les prises tribord et les prises bâbord (16 A) : que protège le second 10 A, ou est-il libre ?
  → 01/10 : à vérifier lors d'une visite.
  → 12/10 : les deux disjoncteurs de 10 A sont utilisés ; le circuit du second n'a pas été vérifié. Il ne peut donc pas alimenter la prise dédiée du ballon (Q56). Reste à relever : ce que protège le second 10 A (une partie de l'éclairage 230 V, Q60 ?) et la position de chaque circuit sur l'étiquette.
  → 12/10 : hypothèses de l'utilisateur, à vérifier à bord : (1) l'éclairage 230 V, tout à LED, est réparti sur les deux C10 ; (2) la prise du frigo (EPS 100) est sur un des C10, et non sur le C16 des prises tribord comme le suppose le relevé. Pour chaque C10, relever les câbles qui en partent (section, nombre) et où ils vont. Bilan dans commun/dimensionnement.md (« Les deux C10 du boîtier tribord ») : dans les deux cas, un seul C10 suffit (moins de 1 A), et l'autre peut être libéré pour le ballon.
  → 12/10 : un seul câble de 1,5 mm² part de chacun des deux C10. Reste à suivre ces deux câbles : quels luminaires (ou quelle prise) chacun alimente, et comment il se ramifie (boîtes de dérivation, raccordement de luminaire à luminaire).
  → 12/10 : décision de l'utilisateur, les deux câbles seront regroupés sur un seul C10, et l'autre alimentera le ballon par un câble neuf et une boîte de dérivation (B-H1). Suivre les deux câbles avant le regroupement reste utile au relevé.
  → 15/10 : hypothèse de l'utilisateur, à vérifier à bord : le C10 n°1 (à gauche) alimente l'éclairage tribord, le C10 n°2 (à droite) l'éclairage bâbord. Notée en « estimé » dans le relevé (folio 3).
- **Q65** Faisceau du tableau moteur (réponse à Q1 du 13/10) : section et couleur de wire206 (+ démarreur → porte-fusible de 30 A) et de wire207 (porte-fusible → tableau moteur) ; emplacement du porte-fusible et type de fusible ; d'où vient la masse du tableau.
- **Q62** Trajet et longueur de wire003 (− batterie moteur, coffre de cockpit tribord → − batterie de servitude, cabine de poupe). Le 11/10, wire003 a été relevé entre les deux bornes −, et non jusqu'au coupe-circuit des négatifs : la longueur de 2 m notée jusque-là correspondait à l'ancien trajet supposé.
  → 11/10 : wire003 part de la batterie moteur, traverse le compartiment moteur, puis passe la cloison de la cabine arrière jusqu'à la batterie de servitude. Reste à mesurer la longueur.
- **Q12** Longueurs réelles des fils du tableau de servitude, circuit par circuit.
  → 27/09 : pas d'information pour l'instant. À mesurer lors d'un démontage du tableau.
- **Q58** Isolant des câbles existants : température inscrite sur la gaine (60, 70, 90 ou 105 °C, ou référence du câble) de wire400 et wire308 (6 mm², alimentation des deux tableaux) et de wire001 et wire008 (35 mm², câbles des batteries). Le courant admissible en dépend : environ 40 A en 6 mm² pour un isolant à 60 °C, 70 A à 105 °C ; environ 140 A en 35 mm² à 60 °C, 210 A à 105 °C. Conditionne les calibres retenus : fusible de 50 A sur wire400 (A-H2), 300 A sur wire008 (E-H1), 400 A sur wire001 (A-H2).
- **Q74** Jauge à gasoil (relevé du 20/11, en bas des folios 1 et 4 ; modèle, tension et standard de la sonde réglés le 23/11) : emplacement de la jauge, du poussoir, du porte-fusible, des Wago et de la sonde (zones du plan d'implantation) ; borne du tableau Scheiber d'où part wire326 (+ d'alimentation avant les fusibles, node309 ?).
  → 23/11 (partie) : Osculati 27.321.00, pour sonde 0-190 Ω, alimentation 12/24 V (étiquette). L'indication paraît juste : la sonde est du même standard. Restent les emplacements et la borne du Scheiber.
- **Q75** Jauge à gasoil : section des fils marron wire326 à wire329 et des fils de la jauge (wire330, wire331, wire332, wire336) ; couleur et section de wire333 (Wago de masse → borne côté charges du coupe-circuit des négatifs) ; le conducteur vert-jaune du câble R2V 3G1,5 mm² de la sonde est-il raccordé, et à quoi ? Longueur de ce câble.
- **Q77** Tableau moteur (folio 4b, dessiné le 23/11 d'après le manuel d'atelier Yanmar, schéma 1-22 p. 10-3 : tableau de type B, moteurs 3GMD(F) à partir du n° E/02710 ; voyant « rubber seal » présent, non raccordé, réglé le 24/11) : numéro de série du moteur (plaque), pour confirmer que ce schéma s'applique ; présence au tableau du compte-tours, de son interrupteur d'éclairage, des voyants de charge, de température d'eau et de pression d'huile, et de l'alarme sonore ; repères des bornes du contacteur à clé ; couleur et section des fils du faisceau aux bornes S du démarreur (wire219), L et R de l'alternateur (wire220, wire221), au thermocontact (wire222), au pressostat (wire223), au capteur de compte-tours (wire225, wire226) et à la masse (wire224) ; emplacement des connecteurs du faisceau et de sa rallonge.
- **Q76** Horamètre GH-521S (relevé du 20/11, folio 4b de la cible) : emplacement ; borne du tableau moteur d'où part le + après contact (node224 : contacteur à clé, voyant de charge ?) ; couleur et section de wire217 ; section de wire218 et point exact où il est pris sur la masse moteur. Ce + après contact intéresse aussi la commande du chargeur DC/DC (Q48).

### Équipements

- **Q8** Autoradio : le fil de mémoire permanente est-il présent, et branché sur un + permanent ?
  → 27/09 : sans doute présent, branchement à vérifier.
- **Q60** Éclairage 230 V : six luminaires relevés le 12/10 (spots à LED GU10 dans la cabine de poupe, à la table à carte, dans la cabine de proue et dans le cabinet de toilette ; plafonniers barrettes à deux spots dans le carré et dans la cuisine). Lequel est le plafonnier métallique à terre raccordée relevé le 30/09 ? Les autres luminaires sont-ils métalliques, et leur terre est-elle raccordée ? Sont-ils tous sur le disjoncteur éclairage (C10) du boîtier tribord, ou certains sur le second C10, utilisé lui aussi (Q42) ? Les luminaires bâbord passent-ils par la boîte de dérivation de la table à carte ?
  → 13/10 : correction : le « plafonnier 230 V métallique » relevé le 30/09 était une erreur ; c'est la réglette du carré. Les boîtes de dérivation ne servent qu'aux prises : l'éclairage part directement des C10. Reste à relever : réglette et spots métalliques ou non, et leur terre raccordée ou non ; répartition entre les deux C10 (Q42).
- **Q11** Radar : marque, modèle et point d'alimentation. Le sondeur est-il celui intégré au GPSMAP xsv ?
  → 27/09 : pas d'information.

### Pour les études B (chauffe-eau) et C (solaire)

- **Q57** Entrée 12 V du ballon (B-H3, retenue le 08/10) : trajet et longueur du câble 6 mm² entre la platine des coupe-circuits (contremarche de la descente) et le ballon, dans le cabinet de toilette ; cloisons à traverser. Place pour le relais de 30 A près du ballon, et pour l'interrupteur à voyant près du panneau de commande.
  → 12/10 : le ballon est sous la table à carte. Le câble 12 V fait donc le même trajet que wire400 (platine des coupe-circuits → tableau de la table à carte, 3 m relevés) : 3 m estimés, à mesurer. Où passe wire400, et reste-t-il de la place dans son passage pour un câble de 6 mm² aller et retour ?
  → 13/10 : le câble longe le bord bâbord jusqu'aux coffres de la cabine de poupe, les traverse jusqu'à la batterie de servitude, puis remonte au disjoncteur 12 V du ballon, placé à côté du disjoncteur du guindeau (sous l'ouverture d'accès aux coupe-circuits). Reste à mesurer la longueur.

### Pour l'étude E (batterie de servitude)

- **Q68** Batterie Humsienk 12 V 200 Ah Plus : que donnent la notice livrée et l'application Bluetooth pour la tension de floating (ou de maintien) recommandée, la tension de coupure du BMS en surcharge (par cellule et pour la batterie) et sa tension de rétablissement, la tension de coupure en décharge, et le seuil d'équilibrage des cellules ? Sert à confirmer le profil de charge du Blue Smart et les alarmes du SmartShunt (documentation-technique/reglages-charge-et-shunt.md).
  → 16/10 : la notice papier donne une tension de charge de 14,6 V ± 0,2 V, la fiche en ligne 14,4 V ± 0,2 V ; rien d'autre sur le floating ni sur les seuils du BMS. Reste à les lire dans l'application Bluetooth du BMS.

### Pour le livret de bord

- **Q66** Lutte contre le feu : combien d'extincteurs à bord, de quel type (poudre, CO2, eau, mousse), de quelle capacité, où sont-ils fixés, et quelle est leur date de contrôle ? Y a-t-il une couverture anti-feu, et où ? Sert à la fiche « Odeur de brûlé, fumée » du livret.
- **Q70** Démarrage du moteur, tel qu'il se pratique à bord : où est le tableau moteur (clé, voyants, alarme) ? Y a-t-il un préchauffage ou un levier de décompression, et où ? Position de la manette des gaz au lancement ; voyants qui doivent s'éteindre une fois le moteur parti ; arrêt par la clé ou par une tirette ? Vanne d'eau de mer à ouvrir avant ? Sert à la fiche 2.3 du livret.
  → 17/10 : le tableau moteur est sur la contremarche de la descente, à gauche de la platine des coupe-circuits. Démarrage : vannes d'eau et de gasoil ouvertes ; coupe-circuits des négatifs et moteur fermés ; étouffoir (tirette marquée d'un S rouge) poussé à fond ; clé dans le commutateur, tourner dans le sens horaire jusqu'au buzzer ; enfoncer le poussoir de démarrage jusqu'au démarrage, moins de 10 secondes. (23/11 : pas de poussoir, le démarrage est sur la clé, position START avec rappel sur ON.) Reste à relever : où sont les vannes d'eau de mer et de gasoil ; le buzzer s'arrête-t-il une fois le moteur parti, et quels voyants restent allumés ; position de la manette des gaz au lancement ; arrêt du moteur (tirer l'étouffoir, puis clé ?) ; préchauffage éventuel.
- **Q73** Matériel de secours à bord : feux de navigation de secours (à piles), VHF portable, pompe de cale manuelle ? Pour chacun, où il est rangé. Sert à la fiche 3.2 du livret.
  → 17/10 : inventaire en cours, avec le plan de bord (Armement/plan-de-bord, rangé le 20/11) ; à reprendre ici quand il sera fait.
- **Q67** Batterie LiFePO4 Humsienk : son application Bluetooth permet-elle de couper la décharge et la charge du BMS (interrupteurs « charge » et « décharge » dans l'application), et la coupure tient-elle jusqu'à ce qu'on la rétablisse ? Ce serait le seul moyen de couper la batterie de servitude sans retirer son fusible MEGA (livret, fiche « Odeur de brûlé, fumée »).

### Pour l'étude D (shunt)

- **Q44** Traceur Garmin GPSMAP 7407 : modèle exact (xsv ou xdv, étiquette au dos) et version du logiciel (Paramètres > Système > Informations système). Est-il raccordé à un réseau NMEA 2000 (câble à connecteur rond à 5 broches, connecteurs en T, bouchons de terminaison) ? Si oui, où passe le câble principal, et d'où vient son alimentation 12 V ? Où est placé le traceur, et d'où vient son alimentation ? Conditionne D-H6 (lecture du shunt sur le traceur).
  → 05/10 : à voir lors de la prochaine visite.

## Réponses

- **Q71** Booster de démarrage (décision du 13/10) : est-il acheté ? Modèle et capacité, où il est rangé, comment et à quelle fréquence on le recharge. Sert à la fiche 2.3 du livret.
  → 17/10 : pas de booster acheté pour l'instant.
- **Q72** Batterie LiFePO4 Humsienk, après une coupure par son BMS : comment se réarme-t-il (tout seul à la remise en charge, par l'application, par un bouton) selon la cause (décharge, surintensité, température) ? Que montre l'application pendant la coupure ? À vérifier aussi dans la notice de l'Orion XS : reprend-il la charge d'une batterie coupée par son BMS ? Sert à la fiche 3.2 du livret.
  → 17/10 : pour réarmer le BMS, il faut ouvrir le circuit électrique de la batterie, par exemple en démontant son fusible. Orion XS : d'après le forum Victron (pas la notice), il réveille une LiFePO4 coupée en décharge, le BMS gardant sa voie de charge ouverte ; à confirmer à l'usage.
- **Q64** Blue Smart au coffre de cockpit tribord (E-H5, retenue le 14/10) : longueur du trajet d'un câble 12 V entre le coffre de cockpit (près du boîtier d'arrivée 230 V) et la niche de la contremarche des coupe-circuits, par où il passe et quelles cloisons il traverse. Longueur et section des câbles 12 V fournis avec le chargeur (sortie + et −), et diamètre de leurs cosses. Q50 donne environ 5 m jusqu'au coffre de la batterie de servitude : la section de 10 mm² en dépend.
  → 16/10 : câbles fournis en 12 AWG (environ 3,3 mm²), longs de 1,40 m, avec un fusible de 30 A monté sur le câble. La fiche Victron annonce un câble rouge et un câble noir de 1,5 m, et un fusible de protection contre l'inversion de polarité. Reste à relever : le trajet et la longueur jusqu'à la niche, la position du porte-fusible sur le câble rouge (côté chargeur ou côté cosse) et le diamètre des cosses.
  → 16/10 : le porte-fusible de 30 A est au plus près du chargeur. Trajet jusqu'à la niche : environ 60 cm dans le coffre, puis 60 cm à travers le compartiment moteur, soit environ 1,2 m. Décision de l'utilisateur : les câbles fournis (1,40 m) vont seuls jusqu'à la niche, sans rallonge de 10 mm² (E-H5). Diamètre des cosses : à voir à la pose.
- **Q69** Profil « HumsienkLiFePO4 » créé le 16/10 sur le Blue Smart : relever les valeurs saisies dans VictronConnect (absorption, durée d'absorption fixe ou adaptative, courant de fin d'absorption, floating, stockage, absorption répétée, reconditionnement, compensation de température, courant maximal), pour les consigner dans la documentation technique.
  → 16/10 : les valeurs proposées par Claude (documentation-technique/reglages-charge-et-shunt.md) : absorption 14,4 V, durée fixe de 2 h, courant de fin d'absorption 4 A, floating 13,5 V, stockage 13,5 V, absorption répétée et reconditionnement désactivés, compensation de température à 0, courant maximal 17 A.
- **Q59** Télécommande du guindeau : section et couleur des fils wire210 (+ du relais vers le fusible de 5 A), wire215 (fusible vers la télécommande), wire213 et wire214 (montée et descente vers le relais) ; la commande masse du relais (node216) est-elle raccordée ?
  → 15/10 : tous les fils de la télécommande sont en 1 mm². wire210 rouge, wire215 rouge et marron, wire213 bleu, wire214 noir. La commande masse est raccordée : wire216, 1 mm² bleu, relie l'entrée − du relais (node211) au commun de la commande (node216).
- **Q1** Tableau moteur (contact, jauges) : est-il branché sur le câble du démarreur (node200) ? Avec ou sans fusible ?
  → 29/09 : le faisceau d'origine Yanmar comporte un porte-fusible ; on ne sait pas encore si le motoriste de Juju l'a conservé.
  → 30/09 : sera vérifié, et traité si nécessaire, lors de la pose du compte-tours.
  → 13/10 : oui, par le faisceau d'origine, à travers un fusible de 30 A. Acheter un fusible de rechange (type à relever sur le porte-fusible).
- **Q9** Éclairage intérieur : emplacement des 6 points lumineux LED et trajet des câbles.
  → 27/09 : pas d'information.
  → 12/10 : sept luminaires 12 V. Cabine de poupe : luminaire à deux ampoules G11 à incandescence ; table à carte : plafonnier à LED ; cabine de proue : luminaire à deux ampoules G11 à LED ; carré : plafonnier et veilleuse à LED ; cuisine (cambuse) : plafonnier à LED ; cabinet de toilette : plafonnier à LED au-dessus de l'évier. Reste à relever : le trajet des câbles (un câble par luminaire depuis le tableau, ou une boucle ?), et si chaque luminaire a son propre interrupteur.
  → 13/10 : chaque luminaire a son propre interrupteur ; le câblage est historique, son trajet n'est pas relevé (sans incidence tant que le tableau n'est pas refait, A-H1).
- **Q14** Alternateur : ampérage exact (plaque), borne de sortie (B+), présence d'une borne W pour un compte-tours.
  → 27/09 : à demander à Julie.
  → 28/09 : d'après les spécifications et les photos, l'alternateur d'origine donne 20 A au plus ; celui de Juju semble plus récent mais semblable. Plaque et bornes à relever.
  → 13/10 : 20 A, pas de borne W. Un compte-tours ne pourra pas se brancher sur l'alternateur (prise de mesure à trouver lors de sa pose, Q1).
  → 12/11 : correction de l'utilisateur : l'alternateur délivre **35 A**, et non 20 A.
  → 01/12 : d'après l'utilisateur, ce n'est pas un Hitachi LR135-105 (modèle « new type » du manuel d'atelier, p. 10-20 et 10-21, monté d'origine sur les 3GMD(F) à partir du n° 02710) : il lui ressemble beaucoup, mais la prise L-R n'a pas la même orientation et le corps est plus gros (diamètre extérieur ≈ 125 mm). Référence exacte à relever (plaque ou marquage du flasque arrière), avec l'entraxe des pattes de fixation, le diamètre des alésages et le diamètre de la poulie.
  → 01/12 : l'alternateur est marqué **Recmar** (adaptable espagnol, pas un Hitachi). Recmar vend pour les GM un « type 1 » 35 A, REC128270-77200, présenté comme équivalent du LR135-105 : probablement celui-ci, à confirmer par la référence de l'étiquette.
  → 01/12 : cotes données par l'utilisateur : entraxe des fixations (pivot et patte de tension) ≈ 175 mm ; diamètre du corps ≈ 125 mm ; distance de l'axe du rotor à chacun des deux axes de fixation ≈ 90 mm et ≈ 85 mm (pattes presque diamétralement opposées). Pour comparaison, l'adaptable au format LR135-105 est annoncé à 155 mm d'entraxe et 114 mm de diamètre (fiche Accasteo, non ouverte).
- **Q40** Pièces immergées reliées au moteur, donc à la masse 12 V (vérifiable depuis le bord) : l'accouplement entre l'arbre de l'inverseur et l'arbre d'hélice est-il métallique, ou comporte-t-il un manchon isolant (flector) ? Un câble de mise à la masse arrive-t-il sur le tube d'étambot ? Conditionne la coupure du différentiel sans liaison terre / masse 12 V (A-H4).
  → 13/10 : accouplement métallique, pas de câble de masse sur le tube d'étambot. L'arbre et l'hélice sont donc reliés au moteur, donc à la masse 12 V : la condition de A-H4 est remplie.
- **Q54** Circuit d'eau douce existant : volume et position du réservoir ; type et diamètre du tuyau ; trajet de la pompe Seaflo jusqu'aux robinets (cuisine, cabinet de toilette) ; modèle des robinets (eau froide seule ou mitigeur) ; présence d'un vase ou d'un accumulateur. Avec un manomètre sur un robinet : pression à laquelle la pompe redémarre (la coupure est annoncée à 2,8 bar). Conditionne le réglage du réducteur et du vase (B-H1).
  → 07/10 : notice de la pompe ajoutée (documentation/SEAFLO-Notice-pompe-41-series-SFDP1-045-040.pdf) ; elle ne donne pas les pressions. La pression d'arrêt semble variable. B-H1 prévoit de mesurer la coupure et le redémarrage avec le manomètre du réducteur avant de le régler (voir la procédure dans B-H1).
  → 08/10 : précision sur la question : c'est la coupure la plus basse de la pompe qui conditionne le réglage du réducteur (2 bar au moins pour 1,5 bar), pas le redémarrage (B-H1, « Les réglages, dans l'ordre »). Reste à relever : réservoir, tuyaux, robinets et mitigeurs.
  → 12/10 : réducteur et vase dans le coffre de cockpit tribord ; tuyaux du ballon le long de la coque, puis autour du puits de dérive par l'avant jusqu'au meuble bas sous l'évier. Reste à relever : la pompe est-elle dans ce coffre (le réducteur va à sa sortie) ? L'eau chaude va-t-elle aussi au cabinet de toilette ?
  → 12/10 : oui, la pompe est dans le coffre de cockpit tribord. Environ 3,5 m de tuyau d'eau chaude posés. Reste : réservoir (volume, position), tuyaux et robinets existants, eau chaude au cabinet de toilette ou non.
  → 13/10 : réservoir à la poupe ; tuyauterie en tuyau cristal 12,5 × 18,5 mm ; le robinet de l'évier a été remplacé par un mitigeur eau chaude / eau froide ; pas de distribution au cabinet de toilette pour l'instant. Volume du réservoir non relevé, sans incidence sur B-H1.
- **Q55** À la réception du ballon : filetage et diamètre de l'entrée d'eau froide, de la sortie d'eau chaude et de la soupape ; longueur du câble du panneau de commande, du câble 230 V et des fils 12 V. Où poser le panneau de commande ?
  → 07/10 : question pas claire pour l'utilisateur. Reformulée : quand le ballon sera livré, relever (1) le diamètre et le type de filetage de ses deux raccords d'eau et de la soupape, pour acheter les bons raccords (le revendeur annonce 1/2" mâle, la notice ne dit rien) ; (2) la longueur des trois câbles qui sortent du ballon (230 V à fiche Schuko, fils 12 V, câble du panneau de commande), pour savoir jusqu'où on peut éloigner le ballon de sa prise et le panneau du ballon ; (3) la puissance inscrite sur la plaque (800 W selon la notice, 660 W selon le revendeur).
  → 13/10 : raccords en 1/2" ; fils 12 V de 1 m, cordon 230 V de 2 m, câble du panneau de commande de 3 m. Le panneau sera posé sur le tableau de servitude (table à carte). Puissance de la plaque non relevée : B-H1 garde les 800 W de la notice.
- **Q61** Prise 230 V de la cabine de proue, relevée le 12/10 : d'où vient son câble (boîte de dérivation bâbord, comme la table à carte et l'armoire, ou disjoncteur des prises tribord) ?
  → 13/10 : bâbord, par la boîte de dérivation de la table à carte (wire548 à wire550).
- **Q63** Boîtier d'arrivée 230 V (coffre de cockpit tribord) : reste-t-il une place libre sur le rail, à côté du différentiel, du C10 du chargeur et du C16, pour un disjoncteur 1P+N de plus (un module de 18 mm) ? Sert au second C10 envisagé pour le chargeur de la LiFePO4 (voir commun/dimensionnement.md).
  → 12/10 : oui, un emplacement est disponible.
- **Q19** Place disponible pour un ballon de 10 à 15 L : volume, distance au moteur et au circuit d'eau douce.
  → 28/09 : pas encore de réponse.
  → 07/10 : le ballon commandé (Carbest CozyWater 10C) mesure 270 × 400 × 290 mm (Ø × L × H) et pèse 6,9 kg à vide, environ 17 kg plein. Il se pose à plat, ou debout raccords vers le bas, dans un endroit sec et ventilé (il ne doit pas être recouvert ni isolé). Les fixations doivent tenir 60 kg. Il faut aussi de la place pour le réducteur de pression, le vase d'expansion et les deux vannes d'arrêt, la soupape doit rester accessible et son tuyau de vidange doit pouvoir sortir à l'extérieur ou dans un évier. Quels emplacements possibles, et à quelle distance du circuit d'eau, d'une prise 230 V et du tableau de servitude ?
  → 07/10 : a priori dans le cabinet de toilette, comme le boîtier de distribution 230 V tribord. Emplacement exact à confirmer.
  → 12/10 : ballon posé sous la table à carte, après discussion à bord. Les tuyaux longent la coque puis contournent le puits de dérive par l'avant jusqu'au meuble bas sous l'évier. Le réducteur de pression et le vase d'expansion iront dans le coffre de cockpit tribord.
- **Q56** Prise 230 V qui alimentera le ballon : le câble du ballon se termine par une fiche Schuko. Les prises du bord ont-elles une terre à broche (norme française) ? La fiche Schuko y entre si la prise accepte les fiches hybrides. Laquelle utiliser, sur quel disjoncteur (voir Q42) ?
  → 07/10 : l'utilisateur proposait de raccorder le câble directement au disjoncteur. La notice l'interdit (« prise avec contact de protection », aucune modification du câblage). Décision : **prise dédiée** avec terre, compatible Schuko, posée près du boîtier tribord et alimentée seule par un disjoncteur (le second C10 si Q42 le confirme libre).
- **Q48** Tableau moteur : existe-t-il un + 12 V présent seulement quand la clé de contact est tournée (borne du contacteur à clé, voyant de charge, fil « D+ » de l'alternateur) ? Quel trajet jusqu'à la platine des coupe-circuits ? Un fil fin y commanderait le chargeur DC/DC (E-H1). Voir aussi Q1.
  → 03/10 : possible, mais ce + est pris sur la batterie moteur. Une commande à la table à carte demanderait de tirer un fil + moteur supplémentaire. Trajet du tableau moteur à la platine non relevé.
  → 05/10 : commande manuelle, par un interrupteur près du tableau Scheiber 2 voies (contremarche de la descente).
- **Q51** Batterie LiFePO4 commandée (Humsienk 12 V 200 Ah Plus) : 521 × 238 × 221 mm, 26,4 kg, bornes M8. Tient-elle dans le coffre de la cabine de poupe (longueur, largeur et hauteur intérieures, hauteur sous le couvercle avec les câbles et le fusible sur la borne) ? Le plancher du coffre supporte-t-il 26 kg sanglés ? Sinon, quel autre emplacement ? Q45 supposait une batterie de la taille du plomb actuel.
  → 05/10 : la place n'est pas un problème (même réponse que Q45).
- **Q52** Chargeur de quai commandé (Victron Blue Smart IP67 12/17) : version à une sortie « (1) » ou avec sortie de maintien « (1+Si) » ? Conditionne son câblage (E-H1).
  → 05/10 : référence BPC121713006, achetée 118 €.
- **Q53** Blue Smart IP67 12/17 placé près de la LiFePO4, dans la cabine de poupe : est-il livré avec une fiche 230 V ? Y a-t-il une prise 230 V proche (table à carte, armoire derrière la table à carte), ou faut-il tirer un câble 3 × 1,5 mm² d'environ 5 m depuis le disjoncteur de 10 A du chargeur (coffre de cockpit tribord) ? Par où passerait-il ?
  → 05/10 : un câble depuis le disjoncteur du chargeur de quai (C10) jusqu'à une prise dédiée, ou un boîtier de raccordement avec bornes Wago. Le chargeur et le shunt iront ensemble, dans la contremarche de la descente ou dans le coffre de la batterie : à décider sur place, selon la place dans la contremarche.
- **Q46** Coffre de la batterie de servitude : a-t-il une aération (trou, grille, tuyau) ? Pourrait-on faire sortir un évent vers l'extérieur (cockpit, tableau arrière) ou vers le compartiment moteur, et sur quelle longueur ? Existe-t-il un autre emplacement possible, ventilé et hors des cabines (coffre de cockpit tribord près de la batterie moteur, coffre bâbord), et à quelle distance de la platine des coupe-circuits ?
  → 05/10 : sans objet, la batterie au plomb est remplacée par une LiFePO4 (E-H1), qui ne dégage pas de gaz : plus besoin d'aération.
- **Q50** Longueur du trajet d'un câble 12 V entre le coffre de cockpit tribord (chargeur Dolphin) et le coffre de la batterie de servitude (cabine de poupe), par où il passerait, et cloisons à traverser. Sert à choisir la section de la sortie du second chargeur de quai (E-H1).
  → 05/10 : environ 5 m.
- **Q43** Place pour un Cerbo GX (boîtier d'environ 15 × 8 × 3 cm) près de la platine des coupe-circuits, derrière la descente ; et pour l'écran GX Touch 50 (environ 13 × 9 cm, en saillie ou encastré, profondeur environ 2 cm) à la table à carte : où, et faut-il découper le tableau ? Conditionne D-H5.
  → 05/10 : place incertaine, et la solution est trop chère de toute façon : D-H5 rejetée.
- **Q41** Indicateur de charge à aiguille du tableau de servitude, que l'afficheur du moniteur remplacerait (Q28) : comment est-il branché (fil +, masse, disjoncteur du tableau) ? Diamètre du trou de découpe (52 mm, le format courant des cadrans ?) et profondeur libre derrière le tableau. Conditionne la pose de l'afficheur (D-H2).
  → 03/10 : pas un problème, il y a la place pour l'afficheur. Branchement et diamètre exact non relevés : à voir à la pose.
- **Q45** Batterie de servitude : marque et référence exactes. Est-ce une batterie « ouverte » (bouchons sur le dessus, même scellés) ou une batterie étanche AGM ou gel (mention VRLA, AGM ou Gel sur l'étiquette) ? Dimensions de la batterie (longueur × largeur × hauteur) et dimensions intérieures du coffre.
  → 03/10 : il y a de la place dans le coffre, on adaptera au besoin. Marque, type et dimensions non relevés : sans objet si la batterie est remplacée (E-H1).
- **Q47** Hivernage : Juju reste-t-il à flot l'hiver, et le bateau est-il utilisé ou chargé au quai par temps de gel ? Une batterie LiFePO4 ne doit pas être chargée en dessous de 0 °C.
  → 03/10 : navigation en Méditerranée, batterie à l'intérieur du bateau : le gel n'est pas jugé un problème.
- **Q49** Coffre de cockpit tribord : reste-t-il la place, près du chargeur Dolphin, pour un second chargeur de quai d'environ 20 × 10 × 6 cm ? Sinon, y a-t-il une place sèche près de la batterie de servitude, et par où passerait un câble 230 V ? Distance entre le coffre de cockpit tribord et le coffre de la batterie de servitude.
  → 03/10 : à côté du chargeur Dolphin, dans le coffre de cockpit tribord. Distance jusqu'à la batterie de servitude : Q50.
  → 05/10 : dépassé : le chargeur LiFePO4 va avec le shunt, dans la contremarche ou dans le coffre de la batterie (Q53, E-H1 et E-H4).
- **Q31** Détails du réseau 230 V :
  - Le plafonnier 230 V est-il métallique (classe I, terre obligatoire) ou en plastique à double isolation (classe II, marqué d'un double carré) ?
  → 28/09 : terre 230 V et masse 12 V séparées, pas d'isolateur galvanique (anomalie A8). Boîtier tribord sur la cloison entre le cabinet de toilette et le coffre de cockpit. Raccordement des prises (étoile ou chaîne) : non relevé, jugé secondaire.
  → 29/09 : correction, il n'y a pas de disjoncteur à bâbord. Le « boîtier bâbord » est une simple boîte de dérivation, à l'arrière gauche de la table à carte (+ 1 PE). Seul le boîtier tribord porte deux disjoncteurs (10 A éclairage, 16 A prises).
  → 30/09 : chargeur sur un Merlin Gerin DT40 C10, éclairage et prises sur des Legrand DNX3 C10 et C16 : modèles phase + neutre, qui coupent les deux conducteurs. Le boîtier tribord porte un C10 (éclairage) et deux C16 (prises, un par bord). Cinq prises : table à carte et armoire derrière la table à carte (bâbord), groupe froid, cuisine et cabinet de toilette (tribord). Modèle du 16 A d'arrivée non relevé.
  → 30/09 : le plafonnier est métallique, et sa terre est raccordée (wire527).
  → 01/10 : correction, le boîtier tribord est dans le cabinet de toilette, et il porte quatre disjoncteurs : C10, C10, C16, C16 (photo Boitier-230v-cabinet-toilette.jpg ; affectation : Q42).
- **Q38** EPS 100 : son cordon 230 V n'a pas de terre (fiche à deux contacts). Son boîtier est-il en plastique, et porte-t-il le double carré de la classe II ? Un boîtier métallique sans terre serait une anomalie.
  → 30/09 : la fiche n'a pas de contact de terre : l'appareil est donc de classe II, conçu pour fonctionner sans terre.
- **Q39** Coffre de cockpit tribord, près de la prise de quai : reste-t-il la place de fixer un transformateur d'isolement (15 à 30 kg, le volume d'une boîte à chaussures), sur une cloison ou un fond solide, à l'abri des embruns ?
  → 30/09 : sans objet, le transformateur d'isolement est écarté (A-H4).
- **Q35** Passages de cloison : combien y en a-t-il, avec quel diamètre de trou, et combien de câbles passent dans chacun ? Au minimum : batterie de servitude → compartiment moteur, compartiment moteur → descente, et les passages vers l'avant (guindeau, tableau).
  → 30/09 : une dizaine de passages ; diamètres non relevés, la nomenclature de A-H5 prévoit un assortiment.
- **Q36** Différentiel 30 mA du boîtier d'arrivée : de quel type est-il (AC, A ou F, symbole imprimé sur l'appareil) ? Déclenche-t-il quand on appuie sur son bouton de test ? Un chargeur à découpage peut produire des fuites que le type AC détecte mal.
  → 30/09 : Power Safe ID55225, aucune documentation trouvée, type inconnu. Remplacement étudié dans A-H4.
- **Q3** Tableau Scheiber 2 voies : d'où viennent son alimentation et sa masse ?
  → 27/09 : des coupe-circuits situés juste à côté. Fils ajoutés au relevé (wire308, wire312) ; bornes exactes et sections reportées en Q25.
- **Q4** Pompe de cale : y a-t-il déjà un flotteur ?
  → 27/09 : non, la pompe est manuelle.
  → 29/09 : précision, la pompe est électrique ; c'est sa mise en route qui est manuelle (interrupteur du tableau Scheiber), faute de flotteur.
- **Q6** EPS 100 : quelle section maximale acceptent les bornes ?
  → 27/09 : bornes à vis d'environ 8 mm de large, prévues pour des cosses à fourche SV 2-4, soit AWG 16-14 (1,5 à 2,5 mm²).
- **Q15** Calibre du disjoncteur thermique du guindeau.
  → 27/09 : 50 A, d'après la documentation constructeur.
  → 28/09 : correction après lecture de la notice (tableau 7.5) : 50 A est le courant normal du Pro-Series 1000 ; le disjoncteur préconisé est de 70 A. Calibre installé à lire (Q34).
  → 29/09 : 70 A, lu sur l'appareil (Q34).
- **Q16** Fils EPS 100 → groupe froid : section et longueur.
  → 27/09 : 3,5 mm², longueur estimée à 3 m (wire321, wire322).
- **Q17** Port d'attache et zone de navigation habituelle.
  → 27/09 : étang de Berre (port de Saint-Chamas), navigation en Méditerranée.
- **Q18** Bimini, capote, portique : lesquels existent ?
  → 27/09 : une capote seulement.
- **Q20** Prise de quai : calibre du disjoncteur de quai.
  → 27/09 : à Saint-Chamas, 12 A à quai mais 6 A seulement au ponton. Juju aura une place au ponton : **6 A, soit environ 1 400 W au total**.
  → 01/10 : correction, les bornes de quai du port fournissent **16 A, soit environ 3 700 W** (l'information précédente venait de la presse). Ce calibre n'est pas garanti en escale, où il est souvent plus faible.
- **Q21** Disjoncteur du guindeau : cabine de proue ou cabine de poupe ?
  → 27/09 : cabine de poupe (erreur dans la première description).
- **Q22** De quel bord sont la cuisine et la table à carte ?
  → 27/09 : table à carte à bâbord, cuisine à tribord.
- **Q23** Chargeur de quai : d'où vient son 230 V ?
  → 27/09 : d'un boîtier de distribution voisin, alimenté par la prise de quai EU placée sous le banc tribord du cockpit. Le boîtier contient un différentiel 30 mA / 25 A et un disjoncteur 10 A pour le chargeur.
- **Q24** Plan d'aménagement du Gib'Sea 31.
  → 27/09 : `photos/gibsea-31-drawing.jpg` (plan de brochure, de faible résolution).
- **Q25** Tableau Scheiber 2 voies : raccordement, sections, masse de la pompe, raccordement de l'EPS 100.
  → 28/09 : + sur node021 et masse sur node023, en 6 mm² (wire308, wire312), sans fusible (A6). Départ pompe en 2,5 mm² (wire317). Masse de la pompe sur la barrette du tableau (wire318). Câble étamé vissé sans cosse sur l'EPS 100 (nouvelle anomalie A7) ; la différence entre 3,5 mm² et AWG 12 est sans conséquence. Section du départ frigo reportée en Q29.
- **Q26** Reste du réseau 230 V.
  → 28/09 : trois boîtiers. Boîtier d'arrivée (coffre de cockpit tribord) : différentiel 30 mA / 25 A, disjoncteurs 10 A (chargeur) et 16 A (reste du bord). Deux boîtiers de distribution, un par bord, avec 10 A pour l'éclairage et 16 A pour les prises. Tribord : prise du frigo (EPS 100), prise de la cuisine, plafonnier. Bâbord : prise de la table à carte, prise du carré. Prises en 3 × 2,5 mm², éclairage en 3 × 1,5 mm², arrivée et chargeur en 3 × 2,5 mm². Détails reportés en Q31. Schéma : folio 3.
  → 29/09 : correction (Q31), le boîtier bâbord est une simple boîte de dérivation, sans disjoncteur.
  → 15/10 : correction : il n'y a pas de disjoncteur 16 A dans le boîtier d'arrivée. Le reste du bord (boîtier tribord) est relié directement à la sortie du différentiel (anomalie A12).
- **Q27** Place pour le shunt près de la batterie de servitude.
  → 28/09 : wire010 part du coffre de batterie, traverse la cloison vers le compartiment moteur, puis remonte derrière la descente jusqu'au coupe-circuit des négatifs. Le shunt peut donc se placer soit au départ, dans le coffre de batterie, soit à l'arrivée, derrière la descente, accessible par l'ouverture côté cabine de poupe (voir étude D). Longueur à vérifier : Q30.
- **Q28** Place pour un afficheur à la table à carte.
  → 28/09 : oui, en remplacement de l'ancien indicateur de charge à aiguille.
- **Q13** Refroidissement du moteur 3GMD.
  → 28/09 : refroidissement direct à l'eau de mer (spécifications constructeur et photos), sans trace de modification. L'échangeur pour le chauffe-eau (étude B, H2) est donc exclu.
- **Q33** Que désigne le « puits de dérive » ?
  → 28/09 : la quille est en deux parties : un aileron lesté en polyester et une dérive relevable en fonte, qui remonte dans un puits situé entre la table à carte et la cuisine (plus en arrière que sur la première version du folio 0).
- **Q2** Télécommande du guindeau : d'où vient son 12 V, et est-il protégé par un fusible ?
  → 29/09 : du + d'entrée du relais du guindeau (node210), à travers un fusible de 5 A (wire210, wire213, wire214, wire215).
- **Q5** Pompe de cale : marque et modèle, pour confirmer le fusible de 10 A.
  → 27/09 : pas d'information.
  → 29/09 : Attwood Tsunami T500 (réf. 4606 / 4640). Fusible recommandé par le fabricant : 3 A. Le fusible de 10 A du tableau Scheiber protège bien le câble de 2,5 mm², mais pas le moteur de la pompe (nouvelle anomalie A10).
- **Q7** Feux de navigation, de mouillage et projecteur : LED ou incandescents ?
  → 29/09 : seul le feu de mouillage est à LED ; les feux de navigation et le projecteur sont à incandescence.
- **Q10** Pilote automatique de barre franche : modèle exact.
  → 27/09 : pilote de barre franche. À demander à Julie pour le reste.
  → 28/09 : la photo Vue-tableau-table-a-carte montre une notice « ST1000 Plus & ST2000 Plus » : Raymarine ST1000+ ou ST2000+, à confirmer.
  → 29/09 : Raymarine ST2000+.
- **Q29** Tableau Scheiber : section du départ frigo vers l'EPS 100 (wire315), et le retour de l'EPS 100 arrive-t-il bien sur la barrette de masse du tableau (wire316) ?
  → 29/09 : départ en 3,5 mm² ; le retour arrive bien sur la barrette de masse du tableau. Section du retour : Q37.
- **Q37** Retour de l'EPS 100 vers la barrette de masse du tableau Scheiber (wire316) : même câble de 3,5 mm² que le départ (wire315) ?
  → 29/09 : oui, 3,5 mm² aussi.
- **Q30** Longueur réelle de wire010 (− batterie de servitude → coupe-circuit des négatifs).
  → 29/09 : 1 m confirmé. La batterie est juste derrière la paroi latérale du bloc moteur, et la contremarche des coupe-circuits juste au-dessus.
- **Q32** Répétiteur GPS MLR FX312 : où est-il fixé ?
  → 29/09 : en deux parties : l'unité principale à la table à carte, et un écran déporté au-dessus de la descente, côté cockpit.
- **Q34** Calibre inscrit sur le disjoncteur du guindeau.
  → 29/09 : 70 A, conforme à la notice Lewmar.
