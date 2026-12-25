# keerti_sharma.github.io
# Surplus Food & Grocery Redistribution Network

A MERN application that helps restaurants, hostels, bakeries, and event caterers connect surplus food with nearby NGOs and volunteers before it spoils.

## The problem

Fresh surplus food is often discarded because donors have no fast way to notify nearby organizations that can collect it. This project provides a shared place to publish food offers, find nearby donations, and coordinate pickups with clear status updates and expiry deadlines.

## Tech stack and prerequisites

**Stack:** React with Vite, Node.js, Express, MongoDB with Mongoose, JWT, bcrypt, and Socket.IO.

**You’ll need:**

- Node.js and npm
- MongoDB running locally or a MongoDB connection string
- Git and a terminal
- Two terminals to run the client and server

## Architecture

~~~mermaid
flowchart LR
  Donor[Donor] --> Client[React + Vite client]
  Volunteer[Volunteer] --> Client
  Admin[Administrator] --> Client
  Client <-->|REST API and Socket.IO| API[Express server]
  API --> Auth[JWT authentication]
  API --> DB[(MongoDB)]
  DB --> Geo[2dsphere geospatial index]
  API --> Match[Nearby offer matching]
  Match --> Client
~~~

The server stores food offers and user accounts in MongoDB. The offer location uses a GeoJSON point with a `2dsphere` index. Volunteers can query available offers near their coordinates, with a default search radius of 5 km. Socket.IO supports live offer and pickup status updates in the browser.

## Project structure

~~~text
surplus-food-redistribution/
├── client/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── api.js
│       ├── styles.css
│       ├── components/
│       │   ├── Header.jsx
│       │   ├── AuthPanel.jsx
│       │   ├── OfferCard.jsx
│       │   └── CreateOffer.jsx
│       ├── context/AuthContext.jsx
│       ├── hooks/useLiveOffers.js
│       └── utils/time.js
├── server/
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── server.js
│       ├── seed.js
│       ├── config/db.js
│       ├── models/
│       │   ├── User.js
│       │   └── Offer.js
│       ├── controllers/
│       ├── routes/
│       ├── middleware/
│       └── utils/
├── scripts/commit-milestones.ps1
├── docs/
│   ├── PROJECT_STRUCTURE.md
│   ├── API_TESTING.md
│   └── DATA_MODEL.md
├── .gitignore
└── README.md
~~~

## Features

- JWT-based authentication with bcrypt password hashing
- Donor dashboard for publishing surplus food
- Volunteer dashboard for finding and claiming offers
- Admin dashboard for verifying volunteers
- Nearby matching with MongoDB `$near` and a `2dsphere` index
- 5 km default search radius
- Food details for quantity, category, allergens, and expiry deadline
- Pickup countdown in the browser
- Socket.IO live updates
- Pickup workflow: **Available → Claimed → Picked Up → Delivered**

## How nearby matching works

MongoDB expects GeoJSON coordinates in **longitude, latitude** order. The `Offer` model indexes the location field:

~~~javascript
offerSchema.index({ location: "2dsphere" });
~~~

The query uses `$near` to return offers within the requested distance:

~~~javascript
const offers = await Offer.find({
  status: "available",
  location: {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: [lng, lat],
      },
      $maxDistance: radiusKm * 1000,
    },
  },
});
~~~

`$maxDistance` is measured in meters. The server can use 5 km as the default when a caller does not provide a radius. Filtering by status keeps claimed or completed offers out of the available list.

## Run locally

Extract the project ZIP and open the extracted `surplus-food-redistribution` folder in VS Code.

### 1. Configure and seed the server

In a terminal:

~~~powershell
cd server
npm install
Copy-Item .env.example .env
~~~

Edit `server/.env` with your local MongoDB URI and a long, private JWT secret:

~~~dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/surplus_food_network
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
~~~

Start MongoDB, then seed the demo data and run the API:

~~~powershell
npm run seed
npm run dev
~~~

The backend runs locally on port 5000.

### 2. Start the client

Open a second terminal from the project root:

~~~powershell
cd client
npm install
Copy-Item .env.example .env
npm run dev
~~~

The frontend runs locally on port 5173.

## Demo accounts

All seeded accounts use the password `Demo@123`.

| Role | Email |
| --- | --- |
| Admin | `admin@surplus.local` |
| Donor | `donor@surplus.local` |
| Volunteer | `volunteer@surplus.local` |

The seed script creates sample offers around Ghaziabad.

## Challenges and key takeaways

- **Geospatial coordinates must be ordered correctly.** GeoJSON uses `[longitude, latitude]`; swapping them can make distance searches return incorrect results.
- **Food pickup is time-sensitive.** Expiry deadlines, a visible countdown, live updates, and explicit pickup states help donors and volunteers coordinate around the same offer status.

## Next steps

Possible improvements include notification delivery for nearby volunteers, richer pickup history, and deployment documentation. Add a link here to the deployed application and source repository when those URLs are available.

## Source files

For API examples and data details, see:

- [API testing guide](docs/API_TESTING.md)
- [Data model](docs/DATA_MODEL.md)
- [Project structure](docs/PROJECT_STRUCTURE.md)


