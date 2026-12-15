# Limites, incidents et validation

Le bloc historique de [PluginDefinition.cpp](../AutoLangSwitcher/src/PluginDefinition.cpp) conserve des incidents utiles : incompatibilité DLL 32/64 bits, mauvais alignement de `FuncItem` provoquant un crash au chargement, écriture interdite dans Program Files, noms de langage mal encodés, réentrance et problèmes de souris. Ce sont des récits de développement, pas des résultats de test actuels.

## Contradictions à garder visibles

- L'historique annonce `messageProc` corrigé pour retourner TRUE ; [main.cpp](../AutoLangSwitcher/src/main.cpp) retourne actuellement FALSE. L'impact sur les messages doit être vérifié avant toute décision de correction.
- L'historique dit avoir désactivé `NPPN_READY` et `NPPN_BUFFERACTIVATED`, et cite `NPPN_DOCCREATED` comme déclencheur valide. Le gestionnaire actuel utilise READY et BUFFERACTIVATED, sans branche DOCCREATED. Les commentaires historiques ne décrivent donc pas l'état courant.
- Le README annonce le respect du choix manuel ; le code mémorise les buffers déjà traités, mais cet audit n'a pas validé les ordres d'événements ni les sessions restaurées.
- Le commentaire historique mentionne la fragilité des noms ANSI ; la sélection standard utilise des IDs, mais les UDL et l'enregistrement du défaut emploient encore `NPPM_GETCURRENTLANGUAGENAME`. La compatibilité de l'interface déclarée avec la version hôte doit être contrôlée, sans conclure ici à un défaut démontré.

## Protocole proposé, non exécuté

Dans un Notepad++ de test, avec sauvegarde de la configuration et une DLL compatible : choisir un défaut standard ; ouvrir texte brut, code reconnu, extension inconnue ; créer un document ; changer manuellement le langage puis alterner les onglets ; fermer/rouvrir le fichier ; désactiver et recommencer ; tester une UDL avec nom exact ; redémarrer avec des onglets restaurés ; enregistrer pour vérifier le rechargement INI. Contrôler langage affiché, absence de boucle, stabilité de la souris, persistance des réglages et absence de modification du contenu des documents. Relever version hôte, architecture, provenance du binaire et résultats.

**Pistes seulement** : rapprocher commentaires et comportement, vérifier ABI des en-têtes et retours d'écriture INI. Aucune correction de fond décidée ni appliquée dans cette mission. En cas d'incident, commencer par les sources ci-dessus et l'état de configuration, sans installer, lancer de build ni changer le langage d'un document utilisateur pour le seul documenter.

## Contrôle de sauvegarde du 15 décembre 2026

Réussis dans un export propre des fichiers destinés à Git : compilation du script `build.bat` avec MSVC 14.29.30133 x64 / SDK 10.0.19041.0, inspection du format PE x64 et des exports `setInfo`, `getName`, `getFuncsArray`, `beNotified`, `messageProc`, `isUnicode`, lecture XML du preset UDL et contrôle des liens locaux. Aucun chargement de la DLL dans l’éditeur ni modification de profil utilisateur. Le protocole interactif ci-dessus reste non exécuté.
