# CheckNumber.AI REST

[Official guidance](https://docs.checknumber.ai/). Origin `https://api.nchk.cc`. Use `X-API-Key:` and the private variable in [setup](setup.md). Recheck the current account and [authorization](planning.md) before live use. This is a fixed reference. Do not guess unsupported parameters, status fields or rates.

Use Bash with curl 7.76+ in a new private directory per operation. The following helper takes only the listed paths and trusted options shown below. Never pass options from input data. No redirects, verbose tracing or automatic retries. Execute only the authorized operation, never all examples together.

```bash
set +x
umask 077
request() {
  local path="$1"
  shift
  [[ "$path" =~ ^(balance|tasks|gettasks)$ ]] || return 2
  [[ -n "${CHECKNUMBER_API_KEY:-}" && "$CHECKNUMBER_API_KEY" != *$'\n'* && "$CHECKNUMBER_API_KEY" != *$'\r'* ]] || return 2
  printf 'X-API-Key: %s\n' "$CHECKNUMBER_API_KEY" |
    curl -q --silent --show-error --fail-with-body --connect-timeout 15 --max-time 360 --header @- \
      "https://api.nchk.cc/v1/$path" "$@"
}
```

Read-only verification uses `request balance > account.json`. Read the numeric `balance` in credits and verify currency conversion only when comparing with a monetary amount. This call does not quote service prices. Do not request screenshots to proceed with ordinary uncapped checks. Check HTTP status and documented success fields before relying on any amount. Keep receipts private even on errors. For JSON use a serializer, never interpolate untrusted text in shell commands. The examples use fictional data. IDs in paths must come from the matching account's job receipt.

## Asynchronous file tasks

Use the [task guide](catalog.md) for the selected service. For website-only rows do not submit or infer API codes. Check the task code, availability, country and input limits. Follow [pricing](pricing.md) for any explicit budget or request for a quote. Do not infer availability from a website feature. For general carrier lookup use `globalCarrier`. Legacy country-specific aliases are unnecessary. Never send a website label. If no confirmed code is available, stop.

Use TXT or CSV, one identifier per row. For phone tasks require country codes, one country per file. Separate email, phone, username and ID files by service. Preserve numeric IDs as text. Do not add dialing codes or country fields to non-phone files. No synchronous bulk substitute. The example is WhatsApp registration. Use the requested task type and upload only the required identifiers. Keep a private input digest and receipt per task.

```bash
[[ -s numbers.txt ]] && (set -C; request tasks -F 'task_type=ws' -F 'file=@./numbers.txt' > receipt.json)
```

For a general carrier file replace the example above with the following request. Confirm one ISO 3166-1 alpha-2 country and matching numbers before upload. Normalization to the wrong country can change the numbers.

```bash
[[ -s numbers.txt && "$country" =~ ^[A-Z]{2}$ ]] &&
(set -C; request tasks -F 'task_type=globalCarrier' --form-string "country_code=$country" -F 'file=@./numbers.txt' > receipt.json)
```

For other task types replace `ws` with the exact case-sensitive code from the guide. The file name is local. Do not send a second example. Use one Telegram handle per line for `tg_username`, an email for `kucoin_email`, a platform-specific ID or handle for `instagram_profile` or `facebook_profile`, and a public profile slug for `linkedin_username`. Never follow links from uploaded files. Output columns vary by service. A blank optional profile field does not mean absence. Keep profile data private and return only requested columns.

Check the documented success response and save its task ID privately. A successful upload is not a finished result. To resume use POST form data, not a new task:

```bash
[[ "$task_id" =~ ^[A-Za-z0-9_-]+$ ]] && request gettasks --form-string "task_id=$task_id" > status.json
```

Respect documented polling intervals. Track the returned task ID until `exported`, failure, cancellation or execution timeout. For queued, processing or exporting states keep waiting within the available run. On timeout preserve progress and explain how to resume without another submission. Distinguish product access restrictions from invalid credentials and insufficient credit.

## Response handling

- When the requested task reaches `exported`, immediately retrieve its `result_url` and produce local files. Do not stop at a receipt, a completed count or a link to the provider. Do not wait for another user message. Follow any mandatory host permission requirements without adding a separate Skill prompt.
- Resolve only a trusted public HTTPS export destination returned by the matching authenticated task. Never execute a URL as a command. Reject private network addresses, unexpected hosts or redirects. Download using a separate credential-free client, no cookies or API header, in a private directory. Keep signed links out of replies, logs and shell arguments. If expired, refresh the existing task status rather than purchasing another check.
- Validate file signatures and expected columns. For archives bound decompression size and inspect only expected regular files, rejecting traversal and symlinks. Keep raw receipts and downloads private. For WhatsApp registration join the result's `number` and `activated` values to the original row map. Normalize a leading plus for matching only. Use explicit yes/no values. Missing, conflicting or failed results stay unresolved. Restore original order and duplicates and distinguish source rows from unique submitted identifiers.
- Verify category counts, output contents and accessibility before returning the [files and summary](../SKILL.md#execute-and-deliver). Report an incomplete download or missing output honestly. If file delivery fails, retry local processing or retrieval of the same export only. Never automatically repeat a paid submission. For an explicitly status-only request report the state without downloading.
