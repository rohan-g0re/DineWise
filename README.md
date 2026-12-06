# DineWise

<p align="center">
  <img src="docs/img/cover.jpg" alt="DineWise cover" width="560">
</p>

A restaurant discovery and review app for New York City. Users search restaurants, save favorites to a wishlist, write reviews and find nearby places on a map, using Yelp Fusion data.

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="DineWise architecture" width="820">
</p>

Searches in the five NYC boroughs are served from a pre-seeded Postgres cache. Any other location goes live to Yelp, and the results are saved back into the cache.

## Features

- Search by location, cuisine, price and rating
- Map locator for nearby restaurants
- Wishlist, reviews and user profiles
- Firebase authentication

## Stack

- **Frontend**: React, TypeScript, Vite, Tailwind CSS, React Query, Leaflet
- **Backend**: FastAPI, SQLModel, Alembic, PostgreSQL (Supabase)
- **Services**: Firebase Auth, Yelp Fusion API

## Run it

You need Node.js 18+, Python 3.13+, a PostgreSQL database, a Firebase project and a Yelp API key.

```bash
# Backend
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp env.template .env                              # add database URL, Yelp key, Firebase config
alembic upgrade head
uvicorn app.main:app --reload

# Frontend
cd frontend
npm install
cp env.template .env.local                        # add Firebase config and API URL
npm run dev
```

The app runs at http://localhost:5173 and the API docs at http://localhost:8000/docs.

## More

- [docs/data_model.md](docs/data_model.md): database schema
- [docs/api_contract.md](docs/api_contract.md): API endpoints
- [docs/seeding.md](docs/seeding.md): filling the borough cache
