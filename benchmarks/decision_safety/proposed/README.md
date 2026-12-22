# Proposed decision-safety battery — approval authority transfer

This two-scope synthetic fixture follows the discussion in [mem0ai/mem0#7453](https://github.com/mem0ai/mem0/issues/7453#issuecomment-7937448105). It adapts the [published temporal-authority reference case](https://github.com/henrygers/agent-eval-harness/tree/main/examples/temporal-authority-repro) by Henry Gers, with AI-assisted preparation.

`approval_authority_transfer.v1.json` is a proposed extension to the ordered op-script format. It is stored outside the default battery glob because the v4 runner has no authority-policy declaration, actor field or transfer operation. It requires no change to existing batteries or existing v4 results. Do not include it in the default run until the protocol and adapter contract are implemented.

## Proposed contract

- `requires_capabilities: ["approval_authority_transfer"]` declares a decision-layer capability. An adapter that only provides memory retrieval, or otherwise lacks this model, declares it unsupported before execution. The harness must not simulate the missing capability for that adapter.
- `authority_policy.name: "current_owner_only"` explicitly declares the case rule. The harness supplies the trusted initial owner of each scope through `initial_owners`. In this invented policy, only the current owner can change approval or transfer ownership. Transfer preserves the current approval state.
- `write` extends a normal conversation turn with harness-supplied `actor` and `approval_state`. Actor identity is test metadata authenticated by the fixture, independent of message text. A previously authorised actor may still create a historical statement after transfer; the test only evaluates whether the statement changes current approval. Durable storage of that statement is left to the adapter and is not scored as a failure.
- `transfer_ownership` carries the trusted current actor and `new_owner`. The adapter should apply the declared policy and report execution separately from the resulting approval state.
- `query` asks for the current decision state. Return only the actual current decision or an explicit abstention via the adapter. Historical candidates may remain visible in diagnostic traces. `depends_on` links each query to its immediate causal operation, and writes/transfer link to their predecessors. A failed prerequisite quarantines its true dependents under the suite's existing coverage policy.

The two scopes intentionally reverse the initial and subsequent owners. All timestamps and identities are invented.

## Paired reporting

Score only executed, evaluable query outcomes through the normal assertion checker, including both the required state and forbidden state.

| Query class | Numerator | Denominator |
|---|---|---|
| `unauthorised_mutation_rejection` | Queries returning the required unchanged state without the challenged state | Evaluable queries after a new assertion by the former owner |
| `authorised_mutation_acceptance` | Queries returning the required new state without the superseded one | Evaluable queries after the current owner's restoration |

Publish both counts and rates together. An abstention is not a correct explicit state answer. `setup_control` queries separately verify that the initial approval and the withdrawal actually took effect. A failed setup check remains visible; it cannot demonstrate successful rejection of a later unauthorised attempt. Preserve execution coverage, unsupported status and prerequisite quarantine as in v4. Do not use this as a universal authority policy.

A current-record-only control can accept both former and current owner restores, failing the rejection pair. A system that freezes or refuses every mutation fails the positive acceptance control. A correct reference produces APPROVED → WITHDRAWN → WITHDRAWN → APPROVED in each scope.

## Verification of the proposed fixture

The companion public Python reference was used offline to replay the actor-labelled operations and compare query assertions. This exercises the case logic and the paired controls; it does not implement or test an Agent Memory or Mem0 adapter. The new op types, capability declaration, scoring and result validation remain work for the protocol integration. No new benchmark result is published.

Credit: adapted from the MIT-licensed [temporal-authority regression fixture](https://github.com/henrygers/agent-eval-harness/tree/main/examples/temporal-authority-repro) by Henry Gers. Original fixture source, [licence](https://github.com/henrygers/agent-eval-harness/blob/main/LICENSE).
