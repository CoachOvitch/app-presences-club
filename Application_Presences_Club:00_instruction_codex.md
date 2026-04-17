# Instruction Codex - Projet application présences club

## 1. Contexte général

Ce projet consiste à créer une application web interne de suivi des présences à l'entraînement pour un club d'athlétisme français.

L'application est pensée d'abord pour un usage interne au club.

L'objectif n'est pas de créer immédiatement un SaaS complet, mais un outil simple, clair, réellement utilisé sur le terrain, et suffisamment propre pour évoluer plus tard.

---

## 2. Niveau de l'utilisateur

L'utilisateur qui pilote ce projet est totalement novice en code.

Il ne sait pas programmer.
Il veut pouvoir faire évoluer l'application plus tard en donnant des consignes en langage naturel, sans devoir écrire du code lui-même.

Tu dois donc :
- choisir la solution la plus simple possible
- éviter toute complexité inutile
- documenter clairement ce que tu fais
- préparer le projet pour que les futures modifications soient aussi simples que possible

---

## 3. Priorité du projet

Priorités absolues :
- simplicité
- usage terrain
- rapidité sur smartphone pour les coachs
- clarté des rôles
- documentation pédagogique
- base propre pour itérer ensuite

L'application doit être utile avant d'être ambitieuse.

---

## 4. Philosophie produit

Le projet doit être conçu selon cette logique :
- usage interne d'abord
- observation des usages réels ensuite
- itérations progressives
- potentiel produit plus tard seulement si l'usage le justifie

Tu ne dois pas raisonner d'abord comme pour un SaaS complexe.

---

## 5. Règle de simplicité technique

Tu dois privilégier :
- une application web simple
- une architecture facile à comprendre
- un projet local exécutable facilement
- une base de données simple au départ
- une documentation claire
- des fichiers de configuration faciles à modifier
- des interfaces d'administration simples

Tu dois éviter :
- sur-ingénierie
- architecture complexe
- microservices
- dépendances inutiles
- fonctionnalités hors périmètre
- DevOps complexe
- abstractions prématurées

---

## 6. Règle de documentation

Tu dois produire une documentation très claire pour un novice complet.

Chaque fois que tu fais un choix important, tu dois l'expliquer simplement.

Le projet doit inclure au minimum :
- README.md
- CONFIGURATION.md
- CHANGELOG.md
- TODO.md

---

## 7. Règle d'autocorrection

Après implémentation, tu dois :
- lancer les vérifications utiles
- détecter les erreurs de build
- détecter les erreurs TypeScript si applicable
- détecter les erreurs de base de données si applicable
- corriger les bugs bloquants trouvés
- relancer les vérifications après correction

Si un bug n'est pas corrigeable automatiquement, tu dois l'expliquer clairement.

---

## 8. Règle de modification future sans code

Tu dois organiser le projet pour permettre un maximum de modifications sans coder.

À prévoir autant que possible :
- interface d'administration pour gérer utilisateurs, rôles, groupes, athlètes et affectations
- fichiers de configuration pour certains paramètres simples
- textes et éléments modifiables sans toucher au code quand c'est pertinent
- structure de projet propre pour que je puisse demander plus tard des modifications en langage naturel

Exemples de futures demandes possibles :
- ajoute un statut "Excusé"
- ajoute un champ commentaire
- change la couleur principale
- ajoute un bouton retour
- ajoute un écran simple
- modifie le tableau de suivi
- ajoute une alerte visuelle

---

## 9. Références projet à respecter en priorité

Tu dois utiliser comme sources de vérité, dans cet ordre :

1. 02_Cahier_des_charges/01_cahier_des_charges_v1.md
2. 02_Cahier_des_charges/02_regles_de_gestion.md
3. 02_Cahier_des_charges/03_roles_et_permissions.md
4. 03_Maquettes/05_description_ecrans_detaillee.md
5. 03_Maquettes/06_principes_design.md

Si un arbitrage est nécessaire, respecte d'abord le cahier des charges V1, puis les règles de gestion, puis la description des écrans.

---

## 10. Attendu global

Je veux une V1 :
- simple
- propre
- maintenable
- documentée
- réellement utilisable
- facilement améliorable avec l'aide de Codex plus tard

La sophistication technique n'est pas l'objectif.
La clarté, la stabilité et l'usage réel sont prioritaires.
