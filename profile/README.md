# 🌧️ SenAlert

### Une plateforme citoyenne de signalement des problèmes d'assainissement au Sénégal

**SenAlert** est une plateforme qui permet aux citoyens de signaler les problèmes d'assainissement, notamment les rues, canaux et caniveaux bouchés, susceptibles de provoquer des inondations.

Grâce à une photo, une position géographique et une courte description, chaque citoyen peut transmettre un signalement et suivre son évolution grâce à un code de suivi.

---

##  Objectif du projet

Faciliter le signalement des problèmes d'assainissement et améliorer leur suivi grâce à une plateforme accessible et adaptée aux besoins des citoyens.

##  Fonctionnalités principales

-  Signalement d'un problème avec photo et description.
-  Localisation géographique des incidents.
-  Carte interactive des signalements.
-  Suivi d'un signalement grâce à un code unique.
-  Interface d'administration pour le traitement des signalements.
-  Statistiques par statut et par commune.

##  Architecture technique

SenAlert repose sur une architecture composée de trois principaux éléments :

| Composant         | Technologies          |
| ----------------- | --------------------- |
| Frontend          | Angular, Nginx        |
| Backend           | FastAPI, Python       |
| Base de données   | PostgreSQL            |
| Conteneurisation  | Docker                |
| CI/CD             | GitHub Actions        |
| Registre d'images | Docker Hub            |
| Orchestration     | Kubernetes (Minikube) |

### Architecture

```text
              Utilisateur
                   |
                   v
             Angular + Nginx
                   |
                   v
               FastAPI
                   |
                   v
              PostgreSQL
```

##  Approche DevOps

Le projet met l'accent sur l'automatisation du cycle de développement et de déploiement.

- **Backend CI** : tests, construction et publication de l'image Docker.
- **Frontend CI** : tests, construction et publication de l'image Docker.
- **Deployment CD** : déploiement automatique sur Kubernetes, vérifications et notifications.

Les modifications du frontend ou du backend déclenchent le processus de publication des images, puis le pipeline de déploiement.

##  Organisation des dépôts

| Dépôt           | Description                         |
| --------------- | ----------------------------------- |
| `backend-ci`    | API, tests et pipeline CI           |
| `frontend-ci`   | Application Angular et pipeline CI  |
| `deployment-cd` | Manifests Kubernetes et pipeline CD |

##  Équipe projet

Projet réalisé dans le cadre de l'examen DevOps de la Licence 3 Big Data au Dakar Institute of Technology (DIT), année universitaire 2026–2027.

**Membres de l'équipe :**

- Sira Dia
- Mounir
- Shannysse
- Samba
- Saliou
- Erica

---

\<p align="center">   \<strong>SenAlert — Signaler aujourd'hui pour prévenir les inondations de demain.\</strong> \</p>
