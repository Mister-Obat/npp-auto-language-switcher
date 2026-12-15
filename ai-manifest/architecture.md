# Architecture et données

**État observé des sources, pas preuve d'exécution**. Le produit est dans `AutoLangSwitcher/`, dépôt Git distinct de cet espace de travail. Références principales : [main.cpp](../AutoLangSwitcher/src/main.cpp), [PluginDefinition.cpp](../AutoLangSwitcher/src/PluginDefinition.cpp), [PluginDefinition.h](../AutoLangSwitcher/src/PluginDefinition.h), [PluginInterface.h](../AutoLangSwitcher/src/PluginInterface.h).

`main.cpp` exporte l'interface DLL Notepad++ : `setInfo` initialise les données et le plugin, `getName`, `getFuncsArray`, `beNotified`, `messageProc`, `isUnicode`. `DllMain` mémorise le module et nettoie au détachement. `PluginDefinition.cpp` porte le cycle de notifications, la configuration, les commandes et la sélection du langage.

## Configuration et effets

`pluginInit` demande le répertoire via `NPPM_GETPLUGINSCONFIGDIR`, y construit `AutoLangSwitcher_Config.ini`, crée le répertoire si possible et initialise `Settings/TargetLanguageID` à 1 si le fichier manque. `LoadSettings` lit cet ID et `TargetLanguageName`. -1 désactive ; 15 avec un nom demande une UDL. `SetUDLByName` parcourt le menu des UDL, retire éventuellement le préfixe `udf - ` et exige une égalité exacte du nom. Les écritures INI et leur réussite ne font pas l'objet d'un contrôle explicite dans ce code.

`NPPN_READY` autorise le fonctionnement et tente une application ; `NPPN_FILEOPENED` traite le buffer actif ; `NPPN_BUFFERACTIVATED` traite les buffers absents de `processedBuffers` ; `NPPN_FILECLOSED` les retire ; `NPPN_FILESAVED` recharge seulement les paramètres. Ce suivi reste en mémoire et ne constitue pas un historique persistant des choix manuels.

## Construire et restaurer

Le [script build.bat](../AutoLangSwitcher/build.bat) nécessite `cl.exe` dans un terminal développeur Visual Studio x64 (consigne du README et de l'historique). Il compile `src/*.cpp` en DLL Unicode optimisée avec les bibliothèques Win32 `user32`, `kernel32`, `shlwapi`, `shell32`, `comctl32`, puis copie `bin/AutoLangSwitcher.dll` vers `release/AutoLangSwitcher.dll`. Il crée `bin`, `obj`, `release` et écrase la DLL de livraison ; ne pas le lancer pour une simple question documentaire.

Aucun paquet, MCP, service distant ni test automatisé propre au produit n'a été identifié dans les fichiers du produit. Les API Win32/Notepad++ sont déclarées dans les sources ; leur disponibilité réelle et la version de Notepad++ installée restent non vérifiées. Les raccourcis `.lnk` de la racine ne prouvent pas un environnement installé et ne sont pas nécessaires à cette mémoire.

La mission de sauvegarde du 15 décembre 2026 a autorisé et vérifié la compilation dans un export propre, avec MSVC 14.29.30133 x64 et Windows SDK 10.0.19041.0 déjà installés. La DLL x64 produite expose les six points d’entrée attendus ; elle n’a pas été chargée dans Notepad++. Voir [restauration du produit](../AutoLangSwitcher/RESTORE.md).
