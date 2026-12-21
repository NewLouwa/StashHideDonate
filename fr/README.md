# Hide Donate

[English](../README.md)

Ce plugin CSS masque le lien « Faire un don » dans la barre de navigation de Stash sur ordinateur et mobile pour tous les utilisateurs. Les liens de don ailleurs restent visibles. Aucun réglage ni tâche en arrière-plan.

## Installation

1. Dans **Paramètres → Plugins → Plugins disponibles**, ajoutez une source nommée **Hide Donate** avec le chemin local `hide-donate`.
2. Collez cette URL et enregistrez la source.

```text
https://raw.githubusercontent.com/NewLouwa/StashHideDonate/main/index.yml
```

3. Installez **Hide Donate** puis actualisez la page.

Évitez les doublons. Si le plugin est déjà installé manuellement, déplacez son dossier hors du répertoire des plugins et rechargez les plugins avant de passer à la source.

### Installation manuelle

Copiez le sous-dossier `StashHideDonate` contenant les fichiers YAML et CSS dans le dossier des plugins de Stash. Rechargez les plugins dans Paramètres → Plugins, puis actualisez la page.

Conçu pour Stash 0.32.1 et les navigateurs compatibles avec `:has()`. Le sélecteur vérifie à la fois l’adresse Open Collective et les classes du bouton. Si Stash les modifie, le lien peut réapparaître.

## Rétablir le bouton

Désactivez Hide Donate et actualisez la page. Pour désinstaller le plugin, retirez son dossier, rechargez les plugins et actualisez la page.
