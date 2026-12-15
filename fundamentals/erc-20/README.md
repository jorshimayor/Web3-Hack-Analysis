# ERC-20 tokens

Alice holds 100 tokens. She calls `approve(vault, 100)` on the token contract. The vault can now spend up to 100 of her tokens. Her balance stays the same until the vault calls `transferFrom`.

Suppose Alice deposits 40 tokens into an empty vault. For a token that transfers the full amount and spends the finite allowance, the token contract reports these values.

| Token contract read | Before approval | After approval | After deposit |
| --- | ---: | ---: | ---: |
| `balanceOf(alice)` | 100 | 100 | 60 |
| `balanceOf(vault)` | 0 | 0 | 40 |
| `allowance(alice, vault)` | 0 | 100 | 60 |

The token contract can tell you that the vault received 40 tokens. To find out what Alice received in exchange, read her share balance on the vault.

[ERC-20 specification](https://eips.ethereum.org/EIPS/eip-20) · [Continue to ERC-4626 vaults](../erc-4626/)
