Le dossier WinSxS (C:\Windows\WinSxS) est un dossier système présent sur Windows 7, 8.1 et 10 qui peut devenir assez volumineux avec le temps.
En effet, ce dernier peut atteindre une taille de disque plusieurs Go.
Ainsi pour [libérer de la place disque](https://www.malekal.com/liberer-espace-disque-windows/), vous pouvez chercher à supprimer des éléments présents dans le dossier WinSxS.



Ouvrez une invite de commandes en administrateur. puis saisissez la commande DISM suivante
`Dism.exe /online /Cleanup-Image /StartComponentCleanup`
`Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase`