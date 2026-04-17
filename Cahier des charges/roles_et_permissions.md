# Rôles et permissions

## 1. Principe général

L'application repose sur 4 rôles principaux :
- Coach
- Manager sportif
- Directeur sportif
- Administrateur

Un même utilisateur peut cumuler plusieurs rôles.

Les droits visibles dans l'application résultent de l'addition des permissions associées à chacun des rôles attribués.

Exemple :
- un utilisateur Coach + Manager sportif peut faire l'appel de ses groupes et consulter les vues de suivi relevant du management sportif
- un utilisateur Manager sportif + Administrateur cumule les fonctions de pilotage sportif et de gestion de la structure de l'application

---

## 2. Rôle : Coach

### 2.1 Finalité du rôle
Le coach utilise l'application pour renseigner les présences des groupes dont il a la charge.

### 2.2 Le coach peut
- se connecter à l'application
- accéder à ses groupes
- consulter les séances liées à ses groupes
- ouvrir une feuille de présence
- renseigner le statut des athlètes
- valider une séance
- corriger une feuille validée le jour même si cette règle est maintenue

### 2.3 Le coach ne peut pas
- créer ou supprimer des utilisateurs
- attribuer des rôles
- créer des groupes
- affecter des athlètes à des groupes
- modifier les paramètres généraux de l'application
- consulter l'ensemble des groupes du club sauf s'il dispose d'un autre rôle

---

## 3. Rôle : Manager sportif

### 3.1 Finalité du rôle
Le manager sportif utilise l'application pour suivre le bon remplissage des présences et superviser le fonctionnement opérationnel.

### 3.2 Le manager sportif peut
- se connecter à l'application
- consulter les groupes relevant de son périmètre ou du club selon les droits définis
- voir les séances validées
- voir les séances non validées
- identifier les groupes ou coachs en retard de validation
- consulter une vue de suivi opérationnelle
- accéder à certaines feuilles de présence en lecture selon les choix retenus

### 3.3 Le manager sportif ne peut pas
- créer des comptes utilisateurs
- attribuer des rôles
- modifier la structure de base de l'application
- gérer les paramètres généraux
sauf s'il possède aussi le rôle Administrateur

---

## 4. Rôle : Directeur sportif

### 4.1 Finalité du rôle
Le directeur sportif utilise l'application pour superviser l'ensemble du fonctionnement du suivi des présences à l'échelle du club.

### 4.2 Le directeur sportif peut
- se connecter à l'application
- consulter l'ensemble des groupes
- visualiser l'état global des validations
- identifier les groupes ou créneaux non suivis
- accéder à une vue globale du remplissage des présences
- consulter les feuilles de présence selon les droits retenus

### 4.3 Le directeur sportif ne peut pas
- gérer les utilisateurs
- modifier les rôles
- structurer l'administration technique
sauf s'il possède aussi le rôle Administrateur

---

## 5. Rôle : Administrateur

### 5.1 Finalité du rôle
L'administrateur gère la structure de l'application et les éléments nécessaires à son bon fonctionnement.

### 5.2 L'administrateur peut
- créer un utilisateur
- modifier un utilisateur
- activer ou désactiver un compte
- attribuer un ou plusieurs rôles à un utilisateur
- créer un groupe
- modifier un groupe
- affecter un coach à un groupe
- créer un athlète
- modifier une fiche athlète
- affecter un athlète à un groupe
- gérer les éléments de base nécessaires à la V1
- corriger une feuille de présence si les règles de gestion le permettent

### 5.3 L'administrateur ne remplit pas nécessairement une fonction sportive
Le rôle Administrateur correspond avant tout à une fonction de gestion de l'outil.
Une personne Administrateur peut aussi avoir un rôle sportif, mais ce n'est pas obligatoire.

---

## 6. Logique multi-rôles

### 6.1 Principe
Un utilisateur peut avoir plusieurs rôles en même temps.

### 6.2 Effet
Les permissions visibles dans l'application s'additionnent.

### 6.3 Exemples
- Coach + Manager sportif
  - voit ses groupes
  - remplit les présences
  - consulte les vues de suivi managérial

- Manager sportif + Administrateur
  - suit les validations
  - gère les utilisateurs, groupes et affectations

- Directeur sportif + Coach
  - supervise l'ensemble du club
  - remplit aussi les présences des groupes qu'il encadre

---

## 7. Recommandations d'usage

### 7.1 Limiter le nombre d'administrateurs
Le rôle Administrateur donne des droits sensibles.
Il est recommandé de limiter ce rôle à un nombre réduit de personnes.

### 7.2 Séparer si possible fonction terrain et administration
Quand c'est possible, il est préférable de distinguer :
- les rôles de suivi sportif
- les rôles de gestion de l'outil

### 7.3 Donner uniquement les droits nécessaires
Chaque utilisateur doit disposer des droits utiles à sa mission, sans surcharge inutile.

---

## 8. Synthèse rapide

### Coach
Renseigne et valide les présences de ses groupes.

### Manager sportif
Suit les validations et repère les retards.

### Directeur sportif
Dispose d'une vue globale sur le fonctionnement du suivi.

### Administrateur
Gère la structure, les comptes, les groupes et les affectations.

### Multi-rôles
Un même utilisateur peut cumuler plusieurs rôles.