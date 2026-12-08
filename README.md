# TripTogether

#### 🌐 Switch to | [🇺🇸 English](README.md) | [🇨🇳 简体中文](README.zh-CN.md)

TripTogether is a web app for planning group trips. Create a trip, invite friends, and build a day-by-day itinerary together. Plan fuel stops for a road trip, find other groups with similar plans, draw a surprise itinerary, and play Travel Bingo along the way.

## Tech stack

| Area | Technology | Status |
|---|---|---|
| Framework | Next.js 16 (App Router) and React 19 | In use |
| Language | TypeScript | In use |
| Styling | Tailwind CSS v4 | In use |
| Backend | Next.js API routes in `app/api/`, with endpoint contracts in `docs/` | In use |
| Database | PostgreSQL running locally in Apple's `container` or Docker. [Database setup](docs/database.md) | In use |
| ORM | Drizzle ORM with drizzle-kit for migrations | In use |
| Authentication | Better Auth with email and password, backed by Drizzle | In use |
| Testing | Node.js built-in `node:test` runner | In use |
| Linting | ESLint | In use |
| Package manager | npm | In use |

- The current setup focuses on local development.
- The route planner uses Google Routes, station-specific fuel prices from Places API (New), and Google Maps. Google Maps Platform charges by usage. DeepSeek handles vehicle lookup. Image storage and other services are still undecided.
- City suggestions come from the bundled GeoNames gazetteer, which covers cities with populations of 15,000 or more.

## Running locally

1. Run `npm ci`.
2. Copy `.env.example` to `.env.local` and fill in the settings. The guides cover database and sign-in configuration, the route planner's three API keys, and the `FUEL_*` settings. The rest of the app works without Google Maps API keys. [Database setup](docs/database.md) · [Route planner configuration](docs/route-planner.md) · [Google Maps API setup](docs/google-maps-setup.md)
3. Run `npm run dev` and open [localhost:3000](http://localhost:3000).
4. Optionally run `sh scripts/seed.sh http://localhost:3000` to create demo users and trips.

Run `npm test`, `npm run lint`, and `npm run typecheck` to check the project.

## Core features

### Accounts

- Register, sign in, and sign out.

### Trip management

- Create, view, edit, and delete trips.
- Set the origin, destination, and travel dates. Choose cities from the suggestions. The app saves their full names, such as "Chicago, Illinois".

### Invitations and members

- Join a trip with an invite code.
- View the member list.
- Leave a trip.

### Itinerary

- View the full itinerary by day, with a mile marker for each day.
- Any member can add, edit, or remove plans. A plan has a title and can include a time, place, and notes.
- Each plan shows who added it. Plans without a set time appear first on each day, followed by timed plans in chronological order.
- If a trip is shortened, plans outside the new dates are flagged so members can move or remove them.

## Additional features

### 1. Route planner

- Open **Route planner** in the header, or select **Plan fuel stops** on a trip page to carry over its origin, destination, and departure date. The planner is at `/trips/route-planner`.
- Select an origin and destination, then enter the vehicle's fuel economy, tank capacity, fuel grade, current fuel level, and reserve.
- The planner looks up stations and their recent prices along a corridor around the fastest route and summarizes price samples by state.
- It chooses where to stop and how much to buy to minimize fuel spending among the candidate stations, accounting for the extra fuel used on detours. It flags long stretches of driving so travelers can plan their own breaks.
- The map shows the route, candidate stations, and recommended stops. The plan lists how much fuel to buy and what it will cost at each stop.
- DeepSeek can suggest fuel economy and tank capacity from a short vehicle description. The server calculates the route and chooses the stops.

See the design, settings, API, and vehicle lookup prompts. [Route planner](docs/route-planner.md) · [Vehicle lookup prompts](docs/deepseek-prompts.md)

### 2. Shared lobby

- Once a group has a trip in mind, its organizer can share it in the lobby.
- Other travelers can compare destinations, dates, and other details and ask to join a matching trip.
- When the organizer accepts a request, the new member can coordinate with the group in the trip chat.

See the lobby and chat design and API. [Shared lobby](docs/lobby.md)

### 3. Travel lottery box

- Set a destination, a budget, the time available, and activity preferences.
- Draw a mystery itinerary from attractions, restaurants, and activities that fit those limits.
- Members contribute sealed ideas, and the organizer reveals the shared result when the group is ready.

Select **Open travel lottery box** on a trip page. Any member can add the revealed stops to the itinerary in one action. Chicago, New York, and San Francisco come with demo suggestions. Members can supply their own ideas for other destinations. Activity costs are estimates in USD per person. Transportation costs are extra. The app stores rounds and ideas in PostgreSQL.

See the design, API, and manual verification steps. [Travel lottery box](docs/lottery-box.md)

### 4. Travel Bingo

- Each city has a library of local tasks. A Chicago card might include watching the sunrise at Navy Pier, finding a rooftop view at night, or taking a group photo.
- Pick a Bingo challenge before the trip and check off tasks together along the way. Complete a row, column, or diagonal to get a Bingo.
- Users can suggest new tasks. An admin reviews them before they're added to the library.

See the design, API, and permissions. [Travel Bingo](docs/bingo.md) · [Roles and permissions](docs/roles.md)
