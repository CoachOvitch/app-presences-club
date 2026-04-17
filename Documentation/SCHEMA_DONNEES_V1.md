# Schéma de données V1

## Objectif

Ce document décrit le schéma de données cible de la V1.

Le modèle a été volontairement simplifié pour l'usage terrain et la maintenance future.

---

## 1. users

Champs prévus :

- `id`
- `first_name`
- `last_name`
- `email`
- `phone`
- `username`
- `password`
- `is_active`
- `created_at`
- `updated_at`

Rôle :

- stocker les personnes qui se connectent à l'application

---

## 2. roles

Utilisation prévue :

- via `spatie/laravel-permission`

Rôles V1 :

- `coach`
- `manager`
- `director`
- `admin`

---

## 3. groups

Champs prévus :

- `id`
- `name`
- `description`
- `is_active`
- `created_at`
- `updated_at`

Rôle :

- représenter un groupe d'entraînement

---

## 4. group_user

Pivot prévu :

- `group_id`
- `user_id`

Rôle :

- lier un ou plusieurs coachs à un groupe

---

## 5. athletes

Champs prévus :

- `id`
- `first_name`
- `last_name`
- `birth_date`
- `category`
- `discipline`
- `group_id`
- `is_active`
- `created_at`
- `updated_at`

Rôle :

- stocker les athlètes suivis

Choix V1 :

- un athlète appartient à un seul groupe

---

## 6. training_slots

Champs prévus :

- `id`
- `group_id`
- `day_of_week`
- `start_time`
- `end_time`
- `location`
- `is_active`
- `created_at`
- `updated_at`

Rôle :

- stocker les créneaux récurrents

---

## 7. sessions

Champs prévus :

- `id`
- `group_id`
- `training_slot_id`
- `session_date`
- `start_time`
- `end_time`
- `referent_user_id`
- `status`
- `validated_at`
- `validated_by_user_id`
- `created_at`
- `updated_at`

Statuts prévus :

- `pending`
- `validated`
- `locked`

Rôle :

- représenter une séance concrète sur une date donnée

---

## 8. attendances

Champs prévus :

- `id`
- `session_id`
- `athlete_id`
- `status`
- `updated_by_user_id`
- `created_at`
- `updated_at`

Statuts prévus :

- `present`
- `absent`
- `injured`

Contrainte importante :

- une seule ligne par couple `session_id` + `athlete_id`

---

## Relations principales

- un utilisateur a un ou plusieurs rôles
- un groupe a un ou plusieurs coachs
- un athlète appartient à un groupe
- un groupe possède plusieurs créneaux
- un groupe possède plusieurs séances
- une séance possède plusieurs présences
- une présence correspond à un athlète pour une séance

---

## Règles métier à respecter

- un utilisateur inactif ne peut pas se connecter
- un coach ne voit que ses groupes
- une feuille est complète seulement si tous les athlètes ont un statut
- la validation conserve la date, l'heure et l'utilisateur
- correction possible le jour même
- verrouillage ensuite
