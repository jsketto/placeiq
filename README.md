# PlaceIQ — On-chain r/place on Solana

A collaborative pixel-art canvas where every placement is permanently inscribed
on the Solana blockchain via [IQLabs](https://iqlabs.dev).

```
400×400 grid · 32 colors · 5-minute cooldown · on-chain via IQLabs SDK
```

---

## Architecture

```
Browser
  │
  ├── Canvas.tsx         HTML5 <canvas>, ImageData buffer, dirty-rect repaints
  ├── hooks/usePixels    Polls /api/pixels every 4s (delta only)
  └── hooks/usePlacePixel
        │ builds + signs IQ writeRow tx (client-side)
        └── POST /api/place
              │ verifies cooldown on-chain
              │ broadcasts pre-signed tx
              └── upserts into PixelCache

Server
  ├── lib/pixelCache.ts  In-memory Map<"x,y", PixelRow>
  │     Cold-loads from IQ Gateway on first request.
  │     Background delta poll every 4s.
  │     Thousands of concurrent reads served from RAM.
  │
  ├── GET /api/pixels    Returns cached state (delta by `since` param)
  ├── POST /api/place    Validates, broadcasts, upserts cache
  └── GET /api/stats     Computed analytics (30s memoised)

Blockchain (IQLabs)
  └── place_pixels table
        writeRow per placement → 1 Solana inscription tx
```

---

## Quick Start

### 1. Install

```bash
cp .env.example .env
# Fill in your RPC URL, IQ Gateway, etc.

npm install
```

### 2. Create the on-chain table (once, admin only)

```bash
# Export your admin wallet private key (JSON array from solana-keygen)
export ADMIN_PRIVATE_KEY='[12,34,56,...]'
npm run init-table
```

This creates the `place_pixels` table on-chain. You only do this **once**.
The table is public-write so any wallet can place pixels.

### 3. Run dev server

```bash
npm run dev
# → http://localhost:3000
```

### 4. Deploy

```bash
# Vercel (recommended)
npx vercel --prod

# Or any Node.js host:
npm run build && npm start
```

> **Important:** Set all `NEXT_PUBLIC_*` variables in your deployment
> environment. `ADMIN_PRIVATE_KEY` must never be set in production —
> it's only used by local scripts.

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `NEXT_PUBLIC_SOLANA_RPC_URL` | mainnet-beta | Solana RPC endpoint |
| `NEXT_PUBLIC_IQ_GATEWAY_URL` | gateway.iqlabs.dev | IQ Gateway for reads |
| `NEXT_PUBLIC_TABLE_NAME` | `place_pixels` | On-chain table name |
| `NEXT_PUBLIC_GRID_WIDTH` | `400` | Canvas width in pixels |
| `NEXT_PUBLIC_GRID_HEIGHT` | `400` | Canvas height in pixels |
| `NEXT_PUBLIC_COOLDOWN_SECONDS` | `300` | Cooldown per wallet (seconds) |
| `NEXT_PUBLIC_POLL_INTERVAL_MS` | `4000` | Canvas update frequency |
| `NEXT_PUBLIC_PRIORITY_FEE_MICROLAMPORTS` | `1000` | Optional priority fee |
| `NEXT_PUBLIC_SOLANA_NETWORK` | `mainnet-beta` | Network for Solscan links |
| `ADMIN_PRIVATE_KEY` | — | Admin wallet (scripts only, never expose) |

---

## Post-Event Scripts

### Analytics
```bash
npm run stats
# Optional: save to file
npm run stats -- --output stats.json
```

Outputs:
- Longest surviving pixel
- First / last pixel placed
- Top 20 users by placement count
- Top 10 most-used colors
- Most overwritten cell
- Per-user color breakdown

### Canvas Snapshot (final PNG inscribed on-chain)
```bash
# Requires: npm install canvas
ADMIN_PRIVATE_KEY='[...]' npx ts-node --esm scripts/snapshot.ts
```

Renders the final canvas state as a PNG and inscribes it via `iqlabs.codeIn()`.
The result is permanently viewable at:
```
https://gateway.iqlabs.dev/site/<tx_sig>/placeiq-final.png
```

---

## SDK Usage

All SDK calls are centralised in `src/lib/iqlabs.ts`.

```typescript
import iqlabs from '@iqlabs-official/solana-sdk';

// Init (write mode — client-side)
const client = await iqlabs.init({
  connection,
  wallet: { publicKey, signTransaction },
  priorityFee: 1000,
});

// Write one pixel
const { txSig } = await iqlabs.writer.writeRow({
  client,
  table: 'place_pixels',
  data: { x, y, color, placer, timestamp, tx_sig: '' },
});

// Read all pixels (server-side cache only)
const rows = await iqlabs.reader.readTableRows({
  client,
  table: 'place_pixels',
  filter: { field: 'timestamp', operator: 'gt', value: lastSync },
  orderBy: { field: 'timestamp', direction: 'asc' },
  limit: 5000,
});

// Create table (admin once)
await iqlabs.table.createTable({ client, name: 'place_pixels', schema: [...] });

// Inscribe final canvas PNG
await iqlabs.codeIn({ client, data: pngBuffer, type: 'image/png' });
```

---

## Performance Notes

- **Canvas rendering**: Uses `ImageData` + dirty-rect updates — only changed
  pixels are written to the buffer. No full redraws.
- **Off-chain cache**: The server keeps the entire 400×400 state in a `Map`.
  Client polls for deltas (`?since=<timestamp>`) — typical poll response is
  < 1KB after the initial load.
- **Transaction efficiency**: Each placement is one `writeRow` call (minimal
  Solana inscription). Total cost ≈ 0.000005 SOL per pixel.
- **Concurrent users**: The cache is read-only for canvas rendering, so
  thousands of users can watch simultaneously with zero blockchain load.

---

## License

MIT
