
# TP 24 : Conteneurisation d'une application Spring Boot & Angular avec Docker

## 📌 Objectif du TP

L'objectif de ce TP est de conteneuriser une application web composée d'un backend développé avec **Spring Boot** et d'un frontend développé avec **Angular**, en utilisant **Docker**.

Cette approche permet de faciliter le déploiement, d'assurer un environnement d'exécution cohérent et de simplifier la gestion des différentes parties de l'application.

## 🛠️ Technologies utilisées

- **Java / Spring Boot** : développement du backend.
- **Angular** : développement du frontend.
- **Docker** : conteneurisation des applications.
- **Docker Compose** : orchestration des conteneurs.
- **Maven / npm** : gestion des dépendances et compilation.

## ⚙️ Architecture du projet

L'application repose sur deux composants principaux :

- **Backend** : application Spring Boot exposant des API REST.
- **Frontend** : application Angular permettant l'interaction avec l'utilisateur.

Chaque composant est exécuté dans son propre conteneur Docker.

## 🚀 Exécution du projet

### 1. Prérequis

- Java JDK
- Node.js et npm
- Maven
- Docker Desktop
- Docker Compose

### 2. Cloner le dépôt

```bash
git clone <URL_DU_DEPOT>
cd <NOM_DU_PROJET>
```

### 3. Lancer l'application

À la racine du projet, exécuter :

```bash
docker compose up --build
```

Cette commande permet de construire les images Docker et de démarrer les différents conteneurs.

### 4. Arrêter les conteneurs

```bash
docker compose down
```

## 🎯 Résultats attendus

À la fin de ce TP, l'application Spring Boot et Angular sont exécutées dans des conteneurs Docker distincts, permettant un déploiement simplifié et une meilleure isolation des composants.

## 📚 Compétences acquises

- Conteneurisation d'une application Spring Boot.
- Conteneurisation d'une application Angular.
- Création et configuration de Dockerfiles.
- Orchestration de plusieurs conteneurs avec Docker Compose.
- Déploiement d'une application full-stack avec Docker.

---

**TP 24 – Conteneurisation Spring Angular**
