# Calls and spawns

> **Status: preliminary semantic research.** This document owns named-process invocation and the creation of process Execution aggregates. It records intended OrgLang behavior separately from publication rules and implementation observations.

**Scope and document boundaries**

- This document owns `ExternalCall`, `InternalCall`, their Communication-transfer and lifecycle contracts, and the generic semantics of creating a process Execution aggregate and its Evaluation.
- [Processes and session types](../about-processes-and-session-types/README.md) owns process declarations and definitions, process expressions, session types, process-Communication protocols, and implementation evidence from the process AST/type-checker/executor.
- [Pools and transaction types](../about-pools-and-transaction-types/README.md) owns pool selection and servicing agreements, transaction types, and the `spawn` admissibility condition and its place in the transaction type.
- [Executions and communications](../about-executions-and-communications/README.md) owns the abstract execution, identifier, Communication, endpoint, and placeholder mechanisms used by these operations.

**Shared terminology:** see the [OrgLang glossary](../GLOSSARY.md).

## 1. Intended semantics of named-process calls

The following contract is the canonical statement of intended language-level behavior. Process declaration and definition interfaces are described in [Processes and session types, Section 4](../about-processes-and-session-types/README.md#4-process-declarations-and-definitions). The shared distinction between static obligations, runtime preconditions, and transition invariants is also defined there.

**This is the canonical statement of the intended language-level behavior.** Implementation field names are not OrgLang keywords; their correspondence to language-level roles is documented in Section 9.

#### Contract summary: creation, Communication endpoints, responsibilities, and commit

The rules below are the **working OrgLang contract adopted for this research draft**, independent of any current implementation. The detailed preconditions and commit-boundary rules follow in the operation-specific sections. This summary makes the shared model and the distinction between the two call forms explicit.

A call is not merely a jump to a named body. It resolves a process definition and, on success, creates a fresh **Execution** aggregate with a fresh root identity and its single **Evaluation**. It also establishes which existing Communication identities are bound in the target Evaluation. A Communication's identity and **type continuation** are preserved when its endpoint binding is transferred. The transferred relation depends on the endpoint role: an ExternalCall may transfer a client usage right, while an InternalCall transfers both client usage rights and provider channel-servicing responsibilities represented in the complete Communication environment. The atomicity guarantees specified for these call transitions govern those direct handoffs; they do not prescribe the interval between releasing a Communication binding and establishing a new binding when a Communication is sent as a value over another Communication.

| Property | `ExternalCall` | `InternalCall` |
|---|---|---|
| New Execution | Creates a fresh Execution aggregate with a fresh root identity and a single Evaluation for the named process. | Creates a fresh Execution aggregate with a fresh root identity and a single Evaluation for the named process. |
| Provider Communication of target | Allocates a new, fresh process-level Communication, which is the target's provider Communication. | Reuses the invoking execution's existing provider Communication `X`. |
| Target client Communications | Reuses supplied existing Communications in declaration order. | Reuses supplied existing Communications `Ys` in declaration order. |
| Source execution after success | Remains live; its continuation becomes eligible after it receives the new provider Communication. | Terminates semantically; there is no language-level continuation for the old execution. |
| Pool association | Selects a suitable pool agreement for the named process. | Uses the invoking Execution aggregate's pool; no pool selection occurs. |
| Commit point | Delivery of the new provider Communication to the caller. Before delivery, no target servicing or call-associated interaction or effect is allowed. | The single atomic transition at which the complete post-state becomes observable. |
| Pre-commit precondition failure | No partial Execution aggregate or Communication transfer is observable. If the search-and-negotiation procedure times out or exhausts all candidate pools before a suitable existing agreement is found or a new agreement is successfully reached, no Execution aggregate or provider Communication is created; the supplied client Communications remain with the caller unchanged. | No partial transfer; the invoking Execution aggregate and its Evaluation bindings remain unchanged and no new live Execution aggregate is exposed. |
| Cancellation after commit | The search-and-negotiation timeout cannot cancel the call after a suitable existing agreement is found or a new agreement is successfully reached; post-delivery failure/recovery is outside this contract. | No cancellation that restores the old Execution's Communication environment; runtime failure during/after commit is outside this contract. |

**Shared invariants on successful calls**

1. **Fresh aggregate-root identity:** every new Execution aggregate has a root identifier that has never been allocated before; Execution aggregate root identifiers are never reused.
2. **Positional binding:** formal client-Communication placeholders of the target are bound to the supplied Communications in declaration order. The target provider placeholder is bound as described for the relevant call form.
3. **Linearity and no aliasing:** distinct formal Communication parameters map to distinct Communication identities. For `InternalCall`, `X` and `Ys` together account for the invoking Execution's complete Communication environment.
4. **Communication preservation:** transferred Communications keep their identities and type continuations; a call does not silently reset, replace, or advance a type continuation.
5. **No partial visible transition:** observers see the pre-state or the specified committed post-state, not partially transferred endpoint bindings, client usage rights, or provider channel-servicing responsibilities.
6. **Implementation independence:** these are intended language-level rules, not a claim that any existing implementation attempt completes them.

**Out of scope:** error reporting or propagation, recovery or retries after commit, and crash consistency.

The remaining uncertainty concerns two areas:

- **Intended but underspecified:** the broad behavior is stated here, but its precise rule, conditions, or edge cases still need to be written down and checked.
- **Design question:** the available evidence does not settle which behavior or mechanism OrgLang should choose. Resolving it requires an explicit design decision.

The operation-specific sections below provide the complete contracts for `ExternalCall` and `InternalCall`, including their distinct provider-Communication behavior, commit points, and pre-commit failure guarantees. The table and shared invariants above are the concise cross-operation summary; avoid restating them here.

#### `ExternalCall`

**Before:** the caller is executing an `ExternalCall` expression, with its current Communication environment and a continuation `ContExpr` (the implementation field for the expression the caller should continue with).

**Agreed project contract:** This section records the intended OrgLang contract agreed for this research. Correspondence with a published language specification and conformance with the current implementation are tracked separately.

**Static obligations and runtime preconditions:**

- At the admission boundary, the callee definition must be resolvable in the program version being checked.
- Each supplied client Communication must match the type and position of the callee's corresponding client placeholder.
- Distinct formal client parameters must map to pairwise distinct existing Communication identities.
- The caller's designated placeholder for the new provider Communication must have a type compatible with the target process's provider session type, accounting for the caller's client role.
- At execution time, the operation must be able to create a fresh Execution aggregate whose root identifier has never previously been allocated, and allocate a provider-Communication identity that is fresh and distinct from all existing Communications, including the supplied client Communications.

**Static validation:** The shared rule in [Processes and session types, Section 4](../about-processes-and-session-types/README.md#4-process-declarations-and-definitions) applies. A Communication/type mismatch, repeated Communication identity, or invalid positional mapping is a static error when decidable from the program version and its Communication-identity information at admission. Runtime allocation and freshness are runtime requirements, not static checks. The implementation's conformance remains unverified.

**Intended transition:**

1. Resolve the named callee process and map each formal client-Communication parameter to the corresponding existing Communication supplied by the call, in declaration order.
2. Ensure the static obligations listed above have been checked at the admission boundary, including strict session-type equality at both the target's client parameters and the caller's client-role placeholder for the new provider Communication, under the applicable provider/client role convention. Session-type subtyping is out of scope for now. Check runtime preconditions when the relevant execution state and resources are available; they are not static validation.
3. Before creating the execution, search for a previously established agreement suitable for the named process. If none is found, proceed to negotiation with a candidate pool according to the applicable transaction type. The criterion for finding an existing agreement, first-match selection, traversal order, escalation to manual negotiation, and the shared search-and-negotiation timeout are specified as the process–pool boundary contract in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement).
4. Once a suitable existing agreement has been found or a new agreement has been successfully negotiated with a selected pool, create a fresh Execution aggregate with a fresh root identity and its single Evaluation, initializing that Evaluation's runtime state, together with a fresh process-level Communication, which is the target's provider Communication, and associate the Execution aggregate with that pool. Bind the new Evaluation's client placeholders to the supplied Communication identities and its provider placeholder to the fresh provider Communication; designate that same fresh Communication for delivery to the caller. The successful agreement establishes the terms of the selected pool's process-servicing responsibility for the new execution; the engine associates the new Execution aggregate with that pool. This pool-level responsibility is distinct from the new Evaluation's provider channel-servicing responsibility for the fresh provider Communication. The shared search-and-negotiation timeout and its boundary are specified in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement). Until delivery, the supplied Communications are held for the target and their type continuations remain unchanged, and the target cannot service the call or perform interactions or external effects on its behalf. The engine atomically establishes the endpoint relations and bindings for all Communications involved in the call: the new Evaluation's provider channel-servicing responsibility for the fresh provider Communication and the client usage right in the caller, together with the client-side bindings for supplied Communications in the new Evaluation. This is one indivisible operation; partial delivery is impossible. Delivery is the commit point and is required for successful completion of the call.

**After (intended):** the supplied client-Communication identities and type continuations are preserved, and the client usage rights transfer to the new Execution; the caller's continuation relinquishes those rights. The caller may retain Communications not supplied to the call. Its continuation becomes eligible when it receives the fresh provider Communication through the designated placeholder, and then uses that Communication's client endpoint according to its session type. The call produces no separate result value; the fresh provider Communication is the only call-specific value delivered to the caller. The fresh provider Communication is distinct from all supplied Communications. General linearity and process-completion constraints from Section 2 still apply.

**Lifecycle and implementation status:** initiation, execution creation, atomic Communication delivery, and servicing are distinct events. **Agreed project decisions:** in one indivisible operation, the engine establishes the fresh Communication's provider channel-servicing responsibility in the new Execution and transfers its client usage right to the caller, together with the corresponding endpoint bindings. Separately, the selected pool bears process-servicing responsibility for the new Execution under the successful agreement and its association with that pool. This atomic delivery is the commit point and completes the call. Once delivery occurs, both sides may proceed: the selected pool may begin servicing immediately, and the caller's continuation may use the fresh provider Communication—including sending its first interaction before the pool takes its first action. The two sides may execute in either order or interleave, subject to session-type and linearity constraints. The call's only call-specific outcome is delivery of the fresh provider Communication; it has no separate result value. The pre-delivery phase preserves the supplied Communications' identities and type continuations and permits no call-associated interaction or external effect; actions that cannot be fully undone are excluded from this phase. The search-and-negotiation timeout boundary is specified in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement).

**Failure before commitment:** Delivery of the fresh provider Communication to the caller remains the `ExternalCall` commit point. If the search-and-negotiation procedure times out or exhausts all candidate pools before a suitable existing agreement is found or a new agreement is successfully reached, no servicing pool is selected, neither an Execution aggregate nor a provider Communication is created, and the supplied client Communications remain with the caller with their original identities and type continuations. This failure occurs before Execution aggregate creation. Failure reporting and recovery remain unspecified. The timeout boundary and post-discovery behavior are specified in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement). This is the intended language-level contract; implementation conformance remains unverified.

The pre-commit failure and delivery contract preserves these invariants:

- **Communication-state integrity:** if the search-and-negotiation procedure times out or exhausts all candidate pools before finding or establishing a suitable agreement, supplied Communication identities and type continuations remain unchanged with the caller.
- **Continuation eligibility:** the caller's continuation becomes eligible upon receipt of the fresh provider Communication, as specified by the successful-call contract.
- **Commit boundary:** delivery is the commit point. The search-and-negotiation timeout cannot cancel a call after a suitable existing agreement has been found or a new agreement has been successfully reached, even if delivery is delayed.

General process/pool failure handling, recovery after a servicing execution fails, restart guarantees, and retry policy are outside the scope of this ExternalCall contract. The agreed contract excludes failure after successful atomic Communication delivery; behavior of external infrastructure outside this agreed contract is not specified here.

**Timeout configuration and scope:** The search-and-negotiation timeout applies to `ExternalCall`; its boundary and unresolved configuration questions are documented in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement). The timeout policy does not guarantee eventual success or completion within a bounded time.

The inspected executor has no `ExternalCall` branch. The exact AST/runtime mapping among `CommChnlPH`, `ValChnlPHs`, and `NewChnlPH` remains open; see [Processes and session types, Part III](../about-processes-and-session-types/README.md#part-iii-implementation-evidence-and-open-questions). This is an implementation-mapping question, not an unresolved choice about the intended positional Communication contract.

#### `InternalCall`

**Before:** the invoking process provides a service on an existing Communication (AST field `X`). The target process also receives a list of Communications it will use as a client (AST field `Ys`). The terms *provider Communication* and *client Communications* describe the Communication roles relative to the process being discussed. Both are process-level Communications; the provider/client labels describe their endpoint roles relative to the process. The role descriptions are explanatory labels. Runtime field resolution is documented separately in the implementation analysis.

**Static obligations and runtime preconditions:**

- At the admission boundary, the target definition must be resolvable in the program version being checked.
- The supplied Communications must match the types and positions of the target's corresponding placeholders.
- The supplied Communication identities must be pairwise distinct, including no overlap between `X` and `Ys`.
- `X` and `Ys` must account for **all Communication identities bound in the Evaluation of the invoking Execution aggregate `P`**. After a successful call, no Communication binding may remain attached to `P`.
- The binding environment of `P` follows the model-wide no-alias invariant: distinct bindings refer to distinct Communication identities. This is not an `InternalCall`-specific condition.
**Static validation:** The shared rule in [Processes and session types, Section 4](../about-processes-and-session-types/README.md#4-process-declarations-and-definitions) applies. A Communication/type mismatch, positional or arity mismatch, or repeated supplied Communication identity (including overlap between `X` and `Ys`) is a static error when decidable at admission. The model-wide no-alias invariant applies here; it is not an additional `InternalCall` precondition. Set equality alone is not sufficient to establish that every binding in the environment has been transferred. The implementation's conformance remains unverified.

**Agreed Communication-transfer and lifecycle decision:** On a successful transition, create a fresh Execution aggregate `Q` with a fresh root identity and its single Evaluation, at the start of the target definition, bind its provider placeholder to `X` and its client placeholders to `Ys` in declaration order, and record negative bindings for those Communications in `P`. The provider Communication `X` retains its identity; this handoff does not create a replacement Communication. The provider-side binding transfers the provider channel-servicing responsibility; each client-side binding transfers the corresponding client usage right. Because `X` and `Ys` account for the complete Communication environment of the Evaluation within `P`, the old Execution aggregate semantically terminates without a language-level continuation. The precise atomicity, freshness, failure, and preservation invariants are consolidated below. This is the intended OrgLang behavior for this research document; conformance with the publication and current implementation is tracked separately.

**Commit and pool association:** The atomic transition is `InternalCall`'s commit point: once its complete post-state is observable, `P` has terminated and the transferred provider and client endpoint bindings are positively recorded in the target Evaluation. `Q` uses the same pool as `P`; no pool selection occurs. The pool-level process-servicing responsibility therefore remains with that same pool across the handoff; it is not transferred by the provider-side Communication binding. Unlike `ExternalCall`, `InternalCall` has no timeout-driven cancellation phase or post-commit restoration of `P`'s environment. A failed precondition leaves the pre-state intact; runtime failure during or after commit remains outside this decision.

**Mini-example (schematic, not OrgLang syntax):** suppose process `Old` has provider placeholder `x` bound to Communication `c`, and client placeholder `y` bound to Communication `d`. `Old` performs `InternalCall` to process `New`, passing `c` as `X` and `d` in `Ys`. The transition unbinds both placeholders in `Old` and binds `New`'s corresponding placeholders to `c` and `d`; the Communication identities are preserved.

The atomicity and failure contract is stated precisely below. Pool association and selection are specified separately in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement): `ExternalCall` selects a pool, while `InternalCall` uses the invoking execution's existing pool and does not select another one. Implementation questions are collected in [Processes and session types, Section 14](../about-processes-and-session-types/README.md#14-open-questions-and-next-tests).

**Atomicity boundary and failure behavior (intended contract):**

Treat the transition as a single state transition from a pre-state to a post-state, not as a sequence of externally observable mutations. Let the pre-state contain the live Execution aggregate `P`, its Evaluation and Communication entities, including their active Bindings, and the target definition. A successful transition produces a fresh `Q` whose provider placeholder is bound to `X` and whose client placeholders are bound to `Ys` in declaration order; `P` is no longer live and has negative bindings for the transferred Communications. Every transferred Communication retains its identity and type continuation. No other Evaluation's bindings, client usage rights, provider channel-servicing responsibilities, pool process-servicing responsibilities, or Communication entities' state change as a side effect of the transition.

The atomicity guarantee is about semantic observability, not a requirement that the implementation use a particular lock, transaction, or storage primitive. An implementation may perform internal preparation before committing the transition, provided that preparation is not observable as a live execution or as changed endpoint bindings, client usage rights, or provider channel-servicing responsibilities. The commit point is the single point at which the complete post-state becomes observable.

If a precondition fails before the transition commits—for example, the target cannot be resolved, the Communication arity or positional mapping is invalid, Communication identities are duplicated, or a type obligation fails—the operation does not partially transfer endpoint roles: `P` remains live with its original bindings and no new live `Q` is exposed. Error reporting and recovery after failures that occur during runtime execution are not yet specified; this contract must not be read as claiming crash consistency or rollback across process or machine failure.

**Required invariants (intended contract):**

- **Freshness:** `Q`'s Execution aggregate root identifier has never been allocated to any Execution aggregate in the execution history, including terminated aggregates. Execution aggregate root identifiers are never reused.
- **Total transfer:** the invoking environment is injective, and the set of Communication identities referenced by `P`'s bindings is exactly the set supplied by `X` and `Ys`; after commit, `P` has negative bindings for all transferred Communications.
- **Exact rebinding:** each target placeholder is bound to the corresponding supplied Communication identity, with `X` mapped to the provider placeholder and `Ys[i]` mapped to the i-th client placeholder.
- **Identity and type-continuation preservation:** transfer changes the Evaluation holding the relevant endpoint binding and its associated right or responsibility, not Communication identity or type continuation.
- **Binding transfer:** after commit, none of the transferred bindings remain attached to `P`; each transferred identity is bound to exactly its designated placeholder in `Q`. This does not remove the peer participant's complementary binding or alter its corresponding client usage right or provider channel-servicing responsibility.
- **All-or-nothing visibility:** observers see either the complete pre-state or the complete post-state, never a partial combination.

**Focused conformance tests to add:** The following are test obligations for the implementation, not claims that current tests already pass.

1. **Complete transfer:** use a target with one provider placeholder and multiple client placeholders; assert the target receives the exact Communication identities in declaration order and the old execution is no longer live.
2. **Type-continuation preservation:** give each supplied Communication a non-initial type continuation; assert the transition does not reset, advance, or replace that state.
3. **Fresh identity and non-reuse:** assert `Q` receives an identity never previously allocated, including identities of terminated executions; repeat transitions after termination to verify that no identity is reused.
4. **Duplicate identity rejection:** supply the same Communication identity twice, including the `X`/`Ys` overlap case; assert rejection leaves the pre-state unchanged.
5. **Missing or extra Communications:** mismatch the target's client-placeholder count; assert no partial binding and no live target Execution aggregate.
6. **Atomic observation:** pause or instrument execution around the implementation's commit boundary; assert no observer can see `Q` with a subset of bindings or see both `P` and `Q` live with partially transferred endpoint roles.
7. **Failure before commit:** force target resolution or validation to fail; assert `P` retains all original bindings and no partially initialized `Q` is observable.
8. **Unrelated-state isolation:** keep a separate Execution aggregate and Communication active; assert its bindings and type continuation are unchanged by the transition.

These tests should exercise the adapter, type checker, executor, and persistence/scheduling path together where those layers participate. A unit test of the AST constructor alone is insufficient evidence of conformance.
**Implementation status:** the inspected dispatcher has no `InternalCall` execution branch; execution and type-checking are unverified. See Section 14 for the unresolved lifecycle and representation questions.

#### Boundary with pool semantics

Process invocation and execution creation are distinct from the pool mechanism that services a process execution. The process execution, in turn, services its own provider Communication. Calls describe named-process and process-Communication effects, while the pool's `Up … Down` transaction type describes interaction through the pool's public Communication. The pool's public Communication belongs to the pool. Pool association, selection, and eligibility are pool-level concerns documented in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement) and [Section 5](../about-pools-and-transaction-types/README.md#5-the-pools-public-transaction-channel). The discovery of an existing agreement and negotiation of a new one are described in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement); the detailed negotiation rules, reservation semantics, failure behavior when no eligible pool exists, and resource provisioning remain underspecified.

#### Abstract `ExternalCall` state at the process–pool boundary

This representation-independent view makes the state boundaries of `ExternalCall` explicit. It complements, and does not replace, the canonical call, endpoint-role, and delivery contract above or the pool-selection and negotiation rules in [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement).

| Phase | State represented | Observable boundary |
|---|---|---|
| Admission | The caller's live Execution aggregate and its Evaluation's Communication bindings; the resolved target process and validated client-Communication mapping. | Admission creates neither a target Execution aggregate nor a fresh provider Communication. A failed admission leaves the caller's bindings unchanged. |
| Agreement search | The target process name and the logical transaction Communications eligible for discovery. | Search reads only the latest committed allocation state for each logical transaction Communication. It does not mutate that state or create an Execution aggregate or provider Communication. |
| Candidate negotiation | The candidate pool and the active private attempt for its logical transaction Communication, including its uncommitted allocation state. | The previously committed allocation state of the logical transaction Communication remains the search basis. The active attempt is not an established agreement before matched `Down`. Its initialization, commit, cancellation, and rollback rules are owned by [Pools and transaction types, Section 2.1](../about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement). |
| Agreement ready | A suitable existing committed agreement, or a newly committed agreement after matched `Down`, and the selected servicing pool. | The search-and-negotiation timeout no longer governs the call. Execution preparation and delivery follow; the call has not yet committed by delivery. |
| Delivery committed | The fresh Execution aggregate and its Evaluation, the fresh provider Communication, the selected pool association, and the transferred Communication bindings. | One indivisible commit establishes the Evaluation's provider-side binding to the fresh provider Communication, its client-side bindings to the supplied Communications, and the caller's client-side binding to the fresh provider Communication. The Execution aggregate is associated with the selected pool under the agreement. The pool's process-servicing responsibility is separate from these Communication bindings. Partial delivery is not observable. |
| Servicing | The live execution associated with the selected pool and the provider Communication received by the caller. | The caller's continuation may use the fresh provider Communication while the selected pool services the associated Execution; these activities may proceed in either order or interleave, subject to Communication protocols and linearity. |

The transitions preserve these boundaries:

1. **Admission → search:** resolve the target and validate the supplied Communication mapping. Failure leaves the caller's existing bindings unchanged.
2. **Search → agreement ready:** select a suitable committed agreement if one is found. Search alone does not create an Execution aggregate or provider Communication.
3. **Search → candidate negotiation:** if no suitable committed agreement is found, try candidate pools under the single timeout. A matched `Up` starts a fresh private attempt initialized from that candidate pool's `Q⁰`; it does not copy the previous committed allocation state. The previously committed allocation state remains current for search until matched `Down` commits the new value to the logical transaction Communication.
4. **Candidate negotiation → agreement ready:** only matched `Down` commits the prepared allocation state and makes the negotiated agreement current. Cancellation, candidate exhaustion, or timeout before this point ends the attempt/call without creating either the target Execution aggregate or a fresh provider Communication. Supplied client Communications remain with the caller.
5. **Agreement ready → delivery committed:** prepare the fresh Execution aggregate and its Evaluation, together with the fresh provider Communication, then atomically establish the Evaluation's provider-side binding to that Communication and its client-side bindings to the supplied Communications, the caller's client-side binding to the fresh provider Communication, and the Execution aggregate's association with the selected pool under the agreement. The pool's process-servicing responsibility is governed by that agreement and is not represented by a Communication binding. Delivery, not agreement readiness or execution preparation, commits the call.
6. **Delivery committed → servicing:** the caller may use the fresh provider Communication, while the selected pool may service the associated Execution; either side may take its first action without waiting for the other.

**Required state separation:** the active uncommitted negotiation attempt, the latest committed agreement, the prepared-but-not-delivered execution, and the delivered live execution are distinct states. An active attempt cannot be used as an established agreement; a prepared execution is not yet a successfully delivered call.

**Conformance scenarios:** implementation tests should inspect observable state at each boundary, not merely whether an operation returned successfully.

- If a suitable committed agreement already exists, search selects it without changing its allocation state or creating a negotiation attempt, execution, or provider Communication.
- If `Coop` or `Isol` changes an active candidate's uncommitted state, that state remains invisible to agreement search until matched `Down`. Before that match, cancellation discards the attempt and preserves the preceding committed agreement.
- Matching provider `detach` with client `release` at `Down` commits the prepared allocation state to the existing logical transaction Communication. No physical Channel becomes the persistent carrier of that state.
- If no suitable agreement is found and negotiation is canceled, candidates are exhausted, or the shared timeout expires before agreement readiness, neither the target Execution aggregate nor a fresh provider Communication is created; the caller retains the supplied client-Communication identities and type continuations.
- Delivery exposes the fresh provider Communication and corresponding pool/Evaluation bindings as one atomic transition. After delivery, either side may perform its first interaction first.

**Deliberately unresolved interval:** the contract does not yet determine recovery if the engine fails after an agreement becomes ready but before delivery commits. The implementation may later choose discard, retry, or recovery semantics; this model does not assert one of those outcomes as language conformance.

## 2. Process spawning and the pool transaction type

The word **spawn** appears in the pool transaction-type model and in several implementation representations. These must not be conflated with the two named-process call forms.

**Pool-level contract:** the transaction-type constructor for `spawn` admits spawning process `q` on logical transaction Communication `c` only when the current allocation function satisfies `Q(q) > 0`. The operation does not itself change `Q`; its continuation retains the stated allocation state. The grammar, state-indexed rule, and typing condition are owned by [Pools and transaction types, Formal grammar and state-indexed rules](../about-pools-and-transaction-types/README.md#formal-grammar-and-state-indexed-rules).

**Boundary with execution creation:** this condition establishes when the pool transaction type permits the spawn request. It does not, by itself, specify the complete runtime procedure for allocating an Execution aggregate and its Evaluation, initializing the Evaluation state, binding its Communication environment, attaching a process body, or making the resulting state observable. Those generic creation mechanics belong to this document and must be specified without duplicating the pool's eligibility rule.

**Current semantic status:** the generic runtime transition for pool-level `spawn` remains open. The available material distinguishes:
- the pool transaction-type constructor, whose admissibility condition is specified by `Q(q) > 0`;
- the process-expression AST constructor `SpawnSpec`, which is an unfinished implementation attempt and is not an established user-facing call form;
- the pool API operation `Spawn`, which creates an execution record but does not by itself establish the complete process-body and Communication-wiring transition;
- the separate `proto/rast2` prototype reduction, which is not evidence of current OrgLang runtime behavior.

No equivalence among these representations is assumed. The process AST, adapter, type-checker, and executor findings are documented in [Processes and session types, Part III](../about-processes-and-session-types/README.md#part-iii-implementation-evidence-and-open-questions). The pool API and transaction-type evidence remain in [Pools and transaction types](../about-pools-and-transaction-types/README.md).

## 3. Open questions

1. What is the complete generic runtime transition for creating a fresh process execution, including Evaluation-state initialization and process-body attachment?
2. How does pool-level `spawn` supply and bind the new execution's provider and client Communication environment?
3. What is the relationship, if any, between pool-level `spawn` and process-expression `ExternalCall` / `InternalCall` beyond their shared concern with execution creation?
4. Which implementation representation, if any, will replace the unfinished process-expression `SpawnSpec` attempt?
5. What are the required atomicity and failure guarantees for pool-level spawning, and which component owns each boundary?
6. Could `ExternalCall`, `InternalCall`, or pool-level `spawn` be modeled as actions that participate in Matching through a Communication, rather than (or in addition to) directly establishing the required Evaluation and Communication bindings? This is a deferred design question only: the current call and spawn contracts remain unchanged, and no matching semantics for these operations are adopted by this specification.
