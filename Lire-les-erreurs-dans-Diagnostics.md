# Lire les erreurs dans Diagnostics

[English](Diagnostics-and-recovery)

Dans la RC6 Windows, le menu **Diagnostics** apparaît dans la fenêtre principale dès le premier problème enregistré. Si le test d’un jeu affiche **Diagnostics**, ferme la fenêtre du test pour accéder à ce menu.

1. Ouvre **Diagnostics** et sélectionne l’entrée du jeu. Tu y trouveras l’heure de la dernière occurrence, le nom du jeu, son AppID, la raison et le nombre de **Tentatives**. Une erreur générale peut apparaître sans nom de jeu.
2. Lis la raison. Si le même problème se reproduit pour le même AppID, son compteur augmente et l’entrée remonte en tête. Le nombre à côté de **Diagnostics** compte les problèmes distincts. Le menu en conserve jusqu’à 50 pour la session en cours.
3. Choisis **Copier les détails** pour récupérer le texte. Pour signaler un problème, indique la version de l’application, la version de Windows et le mode utilisé (test d’un jeu ou file automatique). Retire les cookies et les données de connexion de tes captures ou pièces jointes. [Signaler un problème](https://github.com/asalemo/idle_master_extended_updated/issues)

| Message affiché | Que vérifier ? |
| --- | --- |
| Échec de l’initialisation de Steam | Ouvre le client Steam, connecte-toi et vérifie que le compte a accès au jeu choisi. |
| Impossible de charger la bibliothèque native Steam | Extrais toute l’archive ZIP de la RC6 Windows x64 dans un nouveau dossier. Les DLL doivent rester à côté des exécutables. |
| Impossible de lancer steam-idle.exe | Vérifie que cet auxiliaire se trouve à côté de IdleMasterExtended.exe. La suite du message précise l’erreur Windows. |
| Le programme auxiliaire s’est arrêté ou un code de sortie apparaît | Copie l’entrée, relance une fois le test du même titre et note si la même raison réapparaît. |

## Relancer le jeu concerné

**Pendant le test d’un seul jeu**, un échec met fin à l’essai. Une fois la cause corrigée, retourne dans **Fichier → Tester un jeu**, sélectionne le même titre et clique sur **Tester un jeu**. La file automatique reste en pause. [Marche à suivre](Tester-un-seul-jeu)

**Pendant le traitement automatique**, un auxiliaire en échec attend une minute avant de réessayer. L’action **Réessayer maintenant** de l’entrée est disponible tant qu’un nouvel essai est prévu pour ce jeu. **Fichier → Réessayer maintenant** relance tous les jeux en attente. Mettre la file en pause annule les relances prévues.

Si Steam Community est indisponible au démarrage, l’application conserve la session en mémoire et réessaie après une minute. Si Steam confirme que la session a expiré, reconnecte-toi.

Lis ou copie les détails avant de fermer Idle Master. La RC6 conserve les diagnostics en mémoire pour la session en cours.

## Rotation après le délai choisi

Une entrée comme « 4 cartes restantes depuis 0 h 3 min. Passage au jeu suivant. » indique pourquoi la file a avancé. La durée commence à la première lecture réussie du compteur et est affichée lors d’une vérification ultérieure. Si un seul jeu est admissible, Diagnostics indique pourquoi il reste actif. Les entrées restent en mémoire pendant cette exécution.

[Vérifier le passage au jeu suivant avec un essai de trois minutes](Verifier-la-rotation-RC6)
