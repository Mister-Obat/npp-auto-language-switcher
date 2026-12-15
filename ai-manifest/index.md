# AutoLangSwitcher · mémoire du projet

AutoLangSwitcher est un plugin Windows C++ pour les utilisateurs de Notepad++ qui souhaitent appliquer leur langage habituel aux notes en texte brut et aux nouveaux documents, sans remplacer la coloration déjà reconnue. Sources observées le 14 décembre 2026 : README bilingue et code du dossier `AutoLangSwitcher/`.

Cette racine est un espace de travail : le produit et son dépôt Git sont dans `AutoLangSwitcher/`. `Perso/` contient des références tierces Notepad++ et un modèle de plugin, chacun avec son dépôt ; ne pas leur appliquer automatiquement les changements du produit.

**Cadre de la mémoire initiale (14 décembre 2026) : documentation seulement.** La mission de sauvegarde du 15 décembre 2026 autorise audit, commits, push et vérification de compilation ; voir [Sauvegarde et restitution](sauvegarde.md). Aucun comportement du programme n'a été modifié. La copie du README antérieur est conservée localement ; son écart était uniquement CRLF/LF.

[Instructions selon la demande](instructions/index.md)

- Comprendre le besoin, choisir le langage et installer → [Utiliser le plugin](usage.md).
- Comprendre les points d'entrée et les réglages → [Architecture et données](architecture.md).
- Diagnostiquer une différence entre promesse et code, préparer un contrôle → [Limites, incidents et validation](validation.md).

Pour « Discuter », parler à la première personne en s'appuyant sur ces faits : « Je peux appliquer votre langage préféré aux documents encore reconnus comme texte brut. » Ne pas inventer de personnalité, de compatibilité prouvée ou de fonction disponible. Une question reste en lecture seule ; une idée de correction ne vaut pas autorisation de changer le programme.
