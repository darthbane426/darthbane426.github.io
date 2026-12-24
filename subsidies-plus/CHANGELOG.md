# Subsidies+ changelog

The full changelog, shown on https://darthbane426.github.io/subsidies-plus/#changelog (the site's build.py copies this
file; the "Unreleased" section stays off the page until it gets its version number). The mod.io changelog is short:
the new subsidies, then "Tweaks and bug fixes" with a link to the page.

## 2.0.1
### Subsidy reputation
- Declining an offer or letting it run out no longer costs subsidy reputation, also in games already running.
- New setting "Reputation loss for declined offers", off by default. On, a declined offer costs 0.5 points and one left to run out 0.25, as in 2.0.0.

## 2.0.0
### New subsidies
- Forgotten Town: a town nobody has served for five years asks to come back to life. Carry its people, bring the goods it starts asking for and help it grow 1, 2 or 3 levels. Offered once you serve at least a third of the towns.
- Forgotten Town: Industry: 12 to 24 months after a Forgotten Town is fulfilled, the revived town gets a factory of its own, two on Hard. Supply it and deliver its goods to the town and, from Medium, to a second town. Only factories whose inputs are made on the map. A failure costs twice the price of the factories plus the fine.

### Subsidy reputation
- New subsidy reputation with five levels. Every subsidy of the game counts, also the base game's and other mods'.
- A fulfilled subsidy brings 1, 2 or 3 points by its difficulty, a failed one costs 6, 7 or 8.
- A declined offer costs 0.5 points, an offer left to run out 0.25. A subsidy that ends without a fine costs nothing.
- Levels 2 to 5 start at 20, 40, 60 and 80 points. Points stop at 90.
- Each level brings its own subsidy types, none comes earlier.
- Level 1: the four base game subsidies, Rail Connection, Industry Expansion, New Market and Tram Network.
- Level 2: Prospecting Contract, Eco Contract, Industry Partnership, Transfer Hub and Farm Settlement.
- Level 3: Traffic Relief, Investment Contract, Regional Network, Forgotten Town, Fishing Settlement and Workers' Settlement.
- Level 4: Non-stop Express, World Exposition, Forgotten Town: Industry, Island Settlement and Railway Settlement.
- Level 5: Highway Concession and Mountain Settlement.
- The company rank no longer holds back any type, the settlements included.
- A new level reached for the first time is celebrated: "Time to Celebrate!" with the new subsidy types and the office module the level unlocks. A click opens the Subsidy Manager at that level. The game's Celebrations setting turns it off.
- A lost level shows a short note.
- A game saved before 2.0.0 starts at level 2 with company rank Mechanic and up, at level 3 with Coordinator and up, else at level 1.

### Difficulty
- Every offer is Easy, Medium or Hard. A Hard task asks for more or gives less time.
- Money and fines follow the difficulty: 0.75 times on Easy, 1.5 times on Hard.
- The difficulty is the same task on every subsidy risk setting. A higher risk only makes Hard offers likelier, and so does every running subsidy beyond the first.
- A Hard reward of double income lasts 1.5 times as long: Prospecting Contract, Investment Contract, Forgotten Town: Industry, Regional Network and Rail Connection.
- The subsidy window and the Subsidy Manager show the difficulty as a scale Easy – Medium – Hard. Hard and the numbers that make it hard are amber.

### Difficulty by type
- Rail Connection: Easy between neighbouring towns, 10 % of the smaller town's residents in 30 to 36 months. Medium 25 % in 24 to 36 months. Hard between towns farther apart with at least 300 residents each, 55 % in 18 to 24 months.
- Tram Network: 2, 3 or 4 tram stops, rides of 15, 35 or 75 % of the residents; double income lasts 0.75, 1 or 1.5 times as long (18 or 45, 24 or 60, 36 or 90 months). A town with a tram line of 2 stops already has trams and gets no offer.
- Industry Expansion: the difficulty follows the boosts the industry needs, 1, 2 or 3 and more. On Medium and Hard all boosts run together for a month in a row.
- New Market, Prospecting Contract, Eco Contract, Industry Partnership and Investment Contract: the target is 15, 40 or 75 % of what can be delivered.
- Eco Contract: double income for 45, 60 or 90 months.
- Industry Partnership: the better vehicles last 9, 12 or 18 months.
- Transfer Hub: 2, 2 to 3 or 3 towns, transfers of 3, 10 or 25 % of the smallest town's residents, double income for 18 to 27, 24 to 36 or 36 to 54 months.
- Traffic Relief: raise the traffic rating by 15, 20 or 25 points and hold it for 30, 60 or 90 days.
- Regional Network: 3, 3 to 4 or 4 towns. Rides between each pair follow 15, 25 or 35 % of the smaller town's residents, times 2 divided by the number of towns.
- Non-stop Express: passengers of 10, 20 or 40 % of the smaller town, double income for 5, 7 or 10 years.
- World Exposition: visitors from at least 3, 4 or 5 other towns, 5, 10 or 18 % of the residents of the 6 nearest towns.
- Highway Concession: towns under 8 km, 8 to 12 km or 12 km and more apart. The concession pays 10, 20 or 40 % above building and upkeep.
- Settlements: Easy grows one level less, Hard one level more. Never below Hamlet: an Easy offer there gets 1.5 times the time.
- Mountain Settlement: Hard stays a Hamlet with three quarters of the time.
- Railway Settlement: train passengers of 5, 10 or 20 % of the smaller town.
- Workers' Settlement: workers of 30, 50 or 60 % of the settlement's residents.

### Subsidy Office
- New landmark Subsidy Office in the Landmarks menu, one per game. It grows through Configure in four modules: Entrance Hall, Superstructure, High Wing and External Lifts.
- Each module comes in a look until 1960 and one from 1960. From 1960 only the modern modules are offered. A module never comes in an older look than the one below it.
- Each module lets one more subsidy run at once, up to your subsidy reputation level. Module 2 needs level 2, module 3 level 3, module 4 level 4.
- A module above a lost level stays standing but does not count.
- Modules cost 5, 7, 9 and 11 million. The office has no maintenance and employs 6 workers per module.
- The office window shows how many more subsidies it lets run.

### Settings
- New setting "Subsidies at a time": how many subsidies can run at once before the Subsidy Office, 2 to 7, 4 by default. Each counted office module adds one.
- Below 5, new offers stop while that many run and come again about a day after one ends. Above 5 offers keep coming up to the limit.
- New setting "Settlements at a time": 1 to 4 or No limit, 2 by default. Offered and running settlements count.
- "Subsidies+ frequency": with Rare, Normal and Often about 30, 50 and 70 % of all offers come from the new subsidy types.
- New switches for Forgotten Town and Forgotten Town: Industry.

### Subsidy Manager
- New Subsidy Manager, opened by its button in the mod button row at the top left. It shows every subsidy of the game, also other mods', in three tabs.
- Reputation: the five levels as the ranks of the company window, how many subsidies can run at once, how points work and a few tips.
- Each level's card shows its office module and its new subsidy types. A type's detail tells what Easy, Medium and Hard ask for.
- Subsidies: offers, running and fulfilled subsidies with their progress, time and money. The tab counts the running ones against the most at once.
- History: the last 200 subsidies that ended, with the outcome, the date, the reputation points and the money.
- A subsidy's detail shows its task, its progress and what it brings on acceptance, fulfilment and failure, with the reputation points.
- "How to fulfil" lists the steps of an offer or a running subsidy with its numbers, and a tip.
- Accept, Decline, Show on map and the subsidy window are in the detail.

### Subsidy window
- The window of every Subsidies+ subsidy and base game copy is built from the game's own cards.
- The task is drawn as a route: places as tiles, an arrow with the amount to carry. A tile moves the camera, a name opens the town or industry.
- A place the subsidy founds or builds has a purple frame and "NEW".
- A task in steps shows them as a checklist.
- On Fulfillment and On Failure show the reputation points.
- The "i" button opens the subsidy's detail in the Subsidy Manager.
- A running subsidy can buy more time once: a quarter of its deadline, for half its fine and at most a quarter of its money. It also costs the reputation points its fulfilment brings. The button "Extend by …" is in the window and in the Subsidy Manager.
- Top bar: a fulfilled subsidy's tile is dark green, the time left runs along the tile's edge.
- A subsidy that doubles income shows in the window of each line and vehicle that gets the bonus.
- Regional Network lists each pair of towns with its own target.

### Base game subsidies
- Connect Towns, Supply Industry, Supply Town and Transport Workers come as copies with a difficulty and clearer progress. The base game no longer offers them at random. Missions and running ones from older saves work as before.
- Easy, Medium and Hard ask for the amount and time of the game's lowest, normal and highest subsidy risk.
- Connect Towns: towns under 4 km, 4 to 10 km or 10 km and more apart. Not offered between towns a passenger line already joins.
- Connect Towns shows its two steps, the line and the first passenger.
- Transport Workers: the nearest town under 1.5 km, 1.5 to 3 km or 3 km and more away. Not offered for an industry a Workers' Settlement serves.
- Transport Workers: the money follows the number of workers and the distance of the nearest town. Its progress shows "Workers: 3 / 10".
- Supply Town: Easy up to 30 units, Medium 31 to 74, Hard 75 and more.
- Supply Industry and Supply Town name the cargo in their progress.
- Supply Industry: with several cargos the arrow says "any of …", all of them count toward one total.

### Settlements
- Settlement offers come at least a year apart, and not within half a year after an open settlement ends.
- A settlement offer shows the growth and the reputation the new town gets.
- Settlement sites keep 350 m from railway tracks, Railway Settlement excepted.
- Island Settlement: the site keeps 800 m from every industry.
- Farm Settlement: its farms stand 900 to 2500 m from the settlement, at least 1200 m from other towns and 150 m from streets and tracks.
- Streets taken away with a town that could not stay are built back.

### Other changes
- A declined target comes back at most once, and only when its type has no other.
- Two offers in a row are not of the same Subsidies+ type while another one can come.
- Investment Contract: only factories whose inputs are made on the map. The offer names the factory and its inputs.
- Industry Partnership and Eco Contract: with several goods the offer says that any mix of them counts.
- Other mods can keep their industries out of Subsidies+ with subsidiesPlus = { exclude = "all" } or subsidiesPlus = { excludeTypes = { "new_market" } } in the updateScript params of their construction.
- The game log no longer gets timing lines.

### Fixes
- Rail Connection: no offer for towns grown into each other. The town centres are at least 2 km apart.
- Regional Network: an offer no longer shows several of its towns as one and the same town.
- Settlements are named from the map's list of town names, not from a list by the game's language.

## 1.3.3
### Fixes
- Workers' Settlement: it is offered only for industries nobody works at yet. An industry where residents of other towns hold jobs, or where your lines brought workers within the last two years, is left out of the group, as the new town's residents could not get those jobs (new offers).

## 1.3.2
### Fixes
- Settlements (Island, Mountain, Fishing, Farm and Railway Settlement) now pay the money their offer promises on acceptance; it was never paid, though a failed founding took it back. A running settlement accepted before gets it once when the game is loaded.
- Mountain Settlement: a town the game spreads down the slopes (parts of it far from the mountain top) is removed right after the founding, the offer ends without a fine, and that site is never offered again. Mountain sites now need room for the whole town on the top, and the roomiest come first.
- Mountain and Farm Settlement: a mine or farm that could not be built is tried again after a few moments instead of a game day, which never passed while the game was paused.
- Before a settlement is founded, its subsidy window names the nearest town as "near …", not as if it were the settlement.

## 1.3.1
### Fixes
- Workers' Settlement: the new town is founded big enough for its industries, and the workers it has to send follow its size: at most half of its residents in all, shared by the industries and fixed once the town has residents. Running contracts get their numbers on the next check.
- Workers' Settlement: the money follows the number of industries: a group of 2 pays 20 % less than one of 3, a group of 4 20 % more; the fine follows it (new offers).
- Transfer Hub: the transfers it asks for follow the smallest of the towns whose passengers change at the hub (the towns it already reaches, then the nearest), not the hub town; the number is fixed with the offer (new offers).
- World Exposition: the visitors it asks for follow the residents of the 6 towns nearest the host, where they come from. It runs 18 months instead of 12, time to build the lines; visitors and the marketing campaign count from the day you accept (new offers).
- Railway Settlement: the train passengers it asks for follow the smaller of the two towns, the same number for each town (new offers).
- Tram Network and New Market: the fine is at most three quarters of the money reward; Tram Network with income only has half the former fine (new offers).
- Regional Network: the time follows the number of towns, 30 to 42 months for 3 towns and 42 to 54 for 4; a network of 4 towns pays a quarter more money (new offers).
- Regional Network: each town pair shows in its bar whether it is connected, instead of a list in the text, so the whole window fits again.
- Subsidy windows with progress bars scroll when they are taller than the screen, instead of squeezing the window and drawing the time bar upside down.

## 1.3.0
### New subsidies
- Island Settlement: a new mostly residential settlement on an empty island; ten years to grow into a Large Hamlet.
- Mountain Settlement: a new mining settlement high in the mountains with a mine nearby (50 % chance of a second one if there is room); seven years to grow into a Hamlet.
- Fishing Settlement: a new settlement on the coast by fishing grounds nobody serves; it buys fish from the start. Ten years to grow into a Large Hamlet.
- Farm Settlement: a new farming settlement with a crop farm nearby and a second farm if there is room; it buys vegetables from the start. Seven years to grow into a Large Hamlet.
- Railway Settlement: a new town halfway along your train line between two towns; help it grow into a Hamlet in five years and carry passengers by train between it and each town.

### Settlements
- Settlements no longer come in the normal subsidy rounds: one shared timer offers one at a time, every 36, 24, 12 or 6 months by the game's subsidy setting (×1.5 on Rare, ×⅔ on Often). A site comes back after 60 months at the earliest.
- New setting "Settlement subsidies": Off switches every settlement type off, whatever their own switches say.
- A settlement offer puts a survey tripod with a flag on the spot of the new town; the offer shows in the top bar and takes the camera there.
- Workers' Settlement: the offer shows arrows from the site of the new town to the industries its residents will work at.
- Workers' Settlement: the new town is named after its industries' town, such as "New Goldville".
- Workers' Settlement: 30 to 45 months to fulfil instead of 24 to 36. Half again as much money, a third of it upfront, and a fine of three quarters of the reward instead of over three times it. 20 to 40 % reputation in the new town when fulfilled; on failure it takes 50 to 100 % there and nothing in the nearest town (new offers).
- Workers' Settlement: a new icon (houses with a plus), shared with the new settlements.

### Other changes
- Subsidies+ types come up a bit more often on every frequency setting.
- Tram Network: no more reward of money alone. It is either double income on tram rides within the town for five years, or about a third of the former money with double income for two years.
- Regional Network pays 50 % more money (upfront and on completion); its fine stays the same.
- Rail Connection: only between towns of at least 200 residents each.
- Non-stop Express: the offer tells how many passengers the express has to carry.
- Industry Expansion: the task shows a workers icon next to the boosters when the industry needs workers.
- New Market: when several industries make the good, the offer names the one nearest the town.
- The game log (stdout.txt) gets a monthly line on why each type was or was not offered, and timing lines to trace lag.

### Fixes
- Workers' Settlement: an error of the game while the town is founded no longer stops all subsidies; the subsidy ends without a fine and the upfront money goes back.
- Industry Expansion: offered only when every booster cargo the industry needs has an industry on the map that can make it, whether it runs or not.
- Rail Connection and Highway Concession: a contract left with the same town twice ends without a fine, as the Non-stop Express does.
- Non-stop Express and Highway Concession: the warning about a broken express or highway also closes when it came up after the game was loaded.

## 1.2.2
- Non-stop Express, Rail Connection, Highway Concession: a contract that ended up with the same town twice is now repaired back to its two towns instead of being ended; also contracts from saves already affected.

## 1.2.1
- Fixed a crash when opening a Non-stop Express subsidy that showed the same town twice; such a contract now ends without a fine.

## 1.2.0
- Larger subsidy types now unlock with your company rank: most from Mechanic, the biggest ones (Workers' Settlement, World Exposition, Non-stop Express, Highway Concession) from Coordinator. New companies get more of the game's easier subsidies.
- Delivery contracts no longer stop counting after an invalid delivery event.
- Income bonuses of several subsidies no longer cancel each other out.
- New Market: in a small town whose district asks for nothing yet, the delivery target now follows the town's size.
- Eco Contract: now offered only near towns whose pollution really reaches 65 dB; before, almost every town qualified.
- Highway Concession: a finished highway is no longer missed when two exits lead into the same access road.
- Industry Partnership: two partnerships with the same factory each keep their perk; the first one ending no longer takes the second one's perk.
- Industry Partnership, Eco Contract, Industry Expansion: the game no longer closes the contract's factory while the contract runs.
- Industry Partnership, Eco Contract, Industry Expansion: accepting one at some factories no longer crashes the game.

## 1.1.1
- New Market: no longer offered for a district that already asks for three kinds of goods.

## 1.1
- New subsidy: Non-stop Express, a train with stops only in two distant towns.
- New subsidy: Highway Concession, a highway between two distant towns, paid monthly for 12 years.
- New subsidy: Industry Partnership, an unserved factory pays with better vehicles.
- New docs page with the full rules of every subsidy.
- Investment Contract: goods from the new factory now count (they did not count at all before).
- Eco Contract: goods carried through a warehouse count once.
- Targets now follow what the factory can make and what the town takes in; rewards and fines grow with the target.
- Prospecting Contract pays less, as it is the easier job.
- Regional Network: every pair of towns has its own goal and progress bar; part of the money comes on acceptance.
- Workers' Settlement: part of the money comes on acceptance.
- New Market: only one per town at a time.
- Subsidies now show at the industry window and on the map for Eco Contract, Industry Partnership and Industry Expansion.
- Passenger subsidies show their target in the task row.
- Shorter offer texts.

## 1.0
- First beta release.
