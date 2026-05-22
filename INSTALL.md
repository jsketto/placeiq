# Installing PlaceIQ

## Step 1 — Delete old node_modules (REQUIRED)

The old node_modules contains @stellar/stellar-sdk from a previous broken install.
You MUST delete it before running npm install again.

**Windows PowerShell:**
```powershell
Remove-Item -Recurse -Force node_modules
Remove-Item -Force package-lock.json
```

Or just manually delete the `node_modules` folder in File Explorer.

## Step 2 — Install

```bash
npm install
```

You will see deprecation warnings — those are safe to ignore.
There should be NO `npm error` lines.

## Step 3 — Run

```bash
npm run dev
```

Open http://localhost:3000

## Step 4 — Fill in .env

Copy `.env.example` to `.env` and add your Solana RPC URL.
The app works on devnet or mainnet-beta.
