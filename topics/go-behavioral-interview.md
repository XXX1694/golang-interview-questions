# Behavioral Interview interview questions

On-call incidents and postmortems, SLOs and error budgets, risky migrations, service boundaries, load spikes, cross-team API contracts. Junior · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-behavioral-interview/)** · [All Go topics](../README.md#all-topics)

### 1. Tell me about your backend experience with Go and the systems you run today.

Describe the **services you own now** (what they do, their traffic, whether you are on call for them), then how you came to Go, then why this team is your next step.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/tell-me-about-your-backend-experience-with-go-and-the-systems-you-run-today/)

### 2. Why are you looking to move on, and what draws you to our backend team?

Offer one **reason that points forward** and tie it to two specific things you learned about this company's systems or engineering culture.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/why-are-you-looking-to-move-on/)

### 3. Which backend system you built makes you proudest, and which design decisions in it were yours?

Pick a system where **correctness or scale was the hard part**, state the business problem, then walk through your design choices and the outcome in numbers.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/which-backend-system-you-built-makes-you-proudest/)

### 4. What are your strongest skills as a Go engineer, and where do you still need to grow?

Ground every claim in **production evidence**: a strength shown by an incident or a profile, and a gap you noticed during real work, with the step you are taking.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/what-are-your-strongest-skills-as-a-go-engineer/)

### 5. What are your compensation expectations for this backend role?

Give a **range grounded in market data** for Go engineers at your level, make the basis explicit (pre-tax or take-home, and the period), and leave room for the rest of the package.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/what-are-your-compensation-expectations-for-this-backend-role/)

### 6. Any questions for us about on-call, deploys or how the backend team works?

Ask about **life in production**: on-call load, deploy speed and who owns what, since these questions show you expect to run what you build.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/any-questions-for-us-about-on-call-deploys-or-how-the-backend-team-works/)

### 7. Tell me about the hardest bug you have debugged in a Go service.

Pick a bug that **took evidence, not intuition**: show the profiles or traces you collected, the hypotheses they killed, the cause, and the test or alert that guards it now.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/tell-me-about-the-hardest-bug-you-have-debugged-in-a-go-service/)

### 8. Tell me about a change you deployed that hurt production. What happened next?

Pick a deploy of yours that went wrong with a **bounded impact**, walk through how you mitigated it fast, and spend the end on the guardrail you added to the pipeline or the code.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/tell-me-about-a-change-you-deployed-that-hurt-production/)

### 9. Walk me through an on-call incident you handled, from the page to the postmortem.

Tell it in order: the page, the **first mitigation** that reduced user impact, how you communicated, the evidence that led to the cause, and the postmortem action items that actually got done.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/walk-me-through-an-on-call-incident-you-handled-from-the-page-to-the-postmortem/)

### 10. Tell me about a code review where you and a colleague strongly disagreed. How did it end?

Pick a review dispute and show how you **turned it into an experiment**, such as a benchmark, a load test or a run under the race detector, then how the decision was made and lived with.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/tell-me-about-a-code-review-where-you-and-a-colleague-strongly-disagreed/)

### 11. Your work depends on another team's API. How do you build the estimate, and what do you do once their side slips?

Map the **critical path through other teams** first: each dependency gets an owner and a date, and the estimate is a range that moves the day a dependency does.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/your-work-depends-on-another-teams-api/)

### 12. Tell me about a product requirement that would have been expensive to run in production. What did you do?

Put a **price tag on the requirement**: database load, latency and money at peak, then offer a design that meets the real need for less and let the owner choose.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/#q-76612)

### 13. How do you give feedback in code review on a Go codebase, and how do you react to tough feedback yourself?

Show both directions: on the receiving end, **ask for a concrete example** and follow up with the fix; on the giving end, name the risk in the code rather than judging the person, and keep blockers apart from style.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/how-do-you-give-feedback-in-code-review-on-a-go-codebase/)

### 14. Have you prepared a junior engineer for on-call and production ownership? How did you get them there?

Describe how you **made production less scary** for someone: shadowing, rehearsals with real incidents, gradual ownership, and the defaults you built so every service starts safe.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/have-you-prepared-a-junior-engineer-for-on-call-and-production-ownership/)

### 15. How did you convince the business to invest in backend reliability or tech debt instead of features?

Use the language of **SLOs and error budgets**: when a service keeps burning its budget, reliability work is already the agreed priority, and you arrive with a plan and a target.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/#q-76615)

### 16. Your team argued about putting a new feature in its own service or keeping it in the monolith. How was it decided?

Show an **architecture decision made by criteria** and written down: the options, the constraints you agreed on, how it was decided, and what would make you revisit it.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/#q-76616)

### 17. Tell me how you prepared a Go service for a traffic spike several times its normal load.

Treat it as a **measured project**: agree the target peak and SLO, load test to find what breaks first, fix that bottleneck, add overload protection, and share the numbers with dependent teams.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/#q-76617)
