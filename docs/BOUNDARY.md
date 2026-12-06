# The open-core boundary

Decision: approved Dec 6, 2026 by Onikan Global Solutions LLC. The routing core is open source; the payments and resilience layer
stays closed and paid. This document is the boundary as drawn, so a
reader never has to guess which side of the line a component sits on.

## Open (this repository)

- Deployment scaffolding: the Docker Compose stack (adapted from the
  official LiteLLM quickstart, credited in the file), environment
  variable shape, digest pinning, bind and restart policy.
- Routing policy: the public model-group design (frontier / value),
  router retry, cooldown and timeout settings, and the ordered-fallback
  pattern.
- Model catalog configuration: which provider models sit behind which
  public group names.
- Virtual-key policy: explicit model lists, per-key budget caps, rate
  limits, and the deliberate over-cap proof procedure.
- Documentation of all of the above.

## Closed (the paid hosted product, not published)

- Payment intake and local payment rails (including Nigeria-first rails),
  top-up and balance machinery, and FX conversion.
- Payment-failure recovery: the routing behavior that keeps a developer
  working when a payment, a card, or a provider billing state fails. The
  generic provider-failure fallback pattern above is open; the
  payment-failure recovery layer built on the friction evidence is not.
- The payment-friction dataset and failure-mode research behind the
  product.
- All credentials and infrastructure secrets: provider keys, gateway
  master and salt keys, database passwords, virtual-key values, tunnel
  and bot tokens, internal addresses and hostnames. None of these ever
  appear in this repository; the published files carry placeholders and
  generation instructions only.

## Why the line sits here

Gateway code is a commodity: the engine (LiteLLM) is already open source,
and in this product class acquirers have demonstrably paid for routed
volume, spend flow and distribution, not for gateway code. What is scarce
in our market is the layer that makes frontier models payable and usable
where direct payment fails. That layer is the business, so it is the part
that stays closed. The open core exists so the routing layer is
inspectable, forkable and trustworthy — and so the hosted layer has
something solid to sell on top of.
