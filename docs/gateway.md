# The gateway

What the app asks, what it expects back, and how to build it for a gateway of your own.

## The request

Every 60 seconds the app sends one request. It waits up to 15 seconds for the answer:

```http
GET /v1/me/usage
Authorization: Bearer <token>
```

| Answer | What the app does |
| --- | --- |
| 200, in the format below | Shows it |
| 401 or 403 | Asks for a new token |
| Anything else, twice in a row | Dims the last good numbers |

## The answer

```json
{
  "token_id": "example",
  "daily_budget": {
    "spend_date": "2026-08-20",
    "limit_usd": 400, "spent_usd": 330, "remaining_usd": 70,
    "used_percent": 82.5, "limit_enabled": true,
    "model_budgets": [
      { "model": "provider/model-c", "spent_usd": 12, "limit_usd": 20, "remaining_usd": 8,
        "percent_used": 60, "cooldown_eligible": false,
        "cooldown": { "relaxed_until": "2026-08-20T21:00:00Z" } }
    ]
  },
  "current_month": { "total_cost_usd": 2750, "total_tokens": 900000000, "requests": 21000 },
  "top_models": [
    { "model": "provider/model-a", "total_cost_usd": 1705, "total_tokens": 341000000, "requests": 9800 }
  ],
  "today_models": [
    { "model": "provider/model-a", "total_cost_usd": 204.6, "total_tokens": 40920000, "requests": 1200 }
  ]
}
```

`model_budgets`, `cooldown` and `today_models` are optional. The app needs all the other fields, and ignores the ones it does not know.

| Field | What it means to the app |
| --- | --- |
| `spend_date` | The day that the spend belongs to. The app files the history under this date, not under the date of the Mac |
| `used_percent` | From 0 to 100. It draws the border of the pill |
| `limit_enabled` | `false` means no daily limit, and the border stays faint |
| `model_budgets` | Daily limits of single models. `limit_usd: 0` means that the model is blocked |
| `cooldown.relaxed_until` | Until this time, the limit of that model does not count |
| `model` | The app shows the part after the last `/` |
| `top_models` | The models of the month, in the order to show |
| `today_models` | The models of the day. Without it, the app shows only the total of today |

The structs are in [`Models.swift`](../Sources/VelaCore/Models.swift).

## Build it for another gateway

The addresses are in the code, so this is a change to the source:

| What | Where |
| --- | --- |
| Address of the gateway, with `https` | The default `baseURL` in [`AIHubClient.swift`](../Sources/App/AIHubClient.swift) |
| Page that **Dashboard** opens | `openDashboard` in [`PopoverView.swift`](../Sources/App/PopoverView.swift) |
| Keychain entry | The default `service` in [`KeychainStore.swift`](../Sources/App/KeychainStore.swift) |
| Identity of the app | `CFBundleIdentifier` in [`Info.plist`](../Info.plist) |
| Repository that the bell checks | `fetchLatestRelease` in [`ReleaseChecker.swift`](../Sources/VelaCore/ReleaseChecker.swift), and `installCommand` in [`UpdateBellView.swift`](../Sources/App/UpdateBellView.swift) |

Change the Keychain entry and the identity too. If you do not, your build uses the token and the preferences of the released app. The history folder is `defaultDirectory` in [`PollStateMachine.swift`](../Sources/VelaCore/PollStateMachine.swift).

The repository has [no license](../README.md#license): ask before you publish a changed version.
