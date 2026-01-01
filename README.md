# Conteneurisation des Microservices avec Docker et Découverte de Services via Consul

Projet de démonstration d'une architecture microservices conteneurisée utilisant Docker Compose, Spring Cloud Gateway, et Consul pour la découverte de services.

## Description

Ce projet illustre la conteneurisation d'une architecture microservices composée de :
- **Gateway Service** : Point d'entrée unique pour toutes les requêtes (port 8888)
- **Client Service** : Microservice de gestion des clients (port 8088)
- **Voiture Service** : Microservice de gestion des voitures (port 8089)
- **MySQL** : Base de données relationnelle (port 3306)
- **Consul** : Registre de services pour la découverte automatique (port 8500)
- **phpMyAdmin** : Interface d'administration MySQL (port 8081)

## Technologies

- **Spring Boot 2.7.5** : Framework Java pour les microservices
- **Spring Cloud Gateway** : Gateway API pour le routage
- **Spring Cloud Consul** : Intégration avec Consul pour la découverte de services
- **Docker & Docker Compose** : Conteneurisation et orchestration
- **MySQL** : Base de données
- **Consul** : Service discovery et configuration

## Installation

### Prérequis

- Docker Desktop installé et en cours d'exécution
- Docker Compose (inclus avec Docker Desktop)

### Démarrage

1. Cloner le repository :
```bash
git clone https://github.com/OsamaMansouri/Conteneurisation-des-Microservices-avec-Docker-couverte-de-services-via-Consul.git
cd Conteneurisation-des-Microservices-avec-Docker-couverte-de-services-via-Consul
```

2. Démarrer tous les services :
```bash
docker compose up -d --build
```

3. Vérifier l'état des conteneurs :
```bash
docker compose ps
```

4. Accéder aux services :
   - Consul UI : http://localhost:8500
   - phpMyAdmin : http://localhost:8081
   - Gateway : http://localhost:8888

### Arrêt

```bash
docker compose down
```

## Structure du Projet

```
.
├── docker-compose.yml          # Configuration Docker Compose
├── gatewayService/             # Service Gateway
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
├── clientService/              # Service Client
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
└── voitureService/             # Service Voiture
    ├── Dockerfile
    ├── pom.xml
    └── src/
```

## Fonctionnalités

- **Découverte automatique de services** : Les microservices s'enregistrent automatiquement dans Consul
- **Routage dynamique** : Le Gateway route les requêtes vers les services disponibles
- **Isolation des données** : Chaque service possède sa propre base de données (Micro_ClientDB, Micro_VoitureDB)
- **Build multi-stage** : Dockerfiles optimisés avec builds multi-étapes pour des images légères
