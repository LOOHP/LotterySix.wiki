## Config Placeholders
Some placeholders can be used universally in the config if the field supports it.<br>
**PlaceholderAPI placeholders can also be used in those fields.**

For placeholders with a `<SimpleDateFormat>`, please read the [SimpleDateFormat](http://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) Javadoc page about possible formats.

### Current Game Placeholders
These placeholders can be used in the config **if that config field parses placeholders for the currently active game** of LotterySix.
```
{Now}
{Now_<SimpleDateFormat>}
{GameNumber}
{GameNumberRaw}
{SpecialName}
{Date}
{Date_<SimpleDateFormat>}
{NumberOfChoices}
{PricePerBet}
{TotalBets}
{PrizePool}
{FIRSTOdds}
{SECONDOdds}
{THIRDOdds}
{FOURTHOdds}
{FIFTHOdds}
{SIXTHOdds}
{SEVENTHOdds}
{BetPlayerNames}
{<number>LastDrawn}
{<number>TimesDrawn}
```

### Previous Game Placeholders
These placeholders can be used in the config **if that config field parses placeholders for previously completed games** of LotterySix.
```
{Now}
{Now_<SimpleDateFormat>}
{GameNumber}
{GameNumberRaw}
{SpecialName}
{Date}
{Date_<SimpleDateFormat>}
{NumberOfChoices}
{PricePerBet}
{TotalBets}
{TotalPrizes}
{FirstToThirdPlaceWinnersCount}
{FirstNumber}
{SecondNumber}
{ThirdNumber}
{FourthNumber}
{FifthNumber}
{SixthNumber}
{FirstNumberOrdered}
{SecondNumberOrdered}
{ThirdNumberOrdered}
{FourthNumberOrdered}
{FifthNumberOrdered}
{SixthNumberOrdered}
{SpecialNumber}
{BetPlayerNames}
{FIRSTPlayerNames}
{SECONDPlayerNames}
{THIRDPlayerNames}
{FOURTHPlayerNames}
{FIFTHPlayerNames}
{SIXTHPlayerNames}
{SEVENTHPlayerNames}
{FIRSTOdds}
{SECONDOdds}
{THIRDOdds}
{FOURTHOdds}
{FIFTHOdds}
{SIXTHOdds}
{SEVENTHOdds}
{FIRSTPrize}
{SECONDPrize}
{THIRDPrize}
{FOURTHPrize}
{FIFTHPrize}
{SIXTHPrize}
{SEVENTHPrize}
{FIRSTPrizeCount}
{SECONDPrizeCount}
{THIRDPrizeCount}
{FOURTHPrizeCount}
{FIFTHPrizeCount}
{SIXTHPrizeCount}
{SEVENTHPrizeCount}
{<number>LastDrawn}
{<number>TimesDrawn}
```