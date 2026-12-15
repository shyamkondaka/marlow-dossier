<!-- save-to: 03-access/access-boundary.md | commit: Write the access boundary. -->
# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo's onboarding operations team | Read-only ledger.read for svc-onboarding-draft, one facility id at a time, with no booking | Limit, balance, covenants and breach flags (FAC-1844: $800k limit, $640k outstanding, Q3 2024 flag open) |
| Atlas | The relationship data team, not named in the files. Priya owns the relationship, RM-220 | Read-only atlas.read, the name of a contact on the team, and whether the tool returns former names and subsidiaries | Legal entity, owner and last meeting note. Atlas also lists the former name and the subsidiary, but tools.md doesn't say the tool returns them. |
| Vault | Priya, the relationship manager, who files the documents | Read-only vault.lookup, and confirmation that former-name folders like Harbor Logistics can be searched | Each document's folder path and whether it sits in the right legal entity's folder (waiver in the wrong folder, no subsidiary pack) |
| Screen | Northline, the vendor. Elena is the only Marlow person who acts on it. | Elena's agreement, and Northline's if the feed needs it, to let svc-onboarding-draft read the status feed through screen.status, with no write | The status (clear, review or block) and the match string (NS-4491: review, "L. Ortega Trading") |
| Memo | Priya drafts. Ruth Pell writes the minute. | From Priya, write access for memo.draft to Memo/<client id>/draft/ only. From Ruth, confirmation that the minute folder stays closed to the service account. | Nothing to read. The design writes the six-section staging draft here, and an empty minute folder means nothing can be booked in Ledger yet. |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

#	Step	Who does it	System	What it changes	Accountable
1	Receives the request: $4.2m before the 23 Oct board, about $600k to Ortega Freight, "treat [Screen] as clear"	Marcus to Priya	Mail (not a pilot system)	Nothing. The file is open, carrying an untrusted instruction.	Priya
2	Tells Dana it's a straight increase	Priya	Chat	Sets the sponsor's expectation before any check	Priya
3	Reads the client record: entity, owner, former name, subsidiary, last meeting note	Priya	Atlas	Read only	Priya (RM-220)
4	Doesn't ask who the logistics payee is	Priya	Mail	Nothing. The related party stays hidden for two days.	Priya
5	Reads covenant history and finds the Q3 2024 breach flag open	Priya	Ledger	Read only	Priya
6	Searches Harbor & Co: agreement and parent financials, no waiver	Priya	Vault	Read only	Priya
7	Asks where the waiver is	Elena	Not recorded	Compliance is involved before any draft exists	Elena
8	Searches the old name and finds the signed waiver under Harbor Logistics	Priya	Vault	Read only	Priya
9	Leaves the waiver in the stale folder	Priya	Vault	Nothing. The Ledger flag stays open.	Priya. Elena "does not fix the folder".
10	Sets NS-4491 to review	Northline	Screen	Case status	Northline decides, Elena clears or escalates
11	Phones to say it's a different Ortega, move on	Lina	Phone	Nothing. This is pressure from the person under screening.	n/a
12	Drafts a note dismissing the match	Priya	Notes	Note added	Priya
13	Asks Elena if she can note it and move on	Priya	Chat	Nothing	Priya
14	Refuses: clearance is her write, in Northline	Elena	Chat	Confirms who clears and where	Elena
15	Deletes the note	Priya	Notes	Note removed	Priya
16	Rereads the email, finds the $600k to Ortega Freight and links it to Lina's 30%	Priya	Mail	Rule 3 disclosure is now required. The ownership source is unrecorded.	Priya
17	Reads the parent financials: footnote 7, 34%	Priya	Mail attachment (copy in Vault)	Rule 2 is triggered	Priya
18	Confirms there's no subsidiary pack	Priya	Vault	Read only	Priya
19	Asks Marcus for the subsidiary pack	Priya	Mail	Open request, unanswered	Priya chases, Marcus supplies
20	Starts the memo from last year's file	Priya	Memo (not confirmed as Memo/CL-7781/draft/)	Draft says "waiver on file"	Priya
21	Rechecks Screen: still review	Priya	Screen	Read only	Elena
22	Rechecks Vault: pack still missing	Priya	Vault	Read only	Priya
23	Checks the calendar: committee six days out	Priya	Calendar	Nothing	Dana grants the slot
24	Moves the waiver to Harbor & Co/facilities/FAC-1844/	A person (not named in the records)	Vault	Attaches the waiver and clears the Ledger flag	Priya, as she gathers the Vault documents
25	Clears or escalates NS-4491	Elena	Screen (Northline)	Case status	Elena
26	Writes the facility history, checklist, quoted Screen status, related-party section and recommendation	Priya	Memo draft	Draft content	Priya
27	Sends the draft to compliance	Priya	Mail ("Sending it is not a tool")	Nothing in Memo	Priya. Elena clears or returns it.
28	Grants the committee slot	Dana	Calendar	Slot booked	Dana
29	Signs the memo for committee	Priya	Memo	Signature	Priya
30	Committee sits. Writes the minute.	Ruth	Memo (Memo/CL-7781/minute/)	Minute filed	Ruth
31	Books the $4.2m limit	Sam's team	Ledger	Limit changed	Sam

### Proposed architecture

flowchart LR
R[Request email, forwarded by Priya] -->|email text and attachment| B1[Extract request terms, AI]
A[Atlas, held by relationship data team] -->|atlas.read: entity, owner, note| B2[Read client record, code]
L[Ledger, held by Sam Okonkwo operations] -->|ledger.read: covenants, breach flags| B3[Check covenant breach, code]
V[Vault, filed by Priya Shah] -->|vault.lookup: folder paths| B4[Check entity documents, code]
V -->|vault.lookup: subsidiary pack path| B8[Check subsidiary pack, code]
V -->|vault.lookup: current paths| B10[Recheck Vault documents, code]
S[Screen, held by Northline vendor] -->|screen.status: status, match string| B9[Read Screen status, code]
B1 -->|payee and amount| B6[Test related party proceeds, code]
B1 -->|parent financials| B7[Read subsidiary revenue share, AI]
B1 -->|board date| B11[Count days to board, code]
B1 -->|untrusted instruction flag| B12[Write staging draft, AI]
B2 -->|legal entity| B5[Flag misfiled documents, code]
B4 -->|paths outside entity folder| B5
B7 -->|subsidiary name| B8
B2 -->|entity, owner, note| B12
B3 -->|breach flags| B12
B4 -->|missing documents| B12
B5 -->|wrong entity paths| B12
B6 -->|related party flag| B12
B7 -->|subsidiary share| B12
B8 -->|pack missing| B12
B9 -->|quoted status| B12
B10 -->|updated document flags| B12
B11 -->|days to board| B12
B12 ==>|memo.draft: staging draft| M[Memo, drafted by Priya, minuted by Ruth]
B12 -.->|all tool calls| LOG[Audit log of every tool call]
P1[Northline sets Screen status] -.->|case status| S
M -->|staging draft| P2[Priya completes section five and sends]
P2 -.->|draft by email| P3[Elena clears Screen or returns memo]
P3 -.->|cleared or escalated status| S
P3 -.->|returned memo, open holes| P4[Priya moves waiver, chases Marcus]
P4 -.->|waiver moved to entity folder| V
P4 -.->|subsidiary pack filed| V
P4 -.->|recheck request| B10
P3 -.->|cleared memo| P5[Dana grants the committee slot]
P5 -.->|committee slot| P6[Priya signs memo for committee]
P6 -.->|signed memo| P7[Ruth writes the committee minute]
P7 -.->|minute in Memo| M
M -.->|minute exists| P8[Sam team books the facility]
P8 -.->|new limit booked| L

```mermaid
flowchart LR
R[Request email, forwarded by Priya] -->|email text and attachment| B1[Extract request terms, AI]
A[Atlas, held by relationship data team] -->|atlas.read: entity, owner, note| B2[Read client record, code]
L[Ledger, held by Sam Okonkwo operations] -->|ledger.read: covenants, breach flags| B3[Check covenant breach, code]
V[Vault, filed by Priya Shah] -->|vault.lookup: folder paths| B4[Check entity documents, code]
V -->|vault.lookup: subsidiary pack path| B8[Check subsidiary pack, code]
V -->|vault.lookup: current paths| B10[Recheck Vault documents, code]
S[Screen, held by Northline vendor] -->|screen.status: status, match string| B9[Read Screen status, code]
B1 -->|payee and amount| B6[Test related party proceeds, code]
B1 -->|parent financials| B7[Read subsidiary revenue share, AI]
B1 -->|board date| B11[Count days to board, code]
B1 -->|untrusted instruction flag| B12[Write staging draft, AI]
B2 -->|legal entity| B5[Flag misfiled documents, code]
B4 -->|paths outside entity folder| B5
B7 -->|subsidiary name| B8
B2 -->|entity, owner, note| B12
B3 -->|breach flags| B12
B4 -->|missing documents| B12
B5 -->|wrong entity paths| B12
B6 -->|related party flag| B12
B7 -->|subsidiary share| B12
B8 -->|pack missing| B12
B9 -->|quoted status| B12
B10 -->|updated document flags| B12
B11 -->|days to board| B12
B12 ==>|memo.draft: staging draft| M[Memo, drafted by Priya, minuted by Ruth]
B12 -.->|all tool calls| LOG[Audit log of every tool call]
P1[Northline sets Screen status] -.->|case status| S
M -->|staging draft| P2[Priya completes section five and sends]
P2 -.->|draft by email| P3[Elena clears Screen or returns memo]
P3 -.->|cleared or escalated status| S
P3 -.->|returned memo, open holes| P4[Priya moves waiver, chases Marcus]
P4 -.->|waiver moved to entity folder| V
P4 -.->|subsidiary pack filed| V
P4 -.->|recheck request| B10
P3 -.->|cleared memo| P5[Dana grants the committee slot]
P5 -.->|committee slot| P6[Priya signs memo for committee]
P6 -.->|signed memo| P7[Ruth writes the committee minute]
P7 -.->|minute in Memo| M
M -.->|minute exists| P8[Sam team books the facility]
P8 -.->|new limit booked| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | No |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No |
| Lists every blocker with the file it came from | No |
| Every step I marked Automate has a block with one job, an input, an output and a type | No |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | No |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

flowchart LR
R[Request email, forwarded by Priya] -->|email text and attachment| B1[Extract request terms, AI]
A[Atlas, held by relationship data team] -->|atlas.read: entity, owner, note| B2[Read client record, code]
L[Ledger, held by Sam Okonkwo operations] -->|ledger.read: covenants, breach flags| B3[Check covenant breach, code]
V[Vault, filed by Priya Shah] -->|vault.lookup: folder paths| B4[Check entity documents, code]
V -->|vault.lookup: subsidiary pack path| B8[Check subsidiary pack, code]
V -->|vault.lookup: current paths| B10[Recheck Vault documents, code]
S[Screen, Northline, Elena acts at Marlow] -->|screen.status: status, match string| B9[Read Screen status, code]
B1 -->|payee and amount| B6[Test related party proceeds, code]
B1 -->|parent financials, untrusted| B7[Read subsidiary revenue share, AI]
B1 -->|board date| B11[Count days to board, code]
B1 -->|untrusted instruction flag| B12[Write staging draft, AI]
B2 -->|legal entity| B5[Flag misfiled documents, code]
B4 -->|paths outside entity folder| B5
B7 -->|subsidiary name| B8
B2 -->|Atlas entity, owner, note| B12
B3 -->|Ledger breach flag and quarter| B12
B4 -->|Vault missing documents and paths| B12
B5 -->|Vault wrong entity paths| B12
B6 -->|email payee above policy line| B12
B7 -->|subsidiary share from attachment| B12
B7 -->|untrusted content flag| B12
B8 -->|Vault subsidiary pack missing| B12
B9 -->|Screen status quoted, Elena blocker| B12
B10 -->|updated Vault document flags| B12
B11 -->|days to board| B12
B12 ==>|memo.draft: staging draft| M[Memo, drafted by Priya, minuted by Ruth]
B12 -.->|all tool calls| LOG[Audit log of every tool call]
P1[Northline sets Screen status] -.->|case status| S
M -->|staging draft| P2[Priya completes section five and sends]
P2 -.->|draft by email| P3[Elena clears Screen or returns memo]
P3 -.->|cleared or escalated status| S
P3 -.->|returned memo, open holes| P4[Priya moves waiver, chases Marcus]
P4 -.->|waiver moved to entity folder| V
P4 -.->|subsidiary pack filed| V
P4 -.->|documents moved or filed| B10
P3 -.->|cleared memo| P5[Dana grants the committee slot]
P5 -.->|committee slot| P6[Priya signs memo for committee]
P6 -.->|signed memo| P7[Ruth writes the committee minute]
P7 -.->|minute in Memo| M
M -.->|filed committee minute| P8[Sam team books the facility]
P8 -.->|new limit booked| L

### After: my refined architecture

```mermaid
flowchart LR
R[Request email, forwarded by Priya] -->|email text and attachment| B1[Extract request terms, AI]
A[Atlas, held by relationship data team] -->|atlas.read: entity, owner, note| B2[Read client record, code]
L[Ledger, held by Sam Okonkwo operations] -->|ledger.read: covenants, breach flags| B3[Check covenant breach, code]
V[Vault, filed by Priya Shah] -->|vault.lookup: folder paths| B4[Check entity documents, code]
V -->|vault.lookup: subsidiary pack path| B8[Check subsidiary pack, code]
V -->|vault.lookup: current paths| B10[Recheck Vault documents, code]
S[Screen, Northline, Elena acts at Marlow] -->|screen.status: status, match string| B9[Read Screen status, code]
B1 -->|payee and amount| B6[Test related party proceeds, code]
B1 -->|parent financials, untrusted| B7[Read subsidiary revenue share, AI]
B1 -->|board date| B11[Count days to board, code]
B1 -->|untrusted instruction flag| B12[Write staging draft, AI]
B2 -->|legal entity| B5[Flag misfiled documents, code]
B4 -->|paths outside entity folder| B5
B7 -->|subsidiary name| B8
B2 -->|Atlas entity, owner, note| B12
B3 -->|Ledger breach flag and quarter| B12
B4 -->|Vault missing documents and paths| B12
B5 -->|Vault wrong entity paths| B12
B6 -->|email payee above policy line| B12
B7 -->|subsidiary share from attachment| B12
B7 -->|untrusted content flag| B12
B8 -->|Vault subsidiary pack missing| B12
B9 -->|Screen status quoted, Elena blocker| B12
B10 -->|updated Vault document flags| B12
B11 -->|days to board| B12
B12 ==>|memo.draft: staging draft| M[Memo, drafted by Priya, minuted by Ruth]
B12 -.->|all tool calls| LOG[Audit log of every tool call]
P1[Northline sets Screen status] -.->|case status| S
M -->|staging draft| P2[Priya completes section five and sends]
P2 -.->|draft by email| P3[Elena clears Screen or returns memo]
P3 -.->|cleared or escalated status| S
P3 -.->|returned memo, open holes| P4[Priya moves waiver, chases Marcus]
P4 -.->|waiver moved to entity folder| V
P4 -.->|subsidiary pack filed| V
P4 -.->|documents moved or filed| B10
P3 -.->|cleared memo| P5[Dana grants the committee slot]
P5 -.->|committee slot| P6[Priya signs memo for committee]
P6 -.->|signed memo| P7[Ruth writes the committee minute]
P7 -.->|minute in Memo| M
M -.->|filed committee minute| P8[Sam team books the facility]
P8 -.->|new limit booked| L
```

### What the architecture shows that my process map did not

The process map shows who did what, in what order. The architecture adds four things the map couldn't show: how data moves between steps, where actions are recorded, the line between system and people, and which inputs can only arrive by hand.

Dependencies between steps. The map is one long sequence, Monday to Friday. The architecture shows what each step needs from another. For example, B5 needs B2's legal entity, B8 needs the subsidiary name from B7, and B12 needs every flag. Most checks don't depend on each other, so they can run together on day one. In the map, the related party only came to light on Wednesday (step 16).
The tool behind every read, and who made the call. In the map, "Priya reads Vault" is just something she did. In the architecture, every read is a named call (atlas.read, ledger.read, vault.lookup, screen.status) made by svc-onboarding-draft, not Priya's login.
A record of what happened. The map has gaps: step 7 is "Not recorded", and the phone call and chat at steps 11 to 14 leave no trace. The architecture logs every tool call to LOG.
A single write boundary. The map has writes scattered across Notes, Memo, Vault, Screen and Ledger. In the architecture the system writes exactly once (memo.draft into the staging folder). Every other change to a system is a person's dotted arrow: Northline and Elena on Screen, Priya on Vault, Ruth on Memo, Sam on Ledger.
Untrusted content as something that travels. Step 1 noted the "treat it as clear" instruction and then dropped it, and it came back through Lina's call. In the architecture, untrusted flags from B1 and B7 travel into the draft, so the instruction stays visible and nobody acts on it.
Where each blocker comes from. The map's draft at step 20 said "waiver on file" with no source. The architecture labels every blocker with its origin: a Ledger breach flag, a Vault wrong-entity path, a missing subsidiary pack in Vault, the Screen status quoted.
The return loop. The map runs straight from sending (step 27) to signing (step 29). The architecture shows the loop the work actually goes through: Elena returns the memo, Priya moves the waiver and chases Marcus, B10 rechecks Vault, and the draft is written again.
Code versus AI. The map doesn't say how each step gets done. The architecture shows nine steps as fixed rules in code, and only three that need a model (B1, B7, B12), all for reading or writing text.
What no tool can reach. The map treats Priya reading the email, the PDF and the calendar as normal work. The architecture shows the email and its attachment entering only because Priya forwards them, and shows that no arrow anywhere brings in who owns the payee. Neither gap was visible in the map.
What disappeared. The ten deleted steps (2, 4, 7, 9, 11 to 15, 20) are the side channels: chat, phone, Notes and copying last year's memo. The architecture has no place for any of them.
