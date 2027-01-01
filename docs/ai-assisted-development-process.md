# Can Established Software Engineering Practices Enable Reliable, Low-Cost AI-Assisted Development?

**Author:** Masaki Honda (Technical consultant)
**Initial public release:** 2027/01/01  
AI Coding Fixability Framework: Fixability × Semantic Transparency = Stable AI-Assisted Coding
https://mas-sdb.github.io/ai-coding-fixability/en/

There is growing discussion about rebuilding business processes from the ground up with AI as a foundational assumption.

After developing a conceptual model at the end of 2025 and validating it throughout 2026, I reached the following conclusion: in software development, it is more reasonable to preserve the development processes, traceability, and project management structures accumulated through established software engineering practices.

I also hypothesize that the information structures that enable human accountability and the information structures required for lightweight, low-cost AI models to work accurately overlap considerably.

There are likely many opinions on this topic, but I would like to summarize the themes I intend to explore in 2027.

## The Long-Term Organizational Impact of Rebuilding Processes Around AI

When evaluating AI adoption, organizations tend to focus on short-term productivity and cost savings, such as how many hours or how much money will be saved per year.

It may be easy to overlook whether the organization can maintain the ability to understand, make decisions about, and change business operations over the long term.

- Can operations continue if AI becomes unavailable?
- Can we evaluate behavior changes caused by model updates?
- Will people remain who can explain the AI-generated artifacts three, five, or ten years later?
- Are we eroding organizational capabilities and knowledge accumulated through long-term investment in people and organizations?

Unnecessary work should of course be improved, and AI adoption can create new capabilities and efficiencies.

However, these potential organizational impacts represent risks. Once they become visible, restoring those capabilities will not be a short-term effort.

For that reason, maintaining organizational capability after AI adoption should be treated from the outset as a business continuity requirement.

## The Core Design Problem

Can an organization stay within its annual AI budget while preserving quality assurance, traceability, and human accountability, and continue AI-assisted development over the long term?

This is a design problem that must satisfy the following constraints simultaneously.

- Accountability: Humans understand the basis for decisions and can take responsibility for the resulting artifacts.
- Quality: AI produces artifacts that satisfy functional and non-functional requirements.
- Economic viability: Required development and verification can be completed within the annual AI budget.
- Continuity: Developers and organizations preserve their ability to understand, decide, and change systems in the future.

For example:

- If AI Credits are saved by skipping reviews or verification, accountability and quality requirements cannot be met.
  - This excludes environments in which it is acceptable to release first and fix errors later.
- If every investigation, design, implementation, and correction uses an expensive model, the annual budget cannot remain sustainable.
  - We cannot assume that budgets can be ignored or that metered usage can be paid for without limit.
- Even if current development is successful, losing the ability to make future decisions means it cannot be considered a long-term success.
  - This is the issue of preserving organizational capability after AI adoption.

## What Established Software Engineering Already Solves

Before LLMs became commonplace, I was the final technical decision-maker for a large-scale, internationally distributed development organization.

The situation was as follows:

- Not every team member had the same knowledge or experience.
  - Languages and cultures differed, and implicit assumptions were not always communicated.
- We did not review every line of code with the same level of rigor.
  - It was understood that not every line could be reviewed, but technical responsibility still had to be accepted.
- Outsourced development involving different languages and cultures, and AI-assisted development, are structurally similar in that both involve instructions and acceptance when implicit assumptions cannot be shared.
  - The skills required from bridge engineers or managers in offshore development are increasingly required from developers using AI.

In that environment, I was responsible for defining and operating development processes, aligning team understanding, supporting junior engineers, defining and operating test plans, conducting reviews, responding to problems and deploying corrective actions, and maintaining accountability.

I was not able to know everything myself, but when a problem occurred, I was the person responsible for explaining what happened and accepting accountability.

That is why it was essential to ensure that past decisions and their rationale remained traceable, regardless of what happened.

We therefore established the following development processes and principles. They were not especially difficult concepts; in ordinary terms, they were standard development practices.

- Clearly define requirements, specifications, and designs, and hand them over to the assigned team.
- Record investigation results and decision rationale to prevent duplicate work and differences in interpretation.
- Review and confirm information and decisions at every stage.
  - Make the Enter/Exit Criteria for each stage explicit.
- Have assigned engineers, team leaders, and lead architects review deliverables within their respective areas of responsibility.
  - This allowed us to prioritize features with high cyclomatic complexity and code with low coverage for review.
- If a problem occurred, use the established traceability to return to the underlying cause and decision.

## What Changes and What Does Not When AI Becomes a Participant?

We initially tried to disregard the existing development process and consider how to rebuild development around AI.

When we distinguished what can change from what cannot, the following picture emerged.

- Requirements that cannot change
  - Quality
  - Accountability
  - Traceability
  - Organizational capability
- Activities that AI can change
  - Specification analysis
  - Design
  - Implementation
  - Testing
  - Information gathering, such as impact analysis
  - In short, primarily the work itself

We considered how to preserve requirements that cannot change while assigning work to AI.

In vibe coding, developers issue an implementation request and subsequently verify the behavior.

In that approach, a review must verify the consistency of requirements, specifications, design, implementation, and testing at once.

- The deliverable must be reviewed retrospectively even when it is unclear at what stage each decision was made.
- Would the review effort become excessive?
- Would smaller review units ultimately be more efficient?

AI may prioritize completing tasks and fill uncertain information with guesses.

- Can we distinguish whether AI referenced correct information or inferred an answer because information was missing?
- Would it reduce rework if that distinction could be made earlier?
  - It may also reduce AI usage costs.

## Requirements for an AI-Assisted Development Process

This way of thinking led to the following requirements for an AI-assisted development process.

- Timing of decision confirmation: Which decisions must humans confirm, and at what stage?
- Review effort: At what granularity can humans understand the rationale and accept the deliverable?
- Accountability: For which deliverable will which person accept responsibility based on which evidence?
- Propagation of errors: How far can an unverified assumption affect downstream artifacts?
- Independence of verification: Are AI-generated artifacts being judged correct based solely on AI's own interpretation?
- Economic viability: How much AI exploration and human review time is required for each approach?

We concluded that it would be reasonable to confirm decisions at the following points.

1. Confirm what to build.
2. Confirm what may be affected.
3. Confirm how to build it.
4. Confirm the implementation approach and verification method.
5. Verify and accept the result.

This is structurally close to the familiar stages of requirements definition, impact analysis, design, implementation planning, implementation, and verification.

It can also be applied to individual work items in Scrum.

The key point may be to make the implementation planning stage explicit, corresponding to the traditional detailed or internal design stage.

In other words, principles already proven in large-scale development should be applied to AI.

- Requirements definition: Are the requirements, specifications, and acceptance criteria acceptable?
- Impact analysis: Are the investigation scope and evidence reasonable?
- Design: Should this design approach be adopted?
- Implementation planning: Is it acceptable to implement within this scope and in this sequence?
- Implementation and unit testing: Has the approved implementation plan been realized correctly?
- Acceptance: Can the deliverables be approved with any remaining risks and issues?

If these requirements can be met, the process itself does not necessarily need to be changed.

However, human developers and AI have different characteristics, so each stage needs AI-specific optimization.

At the same time, I do not see a need to replace the structure of the development process itself.

Connecting information confirmed at one stage to subsequent stages narrows the AI's latitude for decision-making.

This provides two benefits.

- Humans can trace the evidence used to accept responsibility.
- AI does not need to investigate or infer the same information again in later stages.

A development process designed to establish accountability and traceability can therefore also reduce AI inference costs.

The methods used at each stage, the information provided to AI, the human review granularity, and tool integration can all be improved.

In other words, it is better to evaluate the reason why a stage is necessary separately from how that stage is performed.

For consulting, this could mean respecting a customer's existing development process while standardizing AI instructions and acceptance work.

## Supporting AI as a Development Participant

During earlier large-scale development work, I supported junior and new engineers while working to reduce wasted effort, duplicate work, and rework.

I do not mean to anthropomorphize AI, but it should receive similar support when assigned work.

The key is to adapt it to the information infrastructure available to AI and the cost of inference.

- Make accurate information available before allowing AI to guess.
  - Document project-specific correct answers in custom instructions.
  - Use compiler capabilities such as find_symbol.
  - Use accurate documentation references such as MS Learn MCP.
  - Use library-specific skills.
- Do not delegate large numbers of unresolved design decisions to AI; confirm decisions at each stage.
  - Carry the outputs of each stage into the next stage.
    - It is acceptable to ask AI to propose specifications from requirements, but carrying those proposals forward without confirmation is problematic.
  - Record target files and method names in design documents so AI does not have to investigate the impact repeatedly.
    - Reusing the result of one investigation reduces the number of inference attempts.
- Evaluate not only the correctness of the initial output but also whether errors can be verified and systematically corrected until the results meet the acceptance criteria.
  - Use compilers and static analysis tools to detect implementation errors.
  - Use tests, debuggers, and profilers to detect runtime errors.
- Do not discard existing quality assurance structures merely because AI is being introduced; change only the parts that need changing.
  - It is difficult to review a broad scope at once, so adjust the review granularity.

By reducing the areas where AI must rely on its own inference and giving it accurate information, we can structurally reduce the situations that require a frontier model.

This directly addresses the economic constraints of inference costs.

I expect developers' work to shift toward designing traceability and information infrastructure so that AI can complete work economically.

## A Project Manager's Perspective

The discussion so far has mainly been from a developer's perspective.

From a project manager's perspective, AI adoption can be considered in the following terms.

"When a contractor is likely to proceed without confirming missing information, how should we provide instructions, verification, and acceptance to obtain the intended result within budget?"

Existing development management practices can address this problem.

- Ambiguous instructions: Clarify requirements, constraints, and acceptance criteria.
- Implicit assumptions: Explicitly document project-specific correct answers.
- Independent decisions: Confirm decisions at each stage and limit the work scope.
- Uncertainty about the correctness of the result: Verify through automated checks, testing, and review.
- Frequent rework and higher cost: Detect problems early and reuse confirmed information.
- Unresolved problems: Escalate them to the existing risk and issue management process.

I do not intend to anthropomorphize AI, but this is also consistent with the communication planning done at project kickoff.

If AI is added to a development project as a new contractor, we need to design what information it receives, when and in what format, what artifacts it produces, and who verifies them.

When a new outsourcing partner or development team joins a project, it would be unreasonable to simply say, "They are highly capable, so we can leave everything to them."

- Roles and scope: Which work will be delegated, and which decisions will not be delegated?
- Deliverables: What should be submitted, and at what granularity?
- Verification and approval: Who will accept the result, and at what point?
- Problem handling: What evidence should be used for diagnosis, and to which risk or issue process should the problem be escalated?
- Information handoff: How should confirmed decisions be passed to the next stage or team member?

Humans can fill in missing context through conversation and experience, but AI requires us to design explicitly.

- Which information can AI actually access?
- Which information is AI inferring?

AI-specific information access and verification conditions can be incorporated into existing communication management, issue management, change management, quality management, and approval processes.

In other words, adopting AI does not require rebuilding project management itself.
