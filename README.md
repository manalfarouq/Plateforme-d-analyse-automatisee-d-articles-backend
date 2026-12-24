# Analyse automatisée d'articles : backend

Aider une équipe de veille média à trier ses articles : l'API trouve la catégorie d'un texte, le résume en une phrase et indique son ton.

Interface associée : [frontend Next.js](https://github.com/manalfarouq/plateforme-d-analyse-automatisee-d-articles-frontend).

[![Tests](https://github.com/manalfarouq/Plateforme-d-analyse-automatisee-d-articles-backend/actions/workflows/tests.yml/badge.svg)](https://github.com/manalfarouq/Plateforme-d-analyse-automatisee-d-articles-backend/actions/workflows/tests.yml)

## Vue d'ensemble

```mermaid
flowchart LR
  U[Client] -->|compte et jeton| A[service-auth<br/>port 8000]
  U -->|texte et jeton| B[service-analyse<br/>port 8001]
  B -->|catégorie| H[Hugging Face<br/>bart-large-mnli]
  B -->|résumé et ton| G[service-gemini<br/>port 8002]
  G --> M[Gemini 2.5 Flash]
  A --> D[(PostgreSQL)]
  B --> D
```

1. `service-analyse` demande à `facebook/bart-large-mnli` de choisir entre sept catégories : technologie, politique, sport, économie, santé, service client et remboursement.
2. Il transmet le texte et la catégorie à `service-gemini`, qui renvoie un résumé de 15 mots au plus et un ton.
3. Le résultat est enregistré dans l'historique de l'utilisateur.

## Démarrage

Il faut Docker, un jeton [Hugging Face](https://huggingface.co/settings/tokens) et une clé [Gemini](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/manalfarouq/Plateforme-d-analyse-automatisee-d-articles-backend.git
cd Plateforme-d-analyse-automatisee-d-articles-backend
cp service-auth/.env.example .env      # renseigner les clés et les mots de passe
docker compose up -d --build
docker compose exec auth python create_tables.py
```

Chaque service publie sa documentation sur `/docs`, par exemple `http://localhost:8001/docs`.

<details>
<summary>Sans Docker</summary>

Dans chaque dossier `service-*`, copier `.env.example` en `.env`, installer `requirements.txt`, puis lancer dans trois terminaux :

```bash
cd service-auth && python create_tables.py && uvicorn app.main:app --port 8000
cd service-analyse && uvicorn app.main:app --port 8001
cd service-gemini && uvicorn app.main:app --port 8002
```

</details>

## API

Le jeton se passe dans l'en-tête `token`.

| Service | Route | Rôle |
|---|---|---|
| auth | `POST /Signup`, `POST /Login` | compte et jeton JWT |
| auth | `GET /GetAllUsers` | liste des comptes |
| analyse | `POST /AnalyzeText` | catégorie seule |
| analyse | `POST /AnalyzeComplet` | catégorie, résumé et ton |
| analyse | `GET /history` | 50 analyses au plus |
| analyse | `GET /filtrer_analyses` | filtre par `categorie` ou `ton` |
| gemini | `POST /analyser_gemini` | appel interne |

```bash
curl -X POST http://localhost:8001/AnalyzeComplet \
  -H "token: <jeton>" -H "Content-Type: application/json" \
  -d '{"text": "Le club annonce la signature de son nouvel entraîneur."}'
```

## Tests

Cinq tests (`pytest` dans chaque service) couvrent l'authentification et les services d'IA, simulés pour ne pas dépenser de quota. GitHub Actions les lance et construit les trois images.

## Limites

- La qualité de la classification et des résumés n'a pas été mesurée sur un jeu annoté.
- Aucune relance automatique si Hugging Face ou Gemini ne répond pas.
- `service-gemini` ne vérifie pas le jeton et doit rester sur le réseau interne ; les origines CORS sont toutes acceptées.
