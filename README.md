# 🚀 DevOps Automatic Deployment

![Docker](https://img.shields.io/badge/Docker-Container-blue)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-green)
![Node.js](https://img.shields.io/badge/Node.js-Application-brightgreen)
![HTTPS](https://img.shields.io/badge/HTTPS-SSL-red)

## 📌 Description

**DevOps Automatic Deployment** est un projet démontrant la mise en place d'une chaîne de déploiement moderne avec :

- Une application Node.js conteneurisée avec Docker
- Une orchestration avec Docker Compose
- Un serveur Nginx comme Reverse Proxy
- Une communication HTTPS avec SSL/TLS
- Une préparation pour un pipeline CI/CD avec GitHub Actions
- Un déploiement automatique sur serveur Linux

L'objectif est de reproduire une architecture proche d'un environnement de production DevOps.

---

# 🏗️ Architecture

```
                    Client
                      |
                      |
                 HTTPS :443
                      |
                      ▼
              +---------------+
              |     Nginx     |
              | Reverse Proxy |
              +---------------+
                      |
             Docker Network
                      |
                      ▼
              +---------------+
              |  Node.js App  |
              |    :3000      |
              +---------------+

              +---------------+
              |   Certbot     |
              | Let's Encrypt |
              +---------------+
```

---

# 🛠️ Technologies utilisées

| Technologie | Utilisation |
|-------------|-------------|
| Linux | Système d'exploitation |
| Docker | Conteneurisation |
| Docker Compose | Orchestration locale |
| Node.js | Application Backend |
| Nginx | Reverse Proxy |
| OpenSSL | Génération certificat SSL |
| Git | Gestion de version |
| GitHub Actions | CI/CD |
| Let's Encrypt | Certificats HTTPS |

---

# 📂 Structure du projet

```
auto-deploy-devops/

├── app/
│   ├── app.js
│   ├── package.json
│   ├── package-lock.json
│   └── Dockerfile
│
├── nginx/
│   ├── default.conf
│   ├── certbot/
│   └── ssl/
│       ├── cert.pem
│       └── key.pem
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

# 🚀 Installation

## 1. Cloner le projet

```bash
git clone https://github.com/fanambinalova/auto-deploy-devops.git

cd auto-deploy-devops
```

---

## 2. Construire les images Docker

```bash
docker compose build
```

---

## 3. Démarrer les services

```bash
docker compose up -d
```

---

# 🔍 Vérification

Voir les conteneurs actifs :

```bash
docker compose ps
```

Résultat attendu :

```
devops-app
devops-nginx
```

---

# 🌐 Tester l'application

## HTTP

```bash
curl http://localhost
```

Réponse :

```json
{
 "project":"DevOps Automatic Deployment",
 "status":"Running",
 "author":"Fanambinantsoa"
}
```

---

## HTTPS

Le certificat utilisé actuellement est un certificat de test local.

Tester :

```bash
curl -k https://localhost
```

Réponse :

```json
{
 "project":"DevOps Automatic Deployment",
 "status":"Running"
}
```

---

# ❤️ Health Check

Endpoint :

```
GET /health
```

Test :

```bash
curl http://localhost/health
```

Réponse :

```json
{
 "status":"healthy"
}
```

---

# 🐳 Commandes Docker utiles

Voir les conteneurs :

```bash
docker ps
```

Voir les logs :

```bash
docker compose logs
```

Arrêter le projet :

```bash
docker compose down
```

Redémarrer :

```bash
docker compose restart
```

Reconstruire :

```bash
docker compose up -d --build
```

---

# 🔐 HTTPS

Nginx utilise :

```
nginx/ssl/cert.pem
nginx/ssl/key.pem
```

Configuration :

```
listen 443 ssl;
```

Le trafic HTTP est redirigé vers HTTPS.

---

# 🔄 CI/CD (objectif)

Pipeline prévu :

```
Developer
    |
    |
 git push
    |
    ▼
GitHub Repository
    |
    |
GitHub Actions
    |
    |
SSH Deployment
    |
    ▼
Linux VPS
    |
    |
docker compose up -d
```

---

# 🎯 Compétences démontrées

✅ Linux Administration  
✅ Docker  
✅ Docker Compose  
✅ Nginx Reverse Proxy  
✅ HTTPS / SSL  
✅ Git Workflow  
✅ Infrastructure as Code  
✅ CI/CD Automation  
✅ Cloud Deployment  

---

# 👨‍💻 Auteur

**fanambina**

Projet personnel DevOps - 2026
