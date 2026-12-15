# Fundamentals

When a user deposits tokens into a vault, two contracts keep track of the transaction. The asset contract records who holds the tokens. The vault records how many shares the depositor receives. Follow the same deposit through both contracts before you read the incident analysis.

## Reading order

1. [ERC-20 tokens](erc-20/) covers the balances, allowances and events that change when a vault collects tokens.
2. [ERC-4626 vaults](erc-4626/) explains how the vault accounts for the deposit and what the shares are worth.
3. [ERC-4626 inflation case study](../chains/evm/erc4626-inflation-attack/) examines how rounding affects depositors.

## Adding a guide

Use one directory per topic under `fundamentals/`. Put the article in its `README.md` and any companion code in `examples/`. Link related case studies under `chains/` so readers can move from the standard to a specific incident.
