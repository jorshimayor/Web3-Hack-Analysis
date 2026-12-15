# ERC-4626 vaults

Suppose the vault issued Alice 40 shares for her [40-token deposit](../erc-20/). She owns all the shares. The vault then earns 10 tokens, bringing its managed assets to 50. In a simple proportional vault with no fees, each share now represents 1.25 tokens.

| Question | Vault call | Example result |
| --- | --- | ---: |
| How many shares does Alice hold? | `balanceOf(alice)` | 40 shares |
| What do those shares represent? | `convertToAssets(40)` | 50 assets |
| How many shares would a 10-token withdrawal burn? | `previewWithdraw(10)` | 8 shares |

The table uses whole units for readability. Contract calls use the smallest units of the asset or share token. Check `maxWithdraw(alice)` for the current withdrawal limit, since a preview can quote a withdrawal that exceeds it.

[ERC-4626 specification](https://eips.ethereum.org/EIPS/eip-4626) · [Continue to the vault case study](../../chains/evm/erc4626-inflation-attack/) · [All fundamentals](../)
