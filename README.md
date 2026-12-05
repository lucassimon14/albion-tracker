# Albion Tracker — installation (version de test)

> **[⬇ Télécharger la dernière version](https://github.com/lucassimon14/albion-tracker/releases/latest)** — Windows 10 / 11, gratuit.

Albion Tracker suit ta fame, ton silver et ton loot pendant que tu joues : fame/heure, coffres,
DPS meter du groupe, historique de tes sorties et rentabilité par zone.

Il **lit seulement** le trafic réseau du jeu sur ton PC : il ne modifie rien, n'envoie rien, et tes
données restent sur ton ordinateur.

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
  (zone noire, donjon de groupe…) et les range dans l'**Historique**.
- **Session** : ce que tu fais en ce moment (fame/h, coffres, combat du groupe…).
- **Rentabilité** : ce qui rapporte le plus, par tier de zone et par niveau de donjon.
- ExitLag, VPN : ça marche aussi.

## Un problème ?

- **« Npcap n'est pas installé »** : refais l'étape 1, puis relance l'app.
- **Rien ne bouge en jeu** : change de zone une fois (entrer / sortir d'une ville suffit).
- **Pour signaler un bug** : dans l'app, **Réglages → Ouvrir le dossier**, et envoie le fichier
  **albion_tracker.log** avec une phrase sur ce que tu faisais.

## Mettre à jour / désinstaller

- **Mise à jour** : ferme l'app, lance le nouvel installeur. Ton historique est gardé.
- **Désinstaller** : Paramètres Windows → Applications → Albion Tracker → Désinstaller.
  Ton historique reste dans `%APPDATA%\AlbionTracker` (supprime ce dossier pour tout effacer).
