Le vérificateur des fichiers système est un utilitaire de Windows 10 qui vérifie les problèmes de fichiers sur votre ordinateur. Pour l’exécuter, procédez comme suit 

1. Assurez-vous que les dernières mises à jour pour Windows 10 sont installées et redémarrez votre appareil. Pour en savoir plus, consultez [Mise à jour de Windows 10.](https://support.microsoft.com/en-us/help/4027667/windows-10-update)

2. Dans la zone de recherche de la barre des tâches, saisissez Invite de commande, appuyez longuement (ou cliquez avec le bouton droit) sur Invite de commandes (application Bureau) dans la liste des résultats. Sélectionnez Exécuter en tant qu’administrateur, puis Oui. 

3. Saisissez **DISM.exe /Online /Cleanup-image /Restorehealth** (notez l'espace entre chaque « / »), puis appuyez sur **Entrée. (Remarque :** cette étape peut prendre quelques minutes pour démarrer et jusqu'à 30 minutes pour se terminer.)

4. Après avoir affiché un message indiquant « l’opération s’est correctement déroulée », saisissez **sfc /scannow** (notez l’espace entre « sfc » et « / ») et appuyez sur **Entrée.**

5. Une fois que le message indiquant « Vérification 100 % terminée » s'affiche, saisissez **quitter.**