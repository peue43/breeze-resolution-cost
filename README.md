# HubSpot Breeze Customer Agent Alternative: What Does $0.50 per Resolution Really Cost, How Far Do 3,000 Credits Go, and When Is Swapping Just the AI Layer Enough?

Breeze's $0.50 per resolution is the smallest number on the invoice and the least useful one for budgeting. Service Hub Professional costs **$90 per seat per month on annual billing** ($100 monthly) with a **$1,500 one-time onboarding fee**, and the 3,000 credits bundled with that seat cover roughly **60 resolutions** before you buy more at $0.010 each. At 1,500 conversations a month with 60% handled by the agent, a five-seat team should plan on about **$870 a month plus onboarding**, not $450.

The second question matters more than the first: which of Breeze's problems are you actually trying to escape? A budget problem and a content problem need different purchases. A cheaper AI layer fixes the meter. It does nothing for an agent that only answers from HubSpot-hosted knowledge while your documentation lives in Notion, Confluence or a Google Drive folder.

Below: the full cost mechanics of Breeze including the three billing rules most comparison posts skip, CloseBot's plans and per-message pricing, the billing-unit traps in the usual alternatives, and a decision rule for each exit.

> **Quick pick:** if your HubSpot conversations are sales conversations (live chat, SMS, Messenger) that should end in a booked meeting rather than a closed ticket, CloseBot replaces the AI layer while your contacts, calendars and activity feed stay in HubSpot. It starts free with 100 messages a month, and every paid plan has a 7-day trial. 👉 [See CloseBot's plans and per-message pricing](https://app.closebot.com/a?fpr=li87)

## What Breeze actually costs, line by line

**Credits.** One resolved conversation costs 50 HubSpot Credits. At $0.010 per credit that's $0.50. Extra credits come in 1,000-credit packs at $10, and unused credits expire at the end of the month rather than rolling over.

**The included allowance is smaller than it looks.** Professional includes 3,000 credits a month, which is 60 resolutions if nothing else touches them. Those credits are shared across the Customer agent, the Data agent and other Breeze actions, so a team running two agents burns the allowance faster than the 60-resolution figure suggests. Enterprise includes 5,000.

**Two operational risks that aren't price problems.** Automatic credit top-ups are on by default, so a busy week raises the bill without anyone approving it. And when the allowance runs out, the agent stops answering on every channel until the credits reset. Neither behaviour shows up in a per-resolution comparison table, and both are worse than an overage invoice.

**Seats and onboarding.** Professional is $90 per seat per month annual or $100 monthly, plus $1,500 onboarding. Enterprise is $150 per seat per month annual with $3,500 onboarding. Breeze isn't available on Free or Starter at all; those editions get bots limited to ticket creation, lead qualification and meeting booking. One comparison reads HubSpot's pricing page as saying Smart CRM Professional at $45 to $50 a seat also unlocks the customer agent, which would halve the seat line, but that appears in a single source and is worth confirming with HubSpot before you plan around it.

**Voice** is billed at 50 credits a minute and is still in beta.

Here is the arithmetic for 1,500 conversations a month with a 60% resolution rate:

- 900 resolutions × 50 credits = 45,000 credits
- minus 3,000 included = 42,000 credits at $0.010 = **$420 a month in credits**
- five Professional seats at $90 = **$450 a month**
- total roughly **$870 a month**, plus **$1,500 once**

Year one lands near $11,940, and the onboarding fee is about 13% of it. Year two drops to $10,440 with no onboarding. Published estimates for the same scenario quote about $828 a month; the gap is seat count, so run your own. And none of this covers the 40% of conversations a human still answers, which is where the real payroll sits.

## What counts as a resolution, and the three rules that decide your bill

HubSpot bills a conversation when the agent's reply cites a content source or executes an action, and the visitor doesn't ask for a person within 72 hours. Three details sit underneath that sentence.

1. **Lead qualification bills too.** If the agent marks a lead qualified, partially qualified or not qualified, that counts as a resolution.
2. **A visitor asking for a human is free.** Conversations that end with the customer requesting a person aren't charged.
3. **Reassigning the ticket doesn't undo the charge.** Pushing the ticket to a person through a workflow after the agent has already replied doesn't prevent the billing, because the reply happened.

The 72-hour window also freezes the outcome. A conversation your team considers a failure still bills if the customer never asked for a person and nobody touched the thread for three days. Budget for the resolutions you'd rather not have had.

## CloseBot's plans and what the per-message rate covers

CloseBot publishes three plans. The message fees below are the part that scales with usage; the Business and Agency subscriptions are quoted monthly or annually on the plans page.

| Plan | Best for | Messages and usage cost | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | Testing an agent on one HubSpot portal, or a one-person business | 100 messages a month included, then $0.08 per message | $0, no card required | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own agents | Message costs are included in the subscription up to your limit; wallet-based overage protection if you pass it | Monthly or annual subscription | [See the Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building done-for-you agents to resell | $0.012 per message billed to you, re-billed to clients at whatever markup you set; each client tops up their own wallet | Monthly or annual subscription | [See the Agency plan](https://app.closebot.com/a?fpr=li87) |

Four cost details that sit outside that table:

- **Message fees are CloseBot's fee only.** V2 runs on your own Anthropic or OpenAI API keys, so model tokens are billed by the provider on top of the per-message rate. Any comparison that ignores this is comparing a partial number.
- **The free plan has real ceilings.** Job flows are capped at 5 actions, you get 2 of the 5 AI providers, there are no extra user seats, live chat support isn't included, and usage costs are higher.
- **Knowledge storage is metered on text size.** CloseBot bills only the text content of an upload, and 1MB of text is roughly 1,000 pages, so a normal help centre fits comfortably.
- **No refunds.** There's a free plan and a 7-day trial on any paid plan before you're billed. Take the trial rather than assuming you can reverse a charge.

Inside HubSpot, the integration is native and connects in under a minute by CloseBot's account. It qualifies leads across HubSpot's conversation channels (live chat, SMS, Facebook Messenger, email), books and reschedules meetings against real HubSpot calendar availability, writes contact properties and list membership back to the record, and logs the whole exchange in the activity feed. Questions it can't answer get flagged so you can fill the gap once. Agencies can run agents across multiple HubSpot portals from a single CloseBot account, which is the reason the Agency plan exists.

One honest limit: **CloseBot is built for lead qualification and booking, not for clearing a support queue.** If your Breeze volume is post-purchase "where is my order" tickets, this is the wrong swap and you want a ticket-working agent instead. 👉 [Check the plans against your own volume](https://app.closebot.com/a?fpr=li87) before assuming it fits.

## Which of the three exits are you taking?

**Exit 1: the bill, not the product.** Your knowledge lives in HubSpot, your team likes the CRM record, and 60 resolutions a month simply doesn't match your volume. Replacing the AI layer keeps the inbox and the ticket history. CloseBot covers this if the conversations are sales-side. eesel AI charges $299 a month for 500 credits, about $0.60 per ticket at that tier, with 1,500 credits at $699. Macha is $299 for 750 tickets (about $0.40) and $599 for 1,500, with setup done for you.

**Exit 2: you need the live chat widget, WhatsApp or Messenger.** Breeze handles those channels natively, and some cheaper alternatives don't. Macha works tickets and explicitly doesn't do HubSpot's live chat widget, which makes it a bad fit if most of your volume arrives in the conversations inbox. CloseBot does run across HubSpot's chat and messaging channels, so it can cover this exit as well, provided the goal is qualification and booking.

**Exit 3: you want a different help desk.** Only then do Zendesk and Freshdesk belong in the conversation. Zendesk AI agents bill $1.50 per automated resolution on committed volume or $2.00 pay-as-you-go, on top of Suite Team at $55 per agent or Suite Professional at $115. Freshdesk Freddy gives 500 sessions then charges $49 per 100, with Growth at $19 per agent. Both mean a migration, a retraining period and a new reporting stack.

## Billing units don't compare, and two of these charge for failures

Per resolution, per session, per ticket, per AI reply: the unit decides the bill as much as the rate does.

| Tool | Billing unit | Published price | Watch-out |
| --- | --- | --- | --- |
| eesel AI | 1 credit per ticket or chat | $299/mo for 500 credits (~$0.60/ticket); 1,500 credits $699 | Bills every ticket it works, resolved or not |
| Macha | Per ticket, charged once however many messages | $299 for 750 (~$0.40); $599 for 1,500 | Works HubSpot tickets, not the live chat widget |
| Intercom Fin | Per resolution | $49/mo includes 50, then $0.99 each | Minimum commitment; adds its own Messenger widget |
| Freshdesk Freddy | Per session | $49 per 100 sessions after 500 free (~$0.49) | Sessions bill whether or not they resolve |
| Front Autopilot | Per conversation, once at its highest level | $0.39 handoff, $0.89 resolution | Handoffs bill too |
| Zendesk AI agents | Per automated resolution | $1.50 committed, $2.00 pay-as-you-go | Full migration; $55 to $115 per agent |
| Quickchat AI | Per AI reply, credits vary by model | Professional $299 (9,000 credits, 3 users) | Long threads cost more; its HubSpot comparison still uses the old 100-credit rate |

That last row is worth a note. HubSpot changed the rate to 50 credits per resolved conversation on 14 April 2026. Comparison pages still quoting 100 credits, and the "68% cheaper" claims built on them, are measuring against a price that no longer exists.

## Can you test it on your own conversations before you pay?

This is the question that separates a demo from a decision, and most roundups mention it in a table cell and move on.

CloseBot's version is a free plan with 100 messages a month plus a 7-day trial on paid plans, which lets you run live conversations on one portal before committing. It isn't a historical replay.

If replaying old conversations is what you need, eesel runs a full simulation that replays your real historical HubSpot tickets and scores each answer against what your team actually sent. My AskAI offers an internal-notes-only mode that drafts replies for review before the agent speaks to customers. Macha builds from about a month of your past tickets and runs in safe mode with drafts posted as internal notes until they're right, typically going live inside a week.

## Who should stay on Breeze

Low volume is the obvious case. At 200 conversations a month, the 3,000 included credits may cover you entirely, and $90 a seat buys the CRM, the help desk and the agent in one bill.

The second case is channel mix. If most of your volume is real-time chat, WhatsApp or Messenger inside HubSpot's inbox, Breeze is native there and several cheaper agents aren't.

The third is dependency. Teams leaning on HubSpot SLAs, customer portals, knowledge base gating and reporting don't gain much from swapping a single layer, and they take on a second vendor, a second contract and a second set of limits. The honest version of this advice: Breeze is a good product if HubSpot is genuinely your CRM and help desk. It's a poor reason to buy a CRM you didn't want.

## FAQ

**How much is 50 credits in dollars?** $0.50 at $0.010 per credit. Extra credits are sold in 1,000-credit packs at $10 and expire monthly.

**How many resolutions do 3,000 credits buy?** About 60 on Professional, 100 on Enterprise's 5,000. Both figures assume nothing else consumes the shared pool, which the Data agent and other Breeze actions do.

**Does a visitor asking for a human cost anything?** That conversation isn't billed. The catch is timing: if the agent already replied citing a source and nobody requested a person for 72 hours, the resolution is charged and reassigning the ticket afterwards won't reverse it.

**What happens when credits run out?** The agent stops replying on every channel until the allowance resets. Because automatic top-ups are on by default, most teams see a charge rather than an outage.

**Can I keep HubSpot and only replace the AI?** Yes. CloseBot, eesel and Macha all layer on top of HubSpot. CloseBot's focus is sales qualification and booking, so it suits inbound sales conversations; ticket-resolution work needs a ticket-working agent.

## The decision rule

- **Inbound sales conversations that should end in a booked meeting, and you want to keep HubSpot:** CloseBot. Start on the free plan, then move to Business once message volume is predictable. 👉 [Compare CloseBot's plans and start the trial](https://app.closebot.com/a?fpr=li87)
- **Support tickets that need resolution and HubSpot is fine:** eesel at $299 for 500 credits, or Macha at $299 for 750 tickets if you'd rather have setup done for you.
- **Low volume, chat-heavy, or deep in HubSpot SLAs and portals:** stay on Breeze and watch the auto top-up setting.

Two things to confirm before you enter a card anywhere. First, whether the price you're looking at is annual-locked; Breeze's $90 versus $100 seat difference and CloseBot's monthly/annual toggle both change the first-year total by more than the per-message rate does. Second, whether implementation is included. HubSpot charges $1,500 on Professional and $3,500 on Enterprise, Macha includes setup, and CloseBot is self-serve with a free plan to build in. CloseBot doesn't refund, so use the 7-day trial to test it on your real traffic rather than your demo script.
