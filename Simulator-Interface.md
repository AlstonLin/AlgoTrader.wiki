### Format of the Trading Algorithm
```
// You can put any code you want. You just need to implement the stockUpdate method in AlgoTrader
AlgoTrader.stockUpdate = function(stock){
    // This is where you decide what to do with the stock
});
```

### AlgoTrader

This is the object representing the state of the trading portfolio. It has the following attributes

- currentCash: The cash on hand
- stocks: A list of all the possible Stock objects that are in the market

### Stock

This is an Object representing any Stock

Attributes:

- quantityOwned: The amount of stock the portfolio owns
- ticker: The Ticker Symbol
- name: The name of the Company
- industry: The industry of that this stock belongs to
- price: The price of the stock
- dailyHigh: The daily high price of the stock
- dailyLow: The daily low price of the stock