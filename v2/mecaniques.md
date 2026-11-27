---
description: >-
  Les règles communes à tous les rôles : objets, jauges, duos, missions, le
  Livre et les événements.
---

# Mécaniques

#### Les objets de pouvoir

À l'annonce des rôles, chaque joueur reçoit son objet de pouvoir (impossible à jeter ou à perdre). Un clic-droit ouvre son menu : on y choisit ses capacités, on y voit ses rechargements, son **Éveil**, ses **Pages du Livre**, et le **Journal**, qui garde toutes les infos reçues pendant la partie.

Certaines capacités se lancent directement en frappant ou en cliquant avec l'objet : c'est précisé dans chaque rôle.

**Signal** : toute capacité qui inflige des dégâts est annoncée par un son et des particules environ 1 seconde avant de frapper. Un joueur attentif peut l'esquiver.

#### L'échelle des effets

Le mode n'utilise aucun effet de potion de combat (en 1.8.9, la Force vanilla fait +130 % de dégâts). Tous les effets sont des pourcentages gérés par le plugin :

| Effet        | Niveau I                 | Niveau II           | Niveau III        |
| ------------ | ------------------------ | ------------------- | ----------------- |
| Force        | +20 % de dégâts infligés | +35 %               | —                 |
| Résistance   | −15 % de dégâts subis    | −30 %               | —                 |
| Faiblesse    | −15 % de dégâts infligés | −30 %               | —                 |
| Vitesse      | +15 % de vitesse         | +30 %               | —                 |
| Lenteur      | −15 % de vitesse         | −30 %               | −50 % (plaqué)    |
| Régénération | 1 demi-cœur / 3 s        | 1 demi-cœur / 1,5 s | 1 demi-cœur / 1 s |

* Les pourcentages d'une même catégorie s'additionnent.
* Plafonds : dégâts infligés entre −40 % et +50 % ; dégâts subis entre −40 % et +30 % ; vitesse entre −50 % et +40 %. Seule exception : la Vraie forme de Lovecraft (−50 %).
* Ordre de calcul : dégâts de l'arme (enchantements compris) → bonus de l'attaquant → réduction du défenseur → armure. Le plafond de 2 cœurs par coup de pouvoir s'applique en dernier.
* Les effets actifs s'affichent dans le scoreboard du joueur (⚔ dégâts, 🛡 protection, ➜ vitesse) avec leur durée. Cécité, Nausée et Invisibilité restent des effets vanilla.

#### Les jauges

Les pouvoirs les plus dangereux fonctionnent avec une jauge affichée en haut de l'écran (barre de boss : une seule par joueur, celle de son rôle). Elle se remplit selon les actions du joueur (dégâts subis, nuit, combats...) et permet de libérer un effet puissant. Mais une jauge qui déborde fait souvent perdre le contrôle : le Tigre d'Atsuchi, la Corruption de Chûya... Les autres compteurs (Lien, dollars, Satiété, Pages) sont dans le scoreboard.

#### Les infos et le brouillage

Il existe quatre types d'infos :

* **Pseudo** : une info certaine.
* **Liste de suspects** : trois pseudos, dont un seul est le bon.
* **Indice** : le camp d'un joueur, ou seulement son « aura » (gentil, méchant ou neutre).
* **Position** : des coordonnées, parfois approximatives.

**Brouillage** : certains rôles (Mushitarō, Tanizaki, Gin, Verlaine...) peuvent rendre un joueur brouillé. Une info qui le vise renvoie alors « ??? » ou un résultat faux, selon le rôle. Le Journal indique toujours qu'une info a pu être brouillée. Ranpo n'est jamais brouillé.

#### Les duos

Certains personnages sont liés par l'histoire. Quand les deux membres d'un duo restent à moins de 15 blocs l'un de l'autre, leur Lien se remplit (environ 10 minutes cumulées pour le remplir), même s'ils ne savent pas qui est l'autre.

* À 50 %, ils découvrent le pseudo de leur partenaire.
* À 100 %, ils débloquent leur pouvoir de duo (décrit dans leurs rôles).

Les duos : Double Noir (Dazai et Chûya), Shin Soukoku (Atsuchi et Akutagawa), La fratrie Tanizaki (Tanizaki et Naomi), Les Akutagawa (Akutagawa et Gin), Les rivaux détectives (Ranpo et Poe), Les amis du Lupin (Dazai et Ango), Les fermiers de la Guilde (John S. et Lovecraft), Les partenaires (Rimbaud et Verlaine).

#### Les missions de camp

Au début de chaque épisode, le chef de chaque camp reçoit un Dossier : un menu qui lui propose deux missions au hasard. La mission choisie est annoncée à tout le camp (sans révéler qui l'a choisie). Si elle est réussie avant la fin de l'épisode, chaque membre du camp encore en vie gagne une récompense (pomme d'or, info, effet temporaire...).

* **Agence** (Fukazawa) : les Enquêtes (démasquer le tueur d'un mort, protéger un joueur désigné...).
* **Mafia** (Ogai) : les Contrats (éliminer une cible, récolter un butin...).
* **Guilde** (Francis) : les Investissements (gagner une somme d'argent, acheter un joueur...).
* **Chiens de Chasse** (Fukuchi) : les Mandats d'arrêt (un joueur recherché dont la position est régulièrement révélée).
* **Décomposition** (Fyodor) : les Complots (vampiriser un joueur, monter deux camps l'un contre l'autre...).
* **Section spéciale** (Taneda) : la Surveillance (identifier correctement le camp de plusieurs joueurs).

#### L'Éveil

Chaque rôle a un **Éveil** : une quête personnelle en deux étapes, inspirée de l'arc du personnage dans l'anime, visible dans le menu de son objet.

* **Étape 1** : un objectif simple, faisable dès le premier épisode après l'annonce. Récompense : un petit bonus (pomme d'or, Page du Livre, info).
* **Étape 2** : un objectif lié à l'histoire (un autre personnage, un événement). Récompense : une capacité « éveillée », souvent utilisable une fois par partie.

Les rôles discrets ont un Éveil plus facile et une récompense plus forte. Les autres joueurs ne voient pas qu'un Éveil est réussi.

#### Les Pages du Livre

À partir de la 30e minute, des Pages du Livre apparaissent sur la carte : une par tranche de 10 joueurs vivants, à chaque épisode. Leur position est annoncée à 30 blocs près, et une colonne de particules blanches les rend visibles de loin. Un joueur qui meurt laisse tomber ses Pages. Menu « Pages » de l'objet de pouvoir :

| Coût               | Effet                                                  |
| ------------------ | ------------------------------------------------------ |
| 1 Page             | 1 pomme d'or                                           |
| 2 Pages            | l'aura d'un joueur frappé dans les 5 dernières minutes |
| 3 Pages            | tous ses rechargements réduits de moitié, une fois     |
| 3 Pages + le Livre | écrire immédiatement dans le Livre                     |

#### Le Livre

À la 75e minute, le Livre apparaît sur un autel au centre de la carte (annonce à tous les joueurs). Celui qui le ramasse brille et perd 15 % de vitesse tant qu'il le porte. S'il le garde 3 minutes sans mourir (ou immédiatement s'il possède 3 Pages), il peut y écrire une phrase (menu) :

* Ressusciter un allié mort, avec son rôle ;
* Révéler le camp de trois joueurs de son choix ;
* Réécrire son destin : rejoindre le camp de son choix (sauf un solo).

Le Livre disparaît ensuite et réapparaît 40 minutes plus tard. Si son porteur meurt avant, le Livre tombe au sol.

#### Le Café Uzumaki

Une petite structure neutre (15 × 15) près du centre, sous l'Agence comme dans l'anime. PvP et capacités désactivés à l'intérieur ; 3 minutes maximum par joueur et par épisode (ensuite, expulsion avec Nausée 3 secondes). On y négocie, on y échange, on y propose des pactes... ou on y ment. Le Café ferme à la 90e minute, ou quand la bordure l'atteint.

#### Rumeurs, Dernières paroles et voix des morts

* **Rumeurs** : une fois par épisode, chaque joueur peut publier une rumeur anonyme de 60 caractères (menu), affichée à tous en gris avec la mention « rumeur non vérifiée ». Les brouilleurs (Mushitarō, Tanizaki, Gin, Verlaine, Gogol) en ont deux par épisode.
* **Dernières paroles** : quand un joueur meurt, il a 15 secondes pour écrire un message de 40 caractères, diffusé à tous avec l'annonce de sa mort (sauf victimes de Verlaine en Assassin parfait ou joueurs effacés par Mushitarō).
* **Voix des morts** : au début de chaque épisode (à partir du 3e), les morts votent entre deux événements tirés au sort. Sans vote, l'événement est tiré au hasard.

#### Le Virus Cannibalisme _(saison 4)_

À la 40e minute, si Fyodor est en vie, Fukazawa et Ogai sont infectés. Ils reçoivent le pseudo l'un de l'autre et perdent 1 cœur permanent toutes les 10 minutes.

Le virus s'arrête (et les cœurs sont rendus) si l'un des deux tue l'autre (seul le survivant guérit), si Fyodor meurt, ou si l'un des deux meurt d'une autre manière.

#### L'épidémie vampirique _(saison 5)_

Bram peut transformer des joueurs en vampires. Un vampire rejoint la Décomposition, garde son objet de pouvoir (rechargements ×1,5) et ses effets permanents, inflige +15 % de dégâts la nuit, reçoit l'objet Soif et le pseudo de Bram (détails dans le rôle de Bram). Si Bram meurt, tous les vampires redeviennent humains et retrouvent leur camp. Dazai ne peut pas devenir vampire.

### Les événements

À partir de l'épisode 3, un événement aléatoire par épisode est choisi par les morts parmi deux propositions, et annoncé 60 secondes avant de commencer. Un même événement ne peut pas revenir deux épisodes de suite.

#### Dead Apple — le Brouillard

Une zone de brouillard de 120 blocs de rayon tombe sur un point aléatoire pendant 3 minutes (Cécité par pulsations, pseudos masqués). Dans la zone, les objets de pouvoir sont inutilisables et chaque joueur voit apparaître son **Pouvoir** : un zombie nommé « Pouvoir de \[pseudo] », avec une copie de son armure et 12 cœurs, qui n'attaque que lui (les autres ne peuvent pas le frapper). Vaincre son Pouvoir rapporte 1 Page et la **Maîtrise** : rechargements −25 % jusqu'à la fin de l'épisode. Si Shibusawa est en jeu, c'est lui qui déclenche cet événement.

#### L'assaut de Moby Dick

Une zone de bombardement (cercle de particules rouges de 25 blocs) traverse lentement la carte. Des impacts tombent avec 1 seconde d'avertissement (1,5 cœur, aucun bloc cassé). Trois antennes apparaissent : rester 30 secondes à côté d'une antenne la neutralise, et les trois neutralisées arrêtent l'assaut. Le camp qui en a neutralisé le plus gagne 1 pomme d'or par membre vivant. Si Francis est vivant, il peut dévier la baleine une fois.

#### Avis de recherche

Trois joueurs au hasard (de camps différents) deviennent Fugitifs pour l'épisode : leur position, à 40 blocs près, est diffusée toutes les 3 minutes. Tuer un Fugitif rapporte 1 Page et 1 pomme d'or. Un Fugitif qui survit à l'épisode gagne 1 cœur permanent et ne peut plus être tiré au sort.

#### Le Ciel Casino

Une plateforme apparaît 100 blocs au-dessus du centre pendant 5 minutes, accessible par un portail au sol. PvP désactivé. Roulette (miser 1 à 2 pommes d'or, une chance sur deux de doubler) et Table des secrets (1 Page contre l'aura d'un joueur tiré au hasard). Si Sigma est vivant, il touche une pomme d'or sur deux perdues à la roulette. Pas de dégâts de chute en redescendant.

#### Pleine Lune

La nuit suivante est forcée en pleine lune : les pseudos sont invisibles à plus de 20 blocs pour tout le monde, la jauge du Tigre se remplit deux fois plus vite, Gin et les vampires infligent +10 % de dégâts et Bram régénère deux fois plus vite.

#### Évasion de Meursault

Une prison apparaît à un endroit annoncé, avec 4 coffres (Pages, pommes d'or, flèches). Entrer referme la porte derrière soi pendant 60 secondes. Si Dazai et Fyodor y sont en même temps, ils reçoivent le pseudo l'un de l'autre.

#### Le Dilemme du Clown

Deux joueurs de camps différents sont secrètement liés (chacun reçoit le pseudo de l'autre). Pendant 10 minutes : si l'un meurt, l'autre gagne 2 cœurs permanents ; si les deux survivent, chacun gagne 1 Page. Si Gogol est en jeu, c'est lui qui choisit l'un des deux joueurs.
