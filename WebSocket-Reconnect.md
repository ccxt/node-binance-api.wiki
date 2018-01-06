All WebSockets will now reconnect automatically. No extra code is required

You can also disable this behavior:

```js
binance.options({
	'APIKEY': '<your key>',
	'APISECRET': '<your secret>',
	'reconnect': false
});
```

You can store a reference to each `ws` object:
```js
// List all endpoints
let endpoints = binance.websockets.subscriptions();
for ( let endpoint in endpoints ) {
	console.log(endpoint);
	//binance.websockets.terminate(endpoint);
}
```

Now you can terminate each websocket endpoint by the id:
```js
binance.websockets.terminate('ethbtc@kline_1m');
```