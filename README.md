# Aethryn

Aethryn is an original constructed language being developed as both a precise, concept-oriented communication system and a practical language for character dialogue and role-play.

This repository is the canonical, version-controlled home for its design documents. The goal is to preserve approved decisions, distinguish them from proposals, and support a future English–Aethryn translator.

## Design principles

- **Usability and precision together:** Everyday speech should be natural and learnable; Formal speech should support greater conceptual and grammatical precision.
- **Shared foundation:** Everyday and Formal Aethryn share the same alphabet, core vocabulary, and underlying grammar.
- **Explicit status tracking:** A proposal is not a rule until approved. Documents label decisions as approved, provisional, or unresolved.
- **No silent rule changes:** Revisions must be recorded in the decision log and changelog.
- **Data-driven implementation:** The future translator should use structured vocabulary and grammar data so approved language changes do not require rewriting the application.

## Registers

- **Everyday:** conversational, context-sensitive, generally SVO, and avoids obligatory marking when context is sufficient.
- **Formal:** allows more flexible word order and explicit markers for semantic roles, temporal structure, reference, and fine conceptual distinctions.

Formal speech is not simply more elaborate pronunciation; its defining feature is greater grammatical and semantic precision.

## Repository guide

- [Canonical specification](SPECIFICATION.md)
- [Decision log](decisions/decision-log.md)
- [Phonology and orthography](phonology/phonology.md)
- [Grammar overview](grammar/core-grammar.md)
- [Temporal grammar](grammar/temporal-system.md)
- [Discourse references and event groups](grammar/references-and-events.md)
- [Vocabulary status](vocabulary/README.md)
- [Translator roadmap](translator/roadmap.md)
- [Changelog](CHANGELOG.md)

## Decision status

- **Approved:** explicitly accepted by the user; part of the current design.
- **Provisional:** a working proposal or draft that still needs review.
- **Unresolved:** no final decision or form has been selected.

The absence of a written marker or word form does not mean the underlying concept has been rejected. Many grammatical distinctions are approved at the conceptual level while their Aethryn forms and exact syntax remain to be designed.

## Current scope

The repository begins with a consolidated record of decisions available at the time of initialization. The alphabet has 34 approved characters (6 vowels and 28 consonants). All 13 current JPEG reference sheets are committed under `artwork/`, including the Q and TZ expansion sheet. Transcription of glyph construction details remains unfinished. Most grammatical marker spellings and much of the lexicon remain unfinished.

## Contribution and revision policy

Before changing an approved rule:
1. Identify the existing rule and its dependencies.
2. Explain the proposed change and any conflicts.
3. Obtain explicit approval.
4. Update the relevant specification and decision log.
5. Record the change in `CHANGELOG.md`.

Do not silently convert examples or proposals into canonical vocabulary or grammar.
