# CONFIGURATION

## But de ce fichier

Ce document explique simplement ce qu'il faudra configurer quand le runtime PHP compatible sera disponible.

---

## Stack cible retenue

- Laravel 12
- Blade
- Livewire
- Filament
- SQLite
- spatie/laravel-permission

---

## Configuration locale prévue

### Base de données

Pour la V1, la base prévue est :

- `SQLite`

Avantage :

- aucun serveur de base de données à installer
- un simple fichier `.sqlite`
- parfait pour une V1 locale

Chemin prévu :

- `database/database.sqlite`

---

## Fichier d'environnement prévu

Le futur fichier `.env` devra contenir au minimum :

```env
APP_NAME="Application Presences Club"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=sqlite
DB_DATABASE=/chemin/vers/le/projet/database/database.sqlite

CACHE_STORE=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
LOG_CHANNEL=stack
```

---

## Comptes de démonstration prévus

Quand l'application sera implémentée, il faudra créer au minimum :

- un compte coach
- un compte manager sportif
- un compte administrateur
- un compte multi-rôles

Exemples prévus :

- `coach.demo@club.local`
- `manager.demo@club.local`
- `admin.demo@club.local`
- `multi.demo@club.local`

Les mots de passe de démonstration devront être simples pour les essais locaux, mais changés si l'application est diffusée.

---

## Paramètres à rendre modifiables sans coder

Le projet doit prévoir des zones simples à modifier plus tard :

- couleurs principales
- libellés simples
- rôles visibles dans l'interface
- statuts de présence
- paramètres du club

Fichiers prévus :

- `config/club.php`
- `config/roles.php`
- `config/presence.php`

---

## Configuration métier prévue

### Statuts de présence V1

- `present`
- `absent`
- `injured`

### Statuts de validation séance

- `pending`
- `validated`
- `locked`

### Règle de correction

- correction possible le jour même par le coach
- correction possible par l'administrateur selon le besoin
- verrouillage au-delà

---

## Important

Tant que le bon runtime PHP n'est pas disponible, il ne faut pas considérer cette configuration comme exécutable.

Ce document prépare la reprise propre du projet.
