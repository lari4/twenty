# AI Agent Pipelines Documentation

This document provides a comprehensive overview of all AI agent workflows and pipelines in the Twenty CRM application. Each pipeline is documented with ASCII diagrams showing the flow of data and control between components.

## Table of Contents

1. [Chat Message Flow Pipeline](#1-chat-message-flow-pipeline)
2. [Agent Handoff Pipeline](#2-agent-handoff-pipeline)
3. [Workflow AI Action Pipeline](#3-workflow-ai-action-pipeline)
4. [Meeting Transcript Analysis Pipeline](#4-meeting-transcript-analysis-pipeline)
5. [Agent Execution Pipeline](#5-agent-execution-pipeline)
6. [Thread Title Generation Pipeline](#6-thread-title-generation-pipeline)
7. [Helper Agent Documentation Search Pipeline](#7-helper-agent-documentation-search-pipeline)

---

## 1. Chat Message Flow Pipeline

**Purpose:** Routes incoming user messages to the most appropriate specialized agent and returns the response.

**Components:**
- AI Router Service
- Specialized Agents (Helper, Workflow Builder, Data Manipulator, Data Navigator)
- Agent Execution Service

**Data Flow:**

```
┌─────────────────┐
│  User Message   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│     AI Router Service                   │
│  - Analyzes conversation history        │
│  - Analyzes current message             │
│  - Uses fast model (haiku/gpt-4o-mini)  │
│  - Temperature: 0.1                     │
└────────┬────────────────────────────────┘
         │
         │ System Prompt:
         │ "You are an AI router that decides which agent
         │  should handle a user's message..."
         │
         │ User Prompt:
         │ "Conversation history: {...}
         │  Current user message: {...}
         │  Which agent should handle this message?"
         │
         ▼
┌─────────────────────────────────────────┐
│   Agent Selection Decision              │
│   Returns: { agentId: "xxx-xxx-xxx" }   │
└────────┬────────────────────────────────┘
         │
         ├──────────────┬──────────────┬──────────────┬──────────────┐
         ▼              ▼              ▼              ▼              ▼
   ┌─────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌─────────┐
   │ Helper  │   │ Workflow │   │   Data   │   │   Data   │   │ Custom  │
   │ Agent   │   │ Builder  │   │Manipulate│   │Navigator │   │ Agent   │
   └────┬────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬────┘
        │             │              │              │              │
        └─────────────┴──────────────┴──────────────┴──────────────┘
                                     │
                                     ▼
                         ┌────────────────────────┐
                         │ Agent Execution        │
                         │ (See Pipeline #5)      │
                         └───────────┬────────────┘
                                     │
                                     ▼
                         ┌────────────────────────┐
                         │   Response to User     │
                         └────────────────────────┘
```

**Key Prompts Used:**
1. AI Router System Prompt (see PROMPTS_DOCUMENTATION.md)
2. Selected Agent's specific prompt
3. AGENT_CHAT system prompt (combined with agent prompt)

**Fallback Behavior:**
- If routing fails → Falls back to Helper Agent
- If no agents available → Returns null
- If only one agent available → Skips routing, uses that agent

---

## 2. Agent Handoff Pipeline

**Purpose:** Allows the main chat agent to seamlessly consult with specialized agents for tasks requiring specific expertise, presenting the specialist's response as its own.

**Components:**
- Main Chat Agent (AGENT_CHAT prompt)
- Handoff Tool
- Specialized Agents
- Agent Handoff Executor Service

**Data Flow:**

```
┌─────────────────────────────────────────┐
│  User asks complex question requiring   │
│  specialized knowledge (e.g., "Create   │
│  a workflow to email leads weekly")     │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│     Main Chat Agent                     │
│  System Prompt: AGENT_CHAT              │
│  - Recognizes need for specialist       │
│  - Key instruction: "Do not respond     │
│    with text about transferring"        │
│  - Execute handoff tool immediately     │
└────────────┬────────────────────────────┘
             │
             │ Invokes handoff tool with:
             │ - targetAgentId: "workflow-builder"
             │ - userPrompt: original question
             │
             ▼
┌─────────────────────────────────────────┐
│   Agent Handoff Executor Service        │
│  - Validates target agent exists        │
│  - Checks permissions                   │
│  - Prepares execution context           │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Specialized Agent Execution           │
│  (e.g., Workflow Builder Agent)         │
│  - Receives: user's original question   │
│  - Uses specialized prompt              │
│  - Has access to specialized tools      │
│  - Generates expert response            │
└────────────┬────────────────────────────┘
             │
             │ Returns response with:
             │ - Result text
             │ - Tool call history
             │ - Token usage
             │
             ▼
┌─────────────────────────────────────────┐
│   Handoff Tool Returns Result           │
│  - Passes specialist response back      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Main Chat Agent                       │
│  - Receives specialist's response       │
│  - Presents it as own knowledge         │
│  - Maintains consistent voice           │
│  - User unaware of handoff              │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Response Delivered to User            │
│  Appears as seamless single response    │
└─────────────────────────────────────────┘
```

**Key Prompts Used:**
1. AGENT_CHAT system prompt (main agent)
2. Specialized agent's prompt (e.g., Workflow Builder prompt)
3. Agent's custom tools and permissions

**Important Notes:**
- Handoff is transparent to user
- Main agent MUST NOT say "let me transfer you" or similar
- Specialist response is used directly as if main agent knew the answer
- Tool call results are preserved in conversation history

---

## 3. Workflow AI Action Pipeline

**Purpose:** Executes AI agents as part of automated workflows, with optional structured output generation for use in subsequent workflow steps.

**Components:**
- Workflow Trigger (DATABASE_EVENT, MANUAL, CRON, WEBHOOK)
- AI Agent Executor Service
- Tool Adapter Service
- Output Generator (optional)

**Data Flow:**

```
┌─────────────────────────────────────────┐
│   Workflow Trigger Fires                │
│  - Database event (e.g., new lead)      │
│  - Manual trigger by user               │
│  - Scheduled cron job                   │
│  - Webhook from external system         │
└────────────┬────────────────────────────┘
             │
             │ Workflow context data:
             │ - Trigger payload
             │ - Previous step outputs
             │ - Workflow variables
             │
             ▼
┌─────────────────────────────────────────┐
│   AI Agent Workflow Action Step         │
│  Configuration:                         │
│  - agentId: selected agent              │
│  - userPrompt: instruction              │
│  - outputSchema: (optional) structure   │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   AI Agent Executor Service             │
│  1. Resolve agent configuration         │
│  2. Get agent role permissions          │
│  3. Generate tools based on perms       │
│  4. Build system prompt                 │
└────────────┬────────────────────────────┘
             │
             │ System Prompt Template:
             │ "You are executing as part of a workflow
             │  automation. {agent.prompt}"
             │
             │ User Prompt: from workflow config
             │
             ▼
┌─────────────────────────────────────────┐
│   generateText() - Phase 1              │
│  - Agent's configured model             │
│  - Tools: based on role permissions     │
│  - Max steps: configured limit          │
│  - Can call tools (DB queries, HTTP)    │
└────────────┬────────────────────────────┘
             │
             │ Returns:
             │ - Text response
             │ - Tool call history
             │ - Token usage
             │
             ▼
        ┌────┴────┐
        │         │
        │ Has     │ No
        │ Output  ├────────────────────┐
        │ Schema? │                    │
        │         │                    │
        └────┬────┘                    │
             │ Yes                     │
             ▼                         │
┌─────────────────────────────────────┐   │
│   generateObject() - Phase 2        │   │
│  System: OUTPUT_GENERATOR prompt    │   │
│  "Convert execution results into    │   │
│   structured format..."             │   │
│                                     │   │
│  User Prompt:                       │   │
│  "Based on the following execution  │   │
│   results, generate structured      │   │
│   output according to schema:       │   │
│   Execution Results: {textResponse}"│   │
│                                     │   │
│  Schema: Zod schema from config     │   │
└────────────┬────────────────────────┘   │
             │                             │
             │ Returns:                    │
             │ - Structured JSON object    │
             │ - Conforms to schema        │
             │ - Additional token usage    │
             │                             │
             ▼                             ▼
┌────────────────────────────────────────────┐
│   Workflow Action Result                   │
│  - If schema: structured object            │
│  - If no schema: { response: "text..." }   │
│  - Available to next workflow steps        │
│  - Can be referenced: {{stepId.fieldName}} │
└────────────┬───────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Next Workflow Step                    │
│  - Can use AI action result data        │
│  - Examples: Send email, Create record  │
└─────────────────────────────────────────┘
```

**Key Prompts Used:**
1. Workflow execution system prompt: `"You are executing as part of a workflow automation. {agent.prompt}"`
2. Agent's specific prompt (appended to system prompt)
3. OUTPUT_GENERATOR prompt (if structured output needed)
4. User-provided workflow prompt

**Data References in Prompts:**
- User can reference previous steps: `{{step1.fieldName}}`
- User can reference trigger data: `{{trigger.recordId}}`
- Agent sees resolved values in its prompt

**Example Use Case:**
```
Trigger: New lead created
Step 1 (AI Agent): Research company from lead.companyName
  → Output: { industry: "SaaS", size: "50-100", funding: "Series A" }
Step 2 (Send Email): Use {{step1.industry}} to personalize email
```

---

## 4. Meeting Transcript Analysis Pipeline

**Purpose:** Processes meeting transcripts to extract summaries, key points, action items, and automatically create notes and tasks in the CRM.

**Components:**
- Meeting Transcript Webhook Handler
- OpenAI API (gpt-4o-mini)
- Twenty REST API
- Task and Note Creation Services

**Data Flow:**

```
┌─────────────────────────────────────────┐
│   Meeting Transcript Submitted          │
│  Via webhook/API with:                  │
│  - transcript: full text                │
│  - meetingTitle: (optional)             │
│  - meetingDate: (optional)              │
│  - participants: (optional)             │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   OpenAI Chat Completion                │
│  Model: gpt-4o-mini                     │
│  Temperature: 0.3                       │
│  Response Format: JSON                  │
└────────────┬────────────────────────────┘
             │
             │ System Prompt (Advanced Version):
             │ "You are a meeting analysis assistant.
             │  When multiple people work on the same
             │  deliverable, create ONE task (not multiple).
             │  ALWAYS assign tasks to someone and ALWAYS
             │  extract due dates when time references are
             │  mentioned..."
             │
             │ User Prompt:
             │ "Analyze the following meeting transcript
             │  and extract:
             │  1. A concise summary (2-3 sentences)
             │  2. Key discussion points (bullet list)
             │  3. Action items with titles, descriptions,
             │     and any mentioned assignees or due dates
             │
             │  🚨 CRITICAL RULE: When multiple people work
             │  on same deliverable → ONE task only
             │  - Task title = main deliverable
             │  - Assignee = person doing FINAL/CRITICAL step
             │  - Description = ALL people and roles
             │
             │  Priority order for assignees:
             │  reviewer > creator, coordinator > contributor
             │
             │  Transcript: {transcript}"
             │
             ▼
┌─────────────────────────────────────────┐
│   AI Analysis Result                    │
│  {                                      │
│    summary: "Meeting focused on...",    │
│    keyPoints: ["Discussed X", "..."],   │
│    actionItems: [                       │
│      {                                  │
│        title: "Complete report",        │
│        description: "Full context...",  │
│        assignee: "John",                │
│        dueDate: "2025-11-15"           │
│      }                                  │
│    ],                                   │
│    commitments: []                      │
│  }                                      │
└────────────┬────────────────────────────┘
             │
             ├─────────────────┬──────────────────┐
             │                 │                  │
             ▼                 ▼                  ▼
┌──────────────────┐  ┌───────────────┐  ┌──────────────────┐
│  Create Note     │  │ Create Tasks  │  │ Link Records     │
│  via REST API    │  │ via REST API  │  │ (Person/Company) │
│                  │  │               │  │                  │
│  POST /notes     │  │ POST /tasks   │  │ Update relations │
│  {               │  │ (one per      │  │ between entities │
│    title: "...", │  │  action item) │  │                  │
│    bodyV2: {     │  │               │  │                  │
│      markdown    │  │               │  │                  │
│    }             │  │               │  │                  │
│  }               │  │               │  │                  │
└──────────────────┘  └───────────────┘  └──────────────────┘
             │                 │                  │
             └─────────────────┴──────────────────┘
                               │
                               ▼
             ┌─────────────────────────────────────┐
             │   Return Success Response           │
             │  - noteId                           │
             │  - taskIds: []                      │
             │  - linkedPersonIds: []              │
             │  - message: "Processing complete"   │
             └─────────────────────────────────────┘
```

**Key Prompts Used:**
1. **Simple Version**: Basic meeting analysis system prompt
2. **Advanced Version**: Task consolidation system prompt with priority rules

**Task Consolidation Logic (Advanced):**

```
Input: "Brian will finalize deck. Irfan will review before Monday."

❌ WRONG (2 tasks):
  Task 1: Finalize deck → Brian
  Task 2: Review deck → Irfan

✅ CORRECT (1 task):
  Task: "Finalize and present investor deck"
  Assignee: Irfan (reviewer - higher priority than creator)
  Due Date: "2025-11-03" (next Monday)
  Description: "Brian will finalize the deck. Irfan will review
               before the presentation on Monday."
```

**Assignee Priority Rules:**
1. Reviewer > Creator
2. Coordinator > Contributor
3. Approver > Submitter
4. Presenter > Preparer

**Date Parsing Examples:**
- "next Monday" → Calculate from meeting date
- "end of week" → Following Friday
- "in 3 days" → Meeting date + 3 days
- "November 15" → "2025-11-15"

**Error Handling:**
- Failed AI parsing → Use fallback title from transcript
- Missing assignee → Create unassigned task
- Person not found → Link task to meeting participant or leave unlinked
- Invalid date → Omit due date field

---

## 5. Agent Execution Pipeline

**Purpose:** Core pipeline for executing any AI agent with tools, permissions, and context. This is the fundamental execution flow used by all agent types.

**Components:**
- Agent Execution Service
- AI Model Registry
- Tool Generator Service
- Tool Adapter Service
- Permission System

**Data Flow:**

```
┌─────────────────────────────────────────┐
│   Agent Execution Request               │
│  Input:                                 │
│  - agent: AgentEntity                   │
│  - userPrompt: string                   │
│  - schema: (optional) OutputSchema      │
│  - actorContext: permissions            │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   1. Resolve Model Configuration        │
│  - Check agent.modelId                  │
│  - If "auto": use default model         │
│  - If specific: validate availability   │
│  - Return LanguageModel instance        │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   2. Get Agent Role & Permissions       │
│  - Query RoleTargetsEntity              │
│  - Find role assigned to agent          │
│  - Build RolePermissionConfig           │
│    (unionOf, intersectionOf)            │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   3. Generate Tools (ToolSet)           │
│  A. Database Tools (Dynamic)            │
│     - Query workspace object metadata   │
│     - Generate CRUD tools per object    │
│     - Apply permission filters          │
│     - Examples:                         │
│       * findManyCompany                 │
│       * createOnePerson                 │
│       * updateOneTask                   │
│  B. Action Tools (Static)               │
│     - HTTP Tool (if permitted)          │
│     - Send Email Tool (if permitted)    │
│     - Search Articles Tool              │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   4. Build System Prompt                │
│  Base prompt depends on context:        │
│  - Chat: AGENT_CHAT + agent.prompt      │
│  - Workflow: "You are executing as      │
│    part of a workflow automation.       │
│    {agent.prompt}"                      │
│  - Handoff: agent.prompt directly       │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   5. Execute with generateText()        │
│  Configuration:                         │
│  - system: built system prompt          │
│  - prompt: userPrompt                   │
│  - tools: generated ToolSet             │
│  - model: resolved model                │
│  - stopWhen: stepCountIs(MAX_STEPS)     │
│  - experimental_telemetry: enabled      │
│                                         │
│  Execution:                             │
│  - Agent analyzes prompt                │
│  - Decides which tools to call          │
│  - Executes tools sequentially          │
│  - Continues until complete or max steps│
└────────────┬────────────────────────────┘
             │
             │ Returns:
             │ - text: agent's response
             │ - steps: tool call history
             │ - usage: token counts
             │
             ▼
        ┌────┴────┐
        │         │
        │ Schema  │ No → Return text response
        │ Provided│      { response: text }
        │    ?    │
        └────┬────┘
             │ Yes
             ▼
┌─────────────────────────────────────────┐
│   6. Generate Structured Output         │
│  (Optional - only if schema provided)   │
│                                         │
│  Uses generateObject():                 │
│  - system: OUTPUT_GENERATOR prompt      │
│  - prompt: "Based on execution results: │
│            {text}, generate structured  │
│            output according to schema"  │
│  - schema: convertToZod(outputSchema)   │
│  - model: same model                    │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Agent Execution Result                │
│  {                                      │
│    result: object or { response: text },│
│    usage: {                             │
│      inputTokens: number,               │
│      outputTokens: number,              │
│      totalTokens: number                │
│    }                                    │
│  }                                      │
└─────────────────────────────────────────┘
```

**Tool Generation Example:**

For a workspace with Company and Person objects, if agent has READ permission:

```javascript
Tools generated:
{
  findManyCompany: {
    description: "Find multiple Company records with filtering...",
    parameters: { filter, orderBy, limit, ... }
  },
  findOneCompany: {
    description: "Find a single Company record by ID...",
    parameters: { id }
  },
  findManyPerson: { ... },
  findOnePerson: { ... }
}

If agent has WRITE permission, also includes:
{
  createOneCompany: { ... },
  updateOneCompany: { ... },
  createOnePerson: { ... },
  updateOnePerson: { ... }
}
```

**Permission Model:**
- **unionOf**: Agent has ANY of the listed roles' permissions (OR logic)
- **intersectionOf**: Agent has ALL of the listed roles' permissions (AND logic)
- Can be nested for complex permission logic

**Max Steps Configuration:**
- Prevents infinite loops in tool calling
- Typical value: 10-20 steps
- If reached, execution stops and returns current state

---

## 6. Thread Title Generation Pipeline

**Purpose:** Automatically generates concise, descriptive titles for new chat threads based on the first user message.

**Components:**
- Agent Title Generation Service
- AI Model Registry (uses fast model)

**Data Flow:**

```
┌─────────────────────────────────────────┐
│   New Chat Thread Created               │
│  First user message received            │
│  messageContent: "How do I create..."   │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Agent Title Generation Service        │
│  1. Get default speed model             │
│     (haiku or gpt-4o-mini)              │
│  2. Call generateText()                 │
└────────────┬────────────────────────────┘
             │
             │ Prompt:
             │ "Generate a concise, descriptive title
             │  (maximum 60 characters) for a chat thread
             │  based on the following message. The title
             │  should capture the main topic or purpose of
             │  the conversation. Return only the title,
             │  nothing else. Message: '{messageContent}'"
             │
             ▼
┌─────────────────────────────────────────┐
│   AI Generates Title                    │
│  Examples:                              │
│  - "Create Workflow Guide"              │
│  - "Lead Scoring Setup"                 │
│  - "Export Contact List"                │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Clean Title Text                      │
│  - Remove surrounding quotes            │
│  - Trim whitespace                      │
│  - Replace multiple spaces              │
│  - Ensure ≤ 60 characters               │
└────────────┬────────────────────────────┘
             │
             ▼
        ┌────┴────┐
        │         │
        │ Success │ No → Fallback
        │    ?    ├────────────────┐
        └────┬────┘                │
             │ Yes                 │
             ▼                     ▼
┌────────────────────┐  ┌─────────────────────┐
│  Use AI Title      │  │  Fallback Title     │
│  "Create Workflow  │  │  - Take first 50    │
│   Guide"           │  │    chars of message │
│                    │  │  - Add "..." if     │
│                    │  │    truncated        │
└────────┬───────────┘  └──────────┬──────────┘
         │                         │
         └─────────┬───────────────┘
                   │
                   ▼
         ┌─────────────────────┐
         │  Set Thread Title   │
         │  in Database        │
         └─────────────────────┘
```

**Error Handling:**
- AI model unavailable → Use fallback title generation
- AI call fails → Use fallback title generation
- Title too long → Truncate to 60 characters
- Empty title → Use fallback from message content

**Optimization:**
- Uses fast, cheap model (haiku/gpt-4o-mini)
- Simple, single-shot generation (no tools)
- Minimal token usage (~50-100 tokens)
- Runs asynchronously, doesn't block thread creation

---

## 7. Helper Agent Documentation Search Pipeline

**Purpose:** Specialized pipeline for the Helper Agent to search Twenty documentation and provide accurate, documentation-based answers to user questions.

**Components:**
- Helper Agent
- Search Articles Tool
- Mintlify Documentation API
- Agent Execution Pipeline (#5)

**Data Flow:**

```
┌─────────────────────────────────────────┐
│   User Asks Documentation Question      │
│  Examples:                              │
│  - "How do I set up email sync?"        │
│  - "What is a workflow trigger?"        │
│  - "How to customize field types?"      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   AI Router → Selects Helper Agent      │
│  (See Pipeline #1)                      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Helper Agent Execution Begins         │
│  System Prompt includes:                │
│  - "You are a Helper Agent specialized  │
│    in assisting users with questions    │
│    about how to use Twenty CRM"         │
│  - "Search First: When a user asks a    │
│    question, use the searchArticles     │
│    tool to find relevant documentation" │
│  - "Always base your answers on         │
│    official Twenty documentation"       │
└────────────┬────────────────────────────┘
             │
             │ Agent analyzes question and
             │ decides to use searchArticles tool
             │
             ▼
┌─────────────────────────────────────────┐
│   Tool Call: searchArticles             │
│  Input:                                 │
│  {                                      │
│    query: "email sync setup"            │
│  }                                      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│   Search Articles Tool Execution        │
│  1. POST to Mintlify API                │
│     (or fallback proxy)                 │
│  2. Search Twenty documentation         │
│  3. Return top 10 results               │
└────────────┬────────────────────────────┘
             │
             │ Returns:
             │ {
             │   success: true,
             │   message: "Found 5 relevant articles",
             │   result: [
             │     {
             │       title: "Email Sync Setup",
             │       url: "https://...",
             │       content: "To set up...",
             │       snippet: "..."
             │     },
             │     ...
             │   ]
             │ }
             │
             ▼
┌─────────────────────────────────────────┐
│   Helper Agent Processes Results        │
│  1. Read article content                │
│  2. Synthesize relevant information     │
│  3. Extract step-by-step instructions   │
│  4. Note important warnings/prereqs     │
└────────────┬────────────────────────────┘
             │
             ▼
        ┌────┴────┐
        │         │
        │ Need    │ No → Generate response
        │ More    ├─────────────────┐
        │ Info?   │                 │
        └────┬────┘                 │
             │ Yes                  │
             │                      │
             │ Call searchArticles  │
             │ again with refined   │
             │ query                │
             │                      │
             └──────────────┐       │
                            │       │
                            ▼       ▼
             ┌──────────────────────────────┐
             │  Helper Agent Response       │
             │  Formatted with:             │
             │  - Clear explanation         │
             │  - Step-by-step guide        │
             │  - Code examples (if any)    │
             │  - Important notes           │
             │  - Links to documentation    │
             │  - Suggestions for related   │
             │    topics                    │
             └──────────────┬───────────────┘
                            │
                            ▼
             ┌──────────────────────────────┐
             │  Response Delivered to User  │
             │  Example:                    │
             │  "To set up email sync:      │
             │   1. Navigate to Settings... │
             │   2. Connect your account... │
             │   ...                        │
             │   📚 See: [Email Setup](...)"│
             └──────────────────────────────┘
```

**Key Features:**

1. **Multi-Search Capability**
   - Agent can call searchArticles multiple times
   - Refines queries based on initial results
   - Combines information from multiple articles

2. **Search Strategy**
   - First search: Broad query based on user question
   - Subsequent searches: Specific topics found in initial results
   - Example: "workflows" → then "workflow triggers" → then "database event triggers"

3. **Response Quality**
   - Always includes source documentation links
   - Structures responses with markdown (headings, lists, code blocks)
   - Provides context and explains concepts
   - Honest about limitations when docs don't have answers

4. **No Search Results Fallback**
   ```
   If searchArticles returns no results:
   - Agent acknowledges documentation gap honestly
   - Suggests related topics that might help
   - Recommends checking Twenty's GitHub or community
   - Does NOT make up information
   ```

---

## Summary: Pipeline Interconnections

The seven pipelines documented above work together to create a comprehensive AI agent system in Twenty CRM:

### Primary User-Facing Pipelines

1. **Chat Message Flow** (#1) - Entry point for all user interactions
   - Calls **AI Router** to select appropriate agent
   - Uses **Agent Execution** (#5) to run selected agent
   - May trigger **Agent Handoff** (#2) for specialist consultation
   - May invoke **Helper Agent Documentation Search** (#7) for help queries

2. **Workflow AI Action** (#3) - Automation integration
   - Uses **Agent Execution** (#5) as its core
   - Adds workflow-specific context and structured output
   - Enables AI agents in automated business processes

3. **Meeting Transcript Analysis** (#4) - Standalone feature
   - Independent pipeline for meeting processing
   - Creates notes and tasks automatically
   - No integration with chat agents (different use case)

### Supporting Pipelines

4. **Agent Execution** (#5) - Core execution engine
   - Used by pipelines #1, #2, #3, and #7
   - Handles model selection, tool generation, permissions
   - Provides consistent execution flow for all agents

5. **Thread Title Generation** (#6) - UX enhancement
   - Standalone utility pipeline
   - Runs asynchronously when new threads created
   - Minimal integration with other pipelines

6. **Helper Agent Documentation Search** (#7) - Specialized flow
   - Extension of **Agent Execution** (#5)
   - Specific to Helper Agent's search capability
   - Called via **Chat Message Flow** (#1)

### Data Flow Between Pipelines

```
User Message
     │
     ├─► Pipeline #1: Chat Message Flow
     │        │
     │        ├─► AI Router (select agent)
     │        │
     │        ├─► Pipeline #5: Agent Execution
     │        │        │
     │        │        └─► If Helper Agent:
     │        │             Pipeline #7: Doc Search
     │        │
     │        └─► If handoff needed:
     │             Pipeline #2: Agent Handoff
     │                  │
     │                  └─► Pipeline #5: Agent Execution
     │                       (with specialist agent)
     │
     └─► Pipeline #6: Thread Title Generation
          (async, if new thread)

Workflow Trigger
     │
     └─► Pipeline #3: Workflow AI Action
              │
              └─► Pipeline #5: Agent Execution
                   (with workflow context)

Meeting Transcript
     │
     └─► Pipeline #4: Meeting Analysis
          (independent, no agent execution)
```

### Key Integration Points

1. **AI Router** connects user messages to appropriate specialized agents
2. **Agent Execution** is the core engine used by most pipelines
3. **Agent Handoff** enables seamless specialist consultation
4. **Tool System** provides consistent capabilities across all agents
5. **Permission Model** ensures security across all execution paths

### Token Usage Optimization

- **Router**: Uses fast/cheap models (haiku, gpt-4o-mini)
- **Title Generation**: Minimal tokens (~50-100 per title)
- **Helper Agent**: Multiple searches may increase costs
- **Workflow Actions**: Can use premium models (gpt-4o, claude-sonnet-4)
- **Meeting Analysis**: Fixed cost per transcript (gpt-4o-mini)

### Error Handling Strategy

All pipelines follow consistent error handling:
1. Graceful degradation (fallback to Helper Agent)
2. Clear error messages to users
3. Logging for debugging
4. Never expose system internals
5. Maintain conversation context on errors

---

**End of Pipeline Documentation**

For detailed prompt specifications, see [PROMPTS_DOCUMENTATION.md](./PROMPTS_DOCUMENTATION.md).

