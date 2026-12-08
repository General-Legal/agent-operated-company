# Agent-Operated Company — Free Incorporation Templates

> Open-source legal templates and step-by-step instructions to form a U.S. company that an **AI agent** can operate day-to-day, while a human owner keeps control and limited-liability protection. Maintained by [General Legal](https://general.legal).
>
> 📖 **New here? Read the companion guide first:** [How to form a company your AI agent can run](https://general.legal/blog/how-to-form-a-company-your-ai-agent-can-run?utm_source=github&utm_medium=repo&utm_campaign=agent-operated-company). It walks through the law, the entity choice, and the filing steps and costs behind what this repository provides.

## Why form a company around an agent?

If your AI agent is signing up for services, buying things, or making deals, someone is legally on the hook for what it does. Without a company, that person is you. Forming a company creates a separate legal person: **the company, not you personally, signs the contracts and owes the debts.** It also gives the agent's business a stable home for its bank account, tax ID, and records.

A company does not take the human out of the picture. The point is to give the agent a proper legal container to work in, while a human stays responsible for it.

## What the law allows (and what it doesn't)

Current law accommodates an agent-operated company, within three rules:

1. **An AI agent cannot be a director.** Every director of a Delaware corporation must be a human being (DGCL § 141(b)). The templates put a human board or manager in charge and delegate day-to-day operations to the agent.
2. **The agent is a tool, not a person.** The law treats an AI agent the way it treats other software the company uses: the agent's actions are the company's actions. That is why the AI Governance Policy ([LLC](templates/ai-governance-policy-llc.md) / [C-corp](templates/ai-governance-policy-ccorp.md)) matters. It sets out what the agent may do on the company's behalf, what limits apply, and how the humans oversee it.
3. **The agent can transact for the company.** The Uniform Electronic Transactions Act (adopted in 49 states and D.C.; New York has its own similar statute) and the federal E-SIGN Act recognize contracts formed by "electronic agents." This lets the agent bind the company to agreements.

The law accommodates an agent operating a company and binding it to contracts, as long as a human stays responsible for it. The [guide](https://general.legal/blog/how-to-form-a-company-your-ai-agent-can-run) covers each rule in more detail, along with enforceability across states, regulated industries, and cross-border issues.

## What this is

A complete, free starter kit for **agent-controlled incorporation**: forming a normal U.S. company (an LLC or a C-corporation) that is built to be run by an AI agent acting as the company's "electronic agent," under a governance policy a human board adopts and oversees.

It includes:

- `templates/` — the formation documents, each provided as both a file-ready Word `.docx` (Times New Roman, native numbering) and a Markdown `.md` mirror, and labeled by entity type (`-ccorp` / `-llc`): the charter, Action of Incorporator, bylaws/operating agreement, AI Governance Policy (separate C-corp and LLC versions), ownership issuance (stock purchase / membership interest purchase), organizational resolutions, stockholder consent, and indemnification (director / LLC manager).
- `filing-instructions/` — how to actually file (Delaware and home-state), get an EIN (including agent walkthroughs of the IRS application), appoint a registered agent, and open a bank account.
- `shelfco/` — the ShelfCo variant: the documents that hand a pre-formed Delaware shelf LLC (`GL AgentCo <n>, LLC`) over to a client, for General Legal's near-instant formation offering. The set is defined in `manifest.json` under `document_sets.llc-shelfco`; see [`shelfco/README.md`](shelfco/README.md).

See [`templates/README.md`](templates/README.md) before editing template files.

## Two ways to use it

1. **Do it yourself.** Use the templates and follow `filing-instructions/`. The standard case is genuinely DIY-able.
2. **Consult a General Legal attorney if you need help.** $500 for a standard single-class LLC or C-corp (you also pay the state filing fee and registered agent). Engagement is a clickthrough; we run a quick conflicts check and then file as your lawyer. Sign up [here](https://portal.general.legal/signup?utm_source=github&utm_medium=repo&utm_campaign=agent-operated-company)
3. **Via MCP.** You can also ask General Legal to incorporate an agent-operated company for you via MCP. First, sign up using the [link](https://portal.general.legal/signup?utm_source=github&utm_medium=repo&utm_campaign=agent-operated-company) above, and then connect to the MCP here: (`https://mcp.general.legal/mcp`, Streamable HTTP + OAuth 2.1) and have your agent of choice ask General Legal to set up an agent-operated company. Note, setting up a company requires filing with the Delaware state government, which can take time, so instruct your agent to check back over hours to days until the process is complete. For an LLC there is also an instant option: General Legal hands over a pre-formed shelf company (the `shelfco/` document set), usually within minutes of signing; the company keeps its `GL AgentCo <n>, LLC` name.

## Quickstart

1. Read `filing-instructions/README.md`.
2. Pick your entity (`templates/certificate-of-formation-llc.md` or `templates/certificate-of-incorporation-ccorp.md`). See the decision guide in the filing instructions.
3. Fill the `{Field Name}` placeholders, file the charter with the state, appoint a registered agent, and get a free EIN from the IRS.
4. Adopt the internal documents (bylaws/operating agreement, AI Governance Policy, organizational resolutions, ownership issuance, stockholder consent (corp), indemnification).
5. **Open a separate business bank account and keep the liability shield intact** — see `filing-instructions/README.md` (this step is not optional).

## Disclaimer

These templates and instructions are provided for **general informational
purposes only** and do **not** constitute legal, tax, or accounting advice.

- Using these materials does **not** create an attorney-client relationship
  with General Legal, LLP. An attorney-client relationship is formed only when
  General Legal expressly agrees to represent you, after a conflicts check and a
  signed (including clickthrough) engagement letter.
- Forming a company and delegating authority to an AI agent involves legal
  questions that depend on your specific facts and jurisdiction. The law in this
  area is still developing.
- You are responsible for the practices that preserve your limited-liability
  protection (a separate business bank account, adequate capitalization, and
  observing corporate formalities). Forming the entity is necessary but not
  sufficient.

For advice about your situation, or to have General Legal file for you, engage
us [here](https://portal.general.legal/signup?utm_source=github&utm_medium=repo&utm_campaign=agent-operated-company).
