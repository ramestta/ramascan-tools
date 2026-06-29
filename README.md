# Ramestta Developer Toolkit (tools.ramascan.com)

A PWA (Vite + React) hosted at https://tools.ramascan.com providing developer utilities for the Ramestta blockchain.

## Features
- Vanity address generator (Web Worker, secp256k1 + keccak256)
- Wallet utilities (key gen, mnemonic, derivation)
- Multi-chain support (Ramestta + 10+ others)
- PWA installable (manifest.json, service worker)

## Stack
- Vite + React + TypeScript (compiled bundle in `assets/`)
- Service Worker (`sw.js`) for offline support
- Two Web Workers: `vanity-worker.js`, `wallet-worker.js`

## Deploy
This repo holds the **compiled static output**. Source toolchain TBD (rebuild via `npm run build` if source repo is recovered).

Host with nginx:
```
location / { root /var/www/tools.ramascan.com; try_files $uri /index.html; }
```

## License GPL-3.0
