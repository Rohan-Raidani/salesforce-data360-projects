# Salesforce Personalization RTDG Dashboard

A Lightning Web Component (LWC) that runs inside a Salesforce org. It shows a unified, real-time view of one customer's profile and behavioral event stream. The data comes from Data 360 (Data Cloud) real-time Data Graphs (RTDG).

> **Note:** The source code is private and is not in this repository. This README describes the problem, the architecture, the approach, and what I learned.

---

## 1. Objective and background

Salesforce Personalization (the successor to Evergage / Interaction Studio) works from a customer's behavior: page views, product views, cart actions, purchases, and similar events. Evergage's **Event Stream** gave marketers and developers a way to type in a person's ID and watch what that person had done, newest first, with the full payload of each event.

I wanted to bring that visibility to the Data 360 world. I had three goals:

- **Pick a Data Space, a Data Graph, and an Individual ID** and see that person's data.
- **Show the real-time profile** the same way personalization decisions would see it.
- **Browse the raw engagement events** as a time-ordered stream, with a way to inspect each event's JSON.

The result is a single Lightning tab, **Personalization 360**, that works for any real-time Data Graph in any Data Space in the org.

## 2. Why recreate the Evergage Interaction Studio event-stream experience?

- **Debugging needs visibility.** When a recommendation or personalization decision looks wrong, the first question is "what does the platform know about this person right now?" The Evergage event stream answered that quickly. There was no equivalent one-screen answer in the new stack.
- **Moving platforms shouldn't mean losing the tooling.** Teams moving from Interaction Studio to Salesforce Personalization on Data 360 lose a familiar workflow. Recreating it removes a barrier during migration and validation.
- **Data Cloud is powerful but indirect to inspect.** The data is spread across profile DMOs, engagement DMOs, calculated insights, and segment membership. Seeing it normally means writing queries or clicking through several tools. I wanted one screen that does the lookup for you.
- **It builds understanding.** Rebuilding the experience forced me to learn how Data Graphs, DMOs, identity resolution, and real-time lookups fit together.

## 3. How RTDG fits into the architecture

A **real-time Data Graph** is a pre-built, denormalized JSON view of a Data 360 entity (here, an Individual). It joins profile objects, engagement objects, calculated insights, and segment membership into one document. Data 360 keeps it ready for low-latency reads, so a single lookup returns the whole picture.

That is why it suits this dashboard, and why it is also what personalization decisioning reads at runtime. Seeing the RTDG payload is seeing what the personalization engine sees.

### Where RTDG sits in the data pipeline

```mermaid
flowchart LR
    A["Web / app events"] --> B["Data 360 ingestion"]
    B --> C["Data Model Objects<br/>(profile + engagement)"]
    C --> D["Identity resolution<br/>(Unified Individual)"]
    D --> E["Real-Time Data Graph<br/>(JSON, low latency)"]
    E --> F["Personalization decisions<br/>(runtime, production)"]
    E --> G["Personalization 360 dashboard<br/>(this project: inspect / debug)"]

    style G fill:#0176d3,color:#fff,stroke:#014486
    style E fill:#e8f4fd,stroke:#0176d3
```

### Application architecture

```mermaid
flowchart TB
    subgraph Browser["Lightning Experience (browser)"]
        UI["Personalization 360 LWC<br/>Event Stream - Overview - DMO Explorer<br/>RTDG JSON - Graph objects"]
    end

    subgraph Apex["Apex layer (with sharing)"]
        CTRL["P360Controller<br/>@AuraEnabled methods"]
        PARSE["Metadata parser<br/>+ SOQL builder (validated)"]
        CACHE["Platform Cache<br/>partition"]
    end

    subgraph D360["Data 360 (Data Cloud)"]
        ACT1["cdpGetDataGraphMetadata<br/>(invocable action)"]
        ACT2["cdpGetDataGraphByLookup<br/>(invocable action)"]
        DMO[("DMOs<br/>profile + engagement")]
        RTDG[("Real-Time Data Graph")]
    end

    SETUP[("Data Spaces + Data Graph<br/>definitions")]

    UI -->|"getDataSpaces / getDataGraph"| CTRL
    UI -->|"retrieveRealTime"| CTRL
    UI -->|"retrieveDmoData"| CTRL
    CTRL --> SETUP
    CTRL <--> CACHE
    CTRL --> PARSE
    CTRL --> ACT1
    CTRL --> ACT2
    ACT2 --> RTDG
    PARSE -->|"dynamic SOQL"| DMO
```

### Request flow (two-phase loading)

```mermaid
sequenceDiagram
    actor U as User
    participant L as LWC
    participant A as Apex Controller
    participant C as Platform Cache
    participant D as Data 360

    U->>L: Pick Data Space, Data Graph, enter Individual ID
    L->>A: getDataSpaces() / getDataGraph()
    A-->>L: Dropdown options

    U->>L: Retrieve
    rect rgb(232, 244, 253)
    Note over L,D: Phase 1 - fast (real-time)
    L->>A: retrieveRealTime()
    A->>C: Graph metadata cached?
    alt cache miss or Hard Refresh
        A->>D: cdpGetDataGraphMetadata
        D-->>A: Metadata
        A->>C: Store (per graph)
    end
    A->>D: cdpGetDataGraphByLookup (never cached)
    D-->>A: RTDG JSON
    A-->>L: Payload + required fields
    L-->>U: Event Stream renders
    end

    rect rgb(243, 243, 243)
    Note over L,D: Phase 2 - slower (background)
    L->>A: retrieveDmoData(realTimeJson)
    A->>C: DMO data cached?
    alt cache miss or Hard Refresh
        A->>D: Per-DMO queries, scoped to individual
        D-->>A: Rows
        A->>C: Store (per graph + individual)
    end
    A-->>L: Profile + engagement rows
    L-->>U: Overview + DMO Explorer fill in
    end
```


Inside the dashboard there are two data paths with different speeds:

| Path | Source | Speed | Powers |
|---|---|---|---|
| **Real-time** | RTDG lookup | Fast | Event Stream, RTDG JSON, Graph objects |
| **DMO** | Per-object queries on the Data Graph's DMOs | Slower | Overview, DMO Explorer |

## 4. Implementation approach

**1. Discover, don't hard-code.**
The dropdowns are driven by the org's metadata. The first lists Data Spaces, the second lists the real-time Data Graphs in the chosen space, and the third takes the Individual ID. Nothing in the component is tied to one specific graph.

**2. Read the Data Graph's own metadata.**
I use the Data Graph metadata to work out which profile objects, engagement objects, calculated insights, and segment-membership objects the graph contains, and which field links back to the identity record. The dashboard builds itself from that.

**3. Look up the real-time payload.**
Using the identity-link object, the Individual ID is resolved to a real-time Data Graph record. This payload is never cached, so a refresh always shows the current state.

**4. Turn the payload into an event stream.**
Engagement records are pulled out of the nested JSON by walking the graph's JSON paths, with a fallback key search when the path comes back empty. They are then normalized into one list:

- the timestamp field is detected by naming pattern
- the action field is detected by naming pattern
- events are sorted newest first
- each row has an expandable "View JSON" panel

**5. Load in two phases so the UI feels instant.**
The fast real-time call renders the Event Stream first. The slower DMO queries then run in the background and fill in the Overview and DMO Explorer tabs. A request-id guard discards stale responses if the user changes the selection mid-flight.

**6. Cache what is expensive and stable.**
Data Graph metadata and the derived field lists are cached per graph. DMO results are cached per graph and Individual. The real-time payload is never cached. A **Hard Refresh** button bypasses every cache.

**7. Keep it safe.**
The Apex runs `with sharing`. Field and object names that come from metadata are validated against a strict identifier pattern before being used in dynamic queries. Queries are always scoped to the individual, and row counts per object are capped.

### Caching strategy

```mermaid
flowchart LR
    subgraph Cached["Cached in Platform Cache (TTL 1 day)"]
        M["Data Graph metadata<br/>key: graph"]
        F["Derived field lists<br/>key: graph"]
        DD["DMO rows<br/>key: graph + individual"]
    end
    subgraph Live["Always live"]
        R["Real-time Data Graph payload"]
    end
    HR["Hard Refresh"] -.->|"bypasses"| Cached
    HR -.->|"re-reads"| Live
```

### Metadata-driven object discovery

```mermaid
flowchart TD
    A["Data Graph metadata"] --> B["Walk hierarchy<br/>(sourceObject and children)"]
    B --> C{"Classify each object"}
    C --> P["Profile DMOs"]
    C --> E["Engagement DMOs"]
    C --> CI["Calculated insights"]
    C --> S["Segment membership"]
    C --> L["Identity-link DMO"]
    B --> D["De-duplicate objects<br/>merge field lists"]
    L --> LK["Lookup key for real-time call"]
    E --> JP["JSON paths"]
    JP --> ES["Event Stream rows<br/>(timestamp + action auto-detected)"]
```

### UI tabs

| Tab | What it shows |
|---|---|
| **Event Stream** | Real-time engagement events, newest first, paginated, with per-event JSON |
| **Overview** | Profile data for the individual in readable cards |
| **DMO Explorer** | Events from direct DMO queries, for cross-checking the stream |
| **RTDG JSON** | The raw real-time Data Graph payload, with copy-to-clipboard |
| **Graph objects** | Which profile, engagement, insight, and segment objects the graph declares and which fields it uses |

## 5. Technologies and Salesforce components

**Salesforce platform**
- Data 360 (Data Cloud): Data Spaces, Data Model Objects (DMOs), identity resolution / Unified Individual, calculated insights, segments
- Real-Time Data Graphs
- Data Cloud standard invocable actions, called from Apex to read Data Graph metadata and run real-time lookups
- Apex controller (`@AuraEnabled`, `with sharing`) plus an Apex test class with mocked Data Cloud responses
- Lightning Web Components with Lightning Base Components and SLDS styling
- Custom Lightning tab and Lightning App Page
- Org Platform Cache (a dedicated partition) for the metadata and DMO caches
- Dynamic SOQL with input validation

**Tooling**
- Salesforce CLI / SFDX project structure (source format, API v66.0)
- JavaScript (ES modules), HTML, CSS
- VS Code

## 6. Challenges and learnings

**Making a slow lookup feel fast.**
Querying many DMOs per Individual is slow, while the RTDG lookup is quick. Splitting retrieval into two calls (real-time first, DMOs in the background) made the Event Stream appear almost immediately. I learned to design for perceived performance, not only total time.

**Stale responses and race conditions.**
Changing the graph or Individual while a request was in flight could paint old data. A request counter that invalidates earlier calls fixed it cleanly.

**Nested, inconsistent JSON.**
Real-time Data Graph payloads are deeply nested, and the shape depends on how the graph is modeled. I wrote a path walker that expands arrays as it goes. I also added fallbacks so a path mismatch doesn't produce a blank screen.

**Generic rather than hard-coded.**
I wanted any Data Graph to work. That meant deriving everything from the graph's metadata: which objects are profile versus engagement, how they join, and which field is the timestamp. The metadata hierarchy has repeated objects and join-only objects, so I had to de-duplicate and merge field lists.

**Caching correctly.**
Metadata describes the graph, so it is keyed by graph. DMO data belongs to a person, so it is keyed by graph and Individual. The live payload must never be cached. Old cache entries with an outdated shape are treated as misses and rebuilt. Getting these boundaries right mattered more than the caching itself.

**Governor limits and safety in dynamic SOQL.**
Metadata-driven queries mean identifiers come from data, not code. Strict validation, per-individual scoping, and row caps keep the tool safe and within limits.

**Testing without a live Data Cloud.**
Data Cloud actions can't run in a normal Apex test. I made the integration points testable (`@TestVisible`) so the metadata parsing and bucketing logic could be tested against realistic sample responses.

**Takeaways**
- How the pieces of Data 360 fit together: DMOs, identity resolution, Data Graphs, and the real-time layer.
- Debugging personalization is mostly about being able to see the data the engine sees.
- A small, focused internal tool can be more useful than a large platform feature for day-to-day validation work.

## 7. Possible next steps

- Live auto-refresh or polling of the event stream
- Filtering by event type, action, or date range
- Side-by-side comparison of two individuals or two graphs
- Export of events to CSV

---

*Built as a hands-on project while working with Salesforce Personalization and Data 360.*
