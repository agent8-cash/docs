# API Reference

The full REST API, rendered directly from the server's own OpenAPI 3 spec — every endpoint,
request/response schema, and field description below comes straight from the server's
`#[utoipa::path]` annotations, not hand-written separately. If it drifts from what's actually
deployed, the spec is wrong, not this page.

<div id="api-reference-root"></div>

<script id="api-reference" type="application/json" data-url="openapi.json"></script>
<script src="https://cdn.jsdelivr.net/npm/@scalar/api-reference@1"></script>

<noscript>
JavaScript is required to render the interactive reference. The raw spec is also available
directly at <a href="./openapi.json">openapi.json</a>.
</noscript>

---

<!--
This file's spec snapshot (openapi.json, alongside this page) is a point-in-time copy, not
generated automatically by this repo's own build. It was generated locally from
ethpayserver's merged OpenAPI output (the same merge the live server does at
/api/api-docs/openapi.json) against the ag8/openapi-full-coverage branch, which adds
annotations for every endpoint that was missing from the generated spec (payouts, refunds,
webhook-deliveries, token policy, settlement tolerance, store settings, CSV/ledger exports, tx
lookup, settlement allowance, account deletion, email change, checkout, and the plugin
page-action endpoint) — see that PR for the full list and the two endpoints deliberately left
undocumented (a plugin page-render endpoint blocked on a schema change in a third crate, and
the two WebSocket endpoints, which OpenAPI doesn't meaningfully describe).

Once that PR merges and deploys, refresh this file the simple way:

    curl -s https://testnet.agent8.cash/api/api-docs/openapi.json \
      -o src/reference/openapi.json

A follow-up could wire this into CI (fetch-and-commit on a schedule, or a cross-repo workflow
trigger from ethpayserver's own release/deploy), but that's deliberately not built yet — ship
the real spec first, automate the refresh once this site exists.
-->
