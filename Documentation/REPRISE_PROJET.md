# Reprise du projet

## Objectif

Ce document propose la voie la plus simple pour reprendre le projet sans dérive technique.

---

## Situation actuelle

Le cadrage fonctionnel est prêt.
La structure cible est prête.
La documentation novice est prête.

Le seul vrai blocage est :

- le runtime PHP local actuel n'est pas compatible avec Laravel 12 à cause de l'extension `session` absente

---

## Voie 1 - Reprise cloud Codex

### Quand la choisir

Choisir cette voie si :

- vous voulez éviter les blocages de machine locale
- vous voulez aller vite sur l'implémentation
- vous voulez un environnement déjà prêt pour Laravel

### Avantages

- moins de friction technique
- reprise rapide du développement
- moins de risques d'erreurs d'installation locale

### Principe

1. ouvrir le projet dans un environnement cloud Codex compatible PHP
2. générer le vrai projet Laravel
3. implémenter la V1
4. tester
5. rapatrier le projet proprement en local ensuite

---

## Voie 2 - Reprise locale propre

### Quand la choisir

Choisir cette voie si :

- vous voulez absolument exécuter et modifier le projet sur cette machine
- vous disposez d'un runtime PHP complet compatible Laravel

### Pré-requis exacts

- un PHP avec `session`
- Composer fonctionnel avec ce PHP
- Node.js pour le build frontend minimal

### Principe

1. vérifier le runtime PHP
2. créer le projet Laravel
3. brancher SQLite
4. installer Livewire, Filament et les rôles
5. implémenter les écrans
6. injecter les données de démonstration
7. tester et corriger

---

## Recommandation

La voie la plus simple à court terme est :

- environnement cloud Codex si disponible

La voie la plus simple à moyen terme sur votre machine est :

- reprendre localement uniquement après obtention d'un vrai runtime PHP compatible

---

## Ce qu'il ne faut plus faire

- ne plus relancer d'installation Laravel avec le PHP actuel
- ne plus multiplier les tentatives locales partielles
- ne plus complexifier l'environnement avant d'avoir validé le bon runtime
