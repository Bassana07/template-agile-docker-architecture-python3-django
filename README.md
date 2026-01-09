# template-agile-docker-architecture-python3-django
Projet backend Django structuré selon une architecture moderne (inspiration hexagonale / clean architecture), entièrement conteneurisé avec Docker pour les environnements développement et production.

Stack technique

🐍 Python 3.12+

🌐 Django 5+

🐘 PostgreSQL 16+

🐳 Docker & Docker Compose

🔄 Gunicorn (prod)

📦 Pip / Pip-tools

🔐 Variables d’environnement

📁 Architecture du projet
project-root/
├── docker/
│   ├── Dockerfile
│   ├── Dockerfile.dev
│   └── docker-compose.yml
│
├── src/
│   ├── config/                # Settings, urls, asgi, wsgi
│   ├── apps/
│   │   ├── users/
│   │   │   ├── domain/         # Entités, interfaces
│   │   │   ├── application/    # Cas d’usage
│   │   │   ├── infrastructure/ # ORM, repositories
│   │   │   └── presentation/   # Views, serializers, urls
│   │   └── ...
│
├── .env.example
├── .gitignore
├── manage.py
└── README.md

⚙️ Prérequis

Docker ≥ 24

Docker Compose ≥ 2

Git

🚀 Démarrage rapide
🔧 Cloner le projet
git clone https://github.com/ton-org/ton-projet.git
cd ton-projet

🔐 Configuration des variables

Créer un fichier .env :

cp .env.example .env


Adapter les valeurs selon ton environnement.

🧪 Environnement de développement

Lance l’environnement de développement :

docker compose --profile dev up --build


Accès :

🌍 API Django : http://localhost:8000

🐘 PostgreSQL : localhost:5432

Arrêter :

docker compose down

🏗️ Environnement de production

Lancer en production :

docker compose --profile prod up --build -d

🛠️ Commandes utiles
🧬 Migrations
docker compose exec api-dev python manage.py migrate

👤 Créer un super utilisateur
docker compose exec api-dev python manage.py createsuperuser

🧪 Lancer les tests
docker compose exec api-dev pytest

📦 Installer une dépendance
docker compose exec api-dev pip install package-name


Puis mettre à jour le fichier requirements.

🐳 Profils Docker
Profil	Description
dev	Hot reload, debug activé
prod	Image optimisée, serveur Gunicorn
🔒 Sécurité

