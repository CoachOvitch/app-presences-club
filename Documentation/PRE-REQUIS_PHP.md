# Pré-requis PHP

## Objectif

Ce document liste précisément le runtime PHP nécessaire pour reprendre le projet sans blocage.

---

## Version PHP recommandée

Pour Laravel 12, viser au minimum :

- `PHP 8.2`

Recommandation simple :

- `PHP 8.3` ou `PHP 8.2` complet et stable

---

## Extensions PHP nécessaires

Le runtime doit contenir au minimum :

- `bcmath`
- `ctype`
- `fileinfo`
- `json`
- `mbstring`
- `openssl`
- `pdo`
- `pdo_sqlite`
- `session`
- `sqlite3`
- `tokenizer`
- `xml`
- `zip`

Très utile aussi :

- `curl`
- `filter`
- `hash`
- `phar`

---

## Blocage constaté sur le runtime actuel

Le PHP local actuellement téléchargé contient notamment :

- `pdo_sqlite`
- `sqlite3`
- `mbstring`
- `openssl`
- `xml`
- `zip`
- `phar`

Mais il ne contient pas :

- `session`

Conséquence :

- Laravel 12 ne peut pas s'installer correctement avec ce runtime

---

## Vérification simple à faire avec un futur runtime

Commandes à vérifier :

```bash
php -v
php -m
```

Le module `session` doit apparaître dans la liste.

---

## Résultat attendu avant reprise

Avant toute reprise réelle du projet, il faudra pouvoir confirmer :

- PHP compatible
- extension `session` présente
- extension `pdo_sqlite` présente
- extension `sqlite3` présente
- Composer fonctionnel avec ce PHP

Tant que ce point n'est pas validé, il ne faut pas relancer une installation Laravel.
