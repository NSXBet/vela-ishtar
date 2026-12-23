# The popover, line by line

What each part of the popover shows, and the rule behind it. The [README](../README.md#the-popover) has a picture of the whole panel. The rules are in [`Sources/VelaCore/`](../Sources/VelaCore), with tests.

## The amount

`$330.00 of $400 today`. Both numbers come from the gateway.

If the app just started and has a reading from today on disk, it shows that one first, dimmed, with `Last reading · 4m ago`. Without one, it shows a spinner until the first answer.

## The pace

One sentence. The first condition that is true wins:

| When | Sentence |
| --- | --- |
| The budget is spent | `Reached at 5:00 pm · resets at midnight` |
| A model has its limit lifted for some time | `Model C limit relaxed until 6:00 pm` |
| A model is blocked or at its limit | `Model C limit reached · other models available` |
| Your account has no daily limit | `No daily limit on your account.` |
| You spent nothing today | `No spend yet today.` |
| At this rate, the budget ends today | `Budget reached around 9:49 pm.` |
| There is a typical day to compare with | `Typical day: $34 — you're at $12.` |
| Anything else | `On pace to stay under budget today.` |

The rate is today's spend divided by the time since midnight UTC. Times are in your time zone, but the midnight of the reset is in UTC.

**Typical day** is the median of the same hour in your last 14 recorded days, without today. At least five of them need a reading at that hour.

The second line, `On track for ~$4316 this month.`, divides the month's cost by the days so far. It appears after six full days of the month.

## The limit of one model

Some gateways also set a daily limit for one model. That spend counts for both limits. The row shows the most urgent one: a blocked or spent limit first, then the ones from 90%, then the highest share. A limit that is lifted for some time comes last. Without such limits, the row is not there.

## The curve

Your spend by hour, up to now. The dotted line is the budget, and the faint line is your typical day. Point at the curve to read an hour: it goes to the nearest hour that has a reading.

## The models

| Tab | Rows |
| --- | --- |
| Today | Up to four models by cost, then **Other**: the rest of the day's total, such as the spend of your other tokens |
| Month | The first five models that the gateway sends |

Each row has the share of the period, the cost, the requests, the tokens and the price per million tokens.

The rows of today must add up to the total of the day. They can pass it by 1% or $0.50, whichever is more. Beyond that, or when the gateway sends no split, the app shows only the total and says why.

## The week

Seven cells, from Monday to Sunday. A stronger cell is a bigger day, compared with the biggest one of the week. With fewer than four recorded days, they all have the same strength. Point at a cell to read its cost. A day without a reading stays empty.

## The bell and the dot

- **The bell** is gray when you have the latest version, and yellow when a newer release exists. A click shows the update command, a link to the release notes, and **Skip this version**, which hides only that one. If the check fails, the bell does not change.
- **The dot** in the corner shows your version and its last three changelog entries. Point at it.

## The last row

- **Dashboard** opens the web page of the gateway.
- **API key** asks for a new token.
- **Start at login** turns the login item on and off.
- **The health dot** is green after a good answer, and orange after two failed requests in a row. Then the popover dims, says how old the data is, and shows today's total without the split. The week and the typical day hide until the next good answer.
