## This page explain how web sockets are structure in the project.

### Server
Has connection to the following exchange sockets clients:
* Binance
* Coinbase
* Kraken

**Binance**
> ws://localhost:8080/websockets?name=binance

* **Datastruture**: BinanceAllMarketUpdate
* **Event**: binanceAllMarketUpdate

Returns the symbol and close price for every market.<br/>
It only contains the values from markets that change from the previous close value.<br/>
Thus if a market was low trade volume, the last close price may take some time to arrive.<br/>
***