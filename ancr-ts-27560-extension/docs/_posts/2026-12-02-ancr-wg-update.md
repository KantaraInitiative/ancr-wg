---
layout: post
title: "ANCR TS work group: update and status"
date: 2026-12-02 09:00:00 -0500
author: "ANCR Work Group, Kantara Initiative"
---

*Under review. Comments are welcome on the ANCR WG mailing list and on the calls.*

The ANCR TS-27560 Extension has been contributed to the work on ISO/IEC PWI 26689 as an implementation reference. This is a big milestone for the Consent Receipt, and it unblocks a lot of work that has been under way in the ANCR WG for a long time.

## 1. A well-known location for transparency

Draft v1.1 of the [IETF well-known location for transparency](https://github.com/KantaraInitiative/ancr-wg/tree/main/IETF%20-%20Well-Known%20Location) is posted on GitHub for review. It goes into review over the holidays, for submission to the IETF in January, and is aligned with the ISO contribution.

It proposes one fixed point of discovery, `/.well-known/transparency`, where any website can publish a Controller Identity Record: who is accountable, where they are established, and how to reach them about privacy. It can also point to the notices in effect. People need to see who will process their data, and find how and where, before processing begins.

## 2. Demo and transparency policy

We worked on a demo that the work group will run on its own pages, and discussed the [draft transparency policy](https://kantara.atlassian.net/wiki/spaces/WA/pages/2372304928). The policy is posted as a draft, and we are starting to work it over for the demo. It has not been adopted. Comments are welcome.

The scope is the work group. We are a community group, and we are the first to try our own specification: a notice, a record of who is accountable, and a receipt a person can keep. The aim is a demo that can contribute to the Kantara Initiative community. We will share what we learn, so that other groups can use it if they find it helpful. It is not a service, and we review the results in March 2027.

## 3. Council of Europe plenary

Big news for this work. At its 51st plenary in Strasbourg, 18 to 20 November, the Committee of Convention 108 [instructed its Secretariat](https://rm.coe.int/t-pd-2025-51rapabr-en/48802eefc6) to finalise the guide for implementing the Council of Europe model contractual clauses. It also asked for new work on how the clauses relate to other transfer instruments, "notably certification and code of conduct", and for engagement with stakeholders, "notably the EDPB and ISO". Outcomes are due at the June 2027 plenary.

The Committee also [welcomed](https://www.coe.int/en/web/data-protection/-/51st-plenary-meeting-of-the-consultative-committee-of-convention-108-t-pd-) the decision by the European Commission and the EDPB on approval of the clauses for onward transfers.

We see this as a path for our work to be considered for data transfer mechanisms: digital transparency by default, and the capacity for online digital consent.

## 4. Vocabulary

The vocabulary of the TS Extension has been prepared for submission to ISO through our liaison. With it comes a [Convention 108+ legal vocabulary](https://kantarainitiative.github.io/ancr-wg/ns/conv108plus/), a machine-readable legal model that we will offer to the [W3C Data Privacy Vocabularies and Controls Community Group](https://www.w3.org/community/dpvcg/) for discussion. It is the work group's own publication, not a W3C vocabulary. Its identifiers are not Council of Europe, W3C or ISO identifiers.

The vocabulary and the IETF draft will each be published as a Kantara report, alongside the Extension.

## 5. Machine-readable notice and consent receipt

We are now working on the new work item proposal for a machine-readable notice and consent receipt, in the ISO/IEC JTC 1/SC 27/WG 5 ad hoc group on PWI 26689. The group next meets on 10 December.

## Transparency by default, starting with our own group

The ANCR WG is working on transparency by default: a consented identity approach to work group policy and collaboration.

Getting involved in a group like ours means signing up, trying to understand a new virtual policy space, and then having enough confidence to engage, participate and possibly collaborate. So we are going to test the ANCR WG specifications on the ANCR WG wiki, with our own group first, and measure their effect on how people can participate. We aim to contribute what works to the wider Kantara Initiative community.

This involves creating a standard Controller Identity Record and a standard for machine-readable notice text, so that people can see what the rules are up front.

## Three documents for review

Three documents are open for review, and can be read side by side:

- The [ANCR Extension to ISO/IEC TS 27560:2023](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-ts-27560-extension): the records (in Kantara public comment until 24 December 2026, 15:00 ET).
- The [ANCR DPV Model Extension](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-dpv): the vocabulary and legal model, with machine-readable files under the work group's [provisional namespaces](https://kantarainitiative.github.io/ancr-wg/ns/).
- The [well-known location for transparency](https://github.com/KantaraInitiative/ancr-wg/tree/main/IETF%20-%20Well-Known%20Location), draft v1.1: where a controller publishes its record.

![One record, three documents: the ANCR Extension gives the structure, the ANCR DPV vocabulary the meaning, and the well-known location the address]({{ '/assets/images/ancr-three-documents.png' | relative_url }})

The vocabulary and the well-known location will each be published as a Kantara report alongside the Extension. Comments on all three are welcome now.

## Take part

The [ANCR Extension](https://github.com/KantaraInitiative/ancr-wg/tree/main/ancr-ts-27560-extension) is open for public comment until 24 December 2026, 15:00 ET; the vocabulary and the well-known location draft are open for review on the list and on GitHub. The next TS call is Wednesday 9 December, 1:00 pm ET. The Kantara annual general meeting is on 14 December, and work group officer elections follow in January. A work group event on transparency by default is planned for February 2027, with the date to be announced. Visit the [ANCR WG wiki](https://kantara.atlassian.net/wiki/spaces/WA/overview) to find out more.
