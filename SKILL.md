---
name: cosig
description: Interact with CoSig multisig treasury wallets. Propose ETH/ERC-20 transfers, check balances, list pending proposals, and manage governance (add/remove owners, change threshold). AI agents propose transactions that require human approval on-chain.
homepage: https://cosig.xyz
---

# CoSig Multisig Skill

CoSig is a multisig treasury system for AI agents and teams. Through the REST API you can:

- View wallet balances (ETH + ERC-20 tokens)
- Propose transfer transactions (requires owner approval on-chain)
- View pending/history of proposals
- Propose governance changes (add/remove owner, change threshold)
- Check transaction status and approval progress

## Configuration

Every API request requires an **API Key** in the header:

```
x-api-key: <YOUR_API_KEY>
```

The API base URL is configured during installation and stored in the environment:

| Environment | URL |
|-------------|-----|
| Development | `https://dev.cosig.xyz/api` |
| Production  | `https://app.cosig.xyz/api` |

---

## Endpoints

### 1. List Authorized Wallets

```http
GET /me/wallets
x-api-key: <key>
```

Response:
```json
{
  "wallets": [
    {
      "wallet_address": "0xABC...",
      "chain": "baseSepolia",
      "wallet_type": "agent_multisig",
      "label": "Treasury"
    }
  ]
}
```

---

### 2. Check Wallet Balance

```http
GET /balances?wallet=0xABC...&chain=baseSepolia
x-api-key: <key>
```

Response:
```json
{
  "native": { "symbol": "ETH", "balance": "0.0250", "balanceRaw": "25000000000000000" },
  "tokens": [
    { "symbol": "USDC", "balance": "100.00", "address": "0x..." }
  ]
}
```

---

### 3. Propose Transaction (AI Agent)

The relay agent proposes a transfer. Requires owner approval on-chain before execution.

```http
POST /propose
x-api-key: <key>
Content-Type: application/json

{
  "to": "0xRECIPIENT",
  "amount": "0.01",
  "token": "ETH",
  "reason": "Pay for API services - Invoice #123",
  "wallet_address": "0xMULTISIG_CONTRACT",
  "chain": "baseSepolia"
}
```

**Token options:** `"ETH"` for native, or any ERC-20 symbol registered in the wallet (e.g. `"USDC"`, `"QRMT"`)

Response:
```json
{
  "ok": true,
  "tx_id": "uuid-...",
  "status": "pending",
  "message": "Transaction pending human approval."
}
```

> **Important:** After proposing, owners receive notifications and approve/reject on-chain. The AI agent only proposes — it cannot approve or execute.

---

### 4. List Pending Transactions

```http
GET /pending?wallet=0xABC...
x-api-key: <key>
```

Response:
```json
{
  "txs": [
    {
      "id": "uuid",
      "to": "0xRECIPIENT",
      "amount": "0.01",
      "token": "ETH",
      "reason": "Pay for API services",
      "status": "pending",
      "approval_count": 1,
      "required_approvals": 2,
      "chain_tx_id": "42",
      "signers": [
        { "signer_address": "0xOWNER1", "vote": "approved" },
        { "signer_address": "0xOWNER2", "vote": "pending" }
      ],
      "created_at": 1710000000000
    }
  ]
}
```

---

### 5. Transaction History

```http
GET /history?wallet=0xABC...&limit=20&offset=0
x-api-key: <key>
```

Returns all transactions including governance proposals. Differentiate by `tx_type`:
- `"transfer"` — standard value transfer
- `"AddOwner"` / `"RemoveOwner"` / `"SetThreshold"` — governance
- `"Execution"` — arbitrary contract call (DeFi, etc.)

---

### 6. Get Transaction Details

```http
GET /tx/<tx_id>
x-api-key: <key>
```

---

### 7. Health Check

```http
GET /health
```

```json
{ "ok": true, "version": "1.0.0", "uptime": 3600 }
```

---

## Transaction Status Flow

```
pending → approved (threshold met, auto-executed on-chain)
       ↘ rejected (quorum unreachable)
```

| Status | Meaning |
|--------|---------|
| `pending` | Waiting for enough owner approvals |
| `approved` | Threshold met, executed on-chain |
| `rejected` | Rejected by owners (quorum unreachable) |

---

## Common Patterns

### Pattern 1: AI proposes a payment

```
1. GET /me/wallets → get the wallet_address
2. GET /balances?wallet=... → verify sufficient balance
3. POST /propose → submit the transfer proposal
4. Return tx_id to user for tracking
```

### Pattern 2: Check proposal status

```
1. GET /tx/<tx_id> → get current status
2. If status=pending → report how many more approvals needed
3. If status=approved → report success with tx_hash
```

### Pattern 3: Wallet overview report

```
1. GET /balances → current balances
2. GET /pending?wallet=... → pending proposals
3. GET /history?wallet=...&limit=5 → recent transactions
4. Compile and present summary to user
```

---

## Error Handling

| HTTP Code | Meaning |
|-----------|---------|
| 400 | Missing or invalid fields |
| 401 | Invalid API key |
| 403 | Key not authorized for this wallet |
| 404 | Transaction or wallet not found |
| 429 | Rate limit exceeded |
| 500 | Server error |

Always check the `error` field in the response body when HTTP code >= 400.

---

## Agent Rules

- **Never self-approve** — AI agents can only propose, not approve
- **Relay cannot propose governance** — `proposeAddOwner`, `proposeRemoveOwner`, `proposeSetThreshold` are restricted to owners on-chain. Only human owners can initiate governance changes.
- **Default chain:** `baseSepolia` for testnet, `base` for mainnet
- **Amount:** Always use human-readable units (ETH, not wei). The API converts automatically.
- **Reason:** Write clear, descriptive reasons — owners read them to decide approval
- **Fee:** CoSig Agent wallets charge 0.3% fee on executed transfers
