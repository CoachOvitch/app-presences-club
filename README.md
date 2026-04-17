# Application présences club - préparation V1

## État actuel

Le cadrage fonctionnel est validé.
La stack cible est validée :

- Laravel 12
- Blade
- Livewire
- Filament
- SQLite
- spatie/laravel-permission

Le blocage actuel est purement environnemental :

- le PHP local actuellement téléchargé fonctionne
- mais il ne contient pas l'extension `session`
- or Laravel 12 exige cette extension

Conclusion :
le projet V1 est préparé, mais l'implémentation Laravel complète ne doit reprendre qu'avec un runtime PHP local compatible.

---

## Ce qui a déjà été fait

- lecture et prise en compte du cadrage projet
- validation de la stack la plus simple pour un novice
- définition de l'arborescence technique cible
- définition du schéma de données cible
- identification précise du blocage environnement
- préparation de la structure cible du projet
- création de la documentation de pilotage

---

## Objectif de la V1

Construire une application web locale, simple et maintenable pour :

- les coachs : saisir rapidement les présences
- les managers sportifs : suivre les validations
- les administrateurs : gérer utilisateurs, rôles, groupes et athlètes

Priorités absolues :

- simplicité
- usage terrain sur smartphone
- clarté des rôles
- maximum de choses modifiables sans coder
- documentation novice

---

## Structure préparée

La structure cible a été préparée dans :

- `Prototype/v1_laravel_target`

Les documents de référence ajoutés sont :

- `README.md`
- `CONFIGURATION.md`
- `CHANGELOG.md`
- `TODO.md`
- `Documentation/STRUCTURE_CIBLE_V1.md`
- `Documentation/SCHEMA_DONNEES_V1.md`
- `Documentation/PRE-REQUIS_PHP.md`
- `Documentation/REPRISE_PROJET.md`

---

## Reprise la plus simple ensuite

Deux voies simples sont possibles.

### Option 1 - Reprise locale propre

À privilégier si vous voulez garder un projet entièrement sur votre machine.

Il faut uniquement :

- un runtime PHP compatible Laravel 12
- Composer
- Node.js pour le build frontend minimal

Le point le plus important est d'avoir un PHP avec toutes les extensions nécessaires.

### Option 2 - Reprise dans un environnement cloud Codex

À privilégier si vous voulez éviter les blocages de machine locale.

Dans ce cas :

- on implémente la V1 dans un environnement prêt pour PHP/Laravel
- puis on rapatrie le projet proprement en local ensuite

Cette option est souvent la plus simple quand la machine locale n'a pas encore le bon runtime.

---

## Prochaine étape recommandée

La prochaine étape utile n'est pas de retenter des installations au hasard.

La prochaine étape utile est :

1. obtenir un runtime PHP local compatible
2. lancer la création réelle du projet Laravel
3. implémenter les écrans V1
4. charger les données de démonstration
5. tester et corriger

Tout le cadrage nécessaire pour cette reprise est déjà prêt dans les fichiers fournis.
