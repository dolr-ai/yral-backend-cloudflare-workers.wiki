# Pump and Dump WebSocket API provided by CF worker

## Endpoint

Production: `wss://yral-pump-n-dump.go-bazzinga.workers.dev/`

## Keywords

See [Pump-and-Dump-Worker - REST-APIs](Pump-and-Dump-Worker-%E2%80%90-REST-APIs#keywords)

## Establishing Connection

The websocket for a pump/dump game lives on `/ws/:game_canister/:token_root`

The following **query parameters** are further required:
- `sender=<user_principal>`
- `signature=<YRAL Signature, JSON encoded, then URL encoded>`

The following message needs to be signed with `@yral-dapp/identity`

```js
const message = new Message()
  .withMethodName("pump_or_dump_worker")
  .withArgs([IDL.Principal, IDL.Principal], [/*Same as :game_canister*/, /*Same as :token_root*/]);
```

Example URL for the websocket connection: `wss://yral-pump-n-dump.go-bazzinga.workers.dev/ws/75ien-yaaaa-aaaap-qlw5a-cai/orl2e-qyaaa-aaaap-qmvcq-cai?sender=maj6q-yrgj6-lsiip-d7a3z-zkjbj-xz4du-46wre-cseqv-g54hm-jze4t-qqe&signature=<very large json object>`

## Psuedo State

To describe the kind of mutations a client needs to perform, we define a simple state object

```ts
// Game specific state
type WsState = {
  pumps: number | null,
  dumps: number | null,
  // current winning pot: cents
  winning_pot: number | null,
  round: number | null,
  player_count: number | null,
};
let state: WsState;

// Common state across all games
type GlobalState = {
  balance: BigInt,
}
let gstate: GlobalState;
```

## The `WsRequest` and `WsResponse` Objects

### `WsRequest`

When you send a message to the server, you need to send a JSON encoded `WsRequest` object.

```jsonc
{
  // UUID encoded as a string
  "request_id": /*<UUID>*/,
  // The actual body of the request
  "msg": /*<Some JSON Object>*/,
}
```

### `WsResponse`

Corresponding to a `WsRequest`, you may receive a `WsResponse` object

```jsonc
{
  // UUID encoded as a string
  "request_id": /*<UUID>*/,
  // The actual body of the response
  "response": /*<Some JSON Object>*/
}
```

If the `WsResponse` is with respect to some previously sent `WsRequest`, it will have the same `"request_id"` as that request. However, the server may notify the client about some changes in the game that were unrelated to the client's request ("Events"). These "Events" will have their "request_id" set to `FFFFFFFF-FFFF-FFFF-FFFF-FFFFFFFFFFFF`

## Websocket Requests

Note: These requests must be wrapped in the [`WsRequest`](#wsrequest) object.

### Bet request

Send this message whenever you need to send a pump/dump vote

```jsonc
{
 "Bet": {
    // Either "Pump" or "Dump"
   "direction": "Pump",
   "round": state["round"]
 }
}
```

Mutations:
```ts
// or state["dumps"]
state["pumps"] += 1;
gstate["balance"] -= CENTS_TO_E8S;
```

Possible Responses:
[`BetSuccesful`](#bet-successful)

[`Error`](#error)

## WebSocket Responses/Events

All WebSocket responses are wrapped in the [`WsResponse`](#wsresponse) object.

### Welcome Event

This message is sent as soon as the websocket connection is established

```jsonc
{
  "WelcomeEvent": {
    // current game round
    "round": 13,
    // current winning pool, cents
    "pool": 59,
    // current player count
    "player_count": 234,
    // bet counts for the current user
    "user_bets": {
      "pumps": 34,
      "dumps": 23
    }
  }
}
```

Mutations:
```ts
state["round"] = response["WelcomeEvent"]["round"]
state["winning_pot"] = response["WelcomeEvent"]["pool"]
state["player_count"] = response["WelcomeEvent"]["player_count"]
state["pumps"] = response["WelcomeEvent"]["user_bets"]["pumps"]
state["dumps"] = response["WelcomeEvent"]["user_bets"]["dumps"]
```

### Bet Successful

Sent whenever a [`BetRequest`](#bet-request) was handled successfully

```jsonc
{
   // yes there is a spelling error
  "BetSuccesful": {
    // this can be BetRequest["round"] + 1 in extreme conditions, implying a rollover to next round
    "round": 13
  }
}
```

### Error

Sent whenever a [`WsRequest`](#wsrequest) fails

**Generic Error**

Usually due to internal server errors

```jsonc
{
  "Error": {
    // string
    "Generic": "xyz"
  }
}
```

**BetFailure**

When a bet fails (usually due to round mismatch)

```jsonc
{
  "Error": {
    "BetFailure": {
      // string
      "message": "xyz",
      // Either "Pump" or "Dump"
      "direction": "Pump"
    }
  }
}
```

Mutations:
```ts
// or state["dumps"]
if (state["pumps] != 0) {
  state["pumps"] -= 1;
  gstate["balance"] += CENTS_TO_E8S;
}
```
More ideally, you can track the round for a given request. All responses are not valid if state["round"] != request["round"]

### Winning Pool Event

Sent whenever there's a change in the winning pot

```jsonc
{
  "WinningPoolEvent": {
    // new winning pot, cents
    "new_pool": 344,
    "round": 13
  }
}
```

Mutations:
```ts
if (state["round"] == response["WinningPoolEvent"]["round"]) {
  state["winning_pot"] = response["WinningPoolEvent"]["new_pool"]
}
```

### Game Result Event

Sent whenever round ends

```jsonc
{
  "GameResultEvent": {
    // The sentiment with the most votes, "Pump" or "Dump"
    "direction": "Pump",
    // Total reward pool for the game
    "reward_pool": /*<Nat>*/,
    // total number of votes by all users in the corresponding direction
    "bet_count": 34341,
    "new_round": 14
  }
}
```

Mutations:
```
res = response["GameResultEvent"]

user_bet_count = if (res["direction"] == "Pumps") { state["pumps"] } else { state["dumps"] }

gstate["balance"] += calculate_reward(res["reward_pool"], res["bet_count"], user_bet_count)

state["round"] = res["new_round"]
state["pumps"] = 0
state["dumps"] = 0
state["winning_pot"] = 0
```

## Reward Calculation

```ts
function calculate_reward(total_reward_pool: <Nat>, total_bet_count: number, user_bet_count: number) {
    const reward_bigint = /* Deserialize total_reward_pool */
    const reward = (total_reward_pool * user_bet_count) / total_bet_count;

    return reward;
}
```

## Winning Condition

```ts
((state["pumps"] + state["dumps"]) * CENTS_TO_E8S) < reward
```