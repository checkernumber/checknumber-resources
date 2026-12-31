# Service selection

Choose by input and requested output. This is a fixed reference. Verify availability, access and billable units before live use. Do not substitute a product or provider if an option is missing.

| Service | Code or website label | Input | Mode | Selected fields or purpose |
| --- | --- | --- | --- | --- |
| [Telegram Checker](https://docs.checknumber.ai/telegram-bulk-number-checker/) | `tg` | phone | File guide | Check whether phone numbers are registered with Telegram. |
| [Telegram Days Checker](https://docs.checknumber.ai/telegram-activity-checker/) | `tg_active` | phone | File guide | Check Telegram account presence and provide available activity or last-seen context plus available account-identifier, Premium-membership context. |
| [Telegram Age & Gender Checker](https://docs.checknumber.ai/telegram-bulk-number-checker-avatar/) | `tg_avatar` | phone | File guide | Check Telegram account presence and provide available profile, demographic, and activity enrichment. |
| WhatsApp Number Checker | `ws` | phone | File guide | Check whether phone numbers are registered with WhatsApp. |
| [WhatsApp Advanced Checker](https://docs.checknumber.ai/whatsapp-advanced-checker/) | `ws_advanced` | phone | File guide | Read `activated` for advanced registration. Distinguish from `ws` and confirm access. |
| WhatsApp Days Checker | `ws_active` | phone | File guide | Check WhatsApp account presence and provide available activity or last-seen context plus available business-account context. |
| WhatsApp Age & Gender Checker | `ws_avatar` | phone | File guide | Check WhatsApp account presence and provide available profile and demographic enrichment. |
| Phone Number Validation | `phoneCheck` | phone | File guide | Batch-check phone-number validity for list cleaning before downstream workflows. |
| [Number Active Checker](https://docs.checknumber.ai/number-active-check/) | `active_check` | phone | File guide | Provide recent phone-number activity signals for list prioritization, separate from Phone Number Validation. |
| High-value Users Checker | `high_value_users` | phone | File guide | Flag high-value audience signals across uploaded phone-number lists for prioritization and review. |
| Viber Checker | `viber` | phone | File guide | Check whether phone numbers are registered with Viber. |
| Viber Days Checker | `viber_active` | phone | File guide | Check Viber account presence and provide available activity or last-seen context plus available account-identifier context. |
| Viber Avatar, Age, Gender & Others Checker | `viber_senior` | phone | File guide | Check Viber account presence and provide available profile, demographic, and activity enrichment. |
| iMessage Checker | `imessage` | phone | File guide | Identify iMessage-registered numbers in bulk for iOS/Apple ecosystem audience segmentation and iMessage outreach or support planning. |
| [RCS Checker](https://docs.checknumber.ai/rcs-checker/) | `rcs` | phone | File guide | Identify phone numbers that support RCS or Google Messages for rich-messaging audience planning. The product detail lists the input number and its activated indicator in the result file. Customers may use the result for customer-controlled RCS versus SMS routing; RCS Checker does not detect the phone number carrier. |
| [Global Carrier Checker](https://docs.checknumber.ai/phone-carrier-bulk-checker) | `globalCarrier` | phone | File guide | Use `globalCarrier` with one country per file and `country_code` for normalization. |
| [Apple Checker](https://docs.checknumber.ai/apple-bulk-number-checker/) | `apple` | phone | File guide | For each submitted phone number, report whether it is linked to an Apple ID account. |
| Apple Email Checker | `apple_email` | email | File guide | Check whether email addresses are registered with Apple ID. |
| Facebook Checker | `facebook` | phone | File guide | Check whether phone numbers are registered with Facebook. |
| Amazon Checker | `amazon` | phone | File guide | Check whether phone numbers are registered with Amazon. |
| Amazon Email Checker | `amazon_email` | email | File guide | Check whether email addresses are registered with Amazon. |
| Instagram Checker | `instagram` | phone | File guide | Check whether phone numbers are registered with Instagram. |
| Instagram Email Checker | `instagram_email` | email | File guide | Check whether email addresses are registered with Instagram. |
| MAX Checker | `max` | phone | File guide | Check whether phone numbers are registered with MAX. |
| [MAX Full Info Checker](https://docs.checknumber.ai/max-full-checker/) | `max_full` | phone | File guide | Look up a MAX profile by phone number. Available profile fields include ID, name, gender, last-seen status and avatar. The last-seen status may be text or unknown. |
| Line Checker | `line` | phone | File guide | Check whether phone numbers are registered with LINE. |
| [Line Profile Checker](https://docs.checknumber.ai/line-profile-checker) | `line_senior` | phone | File guide | Check LINE registration by phone number. The documented export sample shows the phone number and registration status; specific profile fields remain unverified. |
| LinkedIn Number Checker | `linkedin_phone` | phone | File guide | Check whether phone numbers are linked to LinkedIn accounts, returning a yes/no registration result for each number. |
| LinkedIn Email Checker | `linkedin` | email | File guide | Check whether email addresses are registered with LinkedIn. |
| LinkedIn Email Profile Checker | `linkedin_profile` | email | File guide | Check LinkedIn email registration and provide professional and demographic profile enrichment. |
| Zalo Checker | `zalo` | phone | File guide | Check whether phone numbers are registered with Zalo. |
| Advanced US Carrier Checker | `us_carrier_premium` | phone | File guide | Identify carrier, line type, and regional context for United States and Canada phone numbers. |
| Signal Checker | `signal` | phone | File guide | Check whether phone numbers are registered with Signal. |
| Twitter Checker | `twitter` | phone | File guide | The overview uses lowercase but the [specific guide](https://docs.checknumber.ai/twitter-bulk-number-checker/) shows `Twitter`. Confirm exact casing before sending. Do not try both. Check whether phone numbers are registered with X (Twitter). |
| Microsoft Checker | `microsoft` | phone | File guide | Check whether phone numbers are registered with Microsoft. |
| Snapchat Checker | `snapchat` | phone | File guide | Check whether phone numbers are registered with Snapchat. |
| Airbnb Checker | `airbnb` | phone | File guide | Check whether phone numbers are registered with Airbnb. |
| KuCoin Checker | `Kucoin` | phone | File guide | Check whether phone numbers are registered with KuCoin. |
| Binance Checker | `Binance` | phone | File guide | Check whether phone numbers are registered with Binance. |
| [WhatsApp Business Checker](https://docs.checknumber.ai/whatsapp-business-checker/) | `ws_business` | phone | File guide | Documented public asynchronous bulk check that reports WhatsApp registration and Business-account status separately. |
| [iMessage System Checker](https://docs.checknumber.ai/imessage-system-checker) | `imessage_system` | phone | File guide | Check iMessage support for phone numbers. For enabled numbers, results include iOS version and iPhone model ranges, last activation time, days since last activation, and device count. |
| [RCS System Checker](https://docs.checknumber.ai/rcs-system-checker) | `rcs_system` | phone | File guide | Check RCS support for phone numbers and identify the operating system (Android or iOS) for RCS-enabled numbers. |
| [DNC Checker](https://docs.checknumber.ai/dnc-checker) | `dnc` | phone | File guide | Check whether phone numbers are on a Do Not Call list. An unlisted result does not establish consent to contact. |
| [Binance Email Checker](https://docs.checknumber.ai/binance-email-checker) | `binance_email` | email | File guide | Check which email addresses are registered as Binance accounts using the batch task API. |
| Netflix Number Checker | No code supplied | phone | Website guide only | Check whether phone numbers are linked to registered Netflix accounts. The result covers registration only. |
| Netflix Email Checker | No code supplied | email | Website guide only | Check whether email addresses are linked to registered Netflix accounts. The result covers registration only. |
| PayPal Number Checker | No code supplied | phone | Website guide only | Check whether phone numbers are registered with PayPal. |
| PayPal Email Checker | No code supplied | email | Website guide only | Check whether email addresses are registered with PayPal. |
| Email Deliverability Checker | No code supplied | email | Website guide only | Check whether email addresses can receive mail, for any email domain, including company domains. A blank result means no conclusion was reached, not that the address is bad. |
| TikTok Checker | `tiktok` | phone | File guide | Check whether phone numbers are registered on TikTok and return the username and user ID when available. The check starts from a phone number, not from a username or profile link. A registered number can still have an empty username or user ID. |
| [Pinterest Email Checker](https://docs.checknumber.ai/pinterest-email-checker) | `pinterest_email` | email | File guide | Check a list of email addresses for Pinterest account registration. Each row reports whether the address is linked to an account. |
| [WEEX Email Checker](https://docs.checknumber.ai/weex-email-checker) | `weex_email` | email | File guide | Check a list of email addresses for WEEX account registration. Each row reports whether the address is linked to an account. |
| [Telegram Username](https://docs.checknumber.ai/telegram-username-checker/) | `tg_username` | username | File guide | activated, avatar_url |
| [KuCoin Email](https://docs.checknumber.ai/kucoin-email-checker/) | `kucoin_email` | email | File guide | activated |
| [Instagram Profile](https://docs.checknumber.ai/instagram-profile-checker/) | `instagram_profile` | Instagram ID or username | File guide | activated, visibility, ig_username, avatar and public counts when available |
| [Facebook Profile](https://docs.checknumber.ai/facebook-profile-checker/) | `facebook_profile` | Facebook ID or username | File guide | activated, fb_id, name, avatar and public counts when available |
| [LinkedIn Username Profile](https://docs.checknumber.ai/linkedin-username-profile-checker/) | `linkedin_username` | LinkedIn public profile slug | File guide | activated, public profile fields when available |
