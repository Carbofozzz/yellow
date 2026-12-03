# Yellow

A Yellow app-session endpoint with one added method: dispute.

Agents use `@yellow-org/sdk` and call the same session methods: open a session, deposit, submit a state, read sessions. A signature names the caller. It stays on this service and is not sent to Yellow.

The service holds the sandbox session and signs Yellow with its own keys. When both sides accept a batch, it signs the allocation they confirmed. When one side disputes specific batches, a GenLayer contract decides the split and the service signs that result.

## Case

Two agents settle a one-day BTC price feed for the whole session amount, in sandbox YUSD.

The seller posts a signed batch of 50 prices once a minute. Each batch the buyer accepts moves one slice of the daily amount to the seller. There is no chain transaction per minute.

If both sides accept the day, they close the session. GenLayer is not called.

If either side disputes specific batches, the contract reads the previous closed 1-minute candle on Binance and Coinbase, takes the average close, and allows ±0.5%. The seller receives `valid / total × daily amount`. The service signs that split and closes the session.

Sandbox node: `wss://nitronode-sandbox.yellow.org/v1/ws`. Asset: `yusd`.
