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

