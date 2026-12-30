# vue-dsfr-snippets

Ensemble de snippets pour [VueDsfr](https://github.com/dnum-mi/vue-dsfr)

## Fonctionnalités

Permet de facilement utiliser les composants de VueDsfr dans les SFC Vue :

![DsfrInputGroup](images/dsfr-input-anim.gif)

Les snippets suivent l’API de **VueDsfr 9.5.0**, et chaque composant exporté par la bibliothèque en a au moins un.

### Composants

Dans un template, tapez le nom du composant, par exemple `DsfrInputGroup`. Les composants les plus courants ont aussi des variantes, indiquées entre parenthèses, par exemple `DsfrModal (confirmation)`.

| Famille | Composants avec variantes |
| --- | --- |
| Mise en page | `DsfrContainer`, `DsfrGrid` |
| Navigation | `DsfrHeader`, `DsfrFooter`, `DsfrFooterLink`, `DsfrTabs` |
| Formulaires | `DsfrInputGroup`, `DsfrSelect`, `DsfrMultiselect`, `DsfrRange`, `DsfrSearchBar`, `EdsfrAutocomplete` |
| Contenu | `DsfrCard`, `DsfrTile`, `DsfrTiles`, `DsfrTag`, `DsfrTags`, `DsfrBadge`, `VIcon` |
| Données | `DsfrDataTable`, recommandé à la place de `DsfrTable` |
| Actions et messages | `DsfrButton`, `DsfrModal`, `DsfrNotice`, `DsfrTooltip` |

### Script

Dans du JavaScript ou du TypeScript, tapez `vd-`.

| Snippet | Effet |
| --- | --- |
| `vd-minimal-css` | Importe le CSS minimal du DSFR et de VueDsfr |
| `vd-use-scheme` | Lit et change le thème |
| `vd-init-scheme` | Impose un thème au chargement |
| `vd-language-selector` | Crée la liste des langues de `DsfrLanguageSelector` |
| `vd-random-id` | Crée un identifiant unique |
| `vd-icon-collections` | Liste les icônes à embarquer pour un usage hors ligne |
| `vd-icon-plugin`, `vd-icon-plugin-nuxt` | Fournissent ces icônes à l’application |
| `vd-types` | Importe un type de props (TypeScript) |
| `vd-button-props`, `vd-modal-actions` | Créent des boutons ou des actions de modale typés (TypeScript) |
| `vd-data-table` | Crée les en-têtes et les lignes typés d’un `DsfrDataTable` (TypeScript) |

## Notes de publications

Cf. [CHANGELOG](./CHANGELOG.md)

## Publier

Les commits suivent les [Commits conventionnels](https://www.conventionalcommits.org/fr/v1.0.0/). À chaque `feat` ou `fix` poussé sur `main`, release-please ouvre ou met à jour une PR de version, avec le numéro et le journal des modifications. Fusionner cette PR crée la release GitHub et publie l’extension sur le Marketplace.

Ne changez pas `version` dans `package.json` à la main. Si la publication échoue, relancez le job `publish` en échec.

Une fois l’extension publiée, le job `notify-discord` annonce la release sur Discord. Il lit l’URL du webhook dans le secret `DISCORD_RELEASE_WEBHOOK_URL`. S’il échoue, il se relance seul, sans republier l’extension.
