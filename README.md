<h1 align="center">SafeHer AI</h1>
<p align="center">Compare routes, manage trusted contacts and follow a journey from a guardian dashboard.</p>
<p align="center"><a href="https://safeher360.vercel.app/"><strong>Open live demo</strong></a> · <a href="#architecture">Architecture</a> · <a href="#local-development">Local setup</a> · <a href="https://github.com/tusharbanga">Tushar Banga</a></p>

SafeHer AI is a personal safety web app for women. Before a commute, you can compare walking and driving routes. During the trip, you can open tracking, use voice tools or trigger a location-based SOS from the same app.

<p align="center">
  <img src="./assets/3.png" width="38%" alt="SafeHer dashboard with safety index, Voice Guardian and quick actions">
  <img src="./assets/4.png" width="38%" alt="Route map with walking and vehicle modes and options for Safe Route and Fastest Route">
</p>

> Route labels are estimates. An SOS record does not confirm that a contact received an alert or that emergency services were dispatched.

## Explore the app

| Feature | What you can do |
| --- | --- |
| Route comparison | Choose a travel mode and compare the suggested route with the fastest option on the map. |
| Emergency contacts | Save trusted contacts and set their priority before using SOS. |
| Live tracking | Open a tracking session and view updates from the guardian dashboard. |
| Voice and quick actions | Access Voice Guardian, a simulated call and SOS controls from the app. |
| AI assistant | Ask a question in chat and continue the conversation with follow-up questions. |

## Architecture

![SafeHer AI system architecture](./assets/1.png)

The [React and TypeScript app](./frontend/src/routes/app) uses TanStack Start for routing and Vite for development. [Express](./backend/app.js) handles HTTP requests under `/api/v1`. [Socket.IO](./backend/server.js) carries live events so connected dashboards can update without refreshing.

The [service layer](./backend/services) separates route calculations and map queries (OSRM and Overpass) from AI conversations (Groq), media uploads (Cloudinary) and push notifications (Firebase Cloud Messaging). MongoDB stores application records.

### What happens when someone triggers SOS?

```mermaid
flowchart TD
    A[POST /api/v1/sos/trigger] --> B{Coordinates supplied?}
    B -->|No| C[400 · Request location]
    B -->|Yes| D{Saved contact available?}
    D -->|No| E[400 · Ask user to add a contact]
    D -->|Yes| F[Save alert and map link in MongoDB]
    F --> G[Broadcast to connected user sessions]
    F --> H[Create notification and attempt push]
```

The [SOS controller](./backend/controllers/sosController.js) checks both prerequisites before saving an alert. This gives the client a specific error to display when location data or contacts are missing.

<details>
<summary>View the project structure</summary>

![Frontend and backend directory tree](./assets/2.png)

</details>

## Local development

Install Node.js and npm, then clone the repository.

```bash
git clone https://github.com/tusharbanga/SafeHer-AI.git
cd SafeHer-AI
```

**1. Configure the services.** Start with these local settings. Replace the client origin with the URL printed by Vite if it differs.

```dotenv
# backend/.env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/safeher
CLIENT_URL=http://localhost:5173
```

```dotenv
# frontend/.env
VITE_SOCKET_URL=http://localhost:5000
VITE_GEOAPIFY_API_KEY=your_geoapify_key
```

Start MongoDB or supply a hosted connection string. Check the [Vite proxy](./frontend/vite-plugins/api-backend-proxy.ts) for the API target. Authentication and external integrations require additional configuration. Keep private credentials in the backend environment and out of Git. Values prefixed with `VITE_` are visible to browsers.

**2. Start the API** from the repository root.

```bash
cd backend
npm install
npm run dev
```

**3. Start the web app** in a second terminal from the repository root.

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite. Check the API at [localhost:5000/health](http://localhost:5000/health). To explore the endpoints, import the [Postman collection](./backend/Future-Safe-Her.postman_collection.json).

### Development checks

Run `npm run lint` and `npm run build` inside `frontend`. To check SOS validation, use an authenticated test account with no saved contacts and submit test coordinates. Expect HTTP 400 with a prompt to add a contact. Use mock notification services when testing successful alerts.
