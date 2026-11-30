# Security Review — stYFI InstantRevenueRecipient (PR #7)

This combines the revenue-flow and auction-focused reviews of the proposed replacement at [`yearn/stYFI@cf5ffeb0`](https://github.com/yearn/stYFI/tree/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777), with the [periphery auction pinned at `1e334fb`](https://github.com/yearn/tokenized-strategy-periphery/blob/1e334fbdd5955a50c085ec3662c6051efb7fc615/src/Auctions/Auction.sol). Findings are source-level and conditional on the stated integrations; replacement deployment and live configuration were not verified. No EVM tests were run.

## [Medium] Converted deposits bypass immediate payouts

### Details

With an approved underlying-token converter, a Team can deposit USDC that becomes main-token vault shares, yet the recipient credits Team revenue without immediately paying stYFI or treasury. The automatic payout branch checks the *input* token rather than the main-token shares received after conversion. Separate permissionless calls can distribute the balance later, but may schedule rewards in a later six-epoch window. See the [deposit branch](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/contracts/InstantRevenueRecipient.vy#L181-L194) and [converter](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/contracts/RevenuePriceOracle.vy#L55-L65).

### Recommendation

Calculate automatic payouts from the actual main-token balance increase after transfer and conversion. Test direct-share and underlying-token deposits, including non-unit conversion rates.

## [Medium] A misaligned epoch offset can block main-token deposits

### Details

The recipient schedules rewards from `reward_epoch_offset + 6 * period`, while the distributor rejects past epochs. Under the new test's shared-genesis configuration and offset `3`, a main-token deposit during reward epoch 10 attempts to fund epoch 9 and reverts atomically, including the Team revenue credit. The recorded genesis values are six epochs apart and appear safe with offset `0`; this is a configuration-dependent path, not a verified live failure. See [scheduling](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/contracts/InstantRevenueRecipient.vy#L225-L240), the [distributor check](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/contracts/RewardDistributor.vy#L157-L168), and the [test offset](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/tests/test_instant_revenue_recipient.py#L40-L51).

### Recommendation

Validate the recipient and distributor geneses and offset together, or advance a stale schedule to an open epoch. Test deposits at every epoch boundary in a budget period.

## [Medium] Public auction kicks can repeatedly preempt recovery

### Details

If the configured periphery auction permits public kicks, an outsider can send it a small amount of the sale token and call `kick()`. The resulting `kicked` timestamp makes the [recipient's recovery call](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/contracts/InstantRevenueRecipient.vy#L284-L294) revert for 24 hours, regardless of whether the caller is the operator or permissionless. If the dust remains unsold, the outsider can [kick that same balance again](https://github.com/yearn/tokenized-strategy-periphery/blob/1e334fbdd5955a50c085ec3662c6051efb7fc615/src/Auctions/Auction.sol#L503-L523) after expiry, delaying recovery proceeds without spending the recipient's budget. The timestamp gate also existed in the predecessor; the replacement retains it while adding permissionless recovery.

### Recommendation

Restrict auction kicks so the recipient can kick but unrelated callers cannot advance its recovery lock, and provide a way to clear stale inventory. Test repeated public kicks of unsold dust.

## [Medium] Recovery maximum does not cap the auction lot

### Details

On a permissionless call, `recovery_max_size` caps only the [new amount transferred by the recipient](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/contracts/InstantRevenueRecipient.vy#L268-L294). The periphery auction's [`kick()` snapshots its entire sale-token balance](https://github.com/yearn/tokenized-strategy-periphery/blob/1e334fbdd5955a50c085ec3662c6051efb7fc615/src/Auctions/Auction.sol#L507-L522), including unsold inventory from an expired auction. For example, a two-token transfer can kick a four-token lot when two tokens remain. Because the [fixed starting payment is divided by lot size](https://github.com/yearn/tokenized-strategy-periphery/blob/1e334fbdd5955a50c085ec3662c6051efb7fc615/src/Auctions/Auction.sol#L295-L316), carryover inventory is repriced at a lower per-token starting price. A configured nonzero minimum price can additionally make the auction inactive; the default minimum is zero. A third-party donation alone does not prove profitable extraction.

### Recommendation

Enforce the maximum against the auction's total balance before kicking. Test expired carryover inventory, direct donations, resulting prices, and nonzero minimum-price settings.

## [Informational] Replacement deployment and auction configuration remain unverified

### Details

The supplied [deployment record](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/deployment.json) does not establish the new recipient's address, bytecode, constructor values, or live auction binding. The auction's runtime code, `governanceOnlyKick`, `want`, receiver, inventory, prices, and recovery limits were not verified at a stated block. These source-level findings therefore do not establish deployed exposure or actual yETH recovery proceeds. The fork-dependent [recipient test](https://github.com/yearn/stYFI/blob/cf5ffeb0ed4eea2d4e6aa33c0f6300eda2405777/tests/test_instant_revenue_recipient.py#L163) was not run in the offline review environment.

### Recommendation

Verify replacement and auction bytecode, bindings, configuration, inventory, and proceeds destination onchain, then run focused fork tests of the composed contracts.
