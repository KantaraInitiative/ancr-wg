# ANCR Transparency Gateway diagrams

Kantara Initiative ANCR Work Group; Mark Lizar, editor.

| | |
|:--|:--|
| Status | Work group drafts, in public comment. Version 0.4, 16 December 2026 |
| Contributor | Mark Lizar |
| Steward | Global Privacy Rights |

Two figures for the ANCR Transparency Gateway. Each has a Mermaid source file (`.mmd`), which the group can edit, and an SVG and a PNG rendered from it.

| Figure | Source | Rendered |
|---|---|---|
| 1. The sequence at the point of notice | `point-of-notice.mmd` | `point-of-notice.svg` |
| 2. Agents and authority | `agents-and-authority.mmd` | `agents-and-authority.svg` |

## Figure 1: The ANCR Transparency Gateway at the point of notice

**Caption**

Figure 1: The ANCR Transparency Gateway at the point of notice. The person is told who is asking, through the Controller Identification Record (Extension 7.1) at `/.well-known/transparency`, and is shown the notice version that applies (Extension 7.2). Declining sends no request to any age assurance provider. A notice receipt (Extension 7.3) is issued either way and logged in the notice event log (Extension 7.4). The well-known location is draft v1.1, not submitted; it is built on RFC 8615, which is published. Work group drafts, in public comment; contributed by Mark Lizar, stewarded by Global Privacy Rights.

**Alt text**

Sequence diagram with five participants: person or guardian; ANCR Transparency Gateway; Controller Identification Record at /.well-known/transparency (Extension 7.1); notice record and notice event log (Extensions 7.2 and 7.4); age assurance provider named in the notice. Step 1: the person arrives and nothing is learned about them. The gateway resolves the Controller Identification Record, which is public and needs no sign-in, and fetches the notice version that applies. Step 2: the notice names every party, the rule that applies, the data processed, how to decline and how to complain. Step 3a: if the person proceeds, the gateway sends an age assurance request to the named provider, and the result goes to the service and is never written into the receipt. Step 3b: if the person declines, no request is sent to any age assurance provider, and declining costs nothing. Step 4: a notice receipt is issued either way, carrying receipt, notice, notice version, controller identification record and anchored notice receipt identifiers. The receipt stays with the person and holds no age, outcome or linking identifier. Step 5: a notice_issued event is logged. Later, the person presents the receipt alone to complain or withdraw, without further identification, and what the service does can be checked against what the person saw and decided.

## Figure 2: Agents and authority at the ANCR Transparency Gateway

**Caption**

Figure 2: Agents and authority at the ANCR Transparency Gateway. An AI agent acting for the person receives the notice and holds the receipt, and is never named as a party. An AI agent acting for the provider is a processor and is named in the notice (Extension 7.2). A call to action asks for comment on how the agent's authority is recorded, kept apart from the evidence of what it did. Work group drafts, in public comment; contributed by Mark Lizar, stewarded by Global Privacy Rights.

**Alt text**

Two side-by-side panels and a call to action below them. Case 1, an AI agent acting for the person: the person or guardian has the agent act for them; the ANCR Transparency Gateway sends the agent the notice, with every party named; the gateway issues a notice receipt (Extension 7.3), which the agent holds for the person. A dashed note says the agent is not a party and is never named in the notice. Case 2, an AI agent acting for the provider: the controller, identified by its Controller Identification Record (Extension 7.1), engages the agent as a processor, and the notice record (Extension 7.2) names it. A dashed note says it is named as a processor, a party in the notice the person sees. Below the panels, an orange box reads: call to action, agent authority. Keep the evidence of what an agent did apart from the evidence of its authority to do it. Comment on how the receipt references that authority, on the ANCR wiki, and join ANCR AI on 13 January.

## Palette and contrast

Colours are the ANCR WG palette from the "One record, three documents" figure. Every text colour meets WCAG 4.5:1 or better on its fill.

| Use | Fill | Border | Text |
|---|---|---|---|
| Parties and the gateway | `#eff6ff` | `#2563EB` | `#0f172a` |
| Records and receipts | `#ecfdf5` | `#059669` | `#065f46` |
| Notes and the call to action | `#fffbeb` | `#D97706` | `#0f172a`, call to action `#92400e` |
| Panels and status notes | `#f8fafc` | `#64748b` | `#0f172a` |
| Credit line | `#ffffff` | none | `#334155` |
| Arrows | | `#334155` | |

Colour is never the only signal. The decline path is labelled "3b. DECLINES" and "DECLINE: no request is sent to any age assurance provider", and in Figure 2 the call to action is labelled "CALL TO ACTION".

## Editing and re-rendering

Edit the `.mmd` file, then render with mermaid-cli:

```
bunx @mermaid-js/mermaid-cli -i <file>.mmd -o <file>.svg -b white
```

In sequence diagrams, a semicolon inside a note has to be written `#59;`, because a bare semicolon ends the statement. Figure 2 sets `htmlLabels: false` so that its SVG text stays plain SVG text, which opens cleanly in Confluence and in vector editors. GitHub renders `.mmd` content in a Markdown `mermaid` code block without a separate export.
