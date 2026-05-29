# Odrium RPC API

The `odrium rpc` command runs a JSON-RPC 2.0 server over an unlocked wallet. It's
the building block for a server-side wallet, a payment gateway, or a self-hosted
exchange: derive a deposit address per user, watch for incoming deposits, and pay
out withdrawals — all from your own backend, over a local socket.

This document is the complete API reference. For the CLI itself, see the
[README](README.md).

## Contents

- [Starting the server](#starting-the-server)
- [Security model](#security-model)
- [Transport & envelope](#transport--envelope)
- [Conventions](#conventions)
- [Method reference](#method-reference)
  - [Read methods](#read-methods)
  - [Write methods](#write-methods)
- [Error codes](#error-codes)
- [Building an exchange](#building-an-exchange)
- [Client snippets](#client-snippets)

---

## Starting the server

```sh
# read-only, bound to 127.0.0.1, token auto-generated and printed
ODRIUM_PASSWORD=… odrium rpc --port 17800

# enable fund movement + address creation, with your own token
ODRIUM_PASSWORD=… odrium rpc --allow-write --token "$(openssl rand -hex 32)"
```

On startup the server prints its address, token, and mode:

```
odrium rpc — wallet 0e4b5a39-1bc7-48fb-b756-885f7b24c1fe
listening on http://127.0.0.1:17800
auth:   Authorization: Bearer secret-token-123
writes: ENABLED (sends + address creation allowed)
docs:   GET http://127.0.0.1:17800/  (method list)
press Ctrl-C to stop
```

| Flag | Default | Description |
|---|---|---|
| `--host <ip>` | `127.0.0.1` | bind address; non-loopback requires `--allow-remote` |
| `--port <n>` | `17800` | TCP port (`0` = pick a free port) |
| `--token <s>` | generated | bearer token clients must present |
| `--allow-write` | off | enable methods that move funds or mutate the vault |
| `--allow-remote` | off | permit binding a non-loopback host |
| `--wallet <id>` | active | which wallet to unlock |

The password is resolved from `--password`, then `ODRIUM_PASSWORD`, then an
interactive prompt. Enable logs with `RUST_LOG=info odrium rpc …`.

---

## Security model

- **Loopback by default.** The server binds `127.0.0.1`. Run your backend on the
  same host. To expose it, pass `--allow-remote` **and** put TLS (nginx / Caddy)
  in front, plus a firewall — do not rely on the token alone.
- **Bearer auth.** Every request must carry `Authorization: Bearer <token>`.
  A missing/incorrect token returns HTTP `401`.
- **Write gate.** Read methods are always available. Methods that **move funds or
  mutate the vault** (`address.new`, `tx.send`, `tx.sendToken`, `swap.create`)
  are refused unless the server was started with `--allow-write`.
- **Hot/cold split.** The daemon holds keys in memory. Keep only a hot working
  balance on the server; hold reserves in a separate cold wallet.

---

## Transport & envelope

- **Endpoint:** `POST /` with a JSON-RPC 2.0 body.
- **Content type:** `application/json`.
- **Batching:** send a JSON array of request objects to get an array of
  responses back.
- **Discovery:** `GET /` returns the method list (no token required).

Request:

```http
POST / HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{ "jsonrpc": "2.0", "id": 1, "method": "<method>", "params": { … } }
```

Success response:

```json
{ "jsonrpc": "2.0", "id": 1, "result": … }
```

Error response:

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32002, "message": "method requires --allow-write" } }
```

The examples below assume:

```sh
URL=http://127.0.0.1:17800
H="Authorization: Bearer secret-token-123"
J="Content-Type: application/json"
```

---

## Conventions

- **Amounts are base units** — decimal strings in each chain's smallest unit
  (satoshi, wei, lamport, …). Convert to human units client-side using the asset
  `decimals`.
- **`from_index`** selects which of your derived addresses signs/sends — the
  derivation index from `addresses.list`.
- **`chain` ids:** `btc`, `ltc`, `eth`, `bsc`, `arb`, `trx`, `sol`, `ton`,
  `xmr`, `zec`, `xrp`.
- **`tx.direction`** is one of `in`, `out`, `selftransfer`.

---

## Method reference

### Read methods

#### `status`

Health and current wallet.

```sh
curl -s -X POST $URL -H "$H" -H "$J" \
  -d '{"jsonrpc":"2.0","id":1,"method":"status"}'
```
```json
{ "jsonrpc": "2.0", "id": 1, "result": {
  "unlocked": true,
  "wallet_id": "0e4b5a39-1bc7-48fb-b756-885f7b24c1fe",
  "address_count": 2,
  "allow_write": true
}}
```

#### `rpc.discover`

List available method names.

```json
// → result
["rpc.discover","status","wallets.list","addresses.list","address.new",
 "tokens.list","balance.native","balance.tokens","balances.bulk",
 "balances.cached","tx.list","tx.refresh","fee.estimate","prices.get",
 "swap.assets","swap.quotes","swap.list","swap.refresh","rpc_config.get",
 "tx.send","tx.sendToken","swap.create"]
```

#### `wallets.list`

```json
// request
{"jsonrpc":"2.0","id":1,"method":"wallets.list"}
// result
[ { "id": "0e4b5a39-…", "name": "main", "active": true } ]
```

#### `addresses.list`

All tracked addresses of the unlocked wallet.

```json
// result
[
  { "chain":"btc","index":0,"derivation_path":"m/84'/0'/0'/0/0",
    "address":"bc1qsukx7ehzujgnal8tep8clmdvlpygxvweequfw8","label":"user-42","source":"master" },
  { "chain":"eth","index":0,"derivation_path":"m/44'/60'/0'/0/0",
    "address":"0x816A6012F4aAc630d80A1cD19EF67e57E2Ab4d86","label":null,"source":"master" }
]
```

#### `tokens.list`

Known tokens, optionally for one chain.

| param | type | required |
|---|---|---|
| `chain` | string | no |

```json
// request
{"jsonrpc":"2.0","id":1,"method":"tokens.list","params":{"chain":"eth"}}
// result
[ { "chain":"eth","symbol":"USDT","name":"Tether USD",
    "contract":"0xdAC17F958D2ee523a2206206994597C13D831ec7","decimals":6,"color":"#26A17B" } ]
```

#### `balance.native`

| param | type | required |
|---|---|---|
| `chain` | string | yes |
| `address` | string | yes |

```sh
curl -s -X POST $URL -H "$H" -H "$J" \
  -d '{"jsonrpc":"2.0","id":1,"method":"balance.native","params":{"chain":"btc","address":"1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa"}}'
```
```json
{ "jsonrpc":"2.0","id":1,"result": {
  "chain":"btc","address":"1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
  "raw":"5720048500","decimals":8,"ticker":"BTC"
}}
```

#### `balance.tokens`

All known token balances for an address.

| param | type | required |
|---|---|---|
| `chain` | string | yes |
| `address` | string | yes |

```json
// result
[ { "chain":"eth","address":"0x816A…","symbol":"USDT","name":"Tether USD",
    "contract":"0xdAC17…","decimals":6,"raw":"125000000" } ]
```

#### `balances.bulk`

Fetch many balances in one call; results are written to the cache.

| param | type | required |
|---|---|---|
| `queries` | array of `{chain, address, contract?}` | yes |

```json
// request
{"jsonrpc":"2.0","id":1,"method":"balances.bulk","params":{"queries":[
  {"chain":"btc","address":"bc1q…"},
  {"chain":"eth","address":"0x816A…","contract":"0xdAC17…"}
]}}
// result
[
  { "chain":"btc","address":"bc1q…","contract":null,"raw":"150000","ok":true },
  { "chain":"eth","address":"0x816A…","contract":"0xdAC17…","raw":"125000000","ok":true }
]
```

`ok:false` means that query failed (network/endpoint); `raw` is unreliable then.

#### `balances.cached`

Last cached balances for the wallet (no network call).

```json
// result
[ { "wallet_id":"0e4b…","chain":"btc","address":"bc1q…",
    "contract":null,"raw":"150000","fetched_at":1748500000 } ]
```

#### `tx.list`

Transaction history from the local cache.

| param | type | required | default |
|---|---|---|---|
| `chain` | string | no | all |
| `limit` | number | no | 200 (max 1000) |

```json
// result
[ { "wallet_id":"0e4b…","chain":"btc","address":"bc1q…","txid":"a1b2…",
    "contract":null,"direction":"in","amount":"150000","counterparty":"bc1qother…",
    "ts":1748500000,"block":840000,"confirmed":true,"note":null } ]
```

#### `fee.estimate`

Size a transfer's network fee without broadcasting.

| param | type | required |
|---|---|---|
| `chain` | string | yes |
| `is_token` | bool | no |
| `to` | string | no |
| `amount` | string (base units) | no |
| `contract` | string | no |
| `from` | string | no |

```json
// request
{"jsonrpc":"2.0","id":1,"method":"fee.estimate","params":{"chain":"btc","to":"bc1q…","amount":"250000"}}
// result
{ "chain":"btc","raw":"1230","decimals":8,"ticker":"BTC","kind":"native" }
```

#### `prices.get`

USD prices. `live:true` fetches and caches; `live:false` reads from cache.

| param | type | required | default |
|---|---|---|---|
| `symbols` | array of string | yes | |
| `live` | bool | no | true |

```json
// request
{"jsonrpc":"2.0","id":1,"method":"prices.get","params":{"symbols":["BTC","ETH"],"live":true}}
// result
{ "btc": 67450.12, "eth": 3210.55 }
```

#### `swap.assets`

Assets supported for cross-chain swaps.

```json
// result (excerpt)
[ { "asset":"BTC","chain":"btc","network":"BTC","kind":"native","providers":["…"] } ]
```

#### `swap.quotes`

Quote a swap. Pass `network` values verbatim from `swap.assets`.

| param | type | required |
|---|---|---|
| `from_asset`, `from_network` | string | yes |
| `to_asset`, `to_network` | string | yes |
| `amount` | string (human units) | yes |
| `rate_type` | string | no |

```json
// request
{"jsonrpc":"2.0","id":1,"method":"swap.quotes","params":{
  "from_asset":"BTC","from_network":"BTC","to_asset":"ETH","to_network":"ETH","amount":"0.05"}}
// result — array of offers (provider fields are PascalCase)
[ { "ID":"offer_abc","ProviderCode":"xyz","FromAsset":"BTC","ToAsset":"ETH",
    "FromAmount":0.05,"ToAmount":1.02,"Price":20.4,"EstimatedMins":15 } ]
```

#### `swap.list` / `swap.refresh`

```json
// swap.list — recent swaps for the wallet
{"jsonrpc":"2.0","id":1,"method":"swap.list"}
// swap.refresh — refresh one order's status from the provider
{"jsonrpc":"2.0","id":1,"method":"swap.refresh","params":{"swap_id":"ord_123"}}
```

#### `rpc_config.get`

Returns the wallet's current chain RPC endpoint configuration.

---

### Write methods

> Require the server to be started with `--allow-write`. Otherwise they return
> error `-32002`.

#### `address.new`

Derive and persist a fresh address — one per user / invoice for deposits.

| param | type | required | notes |
|---|---|---|---|
| `chain` | string | yes | |
| `label` | string | no | tag it with your user/order id |
| `index` | number | no | force a derivation index |
| `private` | bool | no | ZEC only — shielded unified address |

```sh
curl -s -X POST $URL -H "$H" -H "$J" \
  -d '{"jsonrpc":"2.0","id":1,"method":"address.new","params":{"chain":"btc","label":"user-42"}}'
```
```json
{ "jsonrpc":"2.0","id":1,"result": {
  "chain":"btc","index":0,"derivation_path":"m/84'/0'/0'/0/0",
  "address":"bc1qsukx7ehzujgnal8tep8clmdvlpygxvweequfw8","label":"user-42","source":"master"
}}
```

#### `tx.refresh`

Pull on-chain history, persist it to the cache, and **return the fetched
records** — poll this to detect incoming deposits.

| param | type | required | notes |
|---|---|---|---|
| `chain` | string | no | restrict to one chain |
| `address` | string | no | restrict to one address (with `chain`) |

```sh
curl -s -X POST $URL -H "$H" -H "$J" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tx.refresh","params":{"chain":"btc"}}'
```
```json
{ "jsonrpc":"2.0","id":1,"result": [
  { "wallet_id":"0e4b…","chain":"btc","address":"bc1qsukx7…","txid":"f9e8…",
    "contract":null,"direction":"in","amount":"250000","counterparty":null,
    "ts":1748590000,"block":840123,"confirmed":true,"note":null }
]}
```

> Credit deposits only when `confirmed` is true and the confirmation depth meets
> your threshold; dedupe by `txid`.

#### `tx.send`

Native-asset transfer (a withdrawal). Amount in **base units**.

| param | type | required |
|---|---|---|
| `chain` | string | yes |
| `from_index` | number | yes |
| `to` | string | yes |
| `amount` | string (base units) | yes |

```sh
curl -s -X POST $URL -H "$H" -H "$J" -d '{
  "jsonrpc":"2.0","id":1,"method":"tx.send",
  "params":{"chain":"btc","from_index":0,"to":"bc1qrecipient…","amount":"50000"}}'
```
```json
{ "jsonrpc":"2.0","id":1,"result": {
  "chain":"btc","txid":"a1b2c3…","explorer":"https://mempool.space/tx/a1b2c3…"
}}
```

#### `tx.sendToken`

ERC-20 / BEP-20 / TRC-20 / SPL transfer. Amount in the token's **base units**.

| param | type | required |
|---|---|---|
| `chain` | string | yes |
| `from_index` | number | yes |
| `contract` | string | yes |
| `to` | string | yes |
| `amount` | string (base units) | yes |

```json
// request
{"jsonrpc":"2.0","id":1,"method":"tx.sendToken","params":{
  "chain":"eth","from_index":0,
  "contract":"0xdAC17F958D2ee523a2206206994597C13D831ec7",
  "to":"0xRecipient…","amount":"100000000"}}
// result
{ "chain":"eth","txid":"0xabc…","explorer":"https://etherscan.io/tx/0xabc…" }
```

#### `swap.create`

Create a swap order with the provider and **auto-pay** it from the wallet.

| param | type | required |
|---|---|---|
| `offer_id` | string | yes |
| `to_address` | string | yes |
| `refund_address` | string | yes |
| `from_index` | number | yes |
| `from_chain` | string | yes |
| `amount_base_units` | string | yes |
| `contract` | string | no (token swaps) |
| `from_asset`, `from_network`, `to_asset`, `to_network` | string | yes |
| `amount_from_human`, `amount_to_expected_human` | string | yes |
| `provider` | string | no |

```json
// result — the stored swap record
{ "jsonrpc":"2.0","id":1,"result": {
  "wallet_id":"0e4b…","swap_id":"ord_123","provider":"xyz","status":"waiting",
  "from_asset":"BTC","from_network":"BTC","to_asset":"ETH","to_network":"ETH",
  "amount_from":"0.05","amount_to_expected":"1.02","amount_to_received":"0",
  "deposit_address":"bc1qprovider…","payout_address":"0xYourEthAddr…",
  "refund_address":"bc1qYourRefund…","from_address":"bc1qsukx7…",
  "send_tx_id":"a1b2…","receive_tx_id":"","created_at":1748590000,"updated_at":1748590000
}}
```

---

## Error codes

| code | meaning |
|---|---|
| `-32700` | parse error (malformed JSON) |
| `-32600` | invalid request (missing `method`, empty batch) |
| `-32601` | method not found |
| `-32602` | invalid params |
| `-32000` | core/network error (detail in `message`) |
| `-32001` | unauthorized (missing/invalid bearer token) — HTTP 401 |
| `-32002` | method requires `--allow-write` |
| `-32004` | object not found (e.g. unknown `swap_id`) |

Examples:

```json
{ "jsonrpc":"2.0","id":1,"error":{ "code":-32002,"message":"method requires --allow-write" } }
{ "jsonrpc":"2.0","error":{ "code":-32001,"message":"unauthorized" },"id":null }
```

---

## Building an exchange

A minimal deposit/withdrawal backend, with the daemon on `127.0.0.1` and
`--allow-write`:

**1. Run the daemon as a service** (systemd):

```ini
# /etc/systemd/system/odrium-rpc.service
[Service]
Environment=ODRIUM_PASSWORD=…          # from your secrets manager
Environment=ODRIUM_DATA_DIR=/var/lib/odrium
ExecStart=/usr/local/bin/odrium rpc --allow-write --token <token> --port 17800
Restart=on-failure
```

**2. Give each user a unique deposit address** — call `address.new`, store
`result.address` and `result.index` next to the user id in your DB.

**3. Detect deposits** — poll `tx.refresh` on a timer. For each returned record
where `direction == "in"` and `confirmed == true`, credit `amount`. Dedupe by
`txid`; enforce a confirmation-depth threshold using `block` vs the current tip.

**4. Process withdrawals** — `fee.estimate` to size the fee, then `tx.send` /
`tx.sendToken`. Persist `result.txid` and track it to confirmation.

**5. (Optional) Cross-chain swaps** — `swap.quotes` → `swap.create` → poll
`swap.refresh` until the order completes.

**Operational notes**

- **Idempotency:** keep a processed-`txid` table; `tx.refresh` may return the same
  transaction again.
- **Confirmations:** never credit on first sight — require a per-chain depth.
- **Hot/cold:** keep only the working balance on the server; store reserves cold.
- **Backups:** back up `wallets/` and `wallets.json`. Addresses are deterministic
  from the seed, but labels/indices live in the vault file.
- **Throughput:** `address.new` re-seals the vault (Argon2id) on each call —
  fine for normal use; pre-generate a pool of addresses under heavy load.

---

## Client snippets

**Node.js**

```js
const TOKEN = process.env.ODRIUM_TOKEN;

async function rpc(method, params = {}) {
  const res = await fetch("http://127.0.0.1:17800", {
    method: "POST",
    headers: {
      "content-type": "application/json",
      authorization: `Bearer ${TOKEN}`,
    },
    body: JSON.stringify({ jsonrpc: "2.0", id: 1, method, params }),
  });
  const { result, error } = await res.json();
  if (error) throw new Error(`${error.code}: ${error.message}`);
  return result;
}

const addr = await rpc("address.new", { chain: "btc", label: "user-42" });
console.log(addr.address);
```

**Python**

```python
import os, requests

TOKEN = os.environ["ODRIUM_TOKEN"]

def rpc(method, params=None):
    r = requests.post(
        "http://127.0.0.1:17800",
        headers={"Authorization": f"Bearer {TOKEN}"},
        json={"jsonrpc": "2.0", "id": 1, "method": method, "params": params or {}},
    )
    body = r.json()
    if "error" in body:
        raise RuntimeError(f'{body["error"]["code"]}: {body["error"]["message"]}')
    return body["result"]

print(rpc("balance.native", {"chain": "btc", "address": "bc1q…"}))
```
