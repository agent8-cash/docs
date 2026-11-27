# Supported Networks

## Mainnets

| Network | Chain ID | Native Token |
|---|---|---|
| Ethereum | 1 | ETH |
| Polygon | 137 | POL |
| Arbitrum | 42161 | ETH |
| Optimism | 10 | ETH |
| Base | 8453 | ETH |
| Avalanche | 43114 | AVAX |
| BNB Smart Chain | 56 | BNB |
| zkSync Era | 324 | ETH |
| Linea | 59144 | ETH |
| Scroll | 534352 | ETH |
| Fantom | 250 | FTM |
| Gnosis | 100 | xDAI |

## Testnets

| Network | Chain ID | Native Token |
|---|---|---|
| Sepolia | 11155111 | ETH |
| Holesky | 17000 | ETH |
| Hoodi | 560048 | ETH |
| Polygon Amoy | 80002 | POL |
| Arbitrum Sepolia | 421614 | ETH |
| Optimism Sepolia | 11155420 | ETH |
| Base Sepolia | 84532 | ETH |
| Avalanche Fuji | 43113 | AVAX |
| BSC Testnet | 97 | tBNB |

## Tokens

Native tokens are supported on every chain above. ERC20 tokens are seeded per-chain into the
database by migration — stablecoins and, where unambiguous, WETH/WBTC, each checked against
the issuer's or chain operator's own published address list rather than a block explorer search.

Query `GET /evm/tokens` on a running instance for the current list. A store can further
restrict which tokens it accepts with an allowlist or blocklist via
`PUT /stores/{id}/token-policy` — see the [API Reference](./api-reference.md).
