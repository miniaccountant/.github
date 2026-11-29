<div align="center">
  <img src="https://raw.githubusercontent.com/miniaccountant/.github/main/profile/assets/mini-accountant-avatar-460.png" width="120" alt="Mini Accountant">

  <h3>Mini Accountant</h3>

  <p><strong>The books, wherever you already are</strong></p>

  <p>
    Invoices, expenses, VAT and multi-currency accounting for people who<br>
    run a business but did not sign up to run an accounting department.
  </p>

  <p>
    <a href="https://miniaccountant.app">Web app</a> ·
    <a href="https://apps.apple.com/app/id1639069480">App Store</a> ·
    <a href="https://play.google.com/store/apps/details?id=dev.dudko.mini_accountant">Google Play</a> ·
    <a href="https://api.miniaccountant.app">Developer portal</a> ·
    <a href="https://ad.miniaccountant.app">About</a>
  </p>
</div>

---

## What we're building

Small-business accounting software usually asks you to become an accountant
first. Learn the vocabulary, keep the ledger tidy, then get your invoice. Mini
Accountant inverts that: you describe what happened, and the tax, the VAT, the
currency conversion and the PDF are consequences rather than homework.

It is a full cross-platform application — iOS, Android and the browser — and it
is free to use.

## Wherever you already are

The same workspace, reached however is convenient at the time. Nothing here is a
separate product with its own subset of your data.

**The app.** iOS, Android and web, sharing one account. Invoices out as PDF,
expenses in, reports on income, tax and VAT whenever you need them.

**The assistant inside it.** Ask for an invoice, log an expense, summarise a
quarter. The manual path stays available and unchanged — the assistant is a
faster way to reach it, not the only way.

**Your own AI client, over MCP.** A hosted Model Context Protocol server at
`mcp.miniaccountant.app` connects Claude, Cursor or any MCP-compatible client to
your workspace. OAuth 2.1 with PKCE, no API keys to mint or paste, and tokens
scoped to your account and nothing else. Setup is in
[mcp-setup](https://github.com/miniaccountant/mcp-setup).

**Telegram.** [@ai_mini_accountant_bot](https://t.me/ai_mini_accountant_bot) for
the records you would otherwise lose between the taxi and the office.

**Your own code.** The [developer portal](https://api.miniaccountant.app)
documents the API, and analytics can be driven through Google Looker and
BigQuery when the built-in reports run out.

## What it handles

**Tax and VAT are computed, not typed.** Simple and progressive systems, VAT,
and expenses folded into the same calculation. A number you type by hand is a
number that goes stale.

**Currency conversion has three honest answers.** Automatic rates from a
central bank or the market, a rate you enter yourself, or rates from a server
you run. Businesses that care about the
exact rate on the exact day care enough to control where it comes from.

**Invoices leave as files.** Issue an invoice and its PDF is kept as you sent
it; receipts, contracts and scans sit beside the invoice or expense they belong
to, and a whole period downloads as one ZIP. Your records should outlive your
subscription to anything, including this.

**The whole app speaks your language.** English, Français, Deutsch, Español,
日本語 and more — the interface and the documents both.

## Repositories

| | Contents |
|---|---|
| **[mcp-setup](https://github.com/miniaccountant/mcp-setup)** | Connecting Claude, Cursor and other MCP clients to the hosted MCP server |

That is the public surface. The applications, the backend, the portals and the
brand are separate and closed, and are not linked from here — a link to a
private repository is a 404 for everyone outside the organization, which is a
poor first thing to hand a visitor.

## Support

Questions, feature requests and problems: **support@miniaccountant.app**, or
start from the [FAQ and feature list](https://ad.miniaccountant.app). There is
also a [user guide](https://miniaccountant.app/manual).

Found something that exposes another account's data? Mail it to the same address
rather than opening a public issue.

<div align="center">
  <sub>Built by <a href="https://dudko.dev">DUDKO.DEV</a></sub>
</div>
