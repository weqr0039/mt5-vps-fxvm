# MT5 VPS: FXVM's Plans, Real Prices, the Uptime Fine Print, and When It Beats Running MetaTrader 5 at Home

If your MetaTrader 5 terminal only trades while it's open, the whole point of an MT5 VPS is that it never closes. Your Expert Advisors keep firing while your laptop sleeps, your broadband drops, or Windows Update decides tonight is the night. The question isn't whether you need a server — it's which one, at what price, and with what catches hiding in the terms.

This is a guide to doing exactly that with FXVM, including the parts of their own terms pages most review sites skip: how the "100% uptime" claim actually works, when the money-back guarantee doesn't apply, and which of their plans is quietly too small for what the sales copy suggests.

Quick answer before the details: FXVM is a trading-specialized Windows VPS host that's been running since 2013, publishes measured latency tables to 100+ brokers from nine locations, and is easy to test for $0.99 before committing. It's not the cheapest way to rent RAM — general-purpose VPS hosts undercut it on specs — but it's tuned for MT4/MT5/cTrader, support answers around the clock, and there are 16 locations to sit next to your broker. If that sounds like what you want, 👉 [FXVM's current plans and trial](https://fxvm.net/?aff=129142) are one click away.

## The full plan list, with prices

These are the five plans currently shown on FXVM's site. There's a 30% winter offer running at the moment, so I'm listing both the regular and current price. Confirm the exact figure at checkout — seasonal offers come and go.

| Plan | Regular price | With current 30% offer | CPU | RAM | Storage | Suits | Buy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Virtual Desktop | $15/mo | $10.50/mo | 2 cores | 3 GB | 10 GB SSD | 1 terminal, but **locked to 1 trading platform** | [Get Virtual Desktop](https://fxvm.net/?aff=129142) |
| Lite VPS | $25/mo | $17.50/mo | 2 cores | 1.5 GB | 60 GB SSD | 1–2 terminals, any app | [Get Lite VPS](https://fxvm.net/?aff=129142) |
| Basic VPS | $35/mo | $24.50/mo | 2 cores | 2.5 GB | 80 GB SSD | 3–4 terminals | [Get Basic VPS](https://fxvm.net/?aff=129142) |
| Advanced VPS | $50/mo | $35/mo | 2 cores | 4 GB | 90 GB SSD | 4–6 terminals | [Get Advanced VPS](https://fxvm.net/?aff=129142) |
| High Freq VPS | $69/mo | $48.30/mo | 1 core @ 3.4 GHz+ | 3 GB | 110 GB SSD | 1–2 terminals, speed-focused | [Get High Freq VPS](https://fxvm.net/?aff=129142) |

All plans run Windows Server (2022 or 2025 on Lite; 2019/2022/2025 on the rest) and include DDoS protection. Billing is monthly. A 7-day money-back guarantee is advertised on all plans, with conditions I'll get into below.

Three things to notice in that table that the sales pages don't highlight:

**The Virtual Desktop isn't a real VPS.** It's restricted to one trading platform only. Fine if you literally want one MT5 terminal online, but you can't install a second broker's build or anything else. If there's any chance you'll want flexibility, the Lite VPS is the safer entry point.

**The Lite VPS's 1.5 GB of RAM is tight for MT5.** MT5 is a 64-bit terminal that holds deeper tick history, Market Depth, the economic calendar, and 21 timeframes in memory. A terminal with a few charts and an EA typically wants around 1 GB. That leaves very little headroom on Lite — it genuinely fits one MT5 terminal, and "1–2 terminals" is optimistic once the second one has any chart load. FXVM's own plan card admits the Lite is "ideal for 1 terminal" in one place and "1–2" in another.

**Every VPS plan tops out at 2 cores.** This matters more than it sounds, because the MT5 Strategy Tester creates one testing agent per logical core. Two cores means two parallel optimization passes, period. If your main use case is heavy backtesting and genetic optimization, FXVM is the wrong tool — budget hosts sell 4–24 vCPU plans for less than FXVM's Advanced. FXVM is built for live terminals that stay online, not for number-crunching.

## What FXVM actually is

The company behind it is ThinkHuge Ltd., registered in Hong Kong, operating since 2013 with a team of about 70. It's a VPS host, not a broker — it runs MT4, MT5, cTrader, and NinjaTrader setups for traders and explicitly allows any EA, any broker, any platform on the VPS plans.

Where it earns its keep versus a generic Windows VPS:

- **Broker latency data.** FXVM publishes measured latency from nine locations to the MT4/MT5 servers of over 100 brokers, with named Equinix data centres (LD4/LD5 in London, FR2 in Frankfurt, NY4 in New York, and so on). You can look up your broker before you buy instead of guessing which city it trades from.
- **Pre-tuned Windows images.** The images are built for trading platforms, so you're not fighting a generic server image's quirks on install day.
- **16 locations on the main plans.** London, Frankfurt, Amsterdam, New York, Singapore, Tokyo, Sydney, Dubai, Mumbai, and more. The High Freq plan is the exception — New York, London, and Tokyo only.
- **Support around the clock.** Live chat, tickets, and email, with a stated promise of ticket replies within 1–5 hours on weekdays. An independent review index (bestvpsservices.com, updated December 2026) grades FXVM's support and its uptime promise both A — the same index ranks it #30 of 177 VPS providers overall, largely because of price-per-GB and billing flexibility, which is a fair criticism I'll return to.
- **Trustpilot standing.** FXVM has held a strong rating there — around 4.9/5 from over 3,600 reviews as of late 2026 — with reviewers repeatedly mentioning support staff who actually handle MT5 update problems and technical questions rather than reading from a script.

## The uptime claim, read honestly

Every FXVM page shouts "100% uptime guarantee." Here's what that actually means if you read the legal text:

- The service level agreement guarantees **99.99% uptime per month**, paying a credit of 5% of your most recent payment for each hour of downtime below that.
- A different section of FXVM's own terms guarantees 99.9% with a stepped credit table, and the trial page says 100%. In other words, FXVM's own pages don't fully agree with each other on the number.
- The SLA also contains the standard exclusions: it doesn't monitor your individual applications, and it excludes customer-caused issues, OS problems, force majeure, certain carrier failures, and scheduled maintenance.

So treat "100% uptime" as marketing shorthand and 99.99% as the contractual floor, with compensation arriving as account credit rather than cash. That's still a genuine SLA — many cheap hosts offer none at all — but go in knowing the worst case is a credit, not a refund. One more transparency note worth raising with their support if you care: the SLA document identifies itself as last updated August 1, 2015.

## The trial and the money-back guarantee — the fine print

This is where most buyers get surprised, so read it once:

**The $0.99 trial.** You can test any plan for 7 days for $0.99. Two catches: availability isn't guaranteed (it may not always be offered), and the trial is designed to roll into a paid plan when it ends — some users report being surprised by exactly this. If you try it, put a reminder on your calendar for day 6 and cancel from your account if you're not continuing.

**The 7-day money-back guarantee.** It applies to the *initial purchase of a full-price VPS only*. It excludes dedicated servers, discounted products, add-ons, and transaction fees. Crypto payments, if eligible at all, are refunded as account credit rather than money back. Practical consequence: if you buy at the current 30% promotional rate, check with support *before* paying whether the refund window still applies to that purchase. If it doesn't and you're unsure, the $0.99 trial is the risk-free path — that's what it exists for.

## How it compares to the alternatives

**Versus your home PC.** No contest for anything automated. A PC's uptime depends on your power, your router, your ISP, and Windows Update, and your round-trip to the broker runs 50–150 ms on a typical home connection. A VPS in your broker's city cuts that to a few milliseconds. The EA's own logic runs at the same speed either way — the difference is that it never stops and the network hop is trivial.

**Versus your broker's free VPS.** Free usually means conditions: a minimum deposit or monthly trading volume, often one account only, frequently limited admin access, and the service can vanish when you stop meeting the volume requirement. A paid plan like FXVM's has no strings, full Administrator access, and you can run several brokers and accounts side by side.

**Versus budget general-purpose hosts.** This is FXVM's weakest flank and you deserve to know it. Hosts like MassiveGRID (MT5 VPS from $2.87/mo with 1 vCPU and 2 GB), CloudSat (from $5.98/mo), and BearHost ($9.49/mo for 2 vCPU and 4 GB) give you substantially more raw hardware per dollar, and some offer far more CPU for Strategy Tester work. If you're comfortable installing MT5 yourself on a clean Windows Server and troubleshooting your own setup, you'll save money that way. What you give up is the trading-specific tuning, the published broker latency tables, and support that knows what MQL5 is. FXVM also charges roughly 3–5× more per gigabyte of RAM than those hosts — the review index that graded its support an A graded its price-per-GB an F. Paying that premium only makes sense if you value the managed, trading-first package.

**Versus MetaQuotes' built-in VPS.** MT5 itself offers hosting inside the terminal (about $15/month), with sub-5 ms latency and one-click migration of your EAs and signal subscriptions. It's the simplest option of all and keeps your EA activations intact. But resources are capped (around 3 GB RAM), you can't install arbitrary software, and it's locked to the MetaQuotes ecosystem. If you run one terminal and want zero setup friction, compare it seriously. If you want a full Windows desktop where you control everything, a VPS like FXVM's is the better fit.

## Who FXVM fits, and who should look elsewhere

FXVM makes sense if you:

- Run 1–6 live MT5 terminals with EAs or signal subscriptions that must stay online through the whole trading week
- Want to look up your broker's actual latency before committing, and pick from 16 locations
- Value 24/7 support that handles MT5-specific problems, over saving $10–30 a month
- Want to test for $0.99 before paying real money

Look elsewhere if you:

- Need serious Strategy Tester horsepower — 2 cores won't run a meaningful genetic optimization any faster than a decent laptop, and hosts selling 8–24 vCPUs cost less than FXVM's mid-tier plans
- Are chasing the lowest price per gigabyte and happy to self-manage a generic Windows VPS
- Run more than about 4 heavy terminals — you'd be at the top of the Advanced plan's range with little headroom, and other hosts offer 8–16 GB tiers in the same price band

## Getting set up

Once you've picked a plan, it's about ten minutes of work: connect over Remote Desktop with the credentials FXVM sends, download your broker's branded MT5 build, log in, attach your EAs, and switch on Algo Trading. Then — and this is the one habit that matters — **disconnect** the Remote Desktop session rather than signing out. Disconnecting leaves the terminal running; signing out closes it and your EAs stop mid-session. Put the terminal in the Windows startup folder too, so it comes back logged in on its own after any reboot.

Before your first live week, run your EAs on a demo account on the VPS for a few days and check the ping to your broker's server in the MT5 login dialog matches what FXVM's latency table promised. If it doesn't, support will move you between locations.

## The bottom line

FXVM is a solid, honestly built trading VPS — long-established, well-reviewed, with real latency data and support that knows the platform. Its honest weaknesses are the price per GB, the 2-core ceiling on every plan, the Virtual Desktop's one-platform lock, and marketing ("100% uptime," "1–2 terminals" on a 1.5 GB plan) that oversells slightly what the specs deliver. None of those are dealbreakers for the typical live-trading use case, and the $0.99 trial means you can verify the latency to your broker with almost no money at risk.

If that matches what you need, 👉 [FXVM's plans, trial, and current pricing](https://fxvm.net/?aff=129142) are here — check the checkout price against the table above, note whether the refund window applies to the discounted rate, and set that day-6 reminder if you take the trial.

One thing a VPS will never do: make a losing strategy profitable. It removes downtime and latency from your side of the trade — spreads, slippage, and whether your EA actually has an edge stay exactly as they are. Prove the strategy on demo first, and never trade money you can't afford to lose.
