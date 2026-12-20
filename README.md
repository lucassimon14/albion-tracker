# Albion Tracker — installation (version de test)

> **[⬇ Télécharger la dernière version](https://github.com/lucassimon14/albion-tracker/releases/latest)** — Windows 10 / 11, gratuit. · **[À venir](https://github.com/lucassimon14/albion-tracker/issues?q=is%3Aissue%20is%3Aopen%20label%3Apr%C3%A9vu%2C%22en%20cours%22)**

Albion Tracker suit ta fame, ton silver et ton loot pendant que tu joues : fame/heure, coffres,
DPS meter du groupe, combats PvP et arène, morts, historique de tes sorties, rentabilité par zone, et
vérification du coffre de guilde après une sortie.

![Une session en donjon de groupe : fame, silver, loot et fame par minute](images/session.png)

Il **lit seulement** le trafic réseau du jeu sur ton PC : il ne modifie rien et tes données restent sur
ton ordinateur. (Il télécharge seulement les images des objets depuis le site d'Albion, et vérifie au
démarrage s'il existe une nouvelle version.)

## Installer (5 minutes, une seule fois)

**1. Installe Npcap** (le petit logiciel qui permet de lire le trafic du jeu, utilisé par les autres outils Albion)
- Va sur https://npcap.com/#download et clique sur **« Npcap … installer »**.
- Lance-le et garde les options par défaut. Vérifie que **« Install Npcap in WinPcap API-compatible Mode »** est cochée.

**2. Installe Albion Tracker**
- Télécharge **AlbionTracker-Setup-….exe** sur la page **[Versions](https://github.com/lucassimon14/albion-tracker/releases/latest)** (rubrique *Assets*) et lance-le.
- Si Windows affiche **« Windows a protégé votre ordinateur »** : clique sur **Informations complémentaires**
  puis **Exécuter quand même**. (L'app n'est pas signée, c'est normal pour une version de test.)
- Clique sur **Installer**. Pas besoin d'être administrateur.

**3. Lance Albion Tracker** depuis le Bureau ou le menu Démarrer, puis lance Albion Online.
L'app affiche la zone dans laquelle tu te trouve mais n'en prends connaissance que lorsque tu change de zone.

## Utilisation

- **Démarrer avec Windows** (proposé coché à l'installation, modifiable dans *Réglages*) : l'app se lance
  avec ta session, sans fenêtre (icône parmi les icones cachées de windows), et s'ouvre toute seule quand tu lances Albion :
  plus besoin d'y penser. La croix cache la fenêtre sans arrêter le comptage ; pour l'arrêter vraiment :
  clic droit sur l'icône cachée › **Quitter**.
- Laisse l'app ouverte pendant que tu joues : elle découpe toute seule tes sorties
  (zone noire, donjon de groupe…) et les range dans l'**Historique**, où chaque activité s'affiche comme
  pendant la session (vue d'ensemble, combat, loot, progression). En groupe, une sortie reste une seule
  activité où qu'elle mène (zone noire, donjon, raid…), même avec une longue attente avant un boss ou des
  joueurs qui rejoignent et quittent le groupe. Une sortie est classée solo ou en groupe selon là où tu as
  passé le plus de temps.
- **Langue et thème** (*Réglages › Affichage*) : interface en français ou en anglais, thème sombre ou
  clair.
- **En bas du menu** : ton personnage, ton serveur et la zone où tu es.
- **Session** : ce que tu fais en ce moment (fame/h, coffres, combat du groupe…).
- **Graphique** : la fame de chaque monstre tué, au fil de l'activité, par type de monstre (et la zone actuelle ou l'étage en donjon) ; glisse dessus pour zoomer sur une période.
- **Coffres en groupe** (butin libre) : ta part est comptée même quand un coéquipier ouvre le coffre ;
  sa valeur est alors estimée (« estimé ») d'après les coffres du même type que tu as ouverts toi-même.
- **Butin personnel** (« chacun sa part ») : reconnu tout seul au premier coffre à ton nom. Rien n'est
  divisé : ce que tu ouvres et ramasses est à toi, ce que ramassent les autres est à eux.
- **Loot des monstres** : l'onglet *Loot* montre aussi ce que chaque membre du groupe ramasse sur les monstres
  (objets, valeur), compté dans le loot du groupe et dans ta part.
- **Récolte et pêche** : chaque ressource récoltée et chaque poisson pêché, avec sa quantité et sa valeur
  estimée par le jeu (comptée dans le silver + loot), et les niveaux de récolte et de pêche que tu prends.
  Leur fame est montrée à part : elle n'a pas la même échelle que celle des monstres. Si tu dépenses des points
  d'apprentissage (apprentissage rapide), la fame en plus est comprise et indiquée, avec les points dépensés. Une sortie de récolte
  ou de pêche s'appelle « Récolte zone noire », « Récolte routes d'Avalon », « Pêche zone bleue »… et a sa
  catégorie dans *Rentabilité*.
- **Tomes invendables** (non échangeables) : pas comptés en silver ; l'onglet *Loot* note la fame qu'ils
  donneront à celui qui les ramasse.
- **Combat** (PvE) : dégâts, soins et dégâts reçus de chaque membre du groupe (qui a frappé qui, avec quels
  sorts), et ce que chaque buff / debuff a rajouté (robe royale, nourriture, baisses d'armure, baisses de
  PV max comme la Malédiction réductrice…). Un joueur qui change d'arme (une pour les packs, une pour
  les boss) est affiché avec celle qui a fait le plus de dégâts ; clique dessus pour voir chaque arme et
  ses sorts. Les combats sont nommés d'après le boss, le mini-boss ou le monstre le plus frappé, et un
  filtre *Boss* ne garde que les combats de boss.

  ![DPS meter du groupe, avec le détail des sorts](images/combat.png)
- **Combat** (PvP) : bascule *PvP* dès qu'il y a eu des coups entre joueurs.
  - *Arène* : le score, le face-à-face des deux équipes et ton rôle (dégâts, soins, qui tu as tenu en vie).
  - *Zone noire, rouge…* : ce qui s'est passé (combat contesté pendant un boss, en surnombre, en
    sous-nombre…), les morts et kills de chaque camp, le groupe par rôle, les joueurs d'en face, ton rôle
    et ce qui t'a tué. Le détail d'un joueur, la chronologie et le journal des coups sont repliés en bas.

  ![Arène 1 contre 1 : les manches, vos deux vies et les sorts de chacun](images/arene.png)
- **Morts** : qui t'a tué et ce que tu as perdu (équipement + inventaire, valeur estimée par le jeu),
  repérées sur le graphique et détaillées dans l'onglet *Loot*. Le butin de la sortie que tu avais sur toi
  est retiré de tes gains ; ton équipement perdu, lui, est montré à part (stuff par mort) sans être déduit
  du silver/h. *Rentabilité* compte aussi les morts de chaque zone. Une perte n'est
  comptée que là où l'on perd son équipement (zones noires et rouges, routes d'Avalon, et ce qu'on y ouvre).
  Mis à terre puis relevé par un allié : c'est un **KO**, noté à part, pas une mort.
- **Coffre de guilde** (menu de gauche) : après une sortie, vérifie que tout le butin a bien été déposé.
  Choisis les activités, puis ouvre dans le jeu le coffre et l'onglet où le butin a été déposé : il
  apparaît avec son nom, coche-le. L'app liste ce qu'elle a vu ramasser et qui **n'est pas** dans
  l'onglet, du plus cher au moins cher ; *Retrouvés dans le coffre* montre chaque correspondance.
  Comparé : ce que le groupe a ramassé sur les monstres et les joueurs, et ce que tu as pris dans les
  coffres (le jeu n'envoie pas ce que les autres y prennent). Les objets non échangeables (sacs d'argent et
  tomes ramassés, jetons) sont ignorés, et la qualité n'est pas comparée.

  ![Coffre de guilde : ce qui manque dans l'onglet choisi](images/coffre.png)
- **Historique** : cherche une sortie (zone, arme, joueur…), filtre par type d'activité ; chaque semaine
  est résumée (temps, fame, fame/h, silver + loot).

  ![Historique des sorties, groupé par jour](images/historique.png)
- **Créatures de cristal** : l'araignée, le cobra et le scarabée de cristal apparaissent à des emplacements
  fixes sur chaque carte. L'app note ceux que tu croises et les place sur une carte dessinée comme celle du
  jeu (fond lu dans ton jeu installé, couleurs du biome) ; plus une pastille est grosse, plus l'emplacement
  a été vu souvent. Les emplacements vus par les autres joueurs de l'app s'y ajoutent, comptés comme les
  tiens, avec le nombre de joueurs qui les ont vus. Pastille **verte** : créature vue il y a moins d'une
  heure, sans nouvelle de sa mort (elle est peut-être encore là) ; pastille **grise barrée** : tuée il y a
  moins d'une heure.
  **Partage** : pour ça, l'app envoie au serveur commun la carte, la créature, sa position, l'heure où elle
  est vue et, si tu la vois mourir, l'heure de sa mort, avec un numéro tiré au hasard à l'installation (pour compter les joueurs différents) — ni personnage, ni
  guilde, ni compte. Dans **Réglages → Créatures de cristal**, deux choix indépendants (oui par défaut) :
  **Partager les miennes** (l'envoi) et **Voir celles des autres** (les emplacements des autres joueurs,
  téléchargés sans rien envoyer).
- **Échanges** : chaque échange conclu avec un autre joueur (fenêtre d'échange du jeu) : avec qui, quand,
  où, le silver et les objets reçus et donnés (avec leur qualité et leur valeur estimée). Clique sur
  plusieurs échanges pour voir leur total : silver, objets regroupés et bilan. Un échange annulé n'est pas
  noté. Tout reste sur ton PC.
- **Rentabilité** : ce qui rapporte le plus, par tier de zone et par niveau de donjon, avec une catégorie
  par contenu : papillonnage solo, papillonnage en groupe (sorties PvE seulement), Routes d'Avalon,
  récolte, pêche, donjons de groupe, donjons avaloniens, Sanctuaires des Dragons, Terres Ancestrales (létales / non
  létales). La récolte et la pêche comparent aussi les endroits (zone noire, routes d'Avalon…), avec la
  fame de récolte par heure comptée sans l'apprentissage rapide pour que les sorties restent comparables.
  Sur 7 jours, 30 jours ou tout ; une zone n'est classée qu'à partir de 15 min de données.

  ![Rentabilité par tier et par zone](images/rentabilite.png)
- Un petit **« ? »** à côté d'un titre : survole-le pour l'explication.

## Un problème ?

- **« Npcap n'est pas installé »** : refais l'étape 1, puis relance l'app.
- **Rien ne bouge en jeu** : change de zone une fois (entrer / sortir d'une ville suffit).
- **« Capture à vérifier »** (bandeau orange) : souvent après une mise à jour d'Albion. Regarde s'il
  existe une nouvelle version d'Albion Tracker (bouton dans le bandeau).
- **Pour signaler un bug** : remplis le formulaire **[Signaler un problème](https://github.com/lucassimon14/albion-tracker/issues/new?template=probleme.yml)**
  (compte GitHub gratuit). Dans l'app, **Réglages → Signaler sur GitHub** copie le rapport et ouvre ce
  formulaire (avant la 0.9.6 : **Copier le rapport**, puis ouvre le lien) ; colle-le avec une phrase sur ce
  que tu faisais.

## À venir et idées

- **Ce qui arrive** : la **[feuille de route](https://github.com/lucassimon14/albion-tracker/issues?q=is%3Aissue%20is%3Aopen%20label%3Apr%C3%A9vu%2C%22en%20cours%22)** liste ce qui est prévu ou en cours. Chaque
  sujet y a sa page : un 👍 ou un commentaire dessus aide à choisir quoi faire en premier.
- **Une idée ?** Propose-la avec le formulaire **[Proposer une idée](https://github.com/lucassimon14/albion-tracker/issues/new?template=idee.yml)**
  (compte GitHub gratuit).
- Ce qui sort dans une version est indiqué dans les notes de la page **[Versions](https://github.com/lucassimon14/albion-tracker/releases)**.

## Mettre à jour / désinstaller

- **Mise à jour** : quand une nouvelle version sort, l'app l'affiche (bandeau doré, pastille sur
  Réglages). Clique sur **Mettre à jour** : l'app télécharge la nouvelle version, l'installe et se rouvre
  toute seule. Ton historique est gardé.
- **Désinstaller** : Paramètres Windows → Applications → Albion Tracker → Désinstaller (le démarrage avec
  Windows est retiré aussi).
  Ton historique reste dans `%APPDATA%\AlbionTracker` (supprime ce dossier pour tout effacer).
