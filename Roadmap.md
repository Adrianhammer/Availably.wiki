# Availably Roadmap 🗺️

This roadmap outlines the major milestones, features, and priorities for Availably. Timelines are flexible—adjust based on your team’s pace.

---

## Phase 0: Project Setup (1–2 weeks) ⚙️
**Goals**  
• Establish repo structure, CI, docs, and local dev environment  
• Validate end-to-end SignalR + EF Core “smoke test”  

**Deliverables**  
- ✅ GitHub repo with `.github/` workflows and templates  
- 📚 `docs/architecture.md`, `docs/github_workflow.md`, `docs/roadmap.md`  
- 🐳 Docker Compose for API + PostgreSQL  
- 🔌 Simple console/HTTP client that:  
  - Connects to SignalR hub  
  - Runs EF Core migrations  

---

## Phase 1: Core Backend & Data Model (2–3 weeks) 🛠️
**Goals**  
• Define and implement domain model, persistence, and core use cases  

**Features**  
- 📦 Entities & relationships: Session, Participant, Availability  
- 🗄️ EF Core code-first migrations and PostgreSQL schema  
- 🎯 Application services / use-case layer  
  - `CreateSession(name) → sessionId`  
  - `GenerateParticipantLink(sessionId) → token`  
  - `RegisterParticipant(token) → participantId`  
- 🔗 REST API for above use cases  
- ⚠️ Basic input validation and error handling  

---

## Phase 2: Real-Time Availability Flow (2–3 weeks) 🚀
**Goals**  
• Enable clients to mark availability in real time  

**Features**  
- 🔌 SignalR hub:  
  - `JoinSession(sessionId)`  
  - `ToggleAvailability(sessionId, participantId, date, isFree)`  
  - Broadcast `AvailabilityUpdated` event to group  
- 💾 Persistence of each toggle in DB  
- 📊 Service layer to aggregate “everyone’s free dates” on the fly  
- 🧪 Unit tests for hub logic and aggregation service  
- 🛠️ Manual validation via Postman or simple React-free client  

---

## Phase 3: Minimal Front-End (3–4 weeks) 🎨
**Goals**  
• Ship a basic Next.js/React UI for session interaction  

**Features**  
- 🏠 Session creation page (host)  
- 🔗 “Join by link” page (participant)  
- 📅 Interactive calendar grid: click to mark busy/free  
- 🔗 SignalR client integration:  
  - Join session group  
  - Send toggle requests  
  - Listen for `AvailabilityUpdated` and update UI  
- 🎯 Display collective “all-free” dates highlight  
- 📱 Responsive and accessible layout (mobile first)  

---

## Phase 4: Host Controls & Polishing (3–4 weeks) 🖌️
**Goals**  
• Equip hosts with management tools and improve UX  

**Features**  
- 📋 Host dashboard:  
  - List active sessions  
  - View participants & their availability  
  - Close or delete a session  
- ⚙️ Session-level settings (e.g. date range limits)  
- ✨ UI/UX refinements (animations, color scheme, Tailwind CSS)  
- 🧪 Basic unit/integration tests for front-end components  
- 🤖 End-to-end smoke test (UI ↔ API)  

---

## Phase 5: Hardening, CI/CD & Release (2–3 weeks) 📦
**Goals**  
• Production-ready deployment, monitoring, and quality gates  

**Features**  
- 🤖 GitHub Actions:  
  - Build, lint, test on every PR  
  - Deploy to Azure staging on merge to `main`  
- 📈 Logging & monitoring:  
  - Serilog + Azure Application Insights  
  - Health check endpoints (`/healthz`)  
- 🐋 Docker image optimizations (distroless, multi-stage)  
- 📝 Draft v1.0.0 release notes & version tag  

---

## Phase 6: v1.1+ Extensions (Ongoing / V2) ✨
**Goals**  
• Add power-user features and deeper integrations  

**Candidate Features**  
- 🔄 Recurring availability patterns (“every Monday,” “weekends”)  
- 📅 Calendar integrations (Google Calendar, Outlook API)  
- 🔐 Authentication & user accounts (email link, OAuth)  
- 🕒 Time-zone handling for distributed teams  
- ♿ Accessibility audits (WCAG 2.1 AA)  
- 🔎 Advanced filtering (date ranges, participant subsets)  

---

## Ongoing Practices 🔄
- 🗓️ Weekly planning & retrospectives  
- 📋 Maintain prioritized backlog in GitHub Issues  
- 📝 Keep documentation (`docs/`) and Wiki in sync  
- 🛣️ Update roadmap every phase completion