# Second Brain

> **Honest Scope:** Demo prototype. Use **FICTITIOUS** data only. Production design is local/offline (Ollama).

Second Brain is a privacy-first personal vault and document assistant prototype. Vault entries, uploaded document blobs, extracted text chunks, embeddings, and audit logs are encrypted locally in the browser using the Web Crypto API (`AES-256-GCM`) and persisted in IndexedDB. The Express server is stateless and stores no user data.

## Architecture

- **`client/`** — React + TypeScript + Tailwind UI (`Vault`, `Documents`, `Ask Brain`, `Audit log`, `Settings` + `Evaluation`), PDF.js/Tesseract OCR document processing, rule-based intent routing, browser self-tests, and in-memory cosine-similarity RAG retrieval. Imports `@database` via path alias.
- **`server/`** — Stateless Express (TypeScript) server providing `GET /api/health`, `POST /api/embed`, and `POST /api/generate` (Cloud Gemini proxy using server-side `GEMINI_API_KEY`), hardened with `helmet`, strict CSP, `express-rate-limit`, 1 MB body limit, max text length limits, same-origin enforcement, optional `DEMO_ACCESS_CODE`, and zero request-body logging.
- **`database/`** — Standalone TypeScript module (`schema.ts`, `crypto.ts`, `db.ts`, `seed.ts`, `README.md`) providing Web Crypto key derivation/wrapping, AES-256-GCM encryption, IndexedDB storage (`idb`), and fictitious demo seed records.

## AI Modes & Data Flow

| Mode | Embedding & Chat Runtime | Data Leaves Device | Notes |
| --- | --- | --- | --- |
| **Local (Ollama)** | `http://localhost:11434` (`nomic-embed-text`, `llama3.1:8b`) | **NO** | Requires local `ollama serve` with `OLLAMA_ORIGINS` configured. |
| **Cloud demo (Gemini)** | Server `/api/embed` (`gemini-embedding-2`) & `/api/generate` (`gemini-4-hydrogen`) | **YES** | Document text is sent to Google. Use fictitious documents only. |
| **Exact Vault Lookups** | Client-side rule router (`EXACT_VALUE`) | **NO** | Answered exclusively from the decrypted local vault with zero LLM calls. |

> **OCR Runtime Note:** Image/scan OCR via `tesseract.js` downloads OCR worker/language data (`eng.traineddata`) from CDN endpoints at runtime in this demo, so OCR is not offline in the demo build.

## Security Model & Explicit Limitations

### Cryptographic Controls
- **Key Derivation:** Master password stretched via `PBKDF2-SHA256` (`600,000` iterations, random 16-byte salt) into non-extractable wrapping key `K`.
- **Key Wrapping & Recovery:** Random 256-bit `AES-GCM` data key `K_d` is wrapped under `K` and separately wrapped under a one-time 256-bit Recovery Key shown once at setup.
- **Authenticated Encryption:** Every vault record, document blob, chunk text, embedding vector, audit log, and `.sbbackup` file uses `AES-256-GCM` with a fresh random 12-byte IV (`iv || ciphertext`).
- **Memory & Storage Hygiene:** Keys and the decrypted embedding matrix reside in memory only as non-extractable `CryptoKey` / `Float32Array` objects and are wiped on **Lock now** or 5 minutes of inactivity. Zero `localStorage` or `sessionStorage` usage for secrets, tokens, or revealed values.
- **Tiered Access & Timers:** Field values remain masked by default (`XXXXX1234X`, `XXXX XXXX 1234`, dots), reveal for 10 seconds before re-masking, clear copied clipboard entries after 30 seconds, and require master password re-entry for Tier 1 items.

### Security Limitations
- **Cannot protect against malware on the device:** If the host OS or browser has active malware, keyloggers, screen scrapers, or malicious browser extensions, an attacker can observe the master password or revealed values in memory while the vault is unlocked.
- **Lost master password + lost recovery key = permanent data loss:** Neither the client nor the stateless server stores your master password or a backdoor copy of `K_d`. If both your master password and your one-time Recovery Key are lost, encrypted IndexedDB records and `.sbbackup` archives cannot be recovered.
- **Demo prototype scope:** Do not store real government IDs, financial credentials, or confidential documents in this prototype.

## Scripts

```bash
npm install
npm run dev      # Start Express + Vite dev server on port 3000
npm test         # Run Vitest unit & security test suite
npm run lint     # TypeScript type-check (tsc --noEmit)
npm run build    # Build production client bundle into dist/
npm start        # Run production Express server on port 3000
```

See [MANUAL_STEPS.md](./MANUAL_STEPS.md) and [DEPLOY_CHECKLIST.md](./DEPLOY_CHECKLIST.md) for deployment and operator procedures.
