# Running CargoChain

Use Node.js 22.12 or newer within the 22.x line, npm and Git. The [version file](../.nvmrc) specifies 22.21.1. Run commands in the repository root. Truffle, Ganache and Vite are local dependencies. The first compilation may download Solidity 0.8.35.

## Run the tests locally

You can exercise the contracts, React components, server logic and demo account selection without a MetaMask wallet or cloud credentials. Start with a clean checkout and no `.env`.

In the first terminal, install dependencies and start a disposable Ganache chain.

```sh
npm ci --ignore-scripts
npm run chain
```

Keep the terminal private. Ganache prints deterministic test keys. In a second terminal, run the checks.

```sh
npm run compile
npm test
npm run test:frontend
npm run test:server
npm run test:seed
npm run build
```

Vitest loads [public test placeholders](../.env.test) so importing the chat client requires no Supabase account. One wallet integration case is opt-in. After compiling, run `CARGO_TEST_RPC=http://127.0.0.1:7545 npm run test:frontend` on macOS or Linux to include it. In PowerShell set `$env:CARGO_TEST_RPC = 'http://127.0.0.1:7545'` before the frontend command. Use only the disposable test RPC because this case creates contracts and submits transactions.

The contract suite advances local chain time. Use a separate chain for interactive demos. Stop the test chain with Ctrl+C before starting the full launcher. The build writes to `dist/`. A bundle alone has no running blockchain or API.

## Run the full application

Use a separate browser profile with the MetaMask extension, a dedicated Supabase development project and a Pinata account. The API checks configuration at startup. A working marketplace alone does not verify chat or encrypted uploads.

1. Install dependencies as above. Copy [`.env.example`](../.env.example) to `.env` in the root. On macOS or Linux use `cp .env.example .env`. In PowerShell use `Copy-Item .env.example .env`.
2. Set up the two services below. Keep the default local addresses and ports.
3. Run `npm run dev:all`. The equivalent wrappers are `bash start.sh` and `.\start.cmd`.

### Supabase

Use a development project that supports legacy HS256 JWT signing. Express signs wallet sessions using the same secret that Supabase uses to verify them. A project configured exclusively for asymmetric signing cannot run this integration unchanged.

Run [the chat schema](../scripts/apply-chat-schema.sql) and then [the proof key schema](../scripts/apply-proof-key-schema.sql) in that project's SQL editor. The first creates conversations, messages, access policies and Realtime publication entries. The second creates the server-only proof key table. Keep row-level security enabled. Neither file imports account data. No photo storage bucket is needed.

On a **fresh, dedicated development project**, apply these grants after both schemas. The policies restrict which rows a wallet can read. The grants give each database role the table access it needs. On a shared project, review existing permissions first because the first statement resets grants on these three tables.

```sql
BEGIN;
REVOKE ALL ON public.conversations, public.messages, public.proof_keys
  FROM anon, authenticated, service_role;
GRANT SELECT ON public.conversations, public.messages TO authenticated;
GRANT SELECT, INSERT, UPDATE ON public.conversations, public.proof_keys TO service_role;
GRANT SELECT, INSERT ON public.messages TO service_role;
COMMIT;
```

The browser reads participant chat through the authenticated role. Express writes messages, updates the conversation timestamp through a trigger and stores wrapped proof keys. If the API reports a database error, check these grants and confirm that both chat tables belong to the `supabase_realtime` publication.

| Variable | Value |
| --- | --- |
| `VITE_SUPABASE_URL` and `SUPABASE_URL` | The same project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Browser publishable key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server service-role key |
| `SUPABASE_JWT_SECRET` | Project's legacy JWT secret, at least 32 characters |

### Pinata and proof keys

Set `PINATA_JWT` to a server token with public file write permission. Set `PINATA_GATEWAY_HOST` to your gateway hostname without a path. Set `VITE_IPFS_GATEWAY_URLS` to a comma-separated list of HTTPS gateway origins with your gateway first.

Generate a random master key once in a private terminal.

```sh
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

Save the result as `IPFS_MASTER_KEY` in `.env`. Changing it without migrating the wrapped keys makes earlier proofs unreadable. Keep all server credentials out of `VITE_*` variables. See [security and privacy](../SECURITY.md).

The optional `npm run smoke:ipfs` command uploads encrypted test data to Pinata when credentials are present. It is outside the local test suite.

### Start and inspect the demo

The launcher starts Ganache on `127.0.0.1:7545`, compiles the contracts, runs a reset migration, seeds the new deployment and starts Express and Vite. **Each launch creates a new deployment.** The local chain database remains in `ganache-data/`. Set `CARGOCHAIN_SEED_DEMO=false` to skip sample records.

- Check [API health](http://127.0.0.1:3000/api/health) for status `ok`, chain ID `1337` and the deployed contract addresses. This checks configuration and server startup only.
- Open [CargoChain](http://127.0.0.1:5174). Add a MetaMask network with RPC URL `http://127.0.0.1:7545`, chain ID `1337` and symbol ETH.
- In a test-only wallet, import the Ganache account at index 1 for Demo Shipper or index 2 for SwiftLine Carrier. Index 3 owns the remaining marketplace listings. Never transfer real assets to these accounts.
- Connect as Demo Shipper. Under **My Shipments**, inspect a proposal, a completed delivery and two shipments awaiting proof review. The seed uses [a local SVG](../public/mock-proof.svg) for proof. A newly submitted image exercises the separate encrypted upload path and must be at most 2 MiB.

If the UI reports missing contracts, check that Ganache is running and that the migration completed before Vite started. On a manually started local chain, run `npm run compile` and `npm run migrate` before starting `npm run server` and `npm run dev` in separate terminals. The migration command resets and seeds the deployment. Avoid running two launchers on the same ports.
