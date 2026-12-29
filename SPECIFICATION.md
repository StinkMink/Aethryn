# Aethryn — Canonical Specification

**Status:** Living specification  
**Scope:** Consolidated approved design decisions; exact forms remain unresolved where noted.

## 1. Language architecture

Aethryn combines natural conversational usability with a precise conceptual grammar. Its design uses meaningful roots, productive word formation, relational constructions, and grammatical markers.

Two registers share one underlying language:

| Register | Character |
|---|---|
| Everyday | Conversational, context-sensitive, usually SVO, with optional explicit marking when needed. |
| Formal | More precise and structurally explicit; permits flexible word order supported by grammatical role markers and explicit temporal/discourse constructions. |

The registers are not separate dialects and do not use different alphabets.

## 2. Alphabet and phonology

The alphabet contains 34 approved characters:

- Vowels (6): A, E, I, O, U, AE.
- Consonants (28): B, D, F, G, GH, H, J, K, L, M, N, NG, P, Q, R, S, T, TS, TZ, V, W, Y, Z, DH, TH, SH, ZH, CH.

TH, SH, ZH, CH, GH, NG, TS, TZ, and DH are each one Aethryn letter and one consonant, even though their Latin transliterations use multiple letters. Q is also one Aethryn letter and one consonant.

- CH represents the distinctly throaty voiceless velar fricative /x/, as in Scottish “loch.”
- GH represents voiced velar fricative /ɣ/, the voiced counterpart to CH /x/.
- NG represents voiced velar nasal /ŋ/, as in “sing.”
- TS represents voiceless alveolar affricate /ts/.
- TZ represents voiceless alveolar lateral affricate /t͡ɬ/, the Welsh “ll” sound.
- DH represents voiced dental fricative /ð/, as in “this,” the voiced counterpart to TH /θ/.
- Q represents the voiceless uvular stop /q/, articulated with the back of the tongue against the uvula; it is distinct from K /k/.
- The dedicated GH, NG, TS, and DH glyph designs are authoritative in their respective artwork sheets under `artwork/`.
- CH has no separate soft pronunciation and is available in both Everyday and Formal registers.
- The dedicated CH glyph is shown in `artwork/Aethryn Consonants_CH.jpg`; that artwork is the visual authority for its shape.
- CH /x/ counts as one consonant. It is approved as a single-consonant syllable coda in both Everyday and Formal registers. CH-containing onset and coda clusters still require separate approval.

Vowel values:
- A as in “father”
- E as in “bed”
- I as in “machine”
- O as in “more”
- U as in “rule”
- AE = /eɪ/, as in “day” (finalized)

Approved phonological principles:
- Each vowel has its own sound.
- AE is one character and one vowel sound.
- Adjacent ordinary vowels are pronounced separately; no automatic diphthongs.
- Adjacent ordinary vowels normally form separate syllable nuclei.
- No automatic vowel-length change from doubled vowels; length is lexical unless a future rule says otherwise.
- Default stress is on the first syllable unless a marked exception is established.
- R is lightly tapped or rolled; TH, SH, and ZH have the values represented by “think,” “ship,” and “measure.” CH is /x/, as in Scottish “loch.”

The user selected a blend of moderate and complex phonology: Everyday favors flowing, simpler syllable patterns; Formal permits more elaborate clusters, selectively up to three consonants.

Approved syllable templates, with exactly one vowel sound per syllable:
- Everyday: (C)(C)V(C)(C).
- Formal: (C)(C)(C)V(C)(C)(C).

Approved cluster policy:
- Everyday uses a growing core of familiar, pronounceable clusters; its initial inventory is a starting point, not a ceiling.
- Formal retains all Everyday clusters and adds selected, deliberately approved clusters, including some three-consonant clusters.
- Cluster proposals are evaluated for naturalness and usefulness in their register. Everyday speech should not be artificially restricted merely to make Formal more complex.
- Not every possible consonant combination is permitted; clusters are approved individually.
- Cluster legality is position-specific. An onset cluster is not automatically permitted in coda position, or vice versa.
- Initial Everyday onset inventory: BR, DR, FL, KL, KR, PL, PR, SK, SL, SM, SN, ST, TR, THR, SHR. This is a starting inventory, not an exhaustive list.
- THR (TH + R) and SHR (SH + R) are approved Everyday two-consonant onset clusters; TH and SH each count as one consonant.
- THL (TH + L), SHL (SH + L), ZHR (ZH + R), and ZHL (ZH + L) are approved Formal-only two-consonant onset clusters, not part of the Everyday inventory.
- STR (S + T + R), SKR (S + K + R), SPR (S + P + R), KTR (K + T + R), PTR (P + T + R), GTR (G + T + R), DTR (D + T + R), BTR (B + T + R), FTR (F + T + R), VTR (V + T + R), VDR (V + D + R), VKR (V + K + R), VPR (V + P + R), VBR (V + B + R), VGR (V + G + R), VFR (V + F + R), VHR (V + H + R), VJR (V + J + R), VZR (V + Z + R), VCH (V + CH + R), VTH (V + TH + R), VSH (V + SH + R), VZH (V + ZH + R), VDH (V + DH + R), VGH (V + GH + R), VNG (V + NG + R), VTS (V + TS + R), VYR (V + Y + R), and VWR (V + W + R), and VLR (V + L + R), and VMR (V + M + R), and VNR (V + N + R), and VSR (V + S + R), and STL (S + T + L), and SKL (S + K + L), and SPL (S + P + L), and SBL (S + B + L), and SFL (S + F + L), and SDL (S + D + L), and SGL (S + G + L), and SZL (S + Z + L), and SZR (S + Z + R), and SZV (S + Z + V), and SZB (S + Z + B), and SZD (S + Z + D), and SZT (S + Z + T), and SZF (S + Z + F), and SZG (S + Z + G), and SZH (S + Z + H), and SZJ (S + Z + J), and SZK (S + Z + K), and SZM (S + Z + M), and SZN (S + Z + N), and SZW (S + Z + W), and SZY (S + Z + Y), and SZDH (S + Z + DH), and SZTH (S + Z + TH), and SZSH (S + Z + SH), and SZZH (S + Z + ZH), and SZCH (S + Z + CH), and SZGH (S + Z + GH), and SZTS (S + Z + TS), and SZNG (S + Z + NG), and SZP (S + Z + P), and SZS (S + Z + S), and SZZ (S + Z + Z), and SHZB (SH + Z + B), and SHZD (SH + Z + D), and SHZF (SH + Z + F), and SHZG (SH + Z + G), and SHZH (SH + Z + H), and SHZJ (SH + Z + J), and SHZK (SH + Z + K), and SHZL (SH + Z + L), and SHZM (SH + Z + M), and SHZN (SH + Z + N), and SHZNG (SH + Z + NG), and SHZP (SH + Z + P), and SHZR (SH + Z + R), and SHZS (SH + Z + S), and SHZT (SH + Z + T), and SHZTS (SH + Z + TS), and SHZV (SH + Z + V), and SHZW (SH + Z + W), and SHZY (SH + Z + Y), and SHZGH (SH + Z + GH), and SHZDH (SH + Z + DH), and SHZTH (SH + Z + TH), and SHZSH (SH + Z + SH), and SHZCH (SH + Z + CH), and SHZZH (SH + Z + ZH), and SHZZ (SH + Z + Z), and DHR (D + H + R), and DHS (D + H + S), and DHT (D + H + T), and DHV (D + H + V), and DHZ (D + H + Z), and DHZH (D + H + ZH), and DHCH (D + H + CH) are approved as Formal-only three-consonant onset clusters. DTR's, BTR's, FTR's, VTR's, VDR's, VKR's, VPR's, VBR's, VGR's, VFR's, VHR's, VJR's, VZR's, VCH's, VTH's, VSH's, VZH's, VDH's, VGH's, VNG's, VTS's, VYR's and VWR's and VLR's and VMR's and VNR's and VSR's and STL's and SKL's and SPL's and SBL's and SFL's and SDL's and SGL's and SZL's and SZR's and SZV's and SZB's and SZD's and SZT's and SZF's and SZG's and SZH's and SZJ's and SZK's and SZM's and SZN's and SZW's and SZY's and SZDH's and SZTH's and SZSH's and SZZH's and SZCH's and SZGH's and SZTS's and SZNG's and SZP's and SZS's and SZZ's and SHZB's and SHZD's and SHZF's and SHZG's and SHZH's and SHZJ's and SHZK's and SHZL's and SHZM's and SHZN's and SHZNG's and SHZP's and SHZR's and SHZS's and SHZT's and SHZTS's and SHZV's and SHZW's and SHZY's and SHZGH's and SHZDH's and SHZTH's and SHZSH's and SHZCH's and SHZZH's and SHZZ's and DHR's and DHS's and DHT's and DHV's and DHZ's and DHZH's and DHCH's Everyday eligibility remains open for later consideration; their current Formal-only status is not a permanent exclusion. This is not a finalized complete Formal inventory.
- DHGH (D + H + GH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHGH as a coda.
- The Everyday onset inventory is an initial core rather than a hard limit. Additional clusters may be approved for Everyday when they support natural, flowing ordinary speech; complexity alone is not a reason to reserve a cluster for Formal.
- Initial Everyday coda inventory: LT, NT, ND, MP, NK, ST, RK, RM, RN, LD, LK, RT, NTH, LTH, RTH, STH, MTH, NCH, RCH, LP, RP, RZ. These approved two-consonant syllable-ending clusters form a starting inventory, not an exhaustive list. NTH (N + TH), LTH (L + TH), RTH (R + TH), STH (S + TH), MTH (M + TH), NCH (N + CH), and RCH (R + CH) are explicitly approved; TH and CH each count as one consonant. LP (/lp/), RP (/rp/), and RZ (/rz/) are approved as Everyday two-consonant coda clusters and are therefore available in Formal.
- TH, SH, ZH, S (/s/), Z (/z/), W (/w/), H (/h/), Y (/j/), J (/dʒ/), V (/v/), F (/f/), B (/b/), P (/p/), D (/d/), T (/t/), M (/m/), N (/n/), L (/l/), G (/g/), K (/k/), NG (/ŋ/), GH (/ɣ/), DH (/ð/), TS (/ts/), and CH (/x/) are approved as single-consonant syllable codas in both Everyday and Formal registers; each is one consonant, not a cluster.
- LCH (L + CH), SCH (S + CH), ZHR (ZH + R), and ZHL (ZH + L) are approved as Formal-only two-consonant coda clusters. RCH (R + CH) is an Everyday cluster and is therefore also available in Formal, which inherits Everyday clusters.
- W, H, Y, J, V, B, D, T, M, N, L, G, K, NG, GH, DH, TS, and CH are approved as single-consonant codas in both registers. ZHL (ZH + L) is an approved Formal-only coda cluster; other clusters containing these consonants require separate approval.
- Coda legality is separate from onset legality; approval of an onset cluster does not automatically permit it in coda position.

The Formal coda inventory and additional special coda combinations remain under development.

**Artwork authority:** The user's supplied glyph artwork is the source of truth for glyph shapes. Do not redraw or reinterpret glyphs from memory. The CH, GH, NG, TS, and DH expansion sheets are committed under `artwork/`; their printed example words are illustrative rather than automatically canonical vocabulary. Stroke order, proportions, and reference-sheet documentation remain to be transcribed from the artwork.

DHW (D + H + W) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHW as a coda.

DHB (D + H + B) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHB as a coda.

- DHY (D + H + Y) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHY as a coda.

- DHTH (D + H + TH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHTH as a coda.

## 3. Word formation

- Roots represent fundamental concepts rather than only object labels.
- Roots can combine to form more specialized meanings.
- Compounds are formed by directly joining roots, preserving their spelling.
- Root order matters: the first root establishes the primary conceptual focus; later roots refine it.
- Everyday compounds generally favor two or three roots; longer compounds are possible but uncommon.
- Formal compounds have no fixed maximum if they remain understandable and pronounceable.
- Prefixes attach directly to roots or compounds without a hyphen in standard writing.
- Prefixes, suffixes, and compounds are separate but compatible word-formation mechanisms.

Compound semantic interpretation rules are still being refined. Existing sample compounds are illustrative, not a complete productive dictionary.

## 4. Negation and opposition

### Concept-level negation prefixes

| Prefix | Approved meaning |
|---|---|
| `Ul-` | General negation: not, non-, or without, as context requires. |
| `Nul-` | Explicit absence, non-presence, or lack. |
| `Zha-` | Intentional denial or rejection by an identifiable agent or perspective; not objective falsity. |
| `Kae-` | Inability or incapacity of an entity; not automatically event impossibility. |

These prefixes attach directly to roots or compounds. Everyday defaults to `Ul-`; specialized forms are available in both registers and more frequent in Formal.

Negation, absence, denial, inability, opposition, reversal, and incompatibility are distinct. Stacking prefixes is not generally allowed without future rules. Double negation is logical and does not automatically cancel.

### Proposition-level negation

- `ozh` is an approved standalone particle, pronounced /oʒ/.
- It appears immediately before the proposition or clause it negates.
- Its default scope is that clause.
- It can coexist with concept-level negation; the scopes remain distinct.
- It does not automatically form prohibitive commands, and it does not prove the opposite proposition.

### Opposition prefixes

| Prefix | Approved meaning |
|---|---|
| `Dra-` | Contrary force, quality, concept, or intention; does not necessarily imply hostility or exact antonymy. |
| `Vra-` | Reversal, inversion, or redirection of a concept capable of reversal. |
| `Thra-` | Incompatibility or mutual exclusion under relevant circumstances; not universal impossibility. |

`Thra-` requires a counterpart concept. The approved standalone relational particle is **`aeth`**, pronounced /eɪθ/, in the construction:

`Thra-[primary concept] aeth [counterpart]`

The incompatibility is symmetrical by default. Directional incompatibility requires a future marker. Everyday may omit an obvious counterpart; Formal identifies it explicitly.

## 5. Possibility, modality, and mental states

### Possibility and impossibility

- `Sha-` marks inherent or developing potential: capacity or possibility for something to develop, become, or produce something.
- `Shae` remains the independent root for possibility/potential.
- General possibility is a proposition-level concept: an event or condition can occur under relevant circumstances. Its particle form is unresolved.
- Probability uses one general marker with degree modifiers; exact forms and degree system are unresolved.
- Uncertainty uses one general marker in Everyday, with more precise Formal constructions. It is distinct from probability and confidence.
- Impossibility has three approved types:
  1. Absolute: cannot occur within the stated logical framework under any conceivable circumstances.
  2. Conditional: cannot occur under specified circumstances but could under different conditions.
  3. Practical: theoretically possible but beyond available means or capabilities.
- Enduring versus changeable impossibility is a qualification, not an additional type.
- `Kae-` describes an entity's incapacity, not the impossibility of an event.

### Capability and deontic status

Aethryn distinguishes:
1. Capability: an entity can perform an action.
2. Permission: an entity is authorized to perform an action.
3. Obligation: an entity is required to perform an action.
4. Prohibition: an entity is forbidden from performing an action.

Capability does not imply permission; permission does not imply capability; obligation does not guarantee compliance; prohibition does not imply physical inability. Exact grammatical forms remain unresolved.

### Desire and volition

Aethryn distinguishes:
1. Desire: wanting something to happen.
2. Intention: personally committing to an action or outcome.
3. Plan: an organized intended course of action.
4. Wish: wanting something without necessarily intending or expecting it to happen.

These are separate mental states. They are not interchangeable with probability, capability, or expectation. The existing `Vael` root is a draft root for intention/purpose; its final lexical scope requires review.

### Epistemic concepts

Aethryn distinguishes:
1. Belief: accepting something as true without necessarily having sufficient evidence.
2. Knowledge: accepting something as true with adequate grounds.
3. Assumption: temporarily treating something as true for reasoning or discussion.
4. Expectation: believing something is likely to happen or be true in the future.
5. Recognition: identifying something as familiar or previously encountered.

Expectation is not intention: expectation concerns what someone thinks will happen; intention concerns what someone commits to doing.

### Information source

Aethryn distinguishes:
1. Direct experience: information personally experienced.
2. Direct observation: information witnessed or perceived externally.
3. Reported information: information received from another source.
4. Inference: information concluded through reasoning from available evidence.

Information source is independent of confidence or certainty. A speaker may be confident in a report or uncertain about a direct observation.

Exact markers, roots, and syntax for these conceptual systems are not yet selected.

## 6. Core sentence and noun grammar

- Everyday defaults to Subject–Verb–Object (SVO).
- Formal permits more flexible word order through explicit grammatical markers identifying semantic roles.
- Word movement does not change underlying semantic relationships when role markers are present.
- Common concrete things may have dedicated roots; abstract, complex, specialized, and unfamiliar concepts may be built from fundamental roots.
- Nouns support singular, plural, and collective number.
- Singular is unmarked by default.
- Plural and collective marking use suffixes in both registers; actual suffix forms remain unresolved.
- There is no grammatical gender and no mandatory animate/inanimate classification.
- Optional markers may express personhood, life, material nature, and other relevant characteristics.
- Articles are not mandatory. Optional markers may distinguish specific, indefinite, and general reference.
- Possession/association uses a hybrid system. Everyday may use a general standalone relational particle; Formal can distinguish ownership, belonging, personal relationship, temporary assignment, origin, and affiliation.
- Ownership, authority, control, and access are four distinct relationships; none automatically implies another.

## 7. Pronouns and demonstratives

- Dedicated short pronoun roots are planned for common conversation.
- Pronouns follow the noun number system and have no grammatical gender.
- Three foundational persons: first (speaker), second (listener), third (outside the speaker–listener relationship).
- First-person plural can distinguish inclusive (includes listener) and exclusive (excludes listener).
- Second person distinguishes singular listener, plural listeners as individuals, and collective listeners treated as a unified group.
- Third person does not require animate/inanimate or gender distinctions.
- Optional semantic distinctions include personhood, life, material nature, and relevant characteristics.
- Indefinite reference may distinguish someone, something, and an unknown entity without creating mandatory separate pronoun classes.
- Demonstratives distinguish near (speaker-proximal), distant, and contextual (identified by shared attention/discourse rather than physical distance).
- Demonstratives can function before nouns and as standalone pronouns.
- Exact forms and agreement rules remain unresolved.

## 8. Time and temporal grammar

Aethryn uses a hybrid time system: Everyday can rely on context and temporal expressions; Formal can mark temporal distinctions explicitly when precision matters.

Seven temporal dimensions are approved:
- Tense: past, present, future.
- Aspect: simple, progressive, completed, habitual.
- Temporal relationship: before, after, during, simultaneous.
- Duration: momentary, brief, extended, indefinite.
- Frequency: once, occasional, frequent, constant.
- Temporal boundaries: beginning, ending, resumption, termination.
- Temporal precision: exact, approximate, relative, unspecified.

Tense and aspect are separate dimensions. Simple aspect is unmarked by default. Frequency is distinct from habitual aspect. Ending does not necessarily mean permanent termination; resumption is distinct from continuation of an event not formally ended.

Formal temporal markers are standalone particles in a pre-proposition block. Canonical order:
1. Tense
2. Aspect
3. Temporal relationship
4. Temporal boundaries
5. Duration
6. Frequency
7. Temporal precision
8. Proposition

Markers are optional when unnecessary; omitted dimensions do not change the relative order of those present. A temporal block applies to the whole proposition by default. Additional blocks may target individual events when needed.

Nested propositions may have their own temporal blocks. Context-sensitive inheritance is approved: a nested proposition normally inherits the relevant reference from its parent, unless explicit local timing or established context supplies another reference. Inheritance is recursive and does not silently alter unrelated propositions.

Temporal priority:
1. Explicit local temporal reference.
2. Explicit temporal relationship governing the relevant events.
3. Established contextual reference.
4. Inherited reference.
5. If no reliable reference exists, timing remains unspecified.

An explicit temporal relationship does not automatically change the tense of either event.

Temporal relationships use paired-event constructions conceptually shaped as `RELATION [Event A] [Event B]`. Chained relations are allowed: `BEFORE [A] [B] [C]` means A before B and B before C. Events can participate in multiple relations and may be referenced without creating duplicate occurrences.

Actual marker forms and the exact syntax for event arguments remain unresolved.

## 9. Discourse references and event structures

Formal Aethryn supports explicit references to events, event groups, and membership periods. Everyday may rely on context.

- Each reference category has an independent sequential identifier series within a discourse.
- IDs are assigned automatically when entities are introduced.
- IDs remain attached to their original entities and are never silently reassigned.
- References are shared across discourse participants.
- Discourse references persist until discourse/context ends; explicit continuation preserves them.
- Participants may join or leave without resetting reference sequences.
- Selected references may be handed over to new participants without recreating entities.
- Reference access has three levels: group awareness, member awareness, and full reference access.
- Access may be selectively granted, withdrawn, restored, time-limited, or conditional.
- Delegation is bounded by the delegator's authority; onward delegation is prohibited unless explicitly authorized.
- Authorization scopes include individual, category, and discourse scope.
- More specific authorizations normally take precedence over broader ones; applicable explicit restrictions and the most restrictive valid access level govern by default.
- Nested groups inherit applicable restrictions recursively. Circular group containment is prohibited.

Event groups may be dynamic, nested, and overlapping. Members can be added or removed without changing event identity or automatically rewriting existing temporal relationships. Current, historical, and intended membership are distinct. Intended membership can be confirmed, tentative, or proposed.

Membership changes can activate immediately, upon an event, at a time, or when a condition is satisfied. Pending changes do not alter current membership until activated. Conflicting pending changes require explicit resolution.

Membership can be reversible. Each distinct membership period has its own reference. Overlapping periods for the same event and group are allowed only when they represent genuinely distinct relationships, not accidental duplicates.

Group deactivation suspends active operation without ending membership periods. Reactivation restores unaffected active relationships; unresolved conflicting changes remain pending. Partial and independent nested-group reactivation are allowed. Dissolution is permanent for that group identity; nested groups survive, and a recreated group receives a new identity.

Events retain identity after ending. Paused events can continue under the same identity if not formally ended. A formally ended event cannot resume as the same active event. Cancellation occurs before an event begins; abortion stops an active event prematurely; failure is an outcome, not a lifecycle status.

A single event may have multiple independently identifiable outcomes. Actual outcomes and participants' assessed outcomes are distinct. Assessments can be revised while historical assessments remain accessible; participants may disagree without creating multiple event identities. Outcomes may be unknown, undetermined, or unassessed; these are not failures. Unintended outcomes are also supported.

## 10. Lexicon and implementation status

An initial 20-root draft exists, but it is not yet a finalized dictionary. Root spelling must be audited against the 32-character alphabet and phonological rules. Old draft suffixes and examples must also be reconciled with the approved grammar before being treated as canonical.

The translator should be data-driven, with separate structured resources for roots, affixes, particles, morphology, and grammar rules. It should identify ambiguity and unresolved constructions rather than invent translations.

## 11. Open work

- Transfer the remaining original glyph artwork and document stroke order from the complete archive; the CH, GH, NG, TS, and DH expansion sheets are already committed.
- Continue expanding and refining the Everyday and Formal syllable-onset and coda inventories; the initial Everyday lists are not exhaustive.
- Develop colloquial speech patterns, including naturally emerging reductions, informal expressions, and slang, after the core phonology and everyday vocabulary are established.
- Audit and finalize the initial root list and orthography.
- Define semantic role markers and clause syntax.
- Design verb/action roots, argument structure, and state/action distinctions.
- Define adjective/descriptive and adverbial constructions.
- Select actual forms and placement for number, specificity, possession, pronouns, demonstratives, modality, epistemic source, and temporal markers.
- Define question, command, conditional, and coordination structures.
- Build an Everyday working vocabulary and test corpus.
- Implement a data-driven translator and expand it as rules are approved.

This document records the current approved architecture. It does not imply that unresolved forms or syntax have already been chosen.
- DHNG (D + H + NG) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHNG as a coda.
- DHSH (D + H + SH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHSH as a coda.
- DHJ (D + H + J) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHJ as a coda.
- DHK (D + H + K) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHK as a coda.
- DHM (D + H + M) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHM as a coda.
- DHN (D + H + N) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHN as a coda.
- DHP (D + H + P) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHP as a coda.
- DHF (D + H + F) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHF as a coda.
- DHG (D + H + G) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHG as a coda.
- DHL (D + H + L) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHL as a coda.

- DHTS (D + H + TS) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHTS as a coda.


- DHTZ (D + H + TZ) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHTZ as a coda.

- DHD (D + H + D) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHD as a coda.
- DHDH (D + H + DH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHDH as a coda.

- DHQ (D + H + Q) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHQ as a coda.
- DHZHR (DH + ZH + R) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHR as a coda.
- DHZHL (DH + ZH + L) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHL as a coda.

- DHZHM (DH + ZH + M) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHM as a coda.
- DHZHN (DH + ZH + N) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHN as a coda.
- DHZHP (DH + ZH + P) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHP as a coda.
- DHZHT (DH + ZH + T) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHT as a coda.
- DHZHQ (DH + ZH + Q) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHQ as a coda.
- DHZHS (DH + ZH + S) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHS as a coda.
- DHZHZ (DH + ZH + Z) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHZ as a coda.
- DHZHD (DH + ZH + D) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHD as a coda.
- DHZHV (DH + ZH + V) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHV as a coda.
- DHZHB (DH + ZH + B) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHB as a coda.
- DHZHF (DH + ZH + F) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHF as a coda.
- DHZHG (DH + ZH + G) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHG as a coda.
- DHZHK (DH + ZH + K) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHK as a coda.
- DHZHW (DH + ZH + W) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHW as a coda.
- DHZHY (DH + ZH + Y) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHY as a coda.
- DHZHCH (DH + ZH + CH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHCH as a coda.
- DHZHGH (DH + ZH + GH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHGH as a coda.
- DHZHH (DH + ZH + H) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHH as a coda.
- DHZHJ (DH + ZH + J) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHJ as a coda.
- DHZHNG (DH + ZH + NG) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHNG as a coda.
- DHZHTS (DH + ZH + TS) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHTS as a coda.
- DHZHTZ (DH + ZH + TZ) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHTZ as a coda.
- DHZHDH (DH + ZH + DH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHDH as a coda.
- DHZHTH (DH + ZH + TH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHTH as a coda.
- DHZHSH (DH + ZH + SH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHSH as a coda.
- DHZHZH (DH + ZH + ZH) is approved as a Formal-only three-consonant syllable onset cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve DHZHZH as a coda.

- TZR (TZ + R) is approved as a Formal-only two-consonant syllable onset cluster. The sequence pairs a distinctive Aethryn consonant with a liquid release, adding a recognizable sound contour without making it obligatory in Everyday speech. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve TZR as a coda.
- CHR (CH + R) is approved as a Formal-only two-consonant syllable onset cluster. The sequence pairs a distinctive Aethryn consonant with a liquid release, adding a recognizable sound contour without making it obligatory in Everyday speech. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHR as a coda.
- GHR (GH + R) is approved as a Formal-only two-consonant syllable onset cluster. The sequence pairs a distinctive Aethryn consonant with a liquid release, adding a recognizable sound contour without making it obligatory in Everyday speech. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHR as a coda.

- CHL (CH + L) is approved as a Formal-only two-consonant syllable onset cluster. The velar fricative transitions into a lateral approximant, creating a compact, distinctive consonant sequence with a clear articulatory release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHL as a coda.
- GHL (GH + L) is approved as a Formal-only two-consonant syllable onset cluster. The velar fricative transitions into a lateral approximant, creating a compact, distinctive consonant sequence with a clear articulatory release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHL as a coda.


- QR (Q + R) is approved as a Formal-only two-consonant syllable onset cluster. The uvular stop releases into Aethryn's tapped or rolled liquid, producing a strong but fluid transition that gives Q a natural route into a sonorous consonant. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QR as a coda.
- QL (Q + L) is approved as a Formal-only two-consonant syllable onset cluster. The uvular stop moves from a deep posterior closure into a clear lateral approximant, creating a distinct place transition that remains pronounceable and gives Aethryn a useful, marked onset contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QL as a coda.
- QN (Q + N) is approved as a Formal-only two-consonant syllable onset cluster. The uvular stop releases into a nasal, creating a compact transition from a deep posterior closure to a resonant consonant. The sequence is marked but pronounceable and adds a useful contrast to the liquid-led Q onsets. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QN as a coda.
- QY (Q + Y) is approved as a Formal-only two-consonant syllable onset cluster. The uvular stop releases into a palatal glide, creating a distinct posterior-to-front transition with a smooth sonorous release. It adds a light, fluid contour without making the sequence ordinary or obligatory. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QY as a coda.
- CHW (CH + W) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless velar fricative moves into the labiovelar glide, giving the onset a compact, breathy-to-rounded transition. It is articulatorily coherent and contributes a distinctive contour without relying on a borrowed-language imitation. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHW as a coda.
- GHW (GH + W) is approved as a Formal-only two-consonant syllable onset cluster. The voiced velar fricative moves into the labiovelar glide, creating a smoother voiced counterpart to CHW. The sequence is coherent in articulation and broadens the language's rounded, resonant onset options. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHW as a coda.
- QW (Q + W) is approved as a Formal-only two-consonant syllable onset cluster. The uvular stop releases into the labiovelar glide, creating a strong posterior closure followed by a rounded, sonorous transition. This gives Q a distinct rounded onset option while remaining articulatorily coherent. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QW as a coda.
- CHY (CH + Y) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless velar fricative moves into the palatal glide, producing a compact posterior-fricative-to-front-glide transition. It is distinct from CHW because the release moves toward the palate rather than rounding at the lips. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHY as a coda.
- GHY (GH + Y) is approved as a Formal-only two-consonant syllable onset cluster. The voiced velar fricative moves into the palatal glide, providing a smoother voiced counterpart to CHY. The sequence adds a front-directed sonorous release while preserving a coherent articulatory path. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHY as a coda.
- CHN (CH + N) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless velar fricative resolves into an alveolar nasal, moving from sustained posterior friction into a clear, resonant nasal. The change in manner and place gives the onset a distinct, compact contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHN as a coda.
- GHN (GH + N) is approved as a Formal-only two-consonant syllable onset cluster. The voiced velar fricative resolves into an alveolar nasal, creating a voiced counterpart to CHN with a smoother transition from posterior friction to nasal resonance. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHN as a coda.
- CHM (CH + M) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless velar fricative resolves into a bilabial nasal, shifting from posterior friction to a closed-lip resonant release. The strong place change gives the onset a distinctive contour and remains pronounceable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHM as a coda.
- GHM (GH + M) is approved as a Formal-only two-consonant syllable onset cluster. The voiced velar fricative resolves into a bilabial nasal, providing a voiced counterpart to CHM. The transition from posterior voicing and friction into bilabial nasal resonance is coherent and adds a different sonority profile. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHM as a coda.

- CHNG (CH + NG) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless velar fricative transitions into the velar nasal at the same broad place of articulation, changing from sustained friction to resonant nasal airflow. This gives Aethryn a compact, strongly posterior onset with a clear change in manner. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve CHNG as a coda.
- GHNG (GH + NG) is approved as a Formal-only two-consonant syllable onset cluster. The voiced velar fricative transitions into the velar nasal, preserving voicing while changing from friction to nasal resonance. It forms a coherent voiced counterpart to CHNG and adds a distinctive posterior onset without requiring an awkward shift in place. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve GHNG as a coda.

- QM (Q + M) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into a bilabial nasal, creating a marked posterior-to-labial transition with a clear rise in sonority. Although the place shift is substantial, the sequence is articulatorily manageable and gives Aethryn a distinctive, compact onset. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QM as a coda.
- QNG (Q + NG) is approved as a Formal-only two-consonant syllable onset cluster. The uvular stop releases into the velar nasal, moving slightly forward within the posterior region of the vocal tract while changing from oral closure to nasal resonance. The close place relationship makes this a coherent, strongly back-of-mouth onset. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QNG as a coda.

- QF (Q + F) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless labiodental fricative, creating a pronounced posterior-to-front transition and a clear change from oral closure to sustained friction. The sequence is compact and articulatorily coherent, while remaining marked enough for the Formal register. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QF as a coda.
- QV (Q + V) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced labiodental fricative, giving the sequence a distinct voicing transition as well as a forward shift in place of articulation. It complements QF without being merely a duplicate: the voiced fricative creates a different acoustic contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QV as a coda.

- QTH (Q + TH) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless dental fricative, creating a strong posterior-to-dental transition from oral closure to sustained friction. The shift is pronounced but manageable and gives Aethryn a distinct onset contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QTH as a coda.
- QDH (Q + DH) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced dental fricative, combining a posterior-to-dental place shift with a clear voicing transition. It complements QTH while offering a different acoustic contour, and remains articulatorily manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QDH as a coda.

- QS (Q + S) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless alveolar fricative, creating a clear posterior-to-front transition from oral closure to sustained sibilant friction. The sequence is compact, distinct from QF through its sharper alveolar sibilance, and articulatorily manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QS as a coda.
- QZ (Q + Z) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced alveolar fricative, combining a posterior-to-front place shift with a clear transition into voiced sibilance. It complements QS while producing a distinct acoustic contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QZ as a coda.

- QSH (Q + SH) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless postalveolar fricative, producing a strong posterior-to-postalveolar transition that ends in a broad, clearly shaped sibilant. It is distinct from QS because SH has a farther-back place of articulation and a different acoustic quality. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QSH as a coda.
- QZH (Q + ZH) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced postalveolar fricative, combining a deep posterior closure with a voiced, resonant sibilant release. It complements QSH while retaining a distinct voicing contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QZH as a coda.

- QCH (Q + CH) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless velar fricative, moving slightly forward within the posterior region while changing from complete oral closure to sustained friction. The close place relationship makes the sequence compact and coherent; its strongly dorsal articulation gives Aethryn a distinctive back-of-mouth onset. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QCH as a coda.
- QGH (Q + GH) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced velar fricative, preserving the strongly posterior articulation while shifting from oral closure to voiced friction. It complements QCH with a distinct voicing transition and remains articulatorily coherent. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QGH as a coda.

- QTS (Q + TS) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless alveolar affricate, creating a marked posterior-to-front transition from a single deep closure into a sharply articulated affricate. Although the sequence is crisp and forceful, its two consonants remain distinguishable and the articulation is manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QTS as a coda.
- QTZ (Q + TZ) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into Aethryn's voiceless alveolar lateral affricate, moving from a deep posterior closure into a distinctive lateral release. This creates a strongly marked but coherent transition and gives Q a characteristic route into one of Aethryn's most distinctive consonants. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QTZ as a coda.

- QP (Q + P) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless bilabial stop, creating a pronounced posterior-to-labial place shift between two clearly distinguishable closures. The sequence is compact and forceful without requiring an unstable articulation. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QP as a coda.
- QB (Q + B) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced bilabial stop, combining a strong posterior-to-labial place shift with a clear transition into voicing. It complements QP with a distinct acoustic contour and remains articulatorily manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QB as a coda.
- QT (Q + T) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless alveolar stop, moving from a deep posterior closure to a forward tongue-tip closure. The place change keeps the two stops perceptually and articulatorily distinct, producing a crisp, compact onset. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QT as a coda.
- QD (Q + D) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced alveolar stop, pairing a clear posterior-to-front place shift with a transition into voicing. It complements QT while giving the sequence a different acoustic contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QD as a coda.

- QH (Q + H) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiceless glottal fricative, creating a broad posterior-to-glottal transition from a firm oral closure into open glottal airflow. The sequence is distinctly articulated and gives Q a breathy, sharply released onset without duplicating the nearby velar-fricative combinations. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QH as a coda.

- QJ (Q + J) is approved as a Formal-only two-consonant syllable onset cluster. The voiceless uvular stop releases into the voiced postalveolar affricate /dʒ/, creating a strong posterior-to-front transition with a clear change from stop closure to affricated release and a shift into voicing. This gives Q a distinct route into Aethryn's voiced affricate without duplicating QTS or QTZ. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to onset position and does not approve QJ as a coda.

- LQ (L + Q) is approved as a Formal-only two-consonant syllable coda cluster. The lateral approximant transitions into the voiceless uvular stop, ending the syllable with a clear posterior closure. The sequence is compact and articulatorily manageable, with a distinct place shift that gives Q a controlled final position. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve LQ as an onset.
- RQ (R + Q) is approved as a Formal-only two-consonant syllable coda cluster. Aethryn's tapped or rolled liquid leads into the voiceless uvular stop, producing a firm, resonant-to-closed ending. The transition is distinct and manageable, although its marked character suits the Formal register initially. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve RQ as an onset.
- NQ (N + Q) is approved as a Formal-only two-consonant syllable coda cluster. The nasal leads into the voiceless uvular stop, creating a nasal-to-oral transition that ends in a strong posterior closure. Some speakers may naturally retract the nasal's place toward the uvular closure; this predictable coarticulation does not make the sequence unstable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NQ as an onset.

- MQ (M + Q) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal transitions into the voiceless uvular stop, moving from a forward, resonant nasal articulation to a firm posterior closure. The broad place shift is clear and manageable, producing a compact, weighty syllable ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MQ as an onset.
- NGQ (NG + Q) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal transitions into the voiceless uvular stop, keeping both articulations in the posterior region while shifting slightly farther back for the final closure. Natural place assimilation may make the transition especially smooth; the sequence remains distinct and pronounceable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGQ as an onset.
- WQ (W + Q) is approved as a Formal-only two-consonant syllable coda cluster. The labiovelar glide transitions into a voiceless uvular stop, moving from a smooth approximant to a firm posterior closure. The sequence is distinct and pronounceable as a consonant cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve WQ as an onset.
- YQ (Y + Q) is approved as a Formal-only two-consonant syllable coda cluster. The palatal glide transitions into a voiceless uvular stop, moving from a fronted approximant to a firm posterior closure. The sequence is distinct and pronounceable as a consonant cluster. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve YQ as an onset.
- FQ (F + Q) is approved as a Formal-only two-consonant syllable coda cluster. The labiodental fricative releases into a voiceless uvular stop, creating a clear shift from forward airflow constriction to posterior closure. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve FQ as an onset.
- VQ (V + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced labiodental fricative releases into a voiceless uvular stop. The voicing change gives the cluster a distinct contour without making the transition difficult. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve VQ as an onset.
- THQ (TH + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless dental fricative transitions into a voiceless uvular stop, moving from a forward, narrow constriction to a firm posterior closure. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve THQ as an onset.
- DHQ (DH + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced dental fricative transitions into a voiceless uvular stop. The change in voicing and place gives the sequence a distinct, manageable articulation. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve DHQ as an onset.
- SQ (S + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless alveolar sibilant transitions into a voiceless uvular stop, retaining a clearly audible fricative before the compact posterior closure. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve SQ as an onset.
- ZQ (Z + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced alveolar sibilant transitions into a voiceless uvular stop. The voicing change distinguishes the sequence while preserving a clear fricative-to-stop transition. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve ZQ as an onset.
- SHQ (SH + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless postalveolar fricative transitions into a voiceless uvular stop, producing a clear shift in place and a firm syllable ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve SHQ as an onset.
- ZHQ (ZH + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced postalveolar fricative transitions into a voiceless uvular stop. Its voicing change and posterior closure give the coda a distinct acoustic shape. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve ZHQ as an onset.
- CHQ (CH + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless velar fricative transitions into a voiceless uvular stop. Although the articulations are adjacent in the posterior region, the fricative-to-closure sequence remains distinguishable and pronounceable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve CHQ as an onset.
- GHQ (GH + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced velar fricative transitions into a voiceless uvular stop. The voicing change preserves a perceptible boundary between the fricative and the final posterior closure. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve GHQ as an onset.
- TSQ (TS + Q) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar affricate releases directly into a voiceless uvular stop. Its sibilant release remains perceptible before the final posterior closure, giving the coda a compact but distinct articulation. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve TSQ as an onset.
- TZQ (TZ + Q) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar lateral affricate releases into a voiceless uvular stop. The lateral release distinguishes it from TSQ, while the final uvular closure gives the sequence a clear ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve TZQ as an onset.
- JQ (J + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced postalveolar affricate transitions into a voiceless uvular stop. The shift in both place and voicing keeps the two consonantal components perceptible and manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve JQ as an onset.
- PQ (P + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless bilabial stop transitions into a voiceless uvular stop, creating a broad forward-to-posterior place shift. The two closures are distinct and can be released sequentially. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve PQ as an onset.
- BQ (B + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced bilabial stop transitions into a voiceless uvular stop. The change in both place and voicing makes the sequence distinct while preserving a manageable articulation. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve BQ as an onset.
- TQ (T + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless alveolar stop transitions into a voiceless uvular stop, moving from a forward tongue-tip closure to a posterior closure. The place shift keeps the two stops distinct. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve TQ as an onset.
- DQ (D + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced alveolar stop transitions into a voiceless uvular stop. The shift in place and voicing gives the sequence a clear two-stop contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve DQ as an onset.
- KQ (K + Q) is approved as a Formal-only two-consonant syllable coda cluster. Because /k/ and /q/ are adjacent posterior stops, its pronunciation requires care to preserve their sequence. In deliberate Formal speech, K should have a perceptible release before the tongue moves farther back to form Q's uvular closure. This release is a pronunciation cue, not an inserted vowel, additional phoneme, or separate syllable. In connected Formal speech, the degree of release and articulatory overlap may vary naturally; some coarticulatory retraction is acceptable as long as KQ remains recognizable as two sequential consonants rather than collapsing into a single prolonged or retracted stop. Speakers should favor clear separation in careful or emphatic pronunciation, without forcing an extra vowel or obligatory aspiration. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve KQ as an onset.
- GQ (G + Q) is approved as a Formal-only two-consonant syllable coda cluster. The voiced velar stop /g/ transitions into the voiceless uvular stop /q/. In deliberate Formal speech, G should retain its voiced character and have a perceptible release before the tongue moves farther back to form Q's uvular closure; voicing then ceases as the articulation transitions into Q. The release and voicing transition are pronunciation cues, not an inserted vowel, additional phoneme, or separate syllable. In connected Formal speech, the degree of release, voicing transition, and articulatory overlap may vary naturally, provided GQ remains recognizable as two sequential consonants rather than collapsing into a single prolonged or retracted stop. Speakers should favor clear separation and preserve the voiced-to-voiceless contrast in careful or emphatic pronunciation, without forcing an extra vowel or obligatory aspiration. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve GQ as an onset.
- QL (Q + L) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the lateral approximant /l/. The stop-to-liquid transition is audible and gives the syllable a resonant lateral ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QL as an onset.
- QR (Q + R) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into Aethryn's tapped or rolled liquid /r/. The transition from posterior closure to a resonant liquid is distinct; the R should remain an audible consonant. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QR as an onset.
- QN (Q + N) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the alveolar nasal /n/. The transition from posterior closure to nasal voicing is distinct and manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QN as an onset.
- QM (Q + M) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the bilabial nasal /m/, creating a broad posterior-to-labial transition into nasal resonance. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QM as an onset.
- QNG (Q + NG) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the velar nasal /ŋ/. Although both articulations are posterior, the transition from complete uvular closure to velar nasal resonance keeps the sequence distinct when both components are preserved. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QNG as an onset.
- QW (Q + W) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the labiovelar glide /w/. W must remain a consonantal glide in the coda, not merge with the preceding vowel as a second vowel or diphthongal nucleus. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QW as an onset.
- QY (Q + Y) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the palatal glide /j/. Y must remain a consonantal glide in the coda, not merge with the preceding vowel as a second vowel or diphthongal nucleus. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QY as an onset.

- QP (Q + P) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless bilabial stop, moving from a deep posterior closure to a forward lip closure. The substantial place shift makes the two consonants distinguishable in careful speech and gives the coda a firm, compact ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QP as an onset.
- QB (Q + B) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced bilabial stop, combining a clear posterior-to-labial place shift with a transition into voicing. The distinct release and voicing contour make both consonants perceptible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QB as an onset.
- QT (Q + T) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless alveolar stop, moving from a posterior tongue-body closure to a forward tongue-tip closure. The change in place preserves a recognizable sequence of two consonants and gives the coda a crisp ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QT as an onset.
- QD (Q + D) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced alveolar stop, combining a posterior-to-front place shift with a clear transition into voicing. This gives the sequence a distinct acoustic contour while keeping both closures articulatorily manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QD as an onset.
- QTS (Q + TS) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless alveolar affricate /ts/. The forward shift in place and the affricate's sustained sibilant release distinguish it from a second plain stop, producing a compact but perceptible two-consonant ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QTS as an onset.
- QTZ (Q + TZ) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless alveolar lateral affricate /t͡ɬ/. Its forward place shift and lateral release distinguish the affricate from Q's posterior closure and from QTS's sibilant release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QTZ as an onset.
- QJ (Q + J) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced postalveolar affricate /dʒ/, creating a clear posterior-to-front transition from stop closure into an affricated release with voicing. The sequence remains distinct and manageable when both consonants are preserved. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QJ as an onset.
- QK (Q + K) and QG (Q + G) are not approved as coda clusters at this stage. The uvular stop /q/ followed by a velar stop places two closures close together in the posterior region, making the boundary and sequential release less reliably distinct than in Q followed by bilabial or alveolar stops. This is a current phonotactic decision, not a permanent prohibition; the combinations may be reconsidered if later phonetic testing or lexical evidence supports them.

- QF (Q + F) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless labiodental fricative, moving from a posterior closure to forward, sustained airflow constriction. The change in place and manner makes the two consonants perceptible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QF as an onset.
- QV (Q + V) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced labiodental fricative, moving from posterior closure to forward, sustained airflow with a transition into voicing. The change in place and manner gives the cluster a distinct contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QV as an onset.
- QTH (Q + TH) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless dental fricative, moving from posterior closure to a forward dental constriction. The stop-to-fricative transition is clear and manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QTH as an onset.
- QDH (Q + DH) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced dental fricative, moving from posterior closure to a forward dental constriction with a transition into voicing. The place and voicing changes preserve the two-consonant sequence. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QDH as an onset.
- QS (Q + S) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless alveolar sibilant, shifting from posterior closure to a sustained, high-frequency fricative at the front of the mouth. The sibilant release makes the second consonant readily perceptible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QS as an onset.
- QZ (Q + Z) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced alveolar sibilant, shifting from posterior closure to sustained front-of-mouth frication with voicing. The distinct manner and place transition keeps both components audible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QZ as an onset.
- QSH (Q + SH) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless postalveolar fricative, moving from posterior closure to a forward, sustained fricative. The change in manner and place gives the cluster a clear release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QSH as an onset.
- QZH (Q + ZH) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced postalveolar fricative, moving from posterior closure to sustained postalveolar frication with a transition into voicing. The two articulations remain distinct. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QZH as an onset.
- QCH (Q + CH) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless velar fricative /x/. Although the articulations are both posterior, a complete uvular closure followed by sustained velar frication gives a recognizable stop-to-fricative sequence; speakers should preserve the fricative rather than merge the two into one prolonged closure. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QCH as an onset.
- QGH (Q + GH) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiced velar fricative /ɣ/. The shift from complete uvular closure to sustained voiced velar frication distinguishes the components despite their neighboring posterior places. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QGH as an onset.
- QH (Q + H) is approved as a Formal-only two-consonant syllable coda cluster. The voiceless uvular stop releases into the voiceless glottal fricative, moving from oral closure to open glottal airflow. The broad place and manner transition gives the cluster a clear, breathy release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve QH as an onset.

- RS (R + S) is approved as a Formal-only two-consonant syllable coda cluster. Aethryn's tapped or rolled R transitions into the voiceless alveolar sibilant /s/. The liquid-to-fricative change preserves a distinct rhotic consonant before the sustained sibilant, producing a compact and recognizable ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve RS as an onset.
- RSH (R + SH) is approved as a Formal-only two-consonant syllable coda cluster. Aethryn's tapped or rolled R transitions into the voiceless postalveolar fricative /ʃ/. The shift from a resonant liquid to sustained postalveolar frication keeps both consonants perceptible and gives the ending a clear, slightly weightier contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve RSH as an onset.
- RZH (R + ZH) is approved as a Formal-only two-consonant syllable coda cluster. Aethryn's tapped or rolled R transitions into the voiced postalveolar fricative /ʒ/. The liquid-to-fricative transition is distinct, while the sustained voiced frication gives the coda a smooth but clearly articulated finish. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve RZH as an onset.
- LS (L + S) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar lateral approximant /l/ transitions into the voiceless alveolar sibilant /s/. The lateral-to-sibilant sequence is compact and readily distinguishable, with the sustained frication preserving the second consonant. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve LS as an onset.
- LZ (L + Z) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar lateral approximant /l/ transitions into the voiced alveolar sibilant /z/. The transition is articulatorily direct and perceptually distinct, with voicing giving it a different contour from LS. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve LZ as an onset.
- LSH (L + SH) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar lateral approximant /l/ transitions into the voiceless postalveolar fricative /ʃ/. The change in place and manner gives the sequence a distinct lateral-to-fricative contour without requiring an inserted vowel or extra syllable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve LSH as an onset.
- LZH (L + ZH) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar lateral approximant /l/ transitions into the voiced postalveolar fricative /ʒ/. The shift from lateral resonance to sustained voiced postalveolar frication keeps the two consonants distinguishable and creates a smooth, compact ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve LZH as an onset.
- NF (N + F) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar nasal /n/ transitions into the voiceless labiodental fricative /f/. The shift from nasal voicing and tongue-tip closure to sustained labiodental airflow keeps both consonants perceptible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NF as an onset.
- NV (N + V) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar nasal /n/ transitions into the voiced labiodental fricative /v/. The shift in place and manner preserves a distinct nasal-to-fricative sequence. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NV as an onset.
- NS (N + S) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar nasal /n/ transitions into the voiceless alveolar sibilant /s/. The shared alveolar region makes the movement direct, while the change from nasal resonance to sustained sibilance keeps the boundary clear. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NS as an onset.
- NZ (N + Z) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar nasal /n/ transitions into the voiced alveolar sibilant /z/. The shared place of articulation gives a smooth transition, and the change from nasal resonance to sustained voiced frication remains distinct. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NZ as an onset.
- NSH (N + SH) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar nasal /n/ transitions into the voiceless postalveolar fricative /ʃ/. The shift from nasal resonance to sustained postalveolar frication gives the coda a clear, weightier contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NSH as an onset.
- NZH (N + ZH) is approved as a Formal-only two-consonant syllable coda cluster. The alveolar nasal /n/ transitions into the voiced postalveolar fricative /ʒ/. The change from nasal resonance to sustained voiced postalveolar frication is distinct and manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NZH as an onset.
- MF (M + F) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal /m/ transitions into the voiceless labiodental fricative /f/. The neighboring labial articulations allow a compact transition, while the change from nasal voicing to sustained frication preserves both consonants. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MF as an onset.
- MV (M + V) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal /m/ transitions into the voiced labiodental fricative /v/. The neighboring labial articulations create a smooth transition, and the shift from nasal closure to sustained voiced frication remains perceptible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MV as an onset.
- MS (M + S) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal /m/ transitions into the voiceless alveolar sibilant /s/. The shift from lip closure to front-tongue sibilance is broad and gives the coda a distinct release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MS as an onset.
- MZ (M + Z) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal /m/ transitions into the voiced alveolar sibilant /z/. The broad shift from bilabial nasal closure to sustained alveolar frication keeps the two consonants distinct. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MZ as an onset.
- MSH (M + SH) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal /m/ transitions into the voiceless postalveolar fricative /ʃ/. The movement from lip closure to sustained postalveolar frication is clear and gives the coda a firm release. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MSH as an onset.
- MZH (M + ZH) is approved as a Formal-only two-consonant syllable coda cluster. The bilabial nasal /m/ transitions into the voiced postalveolar fricative /ʒ/. The broad place shift and change from nasal resonance to sustained voiced frication preserve both components. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve MZH as an onset.
- NGF (NG + F) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal /ŋ/ transitions into the voiceless labiodental fricative /f/. The shift from posterior nasal resonance to forward labiodental airflow is substantial and keeps the sequence distinct. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGF as an onset.
- NGV (NG + V) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal /ŋ/ transitions into the voiced labiodental fricative /v/. The posterior-to-forward place shift and sustained voiced frication give the coda a clear two-consonant contour. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGV as an onset.
- NGS (NG + S) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal /ŋ/ transitions into the voiceless alveolar sibilant /s/. The posterior-to-front shift from nasal resonance to sustained sibilance makes both consonants readily distinguishable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGS as an onset.
- NGZ (NG + Z) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal /ŋ/ transitions into the voiced alveolar sibilant /z/. The posterior-to-front place shift and transition into sustained voiced frication create a distinct ending. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGZ as an onset.
- NGSH (NG + SH) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal /ŋ/ transitions into the voiceless postalveolar fricative /ʃ/. The change from posterior nasal resonance to sustained postalveolar frication is clear and manageable. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGSH as an onset.
- NGZH (NG + ZH) is approved as a Formal-only two-consonant syllable coda cluster. The velar nasal /ŋ/ transitions into the voiced postalveolar fricative /ʒ/. The posterior-to-front place shift and sustained voiced frication keep the two components perceptible. Everyday eligibility remains open for later consideration; this current Formal-only status is not a permanent exclusion. This approval applies only to coda position and does not approve NGZH as an onset.
