> From: https://chatgpt.com/c/6b12b7e0-c360-83ee-a50c-08ddc3ccd459

# chatgpt response

# Week 3: Multi-Agent Content Analysis System

(AI Engineering Project) (Intermediate) (2–3 hours)

This week's project is about understanding **how multiple AI agents can collaborate to solve a task that would be difficult or less reliable for a single agent.**

You will build a Multi-Agent Content Analysis System using a supervisor-based architecture. Different agents will have different responsibilities, and a central supervisor will coordinate their execution.

The important thing is not just making multiple LLM calls. You will learn how to design agent responsibilities, manage shared state, coordinate execution, handle failures, and combine outputs into a reliable result.

---

# 1. Problem statement

Imagine a user wants to understand a topic in detail.

For example\:

> Analyze the impact of artificial intelligence on the education system. Identify its benefits, challenges, ethical concerns, and future possibilities. Produce a balanced report.

A traditional LLM might generate the entire report in one call.

However, this approach has some limitations\:

- It might overlook important perspectives.
- It may produce biased or one-sided analysis.
- It might mix factual information with unsupported assumptions.
- It has no explicit mechanism for independently checking its findings.
- Managing complex tasks in one prompt becomes difficult.

Instead, we can divide the problem into smaller tasks and assign them to specialized agents.

For example\:

- Research Agent: Investigates the topic.
- Analysis Agent: Analyzes the findings and identifies patterns.
- Critic Agent: Reviews the analysis, identifies weaknesses, and suggests improvements.
- Report Writer Agent: Produces the final report.
- Supervisor Agent: Coordinates the entire process.

Each agent focuses on a specific responsibility.

**The central problem you are solving\:** How can we coordinate multiple specialized AI agents to produce a more structured, balanced, and reliable result than a single-agent workflow?

# 2. Project objectives

By completing this project, you should understand how to\:

1. Design a multi-agent system using specialized agents.
2. Implement a supervisor-worker architecture.
3. Divide a complex task into smaller subtasks.
4. Coordinate agents using shared state.
5. Pass structured information between agents.
6. Implement sequential and parallel agent execution.
7. Use an LLM to evaluate and critique another agent's output.
8. Handle agent failures and invalid outputs.
9. Implement a basic human-in-the-loop mechanism.
10. Understand the trade-offs between single-agent and multi-agent architectures.

The main learning objective is **multi-agent orchestration**, not building a sophisticated research engine.

---

# 3. System architecture

We will use a hierarchical multi-agent architecture with a supervisor at the top level.

**User**

Provides a topic and analysis requirements

**Supervisor Agent**

Task decomposition · Routing · State management · Coordination

Delegates subtasks

**Research Agent**

Collects relevant information

**Analysis Agent**

Identifies patterns and insights

**Critic Agent**

Evaluates reasoning and evidence

**Report Writer**

Produces the final report

**Final Report**

Structured, reviewed content analysis

There is an important architectural detail here.

The diagram shows four specialized agents, but they should not all run simultaneously.

Some agents depend on the output of previous agents. For example, the Analysis Agent needs the Research Agent's findings, and the Report Writer needs the reviewed analysis.

We will explore this in the workflow.

## 4. Agent responsibilities

Let's define exactly what each agent does, what information it receives, and what it should return.

### Agent 1: Supervisor Agent

(Orchestrator)

**Responsibility\:** Manage the entire workflow.

The Supervisor is the central coordinator. It receives the user's request and determines how the other agents should work together.

Its responsibilities include\:

- Understanding the user's request.
- Creating an analysis plan.
- Assigning responsibilities to specialized agents.
- Managing the execution order.
- Collecting agent outputs.
- Checking whether the critic approves the analysis.
- Deciding whether another review is needed.
- Sending the approved findings to the Report Writer.

**Example\:**

User requests an analysis of AI in education.

The Supervisor creates this task plan\:

```text
Task 1: Extract relevant information from the supplied content.

Task 2: Analyze the benefits of AI in education.

Task 3: Analyze the risks and challenges.

Task 4: Review the analysis for weaknesses.

Task 5: Generate the final report.
```

**Why use a Supervisor Agent?**

Without a supervisor, you would need to manually coordinate the execution of different agents.

The supervisor provides centralized control over the workflow.

**What you should understand\:**

- Agent orchestration.
- Task decomposition.
- Agent routing.
- Conditional execution.
- Workflow control.

### Agent 2: Research Agent

(Information extraction)

**Responsibility\:** Collect and organize relevant information.

For this small project, provide the system with a few text documents or article excerpts. The Research Agent extracts useful information from them.

Its responsibilities\:

- Identify important claims.
- Extract supporting evidence.
- Identify relevant facts and statistics.
- Organize information into categories.
- Identify missing information.
- Return structured research findings.

Example output\:

```json
{
  "topic": "AI in Education",
  "key_findings": [
    {
      "claim": "AI enables personalized learning",
      "evidence": "AI systems can adapt learning materials..."
    },
    {
      "claim": "AI introduces privacy concerns",
      "evidence": "Educational AI systems may process student data..."
    }
  ],
  "information_gaps": [
    "Long-term effects on learning outcomes"
  ]
}
```

**Why use this agent?**

Separating information extraction from analysis makes the workflow easier to manage.

The Analysis Agents receive organized information rather than having to independently process the entire source material.

**What you should understand\:**

- Information extraction.
- Context management.
- Structured output generation.
- Grounded responses.
- Source attribution.

Important: This project is not intended to build a complete web research engine. Keep the source material supplied by the user so you can concentrate on multi-agent architecture.

### Agent 3: Analysis Agents

(Specialized agents)

Instead of using one general-purpose Analysis Agent, create two specialized agents.

**A. Benefits Analyst**

Analyzes the positive aspects of the topic.

For AI in education, it investigates\:

- Personalized learning.
- Accessibility.
- Automated feedback.
- Teacher productivity.
- Educational opportunities.

**B. Risks Analyst**

Analyzes the negative aspects of the topic.

For example\:

- Student data privacy.
- Overdependence on AI.
- Academic dishonesty.
- Algorithmic bias.
- Unequal access to technology.

Both agents receive the Research Agent's findings and execute independently.

**Parallel execution**

Research findings

**Benefits Analyst**

Analyzes opportunities

**Risks Analyst**

Analyzes challenges

**Combined analysis**

**Why use specialized agents?**

A general-purpose agent has to consider many different perspectives within one task.

Specialized agents have narrower responsibilities and can focus their prompts, reasoning, and output structures on particular aspects of the problem.

**Why use parallel execution?**

The two analysts do not depend on each other's output. They only depend on the Research Agent's output.

Therefore, they can execute simultaneously rather than sequentially.

This introduces an important architectural concept: parallel task execution.

**What you should understand\:**

- Task specialization.
- Parallel execution.
- Independent agent execution.
- Input/output contracts.
- Aggregating multiple agent outputs.

### Agent 4: Critic Agent

(Quality control)

**Responsibility\:** Evaluate the analysis produced by the other agents.

The Critic Agent receives\:

- Original user request.
- Research findings.
- Benefits analysis.
- Risks analysis.

It evaluates whether the analysis is sufficiently complete and supported by the supplied evidence.

Its responsibilities\:

1. Identify unsupported claims.
2. Detect contradictions.
3. Identify missing perspectives.
4. Identify repetitive or irrelevant information.
5. Check whether the original user request has been addressed.
6. Decide whether the analysis needs revision.

Example output\:

```json
{
  "approved": false,
  "issues": [
    "The benefits analysis includes an unsupported claim.",
    "The privacy analysis needs more explanation."
  ],
  "revision_instructions": [
    "Remove or qualify the unsupported claim.",
    "Expand the discussion of student data privacy."
  ]
}
```

If the analysis is not satisfactory, the Supervisor sends revision instructions to the relevant analyst.

For this project, implement a maximum of one revision cycle. If the critic still finds problems, the system should report the remaining limitations instead of looping indefinitely.

**Why use a Critic Agent?**

LLM-generated outputs are not always accurate or complete.

A separate review stage introduces an explicit quality-control mechanism.

However, remember that an LLM critic is not a guarantee of correctness. It can also make mistakes. Its evaluation should be grounded in the original source material.

**What you should understand\:**

- LLM-as-a-Judge.
- Self-critique and reflection.
- Quality-control workflows.
- Conditional routing.
- Bounded feedback loops.

### Agent 5: Report Writer Agent

(Output generation)

**Responsibility\:** Convert approved findings into a well-organized report.

It receives\:

- Original user request.
- Research findings.
- Benefits analysis.
- Risks analysis.
- Critic's review results.

It generates a report containing\:

1. Executive Summary.
2. Introduction.
3. Key Findings.
4. Benefits and Opportunities.
5. Risks and Challenges.
6. Balanced Discussion.
7. Conclusion.
8. Limitations.

**Why use a separate Report Writer?**

The analysis agents should focus on analyzing information, not formatting a final report.

Separating analysis from presentation makes the system more modular and easier to maintain.

**What you should understand\:**

- Separation of concerns.
- Context aggregation.
- Prompt engineering.
- Structured report generation.

---

# 5. Complete workflow

Here is how the entire application should work.

1. **User submits a request**
   
   The user provides a topic, analysis requirements, and source material.
2. **Supervisor creates a plan**
   
   The Supervisor decomposes the task and prepares the workflow.
3. **Research Agent executes**
   
   Extracts relevant information and returns structured research findings.
4. **Parallel analysis**
   
   Benefits Analyst and Risks Analyst independently analyze the findings.
5. **Supervisor aggregates results**
   
   Combines both analyses and sends them to the Critic Agent.
6. **Critic evaluates the analysis**
   
   Conditional decision
   
   - Approved: Continue to report generation.
   - Not approved: Send revision instructions to the relevant analyst, then review once more.
7. **Human review (optional)**
   
   Allow the user to inspect the analysis before generating the final report.
8. **Report Writer generates the report**
   
   Produces the final structured output.
9. **Display final report**
   
   Show the completed report and relevant limitations.

## Workflow architecture diagram

This diagram shows the conditional review and revision loop.

```mermaid

flowchart TD
    A[User Request and Source Material] --> B[Supervisor]
    B --> C[Research Agent]
    C --> D[Benefits Analyst]
    C --> E[Risks Analyst]
    D --> F[Aggregate Findings]
    E --> F
    F --> G[Critic Agent]
    G --> H{Approved?}
    H -->|Yes| I[Human Review]
    H -->|No, first attempt| J[Revise Relevant Analysis]
    J --> G
    H -->|No, retry exhausted| K[Record Limitations]
    K --> I
    I --> L[Report Writer]
    L --> M[Final Report]
```

One architectural detail to pay attention to: the Supervisor controls the workflow, but it does not need to generate every piece of content itself. Each specialized agent should be responsible for its own task.

# 6. Architectural concepts you need to learn

This is probably the most important section of the project.

I don't want you to simply copy an architecture and implement it. You should understand the underlying concepts and why they matter.

Here are the main concepts you should study while building this project.

## 6.1 Multi-agent architecture

**What is it?**

A multi-agent system consists of multiple agents that collaborate to accomplish a task.

Each agent can have its own\:

- Instructions and system prompt.
- Responsibilities.
- Tools (if required).
- Input and output format.
- Execution logic.

In this project, you have specialized agents collaborating through a central workflow.

**What you should understand\:**

- What makes an AI agent different from an ordinary LLM call?
- What makes a system multi-agent?
- When should you use multiple agents instead of one?
- What are the advantages and disadvantages of agent specialization?
- How does communication between agents work?

An important engineering lesson: using five LLM calls does not automatically make something a good multi-agent system. The agents need distinct responsibilities and meaningful collaboration.

## 6.2 Supervisor-worker architecture

**What is it?**

This is an architectural pattern in which one central agent coordinates multiple specialized agents.

The supervisor decides\:

- Which agent should execute.
- What task should be assigned.
- What information should be passed.
- What happens after an agent completes its task.

In this project\:

- Supervisor = coordinator.
- Researcher, analysts, critic, writer = workers.

**Why use it?**

Without centralized coordination, complex workflows can become difficult to manage.

The supervisor gives you a single place to control execution.

**What you should understand\:**

- Supervisor versus worker responsibilities.
- Centralized orchestration.
- Task delegation.
- Dynamic versus predefined routing.
- Supervisor architecture limitations.

Also understand that a supervisor does not necessarily need to be an LLM. For a predefined workflow like this, ordinary Python logic can handle much of the orchestration. Use an LLM where decisions require language understanding.

## 6.3 Shared state management

(Very important)

This is one of the most important concepts when implementing multi-agent workflows with LangGraph.

**What is shared state?**

Imagine that the Research Agent extracts information and the Benefits Analyst needs that information.

How does the Benefits Analyst receive it?

You need a mechanism to store and transfer information between agents.

That mechanism is shared state.

For example, your application could maintain the following state\:

```python
class ResearchState(TypedDict):
    user_query: str
    source_documents: list
    research_findings: dict
    benefits_analysis: dict
    risks_analysis: dict
    critic_feedback: dict
    revision_count: int
    final_report: str
```

Each agent reads the information it needs and updates the appropriate fields.

For example\:

```text
Research Agent:
    Reads: user_query, source_documents
    Writes: research_findings

Benefits Analyst:
    Reads: research_findings
    Writes: benefits_analysis

Risks Analyst:
    Reads: research_findings
    Writes: risks_analysis

Critic Agent:
    Reads: research_findings,
           benefits_analysis,
           risks_analysis
    Writes: critic_feedback
```

**Why use shared state?**

Without shared state, you would need to manually pass information through many different functions.

Shared state gives you a consistent representation of the application's progress and information.

**What you should understand\:**

- State schemas.
- TypedDict.
- State updates.
- Input/output contracts.
- State reducers.
- Concurrent state updates.
- How to avoid unnecessary duplication of information.

One important detail: when parallel agents update shared state, they should write to separate fields. If they update the same field, you need to understand how LangGraph reducers handle concurrent updates.

## 6.4 Sequential versus parallel execution

You will implement both execution patterns.

**Sequential execution**

One agent executes after another.

Example\:

```text
Research Agent
      ↓
Analysis Agent
      ↓
Critic Agent
      ↓
Report Writer
```

The next agent depends on the previous agent's output.

**Parallel execution**

Multiple agents execute independently at the same time.

Example\:

```text
          Research Findings
                 |
          ┌──────┴──────┐
          ↓             ↓
     Benefits        Risks
     Analyst         Analyst
          ↓             ↓
          └──────┬──────┘
                 ↓
             Aggregation
```

**Why is parallel execution useful?**

If two tasks are independent, running them simultaneously can reduce total execution time.

For example, if two agents each take 10 seconds\:

- Sequential execution: approximately 20 seconds.
- Parallel execution: approximately 10 seconds.

Actual timings depend on model latency and execution overhead.

**What you should understand\:**

- Concurrency versus parallelism.
- Task dependencies.
- Fan-out and fan-in.
- Synchronization.
- Aggregating parallel results.
- Handling failures in parallel branches.

## 6.5 Conditional routing

Not every workflow should follow a fixed execution path.

For example, the Critic Agent might approve or reject the analysis.

You need to decide what happens next.

```text
          Critic Agent
                |
          Approval Check
           /         \
       Approved    Rejected
          |            |
          ↓            ↓
      Report       Revision
      Writer       Process
```

This is called conditional routing.

**Why use it?**

It allows your application to make decisions based on intermediate results.

**What you should understand\:**

- Conditional edges.
- Routing functions.
- Decision-making based on state.
- Retry limits.
- Loop termination conditions.

## 6.6 Human-in-the-loop (HITL)

Human-in-the-loop means allowing a human to participate in an AI workflow.

For this project, implement a simple approval step after the analysis has passed review.

The user can\:

- Approve the analysis and generate the report.
- Request a revision with additional instructions.
- Cancel the workflow.

**Why use it?**

Autonomous AI systems should not always make every decision without human supervision.

HITL is especially useful when outputs are important, uncertain, or require human judgment.

**What you should understand\:**

- Human approval checkpoints.
- Workflow interruption and resumption.
- State persistence.
- User feedback integration.

For the first version, you can implement this as a simple CLI approval prompt. If you use LangGraph, explore its interrupt and resume capabilities.

## 6.7 Structured outputs and Pydantic

You should avoid having agents return arbitrary paragraphs when other agents depend on their outputs.

Instead, define structured output schemas.

For example\:

```python
from pydantic import BaseModel
from typing import List

class Finding(BaseModel):
    claim: str
    evidence: str

class ResearchOutput(BaseModel):
    topic: str
    findings: List[Finding]
    information_gaps: List[str]
```

The Research Agent should return data matching this structure.

**Why use structured outputs?**

Imagine the Benefits Analyst expects a field called `findings`, but the Research Agent returns a paragraph instead.

Your workflow may break or require additional parsing.

Structured outputs establish a predictable contract between agents.

**What you should understand\:**

- JSON output.
- Pydantic models.
- Schema validation.
- Structured LLM responses.
- Handling malformed outputs.

## 6.8 Agent evaluation and failure handling

A multi-agent system introduces additional failure points.

For example\:

- Research Agent returns incomplete information.
- An analyst returns invalid JSON.
- Critic incorrectly approves unsupported claims.
- Report Writer fails to generate a report.

You need basic safeguards.

Implement\:

1. Output validation using Pydantic.
2. Limited retries for invalid model outputs.
3. A maximum of one critic-driven revision cycle.
4. A fallback message when an agent fails.
5. Logging of agent execution status and errors.

**What you should understand\:**

- Reliability in agentic systems.
- Retry mechanisms.
- Validation.
- Failure propagation.
- Graceful degradation.

---

# 7. Technologies and libraries

You don't need a large technology stack for this project.

Here is the recommended stack.

| Technology | Purpose | Why use it? |
|--------|--------|--------|
| Python | Main language | Agent implementation |
| LangGraph | Workflow orchestration | State, routing, parallelism, loops |
| LangChain | LLM integration | Model interface and structured outputs |
| Pydantic | Data validation | Agent input/output contracts |
| Streamlit or CLI | User interface | Interact with the system |
| Logging | Execution monitoring | Debug agent workflows |

### Recommended architecture: LangGraph

**LangGraph**

Primary orchestration framework

[Official documentation](https://docs.langchain.com/oss/python/langgraph/overview)

I recommend LangGraph because this project involves\:

- Multiple specialized agents.
- Shared state.
- Parallel execution.
- Conditional routing.
- Feedback loops.
- Human approval checkpoints.

These are exactly the types of workflows LangGraph is designed to manage.

You should become familiar with these LangGraph components\:

| Component | What it does |
|--------|--------|
| `StateGraph` | Defines the workflow graph |
| Nodes | Represent agent functions or processing steps |
| Edges | Connect workflow steps |
| Conditional edges | Decide which node executes next |
| State | Stores shared workflow information |
| Reducers | Control how state updates are combined |
| `START` / `END` | Define workflow boundaries |
| `Send` | Supports dynamic task dispatch and parallel work |
| `interrupt` | Pauses execution for human input |
| Checkpointer | Persists state for resuming workflows |

You don't need to master every component. Focus on the ones used in this project.

### LLM choice

Use your existing open-source model or an available free model endpoint.

You don't need an expensive model for this project.

Ideally, use the same model for all agents initially. This lets you focus on architectural differences rather than model differences.

One important consideration: five agents do not necessarily mean five different models. An agent is defined by its role, instructions, state, and execution logic, not by having a unique underlying model.

---

# 8. Suggested project structure

Keep the code modular. Avoid putting every agent and workflow function in one Python file.

```text
multi_agent_content_analyzer/
│
├── agents/
│   ├── supervisor.py
│   ├── researcher.py
│   ├── benefits_analyst.py
│   ├── risks_analyst.py
│   ├── critic.py
│   └── report_writer.py
│
├── schemas/
│   ├── state.py
│   └── outputs.py
│
├── workflow/
│   ├── graph.py
│   └── routing.py
│
├── prompts/
│   └── agent_prompts.py
│
├── data/
│   └── sample_documents.txt
│
├── config.py
├── main.py
└── requirements.txt
```

**Why this structure?**

It introduces separation of concerns.

- `agents/`\: Individual agent logic.
- `schemas/`\: Shared state and output definitions.
- `workflow/`\: Orchestration and routing.
- `prompts/`\: Agent instructions.
- `data/`\: Sample input material.
- `main.py`\: Application entry point.

This is a small but useful example of modular AI application architecture.

---

# 9. Implementation tasks

Since you have only 2–3 hours for this project, I recommend implementing a focused MVP rather than building a production-grade system.

Here is the implementation sequence.

**Task 1 — Define agent responsibilities** (15 min)

- Define the five agent roles.
- Write a short system prompt for each.
- Decide what each agent receives and returns.
- Define your Pydantic output schemas.

---

**Task 2 — Implement individual agents** (30 min)

- Implement Research Agent.
- Implement Benefits Analyst.
- Implement Risks Analyst.
- Implement Critic Agent.
- Implement Report Writer.
- Test each agent independently.

---

**Task 3 — Implement shared state and graph** (30 min)

- Create the LangGraph StateGraph.
- Define the shared state.
- Register agent functions as nodes.
- Connect the sequential workflow.
- Verify that state updates work correctly.

---

**Task 4 — Implement parallel execution** (20 min)

- Run Benefits Analyst and Risks Analyst in parallel.
- Wait for both outputs.
- Combine their results.
- Pass the combined findings to the Critic.

---

**Task 5 — Implement conditional routing** (20 min)

- Implement the critic's approval decision.
- Add the revision path.
- Limit revisions to one cycle.
- Handle unsuccessful reviews.

---

**Task 6 — Run and test the workflow** (15 min)

- Run a complete analysis.
- Inspect agent outputs.
- Test the revision path.
- Check the final report.
- Add basic execution logging.

Time estimates are targets, not strict limits. If setup or model integration takes longer, prioritize the working graph and parallel execution over the optional features.

### What to leave out of this week's project

To keep the scope realistic, don't implement\:

- Complex web-search integrations.
- Vector databases and RAG.
- Long-term agent memory.
- Dynamic creation of unlimited agents.
- Complex multi-agent communication protocols.
- Multiple model providers.
- Production authentication and deployment.
- Advanced frontend interfaces.

These would distract from the central learning objective.

---

# 10. Testing and evaluation

Don't consider the project successful just because it produces a report.

You should test the architecture itself.

Here are five test scenarios\:

| Test | What you should verify |
|--------|--------|
| Normal request | All agents execute and produce a report |
| Parallel execution | Both analysts execute independently |
| Critic rejection | Revision path is activated |
| Invalid agent output | Validation and retry work |
| Repeated critic rejection | Workflow terminates without an infinite loop |

Also inspect the workflow execution trace.

For every agent, record\:

- Agent name.
- Execution status.
- Input.
- Output.
- Execution duration.
- Error, if any.

This will help you understand what happens internally rather than treating the multi-agent system as a black box.

# 11. Expected outcomes

At the end of this project, you should have a working application that\:

1. Accepts a topic and source documents from a user.
2. Creates an analysis plan.
3. Extracts relevant information using a Research Agent.
4. Runs two specialized analysis agents in parallel.
5. Combines their findings.
6. Reviews the analysis using a Critic Agent.
7. Performs a limited revision if necessary.
8. Generates a structured final report.
9. Allows the user to approve or reject the analysis.
10. Tracks the execution of individual agents.

Your final deliverable should be a working Python application with a LangGraph workflow and a simple interface (CLI is sufficient).

# 12. Important learning outcomes

Beyond completing the application, I want you to be able to answer these questions after building it.

| Question | What it tests |
|--------|--------|
| Why use multiple agents instead of one LLM? | Multi-agent architecture |
| Why use a supervisor? | Orchestration |
| How do agents share information? | State management |
| When should agents execute in parallel? | Parallel execution |
| How does the system decide what to execute next? | Conditional routing |
| How can one agent evaluate another? | Critique and evaluation |
| How do you prevent infinite execution loops? | Workflow reliability |
| How do you handle invalid agent outputs? | Validation and error handling |
| How can a human interrupt an agent workflow? | HITL |
| What are the disadvantages of multi-agent systems? | Architecture trade-offs |

The last question is particularly important.

You should understand that multi-agent systems also introduce disadvantages\:

- More LLM calls and potentially higher token consumption.
- Increased latency.
- More complicated state management.
- More opportunities for failures.
- Potentially duplicated or contradictory reasoning.
- Difficulties debugging complex workflows.

A multi-agent system isn't automatically better than a single-agent system. You should be able to justify why each additional agent exists.

---

# 13. How I recommend approaching this project

I suggest following this learning sequence\:

**Phase 1 — Understand**

Study these concepts before implementation\:

- Supervisor-worker architecture.
- Shared state in LangGraph.
- Sequential and parallel execution.
- Conditional edges.

---

**Phase 2 — Build**

Implement the agents individually, then connect them using LangGraph.

---

**Phase 3 — Experiment**

Try changing the architecture\:

- What happens if you remove the Critic Agent?
- What happens if both analysts run sequentially?
- What happens if you replace the supervisor LLM with Python routing logic?
- What happens if you use one general analyst instead of two specialized analysts?

---

**Phase 4 — Reflect**

Compare the different implementations in terms of latency, token consumption, reliability, and output quality.

## 14. Final project checklist

Use this to track your progress.

**Week 3 progress**

# %

of  completed

---

## My final advice

There are three things I particularly want you to concentrate on in this project\:

1. **Orchestration\:** Understand how LangGraph coordinates multiple agents instead of simply making multiple LLM calls.
2. **State management\:** Understand how information moves between agents and how shared state changes throughout execution.
3. **Architecture decisions\:** Understand when to use parallel execution, sequential execution, conditional routing, and specialized agents.

Since you're building your projects under a zero-budget constraint, use your existing model setup and avoid adding paid infrastructure. The architecture and engineering concepts are the priority, not the number of tools you integrate.

**One important rule\:** Don't start implementing until you understand the architecture and the purpose of each component. You will learn much more by making architectural decisions yourself than by copying a complete implementation.

When you're ready, we can work through this project step by step, starting with the concepts and architecture before writing code.

![Glossary | The AI Agent Factory](https://images.openai.com/static-rsc-4/UMi5z_nMbg6woNMW_cDDZtuwQ7S1Bfx30pjf-LAptVjY0SuF8dSuojM4n6j6LucEOVj1eR0sRRmhXmvVcb2ckEfyuCkdpfIfbv1NBc2J7oJsNIsMKjVdp2eP4149dapqT5AFxap0zhBxBixOsh9HaEzAZtbuVSxtj93cgRn-zWvkjJa1u0Ex2ZOdBqUIagX3?purpose=fullsize)

![Cognee - Open-Source Agent Memory Platform](https://images.openai.com/static-rsc-4/5VcjT0KPFcUEMBef1Tji7cFT9PBHwJBpTCyBvqfzd9iDTN-1CS229KetMUsbzpTGp86szlqkiExNZ_Tt6gPmKfH_ASqAQXTJ9o4wSidihx2r5Deuz9Cp05iJZ5RLMOJRwxvXN1bvBO1vyrbhU-TYmoarjXUT7PaNhmiIjtpMiwoFqQr8oUdTSefLejhgj73s?purpose=fullsize)

---
Powered by [AI Exporter](https://saveai.net)