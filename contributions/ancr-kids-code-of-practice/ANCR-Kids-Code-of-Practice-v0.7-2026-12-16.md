# ANCR Kids Transparency Code of Practice: Age Assurance and AI

In development for the EU KIDS Act and Council of Europe Convention 108+. Draft for discussion, contributed by Mark Lizar, stewarded by Global Privacy Rights

December 2026

# Status

*Note: this is a draft, shared to socialise a transparency by default code of practice. It uses the proposed EU KIDS Act as a case study.*

This is a draft voluntary code of practice. It sets out what a person, a guardian and a young person are told before age assurance, and what they keep afterwards.

It is written to be offered as a code of conduct at Union level under Article 23 of the proposed Regulation on the protection of minors online (COM(2026) 681, the EU KIDS Act), once that Regulation is adopted, so that providers of AI companions and general conversational chatbots can rely on it under Article 14(3). It is also written as a set of defaults for the transparency profile being developed in ISO/IEC PWI 27138, so that it applies in any jurisdiction, not only in the Union.

Nothing in this code is a requirement of law and it is written in anticipation of this Regulation and the intention for a codes of practice which the Commission proposes with the Kids Act.

# 1 Scope

This code (is a draft example) as it applies to:

- providers of services and systems that use age assurance before access, including AI companions, general conversational chatbots, online games, social networking and video-sharing services;
- providers of age assurance solutions and of proof of age attestations, and any entity acting with them;
- providers of operating systems that share an age signal;
- providers of tools for guardians.

It applies from the first contact with the service, before any personal data are processed for age assurance and before the person is identified.

It does not specify an age assurance method, an assurance level or a certification scheme. Those are set by ISO/IEC 27566-1 NWIP and, in the Union, by the EU Age Verification Scheme. This code sets what is disclosed and recorded around them using ISO/IEC 29184 Online privacy notice and consent standard.

# 2 References

- ISO/IEC 29184:2020, Online privacy notices and consent
- ISO/IEC 29100:2024, Privacy framework
- ISO 31700-1:2023, Privacy by design for consumer goods and services, Part 1
- ISO/IEC 27566-1:2025, Age assurance systems, Part 1: Framework
- ISO/IEC TS 27560:2023, Consent record information structure

Under development, and not relied on for conformance: ISO/IEC PWI 27138 (transparency profile) and ISO/IEC PWI 26689 (notice and consent records, with age assurance as its first application).

# 3 Terms

point of notice  
the point where the notice is presented before age assurance or access proceeds, and where the notice receipt is presented back on return

notice record  
the published content of each version of the notice, at a stable address, kept after it is replaced

notice receipt  
the record the person, or the guardian, keeps of the notice version presented, the time, and the decision taken

controller identification record  
the published record that identifies each party in the chain, resolvable before any request

notice event log  
the append-only log of notice changes and receipts issued

guardian  
a person holding parental responsibility over a minor under the applicable law

educator  
a person acting for an educational establishment under its mandate, without parental responsibility

age band rule  
the age bands an instrument sets, and what each band permits

processor  
a party that processes personal data on behalf of a party in the chain, on its instructions, without deciding the purposes

sub-processor  
a processor engaged by another processor, with the prior authorisation of the party it ultimately acts for, and bound by the same obligations

agent  
a person or system acting for the person, such as a guardian, a delegate or a personal AI

Processors and sub-processors act for the parties in the chain, and each is named in the notice by its controller identification record. An agent acts for the person: the agent receives the notice and holds the receipt, and is never named as a party in the chain. An educator acts for the establishment, not for the young person. An AI system is placed by whom it acts for: on a provider’s instructions it is a processor; where it decides the purposes it is a controller; acting for the person, it is an agent.

# 4 Principles

P1. Transparency before identification. The person learns who is asking, why, and under what rule, before anything is learned about the person.

P2. One notice for the whole chain. Every party that takes part in the age assurance is named in one notice at the point of notice.

P3. Declining costs nothing more. Declining is treated as not meeting the threshold, is recorded with the same evidence as proceeding, and sends no request to an age assurance provider.

P4. The person keeps the evidence. A notice receipt is offered after age assurance or after declining.

P5. Nothing about age in the record. No receipt or published record holds an age, date of birth, age band, outcome, document or biometric data, or an identifier that links visits.

P6. Both the guardian and the minor are told. When a guardian acts, the guardian receives the full notice and the minor is told, in a form they can understand, that the guardian’s controls are in use.

P7. Children’s records are not for AI. A child’s interactions and records are not used to train AI systems, and prior interactions are not reused by default.

P8. The record is enough. The receipt alone is enough to complain about an outcome or to withdraw consent, without further identification.

![Figure 1: The sequence at the point of notice](media/image1.png)

*Figure 1: The sequence at the point of notice*

# 5 Commitments

Each commitment is a specific measure that is evidenced.

| No. | Measure | Evidence |
|----|----|----|
| C1 | Publish a controller identification record for every party in the age assurance chain, resolvable before any request | The records at their published addresses |
| C2 | Present one notice at the point of notice, before any personal data are processed for age assurance, naming each party, the threshold and the rule that sets it, the data processed and what each party keeps, whether the solution is on the applicable official list, how to decline, and how to complain | The notice record, by version |
| C3 | Present the notice in a form minors can understand, and in full to any guardian | Both forms in the notice record |
| C4 | Publish each notice version in machine-readable form at a stable address, keep earlier versions available, and log every change | The notice event log |
| C5 | Treat declining as not meeting the threshold; record it with the same evidence as proceeding; send no request to an age assurance provider | Receipts for both decisions |
| C6 | Offer a notice receipt after age assurance or after declining, holding the notice version, time, parties, threshold and rule, decision, and the complaint and withdrawal route, and nothing listed in P5 | A sample receipt, and the receipt specification |
| C7 | Accept the receipt alone for a complaint about the outcome and for withdrawal of consent to share an age signal | The complaint and withdrawal procedure |
| C8 | Where a guardian acts, record the guardian’s role and the category of their authority, give the receipt to the guardian, and tell the minor when the guardian’s controls are in use; log each activation | The guardian notice, the minor’s notice, the activation log |
| C9 | Where an educator acts, act only under the establishment’s mandate; the establishment keeps the record as controller, and the receipt goes to the guardian or the young person, never to the educator | The establishment’s mandate and record |
| C10 | Do not reuse information from a minor’s prior interactions by default, and state the default in the notice | The notice record; the system setting |
| C11 | Do not use a child’s interactions or records, or school records, to train AI systems; state the restriction in the notice and carry it into every receipt | The notice record; receipts; the training data statement |
| C12 | Publish no record that could show a minor is involved or a guardian is acting | Review of public records |

# 6 Defaults

PWI 27138, IT CoP Profile (Internet Transparency Code of Practice) identifies parameters and leaves their values to a code of practice. For the age assurance purpose, this code sets the following values.

| Parameter | Default under this code |
|----|----|
| Timing of notice | Before any personal data are processed for age assurance, and before identification |
| Parties named | Every party in the chain, by controller identification record |
| Threshold source | The instrument and provision that set the threshold, stated in the notice |
| Age bands | As set by the applicable instrument (section 7), stated in the notice |
| Decline | Equal to not meeting the threshold; no request sent |
| Receipt holder | The person; the guardian below the age the instrument sets for guardian control; the young person within their own band |
| Receipt content | Notice version, time, parties, threshold and rule, decision, complaint and withdrawal route |
| Never recorded | Age, date of birth, age band, outcome, document or biometric data, linking identifier |
| Prior interaction reuse | Off for minors |
| AI training on children’s and school records | Not permitted |
| Minor informed of guardian controls | Always, at activation and on return |
| Publication | Machine-readable, stable address, versions kept, changes logged |
| Public records | None that could indicate a minor or a guardian |

# 7 Roles and age bands

| Role | Acts on | Holds the receipt |
|----|----|----|
| The person | Their own authority | Yes |
| Guardian | Parental responsibility under the applicable law | Below the age the instrument sets for guardian control |
| Educator | The establishment’s mandate, within its scope | No; the establishment holds the record, and the guardian or young person holds the receipt |
| Young person | Their own authority, within their band | Yes, without the guardian where the instrument allows |

The age bands are set by the instrument that applies, not by this code. Under the proposed EU KIDS Act, for example: a minor is a person under 18; a child under 13 reaches an AI companion or general conversational chatbot only through tools for guardians; guardians may set up limited accounts on some services from 13 to 14; accounts on those services open at 15. When a young person reaches a new band, they receive their own notice and receipt, and the guardian’s receipt is superseded for that purpose.

![Figure 2: Who holds the receipt, by age band](media/image2.png)

*Figure 2: Who holds the receipt, by age band (example: proposed EU KIDS Act)*

# 8 Adherence, reporting and review

A provider adheres by stating this code, by identifier and version, in the authority statement of its notice, so that every receipt names the code it was issued under.

Adherents report once a year, without personal data: the notice versions published, the number of receipts issued, the share of declines, the complaints received and how they were resolved, and the changes made to the notice. Reporting is proportionate to the size of the provider.

The code is reviewed every year, and when the applicable law or the referenced standards change. Each version is published and kept available.

# 9 Mapping

| Commitment | Proposed EU KIDS Act | PWI 27138 (proposed) | Standard |
|----|----|----|----|
| C1 | Art. 28(2) (parties acting with the provider) | Disclosure of the accountable organization | ISO/IEC 29100; PWI 26689 |
| C2 | Art. 27, 28; Art. 29(5) | Content and location of the information | ISO/IEC 29184 |
| C3 | Art. 18(1); Art. 20(1)(a) | Accessible information | ISO/IEC 29184; ISO 31700-1 |
| C4 | Art. 30(1) (lists in machine-readable form) | Persistent, versioned, resolvable references, with a change log | ISO/IEC 29184 |
| C5 | Art. 28(2) | Protection against shifting burdens onto the person | ISO/IEC TS 27560 |
| C6 | Art. 28(1) to (3) | Record of each notice event, and a receipt the person keeps | ISO/IEC TS 27560; PWI 26689 |
| C7 | Art. 29(5), 29(6) | Rights access point without identification | ISO/IEC 29184 |
| C8 | Art. 14(1)(d); Art. 20(1), 20(2); Art. 26 | Rights access point; record of each notice event | PWI 26689 (representative role) |
| C9 | None | Scope of disclosure | ISO/IEC 29100 |
| C10 | Art. 14(1)(b) | Disclosure of any restriction of a right or control | ISO/IEC 29184 |
| C11 | Art. 28(2) (no further processing) | Scope of disclosure | ISO/IEC 29100 |
| C12 | Art. 28(1) | Proportion to privacy risk and category of PII | ISO/IEC 27566-1 |

# 10 Open points for discussion

1.  Whether C11 should extend to all minors’ interactions, or stay with children’s and school records.
2.  Whether the code covers age assurance providers directly, or only through the services that rely on them.
3.  How adherence is verified beyond self-declaration, and by whom.
4.  Who would convenes the drafting group, once the Regulation is adopted and the Commission invites codes under Article 23.
