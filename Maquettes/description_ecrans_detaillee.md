# Description détaillée des écrans - V1

## 1. Objectif de ce document

Ce document décrit de manière fonctionnelle les écrans principaux de la V1 de l'application.

Il sert à préciser :
- le rôle de chaque écran
- les utilisateurs concernés
- les informations affichées
- les actions possibles
- les attentes d'usage

Ce document ne sert pas à décrire le style visuel détaillé de l'application.
Il sert d'abord à poser la structure fonctionnelle des écrans.

---

## 2. Écran de connexion

### Nom de l'écran
Connexion

### Objectif
Permettre à l'utilisateur d'accéder à l'application avec ses identifiants personnels.

### Utilisateurs concernés
- Coach
- Manager sportif
- Directeur sportif
- Administrateur

### Éléments à afficher
- nom ou logo de l'application
- champ email ou identifiant
- champ mot de passe
- bouton "Se connecter"

### Actions possibles
- saisir son identifiant
- saisir son mot de passe
- se connecter

### Attendus fonctionnels
- écran simple
- aucun élément inutile
- accès rapide à l'application

---

## 3. Écran d'accueil

### Nom de l'écran
Accueil

### Objectif
Orienter l'utilisateur vers les actions utiles selon son ou ses rôles.

### Utilisateurs concernés
- tous les utilisateurs

### Éléments à afficher
Selon le rôle de l'utilisateur, l'écran peut afficher :
- un message de bienvenue
- un accès à "Mes groupes"
- un accès à "Suivi des validations"
- un accès à "Administration"
- un accès rapide aux séances du jour
- un résumé des actions en attente

### Actions possibles
- ouvrir "Mes groupes"
- ouvrir "Suivi des validations"
- ouvrir "Administration"
- accéder rapidement à une séance

### Attendus fonctionnels
- compréhension immédiate
- accès rapide aux fonctions utiles
- contenu adapté au rôle de l'utilisateur

---

## 4. Écran "Mes groupes"

### Nom de l'écran
Mes groupes

### Objectif
Permettre au coach de visualiser les groupes qu'il encadre.

### Utilisateurs concernés
- Coach
- utilisateur multi-rôles disposant aussi d'une vue coach

### Éléments à afficher
Pour chaque groupe :
- nom du groupe
- nombre d'athlètes
- prochaine séance ou créneau principal
- accès à la feuille de présence

### Actions possibles
- consulter un groupe
- ouvrir une séance
- accéder à la feuille de présence

### Attendus fonctionnels
- repérage rapide du bon groupe
- accès direct à la saisie
- vue simple et lisible sur mobile

---

## 5. Écran "Feuille de présence"

### Nom de l'écran
Feuille de présence

### Objectif
Permettre au coach de renseigner les présences pour une séance donnée.

### Utilisateurs concernés
- Coach
- éventuellement Administrateur si correction autorisée

### Éléments à afficher
- nom du groupe
- date de la séance
- heure de début
- heure de fin théorique
- liste des athlètes

Pour chaque athlète :
- prénom
- nom
- statut à choisir :
  - Présent
  - Absent
  - Blessé

En bas de l'écran :
- bouton "Valider la séance"

### Actions possibles
- attribuer un statut à chaque athlète
- modifier un statut avant validation
- valider la séance
- éventuellement corriger la feuille selon les règles de gestion

### Attendus fonctionnels
- c'est l'écran le plus important de la V1
- il doit être utilisable très rapidement sur téléphone
- le coach doit pouvoir remplir la feuille en environ 1 à 2 minutes
- la lecture et la saisie doivent être fluides sur le terrain

---

## 6. Écran "Suivi des validations"

### Nom de l'écran
Suivi des validations

### Objectif
Permettre au management sportif de voir quelles séances sont validées ou non.

### Utilisateurs concernés
- Manager sportif
- Directeur sportif
- éventuellement Administrateur

### Éléments à afficher
Pour chaque séance :
- groupe
- date
- horaire
- coach concerné
- statut de validation

### Statuts affichés
- validé
- non validé
- éventuellement en attente si un état intermédiaire est retenu

### Actions possibles
- consulter les séances
- repérer les séances non validées
- vérifier rapidement les groupes ou coachs en retard
- éventuellement ouvrir une feuille en lecture selon les droits prévus

### Attendus fonctionnels
- lecture rapide
- information immédiatement compréhensible
- vue utile pour le pilotage opérationnel

---

## 7. Écran "Administration"

### Nom de l'écran
Administration

### Objectif
Permettre la gestion de la structure de base de l'application.

### Utilisateurs concernés
- Administrateur

### Rubriques à prévoir
- Utilisateurs
- Rôles
- Groupes
- Athlètes
- Affectations

### Actions possibles
- créer un utilisateur
- modifier un utilisateur
- activer ou désactiver un utilisateur
- attribuer un ou plusieurs rôles
- créer un groupe
- modifier un groupe
- affecter un coach à un groupe
- créer une fiche athlète
- modifier une fiche athlète
- affecter un athlète à un groupe

### Attendus fonctionnels
- structure claire
- navigation simple
- administration compréhensible sans complexité inutile

---

## 8. Principes fonctionnels communs à tous les écrans

Les écrans de la V1 doivent respecter les principes suivants :
- simplicité
- lisibilité
- rapidité d'action
- cohérence entre les écrans
- compatibilité mobile
- compréhension immédiate

L'application doit être pensée en priorité pour l'usage terrain, notamment pour les coachs.

---

## 9. Priorité entre les écrans

### Priorité absolue
- Feuille de présence

### Priorité très forte
- Connexion
- Accueil
- Mes groupes
- Suivi des validations

### Priorité forte
- Administration

La qualité de la V1 dépend d'abord de la qualité du parcours coach et de la feuille de présence.

---

## 10. Quand modifier ce document

Ce document doit être modifié si l'on change :
- le rôle d'un écran
- les informations affichées
- les actions possibles
- le parcours utilisateur
- l'ordre logique des écrans
- les besoins fonctionnels liés à un écran

Ce document n'a pas vocation à porter seul les choix de design visuel détaillé.