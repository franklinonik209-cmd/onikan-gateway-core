# Onikan Gateway Core

The open-source routing core of the Onikan AI Model Routing Gateway: the
deployment scaffolding and routing policy for a LiteLLM-based AI gateway
that gives developers one OpenAI-compatible endpoint and one API key across
frontier model providers.

This is the live Stage 1 core of a gateway being built for developers in
markets where paying US AI providers directly is unreliable (Nigeria
first). The routing core is open. The layer that solves the payment
problem is the hosted product, and it is not in this repository — see
[docs/BOUNDARY.md](docs/BOUNDARY.md) for exactly where the line is drawn.

## What is in here

- `docker-compose.yml` — the gateway stack: LiteLLM proxy + Postgres,
  images pinned by digest, loopback-first binds, restart policy, memory
  limits. Adapted from the official LiteLLM quickstart (BerriAI/litellm)
  with the adaptations listed in the file header.
- `config.example.yaml` — the routing policy in LiteLLM config-as-code
  form: two public model groups, router retry/cooldown settings, and the
  fallback pattern. Lines marked LIVE mirror the verified production
  readback; lines marked PATTERN are documented design, not yet live.
- `.env.example` — every environment variable the stack needs. Names and
  generation instructions only; there are no real values in this repo.
- `docs/BOUNDARY.md` — what this release includes, what it deliberately
  excludes, and why.
- `docs/architecture.html` — [Architecture overview](docs/architecture.html):
  the whole system on one self-contained page — developers, the proxy,
  the two model groups, state, and the boundary to the hosted layer.
  Open it in any browser; it makes no network calls.

## The routing policy, in short

Consumers hold virtual keys and only ever see two model names:

| Group | Purpose | Behind the name (production, Dec 2026) |
|---|---|---|
| `frontier` | Best-quality work | Claude Sonnet via OpenRouter |
| `value` | Volume work | Gemini Flash direct |

Router: 2 retries, 3 allowed failures before cooldown, per-group timeouts
(120s frontier / 60s value) and cooldowns (60s / 30s). Fallbacks are
ordered and deterministic: when a second provider key exists for a group,
a suffixed fallback deployment is added and the group fails over to it;
the public group name never changes, so consumer keys never change.

Every virtual key carries an explicit model list, a hard budget cap over a
30-day window, and token/request rate limits. No key is ever issued with
an all-models list. Production consumer keys follow this plan:

| Key | Models | Budget / 30 days | Rate limits |
|---|---|---|---|
| brains-bench | frontier, value | $20 | 100k TPM / 60 RPM |
| ownvoice | value | $15 | 100k TPM / 30 RPM |
| naijatax-dev | value | $5 | 50k TPM / 30 RPM |
| medina-tooling | frontier, value | $20 | 100k TPM / 60 RPM |

(Key values are credentials and are never published. The caps are
enforced by the gateway itself; a key that reaches its cap is rejected by
the gateway with a budget-exceeded error, per key, without affecting any
other key. This behavior is proven in production by a deliberate over-cap
test before any pilot traffic runs.)

## Run it

```bash
cp .env.example .env   # then fill in your own generated values
docker compose up -d
curl http://127.0.0.1:4000/health/readiness
```

The Admin UI is at `http://127.0.0.1:4000/ui` (user `admin`, password is
your master key). Create your models and virtual keys there, or run the
policy as a config file instead — `config.example.yaml` explains both
shapes and the one rule that matters: never run both sources of truth at
once.

Provider keys are yours to supply. Only add deployments for models you
have deliberately chosen; never create a wildcard deployment for a
provider whose key can also reach paid models you did not intend to wire
in.

## Built on LiteLLM

The gateway runs on [LiteLLM](https://github.com/BerriAI/litellm)
(BerriAI), third-party open-source software under its own license. This
repository publishes Onikan's own layer — configuration, routing policy,
deployment scaffolding and documentation — under the MIT License (see
[LICENSE](LICENSE)). Nothing here relicenses or claims ownership of
LiteLLM.

## What this is not

This is not the hosted Onikan Gateway product. Payment intake on local
rails, top-up, FX conversion, payment-failure recovery routing and the
payment-friction dataset stay proprietary: they are the paid layer this
open core exists to carry. See [docs/BOUNDARY.md](docs/BOUNDARY.md).
