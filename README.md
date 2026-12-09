# TransitPH

Find jeepney routes in Naga City and estimate the fare before you ride.

TransitPH is a team coursework web app for commuters in Naga City, Camarines Sur. Enter an origin and a destination, and it suggests jeepney routes with walking segments, shows the loops and stops on a map, and estimates the fare from the active fare matrix. A role-restricted admin area manages routes, stations and fares.

**Live frontend:** https://transit-ph.vercel.app/ (route search needs the Django API running; see [Run it locally](#run-it-locally))

## Features

- **Route search:** origin and destination geocoding, then a graph-based route finder over jeepney loops and walking transfers (`backend/transitph/services/route_finder.py`, `graph_router.py`).
- **Fare estimates:** per-leg and total fares computed from the active fare matrix (`services/fare_calculator.py`).
- **Map:** Leaflet layers for active jeepney loops and stations, plus nearby-station lookup.
- **Admin:** login, route and station management (including station reordering) and fare-matrix editing.

## Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Leaflet / React Leaflet |
| Backend | Django and Django REST Framework, JWT authentication |
| Database | PostgreSQL |
| Hosting | Vercel (frontend) |

## API

All endpoints are served by the Django app under `backend/transitph/urls.py`.

| Endpoint | Purpose |
| --- | --- |
| `search/` | Route search between two points |
| `geocode/search/` | Place lookup for origin and destination |
| `jeepney-loops/` | Active jeepney loops for the map |
| `stations/nearby/` | Stations near a point |
| `fare-matrix/active/` | The fare matrix used for estimates |
| `routes/<id>/stations/` | Admin: stations on a route, including reorder |
| `auth/login/`, `auth/logout/`, `auth/me/` | Admin authentication |

## Run it locally

Requirements: Python 3.10+, Node.js 20.9+, PostgreSQL.

**Backend**

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
# Create a PostgreSQL database and put its credentials in backend/core/.env (see docs/BACKEND-GUIDE.md)
python manage.py migrate
python manage.py seed_data      # sample routes, stations and fares
python manage.py runserver      # http://localhost:8000
```

**Frontend**

```bash
cd frontend
npm install
npm run dev                     # http://localhost:3000
```

The frontend calls `NEXT_PUBLIC_API_URL`, or port 8000 on the same host when it is not set.

## Project structure

```text
backend/    Django project (core/) and the transitph app: models, API views, routing and fare services, seed commands
frontend/   Next.js app: map, search panel and admin pages
docs/       Project proposal, business rules, and frontend/backend developer guides
```

## Team

Built by a team of Computer Science students at Ateneo de Naga University as coursework. See the [contributors](https://github.com/Jeyep18/transit-ph/graphs/contributors) and the pull request history for individual work.

- **John Francis Espiritu ([@Jeyep18](https://github.com/Jeyep18))** set up the repository and developer guides, built the first version of the frontend, added the Leaflet jeepney-loop and station layers, and worked on route-search performance and seed data.

## Status

Coursework project. The frontend is hosted; the route search depends on a running backend and seeded data. Real-time vehicle tracking and payments are out of scope.
