---
layout: post
title: "Giving notices a vocabulary"
date: 2026-12-02 10:00:00 -0500
author: "ANCR Work Group, Kantara Initiative"
---

*Under review. Comments are welcome on the ANCR WG mailing list and on the calls.*

A notice receipt is only as useful as the words inside it. If one controller records a purpose as "analytics" and another as "service improvement", a person holding both receipts cannot compare them, and neither can a regulator. A record structure says where things go. A vocabulary says what they mean.

The [ANCR Extension for ISO/IEC TS 27560:2023](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-ts-27560-extension), now in Kantara public comment and IPR review until 24 December 2026, fixes the structure. Clause 7 sets out the four records: the Controller Identity Record, the Notice Record, the Notice Receipt and the Notice Event Log. Clause 7.3.3 gives a vocabulary for the type of notice, Annex C gives the lawful bases with their rights and obligations, and 7.4 lists the events a notice can go through.

What is still missing is a shared, machine-readable set of identifiers for all of these, so that two systems reading the same receipt agree on what each field and value means.

## Why extend DPV

The W3C Data Privacy Vocabularies and Controls Community Group already publishes the Data Privacy Vocabulary (DPV), including a guide to consent records and receipts under ISO/IEC TS 27560:2023. Much of what a notice needs is there: purposes, personal data categories, legal bases, recipients.

The Extension also needs terms for its own notice and evidence concepts: a notice version bound to an integrity hash, a receipt held by a person who has not been identified, notice events such as a material change, and a lawful basis that is unresolved. Where no basis other than consent is asserted and no authorization exists, the exchange is recorded as unresolved and is never defaulted to consent (7.2.2).

So the approach is to extend DPV rather than replace it: reuse its terms where they fit, and propose new terms only where DPV has none, labelling each one as a proposal. That extension is Notice Transparency Capability (NTC). It is the work group's own publication, not a W3C vocabulary, and its proposed terms are labelled as proposals until they are adopted.

## Where the work is

![One record, three documents: the ANCR Extension gives the structure, the ANCR DPV vocabulary the meaning, and the well-known location the address]({{ '/assets/images/ancr-three-documents.png' | relative_url }})

The starting point is the ANCR DPV Model Extension, a draft in the [ANCR WG repository](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-dpv), with its machine-readable files under the work group's [provisional namespaces](https://kantarainitiative.github.io/ancr-wg/ns/). It is open for review now, and can be read alongside the Extension and the [well-known location draft](https://github.com/KantaraInitiative/ancr-wg/tree/main/IETF%20-%20Well-Known%20Location), which says where a controller publishes its record. It expresses the Extension's records in DPV terms and anchors them to the modernised Convention 108. The NTC term table, version 1.0, now gives 187 terms, covering the fields of clause 7, the Annex C values, the 7.3.3 notice types and the 7.4 events. It will be published as a Kantara report, alongside the Extension. Where the namespace lives and who maintains it is still open: the options include the Kantara namespace, an IANA registration and the W3C DPV group.

## How to take part

Comment on the Extension through the Kantara public review before 24 December 2026: one comment through the public comment form, or several on the comment template, sent to staff@kantarainitiative.org with the subject "ANCR TS-27560 COMMENT SUBMISSION". Comments on the vocabulary are welcome on the ANCR WG mailing list and on the calls, every other Wednesday at 1:00 pm ET.

A vocabulary is where interoperability is won or lost. We would like as many implementers as possible to help write it.
