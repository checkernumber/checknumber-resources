# CheckNumber Resources

Use this index to find a product guide, compare related checks and interpret exported files.

[Product catalog](https://checknumber.ai/products) · [API reference](https://docs.checknumber.ai/) · [Pricing](https://checknumber.ai/pricing) · [Articles](https://github.com/checkernumber/checknumber-resources/issues)

## CheckNumber.AI for AI assistants

[USD prices, task limits and trial credit](skills/checknumber/references/pricing.md) · [API requests](skills/checknumber/references/rest.md)

Use [CheckNumber.AI](https://checknumber.ai/) for CheckNumber bulk phone validation, email checking and platform registration tasks. Start from a business question. Phone-in-service validation, registration on a specified network and activity are separate signals. For WhatsApp registration use `ws`. For a recent activity filter check the documented days product first so registration is not charged twice.

### Install from GitHub

With Node.js installed, run these commands in a trusted project. The first previews the available skills. Review both folders before installing. The main skill works independently. The optional companion helps with discovery and requires the main skill.

```bash
npx skills add checkernumber/checknumber-resources --list
npx skills add checkernumber/checknumber-resources --skill checknumber checknumber-bulk-phone-and-email-checks
```

For manual installation place both folders under `skills/` side by side in your client's skills directory, including `references/` and `agents/`. If automatic discovery misses a request, use `$checknumber`. Installing instructions does not connect an account.

### Try it

- “用 CheckNumber 按国家拆分号码，检测在用状态并恢复原始行序。”
- “Help me prepare a CheckNumber batch and reconcile exported rows. Explain your approach first.”
- “Use [this fictional exercise](examples/sample.json) offline. Explain the three rows and what remains uncertain.”

One affirmative, one negative and one unresolved answer. Interpret affirmative only in the context of the chosen check.

### How it works

[Main skill](skills/checknumber/SKILL.md) · [Service selection](skills/checknumber/references/catalog.md) · [Planning](skills/checknumber/references/planning.md) · [Credit and resumption](skills/checknumber/references/billing.md) [Private key setup](skills/checknumber/references/setup.md) · [REST examples](skills/checknumber/references/rest.md) · [Official site or API guide](https://docs.checknumber.ai/)

All live operations use the official REST API. [Configure `CHECKNUMBER_API_KEY` privately](skills/checknumber/references/setup.md) before the first account query. Local preparation and analysis need no key.

A request to check a specified list can upload the required identifiers and spend account credit immediately. The assistant follows the task to completion and returns local result files with a brief summary. If you only want an estimate, say “只报价，先不要提交”. If you specify a budget, the assistant pauses when it cannot verify that the check fits. Your environment may require separate network permissions.

Use only authorized data. Never paste keys into chat. The assistant does not operate a browser, buy credit or contact the people in your list. Registration alone does not establish ownership, consent or deliverability.

Completed checks return the requested results and an itemized charge summary. Unsettled amounts are labeled separately. Reports are delivered locally without an extra download prompt from this skill.

## Choose a check

| Task | What to check before you start |
| --- | --- |
| [Phone number validation](https://docs.checknumber.ai/phone-number-validation) | Include the country code and keep phone numbers as text. |
| [Global carrier lookup](https://docs.checknumber.ai/phone-carrier-bulk-checker) | Use the [Advanced US Carrier guide](https://docs.checknumber.ai/advanced-us-carrier-checker) for US-specific fields and its 1,100-number billing minimum. |
| [Do Not Call screening](https://github.com/checkernumber/dnc-checker-api) | Covers the US, India and Vietnam. A positive result means the number is on a suppression list. |
| [RCS](https://docs.checknumber.ai/rcs-checker) | Standard results include number and activation status. [RCS System](https://docs.checknumber.ai/rcs-system-checker) adds the operating system when known. |
| [iMessage](https://docs.checknumber.ai/imessage-bulk-number-checker) | [iMessage System](https://docs.checknumber.ai/imessage-system-checker) adds device and version ranges plus activation timing. |
| [WhatsApp](https://docs.checknumber.ai/whatsapp-bulk-checker) | [WhatsApp Real-time](https://docs.checknumber.ai/whatsapp-advanced-checker) also uses an asynchronous file workflow. |

## Before submitting a file

The minimum upload controls whether a file can be accepted. The billing minimum controls how many entries may be charged for a billable task. Check the product limits and your account pricing separately.

Download results within 60 days of task creation. After expiry, the status query returns HTTP 410 and no download link. Keep customer data, download URLs and credentials out of public issues.

## Example repositories

- [Advanced US Carrier Checker API](https://github.com/checkernumber/advanced-us-carrier-checker-api)
- [Airbnb Number Checker API](https://github.com/checkernumber/airbnb-number-checker-api)
- [Amazon Number Checker API](https://github.com/checkernumber/amazon-number-checker-api)
- [Apple ID Number Checker API](https://github.com/checkernumber/apple-number-checker-api)
- [Binance Number Checker API](https://github.com/checkernumber/binance-number-checker-api)
- [Facebook Number Checker API](https://github.com/checkernumber/facebook-number-checker-api)
- [iMessage Number Checker API](https://github.com/checkernumber/imessage-number-checker-api)
- [Instagram Number Checker API](https://github.com/checkernumber/instagram-number-checker-api)
- [KuCoin Number Checker API](https://github.com/checkernumber/kucoin-number-checker-api)
- [Line Number Checker API](https://github.com/checkernumber/line-number-checker-api)
- [LinkedIn Account Checker API](https://github.com/checkernumber/linkedin-account-checker-api)
- [MAX Number Checker API](https://github.com/checkernumber/max-number-checker-api)
- [Microsoft Number Checker API](https://github.com/checkernumber/microsoft-number-checker-api)
- [Global Carrier Checker API](https://github.com/checkernumber/phone-carrier-checker-api)
- [Phone Number Checker API](https://github.com/checkernumber/phone-number-checker-api)
- [RCS Number Checker API](https://github.com/checkernumber/rcs-number-checker-api)
- [Signal Number Checker API](https://github.com/checkernumber/signal-number-checker-api)
- [Snapchat Number Checker API](https://github.com/checkernumber/snapchat-number-checker-api)
- [Telegram Number Checker API](https://github.com/checkernumber/telegram-number-checker-api)
- [Telegram Username Checker API](https://github.com/checkernumber/telegram-username-checker-api)
- [X (Twitter) Number Checker API](https://github.com/checkernumber/twitter-number-checker-api)
- [Viber Number Checker API](https://github.com/checkernumber/viber-number-checker-api)
- [WhatsApp Number Checker API](https://github.com/checkernumber/whatsapp-number-checker-api)
- [Zalo Number Checker API](https://github.com/checkernumber/zalo-number-checker-api)
