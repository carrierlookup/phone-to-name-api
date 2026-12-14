# Node.js example

Node.js 18+ (built-in `fetch`), no dependencies.

```sh
export CARRIERLOOKUP_API_KEY=YOUR_API_KEY
MODE=single node client.js
```

`MODE` is one of `single`, `batch`, `bulk`. Optional environment variables: SERVICE_TYPE, IDENTIFIER, IDENTIFIERS, FILE, COUNTRY, TASK_ID, API_BASE_URL.
If MODE is omitted, the client uses bulk mode.
Keep the key on a trusted server and never commit it.
