<h1>🛠️ Development &amp; Deployment</h1>
<h2>Prerequisites</h2>
<p>Install:</p>
<ul>
<li>Node.js 20+</li>
<li>npm or pnpm</li>
<li>Git</li>
<li>Firebase CLI</li>
<li>A Firebase project</li>
<li>Required AI provider credentials</li>
</ul>
<p>Verify:</p>
<pre><code class="language-bash">node --version
npm --version
git --version
firebase --version
</code></pre>
<hr />
<h2>📥 Clone Repository</h2>
<pre><code class="language-bash">git clone &lt;REPOSITORY_URL&gt;
cd toonora-ai
</code></pre>
<p>Install dependencies:</p>
<pre><code class="language-bash">npm install
</code></pre>
<hr />
<h2>🔐 Environment Configuration</h2>
<p>Create the local environment file:</p>
<pre><code class="language-bash">cp .env.example .env.local
</code></pre>
<p>Configure:</p>
<pre><code class="language-env">NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_AI_API_KEY=
</code></pre>
<p>Never commit secrets:</p>
<pre><code class="language-bash">git status
</code></pre>
<p>Make sure <code>.env.local</code> is ignored by Git.</p>
<hr />
<h1>💻 Local Development</h1>
<p>Start the development server:</p>
<pre><code class="language-bash">npm run dev
</code></pre>
<p>For a production-style local build:</p>
<pre><code class="language-bash">npm run build
npm run start
</code></pre>
<p>Default development URL:</p>
<pre><code class="language-text">http://localhost:3000
</code></pre>
<hr />
<h1>🧹 Code Quality</h1>
<p>Run linting:</p>
<pre><code class="language-bash">npm run lint
</code></pre>
<p>Run formatting:</p>
<pre><code class="language-bash">npm run format
</code></pre>
<p>Check formatting without modifying files:</p>
<pre><code class="language-bash">npm run format:check
</code></pre>
<p>Type-check the project:</p>
<pre><code class="language-bash">npm run typecheck
</code></pre>
<hr />
<h1>🧪 Testing</h1>
<p>Run the complete test suite:</p>
<pre><code class="language-bash">npm test
</code></pre>
<p>Run tests in watch mode:</p>
<pre><code class="language-bash">npm run test:watch
</code></pre>
<p>Run coverage:</p>
<pre><code class="language-bash">npm run test:coverage
</code></pre>
<p>Recommended pre-commit validation:</p>
<pre><code class="language-bash">npm run lint
npm run typecheck
npm test
npm run build
</code></pre>
<hr />
<h1>🔥 Firebase Setup</h1>
<p>Authenticate with Firebase:</p>
<pre><code class="language-bash">firebase login
</code></pre>
<p>List available Firebase projects:</p>
<pre><code class="language-bash">firebase projects:list
</code></pre>
<p>Select the project:</p>
<pre><code class="language-bash">firebase use &lt;FIREBASE_PROJECT_ID&gt;
</code></pre>
<p>Initialize Firebase if required:</p>
<pre><code class="language-bash">firebase init
</code></pre>
<hr />
<h1>🧪 Firebase Local Emulator</h1>
<p>Start Firebase emulators:</p>
<pre><code class="language-bash">firebase emulators:start
</code></pre>
<p>Run with the emulator UI:</p>
<pre><code class="language-bash">firebase emulators:start --only auth,firestore,functions,storage
</code></pre>
<p>Use emulators during development instead of modifying production data.</p>
<hr />
<h1>☁️ Firebase Deployment</h1>
<p>Deploy Firestore rules:</p>
<pre><code class="language-bash">firebase deploy --only firestore:rules
</code></pre>
<p>Deploy Firestore indexes:</p>
<pre><code class="language-bash">firebase deploy --only firestore:indexes
</code></pre>
<p>Deploy Cloud Functions:</p>
<pre><code class="language-bash">firebase deploy --only functions
</code></pre>
<p>Deploy Firebase Storage rules:</p>
<pre><code class="language-bash">firebase deploy --only storage
</code></pre>
<p>Deploy everything managed by Firebase:</p>
<pre><code class="language-bash">firebase deploy
</code></pre>
<hr />
<h1>🏗️ Production Build</h1>
<p>Create a production build:</p>
<pre><code class="language-bash">npm run build
</code></pre>
<p>Verify the production application locally:</p>
<pre><code class="language-bash">npm run start
</code></pre>
<p>Do not deploy if the build fails.</p>
<hr />
<h1>🚀 Git Workflow</h1>
<p>Create a feature branch:</p>
<pre><code class="language-bash">git checkout -b feature/&lt;feature-name&gt;
</code></pre>
<p>Check changes:</p>
<pre><code class="language-bash">git status
git diff
</code></pre>
<p>Commit:</p>
<pre><code class="language-bash">git add .
git commit -m &quot;feat: add &lt;feature&gt;&quot;
</code></pre>
<p>Push:</p>
<pre><code class="language-bash">git push -u origin feature/&lt;feature-name&gt;
</code></pre>
<hr />
<h1>🔄 Production Release</h1>
<p>Recommended release pipeline:</p>
<pre><code class="language-text">Feature Branch
      ↓
Pull Request
      ↓
Lint
      ↓
Type Check
      ↓
Tests
      ↓
Production Build
      ↓
Security Validation
      ↓
Review
      ↓
Deploy Staging
      ↓
Smoke Tests
      ↓
Production Deploy
      ↓
Health Check
</code></pre>
<hr />
<h1>🛡️ Deployment Safety</h1>
<p>Before production deployment:</p>
<pre><code class="language-bash">npm run lint
npm run typecheck
npm test
npm run build
</code></pre>
<p>Then verify:</p>
<pre><code class="language-bash">git status
git log -1
</code></pre>
<p>Confirm that:</p>
<ul>
<li>No secrets are committed.</li>
<li>Environment variables are configured.</li>
<li>Firebase project is correct.</li>
<li>Firestore rules are reviewed.</li>
<li>Production data is backed up where applicable.</li>
<li>Database changes are backward-compatible.</li>
<li>The release commit is known and reproducible.</li>
</ul>
<hr />
<h1>↩️ Rollback</h1>
<h2>Application Rollback</h2>
<p>Identify the previous known-good commit:</p>
<pre><code class="language-bash">git log --oneline
</code></pre>
<p>Create a rollback branch:</p>
<pre><code class="language-bash">git checkout -b rollback/&lt;release&gt;
</code></pre>
<p>Restore the known-good commit:</p>
<pre><code class="language-bash">git reset --hard &lt;KNOWN_GOOD_COMMIT&gt;
</code></pre>
<p>Rebuild:</p>
<pre><code class="language-bash">npm ci
npm run build
</code></pre>
<p>Redeploy through the normal release pipeline.</p>
<hr />
<h2>Firebase Rollback</h2>
<p>Firebase configuration and database changes must be version-controlled.</p>
<p>Restore the previous rules/index configuration from Git:</p>
<pre><code class="language-bash">git checkout &lt;KNOWN_GOOD_COMMIT&gt; -- firestore.rules firestore.indexes.json
</code></pre>
<p>Deploy:</p>
<pre><code class="language-bash">firebase deploy --only firestore:rules,firestore:indexes
</code></pre>
<p><strong>Important:</strong> Firestore data migrations require a separate rollback strategy. Destructive migrations should never be treated as automatically reversible.</p>
<hr />
<h1>🏥 Post-Deployment Verification</h1>
<p>After deployment:</p>
<pre><code class="language-text">Application Health
       ↓
Authentication
       ↓
Database Access
       ↓
AI Generation
       ↓
Asset Storage
       ↓
Cloud Functions
       ↓
Logging
       ↓
Error Monitoring
</code></pre>
<p>Verify the critical user path:</p>
<pre><code class="language-text">Login
 → Create Project
 → Generate Story
 → Create Character
 → Create Scene
 → Generate Asset
 → Save Asset
 → Export Project
</code></pre>
<p>If a critical health check fails, stop the release and roll back to the last known-good version.</p>
<hr />
<h1>📦 Useful Command Reference</h1>

Task | Command
-- | --
Install dependencies | npm install
Development | npm run dev
Production build | npm run build
Production server | npm run start
Lint | npm run lint
Type check | npm run typecheck
Tests | npm test
Test coverage | npm run test:coverage
Firebase login | firebase login
Firebase projects | firebase projects:list
Firebase emulator | firebase emulators:start
Deploy Functions | firebase deploy --only functions
Deploy Firestore | firebase deploy --only firestore
Deploy Storage | firebase deploy --only storage
Deploy all | firebase deploy


<hr />
<h1>⚙️ Recommended <code>package.json</code> Scripts</h1>
<pre><code class="language-json">{
  &quot;scripts&quot;: {
    &quot;dev&quot;: &quot;next dev&quot;,
    &quot;build&quot;: &quot;next build&quot;,
    &quot;start&quot;: &quot;next start&quot;,
    &quot;lint&quot;: &quot;next lint&quot;,
    &quot;typecheck&quot;: &quot;tsc --noEmit&quot;,
    &quot;test&quot;: &quot;jest&quot;,
    &quot;test:watch&quot;: &quot;jest --watch&quot;,
    &quot;test:coverage&quot;: &quot;jest --coverage&quot;,
    &quot;format&quot;: &quot;prettier --write .&quot;,
    &quot;format:check&quot;: &quot;prettier --check .&quot;
  }
}
</code></pre>
<p>These scripts provide a consistent developer interface across local development, CI, staging, and production.</p>
