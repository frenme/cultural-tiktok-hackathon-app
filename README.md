Backend for a hackathon app where you swipe through cultural places like a feed and get a walking route through the ones you liked. Java and Spring, Postgres for places, Redis for cached routes.

GET /api/feed gives the next places, POST /api/swipes records a swipe, GET /api/route builds the route and a few suggestions nearby.

    docker compose up

The app listens on port 8080.
