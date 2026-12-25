<div align="center">

# Booty Bay Backroom

**The Black Market: rare goods, open bids, no questions.**

![Status](https://img.shields.io/badge/status-beta-E9B95C)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

Goblin auctioneers in Booty Bay, Gadgetzan and Everlook sell rare items to the highest bidder. The gold leaves the game.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 💎 | **Stocks itself** | Offers items that really drop on the server. No table has to be filled |
| 📜 | **Your own offers** | Rows in `blackmarket_template` always come first |
| ⏳ | **Fair bidding** | A late bid extends the auction, and outbid players get their gold back by mail |
| 🔁 | **Safe over restarts** | An auction that ends while the server is off still reaches its winner |
| 📣 | **Announcements** | For deliveries and sales, each with its own switch |

## Commands

| Command | Who | Effect |
|---|---|---|
| `.blackmarket list` | players, next to an auctioneer | shows the auctions |
| `.blackmarket bid <number> <gold>` | players, next to an auctioneer | places a bid |
| `.blackmarket status` | game masters | auctions, stock and next delivery |
| `.blackmarket deliver` | game masters | fills up now |

## What it needs

- Core hooks from [pull request 674](https://github.com/Karrz1/ForeverCore/pull/674)

## Install

The branch [dev-ForeverCore](https://github.com/OxideGer/ForeverCore/tree/dev-ForeverCore) already contains this module and everything it needs. With it, start at step 2.

1. Copy `src` and `tests` into your ForeverCore source folder
2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_BLACK_MARKET=1 ...
   ```

3. In `worldserver.conf.d`, rename `black_market.conf.dist` to `black_market.conf` and set:

   ```ini
   BlackMarket.Enable = 1
   ```

Prices, places and the kinds of items are in the same file. No database changes.

## State

Played on a beta server with the game client. Not tested: every game master command in the client, and a market running for weeks.

- Market prices are used only with [ForeverCore-AuctionHouseBot](https://github.com/OxideGer/ForeverCore-AuctionHouseBot). Without it, prices follow the item level

## More details

- [BlackMarket](src/modules/BlackMarket/README.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code. Based on the Black Market of TrinityCore, rebuilt as a module.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
