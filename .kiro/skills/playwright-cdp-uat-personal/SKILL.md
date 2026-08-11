---
name: playwright-cdp-uat-personal
description: >-
  Open and control the NDHKPay UAT portal with a headed dedicated Chrome
  profile through localhost Chrome DevTools Protocol (CDP). Use when the user
  asks to launch, reconnect, replay, detach, or inspect the UAT browser session
  with playwright-cli without putting credentials into agent commands.
allowed-tools: Bash, Read
disable-model-invocation: true
---

# Playwright CDP UAT (local)

Use a dedicated headed Chrome profile and attach `playwright-cli` through a
localhost-only CDP endpoint. The user enters credentials manually in the
visible browser. Never request, print, save, or repeat usernames, passwords,
MFA codes, cookies, authorization headers, or session tokens.

## Configuration

```text
UAT_URL=https://portal.uat.ndhkpay.com/
PROFILE=$HOME/.chrome-playwright-profile
CDP_URL=http://127.0.0.1:9222
SESSION=uat
```

Keep the profile outside the repository. It may contain authentication cookies
and other private browser state. Do not export it, commit it, or copy cookies
from it into scripts.

## Start or reconnect

First check whether the dedicated Chrome/CDP instance is already running:

```bash
curl -fsS http://127.0.0.1:9222/json/version >/dev/null
```

If that succeeds, do not start a second Chrome process. Reconnect the existing
browser:

```bash
playwright-cli -s=uat detach || true
playwright-cli attach --cdp http://127.0.0.1:9222 --session uat
playwright-cli -s=uat goto https://portal.uat.ndhkpay.com/
```

If the CDP endpoint is unavailable, start a new headed Chrome instance with
the dedicated profile:

```bash
PROFILE="$HOME/.chrome-playwright-profile"
mkdir -p "$PROFILE"
nohup "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --remote-debugging-address=127.0.0.1 \
  --remote-debugging-port=9222 \
  --user-data-dir="$PROFILE" \
  >/tmp/chrome-playwright.log 2>&1 &
CHROME_PID=$!
printf 'Chrome PID: %s\n' "$CHROME_PID"
```

Wait until CDP is ready, then attach and navigate:

```bash
for i in {1..20}; do
  curl -fsS --max-time 1 http://127.0.0.1:9222/json/version >/dev/null 2>&1 && break
  sleep 0.25
done
playwright-cli attach --cdp http://127.0.0.1:9222 --session uat
playwright-cli -s=uat goto https://portal.uat.ndhkpay.com/
```

The browser must be headed. Ask the user to complete login and MFA manually
in the visible Chrome window. Confirm only non-sensitive page metadata, such as
URL or title; never inspect or output credential or cookie values.

## Preserve the authenticated session

`JSESSIONID` is commonly a Java session cookie. If its Expires/Max-Age is
`Session`, Chrome removes it when the browser process closes. A persistent
`--user-data-dir` cannot make that cookie persistent, and the UAT server may
also invalidate the server-side session.

While the user wants to retain the current login:

```bash
playwright-cli -s=uat detach
```

This detaches Playwright without intentionally closing Chrome. Reconnect later
with:

```bash
playwright-cli attach \
  --cdp http://127.0.0.1:9222 \
  --session uat
playwright-cli -s=uat goto https://portal.uat.ndhkpay.com/
```

Do not use `playwright-cli close`, quit the dedicated Chrome window, or kill
its PID when preserving a session. The UAT server can still expire the session
while Chrome remains open due to inactivity or an absolute timeout.

## Intentional clean restart

Only restart when the user explicitly requests it. Close the Playwright
session, terminate only the dedicated Chrome process, relaunch with the same
profile, wait for CDP, then attach with `--session uat` and navigate again.
Never terminate all Chrome processes or touch the user's normal Chrome profile.
A restart may require manual login again because `JSESSIONID` can be
session-only.

## Network inspection safety

To inspect a request without exposing secrets:

```bash
playwright-cli -s=uat requests
playwright-cli -s=uat request-headers <INDEX>
playwright-cli -s=uat response-headers <INDEX>
```

Do not print or share full cookie headers, `Authorization`, `Set-Cookie`, MFA
values, or response bodies containing personal or payment data. If exporting a
HAR or request details, save it outside the repository and redact secrets before
sharing.

`Cache-Control: no-cache, no-store, max-age=0, must-revalidate` controls HTTP
caching; it does not itself delete `JSESSIONID`. If a cookie disappears, check
whether it is a session cookie and inspect all relevant responses for a
redacting `Set-Cookie`, without exposing its value.
