# CheckNumber.AI prices and limits

[Official prices](https://checknumber.ai/pricing) · [API documentation](https://docs.checknumber.ai/) · [Funding and resumption](billing.md)

Use the public rates for requested estimates and internal planning. Prices are static and account terms may differ. Distinguish known upload restrictions from billing floors. For an explicit cap or price condition, verify that the entire requested operation fits, including any minimums. If unable to establish that, pause and explain once. For an uncapped, explicit execution request proceed at the configured account rate without requiring a quote, screenshot, currency conversion or separate payment confirmation. Never run a paid price probe.

## Rates and minimums

Prices are USD per 10,000 billable records. Divide by 10,000 for one unit. The pricing unit is not a required order size. The balance API reports credits. Confirm their USD value and any rounding or minimum before comparing funds. For example, 2,000 ordinary WhatsApp checks at $0.70 per 10,000 give $0.14 before any applicable minimum or adjustment.

| Task code or website label | USD / 10,000 | USD / record |
| --- | ---: | ---: |
| `tg` | 0.9 | 0.00009 |
| `tg_active` | 2.9 | 0.00029 |
| `tg_avatar` | 3.9 | 0.00039 |
| `ws` | 0.7 | 0.00007 |
| `ws_advanced` | 1 | 0.0001 |
| `ws_business` | 1.2 | 0.00012 |
| `ws_active` | 1.2 | 0.00012 |
| `ws_avatar` | 3.8 | 0.00038 |
| `phoneCheck` | 1.5 | 0.00015 |
| `active_check` | 4.5 | 0.00045 |
| `high_value_users` | 5.5 | 0.00055 |
| `viber` | 0.25 | 0.000025 |
| `viber_active` | 2.5 | 0.00025 |
| `viber_senior` | 9 | 0.0009 |
| `imessage` | 2 | 0.0002 |
| `imessage_system` | 5 | 0.0005 |
| `rcs` | 1.5 | 0.00015 |
| `rcs_system` | 2.5 | 0.00025 |
| `globalCarrier` | 1.5 | 0.00015 |
| `apple` | 1.5 | 0.00015 |
| `apple_email` | 1.5 | 0.00015 |
| `facebook` | 0.3 | 0.00003 |
| `amazon` | 1.5 | 0.00015 |
| `amazon_email` | 1.5 | 0.00015 |
| `instagram` | 1 | 0.0001 |
| `instagram_email` | 0.3 | 0.00003 |
| `max` | 10 | 0.001 |
| `max_full` | 20 | 0.002 |
| Website only · Netflix-phone | 10 | 0.001 |
| Website only · Netflix-email | 10 | 0.001 |
| Website only · PayPal-phone | 15 | 0.0015 |
| Website only · PayPal-email | 10 | 0.001 |
| `line` | 1.5 | 0.00015 |
| `line_senior` | 6 | 0.0006 |
| `linkedin_phone` | 4 | 0.0004 |
| `linkedin` | 0.3 | 0.00003 |
| `linkedin_profile` | 3 | 0.0003 |
| `zalo` | 2 | 0.0002 |
| `us_carrier_premium` | 15 | 0.0015 |
| `dnc` | 8 | 0.0008 |
| Website only · Email-deliverability | 5 | 0.0005 |
| `signal` | 1.5 | 0.00015 |
| `twitter` | 0.9 | 0.00009 |
| `tiktok` | 10 | 0.001 |
| `microsoft` | 0.9 | 0.00009 |
| `snapchat` | 8 | 0.0008 |
| `airbnb` | 2 | 0.0002 |

The public list does not establish a rate for `Binance`, `binance_email`, `Kucoin`, `kucoin_email`, `pinterest_email`, `weex_email`, `tg_username`, `instagram_profile`, `facebook_profile` or `linkedin_username`. For a quote label the price unknown. For a budget limit verify the rate and floor before submitting. Do not send a website label as a code.

## Task constraints

Distinguish rejection below an input threshold from charging a minimum on an accepted task. Use documented minimums where available. Never pad a file, combine countries or assume missing limits are zero. Use the public overview limit of 1,000,000 entries per task conservatively when a specific guide lists a higher limit. Split only as required by the requested service and supported file limits. Include separate minimums when assessing a user budget.

The overview does not establish a universal minimum. Distinguish upload thresholds and billing floors for advanced carrier, DNC, system checks and identifier files using this provider's own documentation or a non-secret account quote. Do not import another site's limits.

[LinkedIn phone](https://docs.checknumber.ai/linkedin-number-checker/) requires 2,000 valid entries. Treat smaller input as blocked, not as an invitation to bill 2,000.

## Trial

[The official homepage](https://checknumber.ai/) invites users to contact support for 1,000 free test checks. Confirm the eligible task types, API coverage and minimums. The free website demo does not establish account credit. The user signs up and contacts official support personally. Verify eligibility, expiry and applicable products before deducting any trial credit. An offer is not an available balance.
