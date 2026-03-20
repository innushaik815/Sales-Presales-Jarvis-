# The Story of JARVIS

> *An autonomous AI employee that never sleeps, never forgets, and gets smarter with every conversation.*

---

## Chapter 1: The Birth of an Idea

Imagine you're a presales consultant juggling dozens of accounts, competitor battle cards, deal histories, and client conversations — all scattered across files, folders, and chat threads. You need an assistant that doesn't just answer questions, but *remembers everything*, *organizes it for you*, and *gets better at helping you over time*.

That's how **JARVIS** was born — **Just A Really Versatile Intelligent System** — built inside a workspace called **OPENCODE SPACE**. Not a chatbot. Not a search tool. An *employee* that lives inside your files.

The tech stack is intentionally simple: **Python** for the brain, **Node.js** for an external database watcher, **JSON files** for memory, and a **locally-hosted LLM via Ollama** for intelligence. No heavy databases. No cloud dependencies. **All data stays on your servers** — nothing is sent externally. Everything runs locally, everything is human-readable.

---

## Chapter 2: The Architecture

At its heart, JARVIS is an **event-driven system** — 15 components that never talk to each other directly, but instead communicate through a central messenger called the **Event Bus**.

```mermaid
graph TB
    subgraph Interface["💬 User Interface"]
        UI[Chat Interface<br/>Natural language + commands]
    end

    subgraph Core["🎯 Core"]
        ORCH[Orchestrator<br/>Starts, monitors, stops<br/>all 15 components]
        EB[Event Bus<br/>Async pub/sub courier]
        CFG[Config Manager<br/>YAML + hot reload]
    end

    subgraph Observers["👁️ Observers — What JARVIS Sees"]
        FS[File System Observer<br/>Watches files via watchdog]
        CO[Conversation Observer<br/>Polls OpenCode DB]
        AAI[Account Initializer<br/>Auto-creates account folders]
        WS[Workspace Scanner<br/>Full workspace analysis]
    end

    subgraph Learners["🧠 Learners — How JARVIS Thinks"]
        CL[Conversation Learner<br/>Extracts insights + reflects]
        PR[Pattern Recognition<br/>Discovers code patterns]
    end

    subgraph Skills["⚡ Skills — What JARVIS Does"]
        CS[Conversation Summarizer<br/>Organizes by account + date]
        CI[Competitive Intelligence<br/>Builds profiles + battle cards]
        DOC[Documentation Skill<br/>Tracks + fulfills doc requests]
    end

    subgraph Infra["🔧 Infrastructure"]
        SG[Safety Guard<br/>Approval workflows]
        PM[Persona Manager<br/>Role switching]
        CE[Context Engine<br/>Knowledge assembly]
        AR[Archiver<br/>Snapshots + backups]
    end

    subgraph Storage["💾 Storage"]
        MEM[(MEMORY/<br/>Knowledge Base)]
        ACC[(ACCOUNTS/<br/>Client Data)]
    end

    ORCH -->|Manages| EB
    UI -->|Messages| EB
    FS & CO -->|Events| EB
    EB -->|Events| CL & PR
    EB -->|Events| CS & CI & DOC
    EB -->|Events| AAI
    CL & CS & CI -->|Write| MEM
    AAI -->|Write| ACC
    CE -->|Read| MEM
    CE -->|Feeds| UI
```

**How to read this diagram:**

- **Observers** sit at the edges, watching the world — file changes, new conversations, new folders. They publish events but never process them.
- **Learners** consume those events and extract intelligence — patterns from code, insights from conversations.
- **Skills** are specialized workers — one builds competitor profiles, one summarizes conversations, one tracks document requests.
- **Infrastructure** provides safety rails, persona switching, context assembly, and backups.
- **Storage** is just flat JSON files in two directories — [MEMORY/](file:///Users/syounus/Documents/OPENCODE%20SPACE/MEMORY) for knowledge and [ACCOUNTS/](file:///Users/syounus/Documents/OPENCODE%20SPACE/ACCOUNTS) for client data.
- The **Event Bus** is the only thing connecting them. Remove a component, and nothing breaks — the bus just has one fewer subscriber.

---

## Chapter 3: Waking Up

When you run [./start_jarvis](file:///Users/syounus/Documents/OPENCODE%20SPACE/start_jarvis), three processes come alive.

First, the **MCP Observer** ([mcp-opencode-observer/](file:///Users/syounus/Documents/OPENCODE%20SPACE/mcp-opencode-observer)) boots up and starts polling the OpenCode database for new conversations, filtered to only this workspace.

Second, the **Orchestrator** ([jarvis/core/orchestrator.py](file:///Users/syounus/Documents/OPENCODE%20SPACE/jarvis/core/orchestrator.py)) initializes all 15 components in strict dependency order — safety first, then observers, then learners, then skills, then the interface:

```mermaid
graph LR
    SG[Safety Guard] --> PM[Persona Manager] --> CE[Context Engine]
    CE --> FS[File Observer] --> CO[Conversation Observer]
    CO --> PR[Pattern Learner] --> CL[Conversation Learner]
    CL --> CS[Summarizer] --> CI[Competitive Intel] --> DOC[Documentation]
    DOC --> AAI[Account Init] --> SC[Scanner] --> AR[Archiver]
    AR --> WSS[WebSocket] --> UI[Interface]
```

Each component starts with a 500ms delay, giving the previous one time to settle. Safety before observation. Observation before learning. Learning before action.

Third, the **Config Manager** ([jarvis/utils/config.py](file:///Users/syounus/Documents/OPENCODE%20SPACE/jarvis/utils/config.py)) loads `jarvis.yaml` and begins watching it — hot reload every 5 seconds.

---

## Chapter 4: Observing the World

JARVIS has eyes on two things: **files** and **conversations**.

The **FileSystemObserver** ([jarvis/observers/file_system.py](file:///Users/syounus/Documents/OPENCODE%20SPACE/jarvis/observers/file_system.py)) uses Python's `watchdog` to monitor every file created, modified, deleted, or moved. On startup, it runs a backfill scan — comparing disk state to its last checkpoint in `MEMORY/state/` — catching anything that changed while JARVIS was asleep.

The **ConversationObserver** (`jarvis/observers/conversations.py`) polls the OpenCode SQLite database for new messages, filtered by workspace root.

Both feed into the Event Bus. They don't care who's listening — they just report what they see.

---

## Chapter 5: The First Conversation

A user asks: *"What do we know about this prospect?"*

Here's how that single message cascades through the system:

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Interface
    participant EB as Event Bus
    participant CL as Conversation Learner
    participant CI as Competitive Intel
    participant CB as Context Builder
    participant LLM as LLM
    participant CS as Summarizer
    participant M as MEMORY/

    U->>UI: "What do we know about this prospect?"
    UI->>EB: publish(message event)
    
    par Parallel Processing
        EB->>CL: Analyze intent & extract insights
        EB->>CI: Check for competitor keywords
    end
    
    UI->>CB: Build context for LLM
    CB->>M: Load notes, competitors, deals, patterns
    M-->>CB: Known facts + profiles
    CB->>LLM: System prompt + context + message
    LLM-->>UI: Contextual response
    
    UI->>EB: publish(response event)
    
    par Post-Response Learning
        EB->>CS: Detect account → store summary
        EB->>CL: Record experience
        EB->>CI: Extract competitor data from response
    end
    
    CS->>M: Save to accounts/ or summaries/
    CL->>M: Append to experience.jsonl
    CI->>M: Update competitor profile
```

**What's happening here:**

1. The message hits three listeners simultaneously — the learner, the competitor skill, and the doc skill
2. The Context Builder assembles everything JARVIS knows from `MEMORY/` into a rich prompt
3. The LLM generates a response locally via **Ollama** — all processing stays on your infrastructure, no data leaves your servers
4. After responding, three more components process the exchange — summarizing it, recording it as experience, and updating competitor profiles

One message in. Six components activated. Knowledge updated in three places.

---

## Chapter 6: The 30-Minute Reflection

Every half hour, the **Conversation Learner** (`jarvis/learners/conversation_learner.py`) pauses and reflects. It takes the last 100 experiences and asks the LLM: *"What patterns do you see? Where did I succeed? Where did I fail?"*

The result — saved to `MEMORY/learnings.json` (already 67KB) — includes recurring intents, user preferences, knowledge gaps, successful patterns, and unsuccessful interactions. JARVIS knows, for instance, that its user values speed over explanation, and that listing folder structures in tree format is well-received.

Next conversation, these learnings enrich the system prompt. JARVIS doesn't just remember facts — it remembers *how to be better*.

---

## Chapter 7: The Competitive Intelligence Loop

When a user mentions competitors, the **Competitive Intelligence Skill** (`jarvis/skills/competitive_intelligence.py`) activates. It loads or creates a profile in `MEMORY/competitors/`, listens to the response for positioning data, runs a second LLM pass to extract structured intelligence, and generates a **battle card** in `MEMORY/competitors/battle_cards/`.

Over time, without anyone maintaining a spreadsheet, JARVIS builds a growing competitive database from organic conversations.

---

## Chapter 8: The Self-Organizing Knowledge Base

There is no database. Just JSON files in `MEMORY/` — and they grow on their own:

```mermaid
graph LR
    A[Conversations] -->|Extract facts| N[notes.json<br/>52KB of facts & gaps]
    A -->|Log events| E[experience.jsonl<br/>57KB raw log]
    A -->|Detect accounts| S[summaries/<br/>Date-organized]
    A -->|Spot competitors| C[competitors/<br/>Profiles + battle cards]
    E -->|Reflect every 30min| L[learnings.json<br/>67KB of self-assessment]
    
    N & L & C -->|Feed into| SP[System Prompt]
    SP -->|Produces| R[Smarter Responses]
    R -->|Generate| A
```

**The virtuous cycle:** Conversations produce knowledge. Knowledge enriches future prompts. Richer prompts produce better responses. Better responses generate more insight. The system literally gets smarter by being used.

The **Account Auto-Initializer** (`jarvis/observers/account_initializer.py`) adds another dimension — when anyone creates a new folder under `ACCOUNTS/`, it auto-generates `notes.json`, `deals/`, `activities.jsonl`, `index.json`, and `summary.md`. From that moment, conversations about that client get automatically routed there.

---

## Chapter 9: The Personas

JARVIS isn't one person — it's whoever you need it to be.

The **Persona Manager** (`jarvis/persona/persona_manager.py`) maintains multiple roles: **presales** (analytical, technical, focused on architecture and integration) and **sales** (persuasive, strategic, focused on deal closure and business value). Each gets its own pattern file, interaction history, and speaking style. The active persona is tracked in `MEMORY/active_persona.json`.

A presales persona dives into integration specs. A sales persona talks timeline and budget. Same brain, different personality.

---

## Chapter 10: Feeding the Machine — Learning vs. Action

When you feed data into JARVIS — whether by chatting, adding files, or creating folders — the system follows a clear "Digest & Act" cycle. But there’s a key distinction between what it *learns* and what it *does*.

### 1. The Learning Loop (Automatic & Autonomous)
If you provide a document, a set of notes, or a conversation log, JARVIS will:
- **Index & Log**: The `FileSystemObserver` and `ConversationObserver` immediately record the event in `experience.jsonl`.
- **Extract Insights**: The `ConversationLearner` pulls out facts, user preferences, and knowledge gaps into `notes.json`.
- **Organize Knowledge**: The `ConversationSummarizer` identifies the relevant account or deal and files the data in the correct `ACCOUNTS/` or `MEMORY/` subfolder.
- **Reflect & Evolve**: During the 30-minute reflection cycle, it incorporates this new data into its long-term `learnings.json`, which directly enriches the system prompt for future interactions.

**Result**: JARVIS *becomes* the data you feed it. It doesn't just store it; it understands its context.

### 2. The Action Loop (Tool-Assisted execution)
When you ask JARVIS to *do* something with that data:
- **Workspace Commands**: It can use its `ToolExecutor` to run shell commands (`ls`, `grep`, `find`) to locate or manipulate files.
- **Document Scaffolding**: It can draft proposals, summaries, or battle cards as text or markdown based on the context it has learned.
- **Auto-Initialization**: It will automatically set up the structure for new accounts it detects.

**The Current Limit**: While JARVIS is an expert at *learning* and *organizing*, complex actions like "spin up a demo instance" or "generate a formatted PPT" are handled as **Document Requests** in the current alpha. They are logged and drafted as text, but the final execution (like provisioning infrastructure or binary file creation) is where the "hands" are still being built.

---

## Chapter 11: The Art of the Possible

If you think of JARVIS as a platform, here is an exhaustive list of what you could make it do by just plugging in new **Skills** into its existing brain:

### 💼 For the Sales Team
- **Pipeline Predictor**: Analyze all logs in `MEMORY/` and predict which deals have the highest sentiment and closing probability.
- **Auto-Proposal Generator**: Use the learned context in `notes.json` to generate a Word doc with a priced proposal and contract.
- **Objection Handler**: A real-time skill that listens to a live call and whispers the perfect answer based on competitor weaknesses it has already profiled.
- **CRM Porter**: Automatically sync all these logs and facts into your CRM, so you never have to manually enter data again.

### 📐 For the Presales Team
- **RFP Auto-Complete**: Feed in an RFP spreadsheet and let JARVIS match questions against its deep knowledge of past deals and technical notes.
- **SOW Architect**: Automatically draft a technical Statement of Work that includes the specific architecture and integration points discussed in your meetings.
- **Demo Provisioner**: A skill that calls an API to spin up a sandbox environment exactly tailored to the prospect’s industry and pain points.
- **Technical Handover**: One-click generation of the technical handover document for implementation teams, including all decisions and facts stored in `MEMORY/`.

### 🧠 For the Organization
- **Trend Analyzer**: A "Meta-Skill" that reviews `learnings.json` across *all* accounts to find common product feedback or new common competitor tactics.
- **Compliance Guard**: A skill that flags any conversation or document that violates your company's security or regulatory rules.
- **Expert Discovery**: Scan all workspace interactions to see who in your team has the most experience with a certain competitor or technical stack.

### Why this is possible:
Because JARVIS already handles the **Data Ingestion**, **LLM Context**, and **Event Flow**, you are always just *one skill away* from any new automation. The brain is ready; you just decide what the hands should do.

---

## Chapter 12: Conclusion

JARVIS today is an **alpha**. The core loop works — conversations flow in, insights are extracted, knowledge grows, and the next response is smarter than the last. Competitive intelligence builds itself. Accounts organize themselves. Reflection runs every 30 minutes with honest self-assessment.

On the drawing board: a **MetaLearner** for hypothesis testing, **AST-based code analysis**, a **vector store** for semantic search, **Docker deployment**, and a **code generator** with safety checks and rollback.

The infrastructure is ready. The Event Bus can carry any message. The Orchestrator can manage any component. The learning loop can absorb any experience.

JARVIS isn't finished. But it's already learning.

---

> *"Every conversation makes it sharper. Every file change makes it more aware. Every reflection makes it more honest about its own limitations. JARVIS is not a tool you use — it's an employee that grows."*
