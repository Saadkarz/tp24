# 🏠 Smart Home - Application Containerisée avec Docker

<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

**Une application domotique complète containerisée avec Docker Compose**

*Par **Karzouz Saad***

</div>

---

## 📋 Table des matières

- [🎯 Objectif du TP](#-objectif-du-tp)
- [🏗️ Architecture](#️-architecture)
- [📁 Structure du Projet](#-structure-du-projet)
- [🐳 Services Docker](#-services-docker)
- [🚀 Installation et Démarrage](#-installation-et-démarrage)
- [📸 Captures d'écran](#-captures-décran)
- [🔧 Configuration](#-configuration)
- [📝 Explications des Dockerfiles](#-explications-des-dockerfiles)

---

## 🎯 Objectif du TP

Ce TP a pour objectif de **containeriser une application Smart Home** composée de :
- Un **backend Spring Boot** avec MySQL
- Un **frontend Angular** servi par Nginx
- Une base de données **MySQL**
- Une interface d'administration **phpMyAdmin**

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Docker Network                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│   │   Frontend  │    │   Backend   │    │    MySQL    │        │
│   │   (Nginx)   │───▶│(Spring Boot)│───▶│  Database   │        │
│   │   Port: 80  │    │  Port: 8085 │    │  Port: 3306 │        │
│   └─────────────┘    └─────────────┘    └──────┬──────┘        │
│                                                 │               │
│                                          ┌──────▼──────┐        │
│                                          │ phpMyAdmin  │        │
│                                          │  Port: 8081 │        │
│                                          └─────────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 Structure du Projet

```
tp24/
├── 📄 docker-compose.yml          # Orchestration des services
├── 📄 README.md                   # Documentation
├── 📁 Screenshots/                # Captures d'écran
│   ├── add categorie.png
│   ├── add device.png
│   ├── interface.png
│   └── phpmyadmin table.png
├── 📁 Smart_Home_back/            # Backend Spring Boot
│   ├── 📄 Dockerfile
│   ├── 📄 pom.xml
│   └── 📁 src/
└── 📁 smartHome-front/            # Frontend Angular
    ├── 📄 Dockerfile
    ├── 📄 package.json
    └── 📁 src/
```

---

## 🐳 Services Docker

| Service | Image | Port | Description |
|---------|-------|------|-------------|
| **mysql** | `mysql:latest` | 3306 | Base de données MySQL |
| **backend** | Build local | 8085 | API REST Spring Boot |
| **frontend** | Build local | 80 | Application Angular (Nginx) |
| **phpmyadmin** | `phpmyadmin/phpmyadmin` | 8081 | Interface d'administration DB |

---

## 🚀 Installation et Démarrage

### Prérequis

- [Docker](https://www.docker.com/products/docker-desktop/) installé
- [Docker Compose](https://docs.docker.com/compose/) installé
- Git installé

### Étapes

#### 1️⃣ Cloner le projet

```bash
git clone https://github.com/lachgar/smarthouse.git
cd smarthouse
```

#### 2️⃣ Construire les images Docker

```bash
docker-compose build
```

#### 3️⃣ Lancer les conteneurs

```bash
docker-compose up -d
```

#### 4️⃣ Vérifier l'état des conteneurs

```bash
docker-compose ps
```

#### 5️⃣ Accéder aux applications

| Application | URL |
|-------------|-----|
| 🖥️ **Frontend** | http://localhost |
| 🔌 **Backend API** | http://localhost:8085 |
| 🗄️ **phpMyAdmin** | http://localhost:8081 |

> **Identifiants phpMyAdmin** : `root` / `root`

---

## 📸 Captures d'écran

### 🖥️ Interface principale de l'application

![Interface Smart Home](Screenshots/interface.png)

*L'interface principale affiche la liste des appareils avec les options de contrôle global (Switch All On/Off)*

---

### ➕ Ajout d'une catégorie

![Ajout Catégorie](Screenshots/add%20categorie.png)

*Formulaire d'ajout d'une nouvelle catégorie d'appareils*

---

### ➕ Ajout d'un appareil

![Ajout Appareil](Screenshots/add%20device.png)

*Formulaire d'ajout d'un nouvel appareil avec sélection de catégorie, photo et état*

---

### 🗄️ phpMyAdmin - Tables de la base de données

![phpMyAdmin Tables](Screenshots/phpmyadmin%20table.png)

*Structure des tables `appareil` et `categorie` dans la base de données `smart-house`*

---

## 🔧 Configuration

### Variables d'environnement

Le fichier `docker-compose.yml` définit les variables suivantes :

```yaml
# MySQL
MYSQL_ROOT_PASSWORD: root
MYSQL_DATABASE: smart-house

# Backend Spring Boot
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/smart-house
SPRING_DATASOURCE_USERNAME: root
SPRING_DATASOURCE_PASSWORD: root
```

---

## 📝 Explications des Dockerfiles

### Backend (Spring Boot)

```dockerfile
# Stage 1: Build with Maven
FROM maven:3.8.4-openjdk-17 AS builder
WORKDIR /app
COPY ./src ./src
COPY ./pom.xml .
RUN mvn clean package -DskipTests

# Stage 2: Create the final image
FROM eclipse-temurin:17-jdk-alpine
VOLUME /tmp
COPY --from=builder /app/target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

**Explication :**
- **Stage 1** : Utilise Maven pour compiler le projet et créer le JAR
- **Stage 2** : Image légère Eclipse Temurin Alpine pour exécuter l'application

---

### Frontend (Angular)

```dockerfile
# Stage 1: Build with Node.js
FROM node:14.15.0-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Create the final image with Nginx
FROM nginx:alpine
COPY --from=builder /app/dist/smart-home /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**Explication :**
- **Stage 1** : Compile l'application Angular avec Node.js
- **Stage 2** : Serveur Nginx léger pour servir les fichiers statiques

---

## 🛠️ Commandes utiles

```bash
# Voir les logs de tous les services
docker-compose logs

# Voir les logs d'un service spécifique
docker-compose logs backend

# Arrêter tous les conteneurs
docker-compose down

# Arrêter et supprimer les volumes
docker-compose down -v

# Reconstruire les images
docker-compose build --no-cache
```

---

## 📊 Base de données

### Structure des tables

#### Table `categorie`
| Colonne | Type | Description |
|---------|------|-------------|
| id | bigint | Clé primaire |
| label | varchar(255) | Nom de la catégorie |

#### Table `appareil`
| Colonne | Type | Description |
|---------|------|-------------|
| id | bigint | Clé primaire |
| label | varchar(255) | Nom de l'appareil |
| description | varchar(255) | Description |
| photo | longtext | Image en Base64 |
| state | bit(1) | État On/Off |
| categorie_id | bigint | FK vers categorie |

---

<div align="center">

## 👤 Auteur

**Karzouz Saad**

---

*TP24 - Containerisation d'applications avec Docker*

![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red?style=for-the-badge)

</div>
