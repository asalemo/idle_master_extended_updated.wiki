# Tester la rotation de la RC7 en trois minutes

[English](Verify-RC7-game-rotation) · [Premiers pas](Premiers-pas)

1. Ouvre **Fichier → Réglages**. Choisis le traitement des jeux un par un, règle **Changer si le compteur reste inchangé (min)** sur **3**, puis clique sur **Accepter**. Le délai par défaut est de **120 minutes**. Le choix reste enregistré après redémarrage.
2. Lance la file automatique avec au moins deux jeux admissibles. Note le titre actif, son AppID et son nombre positif de cartes restantes. La mesure commence à la première vérification réussie lorsque l’auxiliaire est prêt. Garde le PC éveillé et la file active.
3. Dès qu’une vérification réussie confirme le même compteur après au moins trois minutes, regarde si un autre titre devient actif. Ouvre **Diagnostics** et retrouve le premier jeu avec son AppID. Pour quatre cartes, tu peux lire « 4 cartes restantes depuis 0 h 3 min. Passage au jeu suivant. » La durée affichée correspond au temps réellement observé et peut dépasser le délai choisi.
4. Si le compteur change, si la file est mise en pause ou si une lecture échoue, la mesure recommence. Si un seul jeu est admissible, Diagnostics indique la durée et le jeu reste actif. Utilise la file automatique pour cet essai, car **Tester un jeu** fonctionne indépendamment.
5. Pour rétablir le délai habituel, remets la valeur à **120** et clique sur **Accepter**.
