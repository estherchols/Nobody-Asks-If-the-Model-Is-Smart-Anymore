# Nobody Asks If the Model Is Smart Anymore

On May 19, Zendesk stood on stage at Relate and announced it would bill customers $1.50 for every support ticket its AI resolves, verified by a second, independent AI model that checks whether the resolution was real. Not per seat. Not per conversation. Per verified outcome, with an auditor built into the invoice.

Three weeks earlier, HubSpot cut its agent pricing to 50 cents per resolved conversation. Meanwhile Salesforce charges 10 cents per action whether the action accomplished anything or not, and Microsoft still sells Copilot at 30 dollars a seat.

Four leaders in the same market, four different answers to the same question. That question is the defining shift in agentic AI, and it has nothing to do with model intelligence. The burden of proof has moved onto the vendor. Pricing, go-to-market, and product differentiation are all reorganizing around a single buyer: the CFO who asks what the AI spend actually returned.

I have spent the past several months at Stanford GSB researching agentic AI business models with a partner at Redpoint Ventures. Before that, I built a $30M corporate venture fund and watched portfolio companies live or die on whether they could prove value, not claim it. The pattern I see forming in agentic AI is the same one, industrialized. It shows up in three places.

**Pricing: outcome pricing retreats, then returns in disguise.**

The honest data on outcome-based pricing is unflattering. Kyle Poyar's benchmarks put true outcome pricing in the single digits of AI products, and 64 percent of SaaS finance leaders name revenue unpredictability as their top objection to it. The short-term window for pure outcome pricing is closing, and credit and usage models are winning. Credit pricing grew 126 percent year over year across the top 500 SaaS and AI companies.

But the ROI demand that motivated outcome pricing does not disappear because finance teams dislike the revenue volatility. It goes underground. My prediction: the equilibrium is what I call shadow outcome pricing, a success-weighted component embedded inside credit and usage models. Actions that achieve the outcome burn credits at full rate. Failures and escalations burn fewer, or get rebated. The vendor keeps predictable consumption revenue. The CFO gets a line item that moves with results. Zendesk's dual-validation machinery is the prototype: once you can verify a resolution well enough to bill on it, you can weight any pricing metric by it.

The boundary of this shift is observability. Outcome pricing has landed exactly where the buyer can see the outcome, which is why support resolution went first. Where outcomes are invisible or only show up as the absence of a bad event, in compliance, in security, in strategy, consumption pricing will hold. And at the horizontal layer, seats survive: Glean crossed $300M ARR on per-seat pricing in the same year Atlassian logged its first-ever enterprise seat decline, because when a product's value scales with every employee who touches it, seats remain the easiest thing a buyer can say yes to.

**Go-to-market: the forward-deployed engineer is a bridge, and the moat is what you carry back across it.**

OpenAI launched Frontier with forward-deployed engineers in the deal, then acquired a 150-person consultancy to staff the motion. Anthropic announced a $1.5 billion services venture with Blackstone. FDE salaries run $160K to $280K. The economic logic is sound in the short run: MIT's NANDA study found 95 percent of AI pilots delivered no measurable P&L impact, so the FDE is not a new cost. It is a reallocation of the budget previously burned on failed pilots, redeployed to find product-market fit inside the customer's actual workflow.

But SaaS economics cannot carry FDEs forever. A company that keeps services revenue above 40 percent past $100M ARR is a consultancy with a website. The durable moat is not the FDE. It is the discipline of separation: a framework that splits every engagement into what stays specific to this client and what generalizes to the next one. Palantir spent a decade being mocked as a consultancy before the deployed work hardened into a platform. The agentic companies that win will run that conversion deliberately, and faster.

This is also quietly rewriting two job descriptions. The AI engineer's real output is not the client deployment; it is the reusable harness extracted from it. The AI PM's hardest call is no longer the roadmap; it is the generalization decision, the judgment of which client-specific solution becomes product. Companies that measure their teams on extraction, not delivery, will compound. The rest will bill hours.

**Product: the context layer is now a P&L line, not an architecture preference.**

Here is what changed in the research interviews and the market data over the past year: nobody complains about model smartness anymore. Model quality became table stakes the moment every serious vendor could route to several frontier models. The complaints moved to reliability, integration, and cost. The differentiator moved with them, down into the context layer: the semantic grounding, memory, retrieval, and guardrails that determine whether an agent works on a customer's actual data.

Inference economics made this visible. Token prices fall roughly tenfold per year, and yet bills rise, because agentic workloads consume tokens faster than prices drop. Notion disclosed a ten-point gross margin decline from embedding AI. When a power user can generate $35,000 of compute on a $200 plan, sloppy context engineering stops being a technical debt conversation and becomes a gross margin conversation. Glean claims its context graph cuts token consumption by roughly 30 percent. That is not an architecture brag. That is COGS.

So the three shifts are one shift. Shadow outcome pricing is how the proof reaches the invoice. The FDE-to-platform conversion is how the proof reaches the deployment. The context layer is how the proof reaches the margin. Stop selling intelligence. The CFO is not buying intelligence. The CFO is buying evidence, and the companies that win the agentic era will be the ones that build the machinery to produce it.
