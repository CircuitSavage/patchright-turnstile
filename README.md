<div align="center">

# patchright-turnstile

**Solve Cloudflare Turnstile in a [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright-python) page.** Read the sitekey, get a token from Peak, put it back in the widget. One call, async or sync.

<p>
  <img src="https://img.shields.io/badge/python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/patchright-async%20%2B%20sync-00A67E?style=for-the-badge" alt="Patchright">
  <img src="https://img.shields.io/badge/license-MIT-007EC7?style=for-the-badge" alt="MIT License">
</p>

</div>

---

Patchright is a patched Playwright that removes the CDP leaks (`Runtime.enable` and friends) detectors look for. That gets you through a lot of bot checks. It does not answer a Turnstile challenge, because the token comes from Cloudflare's risk engine and not from a click. This package hands the `(url, sitekey)` to a solver and writes the returned token back into the page. Your cookies, TLS and session stay in your own browser.

```python
from patchright_turnstile import solve_turnstile

token = await solve_turnstile(page, api_key="pk_your_api_key")
```

## Install

```bash
pip install patchright-turnstile patchright
patchright install chromium
```

The package itself has no runtime dependencies.

## Use it

```python
import asyncio, os
from patchright.async_api import async_playwright
from patchright_turnstile import solve_turnstile

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch_persistent_context(
            "./profile", channel="chrome", headless=False, no_viewport=True
        )
        page = browser.pages[0]
        await page.goto("https://site-with-turnstile.example/login")

        await solve_turnstile(page, os.environ["PEAK_API_KEY"])

        await page.click("button[type=submit]")
        await browser.close()

asyncio.run(main())
```

Sync API:

```python
from patchright_turnstile import solve_turnstile_sync

solve_turnstile_sync(page, os.environ["PEAK_API_KEY"])
```

`solve_turnstile` finds the sitekey, requests a token, fills every `cf-turnstile-response` field, and calls the widget's `data-callback` if the page set one. The sitekey lookup tries a `data-sitekey` attribute, then a `turnstile.render()` call recorded by `watch_turnstile` (next section), then the URL of the `challenges.cloudflare.com` frame in `page.frames`. It keeps looking for up to `sitekey_wait` seconds, so a widget that loads late is fine.

## Widgets drawn with `turnstile.render()`

Many sites draw the widget from JavaScript with `turnstile.render(el, {sitekey, callback})`. The element then has no `data-sitekey` and no `data-callback`. The iframe sits in a closed shadow root that selectors and page JavaScript can't reach, and the callback is a function only the site's own code holds.

`solve_turnstile` still gets the sitekey on those pages, because Patchright lists the Cloudflare frame and the key is a path segment of its URL. It fills `cf-turnstile-response` too. What it can't do alone is run a callback it can't see, so a React or Vue form that keeps the token in its own state never learns the solve happened.

Call `watch_turnstile` before `goto`. It adds an init script that records each `turnstile.render()` call, and `solve_turnstile` then runs the recorded callback with the token.

```python
from patchright_turnstile import solve_turnstile, watch_turnstile

page = await context.new_page()
await watch_turnstile(page)          # or pass the BrowserContext to cover every page
await page.goto("https://peak.fo/demo/cloudflare-turnstile")
await solve_turnstile(page, os.environ["PEAK_API_KEY"])
await page.get_by_role("button", name="Submit").click()
```

That snippet runs against Peak's [live Turnstile demo](https://peak.fo/demo/cloudflare-turnstile), which renders explicitly and checks the token against Cloudflare's siteverify. With the watch the page reports "Verified valid". Without it the hidden field is filled, the page's own token box stays empty and Submit fails. `watch_turnstile_sync` does the same for the sync API.

## The isolated-context catch

Patchright runs `page.evaluate()` in an isolated JavaScript context by default. In that context `window.yourCallback` does not exist, so a plain Playwright injection script can fill the hidden input and still fail to fire the page's success handler. This package passes `isolated_context=False` for the sitekey lookup and the injection step, so both see the page's own `window` and the callback runs there. If you inject tokens yourself, do the same:

```python
await page.evaluate("window.onTurnstileOk('TOKEN')", isolated_context=False)
```

## Matching the exit IP

Turnstile scores the IP that submits the token. If your browser goes through a proxy, give the solver the same one:

```python
await solve_turnstile(page, api_key, proxy="http://user:pass@host:port")
```

With `proxy=` the solve goes to Peak as `turnstiletask` and runs through your proxy. Leave it off and the solve goes out as `turnstiletaskproxyless`, which needs only the sitekey and the URL. Both bill the same rate. Proxyless works on many sites; test yours.

## API

`await solve_turnstile(page, api_key=None, proxy=None, sitekey=None, timeout=180.0, sitekey_wait=10.0)` returns the token string.

- `api_key`: Peak key. Falls back to the `PEAK_API_KEY` environment variable.
- `proxy`: optional, e.g. `http://user:pass@host:port`. Picks the Peak task as described above.
- `sitekey`: skip DOM detection and use this one.
- `timeout`: seconds to wait for the solver.
- `sitekey_wait`: seconds to keep looking for the widget before raising. `0` checks once.

`solve_turnstile_sync` takes the same arguments for Patchright's sync API. Failures raise `PeakError`.

`await watch_turnstile(page_or_context)` and `watch_turnstile_sync(page_or_context)` record `turnstile.render()` calls. Call them before `goto`.

`sitekey_from_src(url)` pulls the sitekey out of a Turnstile iframe URL, path form or the older `?sitekey=` form, and returns `None` for anything else.

## Troubleshooting

Every failure raises `PeakError` with a string you can grep for. The three cases at the bottom raise nothing, which makes them harder to spot.

- **`PeakError: Peak HTTP 400: {"success":false,"error":"Missing required fields: sitekey, url, proxy","error_code":"missing_fields"}`** You are on 0.1.1 or older and called without `proxy=`. Those versions always sent `turnstiletask`, which Peak rejects when no proxy comes with it, so every no-proxy call failed. Upgrade: `pip install -U patchright-turnstile`. From 0.1.2 a call with no proxy goes out as `turnstiletaskproxyless`.
- **`PeakError: No Turnstile sitekey found on the page.`** On 0.1.2 and older this was raised on every page that draws the widget with `turnstile.render()`, Peak's own demo page included: those versions looked for a `data-sitekey` attribute or a `?sitekey=` iframe parameter, and such pages have neither. Run `pip install -U patchright-turnstile`. From 0.1.3 the sitekey comes from the widget's frame URL and the helper waits up to `sitekey_wait` seconds for the widget. If it still raises, the widget never loaded (check for a blocked `challenges.cloudflare.com` request) or the page is a full-page challenge with no widget. You can always pass `sitekey=` by hand. [How to find a Cloudflare Turnstile sitekey](https://blog.peak.fo/how-to-find-a-cloudflare-turnstile-sitekey/) shows where sites hide it.
- **`PeakError: No Peak API key.`** Neither `api_key=` nor `PEAK_API_KEY` held a key. Keys start with `pk_`; the free one comes from the [dashboard](https://peak.fo/?utm_source=github&utm_medium=readme&utm_campaign=packages&utm_content=patchright-turnstile).
- **`PeakError: Peak HTTP <status>: ...`** Peak rejected the request before solving. The text after the colon is the response body with Peak's own reason, for example a key it does not recognise or an empty balance.
- **`PeakError: Could not reach Peak: ...`** The HTTPS call to `api.peak.fo` failed on your side: DNS, TLS, a firewall, or a timeout. The `proxy=` argument is forwarded to Peak for the solve and is not used for this call.
- **`PeakError: Peak solve failed: ...`** Peak answered with `success: false`. The usual causes are a sitekey that does not belong to the page URL, or a `proxy=` Peak could not connect through. The [Cloudflare Turnstile error codes](https://blog.peak.fo/cloudflare-turnstile-error-codes/) post covers the widget-side codes (110200, 300030, 600010 and the rest) that sit behind many failed solves.
- **The token is in `cf-turnstile-response` but the page acts as if nothing happened** (button stays disabled, or the submit sends an empty token). The site rendered the widget with `turnstile.render()` and keeps the token in its own state through the callback it passed. Call `watch_turnstile(page)` before `goto` so the helper can run that callback. See [Widgets drawn with `turnstile.render()`](#widgets-drawn-with-turnstilerender).
- **`cf-turnstile-response` is empty when your own code reads it.** You read the field before the solve returned, or the page re-rendered the widget after injection and wiped the hidden input. Await `solve_turnstile`, then submit in the same step. [cf-turnstile-response is empty](https://blog.peak.fo/cf-turnstile-response-empty/) lists the causes in order, and [the cf-turnstile-response token explained](https://blog.peak.fo/the-cf-turnstile-response-token-explained/) covers what the server does with the token once it arrives.
- **The token is accepted, then the next request returns 403.** A Turnstile token proves one widget pass. A site that also runs the managed challenge wants a `cf_clearance` cookie tied to your IP and User-Agent, and a token does not give you one. [Turnstile token vs cookie](https://blog.peak.fo/cloudflare-turnstile-token-vs-cookie/) explains which artefact a page wants, [Cloudflare Turnstile 403](https://blog.peak.fo/cloudflare-turnstile-403-scraper-fix/) walks through the fix, and [the Cloudflare 5-second challenge explained](https://blog.peak.fo/the-cloudflare-5-second-challenge-explained/) covers the interstitial.

Two longer reads for this stack: [How to scrape Cloudflare-protected sites without getting blocked](https://blog.peak.fo/how-to-scrape-cloudflare-protected-sites-without-getting-blocked/) (also on [Hashnode](https://peakfo.hashnode.dev/how-to-scrape-cloudflare-protected-sites-without-getting-blocked)) and the [2026 Turnstile developer guide](https://blog.peak.fo/how-to-solve-cloudflare-turnstile-in-2026-dev-guide/).

## Getting a key

The solver behind this package is [Peak](https://peak.fo/?utm_source=github&utm_medium=readme&utm_campaign=packages&utm_content=patchright-turnstile). You pay only for solves that succeed, and the 1,000 free solves are enough to wire this up and test it. Peak also handles the Cloudflare 5-second challenge (`task_type: "cloudflare5stask"`); this package covers Turnstile.

<div align="center">

<a href="https://peak.fo/?utm_source=github&utm_medium=readme&utm_campaign=packages&utm_content=patchright-turnstile"><img src="https://img.shields.io/badge/Get_a_key-Peak-FF6B35?style=for-the-badge" alt="Peak"></a>
<br>
<sub><strong>$0.90 per 1,000 Turnstile solves</strong>, down to $0.35 at volume · pay only on success · 1,000 free solves · <a href="https://peak.fo/docs/turnstile?utm_source=github&utm_medium=readme&utm_campaign=packages&utm_content=patchright-turnstile">docs</a> · <a href="https://peak.fo/?utm_source=github&utm_medium=readme&utm_campaign=packages&utm_content=patchright-turnstile#pricing">pricing</a></sub>

</div>

## Related

Same pattern for other stacks: [cloudscraper-turnstile](https://github.com/CircuitSavage/cloudscraper-turnstile) (a `requests.Session` drop-in, no browser) · [turnstile-curl](https://github.com/CircuitSavage/turnstile-curl) (the `curl_cffi` companion, no browser) · [scrapy-turnstile](https://github.com/CircuitSavage/scrapy-turnstile) · [scrapling-turnstile](https://github.com/CircuitSavage/scrapling-turnstile) · [playwright-turnstile](https://github.com/CircuitSavage/playwright-turnstile) · [camoufox-turnstile](https://github.com/CircuitSavage/camoufox-turnstile) · [nodriver-turnstile](https://github.com/CircuitSavage/nodriver-turnstile) · [pydoll-turnstile](https://github.com/CircuitSavage/pydoll-turnstile) · [drissionpage-turnstile](https://github.com/CircuitSavage/drissionpage-turnstile) · [selenium-turnstile](https://github.com/CircuitSavage/selenium-turnstile) · [botasaurus-turnstile](https://github.com/CircuitSavage/botasaurus-turnstile) · [crawlee-turnstile](https://github.com/CircuitSavage/crawlee-turnstile) · [puppeteer-extra-plugin-turnstile](https://github.com/CircuitSavage/puppeteer-extra-plugin-turnstile) · [browser-use-turnstile](https://github.com/CircuitSavage/browser-use-turnstile) · [crawl4ai-turnstile](https://github.com/CircuitSavage/crawl4ai-turnstile). Full list in [awesome-turnstile-solvers](https://github.com/CircuitSavage/awesome-turnstile-solvers).

If you want to know what the widget does before it hands out a token, [cloudflare-turnstile-reversed](https://github.com/CircuitSavage/cloudflare-turnstile-reversed) documents the challenge flow, the widget parameters and the fingerprinting it runs.

## Notes

Use this on sites and accounts you're allowed to automate. Respect each target's Terms of Service and `robots.txt`. It is meant for automation, testing and public-data scraping, not credential stuffing or abuse. Not affiliated with Cloudflare or the Patchright project.

## License

MIT
