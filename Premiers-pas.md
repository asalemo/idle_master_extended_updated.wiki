[English](Getting-started)

## Installer la RC7 sous Windows x64

Télécharge le [ZIP Windows de la RC7](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.7/IdleMasterExtended-1.11.0-rc.7-win-x64.zip) et extrais toute l’archive dans un nouveau dossier. Garde les dossiers `Languages` et `runtimes` ainsi que les autres fichiers à côté de `IdleMasterExtended.exe`. Ouvre le client Steam, connecte-toi au compte qui possède tes jeux, puis lance `IdleMasterExtended.exe`.

## Se connecter à la communauté Steam

Dans la fenêtre principale, clique sur **Se connecter**, puis choisis l’une des deux méthodes.

- **Se connecter avec Steam** ouvre la page officielle de Steam dans une fenêtre WebView2 privée. Connecte-toi au même compte que dans le client Steam, valide Steam Guard si nécessaire, puis clique sur **Utiliser ce compte Steam**.
- **Saisir les informations de session** ouvre le formulaire manuel. Renseigne tes propres valeurs `sessionid` et `steamLoginSecure`. Le cookie parental est facultatif. Clique sur **Mettre à jour** pour valider la session. Garde ces valeurs hors des captures d’écran et des rapports de problème.

Clique sur **Se déconnecter** ou ferme Idle Master pour terminer la session. Les préférences, comme la langue et les listes de jeux, sont conservées. Les champs manuels, les compteurs d’activité et les diagnostics restent en mémoire. La RC7 n’écrit pas de journal d’erreurs de l’application. La connexion par navigateur nécessite le runtime Microsoft Edge WebView2 et utilise un profil privé temporaire. L’application tente de le supprimer à la fermeture. Un arrêt forcé peut laisser des fichiers temporaires. La RC7 efface les anciens champs de session de la configuration active. Des fichiers créés par une ancienne installation peuvent subsister.

[Vérifier les deux connexions et la confidentialité après fermeture](Verifier-la-confidentialite-RC7)

## Changer la langue de l’interface

Ouvre **Fichier → Réglages → Langue de l’interface**. Si l’application est en anglais, le chemin est **File → Settings → Interface Language**. Choisis **français**, une autre langue ou **Langue de Windows** pour suivre la langue du système. Clique sur **Accepter** (**Accept** en anglais), puis redémarre Idle Master. Si tu utilisais la session privée Steam, reconnecte-toi après le redémarrage.

## Tester un seul jeu installé

Le test utilise le client Steam connecté et fonctionne même avant la connexion à la communauté Steam. Ouvre **Fichier → Tester un jeu**, recherche le titre ou son AppID exact, sélectionne le jeu et clique sur **Tester un jeu**. Attends **Confirmé par Steam en … s**, puis clique sur **Arrêter le test**. Le démarrage du test met la file automatique en pause. Choisis **Reprendre le traitement** dans la fenêtre principale quand tu veux la relancer. [Marche à suivre détaillée](Tester-un-seul-jeu) · [Lire les erreurs dans Diagnostics](Lire-les-erreurs-dans-Diagnostics)

## Quand le compteur de cartes reste inchangé

Dans la file automatique, un jeu actif seul cède sa place à la première vérification réussie qui confirme le même nombre positif de cartes après le délai choisi (120 minutes par défaut). Un changement du compteur, une lecture en échec ou une pause remet la durée à zéro. Le jeu reste admissible pour un autre tour. Ouvre **Diagnostics** pour lire le titre, son AppID, les cartes restantes et la durée en heures et minutes. Si lui seul est admissible, il reste actif. Le test manuel d’un jeu conserve son fonctionnement habituel.

[Vérifier le passage au jeu suivant avec un essai de trois minutes](Verifier-la-rotation-RC7)

## Tester le compteur de cartes dans la RC7

Extrais la RC7 dans un nouveau dossier et lance-la avec Steam ouvert. Dans Fichier → Réglages, remets le délai à 120 minutes si tu avais testé la rotation en trois minutes. Dans la file automatique, note le titre actif et son nombre de cartes restantes. Ouvre le badge du même jeu dans la communauté Steam et compare les deux compteurs. Clique sur le nombre de cartes restantes dans Idle Master pour demander une nouvelle vérification.

Pour un jeu déjà suivi, si le compteur est absent ou illisible, le dernier nombre connu doit rester affiché. Si la lecture du jeu actif échoue, une nouvelle vérification est prévue après environ une minute. Un zéro confirmé permet à la file d’avancer. Un compteur positif inchangé peut toujours déclencher la rotation au délai choisi. Steam décide de la distribution des cartes. En cas d’écart, indique les deux nombres, le titre et si Steam te voit en jeu. Garde tes informations de session privées.
