<div align="center">

# TeamTalk

**Plateforme de communication d’entreprise : messagerie en temps réel, appels audio et vidéo, partage de fichiers et gestion des équipes**

[![Site en ligne](https://img.shields.io/badge/demo-teamt.vercel.app-000?style=for-the-badge&logo=vercel&logoColor=white)](https://teamt.vercel.app)

![.NET](https://img.shields.io/badge/.NET-9-512BD4?logo=dotnet&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-temps_réel-512BD4?logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-audio%20%2F%20vidéo-333333?logo=webrtc&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

<br>

<img src="docs/screenshots/chat.jpg" alt="Canal de discussion #general" width="100%">

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Architecture](#architecture)
- [Démarrage avec Docker](#démarrage-avec-docker)
- [Démarrage en développement](#démarrage-en-développement)
- [Comptes de démonstration](#comptes-de-démonstration)
- [Structure du projet](#structure-du-projet)
- [Auteur](#auteur)

---

## Présentation

TeamTalk centralise les échanges d’une entreprise dans un seul espace : équipes, canaux texte et vocaux, messages directs, appels et notifications, le tout synchronisé en temps réel avec SignalR.

---

## Aperçu

Captures prises sur une instance locale (API .NET, PostgreSQL 16 et Vite) avec les données de démonstration.

| Connexion | Accueil |
| :---: | :---: |
| <img src="docs/screenshots/connexion.jpg" alt="Page de connexion" width="100%"> | <img src="docs/screenshots/tableau-de-bord.jpg" alt="Accueil avec activité et canaux récents" width="100%"> |
| **Équipes et canaux** | **Messages directs** |
| <img src="docs/screenshots/equipes.jpg" alt="Gestion des équipes" width="100%"> | <img src="docs/screenshots/messages-directs.jpg" alt="Liste des messages directs" width="100%"> |
| **Tableau de bord admin** | **Gestion des utilisateurs** |
| <img src="docs/screenshots/admin.jpg" alt="Statistiques administrateur" width="100%"> | <img src="docs/screenshots/admin-utilisateurs.jpg" alt="Utilisateurs et rôles" width="100%"> |

<p align="center"><img src="docs/screenshots/profil.jpg" alt="Page de profil" width="60%"></p>

---

## Fonctionnalités

- **Authentification** : inscription et connexion JWT, rôles hiérarchiques.
- **Équipes et canaux** : création d’équipes, gestion des membres, canaux texte, vocaux et privés.
- **Chat en temps réel** : réactions emoji, édition, suppression, réponses et mentions `@utilisateur`.
- **Pièces jointes** : images, vidéos, PDF, ZIP et documents Office, avec aperçu intégré.
- **GIF** : GIFs, stickers et clips via l’API Giphy, avec favoris.
- **Messages directs** : conversations individuelles et de groupe, appels audio et vidéo.
- **Voix et vidéo** : canaux vocaux à plusieurs (WebRTC), partage d’écran, micro coupé et mode sourd.
- **Présence et notifications** : statut en ligne, absent ou hors ligne et centre de notifications en direct.
- **Administration** : statistiques, utilisateurs, équipes et rôles.
- **Thème** sombre ou clair.

### Rôles

| Rôle | Droits |
| --- | --- |
| **Director** | Accès complet, gère toutes les équipes |
| **Admin** | Gère les utilisateurs et les équipes dont il est propriétaire |
| **Manager** | Crée et gère ses propres équipes |
| **Employee** | Membre standard |

---

## Stack technique

| Couche | Outils |
| --- | --- |
| Frontend | React 18, TypeScript 5, Vite 5, Tailwind CSS 3, Redux Toolkit 2, Framer Motion, `@microsoft/signalr` |
| Backend | .NET 9 en Clean Architecture (Domain, Application, Infrastructure, WebAPI), ASP.NET Core, SignalR, JWT, FluentValidation, AutoMapper |
| Base de données | PostgreSQL 16, Entity Framework Core 9 (Npgsql) avec migrations |
| Médias | WebRTC (voix, vidéo, partage d’écran), API Giphy |
| Déploiement | Docker, Docker Compose, Nginx, images Docker Hub, Render (`render.yaml`), Vercel |

---

## Architecture

```mermaid
flowchart LR
    U[Navigateur] --> F["Frontend React<br>Nginx · port 3000"]
    F -->|"REST /api"| B["API .NET 9<br>port 5001"]
    F <-->|"WebSocket /hubs/chat"| B
    U <-.->|"WebRTC pair à pair"| U2[Autres participants]
    B -->|EF Core| D[("PostgreSQL 16")]
```

---

## Démarrage avec Docker

**Prérequis :** Docker Desktop.

```bash
git clone https://github.com/JENNAH-IMAD/Team-Talk.git
cd Team-Talk
docker compose up -d
```

Docker télécharge les images publiées sur Docker Hub (`bluekayn11/teamtalk-backend` et `bluekayn11/teamtalk-frontend`) et démarre trois conteneurs.

| Conteneur | Port | Rôle |
| --- | --- | --- |
| `teamtalk-postgres` | 5432 | Base PostgreSQL |
| `teamtalk-backend` | 5001 | API REST, Swagger et hub SignalR |
| `teamtalk-frontend` | 3000 | Application React servie par Nginx |

- Application : http://localhost:3000
- Swagger : http://localhost:5001/swagger

Pour arrêter : `docker compose down` (ajoutez `-v` pour supprimer aussi la base).

---

## Démarrage en développement

**Prérequis :** .NET 9 SDK, Node.js 20 ou plus récent, PostgreSQL 16 (ou Docker).

### 1. Base de données

```bash
cd teamtalk-backend
docker compose up postgres -d
```

La chaîne de connexion se trouve dans `src/WebAPI/appsettings.Development.json`. Au démarrage, l’API applique les migrations et insère les données de démonstration.

### 2. Backend

```bash
cd teamtalk-backend
dotnet run --project src/WebAPI
```

- API : http://localhost:5001
- Swagger : http://localhost:5001/swagger
- Hub SignalR : `ws://localhost:5001/hubs/chat`

> Sur macOS ou Linux, le fichier `teamtalk-backend/nuget.config` pointe vers des dossiers Windows locaux et bloque `dotnet restore`. Renommez-le temporairement pour restaurer depuis nuget.org.

### 3. Frontend

```bash
cd teamtalk-frontend
cp .env.example .env
npm install
npm run dev
```

L’application est disponible sur **http://localhost:3000**.

| Variable | Rôle |
| --- | --- |
| `VITE_API_URL` | URL de l’API (`http://localhost:5001/api`) |
| `VITE_SIGNALR_URL` | URL du hub (`http://localhost:5001/hubs/chat`) |
| `VITE_GIPHY_API_KEY` | Clé gratuite sur [developers.giphy.com](https://developers.giphy.com), nécessaire pour les GIFs |

---

## Comptes de démonstration

Tous les comptes créés au démarrage utilisent le mot de passe `password123`.

| Compte | Rôle |
| --- | --- |
| `salma@company.com` | Admin |
| `fatima@company.com` | Manager |
| `yassine@company.com` | Employee |

---

## Structure du projet

```text
Team-Talk/
├── docker-compose.yml          # PostgreSQL + backend + frontend
├── render.yaml                 # Déploiement Render
├── teamtalk-frontend/          # React + TypeScript + Vite
│   ├── Dockerfile  nginx.conf  .env.example
│   └── src/
│       ├── features/           # auth, chat, teams, messages, notifications, users
│       ├── components/         # Bulles de message, GIF, vidéo, aperçus de fichiers
│       ├── store/              # Slices Redux
│       ├── services/           # Client API et SignalR
│       ├── layouts/  hooks/  routes/  types/  utils/
└── teamtalk-backend/           # .NET 9 Clean Architecture
    ├── Dockerfile
    └── src/
        ├── Domain/             # Entités, énumérations, interfaces
        ├── Application/        # DTOs, services, validation, mapping
        ├── Infrastructure/     # EF Core, dépôts, JWT, migrations, données de démo
        └── WebAPI/             # Contrôleurs, hubs SignalR, middlewares
```

---

## Auteur

**Imad Jennah** · [GitHub](https://github.com/JENNAH-IMAD) · [LinkedIn](https://www.linkedin.com/in/imad-jennah/)
