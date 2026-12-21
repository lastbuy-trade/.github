![LastBuy](assets/lastbuy-banner.png)

# Buy. Hold. Win.

**From traders, for traders.**

LastBuy is a Solana launchpad with a timed prize game for every token. The last qualifying buyer before the timer runs out can win the prize, and anyone who funds a token's migration to CPMM pool can earn a share of that pool's trading fees.

[Read the full documentation](https://lastbuy.gitbook.io/)

## How LastBuy works

**Last Buyer Wins.** A share of each trade goes to the prize pool while the game runs. The first qualifying buy starts a countdown, and each change of leader resets it. When time runs out, the leader can claim the pool.

**Migration Funder Rewards.** Anyone can fund a curve's migration to a Raydium CPMM pool. Once the curve graduates and funding is in place, a keeper can complete the migration. The funder becomes the pool creator and can claim creator fees.

**Copycat Protection.** To prevent the “vamping” seen on pump.fun, LastBuy blocks anyone from reusing the same name and ticker together for 24 hours after each launch.

## Build and operate

| Repository | Use it to |
| :--- | :--- |
| [lastbuy-sdk](https://github.com/lastbuy-trade/lastbuy-sdk) | Quote trades and build Solana transactions in Rust. |
| [idl](https://github.com/lastbuy-trade/idl) | Reference the Anchor program interface. |
| [keeper](https://github.com/lastbuy-trade/keeper) | Complete permissionless curve migrations and earn SOL. |
| [funder](https://github.com/lastbuy-trade/funder) | Fund migrations and claim Raydium creator fees. |

### Solana program

`Lbuyii1PVUvt9xToGuyUf6CQCDbdRRzzo8SsHuNYMkf` is the program ID on mainnet-beta, testnet, and devnet.

[Support and integrations](mailto:support@lastbuy.trade)
