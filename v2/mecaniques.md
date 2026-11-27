---
description: >-
  Les règles communes à tous les rôles : objets de pouvoir, effets, infos,
  duos, missions, Éveil, le Livre et les événements.
---

# Mécaniques

{% hint style="info" %}
Cette page contient toutes les règles **communes**. Les pages de rôles y renvoient par « (voir Mécaniques) » au lieu de répéter des exceptions.
{% endhint %}

## Les objets de pouvoir

À l'annonce des rôles, chaque joueur reçoit son **objet de pouvoir**. Il est incassable, ne peut pas être jeté ni rangé dans un coffre, et disparaît à la mort de son porteur.

* **Clic droit** sur l'objet : ouvre le menu du rôle (capacités, rechargements, Éveil, Pages, Journal).
* Certaines capacités se déclenchent **en frappant** avec l'objet ou d'un **clic droit** direct : c'est indiqué dans chaque rôle.
* Le **Journal** garde toutes les infos reçues pendant la partie.
* Les rechargements s'affichent dans le scoreboard.

## L'échelle des effets

Le mode n'utilise **aucun effet de potion de Force ou de Résistance** : en 1.8.9, la Force I vanilla fait +130 % de dégâts. Les effets sont des pourcentages gérés par le plugin.

| Effet        | Niveau I                 | Niveau II             | Niveau III        |
| ------------ | ------------------------ | --------------------- | ----------------- |
| Force        | +20 % de dégâts infligés | +35 %                 | —                 |
| Résistance   | −15 % de dégâts subis    | −30 %                 | —                 |
| Faiblesse    | −15 % de dégâts infligés | −30 %                 | —                 |
| Vitesse      | +15 % de vitesse         | +30 %                 | —                 |
| Lenteur      | −15 % de vitesse         | −30 %                 | −50 % (plaqué)    |
| Régénération | ½ cœur toutes les 3 s    | ½ cœur toutes les 1,5 s | ½ cœur par seconde |

* Les pourcentages d'une même catégorie s'additionnent.
* **Plafonds**, sans exception : dégâts infligés entre −40 % et +50 % ; dégâts subis entre −40 % et +30 % ; vitesse entre −50 % et +40 %.
* Ordre de calcul d'un coup d'arme : dégâts de l'arme (enchantements compris) → bonus de l'attaquant → réduction du défenseur → armure.
* Les effets actifs s'affichent dans le scoreboard (⚔ dégâts, 🛡 protection, ➜ vitesse) avec leur durée. Cécité, Nausée, Invisibilité, Saut amélioré et Absorption restent des effets vanilla.

## Les dégâts de pouvoir et le Signal

* Une capacité qui inflige des dégâts inflige un nombre **fixe** de cœurs. Elle ignore l'armure, mais pas les pourcentages de Force et de Résistance.
* **Plafond : 2 cœurs par coup de pouvoir**, après tous les calculs.
* **Signal** : toute capacité de dégâts **à distance ou de zone** est annoncée par un son et des particules **1 seconde avant** de frapper. Un joueur attentif peut l'esquiver. Les capacités qui se déclenchent en frappant n'ont pas de Signal.
* **Contrôles** : aucune immobilisation de plus de 3 s, aucun enfermement de plus de 20 s.

## Les jauges

Certains rôles ont une **jauge**, affichée en haut de l'écran sous forme de barre de boss : une seule par joueur. Elle se remplit selon les actions du joueur (dégâts, nuit, capacités...) et débloque un effet puissant. Une jauge pleine a souvent un prix : le Tigre d'Atsuchi s'éveille tout seul, l'Arahabaki de Chûya lui coûte des cœurs... Les autres compteurs (Feuilles, Dollars, Pages, Lien) sont dans le scoreboard.

## Les infos

Il existe cinq types d'infos, de la plus vague à la plus précise :

| Info | Ce qu'on apprend | Fréquence typique |
| --- | --- | --- |
| **Aura** | gentil, méchant ou neutre | courante |
| **Position** | des coordonnées, souvent à quelques dizaines de blocs près | courante |
| **Camp** | le camp exact d'un joueur | 1 par épisode, ou 2-3 par partie |
| **Liste de suspects** | 3 pseudos, dont un seul est le bon | rare |
| **Rôle** | le rôle exact d'un joueur | 1 à 3 par partie, avec un coût |

**Les auras** : 🟢 gentil = Agence, Chiens de Chasse ; 🔴 méchant = Mafia, Guilde, Décomposition (vampires compris) ; ⚪ neutre = Section spéciale, solos. Kamui (voir Fukuchi) apparaît **gentil**.

### Le brouillage

Un joueur **brouillé** est protégé : toute info qui le vise renvoie « **???** ». Le Journal précise alors que l'info a été brouillée. Seuls quelques rôles brouillent : Tanizaki (sur lui-même), Mushitarō, Verlaine (Assassin parfait). Ango (Agent triple) et Rokuzo (Fichier compromettant) peuvent, eux, donner une **fausse** info. **Ranpo n'est jamais brouillé.**

## Les règles globales

Ces règles s'appliquent partout. Les rôles ne les répètent pas.

* **Annulation (Dazai)** : Dazai est immunisé à tous les effets **négatifs** des capacités (contrôles, marques, malédictions, infection, morsure, enfermement) et à toutes les infos (« ??? »). Il subit normalement les dégâts de pouvoir. Aucune capacité ne peut le soigner.
* **Chefs** : Fukazawa, Ogai, Francis, Fukuchi, Fyodor et Taneda reçoivent le **Dossier de mission** de leur camp. Les chefs et les solos ne peuvent pas devenir vampires.
* **La Prime** : une prime de 7 milliards pèse sur le Tigre-garou. Celui qui tue **Atsuchi** gagne **3 Pages**. Tout le monde le sait dès l'annonce des rôles, mais personne ne sait qui est Atsuchi.
* **Les vampires** : Bram peut mordre un joueur (voir Bram). Le vampire **rejoint la Décomposition** (aura méchante). Il garde son rôle et son objet, mais ses rechargements sont ×1,5. Il connaît Bram et les autres vampires, et gagne **Soif** : chaque coup d'arme lui rend ¼ de cœur. Le jour, sous le ciel, il a Lenteur I. **Si Bram meurt, tous les vampires redeviennent humains et retrouvent leur camp d'origine.**
* **Cadres** : un mafieux promu Cadre par Ogai gagne +1 cœur permanent.
* **Le Décret** : à la 60e minute, Taneda choisit le camp soutenu par la Section spéciale (Agence, Mafia, Guilde ou Chiens de Chasse). S'il ne choisit pas ou s'il est mort, c'est le camp qui a le moins de joueurs vivants. Toute la Section gagne alors avec ce camp, et le choix est annoncé à ses membres.

## La mort

* À la mort d'un joueur, tout le monde voit son pseudo et son **rôle** (pas son camp). Exceptions : Sigma (rôle caché), Assassin parfait de Verlaine (annonce retardée).
* L'objet de pouvoir disparaît. L'inventaire tombe au sol, Pages comprises.
* **Dernières paroles** : le mort a 15 s pour écrire un message de 40 caractères, diffusé avec l'annonce de sa mort.
* **Tête dorée** : la tête du joueur tombe au sol. 8 lingots d'or autour de la tête donnent une Tête dorée (Régénération II 5 s + 2 cœurs d'Absorption).

## Les duos (Liens)

Certains personnages sont liés par l'histoire. Quand les deux membres d'un duo restent **à moins de 15 blocs** l'un de l'autre, leur **Lien** se remplit, même s'ils ne savent pas qui est l'autre. Il faut **10 minutes cumulées** pour le remplir.

* À **50 %** : chacun découvre le pseudo de son partenaire.
* À **100 %** : le pouvoir de duo se débloque.

| Duo | Pouvoir à 100 % |
| --- | --- |
| **Double Noir** (Dazai + Chûya) | +10 % de dégâts à moins de 15 blocs l'un de l'autre. Dazai peut stopper la perte de cœurs de l'Arahabaki de Chûya en le frappant avec ses Bandages. |
| **Shin Soukoku** (Atsuchi + Akutagawa) | Trêve possible (menu, les deux doivent accepter) : ils ne peuvent plus se blesser et gagnent +15 % de dégâts à moins de 15 blocs l'un de l'autre. La trêve prend fin à la 100e minute. |
| **Main tendue** (Atsuchi + Kyôka) | Kyôka peut choisir de rejoindre l'Agence (définitif). |
| **Fratrie Tanizaki** (Tanizaki + Naomi) | Naomi devient invisible en même temps que Tanizaki pendant sa Neige légère. |
| **Fermiers de la Guilde** (John S. + Lovecraft) | Les Vignes immobilisent 3 s au lieu de 2 s ; Lovecraft reçoit 1 grappe par épisode. |
| **Les partenaires** (Rimbaud + Verlaine) | Ils gagnent ensemble (une seule équipe solo). |
| **Rivaux détectives** (Ranpo + Poe) | Chacun apprend le camp de l'autre. Le premier qui fait tuer l'autre grâce à une info gagne 2 Pages (duo optionnel, rivalité). |
| **Les amis du Lupin** (Dazai + Ango) | Une fois par épisode, ils peuvent s'échanger une info de leur Journal. |

Un duo dont un membre est absent de la partie n'a simplement pas de Lien. Aucun rôle n'en dépend pour fonctionner.

## Les missions de camp

Au début de chaque épisode (à partir de l'annonce des rôles), le **chef** de chaque camp reçoit un **Dossier** : deux missions tirées au sort, parmi lesquelles il en choisit une. La mission choisie est annoncée à tout le camp, sans révéler qui l'a choisie. Si le chef est absent ou mort, un autre membre vivant reçoit le Dossier au hasard.

**Récompense** : si la mission est réussie avant la fin de l'épisode, **chaque membre vivant du camp gagne 1 pomme d'or**, sauf mention contraire.

| Camp | Missions |
| --- | --- |
| **Agence** : les Enquêtes | **Protection** : un membre tiré au sort (le chef apprend son pseudo) survit à l'épisode. · **Arrestation** : tuer un joueur d'aura méchante. · **Enquête** : le chef désigne (menu) le camp du prochain tueur ; s'il a raison, +1 info de camp au chef. · **Patrouille** : 3 membres différents passent chacun 1 min au Café Uzumaki. |
| **Mafia** : les Contrats | **Assassinat** : une cible hors Mafia tirée au sort (son pseudo est donné au chef) meurt avant la fin de l'épisode. · **Racket** : le camp ramasse 2 Pages. · **Démonstration de force** : le camp inflige 40 cœurs de dégâts cumulés. · **Omerta** : aucun mafieux ne meurt pendant l'épisode. |
| **Guilde** : les Investissements | **Ruée vers l'or** : le camp mine 12 diamants. · **Monopole** : le camp ramasse 2 Pages. · **Acquisition** : rester 3 min cumulées à moins de 50 blocs du centre. · **Chasse à la prime** : blesser Atsuchi (s'il n'est pas en jeu ou déjà mort : blesser 3 joueurs d'aura gentille). |
| **Chiens de Chasse** : les Mandats | **Mandat d'arrêt** : un joueur recherché (hors Chiens) est tiré au sort ; sa position (à 30 blocs près) est envoyée aux Chiens toutes les 4 min ; le tuer = réussite. · **Ordre public** : le camp tue 2 joueurs. · **Inspection** : le chef frappe 3 joueurs différents. |
| **Décomposition** : les Complots | **Discorde** : l'Agence et la Mafia s'infligent 10 cœurs de dégâts cumulés. · **Sacrifice** : un joueur meurt à moins de 30 blocs de Fyodor. · **Le Livre volé** : le camp ramasse 2 Pages. |
| **Section spéciale** : la Surveillance | **Fichage** : le chef désigne 3 joueurs et leur camp ; au moins 2 justes = réussite (+1 Page au chef en plus). · **Escorte** : aucun membre de la Section ne meurt pendant l'épisode. · **Neutralité** : aucun membre de la Section n'est frappé par un joueur pendant 10 min d'affilée. |

## L'Éveil

Chaque rôle a un **Éveil** : un objectif personnel inspiré de l'arc du personnage, visible dans le menu de son objet. Il est faisable dès l'annonce des rôles, et ne dépend jamais de la présence d'un autre rôle précis.

* Les rôles **★★★ Fort** ont un Éveil plus dur et une petite récompense.
* Les rôles **★☆☆ Discret** ont un Éveil facile et une grosse récompense (souvent +2 cœurs permanents).
* Les autres joueurs ne voient pas qu'un Éveil est réussi.

## Les Pages du Livre

À partir de la **30e minute**, des **Pages du Livre** (papier renommé, impossible à crafter) apparaissent sur la carte : une par tranche de 10 joueurs vivants, à chaque épisode. Leur position est annoncée à 30 blocs près, et une colonne de particules blanches les rend visibles de loin. Ce sont des objets : un joueur qui meurt laisse tomber ses Pages.

Menu « Pages » de l'objet de pouvoir :

| Coût | Effet |
| --- | --- |
| 1 Page | 1 pomme d'or |
| 2 Pages | l'aura d'un joueur frappé dans les 5 dernières minutes |
| 3 Pages | tous ses rechargements remis à zéro, une fois |
| 3 Pages + le Livre | écrire immédiatement dans le Livre |

## Le Livre

À la **75e minute**, le Livre apparaît sur un autel au centre de la carte (annonce à tous). Celui qui le porte a Lenteur I et une colonne de particules dorées au-dessus de lui. S'il le garde **3 minutes** sans mourir (ou tout de suite avec 3 Pages), il écrit une phrase (menu) :

* **Ressusciter un allié** : un joueur mort de son camp réapparaît à l'autel avec son rôle, son objet, 6 cœurs et un équipement en fer.
* **Révéler la vérité** : le camp de trois joueurs de son choix.
* **Réécrire son destin** : +2 cœurs permanents et rechargements −25 % jusqu'à la fin de la partie.

Le Livre disparaît ensuite et réapparaît 40 minutes plus tard. Si son porteur meurt, le Livre tombe au sol.

## Le Café Uzumaki

Une petite structure neutre (15 × 15) près du centre, comme sous l'Agence dans l'anime. PvP et capacités désactivés à l'intérieur ; 3 minutes au maximum par joueur et par épisode (ensuite, expulsion avec Nausée 3 s). On y négocie, on y échange, on y propose des pactes... ou on y ment. Le Café ferme à la **90e minute**, ou quand la bordure l'atteint.

## Les salles hors carte

**Lucy** (la Chambre d'Anne) et **Poe** (le Roman) envoient leur cible dans une **salle hors carte** : une pièce close à 4 portes, dont une seule ramène dehors. La cible en sort au plus tard après la durée indiquée, et revient exactement là où elle était. Personne ne peut l'y attaquer.

## La parole aux joueurs

* **Rumeurs** : une fois par épisode, chaque joueur peut publier une rumeur anonyme de 60 caractères (menu). Elle est affichée à tous en gris avec la mention « rumeur non vérifiée ».* **Voix des morts** : au début de chaque épisode (à partir du 3e), les joueurs morts votent entre deux événements tirés au sort. Sans vote, l'événement est tiré au hasard.

## Les événements

À partir de l'**épisode 3**, un événement par épisode est choisi par les morts parmi deux propositions. Il est annoncé 60 secondes avant de commencer. Un même événement ne peut pas revenir deux épisodes de suite.

#### Dead Apple : le Brouillard

Un brouillard de 100 blocs de rayon tombe sur un point annoncé, pendant 3 minutes : Cécité par pulsations (1 s toutes les 10 s) et pseudos masqués. Dans le brouillard, les objets de pouvoir sont inutilisables, et chaque joueur voit apparaître son **Pouvoir** : un zombie nommé « Pouvoir de \[pseudo] », avec une copie de son armure et 12 cœurs, qui n'attaque que lui (les autres ne peuvent pas le frapper). Vaincre son Pouvoir rapporte **1 Page** et la **Maîtrise** : rechargements −25 % jusqu'à la fin de l'épisode. Shibusawa peut aussi déclencher cet événement lui-même (voir son rôle).

#### L'assaut de Moby Dick

Une zone de bombardement (cercle de particules rouges de 25 blocs) traverse lentement la carte. Les impacts tombent avec 1 s d'avertissement (1,5 cœur, aucun bloc cassé). Trois antennes apparaissent : rester 30 s à côté d'une antenne la neutralise, et l'assaut s'arrête quand les trois sont neutralisées. Le camp qui en a neutralisé le plus gagne 1 pomme d'or par membre vivant.

#### Avis de recherche

Trois joueurs au hasard, de camps différents, deviennent **Fugitifs** pour l'épisode : leur position, à 40 blocs près, est diffusée toutes les 3 minutes. Tuer un Fugitif rapporte 1 Page et 1 pomme d'or. Un Fugitif qui survit à l'épisode gagne 1 cœur permanent et ne peut plus être tiré au sort.

#### Le Ciel Casino

Une plateforme apparaît 100 blocs au-dessus du centre pendant 5 minutes, accessible par un portail au sol. PvP désactivé. **Roulette** : miser 1 ou 2 pommes d'or, une chance sur deux de doubler. **Table des secrets** : 1 Page contre l'aura d'un joueur tiré au hasard. Pas de dégâts de chute en redescendant.

#### Pleine Lune

La nuit suivante est forcée et dure 7 minutes. Les pseudos sont masqués pour tout le monde. La jauge du Tigre se remplit deux fois plus vite, et les vampires infligent +10 % de dégâts.

#### Évasion de Meursault

Une prison apparaît à un endroit annoncé, avec 4 coffres (Pages, pommes d'or, flèches, livres d'enchantement). Entrer referme la porte derrière soi pendant 45 s : on peut s'y retrouver enfermé avec un ennemi.

#### Le Dilemme du Clown

Deux joueurs de camps différents sont secrètement liés : chacun reçoit le pseudo de l'autre. Pendant 10 minutes : si l'un meurt, l'autre gagne 2 cœurs permanents ; si les deux survivent, chacun gagne 1 Page.

#### Black-out à Yokohama

Pendant 5 minutes : coordonnées masquées (F3 réduit), boussoles qui tournent au hasard, scoreboard éteint. Les capacités qui donnent une **position** sont désactivées. Les autres fonctionnent.

#### Largage du Gouvernement

Un caisson de ravitaillement est annoncé (coordonnées exactes) et tombe 2 minutes plus tard. Il contient 2 Pages, 3 pommes d'or et un livre Tranchant II. Le premier qui l'ouvre prend tout.
