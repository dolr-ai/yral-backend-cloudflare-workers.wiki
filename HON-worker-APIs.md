# HoN REST APIs provided by CF worker

## Endpoints

Prod - https://yral-hot-or-not.go-bazzinga.workers.dev/

Staging - https://yral-hot-or-not-staging.go-bazzinga.workers.dev/

Note: Staging is not updated automatically, and generally reserved for testing PRs only

## Keywords

### SATs
Satoshis  
1e8 sats = 1 BTC


## APIs

### Balance WebSocket

```
/ws/balance/:user_principal
```

Live WebSocket for balance for a user.

The following message is sent to the client whenever there is a balance update:
```jsonc
{
  "balance": "2000", // Unsigned Big Integer encoded as a radix 10 string
  // The amount of Sats the user has been airdropped since their registration
  "airdropped": "2000", // Unsigned Big Integer encoded as a radix 10 string
}
```

### Balance Info v2

```
GET /v2/balance/:user_principal
```

Gets the balance info for the user

Return Type:

```jsonc
{
  "balance": "2000", // Unsigned Big Integer encoded as a radix 10 string
  // The amount of Sats the user has been airdropped since their registration
  "airdropped": "2000", // Unsigned Big Integer encoded as a radix 10 string
}
```

### Transactional Balance Update

```jsonc
POST /v2/update_balance/:user_principal
Authorization: Bearer <JWT>

{
  "previous_balance": "100", // Balance of the user before making this call
  "delta": "-210", // Big Integer (positive or negative) encoded as a radix 10 string
  "is_airdropped": false, // Whether this balance update is an airdrop
}
```

Updates the balance for a user, While ensuring consistency

Response:
```
"done"
```

Errors(**non-exhaustive**):

**Transaction Conflict**
```
{ "BalanceTransactionConflict": { "new_balance": "200" } }
```

When the `"previous_balance"` parameter does not match the user's balance. Clients can re-attempt with the new balance if its within expectations.

**Invalid Airdrop**
```
"InvalidAirdropDelta"
```

If `"delta"` is negative and `"is_airdropped"` is true  

**Insufficient Funds**
```
"InsufficientFunds"
```

When the user does not have sufficient funds, status code 400  

**Internal Error**

```jsonc
{ "Internal": "internal error" }
```

Internal error, status code 500  

**Internal Error**
```jsonc
INTERNAL_SERVER_ERROR
```

Error from cloudflare, status code 500  

### Balance Update

**NOTE: prefer v2 endpoint instead**

```jsonc
POST /update_balance/:user_principal
Authorization: Bearer <JWT>

{
  "delta": "-210", // Big Integer (positive or negative) encoded as a radix 10 string
  "is_airdropped": false, // Whether this balance update is an airdrop 
}
```

Updates the balance for a user  

Response:
```
"done"
```

Errors(**non-exhaustive**):

**Invalid Airdrop**
```
"InvalidAirdropDelta"
```

If `"delta"` is negative and `"is_airdropped"` is true  

**Insufficient Funds**
```
"InsufficientFunds"
```

When the user does not have sufficient funds, status code 400  

**Internal Error**

```jsonc
{ "Internal": "internal error" }
```

Internal error, status code 500  

**Internal Error**
```jsonc
INTERNAL_SERVER_ERROR
```

Error from cloudflare, status code 500  

### Refer a user

Body: ReferralReqWithSignature in yral-common

```jsonc
POST /referral_reward

{
  "request": {
    "referrer": /*<Principal, string encoded>*/,
    "referee": /*<Principal, string encoded>*/,
  },
  "signature": /*<Yral Signature>*/
}
```

Signature - check this for computation - https://github.com/dolr-ai/hot-or-not-web-leptos-ssr/blob/efe8eb49ede94ffb18ef24a85d981f33673ae14d/ssr/src/page/src/post_view/bet/mod.rs#L129

Needs to be signed using referee delegated identity wire

### Get the Referral History of a user

```jsonc
POST /referral_history/:user_principal

{
    "cursor": null, /* Reuse from response */
    "limit": 10, /* u64 */
}
```

Response - PaginatedReferralsRes 
```
{
    "items": Vec<ReferralItem>,
    "cursor": Option<u64>,
}
```


Example:
```
reverse paginated order
Example : [1, 2, 3, 4, 5, ........., 1000]
cursor = None, limit = 5
paginated_history = [1000, 999, 998, 997, 996]
next_cursor = 994
cursor = 994, limit = 5
paginated_history = [995, 994, 993, 992, 991]
next_cursor = 989
cursor = 989, limit = 5
paginated_history = [990, 989, 988, 987, 986]
cursor = 4, limit = 5
paginated_history = [5, 4, 3, 2, 1]
next_cursor = None
```


### Transfer ckbtc


```jsonc
POST /v2/transfer_ckbtc
Authorization: Bearer <JWT>

{
  "amount": 100, // SATS amount in u128
  "memo_text": "mobile views",  // text to identify transfer type
  "recipient_principal": "ebp2n-emlpn-pz52l-oymqw-gwyt3-uadux-4wamr-sbkva-ruwat-i2dbf-qqe" // princiapl to transfer to
}
```

Updates the balance for a user  

Response: 200 OK
```
{
    success: bool,
    amount: u128,
    recipient: String,
}
```