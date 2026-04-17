# Structure cible V1

## Objectif

Ce document décrit la structure cible du futur projet Laravel.

Le but est de préparer une base claire, simple et maintenable pour un novice.

---

## Dossier cible

Le futur projet applicatif devra vivre dans un dossier unique.

Exemple recommandé :

- `Prototype/v1_laravel_target`

Quand la reprise technique sera lancée, ce dossier pourra être remplacé ou enrichi par le vrai projet Laravel.

---

## Arborescence cible

```text
Prototype/v1_laravel_target/
  app/
    Enums/
    Filament/
      Resources/
    Http/
      Controllers/
    Livewire/
      Coach/
      Manager/
      Shared/
    Models/
  bootstrap/
  config/
  database/
    factories/
    migrations/
    seeders/
  public/
  resources/
    views/
      auth/
      coach/
      manager/
      director/
      dashboard/
      components/
  routes/
  storage/
  tests/
```

---

## Répartition simple des responsabilités

### `app/Models`

Contiendra les modèles principaux :

- `User`
- `Group`
- `Athlete`
- `TrainingSlot`
- `Session`
- `Attendance`

### `app/Enums`

Contiendra les statuts métier :

- statut de présence
- statut de séance
- rôles visibles

### `app/Livewire`

Contiendra les écrans interactifs simples :

- parcours coach
- suivi manager
- tableau d'accueil

### `app/Filament/Resources`

Contiendra l'administration :

- utilisateurs
- groupes
- athlètes
- créneaux
- séances

### `resources/views`

Contiendra les vues Blade sobres et lisibles.

### `database/migrations`

Contiendra la structure de base de données.

### `database/seeders`

Contiendra les données de démonstration.

---

## Principe de simplicité

Il faut rester sur :

- une seule application
- une seule base SQLite
- une seule logique de déploiement local
- peu de dossiers personnalisés

À éviter :

- API séparée
- frontend séparé
- microservices
- architecture modulaire complexe
