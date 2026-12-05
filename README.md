**English** | [简体中文](README.zh-CN.md)

# Roberts Rules Masterclass (议起读)

A full-stack interactive web platform for teaching and practicing **Robert's Rules of Order** and structured classroom discussion — combining curriculum modules, live classroom moderation tools, and post-class review workflows.

## Key Capabilities

- **Curriculum & Guided Reading:** Integrated parliamentary rules coursework, reading exploration, toolkits, and curated resources.
- **Live Classroom Interaction:** Real-time hand-raising, speaker timers, voting, and structured discussion governance via SSE.
- **Post-Class Feedback Loop:** Assignments, feedback collection, and moderated discussions.
- **Role-Based Access & Admin Console:** Account authentication, invitation-code role upgrades, governance controls, and admin management.
- **Production & QA Setup:** Docker Compose deployment, API smoke checks, and Playwright E2E regression tests.

## Quick Start (Local)

```bash
# Push database schema
npm --workspace apps/ecs run db:push

# Start local dev server
NEXTAUTH_SECRET=dev-smoke-secret NEXTAUTH_URL=http://127.0.0.1:3000 npm run dev:ecs
```

For the complete Chinese architecture specification, API contracts, deployment runbooks, and test manuals, see [README.zh-CN.md](README.zh-CN.md) and `docs/00-文档索引.md`.
