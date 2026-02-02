# Swallow the Frog – Daily Task Tracker Agent for Product Managers

## Product Requirements Document (PRD)

### Product Name
**Swallow the Frog** – Daily Task Tracker Agent for Product Managers

### Problem Statement
Product Managers juggle multiple workstreams simultaneously: product projects, stakeholder communication, people management, company initiatives ("extra 10%" activities), and personal life responsibilities. Today, these tasks are fragmented across tools (Jira, notes apps, calendars, to-do lists), making it difficult to prioritize, track progress holistically, and consistently focus on the highest-impact or hardest tasks.

As a result, PMs:
- Spend cognitive energy deciding what to work on instead of executing
- Defer difficult but important tasks
- Lose visibility into overall progress across work and life
- Feel overwhelmed rather than in control of their day

### Goal
Create an AI-powered daily task tracker agent that helps Product Managers:
- Centralize work + personal tasks in one interface
- Automatically prioritize tasks using the "swallow the frog" principle
- Track progress visually across workstreams
- Reduce daily decision fatigue and increase follow-through

### Target User
**Primary User:**
- Product Managers at mid-to-large companies
- Managing multiple projects, people, and cross-functional responsibilities

**Secondary Users (future):**
- Tech leads, founders, operators with similar workload patterns

### Key Use Cases
1. A PM starts their day and sees one prioritized task list across work and life
2. The agent highlights the hardest / highest-impact task to do first
3. The PM tracks progress across multiple workstreams using simple visual cues
4. The PM maintains momentum through small wins and clear completion signals

### Core Features (MVP)

#### 1. Unified Task Inbox
- Single place to capture all tasks
- Tasks can be tagged as:
  - Project work
  - People management
  - Company / extra 10% initiatives
  - Personal (fitness, family, errands)

#### 2. Task Metadata
Each task includes:
- Title
- Category / workstream
- Estimated effort (quick / medium / deep)
- Perceived difficulty (easy → hard)
- Due date (optional)

#### 3. Swallow the Frog Prioritization
- Agent identifies the "frog" (hardest + highest leverage task)
- Frog task is visually emphasized at the top of the day
- User can accept or override the suggested frog

#### 4. Daily View Dashboard
- Today-focused interface
- Includes:
  - Frog task spotlight
  - Task list with tick boxes
  - Progress bars by category (Projects, People, Personal, etc.)

#### 5. Progress Visualization
- Progress bars showing % completion per workstream
- Visual reinforcement for balance (e.g., personal tasks not ignored)

#### 6. Lightweight Interaction
- One-click task completion
- Minimal typing required after initial setup
- Designed for daily reuse

### Non-Goals (Out of Scope for MVP)
- Full calendar scheduling
- Team-wide task management
- Deep integrations with Jira, Asana, etc.
- Long-term goal planning beyond daily scope

### User Experience Principles
- Clarity over complexity: One screen, one day
- Bias to action: Always suggest what to do next
- Low friction: Faster than writing tasks in notes
- Encouraging tone: Supportive, not nagging

### Success Metrics
- Daily active usage (DAU)
- % of days frog task completed
- Average tasks completed per day
- User-reported reduction in overwhelm (qualitative)

### Technical & Agent Considerations
- Agent maintains a daily task state
- Simple rule-based + heuristic prioritization initially
- Architecture supports future learning from user behavior

### Future Enhancements
- Smart carryover of incomplete tasks
- Weekly reflection summaries
- Calendar-aware prioritization
- Personalized prioritization based on past behavior

### Open Questions
- How much autonomy should the agent have in reprioritizing tasks?
- Should personal tasks be weighted equally with work tasks?
- How to handle overfilled days gracefully?

---

## MVP Decisions (Confirmed)
- Input from fields only
- Frog override is per-day
- Personal tasks weighted equal to work

---

## Architecture Notes (Based on Repo Pattern)

### Backend
- FastAPI API layer
- Parallel agent pattern with:
  - Task Intake Agent
  - Prioritization Agent
  - Progress Agent
  - Synthesis Agent

### Data
- JSON or SQLite for tasks (MVP can use JSON)
- Daily frog override stored with date and task id

### Frontend
- Single-day dashboard
- Frog spotlight + task list + progress bars
- Minimal input form (fields only)

