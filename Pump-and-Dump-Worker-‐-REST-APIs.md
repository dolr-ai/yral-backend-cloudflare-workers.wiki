# Pump and Dump REST APIs provided by CF worker

## Endpoint

Production: `https://yral-pump-n-dump.go-bazzinga.workers.dev`

## Keywords

### `user_canister`

The Principal of the Individual User Canister of the user

### `<Nat>`

BigInt with arbitrary precision.
Encoded to JSON as a list of 32-bit integer values in Big Endian encoding.

Converting Serialized Nat to JS BigInt:
```js
// example serialized Nat
const serNat = new Uint32Array([4287376357, 1545550479, 1899923286, 2650316877, 1093695726, 3642517341, 460737271, 353909615]);
const rawBuf = Buffer.copyBytesFrom(serNat);
rawBuf.reverse();
// 9541384348283910805409250845774078305417477210061026956453512132438522604517n
const bigIntVal = BigInt(`0x${rawBuf.toString("hex")}`);
```

Converting JS BigInt to Serialized Nat:

```js
function bufferToUint32ArrayPadded(buffer) {
  const remainder = buffer.length % 4;
  if (remainder === 0) {
    return new Uint32Array(buffer.buffer, buffer.byteOffset, buffer.length / 4);
  }

  // Create a new Buffer with padding
  const paddedLength = buffer.length + (4 - remainder);
  const paddedBuffer = Buffer.alloc(paddedLength);
  buffer.copy(paddedBuffer);

  return new Uint32Array(paddedBuffer.buffer, paddedBuffer.byteOffset, paddedLength / 4);
}

function bigintToHexPadded(value) {
  let hex = value.toString(16); // Convert to hex
  if (hex.length % 2 !== 0) {
    hex = '0' + hex; // Pad to even length
  }
  return hex;
}

const bigIntVal = BigInt("9541384348283910805409250845774078305417477210061026956453512132438522604517");
let rawBuf = Buffer.from(bigintToHexPadded(bigIntVal), "hex")
rawBuf.reverse()
const serNat = Array.from(bufferToUint32ArrayPadded(rawBuf))
console.log(serNat)
```

### `e8s`

```
1 DOLR = 10^8 e8s
100 CENTS = 1 DOLR
=> 1 CENTS = 10^6 e8s
```

### `game_canister`

Principal of the canister of the CreatorDAO token’s creator

### `token_root`

the Principal of the “SNS Token Root” of the specific CreatorDAO token

### `<Yral Signature>`

JSON encoded signature from https://github.com/yral-dapp/yral-identity-ts/pkgs/npm/identity

## APIs

### Balance Info

```http
GET /balance/:user_canister
```

Balance Info for the user

Return type:
```jsonc
{
  // amount of cents airdropped till date, e8s
  "net_airdrop_amount": /*<Nat>*/,
  // amount of cents in user's wallet, e8s
  "balanace": /*<Nat>*/,
  // amount of cents the user can withdraw, e8s
  "withdrawable": /*<Nat>*/
}
```

### Net Earnings

```http
GET /earnings/:user_canister
```

Amount of Cents the user has earned throughout their lifetime


Return type:
e8s, BigInt encoded as Base 10 string

### Net Game Count

```http
GET /game_count/:user_canister
```

This is the total number of games the user has played till date, this also includes ongoing games that the user is playing

Return type:
an integer encoded as base 10 string

### Bet Information for a given token and the current round

```http
GET /bets/:game_canister/:token_root/:user_canister
```

The number of times the user has betted on pump, dump, given a token. The number returned is only valid for the current running round

Return type:
```jsonc
{
  // some integer
  "pumps": 32,
  // some integer
  "dumps": 13,
}
```

### Pending Games

```http
GET /uncommitted_games/:user_canister
```

Pending games that are not committed to the user's canister

Return type:
```jsonc
// list of uncommitted games
[
  // A completed game
  {
    "Completed": {
      "pumps": 32,
      "dumps": 13,
      // CENTS won from this round, e8s
      "reward": /*<Nat>*/,
      "token_root": /*<Principal, string encoded>*/,
      // Either "Pump" or "Dump", the overall sentiment for the round
      "outcome": "Pump"
    },
  },
  // A pending game
  {
    "Pending": {
      "token_root": /*<Principal, string encoded>*/
    }
  }
]
```

### Cents Withdrawal

```jsonc
POST /claim_gdollr

{"sender": /*<Principal, string encoded>*/, "amount": /*<Nat>, as e8s*/, "signature": /*<Yral Signature>*/}
```

The following message must be signed from `@yral-dapp/identity`

```ts
const message = new Message()
  .withMethodName('pump_or_dump_worker_claim')
  .withArgs([IDL.Nat], [BigInt(1000)]); // replace BigInt(1000) with your amount
```

### Total Pump/Dump count

```http
GET /total_bets_info/:game_canister/:token_root
Authorization: Bearer <JWT>
```

Get the total pump/dump count, along with round info for a given token


Response:

```jsonc
{
  "pumps": 123,
  "dumps": 321,
  "round": 10
}
```

## Extra Notes: Games played by the user

The games that the user has played (and is playing) are stored in both the cloudflare worker. To get all the games for a given user:

1. Fetch pending games from the cloudflare worker 
2. Fetch Completed games from Individual User Canister
