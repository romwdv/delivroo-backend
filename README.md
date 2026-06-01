# 🍽️ Delivroo — Backend API Node.js

> API REST d'un clone de Deliveroo réalisée dans le cadre d'une formation chez **Le Reacteur**.

---

## 📋 Présentation

Ce projet est le backend de l'application Delivroo. Il expose une API REST consommée par le frontend React et fournit les données du restaurant (informations, catégories, plats).

🔗 **Frontend** : [github.com/romwdv/delivroofront](https://github.com/romwdv/delivroofront)  
🌐 **Demo** : [https://delivroum.netlify.app/](https://delivroum.netlify.app/)

---

## 🛠️ Technologies utilisées

| Technologie | Usage                                                     |
| ----------- | --------------------------------------------------------- |
| Node.js     | Environnement d'exécution JavaScript                      |
| Express     | Framework HTTP, gestion des routes                        |
| CORS        | Autorisation des requêtes cross-origin (frontend Netlify) |
| Northflank  | Hébergement et déploiement du serveur                     |

---

## 🗂️ Structure du projet

```
📁 delivroo-backend/
├── 📁 data/
│   └── data.json         ← Données du restaurant (menu, catégories, plats)
├── index.js              ← Serveur Express, routes
└── package.json
```

---

## 🔌 Endpoints

| Méthode | Route   | Description                                  |
| ------- | ------- | -------------------------------------------- |
| `GET`   | `/data` | Retourne les données complètes du restaurant |

### Exemple de réponse `GET /data`

```json
{
  "restaurant": {
    "name": "Nom du restaurant",
    "description": "Description...",
    "picture": "https://..."
  },
  "categories": [
    {
      "name": "Entrées",
      "meals": [
        {
          "title": "Nom du plat",
          "description": "Description du plat",
          "price": 9.5,
          "popular": true,
          "picture": "https://..."
        }
      ]
    }
  ]
}
```

---

## 🔗 Frontend

Le frontend React consomme ce backend via Axios au montage du composant (`useEffect`).

| Ressource     | Lien                                                                       |
| ------------- | -------------------------------------------------------------------------- |
| Repo frontend | [github.com/romwdv/delivroofront](https://github.com/romwdv/delivroofront) |
| Demo déployée | [delivroum.netlify.app](https://delivroum.netlify.app/)                    |

> CORS est configuré pour autoriser les requêtes provenant du frontend Netlify.

---

## 🚀 Lancer le projet en local

```bash
# Cloner le dépôt
git clone https://github.com/romwdv/delivroo-backend.git

# Installer les dépendances
cd delivroo-backend
npm install

# Lancer le serveur
node index.js
```

> Le serveur démarre par défaut sur `http://localhost:3000`.  
> Pour tester : [http://localhost:3000/data](http://localhost:3000/data)

---

## ☁️ Déploiement

Le backend est déployé sur **[Northflank](https://northflank.com/)**.  
Le frontend Netlify pointe automatiquement vers l'URL de production.

---

## 👤 Auteur

Exercice réalisé par **Romain** dans le cadre de la formation **[Le Reacteur](https://www.lereacteur.io/)**.
