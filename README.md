# Plateforme ONMS — Ordre National des Médecins du Sénégal

Prototype de plateforme de gestion des médecins, des cotisations, du tableau de
bord statistique et d'un module d'Intelligence Artificielle (prédiction du
risque de non-renouvellement de cotisation).

## Architecture

- **Backend** : Node.js / Express — API REST (`/backend`)
- **Base de données** : SQLite (fichier `backend/db/onms.sqlite3`, généré
  automatiquement au premier démarrage à partir de `backend/db/schema.sql` et
  `backend/db/seed.sql`). Le schéma est écrit en SQL standard, directement
  portable vers PostgreSQL/MySQL en production.
- **Frontend** : HTML / CSS / JavaScript (vanilla) + Bootstrap 5 + Chart.js
  (`/frontend`), servi statiquement par le backend.
- **IA** : module de scoring (régression logistique simplifiée) exposé par
  `/api/ai/risque-non-renouvellement`.

## Prérequis

- Node.js ≥ 18
- npm

## Installation

```bash
cd backend
npm install
```

## Exécution

```bash
cd backend
npm start
```

Le serveur démarre sur **http://localhost:4000**. La base de données SQLite
est créée et peuplée automatiquement au premier lancement (60 médecins et
leur historique de cotisations 2022-2026). L'interface web est accessible
directement à la racine (`http://localhost:4000`).

Pour repartir d'une base vierge : supprimer `backend/db/onms.sqlite3` puis
relancer `npm start`.

## Structure du projet

```
onms/
├── backend/
│   ├── db/
│   │   ├── schema.sql        # Schéma SQL (portable PostgreSQL/MySQL)
│   │   └── seed.sql          # Données de démonstration
│   ├── models/db.js          # Initialisation SQLite
│   ├── routes/
│   │   ├── medecins.js       # CRUD + recherche médecins
│   │   ├── cotisations.js    # Cotisations + retards de paiement
│   │   ├── dashboard.js      # Statistiques agrégées
│   │   └── ai.js             # Module IA (scoring de risque)
│   └── server.js
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
├── docs/                     # Diagrammes UML et rapport
└── README.md
```

## Endpoints API principaux

| Méthode | Route | Description |
|---|---|---|
| GET | `/api/medecins` | Liste / recherche des médecins (`q`, `region`, `specialite`, `statut`) |
| GET | `/api/medecins/:id` | Détail d'un médecin |
| POST | `/api/medecins` | Créer un médecin |
| PUT | `/api/medecins/:id` | Modifier un médecin |
| DELETE | `/api/medecins/:id` | Supprimer un médecin |
| GET | `/api/medecins/meta/filtres` | Listes des régions / spécialités |
| POST | `/api/cotisations` | Enregistrer une cotisation |
| GET | `/api/cotisations` | Historique des cotisations |
| GET | `/api/cotisations/medecin/:id` | Historique d'un médecin |
| GET | `/api/cotisations/retard/liste` | Médecins en retard de paiement |
| GET | `/api/dashboard` | Statistiques du tableau de bord |
| GET | `/api/ai/risque-non-renouvellement` | Prédiction IA (liste triée par risque) |
| GET | `/api/ai/risque-non-renouvellement/:id` | Prédiction IA pour un médecin |

## Module IA

Le module prédit la probabilité qu'un médecin ne renouvelle pas sa cotisation
à partir de 4 variables (impayés sur 3 ans, ancienneté du dernier paiement,
dossier incomplet, statut suspendu), combinées par un score sigmoïde pondéré
et classées en 3 niveaux : **Faible / Moyen / Élevé**. Voir
`backend/routes/ai.js` pour le détail du modèle.

## Équipe

Groupe : ________________
Étudiant(e)s : ________________

## Licence

Projet académique — usage pédagogique uniquement.
