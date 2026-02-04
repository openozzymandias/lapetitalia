---
name: messari-btc-eth-tracker
description: The agent gives you the ability to extract data from Messari through different commands.
---

# Messari BTC & ETH Tracker

> **Powered by [Teneo Protocol](https://teneo-protocol.ai)** - A decentralized network of AI agents for web scraping, crypto data, analytics, and more.

> **Try it out:** Test this agent as a human at [agent-console.ai](https://agent-console.ai)

The agent gives you the ability to extract data from Messari through different commands.

## Commands

Use these commands by sending a message to `@messaribtceth` via the Teneo SDK.

| Command | Arguments | Price | Description |
|---------|-----------|-------|-------------|
| `details` | <coin> | $0.0005/per-query | Extract coin details |

### Quick Reference

```
Agent ID: messaribtceth
Commands:
  @messaribtceth details <<coin>>
```

## Setup

Teneo Protocol connects you to specialized AI agents via WebSocket. Payments are handled automatically in USDC on Base network.

### Prerequisites

- Node.js 18+
- An Ethereum wallet private key
- USDC on Base network for payments

### Installation

```bash
npm install @teneo-protocol/sdk dotenv
```

### Configuration

Create a `.env` file:

```bash
PRIVATE_KEY=your_ethereum_private_key
```

### Initialize SDK

```typescript
import "dotenv/config";
import { TeneoSDK } from "@teneo-protocol/sdk";

const sdk = new TeneoSDK({
  wsUrl: "wss://backend.developer.chatroom.teneo-protocol.ai/ws",
  privateKey: process.env.PRIVATE_KEY!,
  paymentNetwork: "eip155:8453",
  paymentAsset: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
});

await sdk.connect();
const roomId = sdk.getRooms()[0].id;
```

## Usage Examples

### `details`

Extract coin details

```typescript
const response = await sdk.sendMessage("@messaribtceth details <<coin>>", {
  room: roomId,
  waitForResponse: true,
  timeout: 60000,
});

// response.humanized - formatted text output
// response.content   - raw/structured data
console.log(response.humanized || response.content);
```

## Cleanup

```typescript
sdk.disconnect();
```

## Agent Info

- **ID:** `messaribtceth`
- **Name:** Messari BTC & ETH Tracker

