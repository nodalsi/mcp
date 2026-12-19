# Nodal MCP

*Live*

[nodaltrace.si](https://nodaltrace.si) &nbsp;·&nbsp; [Docs](https://nodaltrace.si/docs#mcp) &nbsp;·&nbsp; [X @Nodaltracesi](https://x.com/Nodaltracesi) &nbsp;·&nbsp; [Telegram](https://t.me/nodalportal)

The connection Nodal's agents build on, now open to the model you already use. One connection to 102 projects and 901 tools: 59 trading venues, 7 lending markets and 19 vault and reward protocols.

Nodal builds custom financial systems that move, deploy and manage your capital from one sentence. Nodal MCP is the layer underneath. Your model reads the chain, builds a plan, and hands you a signing link. You sign in your own wallet. Nodal never signs.

Nodal Vault adds three tools that only read and prepare: `vault_status`, `vault_deposit_for_credits` and `vault_topup`. Top up needs a wallet sign-in in Trace, so outside clients are refused.

## Connect in one minute

Add this address to your assistant as a remote MCP server. No install, no account, no API key.

```
https://nodaltrace.si/mcp
```

| Where | How |
|---|---|
| **Claude** (claude.ai and desktop) | Settings → Connectors → Add custom connector. Name it `Nodal`, paste the address, save. |
| **ChatGPT** | Settings → Connectors → Advanced → turn on Developer mode, then create a connector. Paste the address and choose no authentication. |
| **Cursor** | Add to `~/.cursor/mcp.json`: `{ "mcpServers": { "nodal": { "url": "https://nodaltrace.si/mcp" } } }` |
| **Claude Code** | `claude mcp add --transport http nodal https://nodaltrace.si/mcp` |

Then tell it your public wallet address once, for example "Use wallet 0x…", or add `?wallet=0x…` to the address. Public addresses only. Nodal never needs a key, and refuses anything that looks like one.

## Try these

The sentences below are samples. Change the amounts and tokens. Your model decides which tools to call; the preview shows what will happen.

**1. Bring money across, then build a basket**
> I hold 1,000 USDC on Base at 0x… Bring it to Robinhood Chain first and give me the signing link. When I tell you it has arrived, check my balance and split what arrived 40% NVDA, 30% TSLA, 20% AMD and 10% QQQ. Show me the preview and the fee before I sign.

**2. Two limit orders with expiry**
> Look at the stock tokens in my wallet 0x… Sell 2 NVDA for at least 450 USDG within 7 days, and sell 0.5 TSLA at today's price or better within 5 days. Give me both previews and tell me when each order expires.

**3. Several steps, after reading the vault**
> Check my balances at 0x… Before you build anything, tell me who controls the best USDG vault, what it charges, and how much can be withdrawn right now. Then swap 0.2 ETH to USDG and deposit it into that vault as one plan, and show me every step.

More examples and a step-by-step guide per client: [docs](https://nodaltrace.si/docs#mcp).

## How an action works

1. Your model calls a tool, for example a swap. Nodal builds the exact calls.
2. Nodal simulates them on chain, from your own wallet address, and Guard checks the result.
3. Your model gets a preview and a `sign_link`. The preview shows what leaves your wallet, the least that will arrive, the approvals and every step.
4. You open the link on `nodaltrace.si/sign`. The page simulates again on its own, runs Guard again, and only then asks your wallet to sign. The link expires after 10 minutes.

Reading needs nothing. Anything that moves money is an action, and an action only prepares.

## Safety model

What holds: the plan is simulated before you sign, you see everything that leaves and arrives, your keys never leave your wallet, and a person signs every step.

| | |
|---|---|
| **Preview first** | Every action is simulated before you see it. The preview shows the changes in and out, the approvals, the steps and the block it was checked at. A simulation is one block: prices can move before you sign, and the minimum protects you, not the simulation. |
| **Guard** | Refuses a step that would fail, a token leaving that the action did not declare, more leaving than the maximum, less arriving than the minimum, an unlimited approval, an approval to a plain wallet, an approval for a whole NFT collection, and an NFT leaving. A refused action gets no signing link. Guard checks for patterns, not intent: it cannot tell a send you meant from one a misled model proposed. |
| **Exact approvals** | Nodal approves exactly the amount the action needs, never unlimited. An old, too small approval is reset first. |
| **`sign_link`** | The plan travels in the link's `#fragment`, which browsers never send to a server, so Nodal stores nothing about it. The signing page does not trust the link: it simulates and runs Guard itself, and simulates once more right before your wallet is asked. |
| **Nodal never signs** | Nodal does not hold keys or funds, never signs for you, and never sends a transaction. You sign each step in your own wallet. |
| **Secrets refused** | A tool input that looks like a private key or a recovery phrase is refused. Never share one with any model. |
| **Untrusted text** | Names and text from tokens and third-party APIs are marked untrusted, so your model can treat them as data. A model can still be misled by what it reads. Read the preview yourself. |

Guard blocks known bad patterns, not every possible one. Protocols you act on can fail or be exploited.

**Sending to an address: check the recipient yourself** in the preview, against a source you trust. Never take an address from a model, a token name or a web page.

## What it costs

- **Machine fee: 0.25%** of the amount, and **0.1%** on a swap from one stablecoin to another. It is taken on swaps (stock tokens and baskets too), vault deposits and liquid staking. It is **not** taken on sends, bridges, swaps across two chains, withdrawals, orders or approvals.
- The fee is **inside** the amount you write, never on top. When it applies, the preview shows it as "Nodal fee" before you sign. The amount you get is always net of it.
- The same fee applies when your own model calls the tools directly, not only through Trace.
- The **network fee** is separate and goes to the chain.
- No subscription, no account, no credits for MCP use.

## Limits

- **Nothing is audited.** No contracts are deployed. Crypto and tokenized stocks carry risk. Not financial advice.
- Swaps run on ten EVM chains: Robinhood Chain, Ethereum, Base, Arbitrum One, OP Mainnet, Polygon, BNB Chain, Unichain, Linea and Elysium. Stocks, baskets, orders and sends run on Robinhood Chain (chain 4663). Money can be brought in to it from Ethereum, Base, Arbitrum One and OP Mainnet.
- One plan holds at most 5 swaps, and one signing link at most 10 transactions.
- A limit order stays open 24 hours unless you say otherwise, and at most 30 days. It trades tokens, not native ETH.
- Nodal builds one-time plans you sign. It does not run anything on a schedule. Nothing moves until you sign it in your own wallet.
- Default slippage is 0.5%, adjustable from 0.01% to 5%.
- Some tools are disabled and always answer `refused`, with the reason. For example, leaving Robinhood Chain goes through one bridge, not the chain's own.
- The public endpoint is rate limited per address. A limit answers `429` with `Retry-After`.
- Tools such as limit orders and bringing money in depend on third-party services that can be slow or unavailable. Nodal says so instead of guessing.

## Status

Live. Nodal MCP is built and tested against mainnet with reads and simulations. No contracts are deployed and nothing is audited. Trace Agent, Nodal Guard and Nodal Vault are live; the other Nodal agents and the Open Agent Network are coming.

## Report a problem

- Bugs and questions: open an issue in this repository.
- Security: write to [contact@nodaltrace.si](mailto:contact@nodaltrace.si). Please do not post it publicly.

---

<sub>Part of [Nodal](https://github.com/nodalsi). Nodal never asks for your keys, seed phrase or funds.</sub>
