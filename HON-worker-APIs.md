Prod - https://yral-hot-or-not.go-bazzinga.workers.dev/

Staging - https://yral-hot-or-not-staging.go-bazzinga.workers.dev/

# Referral APIs

### POST /referral_reward

```
Body:  ReferralReqWithSignature in yral-common
{
    "request": {
        "referrer": Principal,
        "referee" : Principal,
    },
    "signature": Signature,
}
```

Signature - check this for computation - https://github.com/dolr-ai/hot-or-not-web-leptos-ssr/blob/efe8eb49ede94ffb18ef24a85d981f33673ae14d/ssr/src/page/src/post_view/bet/mod.rs#L129

Needs to be signed using referee delegated identity wire

### POST /referral_history/:user_principal

```
Body - PaginatedReferralsReq 
{
    "cursor": Option<u64>,
    "limit": u64,
}

Response - PaginatedReferralsRes 
{
    "items": Vec<ReferralItem>,
    "cursor": Option<u64>,
}


Example:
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
