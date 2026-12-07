# Albion Tracker — installation (version de test)

> **[⬇ Télécharger la dernière version](https://github.com/lucassimon14/albion-tracker/releases/latest)** — Windows 10 / 11, gratuit.

Albion Tracker suit ta fame, ton silver et ton loot pendant que tu joues : fame/heure, coffres,
DPS meter du groupe, historique de tes sorties et rentabilité par zone.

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
Dès que tu changes de zone en jeu, l'app affiche « Capture active » et commence à compter.

## Utilisation

- Laisse l'app ouverte pendant que tu joues : elle découpe toute seule tes sorties
  (zone noire, donjon de groupe…) et les range dans l'**Historique**, où chaque activité s'affiche comme
  pendant la session (vue d'ensemble, combat, loot, progression).
- **Session** : ce que tu fais en ce moment (fame/h, coffres, combat du groupe…).
- **Graphique** : la fame de chaque monstre tué, au fil de l'activité, par type de monstre (et l'étage en
  cours en donjon) ; glisse dessus pour zoomer sur une période.
- **Coffres en groupe** (butin libre) : ta part est comptée même quand un coéquipier ouvre le coffre ;
  sa valeur est alors estimée (« estimé ») d'après les coffres du même type que tu as ouverts toi-même.
- **Loot des monstres** : l'onglet *Loot* montre aussi ce que chaque membre du groupe ramasse sur les monstres
  (objets, valeur), compté dans le loot du groupe et dans ta part.
- **Tomes invendables** (non échangeables) : pas comptés en silver ; l'onglet *Loot* note la fame qu'ils
  donneront à celui qui les ramasse.
- **Combat** : dégâts, soins et dégâts reçus de chaque membre du groupe (qui a frappé qui, avec quels sorts),
  et ce que chaque buff / debuff a rajouté (robe royale, nourriture, baisses d'armure…).
- **Morts** : qui t'a tué et ce que tu as perdu (équipement + inventaire, valeur estimée par le jeu),
  repérées sur le graphique, détaillées dans l'onglet *Loot* et déduites de la rentabilité.
- **Historique** : cherche une sortie (zone, arme, joueur…), filtre par type d'activité ; chaque semaine
  est résumée (temps, fame, fame/h, silver + loot).
- **Rentabilité** : ce qui rapporte le plus, par tier de zone et par niveau de donjon, avec une catégorie
  par contenu : papillonnage solo, papillonnage en groupe (sorties PvE seulement), Routes d'Avalon,
  donjons de groupe, donjons avaloniens, Sanctuaires des Dragons, Terres Ancestrales (létales / non létales).
  Sur 7 jours, 30 jours ou tout ; une zone n'est classée qu'à partir de 15 min de données.
- Un petit **« ? »** à côté d'un titre : survole-le pour l'explication.
- ExitLag, VPN : ça marche aussi.

## Un problème ?

- **« Npcap n'est pas installé »** : refais l'étape 1, puis relance l'app.
- **Rien ne bouge en jeu** : change de zone une fois (entrer / sortir d'une ville suffit).
- **« Capture à vérifier »** (bandeau orange) : souvent après une mise à jour d'Albion. Regarde s'il
  existe une nouvelle version d'Albion Tracker (bouton dans le bandeau).
- **Pour signaler un bug** : dans l'app, **Réglages → Copier le rapport**, puis colle-le dans ton
  message avec une phrase sur ce que tu faisais. (Le rapport ne contient pas ton nom de personnage.)

## Mettre à jour / désinstaller

- **Mise à jour** : quand une nouvelle version sort, l'app l'affiche (bandeau doré, pastille sur
  Réglages). Clique sur **Mettre à jour** : l'app télécharge la nouvelle version, l'installe et se rouvre
  toute seule. Ton historique est gardé. (Avant la 0.8.0 : ferme l'app et lance le nouvel installeur.)
- **Désinstaller** : Paramètres Windows → Applications → Albion Tracker → Désinstaller.
  Ton historique reste dans `%APPDATA%\AlbionTracker` (supprime ce dossier pour tout effacer).
