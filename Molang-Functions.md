CobblemonNPCUtils provides the ability to access and check player's economy balances from a Molang script! A variety of Economy Providers are supported, check the list [here](https://github.com/PokeSkies/CobblemonNPCUtils/wiki/Supported-Economies). 

# Get Player Balance
`q.player.balance_economy("<PROVIDER>"[, "<CURRENCY:ID>"])`
This Molang Function will return a player's balance in the form of a Double from the specified Economy Provider. Optionally, a currency can be provided to specify which currency you want to check. If one is not provided or if the Economy Provider does not have multiple currencies, the default primary one for the provider will be used.

### Example Uses:
- `q.player.balance_economy("IMPACTOR")`
- `q.player.balance_economy("IMPACTOR", "impactor:coins)`
- `q.player.balance_economy("COBBLEDOLLARS")`