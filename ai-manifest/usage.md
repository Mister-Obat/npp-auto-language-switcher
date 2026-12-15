# Utiliser AutoLangSwitcher

**Intention documentée** : garder un environnement de notes cohérent, préserver la coloration des fichiers de code et le choix manuel par onglet. Public : utilisateurs de Notepad++ ; les UDL sont pris en charge dans l'implémentation, avec les limites de nom décrites dans [la validation](validation.md).

## Installer et choisir

Le [README du produit](../AutoLangSwitcher/README.md) décrit la copie de `AutoLangSwitcher.dll` dans le sous-dossier `plugins/AutoLangSwitcher` de Notepad++, puis son redémarrage. Le [binaire historique publié](https://github.com/Mister-Obat/npp-auto-language-switcher/raw/a418e62b7107bbf20ee44322ea9d8a1e82affb5d/release/AutoLangSwitcher.dll) reste disponible ; son chargement n’a pas été retesté. La sauvegarde du 15 décembre 2026 a compilé les sources dans un export propre et vérifié la DLL produite x64 et ses exports, sans la charger dans l’éditeur ; voir [restauration](../AutoLangSwitcher/RESTORE.md). Les DLL générées sont désormais exclues du suivi Git. Aucun téléchargement ni installation n'a été exécuté.

Le menu observé dans [main.cpp](../AutoLangSwitcher/src/main.cpp), fonction `commandMenuInit`, expose exactement :
- `Set Current as Default` : enregistrer le langage du document actif comme défaut global.
- `Disable / Reset Config` : enregistrer l'ID -1 et vider le nom ; désactive la bascule, sans effacer l'INI.
- `About` : affiche la version annoncée v1.3 et l'ID cible ; propose un lien de don.

Le [code](../AutoLangSwitcher/src/PluginDefinition.cpp), `checkAndForceLanguage`, ne bascule que si le langage courant vaut 0 (Normal Text). La protection est fondée sur le langage détecté, pas sur une liste d'extensions. Une extension inconnue encore reconnue comme texte brut peut donc être concernée. L'absence de réglage initialise l'ID 1 ; choisir explicitement le langage voulu plutôt que supposer une désactivation initiale.

**Résultat attendu à contrôler dans une session de test autorisée** : un nouveau texte et un `.txt` prennent le défaut ; un document déjà reconnu C++ reste C++ ; un choix manuel reste lors du changement d'onglet. La création de document passe dans le code par l'activation d'un buffer, sans branche dédiée `NPPN_DOCCREATED`.
