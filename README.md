# Is buildbase.app worth it? What does the free plan cap, when does $19 a month beat a $199 boilerplate, and who should skip it? (full plan table)

BuildBase is worth the subscription if auth, billing, workspaces and email are plumbing you would rather rent than maintain, and your product can live inside one hosted instance. The Free plan costs $0 and stops at 10,000 monthly active users, 1 GB of storage and 2 team members. Past that, Launch runs $19 a month with a 7-day trial that doesn't ask for a card. It is the wrong purchase if you want the source code in your own repo, expect to sell the codebase later, or you build on Vue, React Native, Nuxt or SvelteKit.

What follows: the full plan table, the $19-versus-$199 arithmetic that most comparisons only half finish, the costs that sit outside both numbers, and the five situations where a one-time boilerplate is the better call.

> **Quick pick for most readers:** start Free at $0. Upgrade to Launch at $19/month once you pass 10,000 MAU, 1 GB of storage or 2 team members. Treat Grow, Scale and Enterprise as later decisions, because the verified pricing page doesn't itemize what the extra tiers actually raise.
>
> 👉 [Check the current BuildBase plan list and prices before you decide](https://www.buildbase.app/pricing?via=cash20)

## Every BuildBase plan, side by side

The numbers below come from BuildBase's pricing page as verified on 31 October 2026. That page runs a countdown on it, so confirm the figure on the live page before you enter a card.

| Plan | Price | Billing | Who it fits, and what caps it | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 | Monthly, no card | 10,000 monthly active users, 1 GB storage, 2 team members. Access stops at the allowance rather than billing overage. Fits a pre-revenue product and most side projects. | [Start on the BuildBase Free plan](https://www.buildbase.app/pricing?via=cash20) |
| Launch | $19/mo | Monthly, 7-day trial without a card | The first paid tier. Removes the Free caps for a product that has real users. | [Check the Launch tier price and trial terms](https://www.buildbase.app/pricing?via=cash20) |
| Grow | $49/mo | Monthly, 7-day trial | Higher quotas than Launch. The verified pricing page doesn't itemize them, so ask what you get before paying the extra $30. | [Compare Grow against Launch](https://www.buildbase.app/pricing?via=cash20) |
| Scale | $99/mo | Monthly, 7-day trial | The top published self-serve tier, for a product well past the Free allowance. | [See the Scale tier details](https://www.buildbase.app/pricing?via=cash20) |
| Enterprise | Quoted | Custom | The only place enterprise SSO is available. Limits and price are negotiated, not published. | [Open the plan page and ask about Enterprise SSO](https://www.buildbase.app/pricing?via=cash20) |

Two things worth flagging about that table. BuildBase publishes hard numbers for Free and nothing specific for Grow, Scale or Enterprise, which means the $49 and $99 rows are guesses about quota until someone confirms them in writing. And enterprise SSO is gated to Enterprise alone, so if SAML is on your roadmap, the self-serve tiers won't get you there at any price.

## What you're actually paying for

You're paying for a running service, not a folder of code. Twenty modules sit behind `@buildbase/sdk`: sign-in with passwords, passkeys, email and phone codes, social providers and wallets; workspaces with organisation- and workspace-level roles; subscriptions and credit metering; workflow automation; email. A tenant is one call, `bb.workspace.create()`. There is no repo to fork and no Stripe account to reconcile against a user table you also own.

BuildBase's own comparison of the two models puts the trade in one line: *"A boilerplate gives you the code and leaves you the integrations. An SDK gives you the integrations and never gives you the code."* That is accurate, including the part that hurts. If BuildBase disappeared tomorrow, your app would stop working. BuildBase writes that sentence itself in its comparison against MakerKit, which is unusually honest for vendor copy and worth taking at face value.

The company also runs six of its own products on the platform, including OnceBooks, PlugNode and AgentCenter. When the auth module changes, it changes once for all six; six boilerplate forks would mean six patches, and in their telling two of those would quietly get missed. That's a vendor claim, but it's the actual argument for a shared instance.

There is one independent measurement worth mentioning. An automated public-surface benchmark run in November 2026 scored buildbase.app 92 out of 100 across seven frames, with security the weakest at 65 because the site sends no Content-Security-Policy header and sets cookies without a consent prompt. That measures the marketing site rather than the SDK, and it's the only third-party number I could find.

👉 [Start with the Free plan and test the SDK before paying anything](https://www.buildbase.app/pricing?via=cash20)

## The $19 versus $199 math, including the parts nobody puts in the table

While you fit inside Free, BuildBase costs nothing and a $199 boilerplate still costs $199. Once you need Launch, $19 a month against a one-time $199 crosses over in month eleven. Ten months in you've paid $190; in month eleven, $209; after that the gap widens in the boilerplate's favour every month, forever.

If that were the whole calculation, the answer would be simple and it wouldn't favour BuildBase. It leaves out two things.

**The four accounts.** A $199 kit buys code paths, not services. You still open Stripe, an email provider, a database and a host, and you configure, pay for and operate all four. BuildBase's own blog puts a number on that assembled stack at 20,000 users, and the difference is that with the kit you also hand-write the glue between them.

**Month nine.** "Lifetime updates" is a promise about a git remote. Once you've been editing the repo since February, an upstream framework major doesn't arrive as an update, it arrives as a merge conflict against a file you rewrote. Every fork-once kit has this property. It isn't a knock on any particular one.

Self-hosting BuildBase isn't a free escape hatch either. It's custom-priced, and on top of the licence you pay for compute, a managed database and monitoring, plus the hours to patch and run it. In dollar terms the ops time is usually the largest line item, and it pushes the self-hosted total past the managed plan before the licence is even counted.

One more thing about the $199 side, since it affects the comparison. ShipFast's Starter ($199) and All-in ($249) tiers carry the same eleven bullet points word for word, and the page describes nothing extra for the $50. Its countdown has also read "8400 (9 left)", then "8430 (6 left)", then "8460 (15 left)" across five months, with the counter rising instead of falling, which makes the crossed-out $299 an anchor rather than a discount. Neither point makes it a bad kit. Both are worth knowing before you click.

## Who should skip BuildBase

**You want the code, all of it.** A hosted SDK is the one model where you never see the source of your login screen. ShipFast at $199, MakerKit at $299 Pro or $599 Teams for up to 5 collaborators, and Supastarter at $349 Solo all hand you a repo outright with lifetime updates and no recurring platform fee on the wiring. If ownership is the point, none of them is expensive.

**You might sell the codebase.** A buyer wants a repo, not an account on someone else's platform.

**Your product will never need organisations or roles.** Workspaces and RBAC are useful machinery and dead weight on a single-user tool.

**You build on Vue, React Native, Nuxt or SvelteKit.** BuildBase ships nothing you can drop into those stacks. MakerKit covers Next.js and TanStack Start across three kit variants, with React Router on the Supabase kit only, and its Supabase variant assumes Supabase Auth, Storage and RLS.

**You need SAML without an enterprise sales call.** BuildBase gates SSO to Enterprise. Clerk includes SAML connections on its self-serve plans and supports Vue and React Native; enterprise identity vendors such as Descope compete on a different tier entirely.

**Your auth stack already works and you only want feature flags.** Swapping a functioning auth provider to get bundled entitlements is a bad trade once your components are chosen. Bundles pay off while you're still picking; after that they cost you a migration.

A note on where those competitor facts come from: they appear in BuildBase's own comparison pages, written by Dharmendra Jagodana, and the MakerKit figures were re-verified on 2 November 2026 with the higher $349 and $649 numbers sitting beside the lower ones as anchors. Vendor-authored comparisons tend to be candid about competitor strengths because the alternative is being caught. Still, treat them as the seller's account, not an independent review.

## The decision rule, and five checks before you pay

Pick BuildBase if the honest answer to "what do I want to be maintaining in eighteen months" is your product, and auth, billing and email are things you'd resent patching. Pick a one-time kit if the answer is your own code, if resale matters, or if your stack isn't JavaScript on Next.js or TanStack Start.

Five things to confirm before you enter payment details:

1. Whether Free covers you. 10,000 MAU, 1 GB and 2 team members goes a long way for a product that hasn't found revenue.
2. That the 7-day trial still doesn't require a card. It didn't on the verified page; trials change.
3. Whether you need Enterprise SSO, because that decision moves you from a published price to a quote.
4. That you're comfortable with a hosted dependency in the path of your login screen. If that sentence makes you uneasy, that's your answer.
5. That self-hosting is a custom quote, not a listed option, and that the ops hours are yours.

One last thing: BuildBase's pricing page carries a countdown of its own, so the $19, $49 and $99 above are the figures as verified on 31 October 2026, not a promise about today.

👉 [Open the BuildBase pricing page and start on Free at $0](https://www.buildbase.app/pricing?via=cash20)
