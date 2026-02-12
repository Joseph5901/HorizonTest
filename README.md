# Dome Property Management — Skeleton (v0.1)

This is the starter code for Dome PM (server + client).

## 1) Environment
- Copy `.env.example` to `.env` at repo root and fill in values
- Create local Postgres DB named `pm_ai_mvp`

## 2) Install
```bash
cd server && npm i && cd ..
cd client && npm i && cd ..
```

## 3) Database
```bash
cd server
npm run prisma:generate
npm run prisma:migrate -- --name init
```

## 4) Run
```bash
# terminal A
cd server && npm run dev

# terminal B
cd client && npm run dev
```

Open http://localhost:5173
