# Feminine Shakthi — Local Development

This workspace contains a Vite + React frontend and a minimal Express backend that stores data in `server/INFO BASE.json`.

Quick start (Windows PowerShell):

1. Start the backend (simple file-based datastore):

```powershell
cd .\server
npm install
npm start
```

The backend listens on port `5000` by default and exposes these endpoints:
- `GET /api/health` — health check
- `GET /api/tasks` — list tasks
- `POST /api/tasks` — create a task
- `POST /api/register` — register user (body must include `email` and `password`)
- `POST /api/login` — login (returns a token)
- `GET /api/me` — get current user (requires `Authorization: Bearer <token>`)
- `PUT /api/me` — update user (requires `Authorization`)

2. Start the frontend (project root):

```powershell
cd ..\
npm install
npm run dev
```

Open the URL printed by Vite (e.g. `http://localhost:5173`).

If you open `index.html` directly in your browser (file://) you'll see a static preview. To use the full app, run the dev server as shown above.

Security note: `server/INFO BASE.json` stores user data and tokens in plaintext for development. Passwords are hashed using `bcryptjs`, but this setup is only suitable for local development and demos. For production use a proper database and secure authentication.
# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/31356555-872b-4816-a36b-3c42ba6d1aa7

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/31356555-872b-4816-a36b-3c42ba6d1aa7) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/31356555-872b-4816-a36b-3c42ba6d1aa7) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
