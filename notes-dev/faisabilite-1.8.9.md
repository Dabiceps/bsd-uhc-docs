# Faisabilité technique — Spigot 1.8.8 / clients 1.8.9

> Document interne pour les développeurs du plugin (non publié sur le GitBook). Il accompagne `cadre-equilibrage.md` et les pages de `v2/`.
> Légende des difficultés : **facile** (quelques dizaines de lignes avec les briques), **moyen** (une classe dédiée, cas limites à gérer), **lourd** (gros travail, risque de bugs ou de charge serveur).
> Rappel : l'API Bukkit de la 1.8.8 est ancienne. Tout ce qui est écrit « NMS » demande les classes `net.minecraft.server.v1_8_R3` ; « ProtocolLib » est la seule dépendance externe conseillée.

## 1. Briques communes (à coder une fois)

| Id | Brique | Implémentation | API |
|---|---|---|---|
| B1 | **Pourcentages de dégâts** | Un seul écouteur `EntityDamageByEntityEvent` (priorité HIGH) calcule : dégâts de l'arme → somme des bonus de l'attaquant (plafonnés −40 / +50 %) → somme des réductions du défenseur (plafonnées −40 / +30 %) → armure. Chaque joueur a une liste de modificateurs `{source, pourcentage, catégorie, expiration}`. On n'utilise jamais `PotionEffectType.INCREASE_DAMAGE` ni `DAMAGE_RESISTANCE`. | Bukkit : `EntityDamageEvent.setDamage()`, `DamageModifier`. |
| B1b | **Dégâts de pouvoir fixes** | `target.damage(x, source)` avec un marqueur (metadata) ; dans l'écouteur, on met les modificateurs `ARMOR`, `RESISTANCE` et `MAGIC` à 0 pour ignorer l'armure, on applique les % de Force et de Résistance, puis le plafond de 2 cœurs (4 PV). Cela garde l'attribution du kill et l'animation de coup. | Bukkit : `setDamage(DamageModifier, double)`. |
| B2 | **Vitesse / Lenteur** | `setWalkSpeed(0,2 × (1 + somme))` recalculé à chaque changement ; plafond −50 % / +40 %. « Plaqué » (Lenteur III) = −50 % + Saut négatif (`PotionEffectType.JUMP` amplificateur 128, durée courte) pour bloquer le saut. Le sprint modifie le champ de vision : acceptable. | Bukkit : `Player#setWalkSpeed` (−1 à 1). |
| B3 | **Fausse barre de boss** (jauges) | Un Wither invisible (NMS `EntityWither`, `setInvisible`, `setCustomName`) envoyé au seul joueur concerné par `PacketPlayOutSpawnEntityLiving`, téléporté à ~20 blocs devant ses yeux toutes les 5 à 10 ticks (`PacketPlayOutEntityTeleport`), vie mise à jour par `PacketPlayOutEntityMetadata`. Une seule jauge par joueur. Attention au Wither qui se voit derrière le joueur en cas de lag : le réenvoyer à chaque changement de monde. | NMS ou ProtocolLib. |
| B4 | **Action bar et titres** | `PacketPlayOutChat` avec `byte 2` pour l'action bar ; `PacketPlayOutTitle` (TITLE, SUBTITLE, TIMES). Spigot 1.8.8 n'a pas `Player#sendTitle`. L'action bar disparaît après ~2 s : la renvoyer toutes les 40 ticks pour les affichages continus. | NMS. |
| B5 | **Scoreboard par joueur** | Un `Scoreboard` privé par joueur (affichage des effets, rechargements, Feuilles, Dollars, Pages, Lien). Limite 16 caractères par ligne : utiliser des équipes avec préfixe/suffixe (jusqu'à 48 caractères) et mettre à jour sans recréer les lignes pour éviter le clignotement. | Bukkit : `ScoreboardManager`, `Team`. |
| B5b | **Pseudos masqués** | Option d'équipe `nameTagVisibility = never`. L'API Bukkit 1.8.8 n'expose **pas** `Team.setOption` (ajouté en 1.9) : passer par `PacketPlayOutScoreboardTeam` / `ScoreboardTeam.setNameTagVisibility(EnumNameTagVisibility.NEVER)` en NMS. Masquer pour tous = une équipe commune (Gin, Pleine Lune, Dead Apple). Masquer « seulement pour certains » (Jōno « Aveugle ») = dans son scoreboard privé, tous les joueurs sont dans une équipe `NEVER`. Remplacer un pseudo (Mirage de Tanizaki) : pas faisable proprement avec les équipes ; voir risque R3. | NMS ; ProtocolLib optionnel. |
| B6 | **Invisibilité, armure comprise** | Effet `INVISIBILITY` sans particules, **plus** annulation des paquets `ENTITY_EQUIPMENT` envoyés aux autres joueurs (5 emplacements : main + 4 pièces) et renvoi de l'équipement réel à la fin. Intercepter aussi `NAMED_ENTITY_SPAWN` : un joueur qui entre dans la portée pendant l'invisibilité doit recevoir un équipement vide. Masquer les particules de potion (`ambient=false`, `particles=false`). Limiter à Tanizaki, Jōno, Naomi (duo). | ProtocolLib (`PacketType.Play.Server.ENTITY_EQUIPMENT`) ou NMS. |
| B7 | **Raycast « joueur visé »** | Depuis `getEyeLocation()`, avancer par pas de 0,5 bloc jusqu'à la portée ; arrêter sur un bloc solide ; à chaque pas, chercher les joueurs dont la boîte (`BoundingBox` calculée à la main : ±0,3 en X/Z, 1,8 en Y) contient le point. Retourner le plus proche. Utiliser `getNearbyEntities` une seule fois au départ pour limiter le coût. | Bukkit. |
| B8 | **Signal** | À T−1 s : `world.playSound` (par exemple `ENDERMAN_TELEPORT`) et `world.spigot().playEffect(...)` (particules de zone). À T : calculer les victimes dans la zone **à ce moment-là** (pas à T−1 s). Une classe `DelayedHit(zone, dégâts, source)` que toutes les capacités à distance réutilisent. | Bukkit/Spigot : `World.Spigot#playEffect`. |
| B9 | **Murs temporaires restaurés** | Liste de `BlockState` mémorisés avant de poser les blocs ; restauration par tâche planifiée ; n'écrase jamais coffres, autel du Livre, bloc occupé par un joueur ; restauration forcée à l'arrêt du serveur (`onDisable`) et au crash (fichier de sauvegarde). Utilisé par Ivan (Muraille), Evasion de Meursault (porte), Café, antennes. Ne pas utiliser `sendBlockChange` : les murs doivent être réels. | Bukkit : `Block#setType`, `BlockState`. |
| B10 | **Monde séparé pour les salles** | Monde `bsd_salles` (générateur vide). Plusieurs copies de la salle à 4 portes, espacées de 200 blocs, créées par code (coller une structure). Un `ChamberSession(cible, retour, expiration)`. Une des 4 portes (tirée au hasard par copie) est une région de sortie. Gérer : déconnexion (retour à la reconnexion), mort impossible (PvP coupé), capacités coupées, chargement de chunks. | Bukkit : `WorldCreator`, `Player#teleport`. |
| B11 | **Tampon de positions et de PV** | Un tampon circulaire de 20 entrées `{Location, santé}` par joueur concerné (Fukuchi seulement), rempli par une tâche toutes les 5 ticks. Retour = téléportation à l'entrée la plus ancienne + `setHealth` ; remettre `fallDistance` à 0. | Bukkit. |
| B12 | **Objets marqués (NBT)** | Lore caché (`§0` + UUID) ou NBT via NMS (`NBTTagCompound`). Sert à : objets de pouvoir (incassables, non jetables), objets perdus à la mort (Ango), Pages (papier renommé impossible à crafter). Incassable = `ItemMeta.spigot().setUnbreakable(true)` + `ItemFlag`. | Spigot `ItemMeta.Spigot`, NMS. |
| B13 | **Menus en inventaire** | Clic droit sur l'objet de pouvoir → `Inventory` personnalisé ; `InventoryClickEvent` annulé ; sous-menus (Pages, Journal, Éveil). Le Journal est une liste par joueur affichée dans un livre signé ou dans le menu. | Bukkit. |
| B14 | **Rechargements** | `Map<UUID, Map<Capacité, Long>>` avec horodatage de fin ; réduction −25 % = multiplier la durée à l'enregistrement ; remise à zéro (Dead Apple, 3 Pages). Affichage par B5. | Bukkit. |
| B15 | **Service d'infos, brouillage, Annulation** | Une seule classe `InfoService` : `getAura`, `getCamp`, `getRole`, `getSuspects`. Elle consulte `isBrouillé(cible)` (Tanizaki, Mushitarō, Verlaine) ou `isAnnulé(cible)` (Dazai) et renvoie « ??? » ; Ranpo contourne le brouillage. Toute capacité d'info passe par là. Idem pour les effets négatifs : une façade `PowerEffects.apply(cible, effet)` vérifie l'Annulation de Dazai, la Garde de Kyôka, la Parade, etc. | Code plugin. |
| B16 | **Projections, bonds, grappins** | `setVelocity` (un vecteur, ≤ 4 de norme en 1.8 sinon le client le limite) ; pour 8 à 12 blocs, plusieurs impulsions sur 2-3 ticks ou téléportation animée. Chute annulée par `EntityDamageEvent` (FALL) pour Chûya, Verlaine, Ciel Casino. | Bukkit. |
| B17 | **Invocations** | Mobs nommés (`CustomName`), vie et dégâts fixés (`setMaxHealth`, NMS pour les dégâts d'attaque), cible forcée sur « le dernier joueur frappé » : `EntityTargetEvent` annulé si la cible n'est pas la bonne ; suppression à l'expiration. Squelettes : annuler leur ciblage normal et tirer à la main (`launchProjectile(Arrow.class)`) pour des flèches de dégâts fixes. | Bukkit + NMS (`PathfinderGoal`) si besoin. |
| B18 | **Compteurs d'Éveil** | Une interface `Awakening` avec un compteur, une condition de réussite et une récompense ; les capacités appellent `awakening.notify(événement)`. Les rôles n'ont pas de logique d'Éveil propre. | Code plugin. |
| B19 | **Liens (duos)** | Tâche par seconde : pour chaque paire de joueurs présents, si distance < 15 → +1 s ; 50 % (300 s) : message ; 100 % (600 s) : drapeau. Indépendant des rôles. | Bukkit. |
| B20 | **Ressources** | Feuilles, Dollars, citrons, grappes : compteurs en mémoire + objets visibles dans l'inventaire si besoin (grappes, citrons = objets nommés). | Bukkit. |
| B21 | **Zones de dégâts** | `getNearbyEntities` + distance sphérique ; filtrer spectateurs, Café, joueurs en salle, PvP coupé. Toujours via B8 et B1b. | Bukkit. |
| B22 | **Missions et Dossiers** | Un `MissionManager` par camp : tirage, annonce, objets-compteurs écoutant les événements (kills, dégâts, Pages ramassées, minerais minés, temps dans une région). | Bukkit. |

## 2. Tous les rôles

Colonne « Briques » : numéros de la section 1.

### Agence

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Fukazawa | Loup d'argent : test « aucun autre joueur à 10 blocs » avant chaque coup, +20 %. Iaïdo : drapeau 2 s ; le coup reçu est annulé, 2 PV à l'attaquant, Lenteur I. Tous les hommes : modificateur −25 % de rechargements sur un allié proche + drapeau « jauge verrouillée » lu par la jauge du Tigre. | moyen | B1, B1b, B2, B14 |
| Dazai | Annulation = façade B15. Toucher : enregistrer un statut « objet bloqué 60 s » (menu refusé) + couper les effets en cours (chaque capacité à durée expose `cancel()`). Cerveau : cumul de 30 s de proximité. Plan : une prédiction stockée, vérifiée dans l'événement de mort. Pas de noyade : annuler `DROWNING`. | moyen | B13, B15, B18 |
| Kunikida | 4 gadgets déclenchés depuis le menu : flash = zone de Cécité ; grappin = `setVelocity` vers le bloc visé (raycast bloc) ; fil de fer = Lenteur II ; Derringer = B8 + B1b. Feuilles : compteur + tâche. Planning : tirage de 6 à 8 objectifs avec compteurs simples. | moyen | B2, B7, B8, B16, B20 |
| Yosano | Coup sur un joueur à 4 cœurs ou moins : annuler les dégâts, Lenteur III 2 s, puis `setHealth(max)`. Médecin : modificateur +20 % 15 s. Autopsie : fenêtre de 60 s à moins de 20 blocs d'une mort, lue dans l'événement de mort. | facile | B1, B2, B13 |
| Tanizaki | Neige légère : B6 pendant 12 s, rompue au premier coup (+25 %). Mirage : remplacement de pseudo (voir R3). Sasameyuki : drapeau « brouillé » permanent. | lourd | B5b, B6, B15 |
| Naomi | Fiche du personnel : tirage au début de chaque épisode dans la liste des membres inconnus. Ravitaillement : `addItem(pomme d'or)`. Vengeance : écoute de la mort de Tanizaki. Duo : B6 déclenché en même temps. | facile | B6, B13, B19 |
| Ranpo | Super Déduction : liste de 3 pseudos (le tueur + 2 au hasard parmi les vivants proches ; jamais brouillée). Élémentaire : comparaison de camps. −15 % de dégâts : modificateur permanent. | facile | B1, B13, B15 |
| Atsuchi | Jauge du Tigre (B3) : +5 % par cœur perdu (écoute des dégâts), +2 %/min la nuit (`world.getTime()`). Transformation : modificateurs +20 % et +15 % vitesse + régénération par tâche. À 100 % : déclenchement forcé + annonce globale. Bond : `setVelocity`. | moyen | B1, B2, B3, B16 |
| Kenji | Faim ≤ 6 : lire `getFoodLevel()` à chaque coup ; recul nul = remettre `setVelocity(0)` au tick suivant. Botte de foin : `FallingBlock` (`HAY_BLOCK`) ; `EntityChangeBlockEvent` annulé, dégâts en zone au point d'impact. Animal tué : `EntityDeathEvent` ajoute un pain. | moyen | B1, B1b, B16 |
| Katai | Piratage : tâche de 20 s vérifiant accroupi + immobile + distance + non frappé ; particules visibles. Caméras : position arrondie à 50 blocs. Hikikomori : test du ciel (`getHighestBlockYAt` ou lumière du ciel). Éveil : temps passé à y < 40. | moyen | B1, B13, B15 |
| Mushitarō | Effacer les traces : statut « brouillé » sur la cible pendant 10 min, qui s'étend au kill (le tueur est « ??? »). Scène de crime : mémoriser le camp du tueur à chaque mort pendant 10 min. | facile | B13, B15 |
| Haruno | Recensement : comptage par camp. Standard : message anonyme (saisie au chat, 80 caractères) envoyé aux membres. | facile | B4, B13, B15 |

### Mafia Portuaire

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Ogai | Élise : zombie bébé (`setBaby`), 20 PV, ne brûle pas, cible forcée, 1 cœur par coup (dégâts fixes). Chirurgie : soin de 3 cœurs sur coup allié. Promotion : drapeau Cadre + `setMaxHealth(+2)`. | moyen | B13, B17 |
| Chûya | Gravité : zone de 6 blocs, Lenteur III, B8. Saut : `setVelocity`. Corruption : jauge B3 +25 % par capacité ; Arahabaki : modificateurs +35 %, rechargements à 0, perte de 1 cœur toutes les 4 s (tâche). Duo : le coup de Bandages de Dazai arrête la tâche. Chute annulée. | moyen | B1, B2, B3, B8, B14, B16, B19 |
| Akutagawa | Jauge de Rashōmon (B3) : +10 %/30 s, +5 %/coup. Crocs : B7 puis tirage de 6 blocs par `setVelocity` vers lui. Dévoreur : drapeau « invulnérable » 2 s (annuler tous les dégâts). Trêve avec Atsuchi : liste « ne se blessent pas ». | moyen | B1, B3, B7, B8, B16, B19 |
| Kôyô | Démon doré : zone de 3 blocs visée (raycast sol), B8, 2 cœurs. Interrogatoire : test des PV de la cible au coup. Prévenue si Kyôka change de camp. | facile | B7, B8, B15, B21 |
| Gin | Coup dans le dos : angle entre le regard de la cible et le vecteur attaquant→cible < 60°. Masquée : B5b. Filature : cumul de 90 s à moins de 20 blocs. | moyen | B1, B5b, B15 |
| Kyôka | Démon Neige : raycast puis `setVelocity` sur 6 blocs, dégâts à l'impact, B8. Garde : drapeau « prochain coup annulé » 5 s. Changement de camp : modification du camp du joueur et notification. | moyen | B7, B8, B14, B16 |
| Hirotsu | Camélia : `setVelocity` fort, puis vérification de collision (vitesse brutalement nulle) → +1 cœur. Vieux loup : annuler le recul (velocity remise à 0). | moyen | B1b, B16 |
| Tachihara | Aimant : joueurs en armure fer/diamant dans 8 blocs, `setVelocity` vers lui, Lenteur I. Pluie de ferraille : B8. Agent double : menu à la 60e minute (tâche de temps), connaît Fukuchi si les Chiens existent. | moyen | B2, B8, B13, B16 |
| Q | Dogra Magra : sur dégâts reçus, marquer l'attaquant 5 min. Poupée : zone « tous les marqués à 30 blocs » + Cécité/Nausée vanilla + 1 cœur (B8). À sa mort : 2 cœurs aux marqués. | facile | B1b, B8 |
| Oda | Flawless : un drapeau « esquive prête » rechargé toutes les 2 min ; l'événement de dégâts est annulé et l'action bar signale. Serment : si les dégâts le tuent, le ramener à 1 PV (½ cœur) ; suivi des joueurs frappés pendant 15 s pour donner la Page. Curry : modificateur +20 % et régénération. | moyen | B1, B4, B20 |
| Higuchi | Rafale : 5 flèches (`launchProjectile`) en éventail, dégâts fixes d'½ cœur par flèche. Radio : coordonnées exactes. Dévouée : test de proximité + PV d'un allié connu. | facile | B1b, B13 |
| Motojirō | Citron : `Snowball` renommée ; `ProjectileHitEvent` → compte à rebours de 1,5 s → dégâts de zone sans explosion réelle (effet visuel `EXPLOSION_LARGE`). Immunité aux explosions. Réapprovisionnement par tâche. | facile | B8, B20, B21 |
| Mafieux à la bombe | Colis : on marque un coffre posé (métadonnée sur le bloc, sauvegardée) ; `InventoryOpenEvent` / `PlayerInteractEvent` sur ce coffre → dégâts de zone sans casser de bloc. Détonation à distance : menu. | moyen | B8, B12, B13 |
| Lézard Noir | Fusil : arc incassable avec Puissance I. Escouade : modificateur +10 % par Lézard/Hirotsu proche. Couverture : −15 % sur un allié. | facile | B1, B12 |

### Guilde

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Francis | Dollars : compteur, scoreboard. Dépense : trois modificateurs 20 s. Boutique : `addItem`. Investissement : transfert différé, remboursement à l'épisode suivant. | facile | B1, B2, B5, B20 |
| Lovecraft | Somnolent : position inchangée 20 s (comparer la position, pas la caméra) → Cécité + Lenteur II ; réveil au mouvement de souris (variation de yaw/pitch dans `PlayerMoveEvent`) ou au coup. Tentacule : raycast + `setVelocity` vers lui. Vraie forme : modificateur −40 %, recul annulé. | moyen | B1, B2, B7, B16 |
| Lucy | Chambre d'Anne : au coup, téléporter la cible dans une salle (B10), mémoriser le retour, rendre à la sortie ou à 20 s. Chambre de secours : même mécanique sur elle + soin. | lourd | B10, B14 |
| Margaret M. | Bourrasque : cône (produit scalaire avec la direction du regard), `setVelocity` de 6 blocs. Vent porteur : vitesse +30 % aux alliés. Fierté : Absorption à la mort d'un joueur qu'elle a tué. | facile | B2, B16 |
| Nathaniel | Jauge du Sang (B3) : +5 % par cœur perdu ou infligé. Lettre : modificateur « dégâts subis +15 % » sur la cible 20 s. Lance : projectile à vitesse fixe + B8. Confession : mémoire des joueurs frappés (5 min). | moyen | B1, B1b, B3, B7, B8 |
| Poe | Le Roman : B10 avec une durée de 15 s. Karl : un `Ocelot` apprivoisé (compagnon ne bougeant pas) ; Fouille = lecture de l'inventaire cible dans un menu (B13) sans rien retirer. | lourd | B10, B13, B17 |
| Louisa | Pion : `setCompassTarget` rafraîchi toutes les 20 ticks pendant 5 min (la cible doit être « visible »). Analyse : comptage par camp à 100 blocs. Stratège : modificateur +10 % aux alliés connus à 15 blocs. | facile | B1, B13, B15 |
| Mark Twain | Huck et Tom : 2 squelettes nommés qui tirent uniquement sur la dernière cible (flèches à dégâts fixes, B17). Paresseux : Régénération I si accroupi et immobile 5 s hors combat. | moyen | B1b, B17 |
| John S. | Vignes : zone, immobilisation 2 s (Lenteur III + saut bloqué), puis 1 cœur. Vendanges : 3 objets « grappe » (pastèque renommée) qui donnent Régénération I. Duo : paramètre de durée 3 s. | facile | B2, B8, B20, B21 |

### Chiens de Chasse

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Fukuchi | Retour : B11. Tranchant : mémoriser la position de la cible au coup, B8 à T+3 s, 2 cœurs. Kamui : camp secret côté serveur, aura « gentil » affichée. | moyen | B8, B11, B15 |
| Tetchō | Taille : 1 s de préparation puis ruée de 8 blocs (déplacements successifs par tâche ; détection des joueurs traversés). Parade : drapeau 1 s, renvoi d'1 cœur. Boussole : `setCompassTarget` aléatoire. | moyen | B1b, B16 |
| Teruko | Vieillir : deux modificateurs de −15 % pendant 20 s au coup. Rajeunir : Absorption 2 cœurs 1 min. Sadique : écoute des morts « vieillis ». | facile | B1, B2 |
| Jōno | Battements : boussole vers le plus proche (<60 blocs), son de cœur (`playSound` répété). Mensonge : camp. Ombre : B6 5 s. Aveugle : B5b dans son scoreboard privé. | lourd | B5b, B6, B15 |

### Décomposition des Anges

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Fyodor | Châtiment : marque 60 s (titre + particules violettes visibles par la cible) ; écoute des PV ≤ 4 PV → mort (`setHealth(0)` avec source) ; retrait de la marque si la cible frappe Fyodor ou mange une pomme d'or. Lecture : mémoire des coups. Cannibalisme : condition de présence, perte de `maxHealth` toutes les 10 min, fin sur mort. | moyen | B4, B13, B15 |
| Bram | Scellé : −30 % avant 40 min. Morsure : 10 s après, la cible rejoint la Décomposition (règle Vampires). Appel du sang : coordonnées. Régénération nocturne. | moyen | B1, B13 |
| Gogol | Portails : deux zones d'activation (région de 1 bloc, particules `PORTAL`), téléportation à l'entrée, durée de 30 s. Échange : B7 puis échange de `Location`. Liberté : changement de camp + `maxHealth`. | moyen | B7, B13 |
| Sigma | Échange : révèle les rôles dans les deux sens. Casino : une pomme d'or par épisode. Sans passé : indicateur dans l'annonce de mort. Éveil : Résistance I conditionnée au nombre de pommes (réévaluée à chaque changement d'inventaire). | facile | B1, B15 |
| Ivan | Muraille : B9 en 5 × 3 devant lui, 15 s. Pics : zone de 2 blocs, B8. Dévoué : test de distance à Fyodor, sinon +15 %. | moyen | B1, B8, B9 |
| Pouchkine | Peste : statut d'infection par joueur (−½ cœur toutes les 30 s, 2 cœurs au maximum, annulé par une pomme d'or). Diagnostic : liste. | facile | B13, B21 |

### Section spéciale

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Taneda | Décret : menu à 60 min, repli sur le camp le moins nombreux ; change le camp de victoire des membres de la Section. Archives : comparaison de camps. Cessez-le-feu : drapeau de zone PvP désactivé 30 s (écouteur de dégâts). | moyen | B13, B15 |
| Ango | Lecture : objets marqués (NBT/lore avec UUID du mort et du tueur), vérifiés quand il les tient. Agent triple : fausse réponse du service d'infos pendant 10 min. | moyen | B12, B15 |
| Ayatsuji | Accusation : raycast ; vérification du dernier kill (10 min) ; B8 ; « accident » = 40 % des PV actuels (2 cœurs minimum), mort si ≤ 3 cœurs ; sinon −2 cœurs temporaires (maxHealth). | moyen | B1b, B7, B8 |
| Tsujimura | Ombre de mouton : écouteur de dégâts avec condition de PV, dégâts 2 cœurs et Lenteur I. Rejoindre : 3 s d'immobilité puis téléportation. Héritage : débloque l'Accusation. | facile | B1b, B2 |

### Solos

| Rôle | Capacité → implémentation | Diff. | Briques |
|---|---|---|---|
| Shibusawa | Collection : +1 `maxHealth` par kill (3 maximum). Ennui : tampon des kills (30 min). Dead Apple : lance l'événement avec immunité pour lui (voir section 3). | moyen | B1, B13, voir événements |
| Verlaine | Écrasement : B7, B8, Lenteur III, 1,5 cœur. Saut amélioré permanent (potion infinie). Assassin parfait : vérifier « aucun joueur à 30 blocs », annonce différée de 2 min, enquête « ??? ». | moyen | B2, B8, B15 |
| Rimbaud | Sous-espace : sphère de 8 blocs ; chaque tick, les joueurs qui franchiraient la limite sont repoussés (`setVelocity` / téléportation au bord) ; ceux qui sont dedans à la création restent. Couloir : téléportation de 12 blocs (en s'arrêtant devant un bloc solide). Frileux : −15 % si armure complète. | moyen | B1, B16 |
| Apôtre bleu | Incendie : `setFireTicks(80)` + 1 cœur en zone. Flammes : immunité au feu, +20 % contre les joueurs en feu. Lettres : message anonyme. | facile | B1, B21 |
| Rokuzo | Piratage : même mécanique que Katai, 10 s. Fichier compromettant : insertion d'une entrée fausse dans le Journal de la cible, sans marqueur visible. Condition de victoire : vivant à la fin sans bloquer la fin de partie. | facile | B13, B15 |

## 3. Événements et mécaniques communes

| Mécanique | Implémentation | Diff. |
|---|---|---|
| **Pages du Livre** | Objets papier renommés, créés au sol (`dropItem`) à un point aléatoire ; position annoncée à 30 blocs près ; colonne de particules blanches (`playEffect` répété toutes les 10 ticks, rayon de vue limité) ; détection par `PlayerPickupItemEvent`. À la mort, les Pages tombent avec l'inventaire. Menu Pages (1/2/3 Pages) géré par B13. | moyen |
| **Le Livre** | Structure d'autel au centre ; objet « Livre » ramassable ; porteur : Lenteur I (B2) et colonne de particules dorées ; suivi des 3 min sans mort ; menu à 3 choix. *Ressusciter* : passer le mort de spectateur à survie, le téléporter à l'autel, restaurer son objet et son kit en fer, 6 cœurs. Retour 40 min plus tard (planification). Ne jamais bloquer le Livre dans un coffre ni sur l'autel (voir B9). | moyen |
| **Café Uzumaki** | Structure 15 × 15 collée au début ; région où PvP et capacités sont refusés (chaque capacité appelle `canUse()` qui vérifie la région) ; compteur de 3 min par joueur et par épisode ; expulsion par téléportation + Nausée 3 s ; fermeture programmée (90 min ou arrivée de la bordure). | moyen |
| **Liens** | B19. | facile |
| **Missions de camp** | B22 : tirage de 2 missions par épisode, menu de choix pour le chef, annonce au camp, récompenses (pommes d'or). Les missions « Racket / Monopole / Le Livre volé » comptent les Pages ramassées par camp ; « Ruée vers l'or » les diamants minés ; « Acquisition » le temps à moins de 50 blocs du centre ; « Patrouille » le temps dans le Café ; « Enquête » une prédiction de camp. | lourd (beaucoup de petits cas) |
| **Rumeurs** | Saisie au chat : le joueur choisit « Rumeur » dans le menu, son prochain message (60 caractères) est capturé via `AsyncPlayerChatEvent` puis diffusé en gris. Limite d'une par épisode. | facile |
| **Voix des morts** | Au début de chaque épisode (à partir du 3e), un menu de vote s'ouvre pour les spectateurs ; décompte à la fin du délai ; tirage au hasard sinon. | facile |
| **Dernières paroles** | Mort → 15 s d'écoute du chat du mort, coupé ensuite, message limité à 40 caractères, annoncé avec la mort. | facile |
| **Tête dorée** | Craft personnalisé : 8 lingots d'or autour d'une tête (`ShapedRecipe` avec `Material.SKULL_ITEM` data 3) ; effet à la consommation (clic droit, tâche). | facile |
| **Prime** | Annonce à l'attribution des rôles ; à la mort d'Atsuchi, 3 Pages au tueur (`getKiller()`). | facile |
| **Vampires** | Tâche de jour : un vampire à l'air libre en journée reçoit −15 % de vitesse (`getLightFromSky` et heure) ; Soif : +¼ cœur par coup d'arme ; rechargements ×1,5 ; mort de Bram → retour au camp d'origine (mémoriser ce camp). | moyen |
| **Dead Apple** | Brouillard : zone de 100 blocs, Cécité 1 s toutes les 10 s, B5b (pseudos masqués), objets de pouvoir désactivés (drapeau global). « Pouvoir » : un zombie par joueur, 24 PV, copie de son armure (NMS `setEquipment`), nom « Pouvoir de X », `EntityTargetEvent` pour qu'il ne cible que son propriétaire ; les autres joueurs ne peuvent pas le frapper (annuler leurs dégâts). Charge serveur : jusqu'à 50 zombies pendant 3 min, tolérable si l'IA est simple. | lourd |
| **L'assaut de Moby Dick** | Cercle de 25 blocs de particules (redstone via `playEffect`) qui avance lentement ; impacts aléatoires dans le cercle, 1 s de signal (B8), dégâts fixes sans casser de blocs ; trois antennes : région de 3 blocs, compteur de présence de 30 s par camp, arrêt quand les trois sont neutralisées. | moyen |
| **Avis de recherche** | Tirage de 3 joueurs de camps différents ; diffusion de leur position arrondie à 40 blocs toutes les 3 min ; récompenses à la mort ou en survie. | facile |
| **Le Ciel Casino** | Plateforme collée à Y ≈ 200 ; portail au sol (région) qui téléporte ; PvP coupé sur la plateforme ; menus de Roulette (tirage de nombre aléatoire) et de Table des secrets ; **dégâts de chute annulés** pendant 10 s à la redescente. | moyen |
| **Pleine Lune** | `world.setTime(18000)` figé 7 min (désactiver `doDaylightCycle` puis rétablir l'heure) ; B5b ; modificateurs : jauge du Tigre ×2, vampires +10 %. | facile |
| **Évasion de Meursault** | Structure de prison avec 4 coffres remplis ; porte posée et retirée par B9 ; 45 s de verrouillage après l'entrée du premier joueur. | moyen |
| **Le Dilemme du Clown** | Deux joueurs tirés au sort, messages privés ; écouteur de mort sur 10 min ; récompenses. | facile |
| **Black-out à Yokohama** | `world.setGameRuleValue("reducedDebugInfo", "true")` sur le monde principal pendant 5 min (la règle existe depuis la 1.8 et masque les coordonnées du F3 chez les clients 1.8.9), puis remise à `false`. Boussoles : `setCompassTarget` aléatoire chaque seconde. Scoreboard éteint : `setDisplaySlot(null)` puis rétablissement. Les capacités qui donnent une position (Higuchi, Katai, Louisa, Battements, Appel du sang, Avis de recherche, Atsuchi...) sont marquées « position » et refusées pendant l'événement. | moyen |
| **Largage du Gouvernement** | Coffre placé à une position annoncée au bout de 2 min, avec une animation de particules ; contenu fixe ; le premier qui l'ouvre prend tout (les autres joueurs voient le coffre se vider). | facile |
| **Salles hors carte** | B10. | lourd |
| **Cadres** | Drapeau Cadre + `maxHealth +2` ; notification à Ogai. | facile |
| **Décret** | Voir Taneda ; messages de fin de partie : la Section est comptée dans le camp soutenu. | facile |

## 4. Ce qui n'existe pas en 1.8.x et qui a été évité

- **Effets de potion** : Lévitation, Surbrillance (Glowing), Chute lente, Chance et Malchance (Luck), Tolérance... n'existent pas en 1.8 (ils arrivent en 1.9 et 1.10).
- **Combat et objets** : seconde main (offhand), bouclier, élytres, cooldown d'attaque (le combat 1.8 n'a pas de barre de recharge). Les capacités du type Iaïdo ou Parade passent donc par un menu ou un clic droit détecté par le plugin, pas par un bouclier.
- **Interface** : barre de boss native (remplacée par un Wither invisible, B3), `Player#sendTitle` et action bar de l'API (remplacés par NMS, B4), `Team#setOption` (B5b), `Player#spawnParticle` (on utilise `World.Spigot#playEffect`).
- **Commandes modernes** : `/execute`, `/function`, bossbar vanilla, tags : tout passe par le plugin.
- **Déjà retiré par la refonte** : marcher au plafond (Verlaine), se coucher de jour (Katai, Mark Twain).

**Vérification sur `v2/`** : une recherche textuelle de « Lévitation », « Surbrillance », « Glowing », « offhand », « bouclier », « chute lente » et « cooldown » ne trouve aucune occurrence dans les pages. Le mot « chance » n'apparaît que dans « une chance sur deux » (Roulette du Ciel Casino), sans rapport avec l'effet de potion. Les effets de potion utilisés par les pages (Cécité, Nausée, Invisibilité, Saut amélioré, Absorption, Résistance au feu, Faim) existent tous en 1.8. Aucune page n'a donc eu besoin d'être corrigée pour cette raison.

## 5. Risques et points à surveiller

- **R1 Pseudos masqués et scoreboard** : `nameTagVisibility` demande du NMS en 1.8.8 ; prévoir un module d'équipes qui gère aussi les couleurs et le friendly fire.
- **R2 Invisibilité (B6)** : les clients 1.8.9 affichent l'armure d'un joueur invisible tant que les paquets d'équipement ne sont pas filtrés ; tester le cas du joueur qui entre dans la portée (re-spawn) et le cas du joueur qui change d'objet en main.
- **R3 Mirage (Tanizaki)** : remplacer le pseudo affiché d'un joueur par celui d'un mort est **lourd** en 1.8 (il faut une équipe au nom, ou un paquet `PacketPlayOutPlayerInfo` avec le profil modifié, avec effets de bord sur la peau et le tab). Option plus simple : masquer le pseudo et afficher dans le chat/scoreboard un faux nom. À arbitrer.
- **R4 Salles hors carte** : monde séparé, copies multiples, déconnexions pendant une session, chargement de chunks : bien tester le retour au point de départ et la sortie par la bonne porte.
- **R5 Dead Apple** : jusqu'à 50 zombies avec armures copiées et ciblage forcé ; prévoir une limite et une IA simplifiée.
- **R6 Missions de camp** : beaucoup de petits compteurs ; commencer par un sous-ensemble (Protection, Arrestation, Assassinat, Racket, Ruée vers l'or, Mandat d'arrêt, Discorde) et ajouter les autres ensuite.
- **R7 Scoreboard (B5)** : limite de 16 caractères par ligne et clignotement ; utiliser préfixe/suffixe.
- **R8 Spigot 1.8.8 et clients 1.8.9** : certains paquets changent peu entre les deux, mais tester l'API NMS `v1_8_R3` avec un vrai client 1.8.9.
- **R9 Dazai (Annulation)** : toute capacité doit appeler la façade B15 ; un oubli crée un contournement. Écrire un test qui liste les capacités et vérifie l'appel.
- **R10 Vitesse** : `setWalkSpeed` ne se cumule pas avec les potions vanilla de Vitesse : n'autoriser aucune potion de Vitesse ou de Lenteur vanilla (ou les neutraliser).
