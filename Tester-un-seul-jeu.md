# Tester un seul jeu sous Windows

[English](Test-a-single-game) · [Installation et langue de la RC4](Premiers-pas)

Ce test de la RC4 permet de vérifier si le client Steam reconnaît un jeu installé. Tu peux le faire avant de configurer la connexion à Steam Community pour la file automatique.

1. Ouvre Steam sous Windows et connecte-toi au compte qui possède le jeu. Extrais toute [l’archive ZIP de la RC4 Windows x64](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.4/IdleMasterExtended-1.11.0-rc.4-win-x64.zip), puis lance **IdleMasterExtended.exe**.
2. Choisis **Fichier → Tester un jeu**. Une fois la lecture des bibliothèques terminée, saisis une partie du titre ou son AppID numérique exact. Si le jeu manque, vérifie dans Steam qu’il est installé et que son disque est accessible.
3. Sélectionne le titre, puis clique sur **Tester un jeu**. La file automatique se met en pause. Le programme démarre un seul auxiliaire et affiche **Démarrage…**.
4. Attends que le nom du jeu, son AppID et **Confirmé par Steam en … s** apparaissent. Cela confirme l’initialisation auprès du client Steam local. Ouvre ta liste d’amis Steam pour vérifier le titre affiché dans ton statut. Les cartes peuvent arriver plus tard.
5. Clique sur **Arrêter le test** et vérifie que le statut passe à **Arrêté**. Fermer la fenêtre du test arrête également son auxiliaire. La file reste en pause jusqu’à ce que tu choisisses **Reprendre le traitement** dans la fenêtre principale.

Si le nom du jeu est suivi de **Diagnostics**, l’auxiliaire s’est arrêté. Ferme la fenêtre du test et ouvre **Diagnostics** dans la fenêtre principale. Après avoir corrigé la cause, retourne dans **Fichier → Tester un jeu** pour réessayer. [Lire les erreurs dans Diagnostics](Lire-les-erreurs-dans-Diagnostics)
