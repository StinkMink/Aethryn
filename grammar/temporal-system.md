# Aethryn Temporal Grammar

## Hybrid time system

Everyday speech may use context and temporal expressions. Formal speech can use explicit standalone temporal particles when precision matters. Tense and aspect are not fused.

## Seven temporal dimensions

| Dimension | Approved categories |
|---|---|
| Tense | Past, present, future |
| Aspect | Simple, progressive, completed, habitual |
| Temporal relationship | Before, after, during, simultaneous |
| Duration | Momentary, brief, extended, indefinite |
| Frequency | Once, occasional, frequent, constant |
| Temporal boundaries | Beginning, ending, resumption, termination |
| Temporal precision | Exact, approximate, relative, unspecified |

Simple aspect is the unmarked default. Aspect is marked in Formal when relevant, not obligatorily in every proposition. Frequency differs from habitual aspect. Ending does not necessarily imply permanent termination; resumption is distinct from continuing an event that was never formally ended.

## Canonical Formal temporal block

Temporal particles are standalone and precede the proposition they modify. Their canonical order is:

1. Tense
2. Aspect
3. Temporal relationship
4. Temporal boundaries
5. Duration
6. Frequency
7. Temporal precision
8. Proposition

Any dimension may be omitted when unnecessary; the relative order of remaining dimensions is preserved.

A block applies to the entire proposition by default. Additional blocks can target individual events when needed. Exact targeting syntax is unresolved.

## Nested propositions and inheritance

Each nested proposition may have its own temporal block. If it has none, it normally inherits a relevant temporal reference from its parent, subject to established context.

Inheritance is recursive. A contextually established reference may differ from the parent's reference, even without an explicit local marker. Explicit local timing takes priority. A local change does not silently alter parent, sibling, or unrelated propositions.

## Priority rules

When references compete:
1. Explicit local temporal reference.
2. Explicit temporal relationship governing the relevant events.
3. Established contextual reference.
4. Inherited reference.
5. If no reliable reference exists, timing remains unspecified.

An explicit temporal relationship does not automatically change either event's tense.

## Temporal relationships

Formal temporal relationships use paired-event constructions conceptually:

`RELATIONSHIP [Event A] [Event B]`

Both events must be identifiable. Each event retains its own tense, aspect, and reference. Either event may contain a nested proposition.

Chained relations are allowed: `BEFORE [A] [B] [C]` means A before B and B before C. This does not imply equal intervals or uninterrupted activity.

An event can participate in multiple temporal relationships. Reusing an event reference does not create another occurrence. Groups may also participate in temporal relationships, including partial relationships involving selected members.

## Event references

Formal speech supports explicit event references. References are stable across the discourse and can be reused in multiple constructions. They must have an identifiable antecedent and cannot silently change identity.

Everyday may rely on context or repeat a description. Exact Aethryn forms for temporal markers and reference syntax remain unresolved.
