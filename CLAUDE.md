# Micromanager Agent - Dev Guide

## CRITICAL: Test Before Deploy
```bash
./check                        # Types, lint and unit tests. CI runs the same on every push
cd web && npm run build        # MUST pass
cd web && npx playwright test  # E2E, needs a running server and the test users
```

## Stack
- **Framework**: Next.js 15.5.3 (App Router)
- **Database**: MongoDB Atlas (`MONGODB_URI`)
- **Auth**: JWT (Telegram), NextAuth (web)
- **AI**: Micromanager workflow (`src/lib/agent/workflows/micromanager.workflow.ts`)
- **Telegram**: Grammy bot + Mini Apps SDK

## Commands
```bash
npm run dev     # Port 3000, HTTPS enabled (https://localhost:3000)
npm run build   # Test before push!
npm run test    # Unit tests
npm run lint    # Fix errors
```

## Playwright MCP Testing
**Dev server**: `https://localhost:3000` (HTTPS enabled by default)

### Default Test URL (Test Login)
**Use this URL by default**: `https://localhost:3000/test-login`

### Test Login - Real Authentication
The `/test-login` page bridges next-auth to the Telegram Mini App interface:
- **Uses real credentials** - Email + bcrypt password (NO hardcoded passwords!)
- **Works in dev AND production** - Same authentication method everywhere
- **Generates Telegram-compatible JWT** - Assigns fake telegramId if needed
- **Any registered user can test** - No Telegram account required

### Test Users (E2E)
Create these users via `/register` for E2E testing:
- `test1@e2e.local` / `TestPassword123!` - Primary test user
- `test2@e2e.local` / `TestPassword123!` - Secondary test user
- `test3@e2e.local` / `TestPassword123!` - Tertiary test user

### Testing Workflow
1. **Assume server is already running** - DO NOT start `npm run dev` automatically
2. **Navigate to test-login**: `https://localhost:3000/test-login`
3. **Enter credentials**: Use real email/password from registered account
4. **Auto-redirects to `/telegram-app`** - Telegram JWT generated automatically
5. **If connection fails**: Inform user server is not running
6. **DO NOT attempt to start dev server** - User will start manually

### Authentication Methods
1. **Web Dashboard** (`/login`) → Next-auth credentials or Google → Web dashboard
2. **Telegram Mini App** (`/telegram`) → Telegram initData → Telegram mini app
3. **Test Login** (`/test-login`) → Next-auth credentials → Telegram mini app (testing bridge)

Example workflow:
```
1. User: "test playwright mcp"
2. Assistant: Navigate to https://localhost:3000/test-login
3. Enter test credentials (or create account via /register)
4. Wait for authentication and redirect to /telegram-app
5. Start testing conversation, tools, etc.
```

## Required Env Vars
```
MONGODB_URI=mongodb+srv://...
AUTH_SECRET=...                    # JWT secret + next-auth
OPENAI_API_KEY=sk-proj-...         # For workflow
TELEGRAM_BOT_TOKEN=...             # From @BotFather
NEXT_PUBLIC_MICROMANAGER_MCP_SERVER_URL=https://your-mcp.vercel.app
```

## User Management
Set admin in MongoDB:
```js
{ isSystemAdmin: true, tier: "paid", role: "admin" }
```

Access: `/admin` (system admin), `/telegram` (Telegram Mini App)

## Key Features

### 1. Micromanager Workflow
- **File**: `src/lib/agent/workflows/micromanager.workflow.ts`
- **First-load**: Sends greeting via `/api/workflow/first-load-greeting`
- **Messages**: All user messages → workflow → MCP tools (calendar, context)
- **Input**: `{ input_as_text: string, user_id: string }`
- **Output**: `{ output_text: string }`

### 2. First-Load Experience
- MongoDB-backed progress tracking
- 4 steps: "Getting to know you..." → "Preparing..." → "Setting up..." → "Almost ready..."
- Shows once per user (`hasCompletedFirstLoad` flag)
- Frontend polls `/api/first-load/status` every 500ms
- Backend runs `/api/first-load/init` (MUST await!)

### 3. Google Calendar Integration
- Link account via `/api/auth/google/link`
- MCP tools: list/search/create/update/delete events
- Tokens auto-refresh in `src/lib/google-tokens.ts`

## Common Gotchas

### Serverless MUST Await
❌ `runTask(userId).catch(...)` → **Task killed!**
✅ `await runTask(userId)` → **Task completes**

Serverless functions terminate after response. Always await async work.

### First-Load Stuck
- **Fix**: Ensure `await runFirstLoadTasks(userId)` in `/api/first-load/init`
- **Test**: Use `/api/dev/reset-progress` (paid users in prod)

### MongoDB Query Bug
- JWT `sub` = MongoDB `_id` (ObjectId string)
- Use `new ObjectId(userId)`, NOT `parseInt(userId)`

## Dev Workflow
1. Make changes
2. `npm run build` (MUST pass)
3. `./check`, then `npx playwright test` in `web/`
4. Commit & push to `dev`
5. **Wait** for deployment
6. **Test in production**
7. Confirm working before announcing

**Never announce "production ready" without testing in production!**

## Telegram Setup
1. Create bot: @BotFather
2. Webhook: `https://your-app.vercel.app/api/telegram/webhook`
3. Mini App URL: `https://your-app.vercel.app/telegram`

## Testing
- E2E tests: `__tests__/e2e/*.spec.ts`
- Test auth: `/test-login` with real next-auth credentials
- Tests auto-create users via `/register` if they don't exist
- Test credentials: `test1@e2e.local` / `TestPassword123!`
- Tests reset user data before each run
