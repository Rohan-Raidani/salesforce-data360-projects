# Agentforce DLO-to-DMO Assistant (Data 360 Mapping Advisor)

An Agentforce agent that helps Data Cloud (Data 360) developers and admins map a source **Data Lake Object (DLO)** to the right **Data Model Objects (DMOs)**. It reads the DLO's real schema from the org, looks up the target DMOs in the org, proposes field mappings and relationships, and clearly labels what it has *validated* and what it is only *recommending*.

> **Note:** The source code is private and is not in this repository. This README describes the problem, the design, and what I learned. The example in section 4 is illustrative and does not use real customer data.

---

## 1. Problem statement

Ingesting data into Data Cloud means mapping DLO fields to the standard Data Model (Individual, Contact Point Email, Sales Order, and so on). In practice this is slow and error-prone:

- **Field names are unreliable.** Sources contain names like `fname`, `cust_fn`, `field_A`, and `ref_01`. Matching on names alone gives wrong mappings.
- **One DLO often holds several entities.** A single table can contain a customer, an order, and an address. Forcing it all into one DMO breaks the model.
- **The DMO catalog is large.** Standard and custom DMOs have many fields, and API names are easy to get wrong.
- **Mistakes surface late.** A bad mapping or missing relationship often only shows up when identity resolution, segments, or calculated insights misbehave.
- **Downstream impact is hard to see.** Changing a mapping can affect segments, insights, activations, and identity resolution rules.

The goal is an assistant that gives a grounded, reviewable first draft of the mapping and is honest about uncertainty.

## 2. Where the agent gets its DMO data

The agent does not guess what DMOs exist in your org. It reads them live from Data 360 through Apex invocable actions that call the **Connect API CDP metadata endpoint** (`ConnectApi.CdpQuery.getAllMetadata`).

| What the agent needs | Where it comes from | Action |
|---|---|---|
| Source DLO fields (names, types, labels) | Live metadata of the `DataLakeObject` entity in the org | `GetDLOSchema` |
| Candidate target DMO and its fields | Live metadata of the `DataModelObject` entity in the org | `LookupDMOCatalog` |
| Does the target field exist? Are the types compatible? | Re-reads the target DMO metadata and compares data type categories | `ValidateFieldMapping` |
| Relationships, keys, join fields | Live DMO metadata for the recommended DMOs | `GetDMORelationships` |
| Downstream dependencies | Live **Calculated Insight** metadata inventory | `GetDownstreamDependencies` |

Notes on this design:

- **The org is the source of truth.** DMO and field names come from the org's metadata. This also covers custom DMOs and org-specific changes that public documentation cannot know about.
- **Salesforce documentation is background knowledge, not a retrieval index.** The model's general knowledge of the Data Cloud standard model (Party, Contact Point, Individual, identity resolution) guides which DMOs to *consider*. The agent is instructed to treat that as a *Recommended* suggestion until the org metadata confirms it. In this build, no document search (RAG) or citations are configured.
- **Every fact is labelled by how it was obtained:** *Validated* (confirmed against org metadata by an action), *Recommended* (the agent's reasoning), *Retrieved* (found in org metadata), or *Predicted* (inferred from general Data Cloud behavior).

## 3. Agent reasoning and recommendation workflow

The agent has one router and four specialist subagents (plus escalation and off-topic handling).

```mermaid
flowchart TD
    U(["Data Cloud developer / admin"]) --> R{"Agent Router<br/>(intent classifier)"}
    R -->|"DLO fields, which DMO, mapping"| A["DMO and Field Advisor"]
    R -->|"relationships, keys, joins"| B["Relationship Advisor"]
    R -->|"segments, insights, risks"| C["Dependency Advisor"]
    R -->|"full summary, checklist"| D["Combined Mapping Recommendation"]
    R -->|"talk to a human"| E["Escalation"]
    R -->|"unrelated / unclear"| F["Off-topic / Ambiguous<br/>(redirect politely)"]
    A --> B --> C --> D
    D -.->|"revise mappings"| A
```

### DMO and Field Advisor (the core step)

```mermaid
flowchart TD
    S1["1. Intake: exact DLO API name"] --> S2["2. GetDLOSchema<br/>fetch real fields from org"]
    S2 -->|"not found"| S2b["Ask user to verify the name<br/>or paste the fields manually"]
    S2 -->|"found"| S3["3. Ask for business purpose"]
    S2b --> S3
    S3 --> S4["4. Interpret each field<br/>name + type + sample + context<br/>assign High / Medium / Low confidence"]
    S4 --> S5["5. LookupDMOCatalog<br/>fetch candidate DMO schemas from org"]
    S5 --> S6["6. Recommend DMOs<br/>(separate DMOs per entity)<br/>Required / Recommended / Optional"]
    S6 --> S7["7. Build mappings<br/>Source field to target field"]
    S7 --> V{"ValidateFieldMapping<br/>field exists and type compatible?"}
    V -->|"yes"| VV["Mark Validated"]
    V -->|"no / not run"| VR["Mark Recommended<br/>and explain why"]
    VV --> S8["8. Identify keys, missing required fields,<br/>identity resolution fields"]
    VR --> S8
    S8 --> S9["9. Ask user to confirm<br/>Medium / Low confidence fields"]
```

### Guardrails built into the instructions

- **Never invent field meanings.** If `field_A` looks like a phone number but isn't certain, the agent states its interpretation, gives a confidence level, and asks the user to confirm.
- **"Validated" has a strict meaning.** A mapping is only Validated if the validation action ran and returned valid. Even then, it only confirms that the field exists and the data types are compatible. It does not confirm semantic correctness.
- **Separate documented requirements from the agent's opinions.**
- **Retrieved vs Predicted dependencies** must always be labelled.
- **Missing information goes to the top** of the final output, so the admin sees what still needs attention first.
- **Session memory:** the agent keeps the DLO name, schema, interpretations, recommended DMOs, mappings, relationships, dependencies, and user corrections in variables, so each subagent builds on the previous one.

### Final output

The Combined Mapping subagent produces six sections:

1. Source DLO analysis (fields understood and fields needing clarification)
2. DMO recommendations with priority and confidence
3. Field mapping table with Validated / Recommended status
4. Relationship map
5. Downstream dependencies (Retrieved / Predicted)
6. An ordered implementation checklist

## 4. Example input and expected recommendation

> **Illustrative only.** This is a made-up example showing the expected shape of the output. It is not real output from a live org or real customer data.

**Input (admin to agent):**

> I want to map the DLO `CustomerOrders_Home__dll`. It has `fname`, `cust_fn`, `field_A`, `ref_01`, `email_addr`, `order_total`, and `order_dt`.

**Expected recommendation (shape):**

*Fields understood*

| Source field | Likely meaning | Confidence | Needs confirmation |
|---|---|---|---|
| `fname` | First name | High | No |
| `email_addr` | Email address | High | No |
| `cust_fn` | Customer first name (possible duplicate of `fname`) | Medium | Yes |
| `field_A` | Phone number | Medium | Yes |
| `ref_01` | Order reference | Medium | Yes |

*DMO recommendations*

| DMO | Why | Priority | Confidence |
|---|---|---|---|
| Individual | Holds the person-level attributes | Required | High |
| Contact Point Email | Holds `email_addr`, which supports identity resolution | Recommended | High |
| Sales Order | Holds the order fields, since this DLO mixes customer and order entities | Recommended | Medium |

*Field mapping (excerpt)*

| Source field | Target DMO | Target field | Status |
|---|---|---|---|
| `fname` | Individual | First Name | Validated |
| `email_addr` | Contact Point Email | Email Address | Validated |
| `order_total` | Sales Order | Grand Total Amount | Recommended (target field name not yet verified) |

*Flags:* A key linking Individual to Sales Order is missing or unconfirmed. Confirm `cust_fn`, `field_A` and `ref_01` before finalizing. Downstream segments or insights that use these DMOs are listed as **Retrieved** or **Predicted**.

## 5. Benefits for Data Cloud developers

- **Faster first draft.** It reads the real schema and proposes DMOs and mappings in one conversation.
- **Fewer mapping mistakes.** Field existence and type compatibility are checked against the live org before anything is called Validated.
- **Honest about uncertainty.** Confidence levels and Validated / Recommended / Retrieved / Predicted labels show what to trust and what to double-check.
- **Handles messy sources.** It does not rely on field names alone, and it splits multi-entity DLOs into separate DMOs.
- **Identity resolution awareness.** It identifies keys and fields such as email and phone that identity resolution needs.
- **Change-impact awareness.** It points to downstream features that may be affected.
- **Repeatable implementation checklist** instead of tribal knowledge.
- **Org-specific.** It works with custom DMOs and the org's actual configuration.

## 6. Technical architecture

```mermaid
flowchart LR
    subgraph UI["Conversation"]
        USER(["Admin / developer"])
    end

    subgraph AF["Agentforce"]
        ROUTER["Agent Router"]
        SUB["Subagents<br/>DMO and Field - Relationship<br/>Dependency - Combined"]
        VARS[("Session variables<br/>dlo_name, schema, interpretations,<br/>recommended DMOs, mappings,<br/>relationships, dependencies")]
        LLM["LLM reasoning<br/>(model-config per subagent)"]
    end

    subgraph APEX["Apex invocable actions (with sharing)"]
        A1["D360GetDLOSchemaAction"]
        A2["D360LookupDMOCatalogAction"]
        A3["D360ValidateFieldMappingAction"]
        A4["D360GetDMORelationshipsAction"]
        A5["D360GetDownstreamDependenciesAction"]
    end

    subgraph D360["Data 360 metadata (Connect API CdpQuery)"]
        DLO[("DataLakeObject metadata")]
        DMO[("DataModelObject metadata")]
        CI[("CalculatedInsight metadata")]
    end

    USER <--> ROUTER --> SUB
    SUB <--> LLM
    SUB <--> VARS
    SUB --> A1 --> DLO
    SUB --> A2 --> DMO
    SUB --> A3 --> DMO
    SUB --> A4 --> DMO
    SUB --> A5 --> CI
```

### Sequence for one mapping request

```mermaid
sequenceDiagram
    actor U as Admin
    participant AG as Agent (DMO and Field Advisor)
    participant S as Apex actions
    participant M as Data 360 metadata

    U->>AG: DLO API name
    AG->>S: GetDLOSchema(dlo_api_name)
    S->>M: CdpQuery.getAllMetadata(DataLakeObject)
    M-->>S: Fields + types
    S-->>AG: field_schema, success, message
    AG->>U: Confirms DLO found, asks for business purpose
    AG->>S: LookupDMOCatalog(candidate DMO)
    S->>M: CdpQuery.getAllMetadata(DataModelObject)
    M-->>S: DMO fields + types
    S-->>AG: dmo_catalog
    loop each proposed mapping
        AG->>S: ValidateFieldMapping(source field, type, target DMO, target field)
        S->>M: Read target DMO metadata
        S-->>AG: is_valid + message
    end
    AG-->>U: Table: Validated / Recommended mappings, questions on low-confidence fields
```

### Components

| Layer | Component |
|---|---|
| Agent | Agentforce agent defined in Agent Script (router + subagents), session variables, per-subagent model configuration |
| Actions | Five Apex invocable actions, each with a defined input/output schema, `with sharing`, per-request error handling, and clear failure messages |
| Data access | `ConnectApi.CdpQuery.getAllMetadata` for the `DataLakeObject`, `DataModelObject`, and `CalculatedInsight` entities |
| Validation | Parses target field metadata and compares type categories (text, number, boolean, date, datetime) between source and target |
| Safety | Off-topic and ambiguous-request handling, escalation to a human, prompt-injection and disclosure rules, and "never answer without evidence from an action" |
| Tooling | Salesforce CLI / SFDX project, Agentforce authoring bundle, VS Code |

### Current scope and limitations (stated honestly)

- **Validation is basic.** It confirms that the field exists and that the type category is compatible. It does not check meaning, required-field coverage, or relationship correctness.
- **Relationships:** the action returns the DMO metadata for the recommended DMOs, and the agent interprets relationship information from it. It is not a full relationship graph.
- **Dependencies:** the action returns an inventory of Calculated Insights only. It does not prove that a given insight depends on a given DMO. Segments, activations, data actions, and identity resolution rulesets are not yet retrieved, so those are labelled **Predicted**.
- **No document retrieval.** The agent relies on the model's general knowledge of the Data Cloud model plus live org metadata.

## 7. Challenges and learnings

- **Grounding.** The agent works well when it must call an action before it can claim something. I wrote the instructions so that anything without a successful action result is labelled *Recommended* or *Predicted*.
- **Field meaning is the hard part.** Name matching fails on cryptic source columns, so the agent uses type, sample values, and business context, and asks the user when confidence is low.
- **Multi-entity tables.** A rule to split entities into separate DMOs improved the recommendations.
- **Honest scoping of validation.** It was tempting to call the type check "validation". I made the wording precise so users don't over-trust it.
- **Parsing metadata from Apex.** The validator works from the string form of Connect API metadata, which is brittle. A next step is to parse the structured output.
- **Agent design.** I learned how to split the work across subagents with shared session variables, route by intent, and keep each step's output as input for the next.

## 8. Possible next steps

- Retrieve real relationship definitions and keys, not only DMO metadata
- Look up dependencies across segments, activations, data actions, and identity resolution rulesets
- Check required-field coverage for each target DMO
- Add documentation retrieval (RAG) for citations on standard-model guidance
- Export the final recommendation as a mapping spec or checklist file

---

*Built as a hands-on project while working with Agentforce and Data 360.*
