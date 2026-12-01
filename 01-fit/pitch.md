# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan
> Marlow, commercial onboarding. Your first meeting with the sponsor.

You have chosen Marlow. Before anyone has mapped the desk, you pitch Dana Ruiz a first plan. You do not know enough yet, and that is normal: say what you know, what you would build, and what you still need to find out.

Talk it through with your group, then write your own. Each person commits their own copy with the message `Pitch Marlow to Dana.` In Module 6 you compare this pitch with your finished dossier.

Keep each part to a short paragraph, or one sketch. The whole pitch should take two minutes to present.

## 1. The problem or the use case

What is broken, and the use case you would focus on first. Cite `marlow/engagement.md`.

Facility opens and increases take a median of 11 days from request to committee pack, and compliance returns files for four reasons: a missing source document, a Vault file under the wrong legal entity, an unresolved Screen status, or an undisclosed related-party use of proceeds (`marlow/engagement.md`). The first use case is a pre-submission check and draft committee pack, so those four problems are caught before a memo reaches compliance. It is not "AI for credit": it approves nothing and clears nothing.

## 2. How the work is done today

Who touches a file, and which systems hold what? One or two sentences. Cite `marlow/README.md` or `marlow/cast.md`.

Priya Shah, the relationship manager, gathers documents in Vault and signs the memo; Elena Voss in compliance clears or escalates Screen (run by Northline) and returns memos that break policy; Ruth Pell writes the committee minute into Memo; and Sam Okonkwo's team books the facility in Ledger only after the minute exists (`marlow/cast.md`).

## 3. A rough system sketch

Boxes and arrows: what the system reads, what it drafts, and where a person signs. Ask Claude Code for a Mermaid diagram and paste it below.

```mermaid
flowchart LR
    REQ[Client request] --> RM[Relationship manager opens file]
    RM --> AG[Pilot: check and draft]

    subgraph Reads[Reads, read-only]
        AT[Atlas: client and legal entities]
        VA[Vault: source documents]
        SC[Screen: status only]
    end
    AT --> AG
    VA --> AG
    SC --> AG

    AG --> C1{Four checks pass?}
    C1 -- No --> FL[Flag list to the RM: missing document, wrong entity, Screen not clear, related party to disclose]
    FL --> RM
    C1 -- Yes --> DR[Draft committee pack with every flag shown]
    DR --> SIGN[Priya signs the memo]
    SIGN --> EV[Elena reviews; compliance clears or escalates Screen]
    EV --> COM[Committee; Ruth writes the minute in Memo]
    COM --> LED[Sam's team books in Ledger]
```

The pilot only reads, checks and drafts. A named person signs every decision.

## 4. How we will know it works

What would you measure, on how many files, before Dana funds the pilot?

On 15 consecutive files: median cycle time from request to committee pack of 5 days or under (11 today), and zero compliance returns for the four reasons on the checks the pilot is allowed to perform. We will also track total returns per file (2.3 today), flags that were wrong, and whether two analysts can run a file without Priya, which is Sam's condition for owning it. The first live file is Harbor & Co, `CL-7781`, facility `FAC-1844`.

## 5. What we don't know yet

At least three open questions you would chase in week one.

1. Which source documents are required for each facility type, and where is that checklist written down?
2. How do we tell the correct legal entity for a Vault document: is Atlas the source of truth for entity structure?
3. Can the pilot read Screen status directly, and which checks is it allowed to perform?
4. Where does ownership data come from to spot a related party, and what does compliance count as disclosed?
5. What does the Harbor & Co file need before their board meets on 23 October?

## 6. The ask

What you need from Dana, Sam and compliance in the first week.

From Dana: read-only access to Atlas, Vault and Screen status, and agreement on how the 15-file window and cycle time are measured. From Sam: two named analysts to run files with us, and a shared place for the tool rather than one person's laptop. From compliance (Elena): the policy checklist behind the four return reasons, the flag format she wants in a draft, and agreement on which checks the pilot may run.
