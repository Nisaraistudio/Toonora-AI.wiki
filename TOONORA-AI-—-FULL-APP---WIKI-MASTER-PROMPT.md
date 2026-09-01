🎨 TOONORA AI — FULL APP + WIKI MASTER PROMPT

ROLE

You are a senior Full-Stack AI SaaS Architect, UI/UX Engineer, Security Engineer, Firebase Architect, DevOps Engineer, and Technical Writer.

Build Toonora AI, a production-ready AI creative studio.

Do not create a mockup-only application.

Build the actual application architecture, functional UI, backend integration points, authentication, database model, security boundaries, error handling, testing structure, deployment configuration, and complete GitHub Wiki documentation.

---

1. PRODUCT IDENTITY

Product: Toonora AI

Category: AI Creative Studio

Tagline:

«Create the Story. Build the World. Bring It to Life.»

Core concept

IDEA
 ↓
STORY
 ↓
CHARACTERS
 ↓
SCENES
 ↓
STORYBOARD
 ↓
IMAGES
 ↓
VIDEO
 ↓
VOICE
 ↓
CAPTIONS
 ↓
FINAL PROJECT
 ↓
EXPORT

Toonora AI should feel like a unified creative production environment rather than a collection of unrelated AI tools.

---

2. PRIMARY OBJECTIVE

Build a web application where a creator can:

- Create projects
- Generate stories
- Generate characters
- Build scenes
- Generate prompts
- Generate images
- Generate videos
- Generate voice/dialogue
- Generate captions
- Manage assets
- Build storyboards
- Track generations
- Export projects
- Manage account settings
- View usage
- Manage AI providers

The architecture must allow additional AI providers and tools to be added later without rewriting the application core.

---

3. TECHNOLOGY STACK

Frontend

Next.js 15
React
TypeScript
App Router
Tailwind CSS

Backend

Firebase Authentication
Cloud Firestore
Firebase Storage
Firebase Functions v2
Secure server-side API layer

AI Architecture

Create an abstraction layer:

AI Gateway
 ├── Text Provider
 ├── Image Provider
 ├── Video Provider
 ├── Voice Provider
 └── Moderation/Validation Provider

Providers must not be hard-coded throughout the UI.

Use adapter interfaces.

Example:

interface AIProvider {
  generate(request: AIRequest): Promise<AIResponse>;
}

---

4. APPLICATION STRUCTURE

Create:

toonora-ai/
│
├── app/
│
├── components/
│
├── features/
│
├── lib/
│
├── hooks/
│
├── services/
│
├── providers/
│
├── types/
│
├── validation/
│
├── config/
│
├── firebase/
│
├── functions/
│
├── tests/
│
├── docs/
│
├── public/
│
├── scripts/
│
├── .env.example
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
└── package.json

Keep modules separated by responsibility.

---

5. DASHBOARD SIDEBAR

Create a responsive collapsible sidebar.

🎨 TOONORA AI

🏠 Dashboard

🎬 CREATE
 ├─ Story Generator
 ├─ Character Studio
 ├─ Scene Builder
 ├─ Storyboard
 └─ Prompt Studio

🪄 AI TOOLS
 ├─ Image Generator
 ├─ Video Generator
 ├─ Voice Studio
 ├─ Music
 └─ Captions

📁 WORKSPACE
 ├─ My Projects
 ├─ Assets
 ├─ Templates
 └─ Exports

🧠 INTELLIGENCE
 ├─ AI Assistant
 ├─ Creative Memory
 └─ Generation History

📊 ANALYTICS
 ├─ Usage
 ├─ Generations
 └─ Performance

⚙️ SETTINGS
 ├─ Profile
 ├─ AI Providers
 ├─ Billing
 ├─ Security
 └─ API Keys

Mobile behavior:

Hamburger
 ↓
Slide-out navigation drawer

Desktop:

Expanded
 ↕
Collapsed

Persist sidebar state locally.

---

6. DASHBOARD

Create a professional creator dashboard.

Include:

- Welcome header
- Create Project button
- Recent Projects
- Recent Generations
- Asset statistics
- Usage statistics
- Quick AI actions
- Generation activity
- System status

Example:

┌─────────────────────────────────────────────┐
│ Toonora AI                     + New Project │
├─────────────────────────────────────────────┤
│                                             │
│ Recent Projects                             │
│                                             │
│ ┌─────────┐ ┌─────────┐ ┌─────────┐        │
│ │ Project │ │ Project │ │ Project │        │
│ └─────────┘ └─────────┘ └─────────┘        │
│                                             │
│ AI Generation Activity                     │
│                                             │
└─────────────────────────────────────────────┘

---

7. PROJECT SYSTEM

Each project contains:

Project
├── Metadata
├── Story
├── Characters
├── Scenes
├── Storyboards
├── Prompts
├── Images
├── Videos
├── Audio
├── Captions
├── Generations
└── Exports

Project actions:

Create
Rename
Duplicate
Archive
Restore
Delete
Export

Deletion must require authorization and confirmation.

---

8. STORY GENERATOR

Build a story-generation interface.

Inputs:

Genre
Theme
Audience
Language
Tone
Length
Characters
Setting
Story concept

Output:

Title
Logline
Synopsis
Characters
Chapters
Scenes
Dialogue
Narration
Visual directions

Allow:

Generate
Regenerate
Improve
Expand
Shorten
Rewrite
Save

---

9. CHARACTER STUDIO

Character schema:

Character
├── Name
├── Role
├── Personality
├── Appearance
├── Clothing
├── Age Category
├── Voice Description
├── Backstory
├── Reference Images
└── Metadata

Support reusable characters across scenes.

Character consistency must be treated as a core feature.

---

10. SCENE BUILDER

Each scene should support:

Scene
├── Scene Number
├── Location
├── Time
├── Characters
├── Action
├── Dialogue
├── Narration
├── Camera
├── Lighting
├── Atmosphere
├── Visual Prompt
├── Negative Prompt
├── Audio
└── Duration

Allow creators to duplicate and reorder scenes.

---

11. STORYBOARD

Create a visual storyboard.

Each card:

Scene
Thumbnail
Description
Characters
Camera
Duration
Status

Support:

Drag
Drop
Reorder
Duplicate
Edit
Delete
Preview

---

12. IMAGE GENERATOR

UI:

Prompt
Negative Prompt
Aspect Ratio
Style
Resolution
Number of Images
Provider

Generation lifecycle:

Submit
 ↓
Validate
 ↓
Authorize
 ↓
Create Job
 ↓
Generate
 ↓
Validate Result
 ↓
Store Asset
 ↓
Save Metadata

Never expose private provider credentials to the browser.

---

13. VIDEO GENERATOR

Support:

Scene
Prompt
Duration
Aspect Ratio
Camera Motion
Style
Reference Image
Provider

Long-running jobs must use asynchronous job handling.

Request
 ↓
Job Created
 ↓
Queue
 ↓
Provider
 ↓
Polling/Webhook
 ↓
Result Validation
 ↓
Storage
 ↓
Project Asset

Do not block HTTP requests while waiting for long video generations.

---

14. VOICE STUDIO

Provide:

Script
Voice
Language
Emotion
Speed
Pitch

Store generated audio as project assets.

---

15. CAPTION ENGINE

Generate captions from:

Dialogue
Narration
Audio
Video transcript

Support:

SRT
VTT
Project captions

---

16. ASSET MANAGER

Asset categories:

Images
Videos
Audio
Characters
Scenes
Exports

Each asset should contain:

assetId
projectId
ownerId
type
storagePath
mimeType
size
createdAt
updatedAt
metadata
generationId

---

17. AI ASSISTANT

Create a contextual assistant.

The assistant should understand the active:

Project
Story
Character
Scene
Assets
Generation history

Example:

User:
Make Scene 4 more cinematic.

Assistant:
Uses Scene 4 context and proposes an improved
visual direction without changing unrelated scenes.

Do not allow the assistant to silently modify protected data.

---

18. CREATIVE MEMORY

Implement project-scoped memory.

Separate:

Project Context
Character Context
Scene Context
Generation History
User Preferences

Memory must respect project ownership and authorization.

---

19. FIRESTORE DATA MODEL

Use:

users/{userId}

projects/{projectId}

projects/{projectId}/characters/{characterId}

projects/{projectId}/scenes/{sceneId}

projects/{projectId}/storyboards/{storyboardId}

projects/{projectId}/assets/{assetId}

projects/{projectId}/generations/{generationId}

projects/{projectId}/exports/{exportId}

auditLogs/{logId}

Every resource must enforce ownership.

---

20. SECURITY

Implement:

Authentication
Authorization
RBAC
Tenant Isolation
Input Validation
Rate Limiting
Audit Logging
Secret Management
Secure API Boundaries

Critical rule:

«Client-side authorization is never sufficient.»

The server must independently verify:

User Identity
+
Project Ownership
+
Role
+
Permission
+
Requested Operation

Never expose:

API keys
Service account credentials
Private Firebase credentials
Provider secrets

to client-side JavaScript.

---

21. ERROR HANDLING

Every external AI request must handle:

Timeout
Rate Limit
Invalid Request
Provider Failure
Network Failure
Malformed Response
Storage Failure
Database Failure

Use structured errors.

Example:

{
  code: "AI_PROVIDER_TIMEOUT",
  message: "The generation provider timed out.",
  retryable: true
}

Never expose internal secrets or stack traces to users.

---

22. GENERATION JOB SYSTEM

Use job states:

QUEUED
PROCESSING
COMPLETED
FAILED
CANCELLED

Store:

jobId
projectId
userId
provider
operation
status
createdAt
startedAt
completedAt
error
resultAssetId

Support retries only when safe.

Use idempotency keys to prevent duplicate billing/generation operations.

---

23. OBSERVABILITY

Implement structured logging.

Track:

Request ID
User ID
Project ID
Job ID
Provider
Operation
Latency
Status
Error Code

Never log:

API keys
Passwords
Authentication tokens
Private credentials
Sensitive user data

---

24. BILLING ARCHITECTURE

Design billing as a separate module.

Track:

Plan
Usage
Generation Count
Storage
Credits
Subscription Status

Never trust client-provided usage values.

Server-side usage metering is authoritative.

---

25. SETTINGS

Create:

Profile
AI Providers
Billing
Security
API Keys
Notifications
Preferences

Sensitive settings require re-authentication where appropriate.

---

26. RESPONSIVE DESIGN

Support:

Mobile
Tablet
Desktop
Large Desktop

Prioritize:

Mobile-first
Accessible
Keyboard-friendly
Fast navigation
Clear empty states
Clear loading states
Clear errors

---

27. UI DESIGN

Visual direction:

Modern
Creative
Cinematic
Premium
Clean
Professional
AI-native

Avoid excessive gradients, unnecessary animations, and visual clutter.

Use consistent:

Spacing
Typography
Buttons
Cards
Forms
Dialogs
Tables
Navigation
Status indicators

---

28. ACCESSIBILITY

Implement:

Semantic HTML
Keyboard Navigation
ARIA labels
Focus management
Readable contrast
Accessible forms
Screen-reader friendly states

---

29. TESTING

Create:

Unit Tests
Integration Tests
API Tests
Firebase Security Tests
End-to-End Tests

Critical flows:

Signup
Login
Create Project
Generate Story
Create Character
Create Scene
Generate Asset
Save Asset
Export Project
Logout

---

30. DEVELOPMENT COMMANDS

npm install

npm run dev

npm run build

npm run start

npm run lint

npm run typecheck

npm test

npm run test:coverage

Firebase:

firebase login

firebase projects:list

firebase use <PROJECT_ID>

firebase emulators:start

Deploy:

firebase deploy

Specific deployment:

firebase deploy --only functions

firebase deploy --only firestore:rules

firebase deploy --only firestore:indexes

firebase deploy --only storage

---

31. RELEASE PIPELINE

Use:

Feature Branch
 ↓
Pull Request
 ↓
Lint
 ↓
Type Check
 ↓
Tests
 ↓
Build
 ↓
Security Checks
 ↓
Review
 ↓
Staging
 ↓
Smoke Tests
 ↓
Production
 ↓
Health Check

Failed validation must stop deployment.

---

32. ROLLBACK

Every production release must identify:

Release ID
Git Commit
Build Version
Deployment Timestamp

Rollback flow:

Incident
 ↓
Stop Release
 ↓
Identify Last Known-Good Release
 ↓
Restore Application
 ↓
Verify Health
 ↓
Review Database Changes
 ↓
Audit

Database migrations must be backward-compatible whenever practical.

Never assume destructive database operations are automatically reversible.

---

33. README

Generate a complete "README.md" containing:

Project Overview
Features
Architecture
Tech Stack
Installation
Environment Variables
Development
Testing
Firebase Setup
Deployment
Security
Project Structure
Roadmap
Contributing
License

---

34. GITHUB WIKI

Create complete Wiki documentation.

Required pages:

Home

Getting Started
├── Introduction
├── Installation
├── Configuration
├── Environment Variables
└── Quick Start

Architecture
├── System Architecture
├── Frontend Architecture
├── Backend Architecture
├── AI Architecture
├── Firebase Architecture
└── Data Model

Creative Studio
├── Story Generator
├── Character Studio
├── Scene Builder
├── Storyboard
├── Image Generator
├── Video Generator
├── Voice Studio
└── Caption Engine

Intelligence
├── AI Assistant
├── Creative Memory
└── Generation Pipeline

Security
├── Authentication
├── Authorization
├── RBAC
├── Tenant Isolation
├── API Security
├── Secrets
└── Audit Logging

Operations
├── Development
├── Testing
├── Deployment
├── CI/CD
├── Monitoring
├── Backup
└── Rollback

Troubleshooting
├── Common Errors
├── Firebase Errors
├── AI Provider Errors
└── Deployment Errors

Roadmap

---

35. WIKI DOCUMENTATION STANDARD

Every technical Wiki page should contain:

Purpose
Architecture
Inputs
Outputs
Data Model
API Contract
Security
Error Handling
Testing
Deployment
Rollback
Known Limitations
Future Improvements

Documentation must describe the actual implementation rather than fictional capabilities.

---

36. API DOCUMENTATION

Document endpoints using:

Method
Route
Authentication
Authorization
Request
Response
Errors
Rate Limits
Examples

Example:

POST /api/projects/{projectId}/generations

Request:

{
  "type": "story",
  "prompt": "Create a fantasy adventure story."
}

Response:

{
  "jobId": "job_123",
  "status": "QUEUED"
}

---

37. ENVIRONMENT SECURITY

Create:

.env.example

Never commit:

.env
.env.local
service-account.json
private keys
provider credentials

Add them to ".gitignore".

---

38. DEFINITION OF DONE

The implementation is not considered complete until:

✓ Application builds
✓ TypeScript passes
✓ Lint passes
✓ Tests pass
✓ Authentication works
✓ Firestore rules exist
✓ Storage rules exist
✓ API boundaries exist
✓ AI providers use adapters
✓ Secrets remain server-side
✓ Errors are handled
✓ Loading states exist
✓ Empty states exist
✓ Responsive UI exists
✓ README exists
✓ Wiki exists
✓ Deployment commands documented
✓ Rollback procedure documented

---

39. IMPORTANT IMPLEMENTATION RULE

Do not fake functionality.

If an external AI provider is not configured:

Show provider configuration status
Return a controlled error
Provide development/mock adapter only when explicitly configured

Do not claim that real image/video/voice generation works when credentials or provider integration are missing.

---

40. FINAL PRODUCT VISION

Toonora AI should ultimately provide:

                 TOONORA AI
                     │
             ┌───────┴───────┐
             │ CREATIVE CORE │
             └───────┬───────┘
                     │
      ┌──────────────┼──────────────┐
      ↓              ↓              ↓
    STORY        CHARACTERS       SCENES
      │              │              │
      └──────────────┼──────────────┘
                     ↓
                 STORYBOARD
                     ↓
             ┌───────┼───────┐
             ↓       ↓       ↓
           IMAGE   VIDEO    AUDIO
             └───────┼───────┘
                     ↓
                 CAPTIONS
                     ↓
              FINAL PROJECT
                     ↓
                  EXPORT

Product principle

«One idea. One workspace. One complete creative pipeline.»

Build Toonora AI as a real, extensible SaaS foundation—not a static demo.