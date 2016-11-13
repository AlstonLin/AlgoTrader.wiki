#### Momentum based strategy

```
let lastFour = {
};

AlgoTrader.stockUpdate = function(stock){
  if (!lastFour[stock.ticker]){
  	lastFour[stock.ticker] = [];
  }
  lastFour[stock.ticker].push(stock.price);
  if (lastFour[stock.ticker].length > 4){
    lastFour[stock.ticker].shift();
    let increases = 0;
    let prev = lastFour[stock.ticker][0];
    for (let i = 1; i < 4; i++){
      if (lastFour[stock.ticker][i] > prev){
      	increases++;
      }
      prev = lastFour[stock.ticker][i];
    }
    if (increases == 0){
    	stock.sell(stock.quantityOwned);
    } else if (increases == 2){
     	stock.buy(2);
    }
  }
};
```