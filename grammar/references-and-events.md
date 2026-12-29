# Aethryn Discourse References and Event Structures

## Reference categories and identifiers

Formal Aethryn supports explicit references for:
- Individual events.
- Event groups.
- Membership periods (a particular period during which an event belongs to a group).

Each category has its own sequential identifier series within a discourse. Identifiers are assigned automatically when entities are introduced, remain attached to their original referents, and are never silently reused within that discourse.

References are shared among discourse participants. Any participant may introduce an entity; the next identifier in its category is assigned. Sharing a reference establishes its referent, not agreement about interpretation or truth.

References persist throughout a discourse even if the topic changes. When a discourse ends, its sequences close. An explicit continuation retains the prior references. Participants may join or leave an ongoing discourse without resetting identifiers.

## Reference access

Three access levels are approved:
1. **Group awareness:** participant knows a group exists and can refer to it as a whole.
2. **Member awareness:** participant knows particular members exist but may not know all details.
3. **Full reference access:** participant can identify and use the entity in detailed temporal and membership constructions.

Access can be granted, withdrawn, restored, time-limited, conditional, and delegated. Selective withdrawal may remove access to individual member references while preserving group awareness or other member access.

Expiration or revocation changes access, not entity existence, history, membership, or temporal relationships. Restoration uses the original identifier.

## Authorization

Authorization scopes:
- Individual reference.
- Category of references.
- Discourse-wide eligible references.

Default specificity: individual > category > discourse. Applicable explicit restrictions cannot be overridden by a broader grant. The most restrictive valid access level governs by default unless an authorized explicit exception applies.

Delegated access cannot exceed the delegator's authority. Onward delegation is prohibited unless explicitly authorized. Delegation history remains traceable. Revoking an authorization invalidates dependent onward delegations but not independent authorization paths.

## Event groups

Groups may be nested, overlapping, and dynamic. An event may belong to multiple groups; a group may belong to multiple parent groups. Membership changes in one group do not automatically alter another group's membership.

A group can be referenced as a temporal unit, but group membership alone does not establish ordering among its members. Whole-group and partial-group relationships are supported. Formal speech identifies selected members when a partial relationship is intended.

A group may be established before all members are known. Events can be added later without changing the group reference. Removing a member changes membership only; it does not erase the event or its other relationships. Members can be re-added later.

Circular group containment, direct or indirect, is prohibited.

## Membership states and changes

Membership states:
- Current.
- Historical.
- Intended.

Intended membership certainty:
- Confirmed.
- Tentative.
- Proposed.

An intended member is not a current member. A current member may simultaneously have a pending removal intention. Contradictory intentions require explicit resolution.

Activation mechanisms for additions/removals:
- Immediate.
- Event-triggered.
- Time-triggered.
- Condition-triggered.

Pending changes do not alter current membership until activated. Triggers may be satisfied while a group is inactive, but activation waits until reactivation unless explicitly authorized otherwise. Pending changes preserve their original triggers and intended outcomes. If a trigger never occurs, the change remains pending unless withdrawn or resolved. If its condition becomes impossible, it must be resolved rather than silently activated.

Membership can be reversible. Each distinct membership period receives a unique reference. Ending one period and later reinstating membership creates a new period, not a new event. Overlapping periods for the same event and group are allowed only when they represent genuinely distinct relationships, not accidental duplicates.

## Group lifecycle

- **Active:** group operates normally.
- **Deactivated:** temporarily suspended; existing membership periods remain historically intact but are inactive. Reactivation restores unaffected active relationships.
- **Dissolved:** permanently ends that group's active existence. It cannot be restored as the same group identity; recreation requires a new reference.

Nested groups survive parent dissolution. Only their relationship to the dissolved parent ends. Independent references, memberships, histories, temporal relations, and other parent relationships remain.

Pending changes belonging directly to a dissolved group are cancelled as active intentions, but their history remains. Pending changes belonging to surviving nested groups remain intact unless they concern the dissolved parent relationship.

A group may reactivate while conflicting pending changes remain unresolved. Unaffected memberships resume; conflicting changes remain pending and inactive until explicitly resolved. Parent and nested groups can reactivate independently, including partial reactivation.

Authorization restrictions inherited through a dissolved parent end for surviving nested groups, while direct authorizations and restrictions inherited through other parents remain. All applicable authorization paths must be evaluated; the most restrictive valid restriction governs by default.

## Event lifecycle and outcomes

An established event retains its identity after ending. Ending changes lifecycle status, not identity.

- A paused event can continue under the same identity if it was not formally ended.
- A formally ended event cannot resume as the same active event; a later occurrence receives a new identity.
- Cancellation occurs before the event begins. The cancelled event retains its identity and history but never becomes an active occurrence.
- Abortion deliberately or prematurely stops an active event before intended completion. A later attempt receives a new event identity.
- Failure is an outcome, not a lifecycle status. An event can occur and end yet fail to achieve its intended result.

A single event may have multiple independently identifiable outcomes. Actual outcomes (what objectively happened) are distinct from assessed outcomes (what a participant believes or reports happened). Assessments may be revised; previous assessments remain historically accessible. Different participants may hold conflicting assessments without creating multiple event identities.

Outcome states include unknown, undetermined, and unassessed; these are distinct from failure. Unintended outcomes are also independently identifiable.
