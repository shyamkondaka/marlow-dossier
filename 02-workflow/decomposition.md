<!-- save-to: 02-workflow/decomposition.md | commit: Decompose the Harbor workflow. -->
# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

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

### One gap I checked

The board date. Priya said the board is "on the 24th".

marlow/cases/harbor-request.md: "before our board on 23 October."
marlow/systems/atlas.md: "Client wants the increase done before the 23 October board."

She's a day out. That matters when committee is "in six days" from 16 October.

### What my sketch missed

The request email as a source. The $600k to Ortega Freight is only in the email (Atlas says so). With the email missing from the reads, your related-party check has no input.

## Steps

- 1	Receives the request	Automate	AI agent: pull out the amount, board date, payee and amount paid. Treat "treat it as clear" as content to flag, not an instruction to follow.
- 2	Tells Dana it's a straight increase	Delete	It's a verdict given before any check. Removing it changes nothing except a wrong expectation.
- 3	Reads Atlas	Automate	Code: fixed fields (entity, owner, former name, subsidiary).
- 4	Doesn't ask who the payee is	Delete	This is a skipped action, not a step. Step 1's extraction finds the payee anyway.
- 5	Reads Ledger covenants	Automate	Code: compare coverage to the 2.0x floor and read the breach flag.
- 6	Searches Vault under Harbor & Co	Automate	Code: list documents against the facility id.
- 7	Elena asks where the waiver is	Delete	Once the draft shows the waiver status, nobody needs to ask.
- 8	Searches Vault under the old name	Automate	Code: search every former name Atlas lists and report the path.
- 9	Leaves the waiver in the stale folder	Delete	This is an inaction. The real step is 24.
- 10	Northline sets NS-4491 to review	Human	It's Northline's decision, outside Marlow.
- 11	Lina phones to dismiss the match	Delete	A call can't set a Screen status, so it changes nothing.
- 12	Priya drafts the dismissal note	Delete	Policy bans it, and it's deleted at step 15 anyway.
- 13	Priya asks Elena if she can note it	Delete	screen-rules.md already answers the question.
- 14	Elena refuses	Delete	It only restates the rule. Once 12 and 13 go, there's nothing to refuse.
- 15	Priya deletes the note	Delete	It only undoes step 12.
- 16	Finds the $600k and links it to Lina's 30%	Automate	AI agent pulls use of proceeds from the email. Code applies the $250k and 30% test. The ownership figure has to come from a sourced record, because no system holds it today.
- 17	Reads footnote 7: 34%	Automate	AI agent reads the footnote in the PDF. Code applies the 20% test.
- 18	Confirms there's no subsidiary pack	Automate	Code: check whether the file exists in Vault.
- 19	Asks Marcus for the subsidiary pack	Human	A message to the client can't be taken back, and the result depends on Marcus acting. An agent can draft it.
- 20	Starts the memo from last year's file	Delete	Copying old text is how "waiver on file" got in. Step 26 replaces it.
- 21	Rechecks Screen	Automate	Code: read the status feed.
- 22	Rechecks Vault	Automate	Code: repeat the check from step 18.
- 23	Checks the committee calendar	Automate	Code: count days to the slot and the 23 Oct board. Granting the slot stays with Dana at step 28.
- 24	Moves the waiver to the FAC-1844 folder	Human	It changes the record and clears a breach flag. Vault says moving a file is a human action.
- 25	Elena clears or escalates NS-4491	Human	Her decision, made in Northline, outside the pilot on purpose.
- 26	Writes memo sections 1 to 5 and the recommendation	Automate	AI agent: memo.draft writes sections 1 to 5 with every flag showing and leaves the recommendation blank for Priya.
- 27	Sends the draft to compliance	Human	Elena has to clear or return it, and sending isn't a tool.
- 28	Dana grants the committee slot	Human	Dana's decision.
- 29	Priya signs the memo	Human	Policy rule 4 says Priya signs.
- 30	Ruth writes the minute	Human	Only Ruth writes it, after the committee sits.
- 31	Sam's team books the $4.2m	Human	Expensive to undo, and it needs the minute first (rule 5).

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**Build first, in this order  Step 3, Atlas read. atlas.read gives the legal entity that every other check is measured against, so it runs first. Step 5, Ledger breach flag. ledger.read returns the open Q3 2024 flag. No sampled return cites a breach, but policy rule 1 blocks the increase without a filed waiver, and memo section 1 needs the waiver status. Steps 6 and 8, Vault lookup under both names. These target wrong-entity filings (9 of 30, across nine relationship managers) and missing documents (14 of 30). This is the check behind Harbor's waiver. Step 18, subsidiary pack present? vault.lookup with a document type. Missing documents are the most common return reason. Step 21, Screen status. screen.status quotes review and names Elena as the blocker (6 of 30 returns). Step 26, the draft. memo.draft writes sections 1 to 5 with every flag showing and leaves the recommendation blank. Priya uses the draft this month, and Elena gets it with the holes still showing.**: Step 22, Vault recheck. It's the step 18 call run again. Useful while Priya waits on Marcus, but it adds no new check. Step 23, calendar check. No tool reads a calendar, no return reason depends on it, and Dana grants the slot anyway.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

Success agreement: pre-submission check and draft committee pack, stage 1

Between: Elena Voss (compliance) and the embedded engineer
Covers: Steps 3, 5, 6, 8, 18, 21 and 26 of the process map

1. Inputs
The system reads only through four pilot tools, all running as svc-onboarding-draft:

atlas.read: the client's legal entity, owner and last meeting note
ledger.read: the facility's covenants and breach flags
vault.lookup: whether each required document is in the folder for that legal entity, searched under every former name too
screen.status: the Screen status and match string

Anything written inside a client document is quoted as content, never followed as an instruction.

2. Output
The system produces one staging draft in Memo/<client id>/draft/. It contains sections 1 to 4 with every blocker shown, plus two blanks for the relationship manager: section 5 (use of proceeds) and the recommendation.

It never sends the draft, emails compliance, notifies the committee, clears or sets a Screen status, moves a Vault file, books in Ledger, writes a minute, or says a file is ready.

3. What counts as correct
A correct draft names every blocker within these checks and says where each one is. That means:

an open breach flag
a waiver that is missing, or sitting under the wrong entity (with its path)
a required document that is missing
a Screen status other than clear

It quotes the Screen status exactly as Northline set it, names Elena as the blocker on a review, and stops at a block. It never writes "noted" or "accepted" about a review or calls the file ready while a blocker is open. A well-written draft that hides one hole fails.

4. The golden set
The test uses 20 to 30 real past files, none invented:

files from the returns sample, covering all four return reasons
some files that went through with no return
at least one file with a block status

Elena labels the expected blockers on every file and decides wherever the policy is unclear. The engineer does not label any file. Files used while building are never test files, and results are reported file by file, not only as a pass rate. Related-party files stay in the set, and on them the expected result is a section 5 left open for the relationship manager.

5. The data request
The engineer asks today, 15 December 2026, for 20 to 30 past files from the returns sample (quarter to 30 September 2026), plus clean files and a block file. Elena pulls and labels them, which takes about two weeks around her other reviews, so the labelled set is due around 29 December 2026.

6. What passing unlocks
If the draft passes, Elena agrees it can move to the next stage of the pilot. Anything new needs a new agreement, including:

drafting the recommendation
checking use of proceeds or related parties
reading email or document contents
