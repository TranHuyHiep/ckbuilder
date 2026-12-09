# CKB Weekly Report - Week 12

**Reporting period:** 3 - 9 December 2026  
**Publication date:** 9/12/2026
**Participant:** Tran Huy Hiep  

---

## 1. Summary

In week 11 the demo wallet ran only on my server's `localhost`, so nobody else could try it. This week I published it, checked the published copy from the outside, and finished the "next steps" that did not need a phone or another person: a screen recording of the whole flow, a measurement of how long the review takes, and tests for the rules that make a published copy safe to open. The explanation still comes from the same code as `/sign` (no LLM).

**What was added**
- **T. The demo wallet is public (testnet only):** <https://ckb.75-119-138-128.sslip.io/>. Static files behind Caddy with HTTPS, a strict Content Security Policy (scripts only from the same site, no frames), and `Cache-Control: no-cache` so an update shows at once. Before publishing I changed the page: away from `localhost` it is **always testnet** and **ignores `?key=`**, every error text is escaped before it is shown, long addresses wrap, and the page explains in one line how to try it.
- **U. The URL rules are now code with tests.** The rules above moved from `wallet.ts` into a small function, `walletSettings(hostname, search)` in `web/params.ts`, with 9 tests. The host must be exactly `localhost`, `127.0.0.1` or `[::1]`; `localhost.evil.example` is not local.
- **V. Review time measured.** From the click on *Review and send* to the review window: median about **1.4 s**, first review after loading about **3.7 s**, with 4 to 6 RPC requests per review. I decided **not** to add a browser cache (section 3).
- **W. Screen recording** of the whole flow (new address, burned address, high fee in Vietnamese, then one real signature) and two testnet payments read back from the chain.
- **Fix found by the outside check:** the browser asked for `/favicon.ico`, which does not exist, and logged a 404 error in the console. The page now declares an inline icon.
- **Tests:** 510 → 519, all offline. Type check clean.

---

## 2. Evidence

| # | Case | Result | Evidence |
|---|---|---|---|
| 1 | All tests and type check | 519 passed in 19 files, typecheck clean | [`evidence/0_tests_519.txt`](./evidence/0_tests_519.txt) |
| 2 | T: public page, plain visit, from outside the server | Label `testnet`, a new `ckt1…` address, balance `0 CKB` | [`wallet/01_public_home.png`](./wallet/01_public_home.png), [`evidence/A_public_page_check.txt`](./evidence/A_public_page_check.txt) |
| 3 | T: reload | Same address after reload (the key stays in the browser) | same file |
| 4 | T: *Review and send* with an empty wallet | `Could not build the transaction: Insufficient CKB, need 70 extra CKB`; no review window opens, nothing is signed | [`wallet/02_public_unfunded.png`](./wallet/02_public_unfunded.png) |
| 5 | T: HTML typed into the recipient field (`<img … onerror=…>`) | The text is shown as text in the error line; no element is created and the script does not run | `A_public_page_check.txt` |
| 6 | T: `?network=mainnet&key=<a new random key>` on the public page | Label stays `testnet`, no mainnet banner; the page's address is **not** the address of the key in the URL, so the key was ignored | [`wallet/03_public_mainnet_param_ignored.png`](./wallet/03_public_mainnet_param_ignored.png) |
| 7 | T: phone-sized screen (390 × 844) | No horizontal scrolling, the address wraps | [`wallet/04_public_mobile.png`](./wallet/04_public_mobile.png) |
| 8 | T: browser console | First run: **7/8**, one `404` (favicon). After the fix: **8/8**, no console or CSP error | `A_public_page_check.txt` |
| 9 | T: response headers | `content-security-policy`, `strict-transport-security`, `x-frame-options: DENY`, `x-content-type-options: nosniff`, `cache-control: no-cache` present. The published files have the same SHA-256 as the built ones | same file |
| 10 | U: rules for the URL | 9 tests: public host ignores mainnet and `?key=`; a look-alike host is not local; locally, mainnet can be chosen, a well-formed key is taken on testnet only, a malformed key is rejected | `test/walletParams.test.ts` |
| 11 | U: do the tests guard the rule? | I forced `isLocal` to true: **4 of 9 tests fail**. Restored: 9/9 | [`evidence/B_mutation.txt`](./evidence/B_mutation.txt) |
| 12 | V: review time, 5 rounds × 4 examples, every review cancelled | Median: normal 1460 ms, new address 1438 ms, burned 1381 ms, high fee 961 ms. First review after load 3711 ms. RPC requests per review: 4 to 6 (8 on the first). **20 of 20 cancelled, 0 sent** | [`evidence/C_review_latency.txt`](./evidence/C_review_latency.txt) |
| 13 | W: recording of the whole flow (about 40 s) | 🟡 new address → Cancel; 🔴 burned lock → Cancel; 🟡 high fee in Vietnamese (`Phí là 0.0232 CKB, cao hơn thường lệ.`) → Cancel; 🟢 normal payment → *Sign and send* | [`wallet/wallet_flow.webm`](./wallet/wallet_flow.webm), texts in [`evidence/D_recorded_flow.txt`](./evidence/D_recorded_flow.txt), [`wallet/05_review_before_signing.png`](./wallet/05_review_before_signing.png), [`wallet/06_after_signing.png`](./wallet/06_after_signing.png) |
| 14 | W: the two payments signed this week, read back with `/tx <hash> <address>` | `0x02ac5160…d09073fe` (block 23333083) and `0xadc7a43d…5e3f10be` (block 23333092): both `committed`, fee 0.0000928 CKB, `You pay 70.0000928 CKB`, the same numbers the review window showed before signing | [`evidence/E_sent_txs_on_chain.txt`](./evidence/E_sent_txs_on_chain.txt) |

**What the evidence does not show**
- **Nobody else has used the public page yet.** All checks were made by me with a script. I have not shared the link, so I do not know whether a new user understands the faucet step.
- **Headless Chromium only.** The public page was opened by Playwright on my server, not by a real phone or by Firefox or Safari. The "phone" case is only a small window in the same browser.
- **The public checks sign nothing.** A visitor's wallet starts empty, so a real signature on the public page needs the faucet. The two signed payments (case 14) were made on the local copy with my funded demo key. The code is the same file; only `?key=` differs.
- **Two payments, not one.** My first recording attempt failed (no video, see section 4) after the payment had already been sent, so I ran it again. Both payments are listed and both are correct.
- **The time in case 12 is from my server** (in Europe) to the public testnet node, 5 rounds only. A user in Vietnam would see different numbers. The time includes building the transaction, not only the explanation.
- **The video** has no sound and no mouse pointer, and it is a `.webm` file (plays in a browser).
- **Still not done from week 11:** re-take the JoyID screenshots after the pending-input fix (needs my passkey on a real device), try a second wallet, a native speaker's review of Chinese and Vietnamese, and the LLM eval (no key).

---

## 3. Key Learnings

- **Publishing changes who writes the URL.** On `localhost`, `?key=` was a test convenience. On a public site anyone can send a link with *their* key in it: the victim would see a working wallet, fund it, and the sender could spend the funds. That is why a public copy now ignores `?key=` and mainnet mode, and why the check is an exact host match (a host like `localhost.evil.example` must not count).
- **A clean console is a check of its own.** The page worked, and every visible check passed, but the browser logged a 404 for `favicon.ico`. It was harmless, but I would have missed it without counting console errors as a failure.
- **Measure before adding a cache.** I expected the review to be slow and planned to reuse the week 10 cache in the browser. The numbers say otherwise: a review needs 4 to 6 small RPC requests and takes about 1.4 s; only the first one is slower (3.7 s, cold connection). A cache would also risk showing an old balance or an input that was just spent, which is exactly the false alarm I fixed in week 11. So no cache for now.
- **Move a rule out of the page to test it.** The URL rules lived in browser code that tests could not import. A 20-line pure function made them testable, and breaking it on purpose showed that the tests catch it.
- **Keep the tools at a known version.** The default `node` on the server is 18, and the test runner needs 22; the first test run failed before running anything. Playwright also wanted a newer ffmpeg than the one installed. I now start every run with Node 22.

---

## 4. Challenges

| Challenge | Solution |
|---|---|
| The test runner failed to start (`styleText` is missing in `node:util`) | The shell used Node 18. Ran everything with Node 22 from nvm |
| Video recording needed Playwright's ffmpeg 1013; only 1011 was on disk | First I linked 1011 in its place: the run went on, the payment was sent, but **no video was written** and no error was shown. Removed the link and installed the matching ffmpeg with `playwright-core install ffmpeg` |
| The RPC counter showed 0 requests | CCC's public client talks over a WebSocket, not HTTP. Counted WebSocket frames instead |
| A public page cannot be tested with a funded key (`?key=` is ignored there, on purpose) | Public checks cover everything up to building a transaction; the signing path is shown on the local copy, which runs the same files |
| Showing the latest version right after an update | Caddy sends `Cache-Control: no-cache`; I compared the SHA-256 of the built and the published files |

---

## 5. Limits and Next Steps

- **Send the link to Neon** and ask one or two people to try it from their own phones; note where they get stuck (most likely the faucet step).
- Re-take the JoyID new-address screenshots after the pending-input fix, with my passkey on a real device.
- Try a second wallet behind the same explanation gate, and open the page in Firefox and Safari.
- Measure the review time from Vietnam, not only from the server.
- The public page has no usage numbers by design (no tracking). If I need them, count page loads in the Caddy log, not in the page.
- Not done: native speaker review (zh, vi), fallback RPC, down-alert, backups, address labels, the LLM eval (needs a key).

---

## 6. Reflection

Publishing looked like copying two files, but it changed what the page must defend against: the URL now comes from strangers, and the page must not trust it. Most of the week went into checking the public copy from the outside, and the only bug found (the 404) came from reading the console, not from looking at the page. The review time was better than I feared, so I measured instead of building a cache I did not need. The page is still a demonstration of the explanation on testnet; I will call it that, and not a safe wallet.
