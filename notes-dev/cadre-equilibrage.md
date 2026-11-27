# Cadre d'équilibrage — refonte V3

> Document de conception interne (non publié sur le GitBook : le dossier `notes-dev/` n'est pas dans `gitbook-docs.yaml`).
> Il sert de référence pour réécrire les rôles et pour le développement du plugin (Spigot 1.8.8, clients 1.8.9).

## 1. Diagnostic de la V2 (résumé de l'audit)

**À garder** : l'échelle des effets en pourcentages avec plafonds ; le signal 1 s avant un dégât de pouvoir ; les objets de pouvoir à menu ; les missions de camp ; le Livre et les Pages ; le Café Uzumaki ; les événements votés par les morts ; la Section spéciale « faiseuse de roi » ; les jauges à risque (Tigre, Corruption, Rashōmon) ; les agents doubles (Tachihara, Gogol, Kyôka).

**À corriger** :
1. **Trop de systèmes en parallèle** : Pages du Livre, pages du Carnet, Liens (8 duos), Éveils à 2 étapes (108 quêtes), Journal, 6 jauges, dollars, Dossiers, Cadres, Primes, Mandats...
2. **Trop d'exceptions « contre X / si Y est en vie »** (35 et plus) : chaque rôle dépendait de la présence d'autres rôles.
3. **Rôles vides sans leur partenaire** : Naomi, Higuchi, Tsujimura, Ivan, Kôyô, Lézard Noir.
4. **Infos trop précises** : Ranpo (pseudo du tueur, certain, 3 fois), Katai (rôle exact à chaque épisode), Gin (rôle exact), Higuchi (coordonnées permanentes), Louisa (boussole sur tout un épisode).
5. **Rôles frustrants** : vol d'arme (Karl, Tachihara, Gogol), perte de contrôle qui frappe ses alliés, conversion de Lucy, mort instantanée de Fyodor sans contre-jeu clair, Nathaniel qui ne peut pas frapper le premier, double victoire de Fukuchi.
6. **Infaisable ou très lourd en 1.8.9** : marcher au plafond (Verlaine), se coucher de jour (Katai, Mark Twain), trois instances hors carte différentes (Lucy, Poe, Rimbaud), vol d'objets de pouvoir entre rôles (Shibusawa).
7. **Conditions de victoire des camps jamais écrites.**

## 2. Principes de la V3

1. **Un rôle = un objet, 2 à 3 capacités, 1 à 2 passifs, 1 Éveil.** Une page de rôle se lit en 1 minute.
2. **Zéro dépendance obligatoire** : si un rôle parle d'un autre personnage, il prévoit toujours ce qui se passe quand ce personnage est absent ou mort.
3. **Une seule règle globale plutôt que des exceptions** : l'Annulation de Dazai, l'immunité des chefs à la conversion, le brouillage... sont écrits une fois dans Mécaniques. Les autres rôles n'y font pas référence.
4. **Trois niveaux de puissance** (affichés sur chaque page) :
   - ★★★ **Fort** : capable de gagner un combat seul. Kit simple, récompense d'Éveil modeste.
   - ★★☆ **Moyen** : un vrai atout dans un bon timing. Récompense d'Éveil moyenne.
   - ★☆☆ **Discret** : faible en combat, mais il a des infos, de l'utilité ou un gadget amusant. **Éveil facile avec une grosse récompense** (+2 cœurs permanents, une capacité en plus...). C'est ce qui garantit que tout le monde s'amuse.
5. **Les infos ne sont jamais gratuites** : aura (gentil / méchant / neutre) assez fréquente ; camp limité (1 par épisode, ou 2-3 par partie) ; rôle exact rare (1-2 par partie, avec un coût : canalisation, proximité, risque) ; pseudo certain d'un tueur → toujours une liste de 3 suspects (sauf Éveil).
6. **Pas de frustration gratuite** : aucun vol d'arme ou d'objet, aucune perte de contrôle qui frappe ses alliés, aucune immobilisation de plus de 3 s, aucun enfermement de plus de 20 s, aucune mort instantanée sans contre-jeu clair et visible.

## 3. Budget par niveau

| | ★★★ Fort | ★★☆ Moyen | ★☆☆ Discret |
|---|---|---|---|
| Cœurs | 10 (8 si très offensif, 12 pour un tank) | 10 | 10 |
| Effet permanent | 1 effet de niveau I, ou conditionnel | conditionnel seulement | aucun (ou un petit bonus défensif) |
| Capacités | 3 max, dont un « ultime » (1 fois par partie ou par épisode) | 2 à 3 | 2 (utilitaires / infos) |
| Dégâts de pouvoir | jusqu'à 2 cœurs | 1 à 2 cœurs | 0 à 1 cœur |
| Éveil | pomme d'or, Page, rechargements −25 % | +1 cœur permanent ou amélioration d'une capacité | +2 cœurs permanents, ou nouvelle capacité |

**Rechargements de référence** : petite capacité 45 s à 2 min ; capacité moyenne 3 à 5 min ; grosse capacité 8 à 10 min ou 1 fois par épisode ; ultime 1 fois par partie.

**Solos** : 12 cœurs de base, et un effet permanent de niveau I ou un bonus équivalent : ils jouent seuls contre tous.

## 4. Règles techniques (Spigot 1.8.8 / client 1.8.9)

- **Interdit (n'existe pas en 1.8)** : Lévitation, Surbrillance (Glowing), Chute lente, Chance, offhand, bouclier, barre de boss native, cooldown d'attaque.
- **Effets de combat** : jamais d'effet de potion Force ou Résistance vanilla (Force I = +130 % en 1.8). Les pourcentages sont gérés par le plugin dans `EntityDamageByEntityEvent`. La Vitesse et la Lenteur passent par `setWalkSpeed` (base 0,2). La Régénération est appliquée par le plugin (tâche planifiée), ou en vanilla si le niveau correspond.
- **Effets vanilla autorisés** : Cécité, Nausée, Invisibilité, Saut amélioré, Vision nocturne, Résistance au feu, Respiration aquatique, Absorption, Poison (sans dépasser ½ cœur), Wither (avec précaution), Saturation, Faim.
- **Interface** : scoreboard personnel par joueur (effets, rechargements, Pages) ; action bar (`PacketPlayOutChat` type 2) pour les messages courts ; titres (`PacketPlayOutTitle`) ; jauges = **fausse barre de boss** (Wither invisible téléporté devant le joueur, technique classique en 1.8, ex. BarAPI). **Une seule jauge par joueur.**
- **Pseudos masqués** : via les options d'équipe du scoreboard (`NameTagVisibility`). Le masquage « pour tout le monde » est simple. Le masquage « seulement pour certains joueurs » suppose un scoreboard par joueur (déjà nécessaire pour l'affichage) : à réserver à 2 ou 3 rôles.
- **Invisibilité armure comprise** : `PacketPlayOutEntityEquipment` (ProtocolLib). Réservée à 2 ou 3 rôles, avec des durées courtes.
- **Projections / bonds / grappins** : `setVelocity`. **Murs temporaires** : blocs posés puis restaurés (liste mémorisée), jamais sur les coffres ni sur l'autel du Livre.
- **Salle hors carte** : **une seule** structure réutilisable (un monde séparé `bsd_salles` avec plusieurs copies identiques d'une salle à 4 portes). Utilisée par Lucy (Chambre d'Anne) et Poe (le Roman). Rimbaud n'a plus d'instance : sa bulle est sur la carte.
- **« Joueur visé »** : raycast depuis les yeux (pas à pas de 0,5 bloc jusqu'à la portée, arrêt sur un bloc solide).
- **Retour dans le temps (Fukuchi)** : tampon circulaire des positions et des PV, un enregistrement toutes les 5 ticks pendant 5 s (20 entrées).
- **Objets « marqués »** : NBT ou lore caché (UUID du propriétaire) pour les objets perdus à la mort (utilisé par Ango).

## 5. Fiches de conception par rôle

Notation : **[Niveau] — Style — Cœurs**. Les valeurs sont des cibles : un rédacteur peut ajuster de ±10 % pour la lisibilité, pas plus.

### AGENCE (gentils) — gagne si tous les survivants sont de l'Agence ou de ses alliés (Section spéciale si le décret la soutient)

- **Fukazawa** — ★★★ Fort — Combat/chef — 10 cœurs. Objet *Katana* (épée en fer Tranchant II, incassable).
  - Passif *Loup d'argent* : +20 % de dégâts en duel (aucun autre joueur que sa cible à moins de 10 blocs).
  - *Iaïdo* (clic droit, garde 2 s) : le prochain coup de mêlée reçu est annulé, l'attaquant prend 1 cœur et Lenteur I 2 s. Rechargement 3 min.
  - *Tous les hommes sont égaux* (menu, 1 fois par épisode) : un membre de l'Agence à moins de 20 blocs a −25 % de rechargements jusqu'à la fin de l'épisode et ne peut pas perdre le contrôle de sa jauge.
  - Au départ : connaît 3 membres de l'Agence au hasard. Chef : reçoit le Dossier de mission de l'Agence.
  - Éveil : réussir 2 missions de l'Agence → 1 pomme d'or par membre de l'Agence vivant (y compris lui).
- **Dazai** — ★★★ Fort — Contrôle/info — 10 cœurs. Objet *Bandages* (papier).
  - Passif *La Déchéance d'un homme* (règle globale « Annulation », voir Mécaniques) : immunisé aux effets négatifs des capacités (contrôles, marques, malédictions, morsure, conversion) et aux infos (qui renvoient « ??? »). Contrepartie : aucune capacité ne peut le soigner.
  - *Toucher* (en frappant avec les Bandages) : la cible ne peut plus utiliser son objet de pouvoir pendant 60 s, et ses effets de pouvoir en cours s'arrêtent (transformation, jauge active, zone). Rechargement 5 min.
  - *Le Cerveau* (menu, 1 fois par épisode) : rester 30 s cumulées à moins de 10 blocs d'un joueur choisi → son camp.
  - *Plan à long terme* (menu, 1 fois par partie) : prédire « [pseudo] mourra avant la fin de l'épisode ». Si c'est juste et que le tueur n'est ni Dazai ni de l'Agence → le rôle du tueur + 2 Pages.
  - Passif fun : aucun dégât de noyade.
  - Duo *Double Noir* (Chûya).
  - Éveil : toucher 3 joueurs différents avec les Bandages → rechargement du Toucher 5 → 3 min.
- **Kunikida** — ★★☆ Moyen — Polyvalent — 10 cœurs. Objet *Carnet* (livre). Ressource : **Feuilles** (pas « Pages »), 4 au départ, +1 toutes les 4 min, 6 au maximum.
  - Arracher une Feuille (menu) : *Grenade flash* (1 F, Cécité 2 s dans un rayon de 4 blocs autour du point d'impact), *Grappin* (1 F, tire vers le bloc visé à 20 blocs), *Fil de fer* (1 F, joueur visé à 10 blocs : Lenteur II 3 s), *Derringer* (2 F, joueur visé à 15 blocs : 1,5 cœur, signal).
  - Passif *Idéaliste / Planning* : au début de chaque épisode, un objectif simple tiré au sort (frapper 3 joueurs différents, marcher 500 blocs, rester 5 min près d'un allié, ne pas prendre de dégâts de chute...). S'il est réussi : +2 Feuilles.
  - Éveil : réussir 3 Plannings → Feuilles maximum 6 → 8, et +1 Feuille toutes les 3 min.
- **Yosano** — ★★☆ Moyen — Soutien — 10 cœurs. Objet *Hachoir* (hache en fer Tranchant II).
  - *Tu ne mourras pas* (en frappant un joueur à 4 cœurs ou moins, y compris un ennemi) : le coup n'inflige aucun dégât ; la cible est immobilisée 2 s (Lenteur III), puis soignée entièrement. Ne marche pas sur elle-même. Rechargement 10 min.
  - *Autopsie* (menu, 2 fois par partie) : dans les 60 s qui suivent une mort à moins de 20 blocs → le camp du tueur.
  - Passif *Médecin de guerre* : après un soin, +20 % de dégâts pendant 15 s.
  - Éveil : soigner 2 joueurs → rechargement du soin 10 → 7 min.
- **Ranpo** — ★★☆ Moyen — Info pure — 10 cœurs. Objet *Lunettes* (verre).
  - *Super Déduction* (menu, 2 charges, +1 charge par épisode, maximum 2) : choisir un joueur mort depuis moins de 20 min → une liste de 3 suspects, dont le tueur. **Jamais brouillé.**
  - *Élémentaire* (menu, 1 fois par épisode) : choisir deux joueurs à moins de 30 blocs → sont-ils du même camp ?
  - Passif *Pas un combattant* : −15 % de dégâts infligés.
  - Éveil : 3 Super Déductions dont le tueur est encore vivant → la Super Déduction donne désormais le pseudo exact.
- **Atsuchi** — ★★★ Fort — Combat à jauge — 10 cœurs. Objet *Griffes* (cisailles).
  - Jauge du *Tigre* (barre de boss) : +5 % par cœur perdu ; +2 % par minute la nuit.
  - *Transformation* (menu, jauge ≥ 50 %) : 45 s de +20 % de dégâts, +15 % de vitesse et Régénération I. Vide la jauge.
  - *Bond* (clic droit) : saut de 8 blocs vers l'avant. Rechargement 45 s.
  - Passif *Régénération du tigre* : la première fois par épisode où il passe sous 3 cœurs → Régénération II pendant 6 s.
  - Risque *Le tigre s'éveille* : si la jauge atteint 100 %, la Transformation se déclenche toute seule et sa position est annoncée à tout le serveur (« un tigre rôde vers X / Z »).
  - **La Prime** (règle globale) : celui qui tue Atsuchi gagne 3 Pages.
  - Duos : *Shin Soukoku* (Akutagawa), *Main tendue* (Kyôka).
  - Éveil : se transformer 3 fois → la Transformation dure 60 s.
- **Kenji** — ★★☆ Moyen — Combat bonne humeur — 10 cœurs. Objet *Fourche* (houe en fer).
  - Passif *Ventre vide* : barre de faim vanilla ≤ 6 (3 cuisses) → +20 % de dégâts et aucun recul subi. Quand il mange, l'effet disparaît.
  - *Lancer de botte de foin* (clic droit) : projette une botte de foin (bloc qui tombe) : 1,5 cœur et un recul fort à l'impact. Rechargement 90 s.
  - *Fils de la campagne* (passif) : chaque animal tué donne 1 pain en plus.
  - Éveil : tuer un joueur en ayant le Ventre vide → +1 cœur permanent, et le Ventre vide se déclenche dès 8 de faim.
- **Tanizaki** — ★★☆ Moyen — Assassin/brouilleur — 10 cœurs. Objet *Flocon* (boule de neige qui ne se lance pas).
  - *Neige légère* (menu) : invisible armure comprise pendant 12 s ; frapper rompt l'effet, et ce premier coup fait +25 % de dégâts. Rechargement 4 min.
  - *Mirage* (menu, 1 fois par épisode) : pendant 3 min, son pseudo est remplacé par celui d'un joueur mort au choix.
  - Passif *Sasameyuki* : toujours brouillé (les infos qui le visent renvoient « ??? »).
  - Duo *Fratrie Tanizaki* (Naomi).
  - Éveil : tuer un joueur dans les 10 s qui suivent une Neige légère → +1 cœur permanent.
- **Naomi** — ★☆☆ Discret — Soutien/coordination — 10 cœurs. Objet *Agenda* (livre et plume).
  - *Fiche du personnel* (passif) : au début de chaque épisode, elle apprend le pseudo d'un membre de l'Agence qu'elle ne connaît pas encore.
  - *Ravitaillement* (menu, 1 fois par épisode) : donne 1 pomme d'or à un membre de l'Agence qu'elle connaît (elle apparaît dans son inventaire).
  - Au départ : connaît Tanizaki (s'il est en jeu).
  - Si Tanizaki meurt : elle apprend le pseudo de son tueur et gagne +15 % de dégâts permanents.
  - Duo *Fratrie Tanizaki*.
  - Éveil (facile) : connaître 4 membres de l'Agence → +2 cœurs permanents.
- **Katai** — ★★☆ Moyen — Info technologique — 10 cœurs. Objet *Ordinateur portable* (carte vierge).
  - *Piratage* (menu, 2 fois par partie) : immobile et accroupi pendant 20 s à moins de 30 blocs de la cible (particules visibles, interrompu s'il est frappé) → son rôle exact.
  - *Caméras* (menu, 1 fois par épisode) : la position, à 50 blocs près, d'un joueur dont il connaît le pseudo.
  - Passif *Hikikomori* : −15 % de dégâts subis quand il n'est pas à ciel ouvert (sous un toit, sous terre).
  - Éveil : passer 10 min cumulées sous terre (y < 40) → +1 Piratage.
- **Mushitarō** — ★☆☆ Discret — Brouilleur — 10 cœurs. Objet *Loupe* (bâton de blaze).
  - *Effacer les traces* (menu, 1 fois par épisode) : un joueur à moins de 15 blocs (ou lui-même) est brouillé pendant 10 min ; si ce joueur tue quelqu'un pendant ce temps, le tueur est introuvable (les enquêtes renvoient « ??? »). Ne trompe pas Ranpo.
  - *Scène de crime* (menu, 2 fois par partie) : le camp du tueur d'un joueur mort depuis moins de 10 min.
  - Éveil (facile) : effacer 3 fois → +2 cœurs permanents.
- **Haruno** — ★☆☆ Discret — Coordination — 10 cœurs. Objet *Registre* (livre).
  - *Recensement* (menu, 1 fois par épisode) : le nombre de joueurs vivants dans chaque camp.
  - *Standard de l'Agence* (menu, 1 fois par épisode) : un message anonyme de 80 caractères envoyé à tous les membres de l'Agence (le plugin connaît les camps).
  - Éveil (facile) : survivre jusqu'à la 60e minute → +2 cœurs permanents et un Recensement de plus par épisode.

### MAFIA PORTUAIRE (méchants) — gagne si tous les survivants sont de la Mafia ou de ses alliés

- **Ogai** — ★★★ Fort — Chef/invocateur — 10 cœurs. Objet *Scalpel* (cisailles).
  - *Élise* (menu) : invoque Élise (zombie bébé nommé, 10 cœurs, ne brûle pas) pendant 45 s ; elle attaque le dernier joueur frappé par Ogai (1 cœur par coup). Rechargement 6 min.
  - *Chirurgie* (en frappant un allié de la Mafia, 1 fois par épisode) : il lui rend 3 cœurs.
  - *Promotion* (menu, 2 fois par partie) : un mafieux qu'il connaît devient Cadre (+1 cœur permanent).
  - Au départ : connaît Chûya et 2 autres mafieux au hasard. Chef : reçoit le Dossier de la Mafia.
  - Éveil : réussir 2 missions de la Mafia → Élise dure 60 s et frappe à 1,5 cœur.
- **Chûya** — ★★★ Fort — Combat/zone — 10 cœurs. Objet *Chapeau* (casque en cuir teint, porté, incassable).
  - *Gravité écrasante* (menu) : les joueurs à moins de 6 blocs sont plaqués (Lenteur III 2 s) et prennent 1 cœur (signal). Rechargement 3 min.
  - *Saut gravitationnel* (menu) : un bond vertical de 10 blocs ou horizontal de 12 blocs. Rechargement 90 s.
  - Passif : aucun dégât de chute.
  - Jauge *Corruption* : +25 % par capacité utilisée. À 100 % : *Arahabaki* (menu, volontaire) : 20 s avec +35 % de dégâts et les rechargements à 0, mais il perd 1 cœur toutes les 4 s. La jauge se vide ensuite.
  - Duo *Double Noir* (Dazai) : Dazai peut stopper la perte de cœurs d'Arahabaki en le frappant avec les Bandages (Chûya garde le bonus).
  - Éveil : terminer un Arahabaki vivant → +1 cœur permanent.
- **Akutagawa** — ★★★ Fort — Combat glass-cannon — 8 cœurs. Objet *Manteau* (laine noire, à tenir).
  - Passif *Rashōmon* : +15 % de dégâts permanents.
  - Jauge *Rashōmon* : +10 % toutes les 30 s, +5 % par coup donné.
  - *Crocs* (30 %) : le joueur visé à 12 blocs est tiré de 6 blocs vers lui et prend 1 cœur (signal).
  - *Dévoreur d'espace* (60 %) : 2 s sans subir aucun dégât.
  - Duo *Shin Soukoku* (Atsuchi).
  - Éveil : tuer un membre de l'Agence → la jauge se remplit 50 % plus vite.
- **Kôyô** — ★★☆ Moyen — Zone/info — 10 cœurs. Objet *Ombrelle* (épée en or renommée, sans dégâts bonus).
  - *Démon doré* (menu) : zone de 3 blocs visée à 12 blocs ; après le signal, 2 cœurs. Rechargement 3 min.
  - *Interrogatoire* (en frappant, 1 fois par épisode) : si la cible a 5 cœurs ou moins → son camp.
  - Au départ : connaît Kyôka (si elle est en jeu) ; si Kyôka change de camp, Kôyô est prévenue.
  - Éveil : 2 Interrogatoires réussis → +1 cœur permanent.
- **Gin** — ★★☆ Moyen — Assassin — 10 cœurs. Objet *Dague* (épée en fer).
  - Passif *Coup dans le dos* : +25 % de dégâts sur un joueur frappé dans le dos (angle de 60°).
  - Passif *Masquée* : son pseudo n'apparaît jamais au-dessus de sa tête.
  - *Filature* (menu, 1 fois par épisode) : rester 90 s cumulées à moins de 20 blocs d'un joueur → son camp.
  - Au départ : connaît Akutagawa (son frère).
  - Éveil : tuer 2 joueurs → +1 cœur permanent.
- **Kyôka** — ★★☆ Moyen — Combat/arc narratif — 10 cœurs. Objet *Téléphone* (bouton).
  - *Démon Neige* (menu) : charge de 6 blocs vers le joueur visé, 2 cœurs à l'impact (signal). Rechargement 3 min.
  - *Garde* (menu) : le prochain coup reçu dans les 5 s est annulé. Rechargement 3 min.
  - Duo *Main tendue* (Atsuchi) : une fois le Lien rempli, elle peut choisir de rejoindre l'Agence (menu, définitif). Kôyô est prévenue.
  - Éveil : faire un choix de camp, ou survivre jusqu'à la 60e minute → +1 cœur permanent.
- **Hirotsu** — ★★☆ Moyen — Contrôle — 10 cœurs. Objet *Gants* (cuir, à tenir).
  - *Camélia tombant* (en frappant) : la cible est projetée à 10 blocs ; +1 cœur si elle percute un mur. Rechargement 2 min.
  - Passif *Vieux loup* : immunisé au recul.
  - Au départ : connaît les Lézards Noirs en jeu, et les Lézards le connaissent.
  - Éveil : projeter 3 joueurs dans un mur → +1 cœur permanent.
- **Tachihara** — ★★☆ Moyen — Agent double — 10 cœurs. Objet *Plaque* (lingot de fer).
  - *Aimant* (menu) : les joueurs en armure de fer ou de diamant à moins de 8 blocs sont attirés de 4 blocs vers lui et ont Lenteur I 2 s. Rechargement 3 min.
  - *Pluie de ferraille* (menu) : zone de 4 blocs visée à 15 blocs : 1,5 cœur (signal). Rechargement 4 min.
  - *Agent double* : si les Chiens de Chasse sont en jeu, il connaît Fukuchi dès le début, et à la 60e minute il choisit (menu) de rester dans la Mafia ou de rejoindre les Chiens. Sans les Chiens : il reste mafieux et gagne +2 cœurs permanents à la 60e minute.
  - Éveil : toucher 5 joueurs avec ses capacités → rechargements −25 %.
- **Q** — ★★☆ Moyen — Malédiction/défense — 8 cœurs. Objet *Poupée* (tête de zombie ou poupée renommée).
  - Passif *Dogra Magra* : tout joueur qui le blesse est Marqué pendant 5 min.
  - *Poupée* (menu) : tous les Marqués à moins de 30 blocs : Cécité 3 s, Nausée 5 s et 1 cœur (signal). Rechargement 5 min.
  - À sa mort : tous les Marqués prennent 2 cœurs et Nausée 8 s.
  - Éveil : déclencher la Poupée sur 3 Marqués en même temps → +2 cœurs permanents.
- **Oda** — ★★☆ Moyen — Défense/serment — 10 cœurs. Objet *Pistolets* (arc).
  - Passif *Flawless* : toutes les 2 min, il esquive automatiquement le prochain coup reçu (une action bar indique quand c'est prêt).
  - Passif *Serment* : il ne peut pas tuer ; un coup qui devrait tuer laisse la cible à ½ cœur (Serment levé à partir de 100 min, ou s'il est le dernier mafieux en vie). En échange, quand un joueur qu'il a frappé dans les 15 dernières secondes meurt, il gagne 1 Page.
  - *Curry* (menu, 2 fois par partie) : +20 % de dégâts et Régénération I pendant 30 s.
  - Éveil : gagner 3 Pages grâce au Serment → +2 cœurs permanents.
- **Higuchi** — ★☆☆ Discret — Soutien — 10 cœurs. Objet *Radio* (comparateur).
  - *Rafale* (menu) : 5 flèches en éventail (½ cœur chacune). Rechargement 2 min.
  - *Radio* (menu, 1 fois par épisode) : la position exacte d'Akutagawa ; s'il est absent ou mort, celle d'un mafieux au hasard.
  - Passif *Dévouée* : +20 % de dégâts quand un mafieux qu'elle connaît est à moins de 15 blocs et sous 5 cœurs.
  - Au départ : connaît Akutagawa (s'il est en jeu). S'il meurt, elle apprend le pseudo de son tueur.
  - Éveil (facile) : sauver un mafieux (il est sous 5 cœurs et survit 30 s grâce à sa présence à moins de 15 blocs) → +2 cœurs permanents.
- **Motojiro** — ★☆☆ Discret — Explosifs — 10 cœurs. Objet *Panier de citrons*.
  - *Citron* (clic droit) : lance un citron (boule de neige renommée) qui explose 1,5 s après l'impact : 1,5 cœur dans un rayon de 3 blocs, aucun bloc cassé. 1 citron toutes les 3 min, 3 au maximum.
  - Passif : immunisé aux explosions.
  - Éveil (facile) : toucher 5 joueurs avec des citrons → +2 cœurs permanents et 4 citrons au maximum.
- **Mafieux à la bombe** — ★☆☆ Discret — Pièges — 10 cœurs. Objet *Détonateur* (levier).
  - *Colis piégé* (menu) : transforme un coffre qu'il pose en piège (2 au maximum). Quand un joueur hors Mafia l'ouvre : explosion de 2 cœurs dans un rayon de 4 blocs. Il est prévenu (pseudo de la victime). 1 nouveau colis par épisode.
  - *Détonation* (menu) : fait exploser à distance un de ses colis.
  - Éveil (facile) : 2 colis déclenchés → +2 cœurs permanents.
- **Lézard Noir** (répétable) — ★☆☆ Discret — Escouade — 10 cœurs. Objet *Fusil* (arc Puissance I incassable).
  - Passif *Escouade* : +10 % de dégâts par autre Lézard ou Hirotsu à moins de 10 blocs (maximum +20 %).
  - *Couverture* (menu, 1 fois par épisode) : un allié qu'il connaît à moins de 10 blocs gagne −15 % de dégâts subis pendant 30 s.
  - Au départ : connaît Hirotsu et les autres Lézards.
  - Éveil (facile) : être promu Cadre par Ogai, ou survivre jusqu'à la 60e minute → +2 cœurs permanents.

### GUILDE (méchants) — gagne si tous les survivants sont de la Guilde ou de ses alliés

- **Francis** — ★★★ Fort — Chef/économie — 10 cœurs. Ressource : **Dollars** (5 $ au départ, +2 $ par épisode, +2 $ par kill).
  - *Dépense* (menu, 3 $) : +20 % de dégâts, −15 % de dégâts subis et +15 % de vitesse pendant 20 s.
  - *Boutique* (menu) : pomme d'or (2 $) ; 1 Page (4 $, 1 par épisode).
  - *Investissement* (menu, 1 fois par épisode) : donner 2 $ à un membre de la Guilde qu'il connaît → ce membre reçoit 1 pomme d'or et Francis récupère 3 $ à l'épisode suivant.
  - Au départ : connaît 2 membres de la Guilde au hasard. Chef : reçoit le Dossier de la Guilde.
  - Éveil : posséder 15 $ en même temps → la Dépense coûte 2 $.
- **Lovecraft** — ★★★ Fort — Tank — 12 cœurs. Objet *Sceau* (œil de l'Ender).
  - Passif *Somnolent* : immobile 30 s → il s'endort (Cécité, Lenteur II) jusqu'à ce qu'il bouge la souris (fin au premier mouvement ou au premier coup reçu).
  - *Tentacule* (menu) : le joueur visé à 8 blocs est attiré de 4 blocs et a Lenteur II 2 s. Rechargement 2 min.
  - *Vraie forme* (menu, 1 fois par partie) : pendant 40 s : −40 % de dégâts subis, la Tentacule sans rechargement (4 s minimum entre deux), immunisé au recul.
  - Duo *Fermiers de la Guilde* (John S.).
  - Éveil : s'endormir 3 fois → la Vraie forme peut être utilisée une deuxième fois.
- **Lucy** — ★★☆ Moyen — Contrôle — 10 cœurs. Objet *Clé d'Anne* (clé = crochet de fil).
  - *Chambre d'Anne* (en frappant) : la cible est envoyée 20 s au maximum dans la Chambre (salle hors carte à 4 portes, une seule mène dehors ; si elle trouve la bonne porte, elle sort plus tôt). Elle revient à sa position de départ. Rechargement 10 min.
  - *Chambre de secours* (menu, 1 fois par partie) : Lucy s'enferme elle-même 10 s, soignée de 3 cœurs.
  - Éveil : enfermer 3 joueurs → rechargement 10 → 7 min.
- **Margaret M.** — ★★☆ Moyen — Mobilité/contrôle — 10 cœurs. Objet *Éventail* (plume).
  - *Bourrasque* (menu) : repousse de 6 blocs les joueurs devant elle (cône de 5 blocs). Rechargement 90 s.
  - *Vent porteur* (menu) : +30 % de vitesse pour elle et les alliés à 5 blocs pendant 8 s. Rechargement 4 min.
  - Passif *Fierté des Mitchell* : chaque kill → Absorption 2 cœurs.
  - Éveil : 2 kills → +1 cœur permanent.
- **Nathaniel** — ★★☆ Moyen — Combat lent — 10 cœurs. Objet *Bible* (livre).
  - Jauge de *Sang* : +5 % par cœur perdu ou infligé.
  - *Lettre écarlate* (50 %) : le joueur visé à 15 blocs subit +15 % de dégâts pendant 20 s.
  - *Lance de sang* (100 %) : projectile, 2 cœurs (signal).
  - *Confession* (menu, 1 fois par partie) : le camp d'un joueur qu'il a frappé dans les 5 dernières minutes.
  - Éveil : lancer 2 Lances de sang → +1 cœur permanent.
- **Poe** — ★★☆ Moyen — Contrôle/info — 10 cœurs. Objet *Manuscrit* (livre écrit).
  - *Le Roman* (menu) : le joueur visé à 10 blocs est enfermé 15 s dans le Roman (même salle que Lucy). Rechargement 10 min.
  - *Karl* (compagnon : un ocelot apprivoisé nommé Karl) : *Fouille* (menu, 1 fois par épisode) → l'inventaire d'un joueur à moins de 5 blocs (sans rien voler).
  - Duo *Rivaux détectives* (Ranpo).
  - Éveil : enfermer 2 joueurs → 1 Fouille de plus par épisode et le Roman dure 20 s.
- **Louisa** — ★★☆ Moyen — Info/soutien — 10 cœurs. Objet *Plan de bataille* (carte).
  - *Pion* (menu, 1 fois par épisode) : sa boussole pointe vers un joueur visible choisi pendant 5 min.
  - *Analyse* (menu) : le nombre de joueurs de chaque camp à moins de 100 blocs. Rechargement 10 min.
  - Passif *Stratège* : les alliés de la Guilde qu'elle connaît ont +10 % de dégâts à moins de 15 blocs d'elle.
  - Éveil (facile) : 3 Analyses → +2 cœurs permanents.
- **Mark Twain** — ★★☆ Moyen — Invocation à distance — 10 cœurs. Objet *Chapeau de paille* (chapeau en cuir).
  - *Huck et Tom* (menu) : 2 squelettes nommés apparaissent à côté de lui pendant 30 s ; ils tirent uniquement sur le dernier joueur frappé par Mark (1 cœur par flèche). Rechargement 6 min.
  - Passif *Paresseux* : immobile et accroupi 5 s hors combat → Régénération I.
  - Éveil : 2 kills avec l'aide d'Huck et Tom → les squelettes durent 45 s.
- **John S.** — ★☆☆ Discret — Soutien/terrain — 10 cœurs. Objet *Graine* (graines).
  - *Vignes* (menu) : zone de 4 blocs visée à 12 blocs : les joueurs sont immobilisés 2 s puis prennent 1 cœur. Rechargement 3 min.
  - *Vendanges* (menu, 1 fois par épisode) : 3 grappes (tranches de pastèque) qui donnent Régénération I 5 s.
  - Duo *Fermiers de la Guilde* (Lovecraft).
  - Éveil (facile) : donner 3 grappes à des alliés → +2 cœurs permanents.

### CHIENS DE CHASSE (gentils) — 4 joueurs ou aucun ; +2 cœurs permanents pour tous (Corps renforcé)

- **Fukuchi** — ★★★ Fort — Combat temporel — 12 cœurs. Objet *Amenogozen* (épée en fer).
  - *Retour en arrière* (menu) : revient à sa position et à ses PV d'il y a 5 s. Rechargement 10 min.
  - *Tranchant du futur* (en frappant) : la position de la cible est marquée ; 3 s plus tard, une entaille frappe cet endroit (1,5 cœur, signal visible). Rechargement 3 min.
  - *Kamui* : **si la Décomposition est en jeu**, Fukuchi est secrètement Kamui. Il gagne avec la Décomposition et pas avec les Chiens. Il connaît Fyodor, et Fyodor ne le connaît pas. Sans la Décomposition, il est un vrai Chien.
  - Chef : reçoit le Dossier des Chiens.
  - Éveil : 2 Retours en arrière qui le sauvent (à moins de 4 cœurs) → rechargement 10 → 8 min.
- **Tetchō** — ★★★ Fort — Combat simple — 12 cœurs. Objet *Katana* (épée en fer Tranchant I).
  - *Taille en charge* (menu) : 1 s de préparation, puis une ruée de 8 blocs ; 2 cœurs à tous les joueurs traversés. Rechargement 3 min.
  - *Parade* (menu) : pendant 1 s, renvoie le coup reçu (1 cœur à l'attaquant, aucun dégât pour lui). Rechargement 2 min.
  - Passif *Sens de l'orientation* : sa boussole pointe au hasard (blague du personnage, sans effet de jeu).
  - Éveil : tuer la cible d'un Mandat, ou 2 joueurs hors Chiens → +2 cœurs permanents.
- **Teruko** — ★★☆ Moyen — Malus/soutien — 12 cœurs. Objet *Ruban* (ficelle).
  - *Vieillir* (en frappant) : −15 % de vitesse et −15 % de dégâts pendant 20 s. Rechargement 3 min.
  - *Rajeunir* (menu) : un allié à moins de 10 blocs gagne +2 cœurs (Absorption) pendant 1 min. Rechargement 5 min.
  - Passif *Sadique* : +15 % de vitesse pendant 10 s quand un joueur Vieilli meurt.
  - Éveil : Vieillir 4 joueurs différents → la durée passe à 30 s.
- **Jōno** — ★★☆ Moyen — Info/assassin — 12 cœurs. Objet *Bandeau* (laine noire).
  - *Battements* (menu) : la boussole pointe vers le joueur le plus proche à moins de 60 blocs pendant 30 s ; il entend leur nombre. Rechargement 3 min.
  - *Mensonge* (menu, 3 fois par partie) : le camp d'un joueur à moins de 20 blocs.
  - *Ombre* (menu) : invisible armure comprise pendant 5 s. Rechargement 4 min.
  - Passif *Aveugle* : il ne voit pas les pseudos au-dessus des têtes.
  - Éveil : 3 Mensonges → 2 Mensonges de plus.

### DÉCOMPOSITION DES ANGES (méchants) — se connaissent tous (sauf Kamui) ; grossit avec les vampires

- **Fyodor** — ★★★ Fort — Assassin/stratège — 8 cœurs. Objet *Croix* (bâton).
  - *Châtiment* (en frappant) : la cible est marquée 60 s (titre et particules violettes, elle le sait). Si elle tombe à 2 cœurs ou moins pendant la marque, elle meurt. **Contre-jeu** : la marque disparaît si la cible frappe Fyodor ou mange une pomme d'or. Rechargement 12 min.
  - *Lecture* (menu, 1 fois par épisode) : le camp d'un joueur qu'il a frappé dans les 5 dernières minutes.
  - *Cannibalisme* (menu, 1 fois par partie, à partir de 40 min, si Fukazawa **et** Ogai sont en vie) : ils reçoivent le pseudo l'un de l'autre et perdent 1 cœur permanent toutes les 10 min (3 au maximum), jusqu'à ce que l'un tue l'autre (le survivant récupère ses cœurs), que l'un meure ou que Fyodor meure.
  - Chef : reçoit le Dossier de la Décomposition.
  - Éveil : 2 Châtiments mortels → rechargement 12 → 9 min.
- **Bram** — ★★★ Fort — Conversion — 10 cœurs. Objet *Crocs* (dent = os).
  - Passif *Scellé* : −30 % de dégâts infligés avant la 40e minute (tête dans une cage).
  - *Morsure* (en frappant, 2 fois par partie, à partir de 40 min) : une cible à 5 cœurs ou moins devient vampire 10 s plus tard (règle globale « Vampires » dans Mécaniques).
  - *Appel du sang* (menu, 1 fois par épisode) : les coordonnées de tous les vampires et des vampires vers lui.
  - Passif : Régénération I la nuit.
  - Éveil : 2 vampires créés → 1 Morsure de plus.
- **Gogol** — ★★☆ Moyen — Mobilité/trahison — 10 cœurs. Objet *Manteau* (plastron en cuir blanc, porté).
  - *Portails* (menu) : deux portails à moins de 30 blocs l'un de l'autre pendant 30 s, que tout le monde peut emprunter. Rechargement 5 min.
  - *Échange de place* (menu) : il échange sa position avec le joueur visé à 20 blocs. Rechargement 4 min.
  - *Liberté* (menu, à partir de 60 min) : il peut quitter la Décomposition et devenir solo (+2 cœurs permanents). Fyodor est prévenu.
  - Éveil : 5 joueurs ont emprunté ses portails → rechargements −25 %.
- **Sigma** — ★★☆ Moyen — Info/économie — 10 cœurs. Objet *Jeton* (pépite d'or).
  - *Échange* (en frappant, 2 fois par partie) : il apprend le rôle de la cible, et la cible apprend le sien.
  - Passif *Casino* : +1 pomme d'or au début de chaque épisode.
  - Passif *Sans passé* : à sa mort, son rôle n'est pas révélé.
  - Éveil (moyen) : 2 Échanges → +1 cœur permanent et Résistance I tant qu'il a au moins 3 pommes d'or.
- **Ivan** — ★☆☆ Discret — Défense — 10 cœurs. Objet *Pierre* (pierre lisse).
  - *Muraille* (menu) : un mur de pierre de 5 × 3 devant lui pendant 15 s. Rechargement 2 min.
  - *Pics de roche* (menu) : zone de 2 blocs visée à 10 blocs : 1 cœur (signal). Rechargement 3 min.
  - Passif *Dévoué* : −15 % de dégâts subis à moins de 15 blocs de Fyodor ; si Fyodor est mort ou absent, +15 % de dégâts infligés à la place.
  - Éveil (facile) : poser 5 Murailles → +2 cœurs permanents.
- **Pouchkine** — ★☆☆ Discret — Poison/info — 10 cœurs. Objet *Seringue* (fiole).
  - *Peste* (menu) : les joueurs hors Décomposition à moins de 8 blocs sont infectés : −½ cœur toutes les 30 s, 2 cœurs au maximum ; une pomme d'or guérit. Rechargement 8 min.
  - *Diagnostic* (menu) : la liste des infectés et leur distance.
  - Éveil (facile) : 6 joueurs infectés → +2 cœurs permanents et la Peste fait 3 cœurs au maximum.

### SECTION SPÉCIALE (neutres) — choisit à la 60e minute le camp qu'elle soutient

- **Taneda** — ★★☆ Moyen — Politique — 10 cœurs. Objet *Sceau officiel* (tampon = papier).
  - *Décret* (menu, à la 60e minute) : il choisit le camp soutenu par la Section : Agence, Mafia, Guilde ou Chiens. Sans choix, le camp ayant le moins de vivants. Toute la Section gagne avec ce camp.
  - *Archives* (menu, 1 fois par épisode) : deux joueurs → sont-ils du même camp ?
  - *Cessez-le-feu* (menu, 1 fois par partie) : PvP désactivé dans un rayon de 40 blocs pendant 30 s.
  - Au départ : connaît tous les membres de la Section.
  - Éveil : 3 Archives → +1 cœur permanent.
- **Ango** — ★★☆ Moyen — Info — 10 cœurs. Objet *Lunettes* (verre).
  - *Lecture d'objet* (menu, 1 fois par épisode) : en tenant un objet lâché à la mort d'un joueur → le rôle de ce joueur et le camp de son tueur.
  - *Agent triple* (menu, 1 fois par partie) : pendant 10 min, les infos qui le visent renvoient le camp de son choix.
  - Duo *Les amis du Lupin* (Dazai).
  - Éveil : 3 Lectures → +1 cœur permanent.
- **Ayatsuji** — ★★☆ Moyen — Exécuteur — 8 cœurs. Objet *Pipe* (bâton).
  - *Accusation* (menu, à partir de 40 min, rechargement 20 min) : désigner un joueur visé à 30 blocs. S'il a tué quelqu'un dans les 10 dernières minutes : 30 s plus tard (signal, compte à rebours visible), il prend un « accident » de 40 % de ses cœurs actuels (2 cœurs au minimum), mortel s'il a 3 cœurs ou moins. Sinon, Ayatsuji perd 2 cœurs pendant 20 min.
  - Au départ : connaît Tsujimura (si elle est en jeu).
  - Éveil : 2 Accusations réussies → rechargement 20 → 15 min.
- **Tsujimura** — ★☆☆ Discret — Garde du corps — 10 cœurs. Objet *Montre* (horloge).
  - *Ombre de mouton* (passif, 1 fois par épisode) : quand un joueur la frappe alors qu'elle a 4 cœurs ou moins, son ombre le frappe (2 cœurs, Lenteur I 3 s).
  - *Rejoindre* (menu, 1 fois par épisode) : téléportation vers Ayatsuji après 3 s d'immobilité. S'il est mort ou absent : vers Taneda.
  - Si Ayatsuji meurt : elle hérite d'une Accusation.
  - Éveil (facile) : rester 10 min cumulées à moins de 20 blocs d'Ayatsuji ou de Taneda → +2 cœurs permanents.

### SOLOS — 12 cœurs ; gagnent seuls (sauf duo Rimbaud-Verlaine)

- **Shibusawa** — ★★★ Fort — Collectionneur — 12 cœurs. Objet *Crâne* (tête de squelette).
  - Passif *Collection* : chaque kill → un Cristal de pouvoir (+1 cœur permanent, 3 au maximum).
  - Passif *Ennui* : +15 % de dégâts tant qu'il a tué quelqu'un dans les 30 dernières minutes.
  - *Dead Apple* (menu, 1 fois par partie, à partir de 40 min) : il déclenche l'événement Dead Apple (Brouillard) centré sur lui ; il n'y subit aucun effet.
  - Éveil : 3 Cristaux → la Dead Apple peut être déclenchée une deuxième fois.
- **Verlaine** — ★★★ Fort — Assassin gravité — 12 cœurs. Objet *Étoile noire* (étoile du Nether).
  - *Écrasement* (menu) : le joueur visé à 15 blocs est plaqué (Lenteur III 2 s) et prend 1,5 cœur (signal). Rechargement 3 min.
  - Passif *Pas de l'assassin* : aucun dégât de chute, Saut amélioré I permanent.
  - Passif *Assassin parfait* : un kill sans aucun autre joueur à moins de 30 blocs est annoncé 2 min plus tard, sans tueur (les enquêtes renvoient « ??? »).
  - Duo *Les partenaires* (Rimbaud).
  - Éveil : 2 Assassinats parfaits → +1 cœur permanent.
- **Rimbaud** — ★★★ Fort — Duelliste — 12 cœurs. Objet *Gant* (cuir).
  - *Sous-espace* (menu) : une bulle de 8 blocs de rayon pendant 20 s ; personne ne peut entrer ni sortir (les joueurs sont repoussés au bord). Rechargement 8 min.
  - *Couloir* (menu) : téléportation de 12 blocs vers l'avant. Rechargement 2 min.
  - Passif *Frileux* : −15 % de dégâts subis en armure complète (n'importe quel métal).
  - Duo *Les partenaires* (Verlaine).
  - Éveil : gagner 2 duels dans le Sous-espace → la bulle dure 30 s.
- **Apôtre bleu** — ★★☆ Moyen — Pyromane/manipulatrice — 12 cœurs. Objet *Lettre bleue* (papier).
  - *Incendie bleu* (menu) : zone de 4 blocs autour d'elle : 1 cœur et 4 s en feu. Rechargement 3 min.
  - Passif *Flammes bleues* : immunisée au feu ; +20 % de dégâts contre les joueurs en feu.
  - *Lettres bleues* (menu, 2 fois par épisode) : un message anonyme à un joueur précis.
  - Éveil : mettre le feu à 5 joueurs → l'Incendie fait 1,5 cœur.
- **Rokuzo** — ★☆☆ Discret — Informateur survivant — 10 cœurs. Objet *Ordinateur* (carte vierge).
  - Condition de victoire : **il gagne s'il est en vie à la fin de la partie, quel que soit le camp gagnant.** Il ne bloque pas la fin de partie.
  - *Piratage* (menu, 3 fois par partie) : immobile 10 s à moins de 30 blocs → le rôle de la cible.
  - *Fichier compromettant* (menu, 1 fois par partie) : envoyer à un joueur une fausse info (rôle, camp) qui apparaît comme une vraie info dans son Journal.
  - Éveil (facile) : survivre jusqu'à la 80e minute → +2 cœurs permanents.

## 6. Duos (Liens) — 8 au total, dont 2 optionnels

Remplissage : à moins de 15 blocs l'un de l'autre, 10 min cumulées. À 50 % : pseudo du partenaire. À 100 % : pouvoir de duo.

| Duo | Pouvoir à 100 % |
|---|---|
| Double Noir (Dazai + Chûya) | Dazai peut stopper la perte de cœurs d'Arahabaki (voir Chûya). Les deux gagnent +10 % de dégâts quand ils sont à moins de 15 blocs. |
| Shin Soukoku (Atsuchi + Akutagawa) — camps opposés | Ils peuvent signer une trêve (menu, les deux doivent accepter) : +15 % de dégâts à moins de 15 blocs l'un de l'autre, et ils ne peuvent plus se blesser. Fin de la trêve à 100 min. |
| Main tendue (Atsuchi + Kyôka) | Kyôka peut rejoindre l'Agence (voir Kyôka). |
| Fratrie Tanizaki (Tanizaki + Naomi) | Naomi devient invisible en même temps que Tanizaki lors de la Neige légère. |
| Fermiers de la Guilde (John S. + Lovecraft) | Les Vignes de John immobilisent 3 s au lieu de 2 s ; Lovecraft gagne 1 grappe par épisode. |
| Les partenaires (Rimbaud + Verlaine) | Ils peuvent gagner ensemble (une seule équipe solo). |
| Rivaux détectives (Ranpo + Poe) | Chacun apprend le camp de l'autre ; le premier qui fait tuer l'autre (info qui mène au kill) gagne 2 Pages. *Duo optionnel, rivalité.* |
| Les amis du Lupin (Dazai + Ango) | 1 fois par épisode, ils s'échangent une info de leur Journal. |

## 7. Ce qui disparaît

- La conversion de Lucy, le vol d'objets (Karl, Gogol, Tachihara, Shibusawa), la double victoire de Fukuchi, Dazai qui change de camp, le Livre qui fait changer de camp.
- Le Virus Cannibalisme en règle globale : il devient une capacité de Fyodor.
- Les Éveils à 2 étapes : un seul objectif par rôle.
- Les pages de Kunikida (elles deviennent des **Feuilles**).
- La perte de contrôle qui frappe les alliés (Atsuchi) : elle est remplacée par l'annonce de sa position.
- Marcher au plafond (Verlaine) et le lit de jour (Katai, Mark Twain).
- La sous-page « La prime » : la prime devient une règle globale de 3 lignes.
