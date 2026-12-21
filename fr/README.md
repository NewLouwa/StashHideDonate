# Hide Donate

[English](../README.md) · [Télécharger le ZIP](../StashHideDonate-1.0.0.zip) · [Signaler un problème](https://github.com/NewLouwa/StashHideDonate/issues)

Masquez **Faire un don** dans la barre de navigation de Stash sur ordinateur et mobile. Les autres commandes et les liens de don ailleurs dans l’interface restent accessibles.

| Avant | Avec Hide Donate |
| --- | --- |
| ![Faire un don apparaît entre Nouveau et les statistiques](../docs/clean-fr-FR-before.png) | ![Nouveau côtoie les statistiques, les paramètres et l’aide](../docs/clean-fr-FR-after.png) |

*Barre de la page Scènes dans Stash 0.32.1, capturée sur une instance Docker isolée.*

## Démarrage rapide

**Vous utilisez déjà la source NewLouwa ?** Installez **Hide Donate** dans **Paramètres → Plugins → Plugins disponibles**, puis actualisez la page.

Sinon, ajoutez la source commune une seule fois dans ce même panneau. Indiquez **NewLouwa** comme nom et `newlouwa` comme chemin local, puis collez cette URL.

```text
https://newlouwa.github.io/Stash-Plugins/index.yml
```

Enregistrez la source, installez **Hide Donate** et actualisez la page. Une seule règle CSS s’applique à tous les utilisateurs de l’instance. Aucun réglage ni service supplémentaire n’est nécessaire.

## Vérifier le résultat sur la page Scènes

1. Ouvrez **Scènes** et repérez **Nouveau** dans la barre du haut.
2. Vérifiez que le cœur et le libellé **Faire un don** ont disparu. Les statistiques, les paramètres et l’aide restent accessibles.
3. Pour rétablir le lien, désactivez **Hide Donate** dans **Paramètres → Plugins** et actualisez la page. Réactivez le plugin pour masquer à nouveau le lien.

## Mises à jour et installation manuelle

Pour mettre à jour ou désinstaller une copie issue du catalogue, ouvrez **Plugins installés**. Actualisez la page après chaque changement.

Pour une installation manuelle, [téléchargez le ZIP](../StashHideDonate-1.0.0.zip) et extrayez-le dans un dossier nommé `StashHideDonate` à l’intérieur du répertoire des plugins de Stash. Les fichiers YAML et CSS doivent se trouver directement dans ce dossier. Rechargez les plugins et actualisez la page.

Gardez une seule copie. Avant de passer au catalogue commun, désinstallez la copie issue de la source dédiée ou déplacez le dossier manuel hors du répertoire des plugins, puis rechargez les plugins.

## Compatibilité et dépannage

Testé avec Stash **0.32.1** en français et en anglais. Le navigateur doit prendre en charge `:has()` en CSS. La règle cible l’adresse du lien et les classes du bouton. Vous pouvez donc changer de langue sans modifier le plugin.

- **Le plugin est introuvable ?** Vérifiez que Stash peut accéder à la source et que son URL se termine par `index.yml`.
- **Le bouton reste visible ?** Vérifiez que Hide Donate est actif, puis forcez l’actualisation de la page. Si Stash a modifié le bouton ou le lien, [signalez le problème](https://github.com/NewLouwa/StashHideDonate/issues) en précisant les versions de Stash et du navigateur.
- **Le bouton reste masqué après désactivation ?** Recherchez une seconde copie du plugin ou une règle CSS personnalisée qui masque le lien.

## Licence

Hide Donate est distribué sous [licence MIT](../LICENSE). © 2026 NewLouwa.
