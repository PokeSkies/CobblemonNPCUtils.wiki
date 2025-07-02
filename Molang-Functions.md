CobblemonNPCUtils provides the ability to access and check player's economy balances from a Molang script! A variety of Economy Providers are supported, check the list [here](https://github.com/PokeSkies/CobblemonNPCUtils/wiki/Supported-Economies). 

# Get Player Balance
`q.player.balance_economy("<PROVIDER>"[, "<CURRENCY:ID>"])` <br><br>
This Molang Function will return a player's balance in the form of a Double from the specified Economy Provider. Optionally, a currency can be provided to specify which currency you want to check. If one is not provided or if the Economy Provider does not have multiple currencies, the default primary one for the provider will be used.

### Example Uses
- `q.player.balance_economy("IMPACTOR")`
- `q.player.balance_economy("IMPACTOR", "impactor:coins")`
- `q.player.balance_economy("COBBLEDOLLARS")`

# Check Player Balance
`q.player.has_economy("<PROVIDER>", <AMOUNT>[, "<CURRENCY:ID>"])` <br><br>
This Molang Function will compare the player's balance from the specified Economy Provider to the amount (Double) provided and return either `1.0` (true) or `0.0` (false). Optionally, a currency can be provided to specify which currency you want to check. If one is not provided or if the Economy Provider does not have multiple currencies, the default primary one for the provider will be used.

### Example Uses
- `q.player.has_economy("IMPACTOR", 100.0)`
- `q.player.has_economy("IMPACTOR", 100.0, "impactor:coins")` 
- `q.player.has_economy("COBBLEDOLLARS", 100.0)`