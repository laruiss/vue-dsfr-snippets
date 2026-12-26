# vue-dsfr-snippets

Ensemble de snippets pour [VueDsfr](https://github.com/dnum-mi/vue-dsfr)

## Fonctionnalités

Permet de facilement utiliser les composants de VueDsfr dans les SFC Vue :

![DsrfInputGroup](images/dsfr-input-anim.gif)

## Notes de publications

Cf. [CHANGELOG](./CHANGELOG.md)

## Publier

Les commits suivent les [Commits conventionnels](https://www.conventionalcommits.org/fr/v1.0.0/). À chaque `feat` ou `fix` poussé sur `main`, release-please ouvre ou met à jour une PR de version, avec le numéro et le journal des modifications. Fusionner cette PR crée la release GitHub et publie l’extension sur le Marketplace.

Ne changez pas `version` dans `package.json` à la main. Si la publication échoue, relancez le job `publish` en échec.
