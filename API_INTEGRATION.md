# Integration API backend (Laravel) - Frontend

Ce document explique comment le frontend (React) doit communiquer avec le backend Laravel pour gérer :
- l’inscription (utilisateur & partenaire)
- la connexion
- la gestion du token (authentification)

---

## 🧩 Endpoints disponibles

Le backend expose les routes suivantes via `/api/...` :

| Route | Méthode | Description |
|------|--------|-------------|
| `/api/register` | POST | Inscription utilisateur standard |
| `/api/register-partner` | POST | Inscription partenaire (logo + infos entreprise) |
| `/api/login` | POST | Connexion / génération de token |
| `/api/logout` | POST | Déconnexion (révocation du token) |
| `/api/me` | GET | Récupère l’utilisateur connecté (via token) |

> **Note** : le backend fournit un token Bearer (Sanctum) dans toutes les réponses de connexion/inscription.

---

## 🧪 URL API (exemples)

### Si le backend est lancé avec `php artisan serve`
- URL de base : `http://127.0.0.1:8000`
- Endpoint : `http://127.0.0.1:8000/api/login` (par exemple)

### Si le backend est servi via WAMP/Apache
- URL de base : `http://localhost/ton-projet-backend/public`
- Endpoint : `http://localhost/ton-projet-backend/public/api/login`

---

## 🔐 Authentification : stockage du token

Quand tu reçois une réponse de connexion ou d’inscription, la réponse JSON contient :

```json
{
  "user": { /* playload user */ },
  "token": "<TOKEN>"
}
```

### Stocker le token (exemple)
```js
localStorage.setItem('apiToken', data.token);
```

### Envoyer le token dans les requêtes suivantes
```js
const token = localStorage.getItem('apiToken');

const res = await fetch('http://127.0.0.1:8000/api/me', {
  method: 'GET',
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

---

## 🧾 Corps des requêtes (exemples)

### 1) Connexion (`/api/login`)
```js
await fetch('http://127.0.0.1:8000/api/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'motdepasse',
  }),
});
```

### 2) Inscription standard (`/api/register`)
```js
await fetch('http://127.0.0.1:8000/api/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    nom: 'Dupont',
    prenom: 'Jean',
    email: 'jean@example.com',
    password: 'motdepasse',
  }),
});
```

### 3) Inscription partenaire (`/api/register-partner`)
```js
const form = new FormData();
form.append('nom', 'Dupont');
form.append('prenom', 'Jean');
form.append('nom_entreprise', 'Acme');
form.append('description', 'Mon activité...');
form.append('email', 'jean@acme.com');
form.append('password', 'motdepasse');
form.append('logo', logoFile); // File issu d'un <input type="file" />

await fetch('http://127.0.0.1:8000/api/register-partner', {
  method: 'POST',
  body: form,
});
```

---

## ✅ Points importants

- **Gérer les erreurs** : le backend renvoie `422` en cas de validation échouée, et le corps contient des messages d’erreur.
- **Sécuriser** : garder le token côté client (localStorage/sessionStorage) et l’envoyer dans l’en-tête `Authorization`.
- **Logout** : appeler `/api/logout` (POST) avec le `Bearer <token>` pour invalider le token.

---

## 🧩 Mise en œuvre conseillée dans React

1) Créer un service API (`src/api.js`) qui gère l’URL de base et l’ajout du header Authorization.
2) Utiliser ce service depuis tes composants `Login`, `Register`, `RegisterPartner`.
3) Gérer l’état `loading` + `error` pour améliorer l’UX.

---

### Besoin d’un exemple de service API ou d’un composant React complet ?
Réponds avec ton code actuel (login/register) et je te génère un composant prêt à l’emploi intégrant la connexion à l’API.