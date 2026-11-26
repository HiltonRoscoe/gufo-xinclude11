# gUFO-XInclude 1.1

A gUFO specification record. Namespace `https://hiltonroscoe.com/ns/gufo/xinc#`. Turtle prefix `xinc`. Both are the board values for `gufo-xinclude11`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

XML Inclusions (XInclude) Version 1.1, W3C Candidate Recommendation 30 June 2015. Tracks `https://www.w3.org/TR/2015/CR-xinclude-11-20150630/`. Pinned in `references/CR-xinclude-11-20150630.html`.

This work stops. The Candidate Recommendation is not axiomatized. No class is declared for include, fallback, or parse. The spine imports gUFO and markup only.

XInclude 1.0 is a Recommendation. The status section names it by an undated latest-version address. It is not the tracked document and it is not encoded here.

The infoset, XML Base, and XPointer owners exist and are not imported. The citation record is `ontology/references.ttl`. A reasoned spine does not import the citation vocabulary.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `xinc:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned Candidate Recommendation
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl Phase 1 examples. Empty
ontology/references.ttl        citation record. Not loaded by the reasoner
ontology/clauses.ttl           leaf manifest of the pinned draft
ontology/coverage.ttl          one Coverage- entry per leaf, each recorded
ontology/extracted-manifest.txt
ontology/provisions.tsv
cq/                            competency-question catalog the gate executes
docs/clause-map.md             the draft date, and the statement that this work stops
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The clause map is written before any class. This repository adds no class.
