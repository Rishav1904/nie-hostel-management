# NIE Men's Hostel

A React and Express application for hostel residents and administrators. Students can submit complaints and mess-off requests. Administrators manage room assignments, attendance and invoices.

## Run locally

Use Node.js, npm and a local MongoDB instance. Run these commands from the repository root on macOS or Linux.

```sh
npm install --prefix backend
npm install --prefix client
cp -n backend/.env.example backend/.env
```

Set a unique random `JWT_SECRET` in `backend/.env` and check that `MONGO_URI` points to your development database. Use synthetic records for testing.

Start the API on port 3000 in one terminal.

```sh
cd backend
node index.js
```

In another terminal, start the frontend from the repository root and open the URL printed by Vite.

```sh
npm run dev --prefix client
```

## Project structure

| Directory | Contents |
| --- | --- |
| [client](client) | React dashboards and charts |
| [backend](backend) | Express routes, controllers and Mongoose models |

Keep local settings, installed dependencies and database exports out of Git.
