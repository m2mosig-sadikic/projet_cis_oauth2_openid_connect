# Configuration Keycloak & Application Node.js

## 1. Installation et lancement de Keycloak

### 1.1 Pull de l’image Keycloak

```bash
docker pull quay.io/keycloak/keycloak
```

### ▶1.2 Lancement du conteneur Keycloak (mode dev)

```bash
docker run -d --rm \
  -p 127.0.0.1:8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=<password> \
  -v ./imports:/opt/keycloak/data/import \
  quay.io/keycloak/keycloak:latest start-dev
```

### 1.3 Accéder à Keycloak

Ouvrir dans le navigateur :

http://localhost:8080

Identifiants admin :

- **username** : admin  
- **password** : <password>


---

## 2. Configuration Keycloak

### 2.1 Création du Realm

1. Aller dans la sidebar gauche  
2. Cliquer sur **Manage realms**  
3. Cliquer sur **Add Realm**  
4. Nom du realm : **projetcis**

---

### 2.2 Création du client WebApp

Aller dans : **Clients → Create client**

#### Paramètres :

| Champ | Valeur |
|-------|--------|
| **Client ID** | webapp |
| **Name** | webapp |
| **Client type** | OpenID Connect |
| **Client authentication** | ON |
| **Authorization** | OFF |
| **Standard flow** | ON |
| **Direct access grants** | OFF |
| **Service accounts** | OFF |
| **OAuth Device Flow** | OFF |
| **PKCE** | Required |
| **Code challenge method** | S256 |

#### Redirections :

| Paramètre Keycloak | Valeur |
|--------------------|--------|
| **Valid Redirect URIs** | http://localhost:3000/auth/callback |
| **Valid Post Logout Redirect URIs** | http://localhost:3000/ |
| **Web Origins** | http://localhost:3000/ |

---

### 2.3 Récupérer le secret du client

1. Aller dans l’onglet **Credentials**  
2. Copier le champ **Client Secret**

---

## 3. Configuration de l’application Node.js

Créer un fichier **.env** à la racine du projet :

```
# Configuration Keycloak
KEYCLOAK_URL=http://localhost:8080
REALM=projetcis
CLIENT_ID=webapp
CLIENT_SECRET=<le secret que vous avez copié>

# Configuration serveur
PORT=3000
REDIRECT_URI=http://localhost:3000/auth/callback

# Session (à modifier en production)
SESSION_SECRET=change_me_in_production
```

---

## 4. Lancer l’application

Installer les dépendances :

```bash
npm install
```

Démarrer le serveur :

```bash
nodemon server.js
```

Accéder à l’application :

http://localhost:3000
