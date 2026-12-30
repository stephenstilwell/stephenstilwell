# Hey, I’m Stephen Stilwell 👋

I’m a **GTM engineer**. I worked on systems integration at Wabtec and autonomous systems at MARTAC. Then I led business development at HEKA Aero.

I’ve been on both sides of “Can we automate this?” I can sit with a rep to figure out why they keep a second spreadsheet, then write the code that lets them retire it.

**I’m open to GTM engineering roles.** [Let’s talk on LinkedIn](https://www.linkedin.com/in/stilwellstephen/) · [Try my tools](https://gtm-workbench-beta.vercel.app/) · [Read my field notes](https://stephenstilwell.com/)

## The business behind the code

I publish [Useful in Practice](https://stephenstilwell.com/) and wrote [*GTM Engineering for Beginners*](https://www.amazon.com/dp/B0HXZXLHGG). By December 2026, I’d grown my audience to **about 15,000 LinkedIn followers** and **1,500 newsletter subscribers**.

I run the site on Cloudflare Workers and D1, with Stripe for checkout and Resend for email. When someone buys a toolkit and the download link doesn’t arrive, I’m the person they email.

<details>
<summary><strong>What I test before shipping a checkout change</strong></summary>

What happens if Stripe sends the same payment event twice? Can a buyer recover a download on another device? What happens to access after a refund?

I test those cases locally with simulated payments and email. That same problem shows up in sales. If a webhook arrives twice, a rep can end up with two tasks to call the same person.

I built [Workflow Preflight](https://github.com/stephenstilwell/gtm-workflow-preflight) so other teams can test decisions like that before connecting a workflow to their CRM. [Try the broken example](https://github.com/stephenstilwell/gtm-workflow-preflight/blob/main/docs/tutorial.md).

</details>

## Try a decision from Product Signals

[![One slot left. Who gets the call? In two consecutive 14-day periods, Atlas grew from 11 to 12 active users and Cove grew from 1 to 6. Simulated data.](https://raw.githubusercontent.com/stephenstilwell/stephenstilwell/main/assets/sales-replay.svg)](https://gtm-product-signals.vercel.app/)

You’ve got time to research one more account. Atlas has twice as many active users. Cove just went from one person to a team of six.

<details>
<summary><strong>Make your pick, then see mine</strong></summary>

I’d call **Cove**. I’d want to know what got the other five people interested.

In this simulation, a new opportunity for Cove appeared four days later and qualified on day 11. Atlas never qualified during the 60-day window.

Would the call have made a difference? Maybe Cove was going to buy anyway. I’d randomly hold back a group of eligible accounts from outreach and compare qualification rates before asking the whole sales team to change how they work.

</details>

[Play the 60-day replay](https://gtm-product-signals.vercel.app/) · [Explore the Python and DuckDB code](https://github.com/stephenstilwell/gtm-product-signals)

## What’s eating up your team’s week?

| If this sounds familiar… | Start here |
| --- | --- |
| “We have $2.6M in pipeline. How are we missing a $2.5M target?” | [Move a deal out of the quarter](https://gtm-revenue-intelligence.vercel.app/) in a simulated forecast, or [use your own HubSpot data locally](https://github.com/stephenstilwell/gtm-revenue-intelligence/blob/main/docs/integrations.md). |
| “We’re paying for enrichment twice.” | [Compare provider overlap and cost](https://waterfall-lab-uip.vercel.app/) with your own CSV in Waterfall Lab. |
| “Every rep has a different prompt for account research.” | [Give the team a shared workflow](https://gtm-agent-skills-nu.vercel.app/) with 13 open-source skills for Claude Code and Codex. |

## Hiring a GTM engineer?

Give me ten leads from last week and an hour with the rep who got them. I’d trace where each lead came from and what the rep had to look up by hand. If half the leads went to the wrong owner, I’d fix routing before spending another dollar on enrichment.

[**Message me on LinkedIn**](https://www.linkedin.com/in/stilwellstephen/) and tell me what’s in that second spreadsheet.

---

P.S. I made a game called [GTM City](https://gtm-city.vercel.app/). You get $25,000 and 30 days to build $1M in simulated pipeline in New York. If you beat it, I want to hear how you spent the first $1,000.
