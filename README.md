# Hotel Booking App (MERN Stack)

A full-stack **hotel booking web app** built with the **MERN stack** (MongoDB, Express, React and Node.js). Users search hotels by destination, dates, guests and price, view hotel details, and reserve specific rooms, with availability updated so booked dates can't be reserved twice. The app also includes local attraction guides for Ahmedabad, Mumbai and Delhi, and a contact form powered by EmailJS.

Built by following Lama Dev's [React Node.js Booking App tutorial](https://www.youtube.com/watch?v=k3Vfj-e1Ma4), then extended with my own additions: local area guides for Ahmedabad, Mumbai and Delhi, an EmailJS contact form, a "go to top" button, a 404 page, and fixes to the JWT role checks and reservation route security.

## Features

- **Hotel search** by destination, date range (`react-date-range` calendar), number of adults, children and rooms, with minimum and maximum price filters
- **Browse by city and property type:** home page counts of hotels in Ahmedabad, Mumbai and Delhi and by type, plus featured properties
- **Hotel detail page** with a photo gallery, description and price for the selected stay
- **Room reservation:** logged-in users choose room numbers, and the booked dates are saved to each room so unavailable rooms can't be selected for the same dates (the availability update requires a valid login)
- **Register and login** with passwords hashed by bcrypt and a JWT stored in an httpOnly cookie
- **Role-based API access:** only admins can create, update or delete hotels and rooms, and users can only manage their own accounts
- **Local area guides** for Ahmedabad, Mumbai and Delhi with popular attractions, such as Gandhi Ashram and Adalaj Stepwell
- **Contact form** that sends emails through EmailJS, a "go to top" button and a 404 page

## API endpoints

| Area | Endpoints | Access |
|---|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login` | Public |
| Hotels | `GET /api/hotels`, `GET /api/hotels/find/:id`, `GET /api/hotels/countByCity`, `GET /api/hotels/countByType`, `GET /api/hotels/room/:id` | Public |
| Hotel management | `POST /api/hotels`, `PUT /api/hotels/:id`, `DELETE /api/hotels/:id` | Admin |
| Rooms | `GET /api/rooms`, `GET /api/rooms/:id` | Public |
| Reservations | `PUT /api/rooms/availability/:id` | Logged-in user |
| Room management | `POST /api/rooms/:hotelid`, `PUT /api/rooms/:id`, `DELETE /api/rooms/:id/:hotelid` | Admin |
| Users | `GET`, `PUT`, `DELETE /api/users/:id` | Account owner or admin |
| All users | `GET /api/users` | Admin |

## Tech stack

**Frontend:** React 18, React Router, Context API (auth and search state), axios, Material UI, Font Awesome, react-date-range, date-fns, EmailJS

**Backend:** Node.js, Express, MongoDB with Mongoose, JSON Web Tokens, bcryptjs, cookie-parser, CORS, dotenv

## How to run

**Prerequisites:** Node.js and a MongoDB database (local or free on [MongoDB Atlas](https://www.mongodb.com/atlas)).

1. **Backend:** create `backend/.env`:

```env
PORT=8800
MONGODB_URI=<your MongoDB connection string>
JWT_SECRET_KEY=<any long random string>
NODE_ENV=development   # shows error stack traces locally; leave out in production
```

Then start the server:

```bash
cd backend
npm install
npm start
```

2. **Frontend:** in a second terminal:

```bash
cd frontend
npm install
npm start
```

The app opens at `http://localhost:3000`, and API requests are proxied to the backend on port 8800.

Hotels and rooms are created through the admin API endpoints, for example with Postman, using an account whose `isAdmin` field is set to `true` in MongoDB.

## Project structure

```
backend/
  controllers/   Auth, hotel, room and user logic
  models/        Mongoose schemas: User, Hotel and Room (with unavailable dates per room number)
  routes/        Express routers for each resource
  utils/         JWT verification (user and admin checks) and error helper
frontend/src/
  pages/         Home, hotel list, hotel details, login, register and 404
  components/    Header search, featured sections, reservation modal, local area guides, contact form and more
  context/       AuthContext and SearchContext
  hooks/         useFetch for API requests
```
