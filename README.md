# Conteneurisation Spring Angular

Ce document sert de compte rendu pour un TP, qui consiste à conteneuriser une application Full-Stack (Spring/Angular) avec Docker.

## Étape 1 : Organiser la structure du projet

Le projet est structuré pour séparer le backend, le frontend et la configuration Docker. Le fichier `docker-compose.yml` à la racine du dossier `smarthouse` orchestre les différents services.

![Structure du projet et docker-compose.yml](screens/2025-12-06_09h30_30.png)

## Étape 2 : Créer les Dockerfiles

Des `Dockerfile` distincts sont créés pour le backend et le frontend, en utilisant des builds multi-étapes pour optimiser la taille des images finales.

**Backend (Spring Boot) :**
![Dockerfile Backend](screens/2025-12-06_09h29_51.png)

**Frontend (Angular) :**
![Dockerfile Frontend](screens/2025-12-06_09h30_04.png)

## Étape 3 : Construire les images Docker

La commande `docker-compose build` est utilisée pour construire les images du backend et du frontend en se basant sur leurs Dockerfiles respectifs.

![Logs de build Docker](screens/2025-12-06_09h30_54.png)

## Étape 4 : Lancer les conteneurs

La commande `docker compose up -d` permet de démarrer tous les services définis dans le `docker-compose.yml` en mode détaché.

![Démarrage des conteneurs](screens/2025-12-06_09h34_42.png)

## Étape 5 : Vérifier l'état des conteneurs

Avec la commande `docker-compose ps`, on peut vérifier que tous les conteneurs (backend, frontend, database, phpmyadmin) sont bien en cours d'exécution.

![État des conteneurs](screens/2025-12-06_09h50_38.png)

## Étape 6 : Accéder à l'application

Une fois les conteneurs démarrés, l'application est accessible via le navigateur :
-   **Frontend** sur `http://localhost`
-   **phpMyAdmin** sur `http://localhost:8081` pour gérer la base de données.

**Interface de l'application Frontend :**
![Application Frontend](screens/2025-12-06_09h37_59.png)

**Interface de phpMyAdmin :**
![Interface phpMyAdmin](screens/2025-12-06_09h36_10.png)

