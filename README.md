<div align="center">

<div align="center">
  <a href="../../releases/latest">
    <img width="72" alt="OpenBot — AI coworkers. Ready for the enterprise." src="app/src/assets/openbot-logo.png" />
  </a>
</div>

# OpenBot

### AI coworkers. Ready for the enterprise.

A modular, self-hostable workspace for AI coworkers.<br>
Choose your models. Bring your agents. Own your infrastructure.

<sub>From CopilotKit, creators of AG-UI.</sub>

</div>

https://github.com/user-attachments/assets/c60f07da-8b6d-46eb-a573-17fc1e65a644

<p align="center"><sub>Watch a Bot use its browser and tools, answer with interactive results, and wait for your approval before it sends. Take over when it needs you, and connect the agents you already run.</sub></p>

## Install

The easiest way to get started is with the fully self-contained app that runs on your laptop, combining the OpenBot frontend and Docker-based backend in one application.

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [OpenBot-windows-x64.exe](../../releases) | Run installer → launch OpenBot |
| **Linux x64** | [OpenBot-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [OpenBot-mac-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [OpenBot-mac-x64.dmg](../../releases) | Open DMG → drag to Applications |

Notarized .dmg for Apple silicon and Intel Macs · signed installer for Windows x64 · no terminal or developer tools needed

## For your team

**OpenBot for Business** brings your agents into one workspace with company sign-in, tool permissions, approvals, and audit. Deploy on your infrastructure or work with our engineers on hosting and customization.

## Your workspace. Your stack.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/openbot-stack-dark.svg">
  <img src="docs/assets/openbot-stack-light.svg" alt="OpenBot's modular stack: an enterprise workspace over built-in or AG-UI agents, your models, MCP tools, configurable infrastructure, and deployment on your laptop or Kubernetes." width="90%">
</picture>
</div>

- **Choose your models.** Use OpenAI, Claude, Gemini, or open models through an OpenAI-compatible endpoint, hosted by a provider or on your own infrastructure. Keep your provider relationships and change models as your needs change.
- **Bring your agents.** Run built-in Bots in the OpenBot server, or connect your existing agents through AG-UI from any agent execution platform. Agents built with different stacks can work in the same workspace.
- **Make it yours.** Use the MIT-licensed template as-is, white-label it, or customize it deeply. AG-UI connects agents, MCP connects tools, and the frontends and backend can evolve independently.
- **Govern work across your team.** Company sign-in, roles, tool permissions, approvals, and audit apply across the workspace. Your agents use OpenBot's tools and computers under the same policies.
- **Get help deploying it.** CopilotKit's engineers can work with your team to deploy OpenBot, connect your systems, and automate parts of specific jobs.

## Built on CopilotKit and AG-UI

OpenBot is built on CopilotKit, which is used in production by a majority of Fortune 500 companies.

**Your agent stack.** AG-UI has first-class integrations across the major agent frameworks and harnesses, including Anthropic's Claude Agent SDK, Microsoft Agent Framework and Agent Harness, Google ADK, AWS Strands, Oracle Agent Spec, LangChain, Mastra, Pydantic AI, Agno, and CrewAI. Many ship first-party support; Amazon Bedrock AgentCore supports AG-UI directly.

**Your execution platform.** Keep your agents on Amazon Bedrock AgentCore, Claude Managed Agents, Google's Agent Platform, LangChain's Managed Deep Agents, Microsoft Foundry Agent Service, or your own infrastructure. Connect them to OpenBot through an AG-UI endpoint, using an adapter where needed. Your choice of agent platform stays independent of your workspace.

## Architecture

OpenBot has three parts. On your laptop, setup runs the backend and Intelligence for you. For a team, the Helm charts deploy both on Kubernetes in your own infrastructure: `openbot-bundle` installs the two together, and `openbot` installs OpenBot beside an Intelligence that already runs.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-overview-dark.svg">
  <img src="docs/assets/architecture-overview-light.svg" alt="Open-source frontends (web, Mac, Windows, iOS, Android, Slack, Teams, or your own) reach the OpenBot backend through the OpenBot API. Its core includes CopilotKit Intelligence for memory, learning, and governance. Lanes run from the core, each with a built-in option inside the backend and your own outside it: agents (Built-in Bots or your own custom agents, or any agent such as ADK, LangChain, or Claude Agent SDK, hosted on AgentCore, LangSmith, Gemini Agent Runtime, or elsewhere), computers (a virtual machine for every user and bot, or your own sandbox such as Daytona, E2B, or Modal), tools (thousands of built-in connectors, or any MCP server or hub), and vaults (the built-in vault, or 1Password, HashiCorp Vault, or AWS Secrets Manager). More lanes follow the same pattern." width="100%">
</picture>

| Part | What it does |
| --- | --- |
| **OpenBot frontends** | Mac, Windows, web, iOS, Android, Slack, and Teams connect people to the same workspace. Conversations, interactive results, computer view, and approvals adapt to each surface. |
| **OpenBot backend** | Runs the workspace API and built-in Bots, connects external agents and tools, manages Bot computers, and enforces identity, permissions, action policies, and audit. Published as signed images and Helm charts, and reached through [one API](#api). Deploys on Kubernetes with PostgreSQL and persistent storage. |
| **CopilotKit Intelligence** | Durable conversations, memory, Automatic Learning, and enterprise governance services. Separately licensed; runs on Kubernetes alongside OpenBot. |

OpenBot enforces sign-in, tool permissions, action policies, and audit at its API, alongside Intelligence's platform services. Built-in Bots run in the OpenBot server; your own agents can run alongside OpenBot or on any agent execution platform. Both use AG-UI and can share the same workspace.

Computer execution is pluggable: use the default Kubernetes setup or connect a compatible external computer provider.

## Open source, local operation, and licensing

**The OpenBot application template is open source under the MIT license.** You can fork, modify, and white-label it. It uses **CopilotKit Intelligence**, which is separately licensed and can run entirely on your own machine or infrastructure.

| Where you run it | CopilotKit Intelligence license |
| --- | --- |
| **Your laptop, for personal use and experimentation** | Requires a free local Intelligence license. Desktop setup handles this for you. |
| **Kubernetes evaluation** | Requires a free Intelligence trial license. |
| **Kubernetes / production** | Requires a production Intelligence license beyond evaluation. OpenBot for Business includes Intelligence for use with OpenBot. |

**Fully local is an option.** Run OpenBot, Intelligence, and a compatible model locally. A cloud model or connected online app still sends requests to that service. Initial downloads, account sign-in, and local license renewal need internet access.

---

## Try it

Pick a task you know well enough to review. For example, ask a Bot to check a hotel receipt against a travel policy in Drive. Have it show the room rate and tax separately so you can decide whether the claim meets the nightly limit. Use **Teach a Bot** to record the steps you want it to follow on the next claim.

- Open `/bot` and ask: `Open news.ycombinator.com and tell me the top story.`
- Ask the Bot to fill out <https://httpbin.org/forms/post>, then inspect `/admin/audit`.
- Open `/admin/boundaries`, add a deny rule or preset, and retry the same browser action.
- Create a Bot from `/bots`, give it a standing role, and start a channel with it.

## What it is

In Personal Edition, you start with one assistant on your computer. With the source template, Docker Compose starts the supporting services, PostgreSQL stores the workspace configuration, and you choose the model. OpenBot encrypts stored model credentials and keeps them out of logs.

The team template comes with two Bots. **General Assistant** helps with everyday work. **Knowledge** answers questions from the company documents you connect and cites its sources.

To add a Bot, open `/bots` or start from one of the YAML examples. For example, Meeting Follow-ups reads meeting notes and lists who agreed to do what. Copy its file into `examples/fintech/agents/` and restart OpenBot to try it. You grant tool access separately, so you can let a Bot read a document without giving it permission to edit it.

## Built on AG-UI

A Bot is any endpoint speaking AG-UI, the open protocol for agent-to-user interaction, so OpenBot is not tied to a framework and neither are you. Agents built with LangGraph, Mastra, CrewAI, Pydantic AI, Google ADK or written by hand all arrive the same way, and the governance rides the protocol rather than the framework.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" alt="You talk to the server, which sends the turn to a Bot over AG-UI. Every tool call the Bot makes comes back through the gateway, which resolves the target, decides it against your policy, records an audit row, and only then acts, or refuses and names the rule. Allowed browser and file actions reach that Bot's own computer, one container each with its own Chromium, logins and workspace, built by the supervisor. Decisions land in PostgreSQL and threads in CopilotKit Intelligence.">
</picture>

## Main surfaces

A Bot has eight things, always listed in this order: Conversations, Routines, Memory, Skills, Apps,
Computer, Approvals and Activity. How OpenBot works explains each one.
Each is set in at most three places: for one Bot on its page, for every Bot in the main menu
(Routines, Memory, Skills, Connections) or Settings (the rest), and, in the team edition, for
everyone in Admin.

| | One Bot | Every Bot | Everyone (Admin) |
| --- | --- | --- | --- |
| Conversations | `/channel/:id`, `/bot?agent=<id>` | `/`, `/channel/new` | |
| Routines | `/bots/:id/routines` | `/routines` | `/admin/proactive` |
| Memory | `/bots/:id/memory` | `/memory` | |
| Skills | `/bots/:id/skills` | `/skills` | `/admin/skills`, `/admin/learning` |
| Apps | `/bots/:id/apps` | `/connections` | `/admin/plugins`, `/admin/components`, `/admin/playground` |
| Computer | `/bots/:id/computer` | `/settings/computer` | `/admin/computers` |
| Approvals | `/bots/:id/approvals` | `/settings/approvals` | `/admin/approvals`, `/admin/boundaries`, `/admin/what-if` |
| Activity | `/bots/:id/activity` | `/settings/activity` (personal edition) | `/admin/audit` |

Beside the eight:

| Route | Purpose |
| --- | --- |
| `/bots` | Every Bot you can reach; create one, and open its page to change it. |
| `/bots/:id` | One Bot: what it waits on you for, what it is doing, and its rows in the order above. |
| `/bots/:id/setup` | The Bot's name, instructions and who it hands work to. |
| `/bots/:id/reach`, `/bots/:id/sharing` | Team edition: reach the Bot in Slack, Microsoft Teams or by text, and share it. |
| `/settings` | Your account and preferences. |
| `/settings/notifications` | Where updates go, your devices, and recent deliveries. |
| `/settings/vault` | Your saved logins and, in the personal edition, your keys. No Bot sees what is in it. |
| `/settings/setup` | What OpenBot has and still needs. |
| `/admin/credentials` | Admin → Vault: write-only encrypted credentials for the deployment. |
| `/admin/people`, `/admin/permissions`, `/admin/identity-providers`, `/admin/providers` | Admin → Team: who can sign in, what they may do, and which models Bots use. |

Old addresses redirect to the pages above:

| Old address | Opens |
| --- | --- |
| `/capabilities`, `/capabilities/skills`, `/settings/skills`, `/settings/learning` | `/skills` |
| `/settings/skills/new`, `/settings/skills/:slug` (personal edition) | `/skills/new`, `/skills/:slug` |
| `/capabilities/memory`, `/settings/memory` | `/memory`, which opens `/bots` in the personal edition |
| `/responsibilities` | `/routines` |
| `/bots/:id/responsibilities` | `/bots/:id/routines` |
| `/bots/:id/access` | `/bots/:id/apps` |
| `/settings/passwords`, `/settings/credentials` | `/settings/vault` |
| `/settings/credentials/new` | `/settings/vault/new` in the personal edition, `/settings/vault` in the team edition |
| `/settings/this-computer` | `/settings/computer#this-computer` |
| `/settings/browsers` | `/settings/computer#browsers` |

## Features

- **A computer per person**: the supervisor gives each person their own container, with a folder and browser profile for each of their Bots. Tick Isolated on a Bot to give it a container of its own. Set `COMPUTER_RUNTIME=runsc` to run them under gVisor where the host supports it.
- **A shell, not just a browser**: a Bot can run a command in its workspace, install what it needs, and process a file it saved. Through the same gate as everything else, so a rule can refuse a shell outright or refuse particular commands, and the command is on the record either way. The command inherits PATH, locale, terminal and proxy variables, not the rest of the deployment's environment.
- **The gateway is the only way in**: it resolves the target from a server-held snapshot, evaluates the policy, writes the audit row, and only then calls the computer. There is no path that acts without the record existing first.
- **CEL policy, fail closed**: rules can inspect `tool.name`, `intent`, `bot.id`, `actor.id`, `page.url`, `page.host`, `element.*`, `key`, `command`, `file.*`, `mcp.*` and `initiator.*` (what started the run, so a rule can refuse a scheduled routine what it would allow a person). Deny is evaluated before allow, a missing policy permits nothing, and a broken rule refuses rather than opens.
- **Watch what it is doing**: the screen shows what a Bot is looking at, and the Activity list under it shows what it ran, read and saved in this conversation, with the output. A command line in the transcript opens to the same thing. A saved file shows its path and size, never its contents.
- **Take the wheel**: a Bot that hits a login wall or a 2FA prompt asks for help. Control is handed over in the same panel and recorded as `computer.help_requested`, `computer.control_taken` and `computer.control_released`. While a person is driving, Bot actions are refused rather than queued.
- **Secrets never enter the transcript**: the trail records that a secret was requested and how long it was, not what it said.
- **Bring your own agent**: any AG-UI endpoint is a Bot, on a framework or hand-written. Endpoints are validated with the same target checks used for browser navigation, and an auth header is stored write-only.
- **Components instead of prose**: compiled React components live in `app/src/components/gallery/`, sandboxed ones are authored in `/admin/playground` and published with no deployment. Every call asks the server whether the component exists, is published, and is not withheld from that Bot. Data functions are granted per component.
- **Governed MCP**: Google Drive, Notion and the public-web research providers Parallel, Exa and Firecrawl ship in the catalogue, and Composio brokers a few hundred more apps behind one account (Arcade can be the broker instead), each reached as the person asking. The catalogue carries only vendors this deployment stands behind, so adding one is a review of that vendor. Custom servers must pass URL checks; unknown tools and custom-server tools are treated as writes, and a catalogue tool the server advertises but does not name as a write classifies as a read. A Bot is told which connectors exist here and which it holds, so it says it has not been granted one rather than browsing to the vendor's website.
- **Skills are instructions, not capabilities**: personal skills attach only to Bots their author owns, deployment skills are admin-owned, and both are invoked with `/` in the composer. A Bot granted the shipped `skill-creator` skill can write one with you in the conversation, and saves it only when you press the button on the card.
- **Sign in with what your company already has**: Google, Microsoft, Okta or Apple from the environment, or a company's own SAML or OpenID Connect provider registered while the deployment runs and routed by email domain. Any one turns sign-in on; several may be configured at once.
- **Decide who gets in**: `/admin/people` lists everybody who has signed in, promotes and demotes them, and removes access, which ends the session they are using and stops the next sign-in. Every change is on the audit trail.
- **An audit trail you can read**: `/admin/audit` lists what was permitted, what was refused and what failed, and every refusal carries the rule that caused it.
- **Credentials encrypted at rest**: stored through `/admin/credentials`, never returned by an API, and redacted from audit events.
- **Loopback by default**: computers bind to `127.0.0.1` and require a per-container token, so nothing reaches a logged-in browser by knowing its port. The supervisor binds there too, because it holds the Docker socket and its token is a shared secret rather than a network boundary.
- **Durable threads and memory**: conversations survive restarts through CopilotKit Intelligence, and each deployment stamps the threads it owns.
- **Routines**: ask a Bot to do something on a schedule and it does, running as you, in the channel you asked in. A 15-minute floor and a cap of 20 enabled routines keep a sentence from scheduling more than a person meant, and ten failures in a row switch a routine off rather than burn model spend forever. The server fires them itself, so there is nothing else to run.

## Bring your own agent

Any AG-UI endpoint can be a Bot.

From `/bots`, create a Bot with:

- name and instructions, which become its role description;
- private or public visibility;
- optional AG-UI endpoint, with the framework the agent is built on when it is one New Bot lists;
- optional write-only authorization header.

The server validates agent endpoints with the same target checks used for browser navigation, at registration and again on every redirect the endpoint answers with. If no custom endpoint is set, product-created coworkers use `MANAGED_AGENT_AG_UI_URL` when it is configured, and otherwise run in the OpenBot server on their role description.

A private address is refused unless it is listed in `AGENT_ENDPOINT_ALLOWED_HOSTS`:

```sh
AGENT_ENDPOINT_ALLOWED_HOSTS=agents.internal,10.0.0.42:9000
```

A host on its own covers any port on that host; a host with a port pins that port. Matching is exact: no wildcards, no suffixes. An entry written as a URL, or containing `*`, stops startup and names that entry.

The list covers agent endpoints only. Browsing is unaffected, the addresses holding a deployment's own cloud credentials are refused whatever is listed, and listing an address permits registering an agent there rather than granting that agent anything.

Tenant package agents are declared in the package's own `agents.yaml`, in the directory `TENANT_PACKAGE_DIR` names (`examples/fintech` by default), or each in a file of its own under that package's `agents/` directory, as one of:

- `built-in`, with a system prompt;
- `remote-ag-ui`, with an endpoint; or
- `remote-mastra`, with a Mastra server's address.

## Configuration

`.env.example` is the source template. The API server refuses to start without:

- `DATABASE_URL`
- `KEY_ENCRYPTION_KEY`
- `INTELLIGENCE_API_URL`
- `INTELLIGENCE_GATEWAY_WS_URL`
- `CPK_INTELLIGENCE_API_KEY` (or the older `INTELLIGENCE_API_KEY`)

`COPILOTKIT_LICENSE_TOKEN` is optional. With none, the server starts on the
Intelligence project key, once the Intelligence at `INTELLIGENCE_API_URL` accepts
it; managed Intelligence issues no license. With one set, it must be a valid
CopilotKit license: one that is invalid or expired stops startup with a sentence
naming the variable, and the key is not tried instead. It is also forwarded to the
runtime. The server also checks at start that Intelligence has every operation it
calls, and names the oldest Intelligence version that does when one is missing. A self-hosted Intelligence
also needs the license on its own deployment, or it refuses memory; OpenBot logs
`intelligence-entitlement-not-ready` at boot when that is missing.

Settings worth knowing:

| Variable                             | Use                                                                       |
| ------------------------------------ | ------------------------------------------------------------------------- |
| `OPENBOT_SINGLE_USER`                | Admits every request as one administrator. Required when no identity provider is configured; `.env.example` ships it on. |
| `OPENAI_BASE_URL`                    | Answers the OpenAI-shaped calls from somewhere else: a gateway, a proxy.  |
| `COPILOTKIT_OPENAI_API`              | `responses` or `chat`: the OpenAI API the built-in Bots call behind that `OPENAI_BASE_URL`. Unset, models that take tools only through the Responses API (`gpt-5.6` and later) get `responses` and the rest get `chat`. |
| `ANTHROPIC_BASE_URL`, `GOOGLE_GENERATIVE_AI_BASE_URL` | The same, for those two APIs.            |
| `COMPUTER_TOKEN`                     | Secret every Bot computer request must present. `start.sh` generates one and writes it to `.env`; there is no default. |
| `SUPERVISOR_TOKEN`                   | Secret the supervisor requires. `start.sh` generates one and writes it to `.env`; there is no default. |
| `AGENT_TOOL_TOKEN`                   | Secret a Bot presents to call a granted tool back. `start.sh` sets one. Without it no Bot may call tools. |
| `COMPUTER_SUPERVISOR_URL`            | Gives each person a computer of their own instead of one shared computer. |
| `COMPUTER_RUNTIME`                   | Set to `runsc` to run computers under gVisor, where the host has it.      |
| `COMPUTER_SANDBOX`                   | Set to `on` for Chromium's own sandbox, where the host permits it.        |
| `EMBEDDED_POSTGRES`                  | Set to `on` for a database inside the deployment container.               |
| `AGENT_COMPUTER_POLICY`              | JSON action policy. Malformed JSON stops server startup.                  |
| `AGENT_COMPUTER_ALLOW_PRIVATE_HOSTS` | Lets a Bot reach this machine's own services. Local only, and refused under `NODE_ENV=production`. |
| `AGENT_ENDPOINT_ALLOWED_HOSTS`       | Private addresses an agent may be registered at, comma separated. A host, optionally with a port. |
| `TENANT_PACKAGE_DIR`                 | Directory containing tenant YAML. Defaults to `../examples/fintech`.      |
| `DEPLOYMENT_ID`                      | Names this deployment when two share one Intelligence project.            |
| `OPENBOT_SELF_HOST_BANNER`           | Set `false` to hide the bar offering CopilotKit's help self-hosting OpenBot. It never shows on a paid Intelligence plan. |

## Services and ports

| Service                  | Port                       | Purpose                                                                                          |
| ------------------------ | -------------------------- | ------------------------------------------------------------------------------------------------ |
| `app`                    | 3010                       | React/Vite UI.                                                                                   |
| `server`                 | 3001                       | Hono API, CopilotKit runtime, auth, policy, audit, plugins, components, coworkers, and channels. |
| `agent-computer`         | 4100                       | Chromium plus `/workspace` and browser profile.                                                  |
| `agent-langgraph-agui`   | 4201 host / 4206 container | The managed Bot: the LangGraph harness the team edition's Risk Analyst runs on.                  |
| `agent-langgraph-ts`     | 4215                       | The TypeScript LangGraph engine new Bots run on. Compose runs it in every edition.               |
| `agent-harness`          | 4202 to 4214, per framework | The agent framework picked in OpenBot Desktop setup, behind the `harness` Compose profile.       |
| `supervisor`             | 4500 host / 4300 container | Creates and manages one computer per person, and one per Isolated Bot.                           |
| PostgreSQL               | 5432                       | Product data, policy, audit, credentials, grants, channels, and component metadata.              |
| CopilotKit Intelligence  | external                   | Durable threads and memory.                                                                      |

The server gateway is the product/API path for Bot browser and file tool calls.
It resolves the target, evaluates policy, writes an audit row, and then calls
`agent-computer`. The computer also exposes lower-level token-protected service
endpoints; keep them private and do not use them to bypass the gateway.

## API

Every OpenBot client uses one API, and its spec is in this repository under `api/`:

- **REST**, in OpenAPI 3.1: `api/openapi.yaml`, bundled from one file per area in `api/openapi/`. Every resource is under `/api/v2/organizations/{organizationId}/`, where `organizationId` is an organization's id or its slug. `default` is the first organization, the one that holds everything from before organizations, so its Bots are at `/api/v2/organizations/default/bots`. An OpenBot holds more than one when `OPENBOT_ORGANIZATION_AUTHORITY` is `intelligence-platform` or `ops`, and a caller who isn't a member of the organization an address names gets the same not found as one that doesn't exist.
- **Live channels**, on WebSockets, in AsyncAPI 3.1: `api/asyncapi.yaml`. A Bot's run as it streams, what changed in your conversations, a Bot's screen and its terminal.

The conventions are the same everywhere. An error is a problem detail (`application/problem+json`, RFC 9457). A list pages with `cursor` and `limit`. Every write takes an `Idempotency-Key` header, and repeating a request with the same key within 24 hours does it once. The web app signs in with its session cookie; anything else sends `Authorization: Bearer` with an API key, which acts as the person who made it, or with an access token from OAuth 2.1 with PKCE. Both work on `/api/v2` only.

A client is given one address, OpenBot's. An Intelligence that runs beside OpenBot is reached there too: on a laptop OpenBot's server carries the Intelligence gateway's socket on its own port, and on a cluster the Ingress or HTTPRoute sends that socket's path straight to Intelligence and everything else to OpenBot. Run from a source checkout, the app keeps the gateway's own port unless `OPENBOT_PUBLIC_URL` is set.

The web app's client is generated from the spec (`bun run api:generate`, into `app/src/lib/api/generated`), and CI fails a pull request whose spec breaks an existing client. Every client is on the API now. The earlier `/api/...` addresses are retired, except those that stay outside it for a named reason, such as sign-in, the CopilotKit runtime, machine callbacks, webhooks and health checks, which `api/client-boundary.allow.ts` lists in `STAYS`. A script should call only `/api/v2`.

## Sign in

`.env.example` ships `OPENBOT_SINGLE_USER=true`, which is one administrator and no sign-in: how a
fresh clone reaches the product without registering an OAuth client first. Delete that line and
configure **any one** of Google, Microsoft, Okta or Apple before anybody else can reach the deployment.
With neither, it refuses to start rather than admitting everybody as an administrator. Configure
more than one provider and the sign-in screen offers each of them.

These four are needed whichever you pick:

```sh
BETTER_AUTH_URL=http://localhost:3001        # where OAuth callbacks come back to
BETTER_AUTH_SECRET=                          # openssl rand -base64 32
TRUSTED_ORIGINS=http://localhost:3010        # where the app is served from
INITIAL_ADMIN_EMAILS=you@example.com         # comma separated
```

Then the provider. Register the redirect URI shown beside it.

```sh
# Google — http://localhost:3001/api/auth/callback/google
GOOGLE_OAUTH_CLIENT_ID=
GOOGLE_OAUTH_CLIENT_SECRET=

# Microsoft — http://localhost:3001/api/auth/callback/microsoft
MICROSOFT_OAUTH_CLIENT_ID=
MICROSOFT_OAUTH_CLIENT_SECRET=
MICROSOFT_OAUTH_TENANT_ID=common             # your directory GUID for staff only

# Okta — http://localhost:3001/api/auth/callback/okta
OKTA_OAUTH_CLIENT_ID=
OKTA_OAUTH_CLIENT_SECRET=
OKTA_OAUTH_ISSUER=https://example.okta.com/oauth2/default

# Apple: https://<your domain>/api/auth/callback/apple (HTTPS on a real domain only)
APPLE_OAUTH_CLIENT_ID=                       # your Services ID
APPLE_OAUTH_TEAM_ID=
APPLE_OAUTH_KEY_ID=
APPLE_OAUTH_PRIVATE_KEY=                     # the .p8 key's contents
```

Restart. Accounts, sessions and roles are stored in the same PostgreSQL database as everything else.

A company's own SAML or OpenID Connect provider is registered while the deployment runs, under
Admin → Identity providers, and routed by email domain. An OIDC registration needs every host in the
provider's discovery document listed in `TRUSTED_ORIGINS`, not only the issuer.

- `INITIAL_ADMIN_EMAILS` is required, because it is what grants the first administrator. After that
  `/admin/people` can promote others, but an address named here stays an administrator and cannot be
  demoted or removed from that screen. It is re-read on every sign-in, so editing it takes effect
  the next time that person signs in.
- `MICROSOFT_OAUTH_TENANT_ID` defaults to `common`, which admits personal Microsoft accounts as well
  as work ones. On a multi-tenant app registration Entra may send no `email` claim at all, so
  OpenBot falls back to `upn` and then `preferred_username`. If none of the three arrives the
  sign-in is refused and the reason is logged: add `email` as an optional claim, or use your
  directory GUID here.
- **Apple** accepts only HTTPS on a real domain, never `localhost`, and has no client secret to
  copy: the server makes it from the `.p8` key. Register the address OpenBot's mail comes from with
  Apple, or mail to people who hid their address bounces.
- A half-configured provider is refused at start-up rather than at somebody's first attempt to sign
  in: a client id with no secret, a `BETTER_AUTH_SECRET` shorter than 32 characters, or an Okta issuer with no
  credentials behind it.
- **SAML and OIDC** are registered while the deployment runs rather than configured here. Sign in as
  an administrator and go to Admin → Identity providers with the metadata your identity team gave
  you. People then sign in by typing their email address, and the domain decides which provider
  they are sent to.
- **Put TLS in front of any deployment.** A page served over plain `http://` on anything but
  localhost is not a secure context, and sign-in cookies want `Secure`.

### Organization sign-in through another OpenBot

A team deployment can leave sign-in to another OpenBot, the authority, configured with the Google,
Microsoft or Okta settings above (your Kubernetes OpenBot can serve this role). Set
`OPENBOT_ORGANIZATION_AUTH_URL=https://openbot.company.example` to the authority's origin. Use an
HTTPS origin; HTTP is accepted only on loopback for local tests. Provider client secrets stay on
that authority. The authority verifies the person and their current role; organization mode never
substitutes `dev@openbot.local`, and it decides sign-in ahead of `OPENBOT_SINGLE_USER`.

This optional URL is separate from `INTELLIGENCE_API_URL`, `INTELLIGENCE_GATEWAY_WS_URL` and
`CPK_INTELLIGENCE_API_KEY`. Each deployment keeps its own Intelligence project credential.

OpenBot Desktop does not offer organization sign-in. It installs the personal edition, which
refuses `OPENBOT_ORGANIZATION_AUTH_URL`, and removes that setting from its `.env` on every Start.

## Keeping it to your machine

- `agent-computer` drives a browser holding real logins. `docker-compose.yml` binds it to loopback; leave it there.
- Store credentials through `/admin/credentials`, which encrypts them. Do not put credential values in tenant YAML or in committed files.
- `AGENT_COMPUTER_ALLOW_PRIVATE_HOSTS` lets a Bot reach services on this machine. It ships commented out in `.env.example`, is for a laptop only, and a deployment running with `NODE_ENV=production` refuses to start while it is set.
- To reach an agent on your own network from a deployment, list its address in `AGENT_ENDPOINT_ALLOWED_HOSTS` instead. That permits the one address, where the switch above permits the network.

## License

The OpenBot application source is MIT-licensed © CopilotKit. CopilotKit Intelligence is separately licensed. OpenBot for Business includes Intelligence for use with OpenBot.
