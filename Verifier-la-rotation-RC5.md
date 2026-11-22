# Vérifier le passage au jeu suivant dans la RC5

[English](Verify-RC5-game-rotation) · [Premiers pas](Premiers-pas)

**Résultat attendu.** Si un jeu reste à 4 cartes, par exemple, pendant au moins deux heures d’observation, la file automatique passe à un autre jeu admissible. Diagnostics indique le titre du jeu reporté, son AppID, le nombre de cartes et la durée observée.

1. **Prépare la file.** Ouvre la RC5, connecte Steam et Idle Master et vérifie qu’au moins deux jeux ont des cartes à récupérer et sont autorisés par tes réglages. Dans **Fichier → Réglages**, choisis le traitement des jeux un par un. Utilise la file automatique. Démarrer un essai dans **Tester un jeu** suspend cette file.
2. **Note un point de départ.** Une fois le premier jeu affiché « en jeu », clique sur son nombre de cartes restantes pour avancer la prochaine vérification. Note le titre, le compteur et l’heure à laquelle la lecture réussit. Avec quatre cartes, la minuterie repart normalement vers 15 minutes. La durée est mesurée depuis la première lecture réussie de cette série, qui peut précéder ta note.
3. **Laisse tourner la file.** Garde le PC éveillé et l’application ouverte. Si le compteur change, repars de la nouvelle valeur. Une pause, un arrêt de l’auxiliaire ou un échec de lecture interrompt aussi l’observation. Après deux heures sans changement, attends la prochaine vérification réussie, ou avance-la en cliquant à nouveau sur le compteur. Ce clic accélère la lecture sans faire avancer les deux heures.
4. **Vérifie les deux résultats.** Ouvre **Diagnostics** dans la fenêtre principale et cherche l’entrée du premier jeu. Exemple : « 4 cartes restantes depuis 2 h 15 min. Passage au jeu suivant. » Vérifie que la durée est d’au moins deux heures, puis que la fenêtre principale affiche un autre titre après le court délai de transition. Le premier jeu reste admissible pour un autre tour.

**Si le jeu reste actif.** Avec un seul jeu admissible, le résultat attendu est « Seul ce jeu est admissible » dans Diagnostics, avec la durée. Si une carte tombe avant le seuil, le scénario de blocage reste à tester. Un passage immédiat à zéro carte correspond à une fin de traitement normale.

Lis le diagnostic avant de fermer l’application. Pour signaler un écart, indique les heures de lecture, le compteur, la durée affichée et si le titre a changé. Aucun identifiant de connexion n’est nécessaire.
