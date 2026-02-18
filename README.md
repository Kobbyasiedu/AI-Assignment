# AI Experts Assignment (JS/TS)

This assignment evaluates your ability to:

- set up a small JavaScript/TypeScript project to run reliably (locally + in Docker),
- pin dependencies for reproducible installs,
- write focused tests to reproduce a bug,
- implement a minimal, reviewable fix.

## Running Tests Locally

**Prerequisites:** Node.js 18+

```bash
npm install
npm test
```

## Running Tests with Docker

**Build the image:**

```bash
docker build -t ai-experts-assignment .
```

**Run the test suite:**

```bash
docker run --rm ai-experts-assignment
```

## Project Structure

```
.
├── src/
│   ├── httpClient.ts   # HttpClient with OAuth2 token logic
│   └── tokens.ts       # OAuth2Token class
├── tests/
│   └── httpClient.test.ts
├── Dockerfile
├── package.json
├── tsconfig.json
├── EXPLANATION.md
└── README.md
```

## What was fixed

`HttpClient.request()` failed to refresh the token when `oauth2Token` was set to a plain object (`Record<string, unknown>`) rather than a proper `OAuth2Token` instance. See [EXPLANATION.md](./EXPLANATION.md) for full details.
