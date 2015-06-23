### Pré-requis  
Avant de commencer vous aurez besoin de :  
* Un **hébergement web PHP supportant PDO** (des hébergements gratuits existent : _sHost_, _Olympe_...)
* Une **base de données MySQL** (ou ses alternatives)
* Un éditeur de texte (Notepad++, Sublime Text...)  

### Etape 1 : l'API en ligne  
La première étape consiste à mettre en ligne une copie de l'API disponible [ici](https://github.com/Multifruits/modbrowser-api/commit/c7afb80c4fd4e8562011d090ada3b397086a646b).  

Ensuite éditez les lignes suivantes selon votre cas :  
`$host = ''; // Database host  
$name = ''; // Database name  
$id = ''; // Database ID  
$pwd = ''; // Database password  

$modtable = 'mb_mods'; // Mods table name  
$versiontable = 'mb_version'; // Versions table name`


Accédez enfin à l'URL de votre API (en rajoutant à sa fin ?mode=install). Les tables nécessaires à son fonctionnement seront automatiquement créées.  

### Etape 2 : le plugin
Pour relier l'API en ligne à modbrowser, vous aurez besoin d'un plugin que vous distribuerez à vos utilisateurs.  
Pour ce faire prenez exemple sur le code suivant :  
`/*`
 `* ===============================`
 `*  modbrowser's minecraft plugin`
 `*                 by Multifruits`
 `* ===============================`
 `*/`
`{`
  `"name": "minecraft mods",`
  `"author": "Multifruits",`
  `"version": "1.0",`
  `"api": {`
    `"version": "2.0",`
    `"url": "http://modbrowser.shost.ca/api/v2/"`
  `},`
  `"game": {`
    `"name": "Minecraft",`
    `"path": "%HOMEPATH%\\AppData\\Roaming\\.minecraft",`
    `"resourcesPath": "%gamePath%\\mods",`
  `},`
  `"modsExtension": ".jar"`
`}`

Modifiez le selon votre cas et enregistrez-le en `.json` pour ensuite le distribuer à votre utilisateur qui le placeront dans le dossier `plugins`.  
C'est bon, vous êtes prêt à utiliser votre plugin !  

Pour ajouter des mods, éditez les tables des mods et des versions en reliant chaque version à un mod (via PhpMyAdmin ou autre).