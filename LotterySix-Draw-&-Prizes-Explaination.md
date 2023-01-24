## Overview
**LotterySix** is inspired by the lottery game "[**Mark Six**](https://en.wikipedia.org/wiki/Mark_Six)" by the [**Hong Kong Jockey Club**](https://en.wikipedia.org/wiki/Hong_Kong_Jockey_Club).

Each LotterySix draw has seven prize divisions, ranging from the jackpot in the 1st division for matching all 6 main numbers to a fixed prize of $(N * 4) in the 7th division for matching just 3 of the main numbers drawn. Each draw also has fixed prizes in the 4th, 5th and 6th divisions respectively.

A single unit bet is the fixed amount set in the config, which defaults to $10. During each round, **6 distinct numbers are chosen at random**, with an **additional "special number"** after that.

Whilst the bottom four divisions are fixed prize amounts, the top three divisions all have prizes that vary depending on how much money ends up in the prize fund from bet sales and how many winners are in that division. The total prize fund for the division will be divided amongst all the winners of the division equally, with those that won using a partial unit investment winning their corresponding amount. The table below shows how the prize in each division is calculated.

**The total draw prize fund** is the **carry-over fund + amount of bet sales deduced * `TaxPercentage` set in the config** (defaults to 0.25). The prizes in the 4th, 5th, 6th and 7th divisions paid out are deduced from the **amount of bet sales**. **The total draw prize fund or the `LowestTopPlacesPrize` amount set in the config (whichever is higher)** is then split into the top three prize divisions: 45% for the 1st division, 15% for the 2nd division and the remaining 40% for the 3rd division.

## Prizes Allocation
Prize Tier | Numbers Matched | Prize Fund Allocation | Odds^
-- | -- | -- | --
1st | 6 | $(T * 45%) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/599235d09c80bdb57a55102b9da54dfa5ff29fe7)
2nd | 5 + Special Number | $(T * 15%) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/13ec1e119c67c07e666ce4d48495f87d48274b0e)
3rd | 5 | $(T * 40%) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/98d57e75f6a5935caa58d6e021af2acea7dfe9ee)
4th | 4 + Special Number | Fixed prize of $(N * 960) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/8c17ab546682dcfa7d87fd84f631192b0a0607ea)
5th | 4 | Fixed prize of $(N * 64) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/a0d4380d887d30ee30dac14c861747e45120a7a0)
6th | 3 + Special Number | Fixed prize of $(N * 32) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/061ac6d62bec0d386b2f7f7c454d81291c9cfb09)
7th | 3 | Fixed prize of $(N * 4) | ![i](https://wikimedia.org/api/rest_v1/media/math/render/svg/23c346a43f64bef9d8d64713be56b623bc69a332)

*^If `NumberOfChoices` in the config is set to 49, for example*<br>
*\*N refers to the fixed price of 1 unit bet*<br>
*\*T refers to the total draw prize fund*