## Overview
Through the use of the `/placebet <bet-numbers>` Slash Command, players can submit bets through discord without being online on the server. This article will guide users on how to use this powerful feature.

## Prerequisite
Players need **sufficient balance** in their **Betting Account** in order to place bets. To do that, players can deposit money from their in-game account into their betting account through the **LotterySix Main Menu** in-game. After that, they will be able to submit bets no matter whether they are online or not through discord.

## Inputting Bet Numbers
The `<bet-number>` argument in the Slash Command might seem confusing, here is how it works for each bet entry type.

**The same number cannot be chosen more than once in one set of bet numbers.**

### Single Entry
**Format: `<Number> <Number> <Number> <Number> <Number> <Number>`**

For example, if you want to choose the numbers **3 12 17 23 32 36**,<br>
the command would be **`/placebet 3 12 17 23 32 36`**

### Multiple Entry
**Format: `<Number> <Number> <Number> <Number> <Number> <Number> <Number> [Number...]`**<br>
*\*There must be at least 7 numbers*

For example, if you want to choose the numbers **3 5 12 17 20 21 23 32 36 37 39**,<br>
the command would be **`/placebet 3 5 12 17 20 21 23 32 36 37 39`**

### Banker Entry
**Format: `<BankerNumber> [BankerNumber...] > <SelectionNumber> [SelectionNumber...]`**<br>
*\*There must be at least 7 numbers in total (including both bankers and selections)*<br>
*\*The number of bankers must be between 1 - 5 (inclusive)*

For example, if you want to choose the numbers **3 17 20** as **bankers** and the numbers **1 6 12 39** as selections,<br>
the command would be **`/placebet 3 17 20 > 1 6 12 39`**

## Random Entry
You can place random entry bets exactly the way you could in-game, here is how it works for each bet entry type.

### Random Single Entry
**Format: `RAN/<Count>`**<br>
*\*Count must be one of the following: 1, 2, 5, 10, 20, 40, 50, 100*

For example, if you want to purchase 10 random single entries,<br>
the command would be **`/placebet RAN/10`**

### Random Multiple Entry
**Format: `RAN/<NumbersSize>/<Count>`**<br>
*\*Numbers Size must be at least 7*<br>
*\*Count must be one of the following: 1, 2, 5, 10*

For example, if you want to purchase 5 random multiple entries all containing 11 numbers each,<br>
the command would be **`/placebet RAN/11/5`**

### Random Banker Entry
**Format: `RAN/<BankerSize>/<SelectionSize>/<Count>`**<br>
*\*There must be at least 7 numbers in total (including both Banker Size and Selection Size)*<br>
*\*Banker Size must be between 1 - 5 (inclusive)*<br>
*\*Count must be one of the following: 1, 2, 5, 10*

For example, if you want to purchase 1 random multiple entry all containing 2 bankers and 7 selections each,<br>
the command would be **`/placebet RAN/2/7/1`**