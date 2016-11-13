### Format of the Trading Algorithm
```
// You can put any code you want. You just need to implement the stockUpdate method in AlgoTrader
AlgoTrader.stockUpdate = function(stock){
    // This is where you decide what to do with the stock
});
```

### AlgoTrainer

This is the object representing the state of the trading portfolio. It has the following attributes

- currentCash: The cash on hand
- stocksMap: A map of all the stocks, with the Ticker symbol as the key and Stock object as the value
- time: The current time + date
- trainingOnly: If the algorithm is not able to trade yet, and only currently training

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
- volume: The volume of stock traded the past hour
- VWAP: Volume Weighted Average Price
- TWAP: Time Weighted Average Price
- trades: The number of trades in the past hour

Methods:
- buy(quantity): Buys the quantity specified of this stock (is you have sufficient cash)
- sell(quantity): Sells the quantity specified of this stock (if you have enough stocks)