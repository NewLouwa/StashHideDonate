# Hide Donate

[English](../README.md)

Masque le bouton « Faire un don » dans la barre de navigation de Stash sur ordinateur et mobile. Les autres liens restent visibles. Le plugin utilise uniquement du CSS et ne demande aucun réglage.

| Avant | Après |
| --- | --- |
| ![Nouveau, Faire un don, statistiques, paramètres et aide](../docs/clean-fr-FR-before.png) | ![Nouveau, statistiques, paramètres et aide](../docs/clean-fr-FR-after.png) |

## Installation et mises à jour

1. Ouvrez **Paramètres → Plugins → Plugins disponibles**. Si **NewLouwa** figure déjà dans la liste, passez à l’étape 3.
2. Ajoutez **NewLouwa** avec le chemin local `newlouwa`, puis enregistrez cette URL de source.

```text
https://newlouwa.github.io/Stash-Plugins/index.yml
```

3. Installez **Hide Donate** et actualisez la page. Pour les mises à jour ou la désinstallation, ouvrez **Plugins installés**.

Vous utilisez déjà la source dédiée ou une copie manuelle ? Conservez cette installation ou retirez-la avant de passer à la source commune pour éviter les doublons.

## Installation manuelle

Extrayez [le ZIP](../StashHideDonate-1.0.0.zip) dans un nouveau sous-dossier `StashHideDonate` du répertoire des plugins. Rechargez les plugins et actualisez la page. Pour rétablir le bouton, désactivez Hide Donate et actualisez la page.

Testé sur Stash 0.32.1. Le navigateur doit prendre en charge `:has()`. Le lien peut réapparaître si Stash modifie son adresse ou les classes du bouton.
