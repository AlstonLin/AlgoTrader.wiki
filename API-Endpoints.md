### POST /api/algorithmSimulation

Example Request:

```
{
  "stocks": [
    {
      "company": "Google",
      "ticket": "GOOG",
      "industry": "IND"
    },
    {
      "company": "Yahoo",
      "ticket": "YHOO",
      "industry": "IND"
   }
  ],
  "startTime": "09/09/2014",
  "endTime": "09/30/2014",
  "startingCash": 500,
  "code": "AlgoTrader.stockUpdate = function(stock){stock.sell(1);stock.buy(1);};"
}
```

Example Response:

TODO: Utkarsh Finish This