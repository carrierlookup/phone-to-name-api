# PHP example

PHP 8 with the curl extension.

```sh
export CARRIERLOOKUP_API_KEY=YOUR_API_KEY
MODE=single php client.php
```

`MODE` is one of `single`, `batch`, `bulk`. Optional environment variables: SERVICE_TYPE, IDENTIFIER, IDENTIFIERS, FILE, COUNTRY, TASK_ID, API_BASE_URL.
If MODE is omitted, the client uses bulk mode.
Keep the key on a trusted server and never commit it.
