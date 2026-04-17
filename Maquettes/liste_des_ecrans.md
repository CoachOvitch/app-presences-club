# Liste des écrans V1

## 1. Objectif de ce document

Ce document recense les écrans principaux à prévoir dans la V1 de l'application.

L'objectif est de transformer le besoin fonctionnel en écrans simples, concrets et cohérents avec l'usage terrain du club.

La V1 doit rester volontairement simple.

---

## 2. Liste des écrans principaux

### Écran 1 - Connexion
Fonction :
- permettre à l'utilisateur de se connecter à l'application

Contenu principal :
- champ email ou identifiant
- champ mot de passe
- bouton de connexion

Utilisateurs concernés :
- Coach
- Manager sportif
- Directeur sportif
- Administrateur

---

### Écran 2 - Accueil
Fonction :
- afficher une entrée simple dans l'application selon le ou les rôles de l'utilisateur

Contenu principal :
- résumé rapide
- accès aux groupes ou aux vues de suivi
- raccourcis vers les actions les plus utiles

Exemples :
- "Mes groupes"
- "Séances à valider"
- "Suivi des validations"
- "Administration"

Utilisateurs concernés :
- tous les utilisateurs, avec contenu adapté aux droits

---

### Écran 3 - Mes groupes
Fonction :
- permettre au coach de visualiser les groupes auxquels il est affecté

Contenu principal :
- nom du groupe
- nombre d'athlètes
- prochaine séance
- accès rapide à la feuille de présence

Utilisateurs concernés :
- Coach
- éventuellement Directeur sportif ou Manager sportif s'ils disposent aussi d'une vue coach

---

### Écran 4 - Feuille de présence
Fonction :
- permettre de renseigner les présences pour une séance

Contenu principal :
- groupe concerné
- date et horaire de la séance
- liste des athlètes
- choix du statut pour chaque athlète :
  - Présent
  - Absent
  - Blessé
- bouton de validation

Exigence forte :
- écran très simple à utiliser sur téléphone
- saisie rapide en situation terrain

Utilisateurs concernés :
- Coach
- éventuellement Administrateur pour correction si besoin

---

### Écran 5 - Suivi des validations
Fonction :
- permettre au management sportif de visualiser les séances remplies ou non

Contenu principal :
- groupe
- date de séance
- coach concerné
- statut de validation
- repérage rapide des séances non validées

Utilisateurs concernés :
- Manager sportif
- Directeur sportif
- éventuellement Administrateur

---

### Écran 6 - Administration
Fonction :
- permettre de gérer la structure de base de l'application

Contenu principal :
- utilisateurs
- rôles
- groupes
- athlètes
- affectations

Utilisateurs concernés :
- Administrateur

---

## 3. Logique de priorité

Pour la V1, tous les écrans n'ont pas la même importance.

### Priorité très forte
- Connexion
- Accueil
- Mes groupes
- Feuille de présence
- Suivi des validations

### Priorité forte
- Administration

La feuille de présence reste l'écran le plus important de la V1.

---

## 4. Principe d'ergonomie

Les écrans doivent respecter les principes suivants :
- simplicité
- lisibilité
- rapidité d'action
- usage fluide sur smartphone
- compréhension immédiate par les coachs

---

## 5. Principe de progression

Cette liste constitue le socle de la V1.

Des écrans complémentaires pourront être ajoutés plus tard, par exemple :
- historique d'un athlète
- tableau de bord statistique
- alertes
- paramètres avancés
- relances automatiques