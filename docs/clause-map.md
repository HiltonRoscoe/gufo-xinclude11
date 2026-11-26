# Clause-to-phase map

XML Inclusions (XInclude) Version 1.1, W3C Candidate Recommendation 30 June 2015. Tracks `https://www.w3.org/TR/2015/CR-xinclude-11-20150630/`.

This work stops. The Candidate Recommendation is recorded and not axiomatized. No class is declared for include, fallback, or parse. XInclude 1.0 is a Recommendation and is not the tracked document. It is not encoded in this repository. The board pin is unchanged.

## Pinned copy

| Document | File | Why it is here |
|---|---|---|
| XInclude 1.1, Candidate Recommendation 30 June 2015 | `references/CR-xinclude-11-20150630.html` | The tracked document |

XInclude 1.0 is not pinned. The status section names it by the undated latest-version address, and pinning that Recommendation would put a second document's headings into the extractor. The Working Draft of 16 December 2014 and the requirements note are not pinned. They are not tracks.

## How this ontology refers to others

The choice is written here and in the spine comment, before any axiom. There is no axiom. `ontology/references.ttl` holds the citation record. It imports the citation vocabulary. The spine does not. The spine imports gUFO and markup only.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| This Candidate Recommendation | Recorded. Not axiomatized | The clause map and `ontology/references.ttl`. No `modeledEdition` on this ontology |
| XInclude 1.0 Recommendation | Citation. Not tracks. Not encoded | `ontology/references.ttl` |
| XInclude 1.1 Working Draft 16 December 2014 | Citation. Not tracks | `ontology/references.ttl` |
| Infoset, Second Edition, 4 February 2004 | Owner exists. Not imported | `https://hiltonroscoe.com/ns/gufo/infoset#`, gufo-infoset `79df01ee3c2f90f9bda295dac64bb0a4145d7ff6`. The cited edition is the modeled edition. The owner is not used, because this draft is not axiomatized |
| XML Base, 27 June 2001 | Owner exists. Citation. Not imported | `https://hiltonroscoe.com/ns/gufo/xmlbase#`, gufo-xmlbase `01ead489206f6b923d4df7862adb85e6eabaf094`, models the Second Edition of 28 January 2009 |
| XPointer Framework and element() scheme, 25 March 2003 | Owner exists. Citation. Not imported | `https://hiltonroscoe.com/ns/gufo/xptr#`, gufo-xpointer `09cb8e4849864d4271ba3c8f3dcdc2a702e3b643`. That ontology also models the xmlns() scheme of the same date. This bibliography does not cite the xmlns() scheme |
| XPointer xpointer() scheme, Working Draft 19 December 2002 | Citation. Not a Recommendation. Not encoded | `ontology/references.ttl`. The XPointer ontology does not encode it |
| XML 1.0 (Third Edition), 4 February 2004 | Citation. Not imported | `https://hiltonroscoe.com/ns/gufo/xml#` models the Fifth Edition, 26 November 2008 |
| XML 1.1, 4 February 2004 | Citation. Not imported | `https://hiltonroscoe.com/ns/gufo/xml11#` models the Second Edition, 16 August 2006 |
| Namespaces in XML, 14 January 1999 | Citation. Not imported | `https://hiltonroscoe.com/ns/gufo/xmlns#` models the Third Edition, 8 December 2009 |
| Namespaces in XML 1.1, 4 February 2004 | Citation. Not imported | `https://hiltonroscoe.com/ns/gufo/xmlns11#` models the Second Edition, 16 August 2006 |
| RFC 2119, RFC 3629, RFC 2396, RFC 2732, RFC 3023, RFC 3987, RFC 4288, RFC 5147, Unicode 4.0 | Citation. Not imported | `ontology/references.ttl`. No second class for a URI, an IRI, a media type, or a character |

Application conformance allows XML 1.0 with Namespaces in XML, or XML 1.1 with Namespaces in XML 1.1. That is an alternative. Neither pair is imported.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None as classes. The spine imports gUFO and markup only. Every extractor leaf is recorded. This work stops |

No later phase. Include, fallback, and parse stay unaxiomatized.

## Leaves

A section with no child is a leaf. A parent is a leaf when its opening has a provision row. The pinned harness extractor classifies uppercase RFC 2119 words. This Candidate Recommendation spells those words in lowercase, so `ontology/provisions.tsv` is empty. The sentences are still not given a class. Every leaf is `recorded` with one rationale: the tracked document is the Candidate Recommendation of 30 June 2015, and this work stops.

Section ids are the extractor ids. The edition puts the anchor inside the heading, so the extractor uses the slug of the title, or the last id that occurs before the heading. That is why section 3 is `dt-recoverable-error`, appendix B is `XPElement`, and appendix C is `XHTML`. The deleted C.5 has no heading in the pin, so it is not a section. Titles keep the extractor's leading spaces.

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

| Clause id | Title | Leaf | Normative |
|---|---|---|---|
| `xml-inclusions-xinclude-version-1-1` |   XML Inclusions (XInclude) Version 1.1 | no | yes |
| `w3c-candidate-recommendation-30-june-2015` |   W3C Candidate Recommendation 30 June 2015 | yes | yes |
| `abstract` |   Abstract | yes | yes |
| `status-of-this-document` |   Status of this Document | yes | yes |
| `w3c_process_revision` |   Table of Contents | no | yes |
| `appendices` |   Appendices | yes | yes |
| `1-introduction` |   1 Introduction | no | yes |
| `1-1-relationship-to-xlink` |   1.1 Relationship to XLink | yes | yes |
| `1-2-relationship-to-xml-external-entities` |   1.2 Relationship to XML External Entities | yes | yes |
| `1-3-relationship-to-dtds` |   1.3 Relationship to DTDs | yes | yes |
| `1-4-relationship-to-xml-schemas` |   1.4 Relationship to XML Schemas | yes | yes |
| `1-5-relationship-to-grammar-specific-inclusions` |   1.5 Relationship to Grammar-Specific Inclusions | yes | yes |
| `2-terminology` |   2 Terminology | yes | yes |
| `dt-recoverable-error` |   3 Syntax | no | yes |
| `3-1-xi-include-element` |   3.1 xi:include Element | no | yes |
| `3-1-1-the-xpointer-and-fragid-attributes` |   3.1.1 The xpointer and fragid attributes | yes | yes |
| `3-2-xi-fallback-element` |   3.2 xi:fallback Element | yes | yes |
| `4-processing-model` |   4 Processing Model | no | yes |
| `dt-included-items` |   4.1 The Include Location | no | yes |
| `dt-include-location` |   4.1.1 Escaping of  href  attribute values | yes | yes |
| `dt-IRI` |   4.1.2 Using XInclude with Content Negotiation | yes | yes |
| `4-2-included-items-when-processing-xml` |   4.2 Included Items when processing XML | no | yes |
| `dt-inclusion-target` |   4.2.1 Document Information Items | yes | yes |
| `4-2-2-multiple-nodes` |   4.2.2 Multiple Nodes | yes | yes |
| `4-2-3-range-locations` |   4.2.3 Range Locations | yes | yes |
| `dt-partially-selected` |   4.2.4 Point Locations | yes | yes |
| `4-2-5-element-comment-and-processing-instruction-information-items` |   4.2.5 Element, Comment, and Processing Instruction Information Items | yes | yes |
| `4-2-6-attribute-and-namespace-declaration-information-items` |   4.2.6 Attribute and Namespace Declaration Information Items | yes | yes |
| `4-2-7-inclusion-loops` |   4.2.7 Inclusion Loops | yes | yes |
| `4-3-attribute-copying-when-processing-xml` |   4.3 Attribute Copying when processing XML | yes | yes |
| `4-4-included-items-when-processing-text` |   4.4 Included Items when processing text | yes | yes |
| `4-5-included-items-for-other-values-of-parse` |   4.5 Included Items for other values of  parse   | yes | yes |
| `4-6-fallback-behavior` |   4.6 Fallback Behavior | yes | yes |
| `4-7-creating-the-result-infoset` |   4.7 Creating the Result Infoset | no | yes |
| `dt-include-parent` |   4.7.1 Unparsed Entities | yes | yes |
| `4-7-2-notations` |   4.7.2 Notations | yes | yes |
| `4-7-3-references-property-fixup` |   4.7.3   references  Property Fixup | yes | yes |
| `4-7-4-namespace-fixup` |   4.7.4 Namespace Fixup | yes | yes |
| `4-7-5-base-uri-fixup` |   4.7.5 Base URI Fixup | yes | yes |
| `4-7-6-language-fixup` |   4.7.6 Language Fixup | yes | yes |
| `4-7-7-properties-preserved-by-the-infoset` |   4.7.7 Properties Preserved by the Infoset | yes | yes |
| `5-conformance` |   5 Conformance | no | yes |
| `5-1-markup-conformance` |   5.1 Markup Conformance | yes | yes |
| `5-2-application-conformance` |   5.2 Application Conformance | yes | yes |
| `5-3-xml-information-set-conformance` |   5.3 XML Information Set Conformance | yes | yes |
| `a-references` |   A References | yes | yes |
| `XPElement` |   B References (Non-Normative) | yes | no |
| `XHTML` |   C Examples (Non-Normative) | no | no |
| `c-1-basic-inclusion-example` |   C.1 Basic Inclusion Example | yes | no |
| `c-2-textual-inclusion-example` |   C.2 Textual Inclusion Example | yes | no |
| `c-3-textual-inclusion-of-xml-example` |   C.3 Textual Inclusion of XML Example | yes | no |
| `c-4-fragment-inclusion-example` |   C.4 Fragment Inclusion Example | yes | no |
| `w002-description` |   C.6 Textual Inclusion Examples with RFC5147 Fragment Identifiers | yes | no |
| `c-7-attribute-copying-examples` |   C.7 Attribute Copying Examples | yes | no |
| `wombat` |   C.8 Fallback Example | yes | no |
