# Daraja Mock Server

Test your M-PESA integration in CI without touching Safaricom's sandbox. This
action starts [`@bytegigs/daraja-mock`](https://www.npmjs.com/package/@bytegigs/daraja-mock),
a local Daraja API that answers like the real one, sends real callbacks to your
app, and lets you choose each payment's outcome with the phone number.

The sandbox is slow, rate-limited and sometimes down. The mock answers in
milliseconds, needs no credentials, and makes every failure case reproducible.

## Usage

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - id: daraja
        uses: ByteGigs-Labs/daraja-mock-action@v1
      - run: npm test
        env:
          DARAJA_BASE_URL: ${{ steps.daraja.outputs.url }}
          DARAJA_CONSUMER_KEY: mock-consumer-key
          DARAJA_CONSUMER_SECRET: mock-consumer-secret
```

Point your Daraja client at `DARAJA_BASE_URL` instead of
`https://sandbox.safaricom.co.ke`. Use the sandbox's public shortcode `174379`
and passkey as usual.

## Choose the outcome with the phone number

| Phone number | What happens |
|---|---|
| `254700000001` | The customer cancels (result code 1032) |
| `254700000002` | Balance too low (1); B2C fails for insufficient funds |
| `254700000003` | The phone can't be reached (1037) |
| `254700000004` | Wrong PIN (2001) |
| `254700000005` | Paid, but the callback never arrives; B2C times out in the queue |
| Any other valid number | Paid |

The mock covers STK Push and STK Query, C2B register and simulate, B2C, B2B,
reversal, transaction status, account balance and Dynamic QR. Results for the
asynchronous APIs are posted to your `ResultURL`, just like Daraja.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `port` | `4010` | Port the mock listens on |
| `callback-delay-ms` | `1500` | How long the simulated customer takes to answer |
| `allow-http` | `localhost` | Which `http://` callback URLs to allow: `never`, `localhost`, or `always` (for service containers) |
| `consumer-key` | `mock-consumer-key` | Consumer key the mock accepts. Never use a real one |
| `consumer-secret` | `mock-consumer-secret` | Consumer secret the mock accepts. Never use a real one |
| `source` | `@bytegigs/daraja-mock@0.2.0` | The mock package to run, pinned for reproducible builds |

## Outputs

| Output | Example |
|---|---|
| `url` | `http://127.0.0.1:4010` |

## Requirements

Node.js 20 or newer on the runner (GitHub-hosted runners have it). The mock
listens only on `127.0.0.1`, so nothing outside the job can reach it.

## Clients

Typed clients for TypeScript, Python, PHP, Kotlin and Swift, built from a
sandbox-verified OpenAPI spec, live in
[daraja-openapi](https://github.com/ByteGigs-Labs/daraja-openapi).

## License

Apache 2.0. See [NOTICE](NOTICE). M-PESA, Daraja and Safaricom are trademarks
of Safaricom PLC; this project is independent and not endorsed by Safaricom.
