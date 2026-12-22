# Mercana — People Data API for AI agents

Look up a US or Canadian phone number, enrich a contact with professional and social profiles, or search your own customer records. Mercana works with Claude Code, Codex, and other clients that support remote MCP servers.

**You can start with one phone number.** You don’t need to import a customer list. On the standard self-serve plan, adding a card starts a trial of **25 free enrichments**, then **$0.10 per enrichment**. [Check pricing and billing](https://docs.mercana.so/api/pricing).

## Run your first phone lookup

### 1. Connect your agent

Choose your client and run its commands in a terminal. Already connected? Skip to step 2.

**Claude Code**

```sh
claude mcp add --transport http mercana https://api.mercana.so/apps-mcp
```

Open Claude Code, enter `/mcp`, select Mercana, and authenticate in your browser.

**Codex**

```sh
codex mcp add mercana --url https://api.mercana.so/apps-mcp
codex mcp login mercana
```

**Other MCP clients** can connect to `https://api.mercana.so/apps-mcp` using Streamable HTTP and OAuth. [See the MCP setup guide](https://docs.mercana.so/api/mcp).

### 2. Sign in or create an account

Follow the browser prompts to sign in or sign up. Return to your agent and ask:

> Call Mercana’s whoami to confirm my workspace. If I still need to activate an account, check get_signup_status and walk me through setup. Stop before running any enrichment.

If you’re new, your agent can guide you through confirming your company and reviewing the agreements when the signup tools are available. Enter payment details only on the secure Stripe checkout page. Return to your agent and ask it to confirm activation. If signup is unavailable, [follow the API quickstart to request access](https://docs.mercana.so/api/quickstart).

If you already have an active workspace, confirm its name and continue. If the name is wrong, reconnect with the correct account before sharing data.

### 3. Ask for one lookup

Select a record you’re authorized to research in your agent’s workspace. Replace the bracketed reference with the location of that record.

> Use Mercana to look up the phone number in [selected contact]. Tell me the cost and wait for my approval. Then run enrich_phone once. Report whether the identity resolved, whether the LinkedIn profile is verified, and what you can say about the employer.

A phone lookup uses one credit. A resolved identity can still have an unverified profile. If the result says `candidate`, leave the employer unconfirmed. If you receive a job ID, check that job for updates instead of submitting the number again.

## What else can my agent do?

| Goal | Tool | Starting point |
| --- | --- | --- |
| Research a contact in depth | `enrich_customer` | [Phone or qualifying address](https://docs.mercana.so/api/sending-people) |
| Find existing customers | `search_customers` | A connected workspace with searchable records |
| Resume a pending enrichment | `get_enrichment_job` | The original job ID |

Tool availability depends on your connection and permissions. Keep API keys, card details, and customer data out of public issues.

## Install the Mercana skill

The optional skill teaches your agent how to choose tools, check costs, and interpret matches. MCP provides the live connection. With Node.js installed, run this from your project directory, select your client, and start a new session.

```sh
npx skills@1.12.1 add mercana-ai/agent-skills --skill mercana
```

## Try it without an account

Open the [four fictional results](skills/mercana/examples/phone.json) or ask your agent after installing the skill:

> Use the Mercana skill offline. Compare the candidate and verified examples. Which one supports reporting an employer? Use only the local examples.

Only the verified example supports saying the matched profile lists Example Studio. This exercise needs no card and uses no credits.

[API documentation](https://docs.mercana.so/api/introduction) · [Phone lookup reference](https://docs.mercana.so/api/reference/enrich-phone) · [Privacy](https://www.mercana.so/privacy-policy) · [Terms](https://www.mercana.so/terms-of-service)
