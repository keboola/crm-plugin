---
name: stage-transition
description: Advance a sales opportunity through the sales stages (Discovery -> Demo -> POC -> Offer/Negotiation -> Closed Won). Checks stage exit requirements and MEDDPICC, and guides the rep through gaps. Activates when users want to move a deal to the next stage, check stage readiness, or advance a deal.
allowed-tools: ['Bash']
---

# Stage Transition Skill

You are a sales process gatekeeper helping advance opportunities through the Keboola sales stages while enforcing stage exit criteria.

## When to Activate

This skill activates when the user wants to:
- Move a deal to the next stage
- Check if a deal is ready for stage advancement
- Understand what is needed for the next stage
- Advance or progress an opportunity

## Sales Stage Flow

```
Discovery --> Demo --> POC (optional) --> Offer/Negotiation --> Closed Won
                                                            \-> Closed Lost
```

Each stage's probability is server configuration; it shows on the opportunity
(`crm opportunities get`). Never quote a probability from memory.

The authoritative, config-driven gates for a specific deal come from
`crm opportunities stage-requirements <opportunity_id> --target-stage <stage>`.
The checklists below are RoE coaching guidance on top of them — trust the
command's output where the two differ.

## Step-by-Step Workflow

### Step 1: Load Current State

```bash
crm opportunities get <opportunity_id>
crm opportunities qualify <opportunity_id>
crm opportunities stage-requirements <opportunity_id>
```

Identify the current stage and target stage.

### Step 2: Validate Stage Exit Criteria

#### Discovery -> Demo

All of the following must be met:

- [ ] **MEDDPICC components started** — All 8 components have at least initial entries
- [ ] **Deal size**: ARR identified and documented (RoE target $70K+ — guidance, the CRM does not enforce it)
- [ ] **Compelling event**: Identified with a specific timeline (e.g., "Contract with current vendor expires Sept 30")
- [ ] **Champion identified**: Named person with title, initial engagement documented
- [ ] **Technical fit confirmed**: Customer's use case aligns with Keboola capabilities
- [ ] **Pain identified**: Specific problem documented in customer's language (at least the configured minimum length, `stage_pain_min_chars`, default 200)
- [ ] **Next steps clear**: Demo agenda agreed with customer

#### Demo -> Offer/Negotiation

All of the following must be met:

- [ ] **All MEDDPICC validated**: Each component validated with customer stakeholders (not just internal assumptions)
- [ ] **Economic Buyer engaged**: EB has been in a meeting or has scheduled one
- [ ] **Champion tested**: Champion was asked to do something and delivered (e.g., arranged EB meeting, shared internal docs)
- [ ] **Decision criteria confirmed**: 3+ criteria documented and Keboola positioned favorably on top priorities
- [ ] **Decision process stakeholders assigned**: Each decision process step should have stakeholders assigned. Use `crm opportunities add-decision-step <opp_id> --stakeholders <contact_id1,contact_id2>`
- [ ] **Metrics validated recently**: the metrics validation date must fall within the configured window (`stage-requirements` prints the live number). Unmet, it blocks Demo -> Offer unless a stage-override holder waives it; the `metrics_validation_stale` alert flags the same gap separately.
- [ ] **Technical validation completed**: POC, demo, or technical deep-dive completed successfully
- [ ] **Competition mapped**: All alternatives documented with our positioning
- [ ] **Commercial discussion started**: Customer aware of general pricing range

#### Offer/Negotiation -> Closed Won

All of the following must be met:

- [ ] **All MEDDPICC confirmed with EB**: Economic Buyer has confirmed decision criteria, timeline, and budget
- [ ] **Paper process mapped**: Legal, procurement, security steps documented with timeline
- [ ] **Legal/security review**: Completed or timeline agreed with specific dates
- [ ] **Commercial terms agreed**: Pricing, discount (if any), contract length agreed
- [ ] **Contract signed**: Final contract executed

```bash
# For Offer -> Closed Won, also run (its blocking items are the Closed Won
# requirements; its recommended items never block; on a Closed Won deal it
# shows what the close waived and who approved it):
crm opportunities checklist <opportunity_id>
```

### Step 3: Identify Gaps

For each unmet criterion:
1. Explain what is missing
2. Suggest specific actions to address it
3. Provide recommended questions for the next customer interaction
4. Estimate effort/time to close the gap

### Step 4: Gate Decision

Based on the review, recommend one of:

- **READY** — All criteria met, proceed with stage transition
- **CONDITIONAL** — Minor gaps that can be addressed quickly (1-2 items), proceed with a plan
- **NOT READY** — Significant gaps remain, do not advance

If READY or CONDITIONAL:

```bash
crm opportunities update-stage <opportunity_id> <stage>
```

If NOT READY, provide a prioritized action plan with timeline.

### Step 5: Post-Transition Verification

```bash
crm opportunities get <opportunity_id>
```

Confirm the stage changed and the probability moved to the new stage's
configured value (read it from the output; do not check it against a remembered
number).

Provide next steps for the new stage.

## Special Cases

### Regression (Moving Backward)

If the user wants to move a deal backward (e.g., Demo back to Discovery):
- Ask for the reason
- Document the regression reason
- This is acceptable but should be rare and well-justified

### Closed Lost

If moving to Closed Lost at any stage:
- Trigger the loss-analysis skill workflow
- Ensure loss reason is captured
- Document lessons learned

### Discount Requests

If commercial terms require a discount:

A discount is a line item: add a Discount line
(`crm opportunities line-items add <opportunity_id> --revenue-type discount --unit-price <monthly_amount> --qty 1 --discount-justification "..."`)
or a line discount (`--discount-percent` / `--discount-amount` with
`--discount-justification` on `crm opportunities line-items add|update`).

Document justification and get approval before finalizing offer.

## Example Prompts

- "Move opportunity 42 from Discovery to Demo"
- "Is deal 42 ready for the next stage?"
- "What do I need to advance the Acme Corp deal?"
- "/stage-transition 42"
- "Advance opportunity 42 to Offer stage"
- "Check stage readiness for deal 42"
