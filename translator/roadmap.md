# Aethryn Translator Roadmap

## Goal

Build a Windows-friendly English–Aethryn translator alongside language development. The first useful version should support a coherent subset of Everyday Aethryn, then expand to Formal constructions as the grammar is approved.

## Design principles

- Data-driven: vocabulary and grammar rules live in structured data, not hard-coded translation logic.
- Versioned: translator data corresponds to a documented specification revision.
- Honest about ambiguity: do not fabricate a translation when a word, marker, or construction is unresolved.
- Explainable: show root breakdown, affixes, particles, grammatical roles, and alternative interpretations.
- Bidirectional development: English-to-Aethryn practice should help the user learn the language; Aethryn-to-English should expose the underlying structure.
- Register-aware: Everyday and Formal modes share language data but apply different optionality and precision rules.

## Suggested data resources

- `roots.json`: root spelling, pronunciation, central meaning, extensions, status.
- `affixes.json`: prefixes/suffixes, scope, attachment rules, register availability, status.
- `particles.json`: standalone particles, scope, position, arguments, status.
- `pronouns.json`: pronoun inventory and number/person distinctions.
- `grammar.json`: clause structure, role marking, word order, agreement, scope, temporal rules.
- `examples.json`: approved example sentences with morpheme-by-morpheme glosses.
- `tests/`: regression cases for every approved rule and known ambiguity.

## Development phases

1. **Specification baseline:** preserve approved decisions and unresolved questions in this repository.
2. **Orthographic and lexical audit:** transfer glyph references; finalize spelling conventions; validate the initial root list.
3. **Everyday core:** establish basic nouns, pronouns, action/state vocabulary, SVO clauses, number, negation, questions, and simple modifiers.
4. **First translator:** implement tokenizer, lexicon lookup, morphological analysis, simple clause assembly, and ambiguity reporting.
5. **Formal grammar:** add role markers, temporal blocks, nested propositions, discourse references, and advanced modality as forms are approved.
6. **Learning tools:** add examples, explanations, vocabulary practice, and user-editable lexicon support.

## Non-goals for the first version

- Do not attempt to translate arbitrary English perfectly before Aethryn's core vocabulary and grammar exist.
- Do not silently select among unresolved forms.
- Do not treat provisional roots or historical draft suffixes as canonical.
