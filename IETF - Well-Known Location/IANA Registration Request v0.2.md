# IANA registration request: well-known URI

Draft v0.2 for work group review, 25 December 2026. Not filed.

Comments: [ANCR wiki, Comments: IETF well-known location](https://kantara.atlassian.net/wiki/spaces/WA/pages/2403008529). See W12 (name) and W16 (IANA section).

**Where it goes:** a new issue at <https://github.com/protocol-registries/well-known-uris/issues/new/choose>, using "Registration Request". Email to wellknown-uri-review@ietf.org also works. Either one is public, and counts as a contribution to the IETF.

## Before filing

- [ ] The group has agreed the name: `controller-transparency` (first choice) or `controller-identification` (backup)
- [ ] The group has agreed the field name, and the Extension and the draft use the same one
- [ ] Kantara has published a fixed version of the specification that uses the agreed name
- [ ] Kantara agrees to be named as change controller
- [ ] The person filing is named, with a contact address

## Request

**Title:** Registration request: controller-transparency

**Confirmations on the form**

- The requirements in RFC 8615, section 3.1, have been read.
- The registry was checked on 25 December 2026. No current value meets this need. Check again on the day of filing.
- The specification is published by Kantara Initiative at a fixed address for this version.

**Details**

- URI suffix: controller-transparency
- Change controller: Kantara Initiative ANCR Work Group
- Specification document(s): Well-Known URI for Controller Transparency Records, v1.2, [ADDRESS OF THE PUBLISHED VERSION]
- Status: provisional

**Additional information**

The URI returns a Controller Identification Record: a JSON object that says which organization is accountable for personal data at that origin, where it is established, and how to reach it about privacy. A person, or software acting for them, can read it before giving any personal data.

- URI scheme: https only, default port
- Media type: application/json or application/ld+json
- Scope: the origin the record is retrieved from, and no other
- Method: GET, without authentication or cookies
- Security and privacy considerations: sections 5 and 6

Related entries were considered. `security.txt` gives a contact for reporting vulnerabilities. `gpc.json` states support for a preference signal. `openid-configuration` and `uma2-configuration` describe protocol endpoints. None identifies the controller accountable for personal data.

The specification is maintained by the ANCR Work Group of Kantara Initiative, a non-profit industry association. The group's documents are published at <https://github.com/KantaraInitiative/ancr-wg>. Kantara's UMA Work Group is the change controller for `uma2-configuration`.

Implementation: one record is live today, at an earlier location used for testing (`/.well-known/transparency`).

## Check against IANA's checklist

| Requirement | Status |
|:--|:--|
| Suffix, change controller and specification given | Specification address missing |
| Suffix not already registered | Yes, 25 December 2026 |
| Valid as a single path segment | Yes |
| Specific, and not a single common word | Yes |
| Specification is public and stable | No. Needs a fixed Kantara version |
| Defines the value as a well-known URI | Yes, once the name is changed |
| Format, media types and scheme defined | Yes, sections 3.1 and 3.3 |
| Says what the information applies to | Yes, section 3.2 |
| Considers security | Yes, section 5 |
| Status is right | Yes. Provisional, until it is final or widely used |

## Name shortlist

For the group. Not part of the request.

1. **First choice:** `controller-transparency`. It says whose transparency it is, and fits what the file returns.
2. **Backup:** `controller-identification`. It matches the name of the record. If it is used, change the title and the suffix above, and use the same name in the specification.
3. **Considered, not recommended:** `privacy-notice` and `open-notice`. The file returns the controller's record, not a notice, and a misleading name is a reason for refusal.

None of these was in the registry on 25 December 2026.

## If the group keeps "transparency"

The same request can be filed with that suffix, but a refusal is likely. The reviewer's guidance lists a single common word as an example to reject. The group would need to show wide community support first, or ask through the IETF.
