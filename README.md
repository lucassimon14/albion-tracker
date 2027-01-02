# Albion Tracker

Une app Windows qui suit les gains dans Albion Online pendant le jeu : fame, silver, loot, DPS du
groupe, morts… et qui garde l'historique de toutes les sorties.

C'est encore une version de test, il peut rester des bugs. Les signalements sont les bienvenus
(voir en bas).

**[Télécharger la dernière version](https://github.com/lucassimon14/albion-tracker/releases/latest)**
(Windows 10 et 11, gratuit)

![Une sortie en donjon de groupe](images/session.png)

## Installation

Environ 5 minutes, une seule fois.

1. **Installer Npcap**, le petit programme qui permet de lire le trafic du jeu (les autres outils
   Albion l'utilisent aussi). Il se télécharge sur [npcap.com](https://npcap.com/#download) ;
   les options par défaut conviennent, « WinPcap API-compatible Mode » doit rester coché.
2. **Installer Albion Tracker** avec le fichier `AlbionTracker-Setup-….exe` de la
   [dernière version](https://github.com/lucassimon14/albion-tracker/releases/latest).
   Si Windows affiche « Windows a protégé votre ordinateur » : *Informations complémentaires*,
   puis *Exécuter quand même*. C'est normal, l'app n'est pas signée.
3. **Lancer l'app, puis le jeu.** L'app reconnaît la zone au premier changement de zone (entrer
   ou sortir d'une ville suffit).

Par défaut, l'app démarre avec Windows et s'ouvre toute seule au lancement d'Albion. La croix la
cache sans arrêter le suivi. Pour la quitter vraiment : clic droit sur son icône près de l'horloge,
puis *Quitter*.

## Ce que fait l'app

L'app découpe toute seule les sorties (zone noire, donjon, récolte…) et les range dans
l'historique. En groupe, une sortie reste une seule sortie, même avec une longue attente avant un
boss ou des joueurs qui vont et viennent.

**En cours.** L'activité du moment : fame par heure, silver, coffres, loot, et un graphique de la
fame au fil du temps, avec les boss et les morts, qu'on peut zoomer.

**Loot et coffres.** En groupe, la part d'un coffre est comptée même quand c'est un coéquipier qui
l'ouvre. En butin personnel, chacun garde ce qu'il ramasse. L'app note aussi ce que chaque membre du
groupe ramasse sur les monstres.

**Récolte et pêche.** Chaque ressource et chaque poisson, avec sa valeur, et la fame de récolte à
part (elle n'a pas la même échelle que celle des monstres). Les points d'apprentissage dépensés et
restants sont affichés aussi.

**Track.** Une carte par cible : le nombre d'indices, le temps passé, la fame et le loot du groupe. Une
fois la sortie terminée, les trois plus grosses prises sont sur un podium. Les créatures de cristal
tuées pendant la sortie ont aussi leur carte.

![Le podium d'une sortie track](images/track.png)

**Combat.** Le DPS meter du groupe : dégâts, soins, dégâts reçus, sort par sort, et l'apport des
buffs et debuffs. Les combats portent le nom du boss.

![DPS meter du groupe](images/combat.png)

En PvP : le score et le détail de chaque match en arène, avec la progression des points et les
résultats contre chaque arme, et en monde ouvert un résumé du combat (qui est mort, qui a tué qui,
le rôle de chacun).

![Une série de matchs d'arène](images/arene_parcours.png)

![Le détail d'un match en 1 contre 1](images/arene.png)

**Morts.** Le tueur et ce qui a été perdu. Un KO relevé par un allié n'est pas compté comme une mort.

**Coffre de guilde.** Après une sortie, pour vérifier que tout le butin a été déposé : il suffit
d'ouvrir l'onglet du coffre dans le jeu, l'app liste ce qui manque.

![Coffre de guilde](images/coffre.png)

**Historique.** Toutes les sorties, jour par jour, avec une recherche (activité, zone, arme…). Une sortie
terminée peut se partager par un lien, valable 30 jours : la page montre le DPS meter et le loot du
groupe.

![Historique](images/historique.png)

**Boss et records.** Les boss et mini-boss déjà tués, ceux qui manquent encore, les meilleurs chiffres
de l'historique et les rangs d'arène.

![Boss et records](images/boss.png)

**Rentabilité.** Ce qui rapporte le plus, par contenu et par tier de zone, et quelles
créatures valent le plus le coup en track.

![Rentabilité](images/rentabilite.png)

**Créatures de cristal.** Les endroits où des araignées, cobras et scarabées de cristal ont été
croisés, sur une carte comme celle du jeu, avec, si le réglage est activé, ceux vus par les autres
membres de la guilde. Personne d'autre n'y a accès : le serveur vérifie tout seul que le personnage est bien
dans la guilde, il suffit de jouer quelques minutes en même temps qu'un autre membre qui a l'app. Blanc
entouré : vue il y a moins d'une heure. Rouge barré : tuée il y a moins d'une heure.

**Échanges.** Chaque échange avec un autre joueur : avec qui, quand, et ce qui a été donné et reçu.

L'app existe en français et en anglais, avec trois thèmes, deux sombres et un clair (dans *Réglages*).

## Données

Tout reste sur le PC. Les seules choses qui passent par internet :
- les images des objets, prises sur le site d'Albion ;
- la vérification des mises à jour ;
- une activité partagée par un lien, seulement au clic sur *Partager* : le DPS meter avec les pseudos du
  groupe et le loot total, effacés du serveur au bout de 30 jours ;
- les créatures de cristal, seulement si l'un des deux réglages est activé (aucun ne l'est au départ) :
  la carte, la position et l'heure des créatures croisées, montrées aux seuls membres de la guilde ; et, pour
  vérifier la guilde, son identifiant et des empreintes du montant de son trésor. Jamais le nom du personnage.
  Les réglages sont sur la page *Créatures de cristal* et dans *Réglages*.

## En cas de problème

- **« Npcap n'est pas installé »** : refaire l'étape 1 de l'installation, puis relancer l'app.
- **Rien ne bouge** : changer de zone une fois.
- **Bandeau orange « Capture à vérifier »** : ça arrive souvent après une mise à jour d'Albion.
  Une nouvelle version de l'app est peut-être sortie.

Les bugs se signalent avec le formulaire
**[Signaler un problème](https://github.com/lucassimon14/albion-tracker/issues/new?template=probleme.yml)**
(compte GitHub gratuit). Dans l'app, *Réglages → Signaler sur GitHub* copie un rapport à coller
dans le formulaire.

## La suite

Ce qui est prévu est [ici](https://github.com/lucassimon14/albion-tracker/issues?q=is%3Aissue%20is%3Aopen%20label%3Apr%C3%A9vu%2C%22en%20cours%22).
Un 👍 sur un sujet aide à choisir quoi faire en premier. Les idées se proposent
[ici](https://github.com/lucassimon14/albion-tracker/issues/new?template=idee.yml).

## Mise à jour et désinstallation

Quand une nouvelle version sort, l'app la propose : un clic sur *Mettre à jour*, elle s'installe et
se relance. L'historique est conservé.

Pour désinstaller : Paramètres Windows → Applications → Albion Tracker. L'historique reste dans
`%APPDATA%\AlbionTracker` ; supprimer ce dossier efface tout.
