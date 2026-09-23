Depuis la migration vers [WXT](https://wxt.dev/), le code n’est plus dans quelques fichiers à plat, mais organisé en dossiers dédiés.

## [entrypoints/](https://github.com/Association-WPFR/SPTE/tree/main/entrypoints)
Les points d’entrée de l’extension, ceux que WXT assemble pour générer le manifest et les scripts finaux.

* [`spte.content.js`](https://github.com/Association-WPFR/SPTE/blob/main/entrypoints/spte.content.js) — le script de contenu, injecté sur translate.wordpress.org, qui déclenche l’analyse typographique et construit l’interface d’SPTE.
* [`background.js`](https://github.com/Association-WPFR/SPTE/blob/main/entrypoints/background.js) — active ou désactive l’icône de l’extension selon l’onglet actif (voir [Quelles autorisations demande SPTE](Quelles-autorisations-demande-SPTE-et-pourquoi)).
* [`popup/`](https://github.com/Association-WPFR/SPTE/tree/main/entrypoints/popup) — la popup de réglages (`index.html`, `main.js`, `style.css`).
* `style.css` — styles injectés dans la page translate.wordpress.org.

## [utils/](https://github.com/Association-WPFR/SPTE/tree/main/utils)
La logique métier, indépendante du DOM du navigateur autant que possible, ce qui permet de la tester sans navigateur.

* [`rules.js`](https://github.com/Association-WPFR/SPTE/blob/main/utils/rules.js) — les expressions régulières de détection, et les données qu’elles utilisent (mots déconseillés, extensions de fichiers…), anciennement dans un fichier `data.js` séparé.
* [`helpers.js`](https://github.com/Association-WPFR/SPTE/blob/main/utils/helpers.js) — fonctions utilitaires génériques.
* [`dom.js`](https://github.com/Association-WPFR/SPTE/blob/main/utils/dom.js) — manipulations DOM spécifiques aux tableaux de GlotPress.
* [`settings.js`](https://github.com/Association-WPFR/SPTE/blob/main/utils/settings.js) — gestion des réglages utilisateur·ice.
* [`warnings.js`](https://github.com/Association-WPFR/SPTE/blob/main/utils/warnings.js) — construction des messages d’avertissement affichés.
* `fixtures/` — pages HTML de test utilisées par les tests Vitest.

## Spécificités des WebExtensions
Contrairement à l’ancien code, il n’y a plus de fichier `manifest.json` déclarant `content_scripts` à la main : c’est WXT qui génère le manifest final à partir des entrypoints et de [`wxt.config.js`](https://github.com/Association-WPFR/SPTE/blob/main/wxt.config.js) (voir [Le Manifest](Manifest)). L’ordre des imports JavaScript classiques (`import ... from ...`) dans `spte.content.js` remplace l’ancien ordre de chargement des scripts.
