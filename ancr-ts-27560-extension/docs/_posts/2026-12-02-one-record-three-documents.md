---
layout: post
title: "One record, three documents: the ANCR Extension, the ANCR DPV vocabulary and the well-known location"
date: 2026-12-02 11:00:00 -0500
author: "ANCR Work Group, Kantara Initiative"
---

*Under review. Comments are welcome on the ANCR WG mailing list and on the calls.*

The ANCR Work Group has three documents open for review, and they are best read together. Each answers one question about the same record: what it contains, what its terms mean, and where to find it.

![One record, three documents: the ANCR Extension gives the structure, the ANCR DPV vocabulary the meaning, and the well-known location the address]({{ '/assets/images/ancr-three-documents.png' | relative_url }})

## The structure: the ANCR Extension

The [ANCR Extension to ISO/IEC TS 27560:2023](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-ts-27560-extension) (Release 1, v1.0 Release Candidate) specifies the records. The Controller Identity Record (3.1) states who the controller is, where it is established and how to reach it. The Notice Record (3.2) keeps each version of a notice. The Notice Receipt (3.3) records that a specific notice version was presented to a person at a stated time. The Notice Event Log (3.5) records what happened to notices and receipts over time. The Extension is in Kantara public comment until 24 December 2026, 15:00 ET.

## The meaning: the ANCR DPV vocabulary

A record is only comparable if its terms mean the same thing everywhere. The [ANCR DPV Model Extension](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-dpv) maps the fields of the Extension to terms of the W3C Data Privacy Vocabulary, and anchors them to a legal model of the modernised Convention 108. Its machine-readable files are published under the work group's [provisional namespaces](https://kantarainitiative.github.io/ancr-wg/ns/). It is the work group's own draft, not a W3C, Council of Europe or ISO publication. Where it and the Extension differ, the Extension governs.

## The location: /.well-known/transparency

A record nobody can find does not help. The [well-known location draft](https://github.com/KantaraInitiative/ancr-wg/tree/main/IETF%20-%20Well-Known%20Location) (v1.1, not yet submitted to the IETF) defines one fixed address, `/.well-known/transparency`, under RFC 8615. A controller publishes its controller record there, and anyone can retrieve it without signing in, before any personal data is asked for. The draft calls the record the Controller Identification Record; the group will settle one name across the documents.

## How they fit together

A person receives a notice receipt. The receipt points to the notice version they were shown. The notice version points to the controller's record. The controller's record sits at a fixed address on the controller's own site. And every term along that chain has a defined meaning that a machine can read.

Take one piece away and the chain breaks. Without the structure, there is nothing to hold. Without the vocabulary, two receipts cannot be compared. Without the location, software cannot find who is accountable.

## Why it matters

- A person can see who is accountable before giving any information, and keep evidence of what they were told.
- Software acting for a person can do the same on any site, without a separate integration for each one.
- A regulator or researcher can retrieve the same record from many controllers and compare them.
- Everything rests on published standards: ISO/IEC TS 27560:2023, RFC 8615 and the W3C Data Privacy Vocabulary.

## Take part

Comment on the Extension through the Kantara public review before 24 December 2026. The vocabulary and the well-known location draft will each be published as a Kantara report alongside the Extension. Comments on both are welcome now, on the ANCR WG mailing list, on GitHub, and on the calls.
