# GameVault

A game store web app: browse games, sign up, place orders, and manage everything from an admin dashboard.

University team project.

## Features

- Sign up and log in, with hashed passwords and JWT tokens
- Store, home and trending pages that read games from the database
- Orders that check stock and calculate the total price
- Admin API to add, edit and delete users and games, and to view orders
- Input validation on the sign-up, login and change-password forms

## Built with

- **Backend:** Node.js, Express 5
- **Database:** MongoDB with Mongoose
- **Pages:** EJS, HTML, CSS, JavaScript
- **Security:** bcrypt, jsonwebtoken, express-validator

## Run it locally

You need Node.js and a running MongoDB server.

1. Install the packages:

   ```bash
   npm install
   ```

2. The `src/config` folder is not in the repository, because it holds private settings. Create it with two files.

   `src/config/.env`:

   ```
   PORT=3000
   DATABASEURL=mongodb://127.0.0.1:27017/gamevault
   TOKENPASSWORD=replace-with-a-long-random-value
   ```

   `src/config/env.service.js`:

   ```js
   import dotenv from "dotenv";
   import path from "path";
   import { fileURLToPath } from "url";

   const dir = path.dirname(fileURLToPath(import.meta.url));
   dotenv.config({ path: path.join(dir, ".env") });

   export const env = {
     port: process.env.PORT,
     databaseUrl: process.env.DATABASEURL,
     tokenPassword: process.env.TOKENPASSWORD,
   };
   ```

3. Start the server, then open http://localhost:3000:

   ```bash
   npm start
   ```

The store is empty until games are added to the database.

## Project structure

```
src/        server, API routes, database models
views/      EJS pages
styles/     CSS
scriptes/   browser JavaScript
assets/     images
pages/      static HTML versions of the pages
```

## API

| Path | Purpose |
|---|---|
| `/api/users` | Sign up, log in, profile, change password |
| `/api/games` | List games, get one game |
| `/api/orders` | Create, view and cancel orders |
| `/api/admin` | Manage users and games, view orders (admin only) |
