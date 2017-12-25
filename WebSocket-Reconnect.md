All WebSockets will now reconnect automatically. No extra code is required

You can also disable this behavior:

```js
binance.options({
	'APIKEY': '<your key>',
	'APISECRET': '<your secret>',
	'reconnect': false
});
```