[English](Getting-started)

## Installer la RC8 sous Windows x64

Télécharge le [ZIP Windows de la RC8](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.8/IdleMasterExtended-1.11.0-rc.8-win-x64.zip) et extrais toute l’archive dans un nouveau dossier. Garde les dossiers `Languages` et `runtimes` ainsi que les autres fichiers à côté de `IdleMasterExtended.exe`. Ouvre le client Steam, connecte-toi au compte qui possède tes jeux, puis lance `IdleMasterExtended.exe`.

## Se connecter à la communauté Steam

Dans la fenêtre principale, clique sur **Se connecter**, puis choisis l’une des deux méthodes.

- **Se connecter avec Steam** ouvre la page officielle de Steam dans une fenêtre WebView2 privée. Connecte-toi au même compte que dans le client Steam, valide Steam Guard si nécessaire, puis clique sur **Utiliser ce compte Steam**.
- **Saisir les informations de session** ouvre le formulaire manuel. Renseigne tes propres valeurs `sessionid` et `steamLoginSecure`. Le cookie parental est facultatif. Clique sur **Mettre à jour** pour valider la session. Garde ces valeurs hors des captures d’écran et des rapports de problème.

Clique sur **Se déconnecter** ou ferme Idle Master pour terminer la session. Les préférences, comme la langue et les listes de jeux, sont conservées. Les champs manuels, les compteurs d’activité et les diagnostics restent en mémoire. La RC8 n’écrit pas de journal d’erreurs de l’application. La connexion par navigateur nécessite le runtime Microsoft Edge WebView2 et utilise un profil privé temporaire. L’application tente de le supprimer à la fermeture. Un arrêt forcé peut laisser des fichiers temporaires. La RC8 efface les anciens champs de session de la configuration active. Des fichiers créés par une ancienne installation peuvent subsister.

[Vérifier les deux connexions et la confidentialité après fermeture](Verifier-la-confidentialite-RC8)

## Changer la langue de l’interface

Ouvre **Fichier → Réglages → Langue de l’interface**. Si l’application est en anglais, le chemin est **File → Settings → Interface Language**. Choisis **français**, une autre langue ou **Langue de Windows** pour suivre la langue du système. Clique sur **Accepter** (**Accept** en anglais), puis redémarre Idle Master. Si tu utilisais la session privée Steam, reconnecte-toi après le redémarrage.

## Tester un seul jeu installé

Le test utilise le client Steam connecté et fonctionne même avant la connexion à la communauté Steam. Ouvre **Fichier → Tester un jeu**, recherche le titre ou son AppID exact, sélectionne le jeu et clique sur **Tester un jeu**. Attends **Confirmé par Steam en … s**, puis clique sur **Arrêter le test**. Le démarrage du test met la file automatique en pause. Choisis **Reprendre le traitement** dans la fenêtre principale quand tu veux la relancer. [Marche à suivre détaillée](Tester-un-seul-jeu) · [Lire les erreurs dans Diagnostics](Lire-les-erreurs-dans-Diagnostics)

## Quand le compteur de cartes reste inchangé

Dans la file automatique, un jeu actif seul cède sa place à la première vérification réussie qui confirme le même nombre positif de cartes après le délai choisi (120 minutes par défaut). Un changement du compteur, une lecture en échec ou une pause remet la durée à zéro. Le jeu reste admissible pour un autre tour. Ouvre **Diagnostics** pour lire le titre, son AppID, les cartes restantes et la durée en heures et minutes. Si lui seul est admissible, il reste actif. Le test manuel d’un jeu conserve son fonctionnement habituel.

[Vérifier le passage au jeu suivant avec un essai de trois minutes](Verifier-la-rotation-RC8)

## Tester le compteur de cartes dans la RC8

Extrais la RC8 dans un nouveau dossier et lance-la avec Steam ouvert. Dans Fichier → Réglages, remets le délai à 120 minutes si tu avais testé la rotation en trois minutes. Dans la file automatique, note le titre actif et son nombre de cartes restantes. Ouvre le badge du même jeu dans la communauté Steam et compare les deux compteurs. Clique sur le nombre de cartes restantes dans Idle Master pour demander une nouvelle vérification.

Pour un jeu déjà suivi, si le compteur est absent ou illisible, le dernier nombre connu doit rester affiché. Si la lecture du jeu actif échoue, une nouvelle vérification est prévue après environ une minute. Un zéro confirmé permet à la file d’avancer. Un compteur positif inchangé peut toujours déclencher la rotation au délai choisi. Steam décide de la distribution des cartes. En cas d’écart, indique les deux nombres, le titre et si Steam te voit en jeu. Garde tes informations de session privées.

## Tester la file de jeux de la RC8

1. Extrais tout le ZIP Windows dans un nouveau dossier. Connecte-toi et ouvre **Fichier → Réglages**. Choisis le traitement individuel, le tri par défaut et **3** pour **Changer si le compteur reste inchangé (min)**. Utilise la file automatique avec au moins deux jeux admissibles.
2. Note le titre actif, son compteur et l’heure de la dernière lecture confirmée. Compare avec le badge du même jeu sur Steam. Clique sur le compteur pour demander une lecture. Une lecture réussie actualise l’heure. Si une lecture échoue, vérifie l’heure de l’échec et le compte à rebours avant le prochain essai.
3. Ouvre **Fichier → File de jeux**. Vérifie les titres actifs, en attente et reportés ainsi que les totaux de session. Sélectionne un titre en attente et clique sur **Remettre en tête**. Vérifie qu’il devient actif après la transition. Clique sur **Passer maintenant** et vérifie que le titre courant cède sa place.
4. Sur le jeu actif seul, clique sur **Garder ce jeu actif**. Vérifie que la fenêtre principale indique la suspension de la rotation. Choisis **Reprendre la rotation** pour le test chronométré. Lorsqu’une lecture réussie confirme le même compteur positif après trois minutes, vérifie qu’un autre jeu démarre. Dans **Diagnostics**, retrouve l’AppID précédent, le compteur et la durée. Un changement de compteur, une lecture en échec ou une pause remet la mesure à zéro. Avec un seul titre admissible, le jeu reste actif.
5. Compare les totaux de session avant et après une commande de file. Déplacer un titre seul ne doit ajouter aucune carte. Une baisse confirmée est comptée par jeu. Sur une grande bibliothèque avec le tri par défaut, un auxiliaire admissible peut démarrer pendant le chargement des autres pages. Tu peux ensuite rétablir **120 minutes**.

### Comparer le badge Steam et vérifier la rotation automatique en trois minutes

1. Connecte Idle Master et le client Steam au même compte. Dans **Fichier → Réglages**, choisis le traitement individuel, règle le délai sur **3 minutes**, puis clique sur **Accepter**. Dans **Fichier → File de jeux**, vérifie qu’un autre titre admissible attend. Si **Reprendre la rotation** apparaît, clique dessus.
2. Note le titre actif et ouvre son badge depuis [Mes badges Steam](https://steamcommunity.com/my/badges/). Relève le nombre de **cartes restant à obtenir**. Clique sur le compteur dans Idle Master. Attends que l’heure de la dernière lecture confirmée s’actualise, puis relève le nombre affiché par la RC8. Si les deux nombres sont identiques, la comparaison est réussie.
3. Laisse la file fonctionner seule et suis **Compteur inchangé**. La mesure peut avoir commencé avant ton clic. Une baisse du compteur, une pause ou une lecture en échec remet le délai à zéro. Pendant cette observation, laisse de côté les commandes manuelles de la file.
4. À la première lecture réussie après au moins trois minutes au même compteur positif, vérifie qu’un autre titre devient actif. Dans **Diagnostics**, retrouve le titre et l’AppID précédents et relève la durée. Exemple pour quatre cartes : « 4 cartes restantes depuis 0 h 3 min. Passage au jeu suivant. » Si le titre reste actif, relève le statut affiché (seul jeu admissible, rotation suspendue ou lecture échouée). Si le délai est écoulé, tu peux cliquer sur le compteur pour demander une lecture.

**Modèle de résultat à copier**

`Badge Steam : __ | RC8 après lecture confirmée : __ | Durée dans Diagnostics : __ | Jeu suivant : oui/non`

Si aucune entrée n’apparaît, écris « aucune entrée » dans le champ de durée. Aucun identifiant ni cookie n’est nécessaire. Après l’essai, tu peux rétablir **120 minutes**.
