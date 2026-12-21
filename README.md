# NKIKO

**NKIKO est une application web de gestion du transit de bois**, du suivi des
contrats et des réceptions jusqu'à la gestion du stock et aux expéditions.
Elle vise à centraliser les opérations et à mieux contrôler les volumes de
bois autorisés, reçus et transportés.

Ce projet personnel est une refonte full-stack d'une application métier
initialement réalisée avec Power Platform pendant un stage. Il me permet de
concevoir et de développer une application complète avec une API, une
interface web, des règles métier et une base de données relationnelle.

## Pourquoi NKIKO ?

Le transit de bois met en jeu plusieurs acteurs et documents : clients,
transporteurs, chargeurs, contrats, lettres de voiture et documents
d'expédition. Il faut aussi suivre les volumes par essence et éviter qu'une
réception dépasse les quantités autorisées par contrat.

NKIKO modélise ces opérations dans un même outil. Une réception représente
l'arrivée d'un camion; les billes qu'il transporte sont ensuite associées
individuellement à leurs contrats. Un même camion peut donc transporter du
bois relevant de plusieurs contrats, sans perdre la traçabilité de chaque
bille.

## Fonctionnalités

- **Contrats** : gestion des contrats, du client, de l'essence et du volume
	autorisé; validation par le Chef de dépôt avant utilisation.
- **Réception** : création d'une lettre de voiture et saisie des billes
	reçues, avec attribution de chaque bille à un contrat actif du même client.
- **Calcul et contrôle des volumes** : volume d'une bille calculé à partir
	de sa longueur et de son diamètre; contrôle du solde disponible avant la
	clôture d'une réception.
- **Documents de réception** : clôture atomique de la réception, mise à jour
	des volumes des contrats et génération d'un bordereau PDF.
- **Stock** : consultation des billes réceptionnées qui n'ont pas encore été
	affectées à une expédition.
- **Expéditions** : constitution d'un chargement à partir des billes en
	stock, vérification de la capacité du moyen de transport et génération du
	document PDF associé.
- **Réouverture contrôlée** : demande d'autorisation au Chef de dépôt pour
	modifier une réception clôturée; les volumes précédemment décomptés sont
	restitués avant la modification.
- **Tableau de bord et rapports** : suivi des mouvements clôturés par
	période, avec les volumes reçus et expédiés par essence.
- **Accès par rôle** : comptes applicatifs pour l'Administrateur, l'Agent
	de transit et le Chef de dépôt; authentification par jetons JWT.

## Technologies

| Partie | Technologies |
| --- | --- |
| Frontend | React, Vite, Material UI, React Router |
| Backend | Python, Django, Django REST Framework |
| Authentification API | Simple JWT |
| Base de données en développement | SQLite |
| Base de données conteneurisée | PostgreSQL |
| Conteneurisation | Docker et Docker Compose |
| Génération des documents | ReportLab |

La pile peut être exécutée avec Docker Compose en utilisant trois conteneurs :
PostgreSQL pour les données, Django/Gunicorn pour l'API et Nginx pour servir
le frontend React. Docker permet ainsi de reproduire le même environnement
backend, base de données et interface sur un autre poste.

## Docker

Copie le modèle d'environnement puis remplace les valeurs factices :

```bash
cp .env.example .env
```

Puis démarre toute la pile :

```bash
docker compose up --build -d
```

Les services sont disponibles sur :

- Frontend : `http://localhost:5173`
- API Django : `http://localhost:8000`
- PostgreSQL : port `5432`

Arrête les conteneurs avec `docker compose down`. Pour supprimer aussi les
 données PostgreSQL créées dans Docker, utilise `docker compose down -v`.

Le déploiement public est également à venir. Les fichiers actuels restent
adaptés à un environnement de développement reproductible, pas à un usage
de production exposé sur Internet.

## Lancer le projet en local

Prérequis : Python, Node.js avec npm, et Git.

### 1. Démarrer l'API Django

Dans un premier terminal, depuis la racine du dépôt :

```bash
cd backend
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

La commande `migrate` crée et met à jour la base SQLite locale. `createsuperuser`
permet de créer un compte administrateur pour se connecter à l'application.
L'API est ensuite disponible à `http://127.0.0.1:8000`.

Sous Linux ou macOS, active l'environnement virtuel avec
`source .venv/bin/activate` à la place de la commande Windows ci-dessus.

### 2. Démarrer le frontend

Dans un second terminal, depuis la racine du dépôt :

```bash
cd frontend
npm install
npm run dev
```

Vite affiche l'adresse locale du frontend, généralement
`http://localhost:5173`. Le frontend contacte l'API Django sur
`http://127.0.0.1:8000`; les deux serveurs doivent donc rester lancés.

## Vérifications disponibles

Depuis `frontend/`, les scripts définis dans `package.json` sont :

```bash
npm run lint
npm run build
```

Depuis `backend/`, les tests Django peuvent être lancés avec :

```bash
python manage.py test
```

## Prochaines étapes

1. Ajouter une gestion stricte des variables de production et des secrets.
2. Préparer un déploiement accessible en ligne, sans achat de nom de domaine.
3. Ajouter une CI/CD pour construire et vérifier les images automatiquement.

Le dépôt sert de portfolio pour présenter un projet full-stack personnel,
son architecture, ses règles métier et son évolution vers une application
déployable.