### Economy
For the economy related Molang functions, you can specify the economy mod to use. The mod will still load even if an integration is not found, but some functions will not work. The Identifier found below is put in place of the `<PROVIDER>` field. An example is provided below:<br><br>
`q.player.deposit_economy("<PROVIDER>", <AMOUNT>[, "<CURRENCY:ID>"])` <br>
`q.player.deposit_economy("IMPACTOR", 100.0, "impactor:coins")`<br>
#### Economy Types
The following are the different types of Economy Integrations supported.
| Identifier | Mod                                           |
|------------|-----------------------------------------------|
| IMPACTOR   | [Impactor](https://modrinth.com/mod/impactor) |
| PEBBLES    | Pebbles Economy                               |
| COBBLEDOLLARS | [CobbleDollars](https://modrinth.com/mod/cobbledollars) |
| BECONOMY | [BEconomy](https://modrinth.com/mod/beconomy) |