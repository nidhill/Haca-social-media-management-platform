# Social Media Backend (Express + MongoDB)

## Setup

1. Create an `.env` file in `server/` (same folder as `package.json`) with:

```
PORT=5000
MONGODB_URI="mongodb+srv://hynidhil_db_user:1DS30Wr07VynKQzq@studentmanagement.jbhpr8r.mongodb.net/?appName=StudentManagement"
JWT_SECRET="change-this-in-production"
```

2. Install dependencies:

```
npm install
```

3. Run the server:

```
npm run dev
```

API will be available at `http://localhost:5000`.

## Endpoints

- POST `/api/auth/signup`
  - body: `{ name, email, password }`
  - returns: `{ token, user }`

- POST `/api/auth/login`
  - body: `{ email, password }`
  - returns: `{ token, user }`

## Notes
- Requires MongoDB Atlas connection; ensure IP access list permits your machine.
- Update `JWT_SECRET` for production.


