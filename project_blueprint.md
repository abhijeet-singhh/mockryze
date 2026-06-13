# InterviewPrep SaaS — Product & Architecture Specification

## 1. Product Overview

A SaaS platform for engineers to practice technical interviews: coding (DSA), system design, and behavioral rounds, with AI-driven feedback, mock interviews, and progress tracking.

Target users: software engineers preparing for FAANG/startup interviews, bootcamp grads, career switchers.

---

## 2. Core Features

### 2.1 Authentication & User Management
- Sign up / login via email, Google, GitHub OAuth
- Profile setup: target role (SDE1/2/Senior), target companies, target date
- Subscription tiers: Free (limited problems/day), Pro (unlimited + AI mock interviews), Team (for bootcamps/cohorts)

### 2.2 Coding Practice Module
- Curated problem sets tagged by topic (arrays, DP, graphs, etc.), difficulty, and company
- In-browser code editor (multi-language: JS, Python, Java, C++, Go)
- Run code against test cases (sandboxed execution)
- Submit solution → automated correctness + time/space complexity feedback
- Hints system (progressive hints, AI-generated if none predefined)
- "Explain my approach" — user writes reasoning, AI critiques clarity/structure
- Pattern tracker: shows which algorithmic patterns user has mastered/weak in

### 2.3 Mock Interview Simulator
- AI interviewer (LLM-powered) conducts live coding interview via chat/voice
- Asks clarifying questions, nudges when stuck, evaluates communication
- Timed sessions (e.g., 45 min) mimicking real interview format
- Post-session report: correctness, code quality, communication score, time management
- Optional: peer-to-peer mock interviews (matchmaking with other users)

### 2.4 System Design Practice
- Library of system design prompts (design a URL shortener, design Twitter, etc.)
- Whiteboard/diagramming canvas (drag-drop components: load balancer, DB, cache, etc.)
- AI evaluates design against rubric: scalability, trade-offs, bottlenecks identified
- Reference solutions + video/text walkthroughs

### 2.5 Behavioral Interview Prep
- STAR-format question bank
- Record/text responses → AI feedback on structure, conciseness, impact framing
- Personal story bank (save and refine stories, tag by competency e.g. "leadership", "conflict")

### 2.6 Progress Tracking & Analytics
- Dashboard: problems solved, success rate, time trends, weak topics
- Streak tracking, daily goals, spaced-repetition scheduler for revisiting weak problems
- Readiness score per target role/company based on coverage + performance

### 2.7 Company-Specific Prep Paths
- Curated tracks per company (interview format, common questions, timeline)
- Community-sourced interview experiences (moderated)

### 2.8 Notifications & Engagement
- Email/push reminders for daily practice, streak risk, upcoming mock interview slots
- Weekly progress summary email

### 2.9 Admin/Content Management
- Internal CMS for adding/editing problems, system design prompts, behavioral questions
- Analytics dashboard for business metrics (DAU, conversion, churn)

---

## 3. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                              │
│  Web App (React/Next.js)        Mobile (future: React Native)     │
└───────────────────────────────┬────────────────────────────────────┘
                                  │ HTTPS / WebSocket
┌─────────────────────────────────────────────────────────────────┐
│                         API GATEWAY                                │
│  (Auth, rate limiting, routing) — e.g. NGINX / AWS API Gateway     │
└──────┬─────────────┬─────────────┬─────────────┬──────────────────┘
       │             │             │             │
┌──────▼────┐ ┌──────▼──────┐ ┌────▼────────┐ ┌──▼──────────────┐
│  Auth      │ │ Core App     │ │ Code Exec   │ │ AI Service       │
│  Service   │ │ Service      │ │ Service     │ │ (LLM Orchestr.)  │
│ (users,    │ │ (problems,   │ │ (sandboxed  │ │ (mock interviews,│
│  sessions, │ │  submissions,│ │  Docker      │ │  feedback, hints,│
│  OAuth)    │ │  progress,   │ │  containers) │ │  design eval)    │
│            │ │  payments)   │ │              │ │                  │
└──────┬─────┘ └──────┬───────┘ └─────┬────────┘ └────────┬─────────┘
       │              │               │                   │
       └──────┬───────┴───────┬───────┴──────────┬────────┘
              │                │                  │
        ┌─────▼─────┐   ┌──────▼──────┐   ┌──────▼───────┐
        │ Postgres  │   │  Redis       │   │ Object Store │
        │ (primary  │   │ (cache,      │   │ (S3 — code   │
        │  DB)      │   │  sessions,   │   │  snapshots,  │
        │           │   │  queues)     │   │  recordings) │
        └───────────┘   └─────────────┘   └──────────────┘

External integrations: Stripe (billing), SendGrid/Resend (email),
OpenAI/Anthropic API (AI feedback & mock interviews), OAuth providers
```

---

## 4. Component Details

### 4.1 Frontend
- **Framework**: Next.js (React) for SSR/SEO on marketing pages + SPA for app
- **Code editor**: Monaco Editor (VS Code's editor) embedded
- **Diagramming**: React Flow or tldraw for system design canvas
- **State management**: React Query for server state, Zustand for UI state
- **Styling**: Tailwind CSS + component library (shadcn/ui)

### 4.2 Backend Services (microservices or modular monolith to start)
- **Auth Service**: JWT-based sessions, OAuth (Google/GitHub), refresh tokens
- **Core App Service**: REST/GraphQL API for problems, submissions, user progress, subscriptions
- **Code Execution Service**: 
  - Receives code + language + test cases
  - Spins up isolated Docker container (per-language base images) or uses Firecracker microVMs
  - Enforces CPU/memory/time limits, no network access
  - Returns stdout/stderr, pass/fail per test case, runtime
  - Queue-based (jobs pushed to Redis/RabbitMQ, workers pick up)
- **AI Service**:
  - Wraps LLM API calls (Claude/GPT)
  - Mock interview: maintains conversation state, persona prompts, evaluates transcript
  - Hint generation: takes problem + user's current code → contextual hint
  - System design evaluation: takes diagram JSON + description → rubric-based scoring
  - Behavioral feedback: STAR analysis on text/transcribed audio

### 4.3 Data Layer
- **PostgreSQL**: users, problems, submissions, subscriptions, progress, behavioral stories
- **Redis**: session cache, rate limiting, job queues, leaderboard data
- **S3-compatible storage**: code submission history, mock interview recordings/transcripts

### 4.4 Infrastructure
- **Hosting**: AWS/GCP — ECS/Fargate or Kubernetes for services
- **CI/CD**: GitHub Actions → build, test, deploy
- **Monitoring**: Datadog/Grafana + Sentry for error tracking
- **CDN**: CloudFront/Cloudflare for static assets

---

## 5. Key Workflows

### 5.1 Workflow: Solving a Coding Problem
1. User selects a problem from the catalog (filtered by topic/difficulty/company)
2. Frontend loads problem statement, starter code template (per language)
3. User writes code in Monaco editor
4. User clicks "Run" → Core App Service forwards code + sample test cases to Code Execution Service
5. Code Execution Service queues job → worker spins up sandboxed container → executes with limits → returns results
6. Results streamed back to frontend (pass/fail, output, errors)
7. User clicks "Submit" → runs against full hidden test suite
8. On success: Core App Service records submission, updates progress/pattern tracker, triggers spaced-repetition scheduling
9. User can request "AI Review" → AI Service analyzes code for complexity, style, edge cases → returns structured feedback

### 5.2 Workflow: AI Mock Interview Session
1. User selects mock interview type (coding/system design/behavioral) and difficulty/company persona
2. Core App Service creates session record, AI Service initializes conversation with system prompt (interviewer persona, problem context, rubric)
3. User and AI exchange messages/code in real-time (WebSocket connection)
4. AI asks clarifying questions, provides minimal hints if user is stuck (configurable strictness)
5. Timer enforced client-side + validated server-side
6. On session end (time up or user submits): AI Service generates evaluation report
   - Correctness, code quality, communication, problem-solving approach, time management
7. Report stored in DB, shown to user, contributes to readiness score
8. Optional: session transcript/recording saved to S3 for user to review later

### 5.3 Workflow: System Design Practice
1. User selects a design prompt (e.g., "Design a rate limiter")
2. Canvas loads with component palette (servers, DBs, queues, caches, etc.)
3. User drags components, draws connections, annotates with text (capacity estimates, trade-offs)
4. User writes accompanying explanation of design decisions
5. On submit, diagram (as JSON graph) + explanation sent to AI Service
6. AI Service evaluates against rubric (scalability, consistency model, bottleneck identification, trade-off justification)
7. Returns structured feedback + comparison to reference architecture
8. Result saved to progress dashboard

### 5.4 Workflow: Subscription & Billing
1. User selects plan on pricing page → redirected to Stripe Checkout
2. Stripe webhook notifies backend on successful payment → updates user's subscription tier in DB
3. Core App Service enforces tier limits (e.g., daily problem cap for Free tier, AI mock interview quota for Pro)
4. Renewal/cancellation events handled via Stripe webhooks → update DB accordingly

### 5.5 Workflow: Spaced Repetition & Readiness Score
1. After each submission/mock session, system tags performance on relevant topics/patterns
2. Spaced-repetition algorithm (e.g., SM-2 variant) schedules review of weak topics at increasing intervals
3. Daily dashboard surfaces "due for review" problems
4. Readiness score computed as weighted function of: topic coverage, recent performance, mock interview scores, recency of practice — relative to user's target role/company profile

---

## 6. Data Model (Simplified)

```
users
 ├─ id, email, name, auth_provider, target_role, target_companies, created_at

subscriptions
 ├─ id, user_id, plan, status, stripe_customer_id, current_period_end

problems
 ├─ id, title, description, difficulty, topics[], companies[], 
 │   starter_code (per lang), test_cases, solution

submissions
 ├─ id, user_id, problem_id, language, code, status, runtime, 
 │   memory, ai_review, created_at

mock_sessions
 ├─ id, user_id, type (coding/system_design/behavioral), 
 │   transcript, evaluation_report, score, created_at

progress
 ├─ user_id, topic, mastery_score, last_practiced, next_review_date

behavioral_stories
 ├─ id, user_id, title, situation, task, action, result, tags[]

system_designs
 ├─ id, user_id, prompt_id, diagram_json, explanation, ai_feedback, score
```

---

## 7. Security & Compliance Considerations
- Sandboxed code execution: no network access, strict resource limits, ephemeral containers
- Rate limiting on AI endpoints to control LLM costs and abuse
- PII handling: encrypt at rest, GDPR-compliant data export/delete
- Input sanitization for user-submitted code and diagrams
- Audit logging for admin actions on content/billing

---

## 8. Tech Stack

### Frontend
- **Framework**: Next.js (React, TypeScript)
- **Styling**: Tailwind CSS + shadcn/ui
- **Code editor**: Monaco Editor (`@monaco-editor/react`)
- **Diagramming (system design canvas)**: React Flow
- **State/data fetching**: TanStack Query (React Query) + Zustand
- **Charts (dashboard)**: Recharts
- **Forms**: React Hook Form + Zod

### Backend
- **Framework**: NestJS (Node.js, TypeScript)
- **API style**: REST
- **Real-time (mock interviews)**: Socket.io / NestJS WebSocket Gateways
- **Validation**: class-validator / Zod

### Database & Caching
- **Primary DB**: PostgreSQL (Neon or Supabase)
- **ORM**: Prisma
- **Cache/Queue**: Redis (Upstash or self-hosted)
- **Job queue**: BullMQ

### Code Execution Sandbox
- **Judge0** (self-hosted or hosted instance) for multi-language sandboxed execution
- Future: custom Docker workers with gVisor/Firecracker for stronger isolation at scale

### AI Layer
- **LLM**: Anthropic Claude API
- **Orchestration**: Direct SDK calls; LangGraph only if mock-interview conversation state grows complex
- **Speech-to-text (behavioral responses)**: Whisper API or Deepgram

### Auth
- **Auth.js (NextAuth)** for email/password + Google/GitHub OAuth
- Alternative: Clerk or Supabase Auth for managed solution

### Payments
- **Stripe** (Checkout, Billing, webhooks)

### Storage
- **Cloudflare R2** or AWS S3 — code snapshots, recordings, transcripts

### Infrastructure & Hosting
- **Frontend**: Vercel
- **Backend**: Railway or Render (initial) → AWS ECS/Fargate or Kubernetes at scale
- **Database**: Neon or Supabase

### DevOps
- **CI/CD**: GitHub Actions
- **Error tracking**: Sentry
- **Analytics**: PostHog
- **Logging/monitoring**: Better Stack or Axiom

### Email
- **Resend** for transactional + digest emails

---

## 9. MVP Scope vs Future Phases

**MVP (Phase 1)**
- Auth, coding problem catalog, code execution, basic submissions
- Progress dashboard, basic subscription (Free/Pro via Stripe)

**Phase 2**
- AI mock interviews (coding)
- Hint system, AI code review
- Spaced repetition

**Phase 3**
- System design module with canvas + AI evaluation
- Behavioral prep module
- Company-specific tracks, community features

**Phase 4**
- Peer-to-peer mock interviews
- Mobile app
- Team/cohort plans for bootcamps
