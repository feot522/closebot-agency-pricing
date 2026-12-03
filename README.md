# AI automation agency software for reselling AI appointment setters: what CloseBot costs per message, which plan unlocks white label, and when a different platform fits better (full plan comparison)

CloseBot starts at **$0** on a 100-reply free plan and **$64/month** on Core. The part that decides whether it works as an agency product sits elsewhere: white labeling and client re-billing are Agency-plan features, billed at **$0.012 per message** that you mark up and collect through your own Stripe account. If your clients run on HighLevel or HubSpot and you're selling AI lead qualification and booking, that is the lowest entry cost in this category among the platforms compared below. If you need a separate isolated workspace per client with your own domain on each one, CloseBot is not shaped that way, and the last section tells you where to look instead.

> **Most readers should start on the free plan or Core at $64/month** and move to Agency only when a paying client needs the white-label portal. Core covers unlimited agents and up to 100,000 AI replies a month; Agency adds white label, client wallets and re-billing at $0.012 per message. 👉 [See CloseBot's current plan pricing](https://closebot.com/plans?fpr=li87)

## CloseBot's plans and prices

CloseBot splits its offer into Free, Core, Agency and Growth. The message allowance is the number that decides your bill, not the seat count.

| Plan | What you get | Price and billing | Best for | Get it |
| --- | --- | --- | --- | --- |
| **Free** | 1 seat, 100 AI replies/month included, unlimited agents, connections and uploads; $0.08 per message above the cap | $0, no commitment | Testing the builder on your own pipeline | [Start free](https://closebot.com/plans?fpr=li87) |
| **Core** | Up to 100,000 AI replies/month, unlimited seats, templates, 24/7 human support, wallet-based overage protection | **$64/mo USD**, month to month | A business running its own agents, or an agency delivering without white label | [Open Core](https://closebot.com/plans?fpr=li87) |
| **Agency** | White-label client portal, client wallets, re-billing through your Stripe, markup you set; 1 user included, $5 per extra user | **$0.012 per message** plus the agency base fee; 7-day trial | Agencies selling done-for-you AI follow-up | [Try the agency plan](https://closebot.com/plans?fpr=li87) |
| **Growth** | HIPAA support, SLAs, quarterly audits, priority uptime and support | Custom quote | Clients in regulated industries or with contractual uptime needs | [Request Growth pricing](https://closebot.com/plans?fpr=li87) |

Two things about that table need flagging. CloseBot does not publish the agency base fee on the pages reviewed, only the per-message rate and the $5 charge per extra user, so ask for the base number before you build a retainer on top of it. And no setup fee is stated anywhere.

## Where the money actually goes: messages, tokens, storage, seats

Four cost lines matter, and only one of them is the subscription.

**Messages.** On Free, 100 replies a month are included and each one after that is $0.08, which gets expensive fast: 500 extra replies is $40, more than half of Core. Core bundles up to 100,000 replies and charges nothing extra inside the limit. On Agency you pay $0.012 per message and re-bill it at whatever markup you choose.

**Model tokens.** CloseBot's help documentation states that V2 requires your own API keys and that provider costs from Anthropic or OpenAI are not included. The plans-page FAQ says the opposite, that CloseBot does not allow bring-your-own-key for security compliance. Both pages belong to CloseBot and they disagree, so confirm which applies to your account before you quote a fixed monthly price to a client.

**Knowledge storage.** CloseBot bills the actual text size of what your agent reads, not the file size. A 1MB text upload is roughly 1,000 pages, which is a rounding error for most agencies.

**Seats.** Agency includes one user and charges $5 per additional user, re-billable at a markup like everything else.

For contrast, other vendors meter differently, and it's worth knowing which meter you're signing up for. Fluxo Flow prices by workflows and seats rather than runs or steps. Qoren breaks a client's monthly cost into hosting, models, web search and mailboxes. VoiceAIWrapper charges $29 per connected provider account per month on bring-your-own-key, adds no per-minute markup, and bills telephony separately. Any cost sheet you build for a client should have a line for each of: platform fee, message or run meter, model tokens, telephony, seats.

👉 [Check the per-message rate and what the agency plan includes](https://closebot.com/plans?fpr=li87)

## White label and client separation: what CloseBot gives you, what it doesn't

The Agency plan gives you a branded portal your clients log into, funded wallets, and money flow through your own Stripe account. Your client tops up a wallet, that payment lands with you, and you settle CloseBot's $0.012 per message out of your own wallet. The gap between the two is your margin, and you set it per client.

That's a clean reselling model, and it's rarer than it sounds. Qoren, for instance, bills the agency only and states plainly that it offers commercial white label rather than visual white label: no custom domain, no logo replacement, no client login. CloseBot is ahead of that on the client-facing side.

What CloseBot's public pages don't spell out is per-client isolation. A G2 reviewer who runs a digital marketing agency wrote that version 2 "made the software much more compatible with the agency business model. We have one agent that runs all of our clients." One build serving several clients is efficient, and it is a different architecture from platforms that give each client its own workspace with its own credentials and its own AI key, the way Fluxo Flow does, or its own isolated environment with vault keys scoped to that client, the way Qoren does. One third-party review also lists the white-label portal under Core, while CloseBot's own FAQ ties white labeling and re-billing to the Agency plan. Verify before you buy.

Before you promise a client their own branded login, get three answers in writing:

- Can the portal sit on my domain, and can I swap the logo and sender email?
- Does each client see only their own conversations, or does everyone land in the same account?
- What happens to a client's conversation history if they leave and I move them off my account?

## Where a human has to stay in the loop

CloseBot's agents qualify leads, book appointments, tag contacts, map custom fields, trigger CRM automations and send follow-ups without anyone watching. G2 reviewers describe the setup as taking real work: flows need testing and refinement before the messaging sounds natural. One agency owner put the risk better than any vendor page does, writing that a tool like this scales whatever is behind it, so a sloppy pipeline, offer or follow-up logic just gets amplified faster.

A workable rule set for what never ships without a person checking it:

1. Anything that reaches your client's customers as final copy, at least for the first month.
2. CRM changes to deal stage, amount or owner. Read access is cheap; a wrong stage costs trust.
3. Refunds and any action that moves money.
4. Factual claims the model can't verify from your client's own documents.

## What to charge: turning $0.012 a message into a retainer

Two formulas cover most agency pricing, and Qoren publishes them with a worked example: setup fee = your build cost ÷ (1 − target margin), and monthly retainer = monthly delivery cost ÷ (1 − target margin). Their example: 8 hours of build time at $75/hour is $600, so at 70% margin you charge a $2,000 setup fee; a client that costs $99/month to run becomes a $330/month retainer.

Run the same arithmetic on CloseBot. A client sending 3,000 messages a month costs you $36 at $0.012. Bill those messages at $0.03 and the client pays $90, leaving $54 before model tokens and your time. The mistake to avoid is pricing only the message cost and forgetting the build hours, the prompt work and the monthly check-in, which is exactly where agencies lose the margin they thought they had.

## How CloseBot compares with other agency platforms

These are different products at different levels, not one price ladder. A $64 lead-qualification agent and a $699 workflow canvas solve different problems.

| Platform | What it is | Verified price | Worth knowing |
| --- | --- | --- | --- |
| **CloseBot** | AI lead qualification and appointment setting for HighLevel and HubSpot, with agency re-billing | Free; Core $64/mo; Agency $0.012/message; Growth custom | Native HighLevel, LeadConnector, HubSpot and Stripe; HIPAA on Growth |
| **Fluxo Flow** | White-label workflow canvas, one workspace per client | Partner $699/mo with 5 client workspaces; extra Pro-level clients $95/mo wholesale | Own AI key per client across 15 providers at cost, no markup; Human Review node on every plan; hosted only, no self-hosting |
| **Qoren** | Agent platform with an isolated environment per client | Ultimate $169/mo (10 environments, 5 team members); Business $499/mo (unlimited) | Cost split by hosting, models, web search, mailboxes; no custom domain, no logo swap, no client login |
| **VoiceAIWrapper** | White-label voice and chat agents | PayAsYouGo $0 with first portal free, extra portals $20/mo; Scale $499/mo with 20 portals and 70,000 credits; BYOK $29 per provider account/mo | Telephony billed separately; connects Vapi, Retell AI and ElevenLabs agents |
| **Twin** | General automation agents for agency delivery work | Mini €20/mo, Mini+ €50/mo, Pro €189/mo | No onboarding fee, no per-seat pricing; task and credit based |

The pattern: white-label workflow platforms charge a flat platform fee, agent platforms charge per environment, voice platforms charge per portal plus telephony, and general automation tools charge per task. CloseBot is the only one here that meters on messages with a re-billable rate, which is why its economics scale with client volume rather than client count.

## Questions buyers ask before signing up

**Can I put the client portal on my own domain?** CloseBot describes a white-label client portal but the pages reviewed don't document custom domains or logo replacement in detail. Get it confirmed on a trial before you sell a client on their own branded login.

**Who pays the AI model costs?** Unresolved in CloseBot's own documentation: the help docs say V2 needs your own provider keys and token costs are excluded, the plans-page FAQ says bring-your-own-key isn't permitted. Ask support directly, because this line decides whether a fixed monthly retainer is safe.

**Is it per message or per seat?** Per message. 100 free replies then $0.08 each; up to 100,000 inside Core at $64; $0.012 re-billable on Agency. Seats are unlimited on Core according to a third-party review, and Agency includes one user with $5 per extra user.

**Does it work with a CRM other than HighLevel or HubSpot?** Native integrations are HighLevel, LeadConnector, HubSpot and Stripe. A G2 reviewer mentions integrating to any app with an open API, so anything else is API work you own. If your clients sit on Pipedrive or Salesforce, budget for that.

**Can clients approve messages before they go out?** CloseBot's published material doesn't describe an approval queue the way workflow platforms do; Fluxo Flow, for example, ships a Human Review node and Review Queue on every plan. If sign-off is a hard client requirement, test it on the 7-day agency trial first.

## Which plan fits which agency

Match the plan to how many paying clients you're actually servicing, not to how many you hope to sign.

- **Testing the product or running one low-volume client:** Free. 100 replies a month is enough to see whether the qualification logic holds up.
- **Running your own business, or a couple of clients under your own brand:** Core at $64. Up to 100,000 replies means the meter stops being your problem.
- **Reselling with your own branding and your own markup:** Agency. The $0.012 rate plus wallet re-billing through your Stripe is the whole business model.
- **A client who needs HIPAA, an SLA or an audit trail:** Growth, quoted directly.
- **You need a separate isolated environment per client, or your clients aren't on HighLevel or HubSpot:** look at Fluxo Flow or Qoren instead, and accept that you'll pay more or give up the branded client portal.

Two checks before you pay. Count the messages one real client sends in a month, because that number, not the plan price, sets your margin. And get the agency base fee and the bring-your-own-key question answered in writing, since both are ambiguous on CloseBot's own pages right now.

👉 [Compare CloseBot's Free, Core, Agency and Growth plans side by side](https://closebot.com/plans?fpr=li87)
