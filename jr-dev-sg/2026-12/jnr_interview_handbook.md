# JrDevSG — Technical Interview Practice Handbook

*December 2026 · Working facilitator guide*

Purpose: help participants develop and demonstrate technical reasoning, not rank them or reproduce a particular employer's hiring process. Communication should not become a bottleneck to expressing their thinking.

## Contents

- Part I — Interview research
- Part II — Changing junior expectations
- Part III — Session facilitation
- Part IV — Evaluation principles
- Part V — Practical rubric
- Appendix — Research sources and frequency audit


# Part I — Interview research

Research snapshot: 11 December 2026. Based on `jrdevsg_interview_research.csv` (26 employer groups, 52 level-specific rows) and the preceding research discussion. This is a working report, not a validated hiring rubric.

## 1. Common interview patterns

Algorithmic coding remains relevant at both levels. Senior interviews tend to add design, technical depth and project discussions rather than replace coding. Practical implementation and debugging also occur at junior level.

| Format | Junior | Senior |
|---|---|---|
| Coding assessments and live coding | Common in available reports | Also common |
| CS fundamentals | Foundational and role-specific | Applied and role-specific |
| Progressive coding / collaboration | Observed | Observed |
| Practical implementation and debugging | Observed in selected firms | Observed in selected firms |
| Design | Not explicitly reported in junior CSV summaries | Frequently mentioned |
| Project discussion | Observed | Observed |
| AI-assisted coding | Emerging | Emerging |

## 2. Frequency of observed interview patterns

Counts below are a fresh manual coding of the candidate-summary column, not population estimates. Each employer counts once per level per tag. Missing or vague summaries are not counted. Some rows are seniority proxies; source links do not guarantee independent corroboration.

| Pattern | Junior (of 26) | Senior (of 26) |
|---|---:|---:|
| Coding / programming | 17 | 14 |
| Design (any explicit design mention) | 0 | 10 |
| Debugging | 1 | 2 |
| Progressive / multipart coding | 1 | 1 |
| AI-assisted coding | 1 | 1 |

Secondary links: 18/26 junior and 17/26 senior rows (35/52 overall). Design includes unspecified design, not necessarily a dedicated system design round. Coding includes implementation and AI coding, not just algorithms. Counts supersede earlier informal counts where definitions differ.

### Employer categories and coverage

| Category | Employers | Junior links | Senior links | Observed process and expectations (interpretation) |
|---|---:|---:|---:|---|
| Big Tech | 4 | 4 | 4 | Coding at both levels; senior design appears consistently. Correctness, efficiency and design reasoning are plausible shared expectations. |
| Regional technology | 5 | 3 | 3 | Coding assessments, project discussions and technical fundamentals; experienced reports include networking and production debugging. Seniority often unclear. |
| Public sector | 4 | 3 | 1 | Coding assessments and project/fundamentals discussions; GovTech senior design reported. OGP publishes a shared process across levels. |
| Finance | 6 | 5 | 6 | Coding, SQL/OOP and technical fundamentals; senior design and practical review in some firms. Stripe is a practical-coding outlier. |
| Quant trading | 3 | 3 | 2 | Collaborative or progressive coding, systems fundamentals and implementation; design appears in some experienced reports. |
| Enterprise | 4 | 0 | 1 | Thoughtworks senior repository-based implementation and design; insufficient secondary evidence for broader conclusions. |

Regional technology is a market grouping, not a headquarters classification: ByteDance/TikTok is international. Finance combines local banks and global firms; DBS and OCBC should not be assumed to follow US bank practices. Big Tech evidence is mostly global, whereas several regional and public-sector reports are Singapore-specific. Differences may reflect evidence coverage rather than actual hiring differences.

## 3. Five recurring technical interview patterns

| Pattern | Examples | Junior focus (inferred) | Senior focus (inferred) |
|---|---|---|---|
| Algorithmic problem-solving | Meta, Amazon, Shopee, OGP | Correct algorithm, complexity, implementation | Alternatives, trade-offs, robust implementation |
| Progressive problem-solving | Jane Street; Stripe practical tasks | Adapt to new requirements | Manage interactions and extensibility |
| Practical software engineering | Stripe, Thoughtworks, JPMorgan | Understand code, implement and debug | Evaluate architecture, regression risk and maintainability |
| Technical fundamentals | HRT, Visa, DBS, Shopee | Explain foundational concepts | Apply concepts to engineering scenarios |
| Design and engineering judgement | Google, Meta, GovTech, Visa | Basic decomposition and interfaces (hypothesis) | Architecture, scalability, reliability and trade-offs |

## 4. Consolidating common expectations

| Competency | Junior | Senior |
|---|---|---|
| Comprehension | Clarify defined requirements | Resolve ambiguity and competing constraints |
| Decomposition | Break problems into steps | Decompose interacting components |
| Algorithms | Correct and efficient solution | Evaluate alternatives and trade-offs |
| Implementation | Working readable code | Robust, maintainable code |
| Verification | Test edge cases and correctness | Consider regressions and failure modes |
| Adaptability | Respond to feedback and changes | Adapt designs and implementations independently |
| Fundamentals | Explain concepts | Apply concepts to decisions |
| Communication | Explain reasoning | Justify decisions and alternatives |
| Judgement | Appropriate local decisions | Broader engineering trade-offs |

These are inferred learning objectives, not verified internal scoring criteria. Official guidance from Amazon and Microsoft supports coding, design and testing broadly, but does not establish all level-specific distinctions.

## 5. How seniority changes the scope of assessment

Junior: solve and explain a bounded problem. Experienced: solve it while accommodating changing requirements, maintainability and practical constraints. Senior: determine which solution is appropriate under competing system-level requirements. This is a conceptual progression, not a universal levelling framework. Junior engineers may also face practical or design tasks.

## 6. Implications for JrDevSG

Prioritise algorithmic and progressive problem-solving, collaborative coding, verification and debugging. Incorporate fundamentals through follow-up questions. Reserve repository-based exercises, full system design and project deep dives for dedicated sessions. Use changing constraints rather than merely harder problems to expose broader competencies. Do not derive scoring weights until evaluation criteria are separately researched.

# Part II — Changing junior expectations

## Concern: Are senior expectations moving down to junior interviews?

### Distinguish three hypotheses

- Difficulty: harder algorithmic problems at junior level. Not established by the dataset.
- Breadth: junior interviews include design, code review, debugging and judgement. Observed in selected firms.
- Proficiency: juniors must perform at the same standard as seniors. Not established.

### Evidence and counterevidence

| Finding from earlier research discussion | Interpretation |
|---|---|
| Jane Street reportedly announced campus experiments in software design, verification and LLM-assisted programming in November 2026. | Potential direct evidence of changing interview breadth at one employer. |
| Stripe 2026 new-grad reports describe practical implementation, APIs, debugging and AI coding. | Evidence of breadth, not a historical shift by itself. |
| Inbyte 2026 analysis reportedly found design topics in 40/216 intern, 74/356 entry-level and 176/401 mid-level-plus reports. | Cross-sectional evidence only; topic does not imply a dedicated round. |
| IZA June 2026 study reportedly found a 14–15% relative decline in junior versus senior vacancies and increasing experience requirements. | Job postings, not interview scoring. |
| Burning Glass Institute November 2026 report reportedly found code review in 7.8% of entry-level technology postings in 2020, 15.6% in 2025 and 18.5% in mid-2026. | Potential longitudinal evidence for job requirements across technology occupations, not SWE interviews alone. |
| HackerRank 2025 report described 2024 hiring activity growth of 22% lead, 19% senior, 9% junior and 7% entry-level. | Hiring activity is not interview difficulty. |
| June 2026 SSRN study reportedly found senior-associated responsibilities widespread before GenAI, without a measurable overall increase. | Counterevidence to a universal new downward shift. |

External study figures above are retained from the preceding discussion, not independently reverified in this report. Exact source links for Inbyte, IZA, Burning Glass and the Jane Street announcement were not preserved in the CSV; treat these claims as provisional until recovered. See [HackerRank report](https://www.hackerrank.com/research/developer-skills/2025) and [SSRN study](https://ssrn.com/abstract=6964539) (links not rechecked).

### Conclusion and practice implications

The strongest defensible conclusion is that some junior interviews already assess broader engineering competencies. A universal historical downward shift, senior-equivalent proficiency, or increasing LeetCode difficulty is not established. Add code review, correctness reasoning, changing constraints and basic design judgement to practice without imposing senior-level architecture expectations.



# Part III — Session facilitation

## Introduction: What are we actually practising?

A technical interview evaluates the candidate's ability to develop a solution, not just the final submission. Introduce problem-solving, implementation and verification, adaptability and engineering judgement. Communication enables all of these: participants should be able to express their reasoning sufficiently for another engineer to understand and engage with it. Eloquence, constant narration and polished English are not the objective. Quiet thinking, diagrams and examples are welcome.

Explain the five interview patterns briefly: algorithmic and progressive problem-solving are the primary focus; practical engineering, fundamentals and design judgement can be explored through follow-ups. Avoid presenting the research as a universal hiring standard.

## Suggested three-hour agenda

| Time | Activity | Purpose |
|---|---|---|
| 00:00–00:15 | Introduction | Objectives, brief research context, collect concerns |
| 00:15–00:55 | Advent of Code demo | Reasoning, implementation, adaptation |
| 00:55–01:05 | Demo debrief | Identify observable competencies |
| 01:05–01:15 | Break | |
| 01:15–02:15 | Participant practice | Three short rotating mock interviews |
| 02:15–02:45 | Guided discussion | Common difficulties and alternatives |
| 02:45–03:00 | Reflection | Individual next steps |

The previous event spent roughly 70 minutes on introductions and individual concerns. Collect concerns briefly and address them during practice or debrief instead. The agenda is adjustable to attendance and experience.

## Advent of Code demonstration

Use the two-part structure to demonstrate progressive problem-solving. Prepare the straightforward baseline implementation beforehand; spend live coding time on consequential decisions, testing and debugging. Be transparent that the demonstration is prepared rather than pretending to discover a known solution spontaneously.

| Stage | Demonstrate |
|---|---|
| Read Part 1 | Restate requirements and clarify assumptions |
| Explore examples | Form hypotheses and identify properties |
| Establish baseline | Explain correctness and complexity |
| Implement and test | Show nontrivial decisions and targeted tests |
| Reveal Part 2 | Identify changed constraints and invalid assumptions |
| Investigate | Invite hypotheses and give graduated prompts |
| Adapt | Develop a revised representation or algorithm |
| Verify and reflect | Explain correctness, limitations and lessons |

### Candidate demo problems

| AoC 2026 problem (as discussed) | Learning opportunity |
|---|---|
| Day 5 — Button machine | Graph modelling, DFS versus BFS, termination; beginner-friendly |
| Day 6 — Tangled lights | Graph structure and distance properties |
| Day 7 — Symbol dependencies | Reformulating dependencies as equations |
| Day 8 — Character stream | Pattern discovery and scaling; progressive demo candidate |
| Day 9 — Trace puzzle | Constraint propagation and search; advanced |
| Day 10 — Robot regions | State-space search and heuristics; advanced |
| Day 11 — Logistics software | Reverse reasoning, pruning and compression; advanced |

Day 5 is a suggested beginner option; Day 8 is a suggested option for a mixed audience if its complexity fits the time. Day 8 introduces an increase of 100 trillion in the starting position, making direct simulation impractical. Explore iteration boundaries and reverse index mappings to compute only the requested characters. These are suggestions, not a final problem selection.

### Facilitating an aha moment

Prepare small examples that expose the key observation. Ask what information is unnecessary, what remains invariant, where a character originates, or whether a smaller subproblem can be reused. Allow participants to propose hypotheses before revealing the insight. Explain why the observation changes the algorithm. Show how to communicate partial progress, uncertainty and corrections without narrating every thought.

## Participant practice

Groups of three rotate candidate, interviewer and observer roles every 20 minutes (short exercises, not full interviews). The candidate reasons and implements; the interviewer clarifies, probes and offers hints; the observer records concrete evidence and feedback. The facilitator monitors groups and resolves difficulties. If attendance does not divide evenly, use pairs or facilitator-supported groups.

Use a common base problem with optional follow-ups: first solve correctly, then adapt to changed constraints, then discuss trade-offs or review an alternative implementation. Do not make advanced follow-ups mandatory for beginners. Offer hints progressively and note meaningful assistance without scoring it.

## Preparation and reflection

- Prepare a short research summary, demo problem, baseline code, discovery examples and Part 2 reveal.
- Select short practice problems with hints and follow-ups; prepare the lightweight feedback sheet.
- During the debrief, ask what went well, where reasoning broke down, what an interviewer could observe, and what to practise next.

Success is not the number of problems solved; it is whether participants leave better equipped to approach, express, implement and verify solutions to unfamiliar problems.


# Part IV — Evaluation principles

*Proposed educational framework · December 2026*

## Purpose

A technical interview should evaluate a candidate’s ability to understand, reason about, implement, verify and adapt solutions to unfamiliar problems. Communication should enable candidates to express their technical reasoning without becoming a bottleneck to demonstrating their abilities.

This framework establishes evaluation principles before assigning scores, weights or pass/fail thresholds. It draws on our interview research and is intended for LeetCode practice and Advent of Code demonstrations, not as a validated company hiring standard.

## 1. Evaluate the process, not just the outcome

A correct solution is important but is not sufficient evidence of strong problem-solving ability. An incomplete solution does not necessarily indicate poor technical ability. Evaluate problem comprehension, hypothesis formation, investigation, approach selection, implementation and verification. A memorised optimal solution does not necessarily demonstrate stronger independent reasoning than a partially completed solution derived from first principles.

## 2. Communication should enable, not constrain, technical performance

The candidate should express their thinking sufficiently for the interviewer to understand, question and engage with it. Do not reward eloquence, confidence or continuous narration for their own sake.

| Evaluate | Do not penalise by default |
|---|---|
| Expressing reasoning | Taking time to think |
| Clarifying assumptions | Speaking slowly |
| Communicating difficulties | Using diagrams instead of words |
| Understanding feedback | Imperfect English |
| Explaining decisions | Lack of presentation polish |

Communication becomes a performance concern when it prevents meaningful technical collaboration or assessment.

## 3. Evaluate reasoning, not merely recall

Algorithm knowledge is valuable, but familiarity is not the same as mastery.

| Behaviour | Evidence demonstrated |
|---|---|
| Recognises a BFS problem | Pattern recognition |
| Explains why BFS is appropriate | Algorithmic understanding |
| Derives BFS from requirements | Independent reasoning |
| Identifies when BFS is inappropriate | Deeper understanding |
| Adapts to weighted edges | Transfer of knowledge |

Advent of Code can expose participants to less readily recognisable problem templates.

## 4. Evaluate engineering judgement relative to constraints

The optimal solution is not always the most sophisticated solution. Evaluate correctness, performance, simplicity, maintainability and suitability to constraints. A quadratic solution may be appropriate for small inputs; assess whether the candidate understands the trade-off rather than automatically requiring the best asymptotic complexity.

## 5. Distinguish conceptual errors from implementation errors

| Error type | Example | What to investigate |
|---|---|---|
| Conceptual | Assumes DFS guarantees a shortest path | Algorithmic understanding |
| Modelling | Represents incorrect relationships as graph edges | Problem comprehension |
| Logical | Incorrect termination condition | Reasoning and correctness |
| Implementation | Off-by-one error | Coding precision |
| Knowledge | Unfamiliar language API | Technical familiarity |
| Verification | Fails to consider empty input | Testing discipline |

Consider whether the candidate identifies and recovers from mistakes. An indexing mistake is different from a fundamentally incorrect algorithm.

## 6. Evaluate independence and responsiveness to assistance separately

Receiving a hint does not automatically constitute poor performance. Record both the assistance provided and the candidate’s response.

| Assistance level | Description |
|---|---|
| Independent | Discovers the approach without assistance |
| General prompt | Encourages further investigation |
| Directional hint | Narrows the search space |
| Conceptual hint | Provides a key observation or algorithm |
| Solution provided | Explains the approach directly |

These are descriptive levels of assistance, not numerical performance scores. Two candidates receiving the same hint may demonstrate different subsequent reasoning abilities.

## 7. Evaluate verification as part of problem-solving

Writing correct code and establishing that code is correct are related but distinct competencies. Evaluate tracing examples, edge cases, invariants, testing assumptions and debugging unexpected results. The rigour of verification should be proportional to the complexity of the solution; formal proof is not required for every problem.

## 8. Evaluate adaptability rather than static knowledge alone

Introduce a new constraint or assumption after the initial problem. Ask the candidate to recognise limitations, identify reusable observations and develop a revised approach. Recognising why the original solution fails is meaningful evidence even if the extension remains incomplete. The two-part structure of Advent of Code is particularly suitable for this.

## 9. Evaluate against appropriate expectations

| Competency | Junior expectation | Extended expectation |
|---|---|---|
| Problem comprehension | Understand defined requirements | Resolve ambiguous requirements |
| Reasoning | Develop a viable algorithm | Compare viable approaches |
| Implementation | Correct and readable code | Robust and extensible code |
| Verification | Identify common edge cases | Systematically investigate failure modes |
| Judgement | Explain basic trade-offs | Balance competing engineering concerns |
| Adaptability | Respond to changing constraints | Anticipate and accommodate changes |

Extended expectations are opportunities for growth, not mandatory requirements for every junior participant. Our research suggests expanding competency breadth but does not establish universal senior-level proficiency requirements for juniors.

## 10. Base evaluations on observable evidence

| Subjective judgement | Evidence-based evaluation |
|---|---|
| Weak at algorithms | Could not explain why BFS guarantees a shortest path in an unweighted graph. |
| Poor communicator | Could not explain the purpose of the maintained state. |
| Careless | Did not test boundary conditions before concluding. |
| Too dependent on hints | Required a conceptual hint to identify the graph representation. |
| Strong problem solver | Independently derived an invariant and used it to simplify the solution. |

Distinguish a competency not demonstrated from one demonstrated to be weak. The interview may not have provided an opportunity to assess it. Avoid judgements about intelligence, personality or potential.

## Consolidated evaluation framework

**Core technical competencies:** problem comprehension, algorithmic reasoning, implementation, verification and debugging, engineering judgement, and adaptability.

**Cross-cutting competency:** communication and collaboration enable the expression and assessment of all six competencies.

**Cross-cutting evaluation considerations:** degree of independence, response to assistance, nature of mistakes, ability to recover, expected seniority and observable evidence.

## Overarching philosophy

A technical interview should evaluate a candidate’s ability to understand, reason about, implement, verify and adapt solutions to unfamiliar problems.

Communication should enable the candidate to express their technical reasoning without becoming a bottleneck to demonstrating their abilities.

Evaluation should consider both the outcome and the process through which it was achieved, distinguishing independent reasoning from assisted reasoning, conceptual misunderstandings from implementation mistakes, and unfamiliarity from a lack of understanding.

Candidates should be evaluated against appropriate expectations using observable evidence, with mistakes and difficulties treated as opportunities to assess understanding, adaptability and recovery.

The purpose of evaluation is not merely to determine whether a candidate can pass an interview, but to identify the specific competencies they can develop to become better software engineers.

## Status and limitations

This is a proposed educational framework derived from our earlier research and discussion. It is not an established industry scoring standard. No new research was conducted for this document. Numerical weights, scoring anchors, pass/fail thresholds and facilitator calibration remain future work.

# Part V — Practical rubric

## Lightweight observation guide

Use the principles in Part IV as background, not a formal scoring system. Spend more time engaging with participants than evaluating them.

| Competency | Guiding question |
|---|---|
| Problem comprehension | Do they understand what they are solving? |
| Problem-solving | Can they develop and justify an appropriate solution? |
| Implementation | Can they translate their ideas into working code? |
| Verification | Can they establish correctness and recover from mistakes? |
| Engineering judgement | Do they understand limitations and trade-offs? |
| Adaptability | Can they respond to hints and changing requirements? |
| Communication | Is communication a bottleneck to expressing their thinking? |

Use **Demonstrated**, **Needs improvement**, or **Not assessed** (insufficient evidence or opportunity). Record significant hints and mistakes where relevant; distinguish conceptual gaps from implementation errors and note recovery. No numerical scores, weights, formal error codes or pass/fail thresholds. Communication is sufficient when it enables meaningful technical collaboration.

## Feedback sheet

Participant (optional): ____________________  Problem: ____________________

| Competency | Demonstrated | Needs improvement | Not assessed |
|---|:---:|:---:|:---:|
| Problem comprehension | ☐ | ☐ | ☐ |
| Problem-solving | ☐ | ☐ | ☐ |
| Implementation | ☐ | ☐ | ☐ |
| Verification | ☐ | ☐ | ☐ |
| Engineering judgement | ☐ | ☐ | ☐ |
| Adaptability | ☐ | ☐ | ☐ |
| Communication | ☐ | ☐ | ☐ |

**What went well?**

____________________________________________________________

**What could be improved?** (specific evidence, significant hints or mistakes)

____________________________________________________________

**What should they practise next?**

____________________________________________________________

## Facilitator guidance

Observe, probe, guide and diagnose. Ask why an approach works, offer help without prematurely revealing the solution, and identify the underlying cause of difficulty. An incomplete solution or a hint does not automatically indicate weak understanding. Feedback should be specific and actionable. The evaluation succeeds when participants know what they did well, where they struggled and what to practise next.

This informal guide is proposed for JrDevSG, not a validated company rubric. The earlier four-level scoring prototype is superseded by this lightweight approach.


# Appendix — Research sources and frequency audit

## 8. Source register by employer

The following reproduces the CSV source links and candidate summaries for auditability. Links were not rechecked in this compilation. Isolated negative or positive reviews are not treated as representative.

### Google

**Junior:** Historical early-career report includes coding and technical discussion.  
Official guidance: General hiring process.  
Primary: https://www.google.com/about/careers/applications/how-we-hire/  
Secondary: https://leetcode.com/discuss/post/555682/  
Limitations: Global; junior report historical; official technical details not established.

**Senior:** L5 report includes algorithms and feed system design.  
Official guidance: General hiring process.  
Primary: https://www.google.com/about/careers/applications/how-we-hire/  
Secondary: https://www.aced.io/experiences?company=google  
Limitations: Global; junior report historical; official technical details not established.

### Meta

**Junior:** New-grad reports describe coding assessment and two technical rounds.  
Official guidance: Official full-loop guide described in earlier research; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/Meta-Interview-Questions-E40772.htm?filter.jobTitleExact=Software+Engineer+-+New+Grad  
Limitations: Global; primary link missing.

**Senior:** Senior infrastructure report describes two coding rounds, design and behavioral.  
Official guidance: Official full-loop guide described in earlier research; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.aced.io/guides/meta-software-engineer-interview/experiences  
Limitations: Global; primary link missing.

### Amazon / AWS

**Junior:** Historical candidate describes coding challenge and live coding; level not explicit.  
Official guidance: Coding assessment, algorithms, OOP and system design.  
Primary: https://www.amazon.jobs/content/how-we-hire/interview-prep/software-development-topics  
Secondary: https://leetcode.com/discuss/post/546670/  
Limitations: Global; historical reports; experienced proxy.

**Senior:** Experienced candidate describes coding, OOP and system design.  
Official guidance: Coding assessment, algorithms, OOP and system design.  
Primary: https://www.amazon.jobs/content/how-we-hire/interview-prep/software-development-topics  
Secondary: https://leetcode.com/discuss/post/661815/  
Limitations: Global; historical reports; experienced proxy.

### Microsoft

**Junior:** Recent-grad historical report describes two coding interviews and behavioral questions.  
Official guidance: Coding, design and testing.  
Primary: https://careers.microsoft.com/v2/global/en/technical-interviewing  
Secondary: https://leetcode.com/discuss/post/546670/  
Limitations: Global; junior historical.

**Senior:** 2026 senior reports describe coding, design and behavioral rounds.  
Official guidance: Coding, design and testing.  
Primary: https://careers.microsoft.com/v2/global/en/technical-interviewing  
Secondary: https://www2.glassdoor.co.in/Interview/Microsoft-Interview-Questions-E1651.htm?filter.jobTitleExact=Sr.+Software+Engineer  
Limitations: Global; junior historical.

### Grab

**Junior:** No level-specific account verified in this pass.  
Official guidance: Earlier research identified official engineering guide; URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Primary and junior evidence gaps.

**Senior:** Singapore senior candidate collection; exact technical sequence not verified in current excerpts.  
Official guidance: Earlier research identified official engineering guide; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/Grab-Interview-Questions-E958580.htm?filter.jobTitleExact=Sr.+Software+Engineer  
Limitations: Primary and junior evidence gaps.

### Shopee

**Junior:** Singapore SWE reports describe OA, algorithms and technical rounds; level unspecified.  
Official guidance: No official technical process verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.co.in/Interview/Shopee-Software-Engineer-Interview-Questions-EI_IE1263091.0%2C6_KO7%2C24.htm  
Limitations: SDE2 is experienced proxy, not confirmed senior.

**Senior:** Singapore SDE2 account describes coding, scalability, networking and production debugging.  
Official guidance: No official technical process verified.  
Primary: Not recovered / verified  
Secondary: https://www.geeksforgeeks.org/interview-experiences/shopee-interview-experience-for-sde-2/  
Limitations: SDE2 is experienced proxy, not confirmed senior.

### Sea Labs

**Junior:** 2021 Singapore SDE account describes project discussion and coding; level unspecified.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/Sea-Lab-Interview-Questions-E7701795.htm  
Limitations: Historical single account.

**Senior:** Not established.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Historical single account.

### ByteDance / TikTok

**Junior:** Singapore intern coding assessment reported in compilation.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://interviewquestions.app/tiktok/  
Limitations: TikTok evidence only; senior proxy.

**Senior:** Singapore SWE account describes projects, networking and coding; seniority unspecified.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://prachub.com/interview-experiences/tiktok-software-engineer-interview-projects-systems-topics-and-treenode-dp-a6b5fb6f04  
Limitations: TikTok evidence only; senior proxy.

### Lazada

**Junior:** Not established.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Both evidence types missing.

**Senior:** Not established.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Both evidence types missing.

### GovTech

**Junior:** Not established in current source excerpts.  
Official guidance: General competency-based hiring guidance; URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Senior single account.

**Senior:** Singapore senior report describes HackerRank, live coding, design and deep dive.  
Official guidance: General competency-based hiring guidance; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/GovTech-Interview-Questions-E1371268.htm  
Limitations: Senior single account.

### OGP

**Junior:** March 2026 Singapore SWE account reports Codility and two coding rounds; level unspecified.  
Official guidance: Core, senior and lead: assessment, two technical interviews, hiring manager.  
Primary: https://ask.gov.sg/ogp/questions/clglq06pq000el608d57ac6zf  
Secondary: https://www.glassdoor.com/Interview/Open-Government-Products-Interview-Questions-E2503777.htm  
Limitations: General candidate account aligns with official process; level not established.

**Senior:** Official senior process exists; no senior-specific candidate account verified.  
Official guidance: Core, senior and lead: assessment, two technical interviews, hiring manager.  
Primary: https://ask.gov.sg/ogp/questions/clglq06pq000el608d57ac6zf  
Secondary: Not verified  
Limitations: General candidate account aligns with official process; level not established.

### CSIT

**Junior:** General candidate reports take-home test, live test and security vetting; role and level unclear.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/Centre-for-Strategic-Infocomm-Technologies-Interview-Questions-E592206.htm  
Limitations: General account is not verified SWE-level evidence.

**Senior:** Not established.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: General account is not verified SWE-level evidence.

### DSTA

**Junior:** Three SWE accounts report coding assessment and interview; projects and fundamentals vary.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://api.glassdoor.com/Interview/Defence-Science-and-Technology-Agency-Software-Engineer-Interview-Questions-EI_IE241782.0%2C37_KO38%2C55.htm  
Limitations: Singapore/general SWE; levels unspecified.

**Senior:** Not established.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Singapore/general SWE; levels unspecified.

### DBS

**Junior:** Technology management associate report describes coding and SQL assessment.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/DBS-Bank-Interview-Questions-E611812.htm  
Limitations: Graduate programme proxy; senior proxy; technical content varies.

**Senior:** General SWE reports describe frameworks, Redis, Kafka and scenario discussion; level unspecified.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://static.glassdoor.co.uk/Interview/DBS-Bank-Software-Engineer-Interview-Questions-EI_IE611812.0%2C8_KO9%2C26.htm  
Limitations: Graduate programme proxy; senior proxy; technical content varies.

### OCBC

**Junior:** Not established.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Insufficient level-specific evidence.

**Senior:** General fullstack SWE account lacks technical detail.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/OCBC-Interview-Questions-E9773.htm  
Limitations: Insufficient level-specific evidence.

### JPMorgan Chase

**Junior:** 2024 SDE report describes HackerRank and recorded video interview; level unspecified.  
Official guidance: Graduate and experienced pathways identified earlier; URLs not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/J-P-Morgan-Interview-Questions-E145.htm?filter.jobTitleExact=Software+Development+Engineer+%28SDE%29  
Limitations: Global; both levels proxies.

**Senior:** 2026 SDE report describes coding, PR review and system design; level unspecified.  
Official guidance: Graduate and experienced pathways identified earlier; URLs not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/J-P-Morgan-Interview-Questions-E145.htm?filter.jobTitleExact=Software+Development+Engineer+%28SDE%29  
Limitations: Global; both levels proxies.

### Goldman Sachs

**Junior:** SWE compilation reports coding and OA; level unspecified.  
Official guidance: Campus fundamentals and diagnostics guide identified earlier; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.askedbefore.io/interview/goldman-sachs  
Limitations: Debugging assessment not independently corroborated here.

**Senior:** 2026 SWE account describes coding, CS fundamentals and design; level unspecified.  
Official guidance: Campus fundamentals and diagnostics guide identified earlier; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.interviewquery.com/guides/goldman-sachs-software-engineer/experiences/7966  
Limitations: Debugging assessment not independently corroborated here.

### Visa

**Junior:** Campus-heavy SDE collection reports coding, OOP, DBMS and projects.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/Visa-Inc-Interview-Questions-E3035.htm?filter.jobTitleExact=Software+Development+Engineer+%28SDE%29  
Limitations: Multiple reports; official source missing.

**Senior:** Singapore senior OA and international senior coding/design reports.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/Visa-Inc-Interview-Questions-E3035.htm?filter.jobTitleExact=Sr.+Software+Engineer  
Limitations: Multiple reports; official source missing.

### Stripe

**Junior:** Three Dec 2026 new-grad reports describe practical implementation, APIs and debugging; one mentions AI.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/Stripe-Interview-Questions-E671932.htm?filter.jobTitleExact=Software+Engineer+%28New+Grad%29  
Limitations: Global; senior proxy; AI not universal.

**Senior:** General SWE report describes debugging, AI coding and HTTP integration; level unspecified.  
Official guidance: Not verified.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.sg/Interview/Stripe-Interview-Questions-E671932.htm  
Limitations: Global; senior proxy; AI not universal.

### Jane Street

**Junior:** Intern accounts describe collaborative multipart coding.  
Official guidance: Collaborative SWE coding guidance.  
Primary: https://www.janestreet.com/join-jane-street/interviewing/  
Secondary: https://www.interviewquery.com/guides/jane-street-software-engineer/experiences/6240 ; https://www.aced.io/guides/jane-street-software-engineer-interview/experiences  
Limitations: Global/APAC; senior single account; avoid conflating trading roles.

**Senior:** Senior account describes progressive coding and project deep dive.  
Official guidance: Collaborative SWE coding guidance.  
Primary: https://www.janestreet.com/join-jane-street/interviewing/  
Secondary: https://www.aced.io/guides/jane-street-software-engineer-interview/experiences  
Limitations: Global/APAC; senior single account; avoid conflating trading roles.

### Citadel / Citadel Securities

**Junior:** Singapore new-grad account reports OA and two coding rounds; compilation corroborates.  
Official guidance: Official campus guide identified earlier; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.jointaro.com/interviews/companies/citadel/experiences/software-engineer-new-grad-singapore-october-28-2025-no-offer-negative-f9afee3a/ ; https://www.fastprep.io/experience/citadel-swe-intern-first-round-questions-20-experiences-5rlrvgcc6m  
Limitations: Senior single report in compilation; primary gap.

**Senior:** Senior report compilation describes design and implementation task.  
Official guidance: Official campus guide identified earlier; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://trueinterview.io/study/citadel-software-engineer-interview-process  
Limitations: Senior single report in compilation; primary gap.

### HRT

**Junior:** Two Singapore intern accounts report OA, live coding and OS concepts.  
Official guidance: Official campus and engineering guides identified earlier; URLs not recovered.  
Primary: Not recovered / verified  
Secondary: https://www.glassdoor.com/Interview/Hudson-River-Trading-Interview-Questions-E470937.htm ; https://www.glassdoor.sg/Interview/Hudson-River-Trading-Interview-Questions-E470937.htm?filter.jobTitleFTS=Software+Engineer%28Internship%29  
Limitations: Do not count mirrored reviews twice.

**Senior:** Not established.  
Official guidance: Official campus and engineering guides identified earlier; URLs not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Do not count mirrored reviews twice.

### Thoughtworks

**Junior:** Not established.  
Official guidance: Official Singapore pairing guidance identified earlier; URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Single detailed Singapore senior account.

**Senior:** Singapore senior account reports repository navigation, feature implementation and design.  
Official guidance: Official Singapore pairing guidance identified earlier; URL not recovered.  
Primary: Not recovered / verified  
Secondary: https://api.glassdoor.com/Interview/Thoughtworks-Senior-Software-Engineer-Interview-Questions-EI_IE38334.0%2C12_KO13%2C37.htm  
Limitations: Single detailed Singapore senior account.

### Oracle

**Junior:** Not independently established in this pass.  
Official guidance: Earlier research described general guidance; source URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Requires targeted primary and secondary research.

**Senior:** Not independently established in this pass.  
Official guidance: Earlier research described general guidance; source URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Requires targeted primary and secondary research.

### SAP

**Junior:** Not independently established in this pass.  
Official guidance: Earlier research described general guidance; source URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Requires targeted primary and secondary research.

**Senior:** Not independently established in this pass.  
Official guidance: Earlier research described general guidance; source URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Requires targeted primary and secondary research.

### IBM

**Junior:** Not independently established in this pass.  
Official guidance: Earlier research described general guidance; source URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Requires targeted primary and secondary research.

**Senior:** Not independently established in this pass.  
Official guidance: Earlier research described general guidance; source URL not recovered.  
Primary: Not recovered / verified  
Secondary: Not verified  
Limitations: Requires targeted primary and secondary research.

## 9. Frequency audit and limitations

Employer tags used in section 2 (manual classification of CSV summaries):

- **Coding / programming:** Junior — Google,Meta,Amazon / AWS,Microsoft,Shopee,Sea Labs,ByteDance / TikTok,OGP,DSTA,DBS,JPMorgan Chase,Goldman Sachs,Visa,Stripe,Jane Street,Citadel / Citadel Securities,HRT; Senior — Google,Meta,Amazon / AWS,Microsoft,Shopee,ByteDance / TikTok,GovTech,JPMorgan Chase,Goldman Sachs,Visa,Jane Street,Citadel / Citadel Securities,Thoughtworks,Stripe.
- **Design (any explicit design mention):** Junior — none; Senior — Google,Meta,Amazon / AWS,Microsoft,GovTech,JPMorgan Chase,Goldman Sachs,Visa,Citadel / Citadel Securities,Thoughtworks.
- **Debugging:** Junior — Stripe; Senior — Shopee,Stripe.
- **Progressive / multipart coding:** Junior — Jane Street; Senior — Jane Street.
- **AI-assisted coding:** Junior — Stripe; Senior — Stripe.

The target of three independent accounts per level and two secondary platforms per company is not met. Some sources are historical, global, unspecified-level or mid-level proxies; some URLs are missing. The same link may appear in multiple rows and does not establish independent evidence. No new web verification was performed for this compilation. Category comparisons and expectations are qualitative, not causal or statistically representative.
