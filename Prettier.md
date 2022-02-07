
Pour l'installer, il faut suivre ces étapes :
- Installer l'extension
![](images/install_prettier.png)

Après l'installation, il faut configurer prettier sinon le formattage n'est pas correct.

- Aller dans les paramètres de prettier :
![](images/prettier_settings.png)

* Inscrire le chemin vers le fichier de configuration de prettirt :
![](images/prettier_path.png)
  Pour moi, le chemin vers le fichier de configuration est C:\Users\xxx\ProjetEcole\interior-exercice\interior-design\vscode-settings\.prettierrc
  
* Dans le fichier .prettierrc, copier ce code :
```json
{
    "tabWidth": 2,
    "useTabs": false,
    "bracketSameLine": true,
    "htmlWhitespaceSensitivity": "ignore"
}
```

