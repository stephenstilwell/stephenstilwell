# Stephen Stilwell | GTM Engineer

I build open-source software that helps revenue teams decide which accounts to pursue and catch costly mistakes before automations reach customers.

I started in systems integration at Wabtec and worked on autonomous systems at MARTAC. Later, I led business development at HEKA Aero. That experience shaped how I build sales tools. If a workflow tells a rep to call an account, the rep should be able to see why. The engineer should be able to reproduce the decision.

[**Explore GTM Workbench**](https://gtm-workbench-beta.vercel.app/) · [**Read Useful in Practice**](https://stephenstilwell.com/) · [**Connect on LinkedIn**](https://www.linkedin.com/in/stilwellstephen/)

## Start with a revenue decision

**How can a team have $2.6 million in open pipeline and still expect to miss a $2.5 million target?**

I built [**GTM Revenue Intelligence**](https://gtm-revenue-intelligence.vercel.app/) to make that question easy to investigate. In the fictional Aegis Cloud workspace, the forecast comes up $22,925 short. Open **Forecast**, delay a deal, then use **Pipeline** to see which opportunities deserve attention this week.

The public demo uses synthetic data. The [Python connectors](https://github.com/stephenstilwell/gtm-revenue-intelligence/blob/main/docs/integrations.md) let you run a private review locally with a CSV or read-only HubSpot access.

[Try the demo](https://gtm-revenue-intelligence.vercel.app/) · [Read the methodology](https://github.com/stephenstilwell/gtm-revenue-intelligence/blob/main/docs/methodology.md) · [Inspect the code](https://github.com/stephenstilwell/gtm-revenue-intelligence)

## Tools for GTM engineers

| Project | What you can do with it |
| --- | --- |
| [**Workflow Preflight**](https://github.com/stephenstilwell/gtm-workflow-preflight) | Test exported CRM decisions in CI. Catch duplicate tasks after a webhook replay or flag a customer about to enter a prospecting sequence. [Walk through a failure](https://github.com/stephenstilwell/gtm-workflow-preflight/blob/main/docs/tutorial.md) |
| [**Product Signals**](https://github.com/stephenstilwell/gtm-product-signals) | Give a rep two review slots and compare which accounts two scoring policies select. Replay the next 60 days using Python and DuckDB. [Try the replay](https://gtm-product-signals.vercel.app/) |
| [**GTM Agent Skills**](https://github.com/stephenstilwell/gtm-agent-skills) | Install 13 skills for Codex or Claude Code, including HubSpot record matching, Clay enrichment cost analysis and outbound checks. [Browse the skills](https://gtm-agent-skills-nu.vercel.app/) |
| [**RevOps Lab**](https://github.com/stephenstilwell/gtm-revops-lab) | Trace a deal from booked ARR through commissions, billing and renewal in a Python and SQLite lab. Practice implementation in a Salesforce training org. |

## Learn GTM engineering

I publish [Useful in Practice](https://stephenstilwell.com/) and wrote [*GTM Engineering for Beginners*](https://www.amazon.com/dp/B0HXZXLHGG). I also built two ways to practice the work.

- [**Commercial Engineering**](https://gtm-commercial-engineering.vercel.app/) is an open handbook with worked examples and hands-on labs. [Contribute to the handbook](https://github.com/stephenstilwell/gtm-commercial-engineering).
- [**GTM City**](https://gtm-city.vercel.app/) gives you a simulated $25,000 budget and 30 days to build $1 million in qualified pipeline in New York City. [Explore the model](https://github.com/stephenstilwell/gtm-city).

## Work with me

I'm open to **GTM engineering and revenue systems roles**. If you're hiring someone who can work with sales leaders and own the technical implementation, [message me on LinkedIn](https://www.linkedin.com/in/stilwellstephen/).

If you've seen a GTM workflow fail in an interesting way, [share a synthetic example in Workflow Preflight](https://github.com/stephenstilwell/gtm-workflow-preflight/issues). Include what happened and what should have happened so we can turn it into a regression test.
