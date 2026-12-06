# Is CoinLedger Legit? What $49 Buys, How the 14-Day Refund Really Works, and Who Should Skip It (All Five Plans Compared)

Yes. CoinLedger is a real crypto tax product that has been operating since 2018, it never holds your coins, and it pulls exchange history through read-only API keys or a public wallet address. The only incident on record is a November 2025 breach at its analytics vendor Mixpanel, which exposed user email addresses and no passwords, private keys, tax forms or transaction data. Reports are a one-time purchase per tax year, starting at **$49 for up to 100 transactions**.

Below you'll find the full plan table, the counting rules that set your price, the refund conditions most people misread, and the cases where another tool fits better.

> Most filers with an ordinary trading year need **Hobbyist at $49 (up to 100 transactions)** or **Investor at $99 (up to 1,000)**. Your own transaction count is visible in the free tier before you pay anything. 👉 [Check the current per-year prices](https://coinledger.io/pricing?fpr=jvdnw8)

## All CoinLedger plans and what each one costs

Every tier is billed once per tax year, in US dollars, and each tax year is a separate purchase. Nothing here is a subscription.

| Plan | Transactions included | Price (USD, per tax year) | What it covers | Get it |
| --- | --- | --- | --- | --- |
| Free | Tracking only | $0 | Import, unlimited wallet and exchange syncs, portfolio tracking, capital gains overview. No report download | [Start with the free tier](https://coinledger.io/pricing?fpr=jvdnw8) |
| Hobbyist | Up to 100 | $49 | One tax report for one year | [Hobbyist, $49 per year](https://coinledger.io/pricing?fpr=jvdnw8) |
| Investor | Up to 1,000 | $99 | One tax report for one year | [Investor, $99 per year](https://coinledger.io/pricing?fpr=jvdnw8) |
| Pro | 3,000+ | From $199 | One report; extra transactions bought inside the app | [Pro, from $199](https://coinledger.io/pricing?fpr=jvdnw8) |
| Unlimited | 10,000+ | $499 | Listed in CoinLedger's pricing help article rather than the main pricing page | [See the $499 tier details](https://coinledger.io/pricing?fpr=jvdnw8) |

All plans include unlimited wallet and exchange syncs, 1,000+ integrations and customer support. The paid reports add IRS Form 8949, international reports, an income report, and capital gains and audit-trail reports.

One number to watch: CoinLedger's pricing help article shows a checkout example with Hobbyist at **$49.99**, while the pricing page lists $49. Confirm the total on the payment screen before you enter card details.

## The parts of CoinLedger that make it legitimate

The strongest evidence isn't a trust badge. It's that CoinLedger can't touch your money in the first place. Exchange connections run through read-only API keys, so the software sees your trade history and has no ability to move funds. Wallets are imported by pasting a public address, which is how Solana and Phantom imports work: no API key, no file upload, no signing anything. CoinLedger doesn't ask for seed phrases or private keys, and a support agent who asks for one is not a support agent.

Second, there's a track record. The company has been operating since 2018, with identifiable founders and a user base large enough that its pricing and policies are publicly documented and dated. A check of coinledger.io against six sources in December 2026 found the site live, fees published, and the product available in the US.

Third, the paperwork is out in the open. The refund policy, the pricing FAQ and the security notice are all published help-centre articles with dates on them, not buried in a checkout flow. That matters more than it sounds: the limits that affect your money are written down where you can read them before paying.

On account security, CoinLedger stores passwords hashed with PBKDF2 and HMAC-SHA256, a 128-bit salt, 256-bit subkeys and 10,000 iterations, with traffic over TLS at 256-bit encryption. There is no published third-party audit or certification that I could verify, so if your situation requires one, ask support directly rather than assuming.

### The Mixpanel incident, without the euphemisms

On 9 November 2025, an attacker phished into Mixpanel, the analytics vendor CoinLedger uses, and exported two datasets of CoinLedger user analytics profile information. Email addresses were in there. According to CoinLedger's own notice, account logins, passwords, private keys, tax forms and transaction data were not involved, and the main risk to users is phishing and spam.

What that means in practice: expect emails that mention CoinLedger and ask you to log in, "verify" an account or resolve a tax issue. Don't click through. Type coinledger.io into the address bar yourself. A leaked email address is a nuisance; it is not a path to your coins, because CoinLedger never held the keys to them.

## What you actually pay over several years

The per-year structure is where budgets go wrong. Three years of back taxes at 400 transactions each is 3 × $99 = **$297**, not $99. If you're filing 2023, 2024 and 2025 in one sitting, price it that way before you start.

Upgrades are handled fairly. If you pay for Investor and later import a missed exchange that pushes the year past 1,000 transactions, CoinLedger prompts you to move up a tier and charges only the difference. At list prices, Investor to Pro is another $100. What you can't do is downgrade after purchase, so buying the smallest tier that fits your real count is the cheaper direction to be wrong in.

Editing and re-downloading are free once you've bought a year, as long as the transaction count stays inside your tier. Fix a label, regenerate the report, download again. No second charge.

There's also a discount code doing the rounds, **CRYPTOTAX10**, quoted at 10% off. I couldn't find it displayed anywhere on the pricing page, so treat it as something to try in the checkout field and verify against the total rather than a guaranteed price.

## The 14-day refund has three conditions, and a download ends it

The pricing page says you get a full refund within 14 calendar days if you're not satisfied with the report. The detailed policy, dated April 2025, is narrower, and all three conditions must hold:

1. You request the refund within 14 days of purchase.
2. You have not downloaded any tax report.
3. A verifiable bug or product limitation, confirmed by CoinLedger's technical support team, stopped you getting an accurate report.

Downloading a report kills the refund even if you're inside the 14 days. So does changing your mind. The policy explicitly excludes trouble importing the exported file into tax software (support will test the file first and refund only if it's actually corrupted) and missing transaction data. Missing cost basis warnings are flagged by design, so they don't count as a software limitation either.

Buying the wrong tax year is fixable, but only if you contact support immediately and haven't downloaded the mistaken report. Once it's downloaded, or once 14 days pass, the answer is no.

The practical sequence: import everything in the free tier, check the transaction count and the missing-basis warnings, buy the year, look over the numbers, and only then download. If you buy on 1 February, your refund window closes on 15 February.

If the report comes out clean and you're filing, this is the point where paying makes sense. 👉 [Buy the tax year you need](https://coinledger.io/pricing?fpr=jvdnw8)

## How CoinLedger counts your transactions

Transaction count is the only thing that decides your price, so it's worth knowing what lands in the tally.

Counted: buys, sells, trades, fees, income, payments and transfers. Not counted: self-transfers between wallets you own, since moving your own coins isn't a taxable event. Also deducted: micro-transactions, defined as staking transactions, interest payments and small payouts to your wallets, with a value threshold of $25. You can see whether the deduction is being applied in the Usage and Plan Indicator on the Tax Reports page.

The free tier displays your count before you pay, which makes tier selection mostly mechanical. Where it gets uncomfortable is high-volume trading. Tiers stop at 100, 1,000 and 3,000 transactions, and beyond 3,000 you buy extra transactions inside the app. Active memecoin traders can blow past Pro quickly, and CoinLedger's official pages don't mention any memecoin-specific or Pump.fun handling, so check your count before committing to a year.

## Does it do the job you need done?

For a US filer, the core output is IRS Form 8949 plus capital gains and income reports, exportable to TurboTax Online and Desktop, TaxAct, H&R Block Desktop and TaxSlayer. CoinLedger supports 20,000+ assets and both FIFO and LIFO cost basis methods.

Two features separate it from a basic calculator. Missing cost basis warnings get flagged and CoinLedger tries to match your on-chain activity to fill the gap, rather than defaulting the basis to zero and inflating your gains. And there's an "Add Tax Professional" panel: your accountant reviews and edits inside the account for free, while you buy the report.

Paid plans also include tax-loss harvesting suggestions drawn from your history, plus coverage for staking, airdrops, yield farming, lending, NFTs, margin and futures, mining income and DeFi positions.

The limits are real, though. CoinLedger takes card payments through Stripe and does not accept cryptocurrency. Complicated flows sometimes import with thin context, so a multi-step DeFi interaction or a bridge between obscure networks may need manual relabelling, and that review sits with you, not the software. Availability is solid in the US and UK, only partial in the EU, and CoinLedger publishes country tax guides for around a dozen other jurisdictions. Its own pricing page displays a 4.7 average from 1,200+ reviews; that's the vendor's page, so weigh it as marketing rather than independent testing.

## Who should buy something else

Three groups should hesitate.

Anyone catching up on five or more years: each year is a separate purchase, and the total climbs fast. People who want a generous refund window or the freedom to change their mind after downloading: the policy won't cover it. And very high-volume traders whose counts run into the tens of thousands, where per-transaction pricing punishes you and a competitor's flatter pricing may work out cheaper. Koinly, for instance, has been listed at a paid entry price of about $59 a year; check its current terms yourself, since pricing in this category moves.

For everyone else filing a normal year in the US or UK, the pricing is predictable and the free tier removes most of the guesswork.

## FAQ

**Is CoinLedger a scam?** No. It's a live product operating since 2018 with published pricing, a published refund policy, and no custody of user funds. No scam reports were found in the checks I reviewed.

**Is it safe to connect my exchange?** API keys are read-only, so the connection can view history but can't trade or withdraw. Wallet imports need only a public address. CoinLedger never needs a seed phrase.

**How much does it cost in total?** $0 for tracking, $49 for up to 100 transactions, $99 for up to 1,000, from $199 for 3,000+, and $499 for 10,000+, each per tax year. Multiply by the number of years you're filing.

**Can I get my money back?** Within 14 days, only if you haven't downloaded a report and support verifies a bug or product limitation.

**Does it support Solana and Phantom?** Yes. Paste the public wallet address and CoinLedger imports the on-chain history without an API key or file upload.

**What does the free plan actually do?** Portfolio tracking, unlimited wallet and exchange syncs, a capital gains overview and your transaction count. Downloading reports and connecting to TurboTax or TaxAct require a paid tier.

**Do I have to pay extra for my accountant?** No. Tax professionals use the platform free; the client buys the report and invites them in.

## How to choose, in one pass

Under 100 transactions for a single year: Hobbyist at $49. Between 100 and 1,000: Investor at $99. Over 3,000: start on Pro and add transactions only if your count demands it. Filing more than one year: multiply the tier price by the number of years before you commit.

Two things to confirm at the end. Check the checkout total, because the help-centre example shows Hobbyist at $49.99 rather than $49. And read your transaction count in the free tier first, since that number, not your portfolio size, is what you're paying for. If the figure and the imports look right, 👉 [pick your plan and buy the tax year](https://coinledger.io/pricing?fpr=jvdnw8).
