# Lire Diagnostics

- **Jeu ignoré car privé** signifie que Steam marque ce titre privé. Steam n’attribue pas de cartes tant que ce réglage est actif.
- **HTTP 401** signifie que Steam a refusé la lecture de la liste des jeux privés. Si la session a expiré, reconnecte-toi. Le menu **Fichier** permet de continuer sans cette vérification pour la session en cours si elle échoue de nouveau.
- **Échec de lecture** indique que le compteur précédent n’a pas pu être confirmé. Compare-le au badge du jeu dans Steam.
- Lors d’une **rotation**, Diagnostics indique le titre, les cartes restantes et la durée sans changement.

Pour suivre les événements sans interagir avec la fenêtre, ouvre PowerShell dans le dossier du programme et exécute :

```powershell
.\IdleMasterExtended.exe --diagnostics-console | ForEach-Object { $_ }
```

La sortie indique les événements et les AppID. Elle reste dans le terminal sauf si tu la rediriges vers un fichier.
