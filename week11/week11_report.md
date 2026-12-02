# CKB Weekly Report - Week 11

**Reporting period:** 26 November - 2 December 2026  
**Publication date:** _(to be filled in)_  
**Participant:** Tran Huy Hiep  

---

## 1. Summary

After the week 10 report, Neon suggested a live in-wallet demonstration: a user makes a transaction and, before signing, sees a clear explanation of what it will do. This week I built that. The explanation still comes from the same code as `/sign` (no LLM), and now it runs in a browser wallet.

**What was added**
- **P. The analysis runs in a browser.** The network (mainnet or testnet) can be chosen at run time instead of only from an environment variable, and there is one entry point, `explainTransaction`, shared by the Telegram bot, the signer wrapper and the wallet. A 507 KiB bundle runs in a real Chromium and gives the **same text as Node** for the same transaction.
- **Q. `explainBeforeSigning`, a wrapper for any CCC signer.** It stops before signing, builds the explanation from the *prepared* transaction (the exact one that would be signed), and asks a `confirm` callback. If the answer is no, the real signer is never called. I did not fork CCC or JoyID: the wrapper works with every signer CCC offers.
- **R. A demo wallet page** (`web/wallet.html`, testnet by default). The key is created in the browser. Flow: enter recipient and amount, press *Review and send*, read the explanation (green, yellow or red), then *Sign and send* or *Cancel*. It has four example buttons and a language choice (en, zh, vi).
- **S. JoyID (testnet).** The wallet page has a *Connect JoyID* button that uses CCC's own JoyID signer behind the same explanation gate. With a real passkey I connected a JoyID testnet account, read the explanation, confirmed in the JoyID window, and sent three payments (normal, to a new address, to a burned address). Using it also exposed a false alarm in my own checks, which I fixed (section 3).
- **Tests:** 488 → 510, all offline.

---

## 2. Evidence

| # | Case | Result | Evidence |
|---|---|---|---|
| 1 | All tests and type check | 510 passed, typecheck clean; `npm run check:sign` still **20/20** | [`evidence/0_tests_510.txt`](./evidence/0_tests_510.txt) |
| 2 | P: a real Chromium runs the bundle on a mainnet transaction (witnesses removed) | The text equals Node's output for the same call. The page has no `process`, so the code does not depend on Node | [`evidence/P_browser_vs_node.txt`](./evidence/P_browser_vs_node.txt) |
| 3 | R: wallet page in the browser | Shows the testnet address and the faucet balance, 10000 CKB | [`wallet/01_wallet_home.png`](./wallet/01_wallet_home.png) |
| 4 | R: normal payment of 70 CKB | 🟢 `You pay 70.0000928 CKB in total, of which 0.0000928 CKB is the network fee`, receiver `+70 CKB` | [`wallet/02_review_normal_green.png`](./wallet/02_review_normal_green.png) |
| 5 | R: 100 CKB to a new address | 🟡 `100 CKB goes to …, which has no transaction history on chain. Check the address: a typo would lose the funds.` | [`wallet/03_review_new_address_yellow.png`](./wallet/03_review_new_address_yellow.png) |
| 6 | R: payment to a burned address | 🔴 `70 CKB goes to a burned lock; it can never be spent.` | [`wallet/04_review_burned_red.png`](./wallet/04_review_burned_red.png) |
| 7 | R: unusually high fee | 🟡 `Fee is 0.0232 CKB, higher than usual.` | [`wallet/05_review_high_fee_yellow.png`](./wallet/05_review_high_fee_yellow.png) |
| 8 | R: same warning as case 5 in Vietnamese | Same numbers, text in Vietnamese | [`wallet/06_review_new_address_vietnamese.png`](./wallet/06_review_new_address_vietnamese.png) |
| 9 | R: Cancel really cancels | After 5 reviews that were all cancelled, the chain shows **only the faucet deposit** for the demo address: nothing was signed or sent | [`evidence/R_wallet_testnet.txt`](./evidence/R_wallet_testnet.txt) |
| 10 | R: Sign really signs, and the explanation was true | One normal payment signed and sent: `0x0faafc73…47730a7`, committed. Read back with `/tx <hash> <address>`, the fee (0.0000928 CKB) and `You pay 70.0000928 CKB` equal what the wallet showed before signing | same file; screen before signing: [`wallet/07_review_before_real_signature.png`](./wallet/07_review_before_real_signature.png) |
| 11 | S: JoyID through the same wrapper, no passkey needed | Test with the **real** JoyID signer class (saved connection, no popup): saying no stops before the popup opens, and the explanation is built for the JoyID address and for the transaction JoyID prepared (its cell deps included) | unit test `test/explainSigner.test.ts` |
| 12 | S: JoyID, normal payment of 70 CKB, with a real passkey | Wallet shows `Signer: JoyID`; explanation `You pay 70.0003098 CKB in total, of which 0.0003098 CKB is the network fee`; the JoyID window then shows `-70.0003098 CKB` and fee `0.0003098`; `Signed and sent` | [`evidence/0_ckb_demo_wallet.png`](./evidence/0_ckb_demo_wallet.png), [`1_normal_payment.png`](./evidence/1_normal_payment.png), [`2_normal_payment_sign.png`](./evidence/2_normal_payment_sign.png), [`3_success_normal_payment.png`](./evidence/3_success_normal_payment.png) |
| 13 | S: JoyID, 100 CKB to a new address | The 🟡 warning for a new recipient appears before JoyID is asked; JoyID shows `-100.0003098 CKB`; sent | [`evidence/4_new_address.png`](./evidence/4_new_address.png), [`5_new_address_sign.png`](./evidence/5_new_address_sign.png), [`6_success_new_address.png`](./evidence/6_success_new_address.png) |
| 14 | S: JoyID, payment to a burned address | 🔴 `70 CKB goes to a burned lock; it can never be spent.` was shown, then I chose to continue on purpose (test coins), and JoyID signed it | [`evidence/7_burned_address.png`](./evidence/7_burned_address.png), [`8_burned_address_sign.png`](./evidence/8_burned_address_sign.png), [`9_success_burned_address.png`](./evidence/9_success_burned_address.png) |
| 15 | S: the four JoyID transactions read back from testnet with `/tx <hash> <address>` | All four `committed`, fee 0.0003098 CKB, `You pay` 70.0003098 / 70.0003098 / 100.0003098 / 70.0003098 CKB: the amounts and the fee equal what the explanation and the JoyID window showed before signing | [`evidence/S_joyid_txs_on_chain.txt`](./evidence/S_joyid_txs_on_chain.txt) |
| 16 | S: fix for a false red alarm (see section 3) | Right after sending a payment, a second review built on its unconfirmed change now gives only `info: input_pending`, level OK; before, it gave 🔴 `already spent` | [`evidence/S_pending_input_fix.txt`](./evidence/S_pending_input_fix.txt) |

**What the evidence does not show**
- **JoyID testnet only, one account, one browser.** The cases above used one JoyID testnet account on my own machine (from `localhost`). Other wallets (MetaMask, mobile wallets) are untested. A signer that signs through its own wallet "send" API and never exposes the raw transaction would be gated only partly.
- **Screenshot `4_new_address.png` shows the false red alarm** (`Input … is already spent`), taken before the fix in case 16. The wallet used a new account's change from a payment sent seconds earlier. I kept the screenshot because it is how the bug was found. The fix is checked on testnet with the demo key, not re-shot with JoyID.
- **Two "Popup closed" errors** in the activity log come from me closing the JoyID window; they are not failures of the wallet.
- **Fee differs by signer.** JoyID's transaction fee (0.0003098 CKB) is larger than the demo key's (0.0000928 CKB) because JoyID reserves a larger signature space. The explanation shows the fee of the prepared transaction, so it matches what JoyID signs.
- **The browser is a headless Chromium on a server** (Playwright), driven by a script. I did not use my own Chrome, and I have not tried Firefox or Safari.
- **Testnet only.** All wallet runs used testnet CKB from the faucet. The mainnet wallet mode exists behind a URL parameter with a red warning, and I did not run it.
- **Not published.** The page runs locally. It is not on GitHub Pages, so nobody else can click it yet.
- **The thresholds are still my own defaults** (100 CKB for a new recipient, 0.01 CKB for a high fee, and so on), not calibrated. The demo explains a transaction; I do not claim it protects anyone.
- Chinese and Vietnamese texts still lack a native speaker's review. The LLM eval still has no accuracy number (no key).

---

## 3. Key Learnings

- **Wrap at the point that is signed.** CCC's `sendTransaction` first prepares the transaction (fee, witnesses, cell deps) and then signs it. If I had explained the raw transaction, the user would have seen a missing cell dep that is not real. The wrapper therefore prepares first and explains the prepared transaction.
- **Test the refusal, not only the success.** The key test is "the user says no, so the real signer is never called", for all three entry points. I broke the check on purpose and four tests failed, which shows the tests do guard it.
- **A global setting is what stops code from moving.** The network was a constant read from the environment when the module loaded. A browser has no environment, so I made it switchable at run time. My first idea, two networks side by side in one process, would have touched 34 places for little value, so I dropped it and wrote that in the plan.
- **Keep secrets out of a published folder.** My report folder is pushed to GitHub. I moved the test key outside it and then searched the folder for the key. The key is for testnet and worth nothing, but the habit matters.
- **Use the real wallet, not only my own tests.** Sending two payments in a row with JoyID showed me a red `already spent` on a perfectly valid second payment. The input was the change of the first payment, which was still in the pool. CKB allows that, but my check treated "not live" as "spent". Unit tests never covered it because my fake data always had confirmed inputs. The fix separates "output of a pending transaction" (information) from "spent" (red), and has tests for both, plus a testnet run.
- **Check the unfunded path too.** Before the faucet money arrived, I ran the page with an empty wallet and saw the error `Insufficient CKB` instead of a blank screen, which exposed a bug in my test script that clicked a button that was not there.

---

## 4. Challenges

| Challenge | Solution |
|---|---|
| The Chrome extension was not connected, so I could not drive a browser | Used the Chromium that Playwright had already downloaded on the server, in headless mode |
| The analysis read `process.env` and chose the script registry when the module loaded | A `setNetwork` function with live bindings; the registry looks up by the current network on every call (3 tests) |
| A wallet needs funds before any transaction can be built | I created a throwaway testnet key and asked for faucet money by hand. I did not script the faucet |
| The faucet key and the report folder had to stay apart | Key stored in a private folder outside the repository; checked that the repository does not contain it |
| A script in the scratch folder could not import project packages | Moved one-off scripts into the project's `scripts/` folder and deleted them afterwards |

---

## 5. Limits and Next Steps

- Re-take the new-address screenshots with JoyID after the fix, and try one other wallet.
- A cell that is really spent but was created only seconds ago is now shown as information if its transaction is still pending, and red once it is confirmed and not live. I have not tested what a node that lags behind the others would show.
- If Neon wants to click it, publish the demo page (for example GitHub Pages). This is a public action, so I will do it only after I am told to.
- Show a short screen recording of the whole flow, not only screenshots.
- Look at the time it takes from pressing *Review and send* to seeing the explanation, and decide whether the cache from week 10 should also apply in the browser.
- Not done: fallback RPC, down-alert, backups, address labels, the LLM eval (needs a key).

---

## 6. Reflection

The idea was easy to state and the work was in the details: which transaction to explain, what to do when the answer is "no", and what to do when the analysis itself fails. I chose to ask the user in that last case instead of blocking or silently signing. The wallet is a test wallet, so I will describe it as a demonstration of the explanation, and not as a safe wallet.
