If you mean the Toonora AI dashboard sidebar, use this structure:

🎨 TOONORA AI
────────────────────────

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

────────────────────────
👤 Muhammad Nisar
   Account
   Sign Out

Recommended responsive behavior

Desktop: fixed collapsible sidebar
Tablet: icon + label sidebar
Mobile: drawer/sidebar opened with hamburger button

Next.js route structure

/app
├── dashboard/
├── create/
│   ├── story/
│   ├── character/
│   ├── scene/
│   └── storyboard/
├── ai-tools/
│   ├── image/
│   ├── video/
│   ├── voice/
│   ├── music/
│   └── captions/
├── projects/
├── assets/
├── templates/
├── intelligence/
├── analytics/
└── settings/

Best UX: keep Create as the primary section, with Dashboard → Create → Workspace → Intelligence → Analytics → Settings as the core navigation hierarchy.