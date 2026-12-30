<a href="https://gtm-city.vercel.app/">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/brooklyn-still.svg">
  <img src="assets/brooklyn.svg" alt="Stephen Stilwell · GTM Engineer. A train crosses the East River at sunset." width="1200">
</picture>
</a>

# I build the tools I wanted when I ran sales.

I’m Stephen, a go-to-market engineer. I helped grow two of HEKA Aero’s accounts while I was still writing software. I worked alongside customers on locomotives at Wabtec and autonomous boats at MARTAC. We ended up putting more HEKA engineers on both teams.

When I became Director of Business Development, I kept coding. I wrote the integration that put our inbound leads in HubSpot and built the Power BI reports I’d pull up in sales reviews. Having to explain a number to the room changes how you write the query.

[**Email me about a role**](mailto:stephen@stephenstilwell.com) · [LinkedIn](https://www.linkedin.com/in/stilwellstephen/) · [Try my tools](https://gtm-workbench-beta.vercel.app/)

## The six-minute mystery

Here’s a fictional case from my book. Ana asks for a demo. A rep gets back to her in eight minutes. Six minutes later, she gets a cold email asking if she’d like a demo.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/six-minutes-still.svg">
  <img src="assets/six-minutes.svg" alt="9:00 demo request. 9:08 rep replies. 9:14 automated invitation sent." width="1200">
</picture>

**Where would you look first?** Open any of the three to compare notes.

<details>
<summary><strong>HubSpot · Who got the request?</strong></summary>

The form matched Birch East. Good match. Wrong rep.

Sam already has a $24,000 proposal out to Birch Group, the parent company. It covers Ana’s division. The workflow only looked for deals under Birch East.

I’d ask Sam to show me where he records which divisions a proposal covers. If the answer is “in my notes,” we just found a field we need.

</details>

<details>
<summary><strong>Instantly · Was it too late to stop?</strong></summary>

This is where I’d start. I want the timestamp when the sender handed the message to the mail provider. All we have is the time it reached Ana.

If the handoff was at 8:58, even an instant response to the form would’ve been too late. If it was at 9:12, we had twelve minutes. Here’s the test I’d add before we touched a live campaign.

| Sender response | What the rep should see |
| --- | --- |
| Cancellation confirmed | Stopped |
| Already handed off | Too late. Check the conversation. |
| Timed out | Unknown. Check the sender before retrying. |

I’d run the same form submission twice, too. [Workflow Preflight](https://github.com/stephenstilwell/gtm-workflow-preflight) checks for the extra task that can sneak in on the second pass.

</details>

<details>
<summary><strong>Sales report · Did we call it a win?</strong></summary>

An eight-minute response looks great on a dashboard. Did anyone tell Sam? Did Ana get her question answered?

I’d keep the timer, then read a sample of the replies with the reps. If we can hit our target while leaving the buyer confused, I want to know how often we do it.

</details>

[**Try the free practice kit**](https://stephenstilwell.com/gtm-engineering/) · [*GTM Engineering for Beginners*](https://www.amazon.com/dp/B0HXZXLHGG)

## Take these apart

I once mapped 2,300 Y Combinator companies and about 4,500 people in Clay. My favorite part was getting the list down to five names and explaining why I’d call each one that week. You can try a version of that decision below.

**[Product Signals](https://gtm-product-signals.vercel.app/) · Who gets the last call?**<br>
You’ve got one slot left. One account has twelve active users. Another just jumped from one to six. Pick one and replay the next 60 days of simulated history. My favorite part is [the first six lines of SQL](https://github.com/stephenstilwell/gtm-product-signals/blob/main/gtm_signals/features.sql#L1-L6). They keep Monday’s decision from quietly using data that arrived on Tuesday.

**[GTM Agent Skills](https://gtm-agent-skills-nu.vercel.app/) · Who changed this deal?**<br>
I built 13 skills for Codex and Claude Code. Start with [the CRM update planner](https://github.com/stephenstilwell/gtm-agent-skills/tree/main/.agents/skills/plan-crm-updates). Give it a proposed edit, then change the deal in the CRM snapshot. The planner flags the conflict. The rep keeps their edit.

**[Revenue Intelligence](https://gtm-revenue-intelligence.vercel.app/) · Will we hit our number?**<br>
Push a close date into next quarter and watch the forecast move. I put 160 fictional deals in the demo so you can try it before [connecting HubSpot](https://github.com/stephenstilwell/gtm-revenue-intelligence/blob/main/docs/integrations.md).

[![Useful in Practice, imagined as a Brooklyn espresso bar.](assets/after-hours.svg)](https://stephenstilwell.com/)

I live in Florida, but a lot of my family is in New York. I daydream about opening an espresso bar in Brooklyn. For now, [Useful in Practice](https://stephenstilwell.com/) is my place to sit down with people and talk shop. I’ve written over 100 Field Notes there.

**I’m looking for a GTM engineering role.** If we had an hour together, I’d ask you to show me the last buyer your team nearly missed. We could spend the rest of it building a small example we can break together.

[**stephen@stephenstilwell.com**](mailto:stephen@stephenstilwell.com) · [More about me](https://stephenstilwell.com/about/)

P.S. The train at the top goes to [GTM City](https://gtm-city.vercel.app/). I gave you $25,000 to launch a product in New York. I’m curious whether you’ll buy the subway ad.
