# OrgLang glossary

> **Status: informative shared vocabulary.** This glossary collects concepts used across the OrgLang research documents. It summarizes common terminology but does not introduce or replace language rules. Domain-specific terms are defined in their owning specifications, which remain authoritative for their grammar, semantics, and constraints.

**Typography:** a shared term is bolded where it is first substantively introduced or defined in a document. Later occurrences are plain unless emphasis is needed for another reason. Boldface identifies vocabulary; it does not make a statement normative.


## Designation approaches

OrgLang uses three distinct approaches to designate entities or types:

| Approach | Definition | Typical use |
|---|---|---|
| **Qualified name** | Designation by a qualified symbol. | Static language entities, including types referred to by variables. |
| **Unique identifier** | Designation by a unique machine-oriented identifier. | Runtime entities and resources such as executions, communications, and channels. |
| **Content key** | Designation by a hash of expression content. | Expressions (`expr`) identified by their content. |

A **Reference** is an extended form of unique-identifier-based designation, not a separate basic designation approach; see its entry below.

## Execution model

| Term | Definition | Canonical reference |
|---|---|---|
| **Execution** | The process-execution aggregate root. It represents one concrete process execution, has its own unique identifier and revision, and contains exactly one **Evaluation**. The aggregate root is the identity and consistency boundary; Evaluation is the stateful entity within it. Its short name in the implementation is `exec`. | [Executions and communications, §1](about-executions-and-communications/README.md#1-execution-and-evaluation) |
| **Evaluation** | The single stateful evaluation contained by an Execution aggregate. It owns the variables and channel bindings used while evaluating the process. An Execution has exactly one Evaluation, which has no separate identifier; repeated steps update the same Evaluation. Multiple evaluations, retry history, and run history are not part of the current model. Its short name in the implementation is `eval`. | [Executions and communications, §1](about-executions-and-communications/README.md#1-execution-and-evaluation) |
| **Process** | A domain-specific entity in the process model; context distinguishes its declaration and definition from a running Execution. The process specification provides its full definition and is authoritative for its semantics. | [Processes and session types, §2](about-processes-and-session-types/README.md#2-core-concepts) |
| **Pool** | A domain-specific kind of participant in the pool model that makes capabilities available to other pools and may assume **pool process-servicing responsibility** for process Executions under agreements. The pool specification provides its full definition and is authoritative for its semantics. | [Pools and transaction types](about-pools-and-transaction-types/README.md) |
| **Participant** | An entity that takes part in an interaction through a channel. | [Pools and transaction types, §2](about-pools-and-transaction-types/README.md#2-core-model-relationships); [Processes and session types, §2](about-processes-and-session-types/README.md#2-core-concepts) |

## Language structure

| Term | Definition | Canonical reference |
|---|---|---|
| **Symbol** | A syntactic designation (name) in the language. | [Processes and session types, §4, §6](about-processes-and-session-types/README.md) |
| **Qualified symbol** | A symbol written with the qualification needed to distinguish it from other symbols, such as a module, namespace, or enclosing declaration path. The exact qualification components and resolution rules depend on the language's naming model. | [Processes and session types, §4, §6](about-processes-and-session-types/README.md) |
| **Declaration** | A declaration consists of a qualified symbol, exactly one provider-side variable, and zero or more client-side variables. | [Processes and session types, §4, §6](about-processes-and-session-types/README.md) |
| **Term declaration** | A declaration whose one provider-side variable and zero or more client-side variables are all term variables. | [Processes and session types, §4](about-processes-and-session-types/README.md#4-process-declarations-and-definitions) |
| **Type declaration** | A declaration whose one provider-side variable and zero or more client-side variables are all type variables. | [Processes and session types, §6](about-processes-and-session-types/README.md#6-session-types-for-a-channel) |
| **Definition** | A definition consists of a qualified symbol and an expression. It refers to the unique declaration with the same qualified symbol; it does not introduce a name. Each declaration has exactly one definition, and each definition refers to exactly one declaration. | [Processes and session types, §4, §6](about-processes-and-session-types/README.md) |
| **Term definition** | A definition that refers to a term declaration with the same qualified symbol and associates it with a term expression. | [Processes and session types, §4](about-processes-and-session-types/README.md#4-process-declarations-and-definitions) |
| **Type definition** | A definition that refers to a type declaration with the same qualified symbol and associates it with a type expression. | [Processes and session types, §6](about-processes-and-session-types/README.md#6-session-types-for-a-channel) |
| **Variable** | A pair consisting of a placeholder (the variable's name) and a type, identified by a qualified symbol. | [Processes and session types, §4, §6](about-processes-and-session-types/README.md) |
| **Term variable** | A variable belonging to the term layer. | [Processes and session types, §4](about-processes-and-session-types/README.md#4-process-declarations-and-definitions) |
| **Type variable** | A variable belonging to the type layer. | [Processes and session types, §6](about-processes-and-session-types/README.md#6-session-types-for-a-channel) |
| **Placeholder** | A syntactic variable name that is unique within its containing declaration, definition, or expression. Its runtime referent is supplied through placeholder replacement; it is not itself the resource. | [Executions and communications, §2](about-executions-and-communications/README.md#2-identifiers-and-placeholders) |
| **Expression** | A formal expression node of OrgLang belonging to either the term layer or the type layer. Its implementation short name is `expr`; AST identifiers use `Expr*` and persisted names use `expr_*`. Type and Term content remains a Definition, not a separate Expression domain. | [Executions and communications, §4, §7](about-executions-and-communications/README.md) |
| **Term expression** | A formal expression belonging to the term layer. | [Executions and communications, §4](about-executions-and-communications/README.md#4-publication-subscription-and-matching) |
| **Type expression** | A formal expression belonging to the type layer. | [Executions and communications, §7](about-executions-and-communications/README.md#7-types-and-constraints) |

## Values and continuations

| Term | Definition | Canonical reference |
|---|---|---|
| **Value** | The structural side of the model; **Term** and **Type** are its two varieties. | [Executions and communications, §5](about-executions-and-communications/README.md#5-values-and-continuations) |
| **Term** | A variety of value belonging to the term layer. | [Executions and communications, §4–5](about-executions-and-communications/README.md#4-publication-subscription-and-matching) |
| **Type** | A variety of value belonging to the type layer. | [Executions and communications, §7](about-executions-and-communications/README.md#7-types-and-constraints) |
| **Continuation** | The behavioral side of the model, at the same conceptual level as Value; it is not a variety of Value. | [Executions and communications, §5–6](about-executions-and-communications/README.md#5-values-and-continuations) |
| **Term continuation** | A variety of continuation belonging to the term layer. | [Executions and communications, §5–6](about-executions-and-communications/README.md#5-values-and-continuations) |
| **Type continuation** | A variety of continuation belonging to the type layer. | [Processes and session types, §3](about-processes-and-session-types/README.md#3-a-small-example-following-a-channel); [Pools and transaction types, §4](about-pools-and-transaction-types/README.md#4-transaction-types) |

## Designation and placeholder replacement

| Term | Definition | Canonical reference |
|---|---|---|
| **Identifier** | A unique machine-oriented designation of a runtime entity or resource; it is distinct from a syntactic symbol or placeholder. | [Executions and communications, §2](about-executions-and-communications/README.md#2-identifiers-and-placeholders) |
| **Reference** | A designation of a runtime entity consisting of an identifier and optional additional components, such as a revision. A reference may omit the revision to designate the entity without pinning a particular state, or include one to designate a particular revision. | [Executions and communications, §2](about-executions-and-communications/README.md#2-identifiers-and-placeholders) |
| **Placeholder replacement** | The syntactic operation of replacing free occurrences of a placeholder in a term with an identifier. It is written *P*[*a*/*x*]. It is distinct from the domain relation represented by a Binding. | [Executions and communications, §6](about-executions-and-communications/README.md#6-placeholder-replacement-and-continuation-application) |
| **Binding** | A domain relation between a particular revision of an Execution and a particular revision of a Communication, designated independently by an Execution Reference and a Communication Reference. It identifies a variable by the Execution–Placeholder pair and a channel by its Channel Identifier, in the context of an Endpoint. It is a domain fact in its own right, not merely a technical representation of Matching, and may relate entities belonging to different aggregates without being owned exclusively by either. Execution and Communication are peers in this relation. A positive Binding arises when a Publication and Subscription in the Communication match; the actions are initiated from Execution contexts, which may currently be the same Execution. The history of Binding relations is intended to arise naturally from positive and negative Binding facts and remains meaningful after either participating aggregate completes. Binding is not a separate aggregate; Matching coordinates its effects across the participating aggregates. Linearity permits at most one active Binding per Endpoint. | [Executions and communications, §3](about-executions-and-communications/README.md#3-channels-and-endpoints) |

## Communication

| Term | Definition | Canonical reference |
|---|---|---|
| **Communication** | The stable logical communication aggregate root, with its own unique identifier and persistent provider and client endpoints. It represents an ordered sequence of communication Acts; the physical **Channels** used for individual interactions are created within it. | [Executions and communications, §3–4](about-executions-and-communications/README.md#3-channels-and-endpoints) |
| **Communication** | The stable logical communication resource and aggregate root of a **Communication** aggregate, with its own unique identifier and persistent provider and client endpoints. It represents an ordered sequence of communication acts; the physical **Channels** used for individual interactions are created within it. | [Executions and communications, §3–4](about-executions-and-communications/README.md#3-channels-and-endpoints) |
| **Act** | An individual communication Act within a Communication, representing either a publication or a subscription on a channel. | [Executions and communications, §4](about-executions-and-communications/README.md#4-publication-subscription-and-matching) |
| **Channel** | A communication resource with its own unique identifier, created by the first Act of an interaction (Publication or Subscription) and used by the provider and client endpoints of a Communication. It may remain pending until the complementary Act refers to the same Channel Identifier; Matching completes the interaction on that Channel. Its type expression is identified by a content key. | [Executions and communications, §3–4](about-executions-and-communications/README.md#3-channels-and-endpoints) |
| **Client usage right** | The right of the client participant to use a channel according to its type. | [Executions and communications, §3](about-executions-and-communications/README.md#channel-rights-responsibilities-and-bindings) |
| **Provider channel-servicing responsibility** | The provider process's obligation to service a channel according to its type. It is represented by the provider-side binding in the Evaluation within an Execution. | [Executions and communications, §3](about-executions-and-communications/README.md#channel-rights-responsibilities-and-bindings) |
| **Pool process-servicing responsibility** | The pool provider's responsibility to service a process Execution under the terms of an agreement. It is distinct from the process's responsibility to service its provider channels. | [Pools and transaction types, §2.1](about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement); [Calls and spawns, §1](about-calls-and-spawns/README.md#1-intended-semantics-of-named-process-calls) |
| **Positive binding** | A Binding fact that records establishment of an association following a Publication/Subscription match in a Communication. | [Executions and communications, §3](about-executions-and-communications/README.md#channel-rights-responsibilities-and-bindings) |
| **Negative binding** | A Binding fact that records release of an existing association. | [Executions and communications, §3](about-executions-and-communications/README.md#channel-rights-responsibilities-and-bindings) |
| **Transfer of client usage right** | An atomic change of the Evaluation holding the client-side binding and entitled to use the channel, represented by a negative binding in the source Evaluation and a positive binding in the destination Evaluation. | [Executions and communications, §3](about-executions-and-communications/README.md#channel-rights-responsibilities-and-bindings) |
| **Transfer of provider channel-servicing responsibility** | An atomic change of the Evaluation holding the provider-side binding and responsible for servicing the channel, represented by a negative binding in the source Evaluation and a positive binding in the destination Evaluation. | [Executions and communications, §3](about-executions-and-communications/README.md#channel-rights-responsibilities-and-bindings) |
| **Endpoint** | One of the two persistent participant-relative sides of a Communication, Provider or Client, accessed through a Binding that relates an Execution, Communication, Endpoint, and Channel. An Endpoint may be successively associated with different Executions and Channels; linearity permits at most one active Binding per Endpoint. A new positive Binding cannot be committed before the previous association's negative Binding is committed, though release and establishment may be committed in one atomic transaction. A temporarily unbound state is also permitted; its duration and timeout or rollback behavior depend on the particular operation. | [Executions and communications, §3](about-executions-and-communications/README.md#3-channels-and-endpoints) |
| **Provider endpoint** | The persistent provider side of a Communication, through which a participant provides the service or initiates the interaction described by a channel's type. | [Processes and session types, §2](about-processes-and-session-types/README.md#2-core-concepts); [Pools and transaction types, §2](about-pools-and-transaction-types/README.md#2-core-model-relationships) |
| **Client endpoint** | The persistent client side of a Communication, through which a participant uses the service or takes part in the interaction described by a channel's type. | [Processes and session types, §2](about-processes-and-session-types/README.md#2-core-concepts); [Pools and transaction types, §2](about-pools-and-transaction-types/README.md#2-core-model-relationships) |
| **Public transaction channel** | In the pool model, the stable public access point associated with the pool-level Communication. Its public identity persists across communication acts, each of which uses a fresh physical Channel; the detailed exposure and Binding mechanics are designated follow-up work. | [Pools and transaction types, §5](about-pools-and-transaction-types/README.md#5-the-pools-public-transaction-channel) |
| **Private access mode** | The temporary pool-transaction state entered by a matched `Up` and ended by a matched `Down` or cancellation. It is associated with the pool's logical transaction channel (Communication), not with one persistent physical Channel. | [Pools and transaction types, §2.1](about-pools-and-transaction-types/README.md#21-negotiation-and-established-agreement) |
| **Publication** | An action performed through an endpoint that makes a value available on a channel for a matching subscription. A publication may remain pending while it awaits the corresponding subscription. | [Executions and communications, §4](about-executions-and-communications/README.md#4-publication-subscription-and-matching) |
| **Subscription** | An action performed through an endpoint that waits on a channel for a matching publication and supplies a continuation for the received value. A subscription may remain pending while it awaits the corresponding publication. | [Executions and communications, §4](about-executions-and-communications/README.md#4-publication-subscription-and-matching) |
| **Matching** | The point at which corresponding endpoint actions meet and establish the shared interaction effect specified by the applicable type. | [Executions and communications, §4](about-executions-and-communications/README.md#4-publication-subscription-and-matching) |

## Protocol and type discipline

| Term | Definition | Canonical reference |
|---|---|---|
| **Protocol type** | A type that specifies, from the provider endpoint's perspective, the interactions permitted over a channel, the complementary actions expected from the client endpoint, and the continuations permitted after those interactions. Session types and transaction types are distinct specializations; the category does not imply shared syntax or identical state semantics. | [Processes and session types, §6](about-processes-and-session-types/README.md); [Pools and transaction types, §4](about-pools-and-transaction-types/README.md#4-transaction-types) |
| **Session type** | A protocol type that describes the interactions permitted over a channel, expressed from the provider endpoint's point of view. | [Processes and session types](about-processes-and-session-types/README.md) |
| **Transaction type** | A protocol type that describes the transaction interactions permitted through a pool's transaction channel, including their continuations and applicable allocation-state changes. | [Pools and transaction types, §4](about-pools-and-transaction-types/README.md#4-transaction-types) |
| **Constraint** | A condition associated with a type expression that restricts the states or values for which an interaction is permitted. | [Executions and communications, §7](about-executions-and-communications/README.md#7-types-and-constraints) |
| **Refinement** | A restriction attached to a type expression that narrows the states or values it admits. | [Executions and communications, §7](about-executions-and-communications/README.md#7-types-and-constraints) |
| **Linearity** | A discipline governing channel use that prevents channel endpoints or bindings from being duplicated or silently discarded. | [Processes and session types, §2](about-processes-and-session-types/README.md#2-core-concepts) |

