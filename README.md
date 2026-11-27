# PaymentPool Payments

Provider scripts for PaymentPool. Each file adapts one economy plugin to PaymentPool's provider interface:

- `CoinProvider` (`ojy\coin\Coin`)
- `EconomyAPIProvider` (`onebone\economyapi\EconomyAPI`)
- `MultiEconomyProvider` (`twisted\multieconomy\MultiEconomy`)
- `PointAPIProvider` (`Leader\PointAPI`)
- `SCashProvider` (`SCash\SCash`)
- `TacoEcoProvider` (`Taco\TacoEco\Loader`)

Each provider has a `3.x.x` and a `4.x.x` version. `list.json` maps each economy plugin's main class to its provider name.

> [!WARNING]
> This project is archived and no longer maintained.
>
> **Reason:** The economy plugins these providers integrate with are mostly gone.
>
> **Replacement:** None.
>
> It targets the old PocketMine-MP APIs 3.0.0 and 4.0.0 (set in the `@api` annotations of the provider files; there is no `plugin.yml`) and will not work on axolotl-pm/PocketMine-MP 5.51.
