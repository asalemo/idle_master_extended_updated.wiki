# Vérifier les deux connexions après fermeture de la RC6

[English](RC6-sign-in-privacy-test) · [Premiers pas](Premiers-pas)

Ce test se fait sur ton PC. Garde ton mot de passe, tes codes Steam Guard et tes cookies sur ton appareil. Pour rendre compte du résultat, le nom de l’étape et « réussi », « échec » ou « non testé » suffisent.

## Préparer un témoin

Extrais tout le ZIP Windows x64 de la RC6 dans un dossier neuf et vide. Ouvre le client Steam, puis lance `IdleMasterExtended.exe`. Dans **Fichier → Réglages → Langue de l’interface**, choisis explicitement **français** et clique sur **Accepter**. Note ce choix pour le vérifier au redémarrage. Si la fenêtre te propose de redémarrer, fais-le avant le test.

## Essai 1 — Connexion avec Steam

1. Clique sur **Se connecter → Se connecter avec Steam**. Sur la page officielle de Steam, connecte-toi et valide Steam Guard si nécessaire. Clique sur **Utiliser ce compte Steam**. Vérifie qu’Idle Master indique que la connexion est établie.
2. Quitte Idle Master **sans cliquer sur Se déconnecter**. Si la fenêtre disparaît dans la zone de notification, quitte aussi l’application depuis cette zone. Dans le Gestionnaire des tâches, vérifie que `IdleMasterExtended.exe` a disparu. Tu peux laisser Steam ouvert.
3. Avant de relancer Idle Master, attends environ 15 secondes. Dans l’Explorateur, ouvre `%TEMP%` et cherche `IdleMasterExtended-WebView2-*`. Compare l’heure des dossiers avec celle de ton essai. Après une fermeture normale, le dossier temporaire de cet essai devrait avoir disparu. Un arrêt forcé peut laisser des fichiers temporaires.
4. Relance Idle Master. Tu dois retrouver **Se connecter** et le choix explicite **français** dans les réglages.

## Essai 2 — Saisie manuelle

1. Ouvre **Se connecter → Saisir les informations de session**. Vérifie que les champs sont vides. Renseigne tes propres valeurs `sessionid` et `steamLoginSecure` de Steam Community. Le cookie parental est facultatif. Clique sur **Mettre à jour** et attends la confirmation. Si tu as utilisé le presse-papiers, efface les valeurs copiées, y compris dans **Windows + V** si l’historique est activé.
2. Quitte complètement Idle Master sans te déconnecter, comme au premier essai. Relance-le. Vérifie que **Se connecter** est proposé, que le formulaire manuel est de nouveau vide et que ta langue est conservée. Tu peux fermer le formulaire sans le remplir.

## Vérifier les diagnostics et communiquer le résultat

Dans le dossier d’extraction, vérifie qu’aucun fichier `error.log` n’est apparu. Si un incident a été affiché dans **Diagnostics** pendant un essai, vérifie que cette entrée a disparu au redémarrage. Inutile de provoquer une erreur. Le client Steam peut rester connecté indépendamment d’Idle Master. Ces contrôles portent sur l’application et son profil WebView2 temporaire ; Windows et Steam gèrent leurs propres données.

Exemple de retour : « RC6, Windows 11. Connexion Steam réussie. Saisie manuelle réussie. Reconnexion demandée dans les deux cas. Champs vides, langue conservée, aucun nouveau journal. » En cas d’écart, indique simplement l’étape et ce que tu as observé. Ne joins ni capture du formulaire, ni fichier de configuration, ni identifiant.
