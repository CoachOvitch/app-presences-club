# Cahier des charges V1

## Application de suivi des présences à l'entraînement
### Club d'athlétisme

---

## 1. Contexte du projet

Le club souhaite se doter d'un outil simple permettant de suivre les présences des athlètes aux entraînements.

Aujourd'hui, le suivi des présences peut être :
- absent
- partiel
- dispersé selon les groupes
- dépendant des habitudes de chaque coach
- difficile à consolider au niveau du management sportif

Le club a besoin d'un outil commun permettant :
- aux coachs de renseigner les présences rapidement
- au manager sportif de vérifier que les présences sont bien remplies
- au directeur sportif d'avoir une vision globale
- à l'administrateur de gérer les comptes, groupes et affectations

La première version de l'application doit rester simple, rapide à utiliser et directement exploitable sur le terrain.

---

## 2. Objectif de la V1

L'objectif de la V1 est de permettre :
- la consultation des groupes d'entraînement
- la validation des présences par les coachs
- le suivi des validations de séance par le management sportif
- la gestion de base des utilisateurs, rôles, groupes et athlètes

Cette V1 ne cherche pas à couvrir tous les besoins futurs du club.
Elle doit avant tout fournir une base fiable, simple et utilisable.

---

## 3. Objectifs fonctionnels de la V1

La V1 doit permettre de :

### Pour les coachs
- se connecter à l'application
- consulter leurs groupes
- ouvrir une séance
- renseigner le statut de chaque athlète
- valider la feuille de présence

### Pour le manager sportif
- voir quelles séances ont été validées ou non
- identifier les coachs ou groupes n'ayant pas rempli les présences
- avoir une vue de suivi opérationnelle

### Pour le directeur sportif
- avoir une vue globale sur les validations de séances
- vérifier le bon fonctionnement général de l'outil

### Pour l'administrateur
- créer et gérer les utilisateurs
- attribuer un ou plusieurs rôles à un utilisateur
- créer les groupes
- affecter les athlètes aux groupes
- paramétrer les séances ou créneaux

---

## 4. Périmètre de la V1

### Inclus dans la V1
- gestion des utilisateurs
- gestion des rôles
- multi-rôles sur un même utilisateur
- gestion des groupes d'entraînement
- gestion des athlètes
- feuille de présence par séance
- statuts simples de présence
- validation de séance
- suivi des validations
- alerte de non-validation visible dans l'application

### Non inclus dans la V1
- automatisation WhatsApp
- SMS
- email automatique
- statistiques avancées
- export PDF ou Excel
- suivi détaillé des blessures
- suivi de charge d'entraînement
- suivi des compétitions
- messagerie interne
- connexion parents
- application mobile native
- synchronisation avec d'autres logiciels club

---

## 5. Utilisateurs concernés

La V1 doit prendre en compte 4 types de rôles :
- Coach
- Manager sportif
- Directeur sportif
- Administrateur

### Particularité importante
Un même utilisateur peut avoir plusieurs rôles.

Exemples :
- Coach + Manager sportif
- Manager sportif + Administrateur
- Directeur sportif + Coach

L'application doit donc être construite sur une logique :
- 1 utilisateur
- 1 ou plusieurs rôles
- des droits associés à chaque rôle

---

## 6. Description des rôles et droits attendus

### 6.1 Coach
Le coach peut :
- se connecter
- voir ses groupes
- voir les séances associées à ses groupes
- remplir les présences
- modifier une feuille tant qu'elle n'est pas finalisée selon les règles définies
- valider la séance

Le coach ne peut pas :
- créer des utilisateurs
- créer des groupes
- modifier la structure globale de l'application
- voir tous les groupes du club sauf si un autre rôle lui donne ce droit

### 6.2 Manager sportif
Le manager sportif peut :
- consulter plusieurs groupes
- voir les séances validées et non validées
- identifier les retards de validation
- consulter le suivi des groupes relevant de son périmètre ou du club entier selon paramétrage

Le manager sportif ne peut pas forcément :
- administrer les comptes
- modifier les paramètres généraux
- créer ou supprimer les groupes
sauf s'il possède aussi le rôle Administrateur

### 6.3 Directeur sportif
Le directeur sportif peut :
- consulter l'ensemble des groupes
- voir le statut global des validations
- superviser le bon fonctionnement du suivi des présences

Le directeur sportif a une vue plus globale que le manager sportif.

### 6.4 Administrateur
L'administrateur peut :
- créer les comptes utilisateurs
- activer ou désactiver des comptes
- attribuer les rôles
- créer les groupes
- affecter les coachs aux groupes
- affecter les athlètes aux groupes
- gérer les paramètres de base de l'application

---

## 7. Besoins fonctionnels détaillés

### 7.1 Gestion des utilisateurs
L'application doit permettre de créer une fiche utilisateur contenant au minimum :
- prénom
- nom
- email
- téléphone
- identifiant de connexion
- statut actif / inactif

Chaque utilisateur peut recevoir un ou plusieurs rôles.

### 7.2 Gestion des rôles
L'application doit permettre :
- d'attribuer un rôle à un utilisateur
- d'attribuer plusieurs rôles à un même utilisateur
- d'afficher les menus et fonctionnalités selon les rôles attribués

### 7.3 Gestion des athlètes
Chaque athlète doit avoir une fiche simple comprenant au minimum :
- prénom
- nom
- date de naissance ou catégorie
- groupe d'affectation
- éventuellement discipline ou famille de discipline

L'administrateur doit pouvoir :
- créer un athlète
- modifier sa fiche
- l'affecter à un groupe

### 7.4 Gestion des groupes
Chaque groupe doit pouvoir contenir :
- un nom de groupe
- un ou plusieurs coachs affectés
- une liste d'athlètes
- un ou plusieurs créneaux d'entraînement

Exemples :
- Sprint U16-U18
- Demi-fond adultes
- Lancers
- École d'athlé

### 7.5 Gestion des séances
Pour chaque groupe, il doit être possible de définir des séances à partir de créneaux récurrents ou d'un calendrier simple.

Chaque séance doit être liée à :
- une date
- une heure de début
- une heure de fin théorique
- un groupe
- un coach ou référent de séance si nécessaire

### 7.6 Saisie des présences
Pour chaque séance, le coach doit pouvoir ouvrir une feuille de présence avec la liste des athlètes du groupe.

Pour chaque athlète, il doit pouvoir sélectionner un statut.

#### Statuts retenus pour la V1
Je te conseille de rester simple avec 3 statuts :
- Présent
- Absent
- Blessé

C'est suffisant pour la V1.

Plus tard, on pourra ajouter :
- excusé
- compétition
- reprise aménagée
- stage

### 7.7 Validation de la séance
Une fois la saisie terminée, le coach doit pouvoir valider la séance.

La validation signifie que :
- la feuille est considérée comme remplie
- elle apparaît comme "validée" dans les vues management

Selon les règles choisies, il peut être possible :
- soit de modifier encore après validation pendant une durée courte
- soit de verrouiller la feuille immédiatement

Pour la V1, je recommande :
- validation possible
- modification encore possible par coach ou admin le jour même
- puis verrouillage simple ensuite

### 7.8 Suivi des validations
Le manager sportif et le directeur sportif doivent pouvoir voir :
- les séances validées
- les séances non validées
- les groupes en retard
- les coachs n'ayant pas encore rempli la présence

La V1 peut afficher cela sous forme simple :
- vert = validé
- rouge = non validé
- orange = en attente si tu souhaites un état intermédiaire

---

## 8. Écrans attendus dans la V1

### 8.1 Écran de connexion
Fonction :
- permettre à l'utilisateur de se connecter à l'application

Contenu minimal :
- identifiant ou email
- mot de passe

### 8.2 Écran d'accueil
Fonction :
- afficher une vue d'entrée selon le rôle

Exemples de contenu :
- mes groupes
- séances du jour
- séances en attente
- accès rapide à l'administration selon droits

### 8.3 Écran "Mes groupes"
Fonction :
- permettre au coach de voir les groupes auxquels il est affecté

Contenu :
- nom du groupe
- nombre d'athlètes
- prochaine séance
- accès à la feuille de présence

### 8.4 Écran "Feuille de présence"
Fonction :
- permettre de saisir les présences pour une séance

Contenu :
- nom du groupe
- date et horaire de la séance
- liste des athlètes
- statut à sélectionner pour chacun
- bouton "Valider la séance"

Exigence forte :
- cet écran doit être simple et rapide à utiliser sur téléphone

### 8.5 Écran "Suivi des validations"
Fonction :
- permettre au manager sportif et au directeur sportif de visualiser les séances validées ou non

Contenu :
- liste des groupes
- date de séance
- statut de validation
- coach concerné

### 8.6 Écran "Administration"
Fonction :
- permettre à l'administrateur de gérer les éléments de base

Contenu :
- utilisateurs
- rôles
- groupes
- athlètes
- affectations

---

## 9. Règles de gestion

### 9.1 Règle sur les rôles
Un utilisateur peut cumuler plusieurs rôles.
Les droits visibles dans l'application résultent de l'addition des permissions de ses rôles.

### 9.2 Règle sur les groupes
Un coach ne voit que les groupes qui lui sont affectés, sauf s'il dispose d'un autre rôle lui donnant un accès élargi.

### 9.3 Règle sur la présence
Chaque athlète présent dans le groupe doit avoir un statut renseigné pour la séance.

### 9.4 Règle sur la validation
Une séance n'est considérée comme complète que lorsqu'elle a été validée par le coach.

### 9.5 Règle sur le suivi management
Le manager sportif et le directeur sportif doivent pouvoir identifier rapidement les séances non validées.

### 9.6 Règle sur l'administration
Seuls les utilisateurs disposant du rôle Administrateur peuvent gérer la structure de l'application :
- comptes
- rôles
- groupes
- affectations

---

## 10. Exigences d'usage

L'application doit être :

### Simple
Le coach doit pouvoir renseigner les présences sans formation complexe.

### Rapide
Le remplissage d'une séance doit prendre environ 1 à 2 minutes maximum pour un groupe standard.

### Lisible
L'interface doit être claire, avec peu d'actions nécessaires.

### Accessible sur mobile
L'usage principal terrain se fera probablement sur smartphone.

### Fiable
Les données de validation doivent être enregistrées correctement.

---

## 11. Exigences non fonctionnelles

### Sécurité
- chaque utilisateur doit avoir un accès personnel
- les droits doivent dépendre du ou des rôles
- un utilisateur inactif ne doit plus pouvoir se connecter

### Traçabilité minimale
Il est souhaitable que l'application conserve au moins :
- qui a validé une séance
- à quelle date et heure

### Performance
L'application doit rester fluide sur un usage courant club.

### Simplicité de maintenance
La V1 doit rester simple à faire évoluer ensuite.

---

## 12. Parcours utilisateurs attendus

### Parcours coach
1. se connecter
2. voir ses groupes
3. ouvrir la séance du jour
4. renseigner le statut de chaque athlète
5. valider la séance

### Parcours manager sportif
1. se connecter
2. accéder au suivi des validations
3. voir les groupes ayant validé ou non
4. identifier les retards

### Parcours directeur sportif
1. se connecter
2. consulter la vue globale
3. vérifier le bon remplissage général

### Parcours administrateur
1. se connecter
2. gérer les utilisateurs
3. attribuer les rôles
4. créer ou modifier groupes et athlètes
5. gérer les affectations

---

## 13. Critères de réussite de la V1

La V1 sera considérée comme réussie si :
- les coachs peuvent remplir facilement les présences
- les groupes sont correctement configurés
- le manager sportif peut identifier rapidement les feuilles non remplies
- le directeur sportif peut avoir une vue globale
- les droits par rôle fonctionnent correctement
- le système multi-rôles fonctionne
- l'outil est utilisable sur téléphone

---

## 14. Limites assumées de la V1

La V1 ne cherche pas à être un outil complet de gestion sportive.

Elle ne doit pas encore intégrer :
- les statistiques complexes
- les notifications automatiques
- le suivi avancé des blessures
- la gestion des compétitions
- la communication familles
- les exports avancés

La V1 a pour fonction de poser une base solide.

---

## 15. Évolutions prévues après la V1

Les évolutions possibles pour une V2 ou V3 pourront inclure :
- alertes automatiques WhatsApp ou email
- relances des coachs
- suivi des absences répétées
- suivi des blessures plus fin
- tableau de bord statistique
- exports
- filtre par période
- historique individuel des athlètes
- gestion des compétitions
- contact familles

---

## 16. Recommandation de mise en œuvre

Pour limiter le risque projet, il est recommandé de :
- commencer avec un nombre réduit de groupes
- tester avec quelques coachs
- ajuster l'ergonomie
- corriger les problèmes avant généralisation à tout le club

---

## 17. Synthèse de la V1

### Finalité
Suivre simplement les présences des athlètes à l'entraînement.

### Utilisateurs
- Coach
- Manager sportif
- Directeur sportif
- Administrateur

### Fonction centrale
Le coach remplit et valide la présence de son groupe.

### Fonction management
Le management sportif voit immédiatement quelles séances sont remplies ou non.

### Fonction admin
L'administrateur structure l'outil et gère les affectations.