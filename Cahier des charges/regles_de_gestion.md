# Règles de gestion

## 1. Règles liées aux utilisateurs

### 1.1 Utilisateur actif ou inactif
- un utilisateur actif peut se connecter à l'application
- un utilisateur inactif ne peut pas se connecter

### 1.2 Multi-rôles
- un utilisateur peut avoir un ou plusieurs rôles
- les rôles possibles dans la V1 sont :
  - Coach
  - Manager sportif
  - Directeur sportif
  - Administrateur
- les droits visibles dans l'application résultent de l'addition des permissions liées aux rôles attribués

---

## 2. Règles liées aux groupes

### 2.1 Affectation des coachs
- un groupe peut avoir un ou plusieurs coachs affectés
- un coach peut être affecté à un ou plusieurs groupes

### 2.2 Visibilité des groupes
- un coach ne voit que les groupes qui lui sont affectés
- un manager sportif, un directeur sportif ou un administrateur peut voir un périmètre plus large selon ses droits

---

## 3. Règles liées aux athlètes

### 3.1 Affectation à un groupe
- chaque athlète doit être rattaché à un groupe pour apparaître dans une feuille de présence
- un athlète non affecté à un groupe ne peut pas être suivi en présence

### 3.2 Données minimales athlète
Chaque fiche athlète doit comporter au minimum :
- prénom
- nom
- groupe
- catégorie ou date de naissance

---

## 4. Règles liées aux séances

### 4.1 Existence d'une séance
- une feuille de présence est liée à une séance
- une séance doit être associée à :
  - un groupe
  - une date
  - une heure de début
  - une heure de fin théorique

### 4.2 Coach de séance
- la séance est accessible au coach affecté au groupe
- selon les droits attribués, elle peut aussi être visible par le management sportif ou l'administrateur

---

## 5. Règles liées à la saisie des présences

### 5.1 Statut obligatoire
- chaque athlète présent dans la liste du groupe doit recevoir un statut pour la séance

### 5.2 Statuts de présence V1
Les statuts autorisés dans la V1 sont :
- Présent
- Absent
- Blessé

### 5.3 Complétude de la feuille
- une feuille de présence est considérée comme complète uniquement si tous les athlètes de la liste ont un statut renseigné

---

## 6. Règles liées à la validation de la séance

### 6.1 Validation par le coach
- une séance est considérée comme validée lorsqu'un coach valide la feuille de présence

### 6.2 Effet de la validation
- une séance validée apparaît comme remplie dans les vues de suivi
- la date et l'heure de validation doivent être conservées
- l'identité de l'utilisateur ayant validé la séance doit être conservée

### 6.3 Modification après validation
Pour la V1 :
- un coach ou un administrateur peut encore corriger la feuille le jour même si nécessaire
- au-delà, la feuille est considérée comme verrouillée sauf action d'administration spécifique si elle est prévue

---

## 7. Règles liées au suivi managérial

### 7.1 Suivi des validations
Le manager sportif et le directeur sportif doivent pouvoir distinguer :
- les séances validées
- les séances non validées

### 7.2 Identification des retards
Le système doit permettre d'identifier les groupes ou coachs n'ayant pas encore validé une séance attendue.

### 7.3 Logique visuelle simple
Le suivi peut utiliser une logique simple de type :
- vert = validé
- rouge = non validé
- orange = en attente si un état intermédiaire est retenu

---

## 8. Règles liées à l'administration

### 8.1 Gestion de la structure
Seuls les utilisateurs disposant du rôle Administrateur peuvent :
- créer des utilisateurs
- modifier les rôles
- créer les groupes
- affecter les coachs
- affecter les athlètes
- modifier les paramètres de base

### 8.2 Cohérence des affectations
Un utilisateur ou un athlète ne doit pas apparaître dans un groupe sans avoir été affecté correctement dans l'administration.

---

## 9. Règles de simplicité de la V1

### 9.1 Priorité à l'usage terrain
- la feuille de présence doit être rapide à remplir
- le nombre d'actions nécessaires doit être limité

### 9.2 Limitation volontaire du périmètre
La V1 ne doit pas intégrer :
- les alertes automatiques WhatsApp
- les emails automatiques
- les statistiques avancées
- les exports avancés
- les fonctions de gestion sportive élargie

### 9.3 Principe général
La V1 doit privilégier :
- la simplicité
- la rapidité
- la lisibilité
- la fiabilité