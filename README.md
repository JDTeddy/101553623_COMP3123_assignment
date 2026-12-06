# COMP 3123 – Assignment 2: Employee Manager

**Student:** Jared-Ian Duldulao (101553623)
**Course:** COMP 3123 – Full Stack Development I, George Brown College

A web app where you sign up, log in, and manage **your own** employees: add, view, edit, delete and search them, with a profile picture. Other users can never see your employees.

**Built with:** React + Vite (frontend), Node.js + Express (backend), MongoDB (database), Docker.



## Folders

```
backend/              the API
frontend/             the React app
docker-compose.yml    starts everything with one command
.env.example          example settings (copy to .env)
```

**Note:** `docker-compose.yml` builds the `backend/` and `frontend/` folders next to it.
If you received the work as separate ZIPs, unzip the backend and frontend ZIPs into
folders named `backend` and `frontend` beside this file. Or clone the full project:
https://github.com/JDTeddy/101553623_COMP3123_assignment


## Run it with Docker (Easiest)

You need Docker Desktop.

1. Copy the example settings file:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and replace **every** value with your own.
   - Use letters and numbers only in the Mongo password.
   - Make a JWT secret with:
     ```bash
     node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
     ```
3. Start everything:
   ```bash
   docker compose up --build -d
   ```
4. Open the app: http://localhost:5173
   - API check: http://localhost:3000/health
   - Database viewer: http://localhost:8081 (use the `MONGO_EXPRESS` login from your `.env`)
5. Stop it with `docker compose down`. Your data is kept. (Don't use `down -v`, it deletes the data.)

## Run it without Docker

You need Node.js 22 and MongoDB.

```bash
# Terminal 1 - backend
cd backend
cp .env.example .env      # set MONGODB_URI and JWT_SECRET
npm install
npm run dev

# Terminal 2 - frontend
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open http://localhost:5173

## Sample credentials for marking

These are fake demo values, not real accounts.

| Username | Email | Password |
| --- | --- | --- |
| `alice_01` | `alice@example.com` | `Passw0rdA1` |
| `bob_02` | `bob@example.com` | `Passw0rdB2` |

The database starts empty, so create these accounts first on the Signup page
(http://localhost:5173/signup), then log in. Two users let you test that one
user cannot open the other's employees.

## Settings (`.env`)

**Backend**

| Name | What it is |
|---|---|
| `MONGODB_URI` | Database address (required) |
| `JWT_SECRET` | Long random secret for login tokens (required) |
| `JWT_EXPIRES_IN` | How long a login lasts (default `1h`) |
| `CORS_ORIGIN` | The frontend address allowed to call the API (default `http://localhost:5173`) |
| `SERVER_PORT` | API port (default `3000`) |
| `AUTH_RATE_LIMIT_MAX` | Login/signup tries allowed per 15 minutes (default `10`) |
| `API_RATE_LIMIT_MAX` | Other API requests allowed per 15 minutes (default `100`) |

**Frontend**

| Name | What it is |
|---|---|
| `VITE_API_URL` | Where the browser finds the API (default `http://localhost:3000`) |

**Docker (root `.env`)**: the Mongo and mongo-express usernames and passwords, plus `JWT_SECRET`, `JWT_EXPIRES_IN`, `CORS_ORIGIN` and `VITE_API_URL`.

## API

Every `/api/v1/emp` request needs the header `Authorization: Bearer <token>` (you get the token from login).

| Method | URL | What it does |
|---|---|---|
| POST | `/api/v1/user/signup` | Create an account |
| POST | `/api/v1/user/login` | Log in and get a token |
| GET | `/api/v1/emp/employees` | List your employees |
| GET | `/api/v1/emp/employees/search?department=&position=` | Search by department, position, or both |
| POST | `/api/v1/emp/employees` | Add an employee (can include a `profile_picture` file) |
| GET | `/api/v1/emp/employees/:eid` | View one employee |
| PUT | `/api/v1/emp/employees/:eid` | Edit an employee (can include a new picture) |
| DELETE | `/api/v1/emp/employees?eid=` | Delete an employee |
| GET | `/health` | Check the API is running |

## Testing

- **Postman:** import `backend/postman/COMP3123_A2_Postman/COMP3123_Assignment2.postman_collection.json` and run the collection. The files for the upload tests are in the `test-files` folder next to it.
- **Frontend checks:** `cd frontend && npm run lint && npm run build`

## Security

- Passwords are hashed (bcrypt), never stored as plain text.
- Login tokens (JWT) expire, and the app sends you back to login when they do.
- Each user can only see and change their own employees.
- CORS only allows the exact frontend address.
- Helmet adds secure headers.
- Uploads: JPEG, PNG or WebP only, max 2 MB, random file names.
- Too many login or API requests get a 429 "Too many requests" message.
- No secrets in Git: `.env` is ignored, only `.env.example` (placeholders) is committed.

## Common problems

| Problem | Fix |
|---|---|
| "Missing required environment variables" | Create the `.env` file and fill in `MONGODB_URI` and `JWT_SECRET`. |
| CORS error in the browser | `CORS_ORIGIN` must exactly match the frontend address. |
| Backend can't reach MongoDB in Docker | Use `mongo` as the host, not `localhost`. |
| "Too many requests" (429) | Wait a few minutes. |
| A port is already in use | Close the other program, or change the port. |