# AGENTS.md

## Cursor Cloud specific instructions

This repo is a **Create React App** personal portfolio SPA (React 17, `react-scripts@4.0.1`) at the repo root. An optional legacy Express + MongoDB API lives in `Server/` but is **not wired into the active UI** (`App.js` uses `ResumeNew`; `LikeBtn`/`Resume.js` that call the backend are unused). You normally only need the frontend.

### Critical: Node OpenSSL flag
`react-scripts@4` uses webpack 4, which crashes on modern Node (v17+) with `ERR_OSSL_EVP_UNSUPPORTED`. The VM runs Node 22, so you **must** set `NODE_OPTIONS=--openssl-legacy-provider` for `start`, `build`, and `test`.

### Frontend commands (run from repo root)
- Dev server: `BROWSER=none NODE_OPTIONS=--openssl-legacy-provider npm start` (serves on port 3000)
- Build: `NODE_OPTIONS=--openssl-legacy-provider npm run build`
- Test: `CI=true NODE_OPTIONS=--openssl-legacy-provider npm test`
- Lint: no dedicated script; ESLint (`react-app` config) runs as part of `start`/`build`.

### Known pre-existing issues (not environment problems)
- `src/App.test.js` is the stock CRA template test (asserts a "learn react" link) and **fails** against this portfolio. Do not treat this as a setup failure.
- `npm run build` / `npm start` emit `no-unused-vars` warnings only. Do **not** run build/test with `CI=true` if you need it to pass, since `CI=true` turns those warnings into errors ("Failed to compile"). Use `CI=true` for `npm test` only to make Jest non-interactive.

### Optional backend (`Server/`)
Only needed if re-enabling legacy like/rank features. Requires a gitignored `Server/config.js` exporting `getSecretToken()` (MongoDB URI) and `getUser()`, plus a running MongoDB. Run with `npm start` (nodemon, port 3600). Not required for normal development.
