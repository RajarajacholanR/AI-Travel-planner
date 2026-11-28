# Wayfarer

Wayfarer is an AI-powered travel planner for creating day-by-day itineraries, checking destination weather, and keeping generated trips together in one place.

## Run locally

1. Install [Bun](https://bun.com) and make sure MySQL is running.
2. Install dependencies:

   ```bash
   bun install
   ```

3. Configure the environment variables in `.env`:

   ```text
   DB_HOST=
   DB_USER=
   DB_PASSWORD=
   DB_NAME=
   GEMINI_API_KEY=
   WEATHER_API_KEY=
   ```

4. Start the application:

   ```bash
   bun run dev
   ```

5. Open [http://localhost:3001](http://localhost:3001).

The server creates the `trips` table when it connects to MySQL. The Gemini API key is used to generate itineraries, and the OpenWeatherMap API key is used for destination weather. Keep `.env` private and never commit API keys.

## Features

- Generate and automatically save an AI itinerary using your origin, destination, trip length, and budget.
- Check current destination weather alongside your itinerary.
- Browse sample destinations to prefill your trip.
- View previously saved trips from the connected database.
- Responsive layout for desktop and mobile screens.

The static frontend is in `public/`; Express routes and integrations are in `server/`.
