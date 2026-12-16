# interop-skills

*English version: [README.en.md](README.en.md)*

Skills d'interopérabilité en santé en France, packagés comme plugin [Claude Code](https://claude.com/claude-code) et utilisables par tout assistant IA compatible (Claude, Mistral, ...), maintenus par l'ANS (Agence du Numérique en Santé).

## À quoi ça sert ?

Si vous implémentez ou produisez des ressources FHIR en France (API, serveur FHIR, stockage, batch...), ces skills aident votre assistant IA (Claude, Mistral, ou autre) à trouver **la bonne spec au bon moment** : version FHIR à utiliser, IG existant pour votre cas d'usage, terminologies françaises, gouvernance CI-SIS — plutôt que de réinventer une solution déjà spécifiée ou de partir sur une base obsolète.

## Skills disponibles

- **[fhir-france-implementer](fhir-france-implementer/SKILL.md)** — Pour les développeurs qui implémentent ou produisent des ressources FHIR (API, serveur FHIR, stockage, batch...) : quelle version FHIR utiliser (R4/R5/R6, alignement EHDS), catalogue des IGs publiés (FR Core, guides ANS, OSIRIS...), terminologies (SMT, NOS), gouvernance CI-SIS. Ne couvre pas la rédaction/publication d'IG (FSH/SUSHI, release) — voir `fhir-france-ig-builder` ci-dessous.
- **[fhir-france-implementer-en](fhir-france-implementer-en/SKILL.md)** — Doublon anglais synchronisé de `fhir-france-implementer`, même contenu, mêmes sources.
- **[fhir-france-ig-builder](fhir-france-ig-builder/SKILL.md)** — Pour les auteurs/éditeurs d'IG FHIR français : démarrer un IG à partir du repo modèle ANS, conventions FSH/SUSHI (nommage, alias, bindings), workflow Git/GitHub (branche + PR, template ANS), préparation d'une release (correspondance statut CI-SIS ↔ `sushi-config.yaml`/`publication-request.json`, change-log, milestones). Ne couvre pas la consommation de ressources FHIR déjà publiées — voir `fhir-france-implementer` ci-dessus.
- **[fhir-france-ig-builder-en](fhir-france-ig-builder-en/SKILL.md)** — Doublon anglais synchronisé de `fhir-france-ig-builder`, même contenu, mêmes sources.

## Installation

### Via le marketplace de plugins Claude Code (recommandé)

```
claude plugin marketplace add ansforge/interop-skills
claude plugin install fhir-france-implementer@interop-skills
```

Pour rédiger ou publier un IG FHIR, installer aussi (ou à la place) le skill `fhir-france-ig-builder` :

```
claude plugin install fhir-france-ig-builder@interop-skills
```

Ou, dans une session Claude Code interactive :

```
/plugin marketplace add ansforge/interop-skills
/plugin install fhir-france-implementer@interop-skills
/plugin install fhir-france-ig-builder@interop-skills
```

Les versions anglaises s'installent de la même façon (`fhir-france-implementer-en`, `fhir-france-ig-builder-en`). Installer une seule langue par skill : la version française et la version anglaise sont des doublons.

### Installation manuelle (sans plugin)

Clonez ou copiez le dossier du skill voulu (`fhir-france-implementer/` ou `fhir-france-ig-builder/`, ou leur version `-en`) dans votre répertoire de skills Claude Code :

- Pour tous vos projets : `~/.claude/skills/<nom-du-skill>/`
- Pour un projet donné : `<votre-projet>/.claude/skills/<nom-du-skill>/`

## Contribuer

Un cas d'usage non couvert par un IG existant ? Avant de concevoir une solution ad hoc, écrivez une **expression de besoin** auprès de l'ANS — c'est le point d'entrée officiel du processus de gouvernance CI-SIS (voir `fhir-france-implementer/references/gouvernance-cisis.md`).

Une spec référencée ici pose un problème concret (ambiguïté, question d'implémentation, suggestion) ? Les retours sont les bienvenus via les **issues GitHub du repo concerné** (ex. `github.com/ansforge/<repo>/issues`).

Pour proposer une amélioration de ces skills eux-mêmes, ouvrez une issue ou une PR sur ce dépôt.

## Licence

Ce dépôt est distribué sous licence Apache 2.0 — voir le fichier [LICENSE](LICENSE).
