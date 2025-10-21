# ExecutiveAI Pro - Complete Guide

## 🚀 Quick Start (5 Steps)

### 1. Install Dependencies
```bash
npm install
```

### 2. Create PostgreSQL Database
- Tools → Database → Create PostgreSQL Database
- Wait 30-60 seconds

### 3. Push Database Schema
```bash
npm run db:push
```

### 4. Start Development Server
```bash
npm run dev
```

### 5. Login
- **URL:** http://localhost:5000 (or Replit webview)
- **Email:** admin@empresa.com  
- **Password:** 123456

---

## 📚 Architecture

### Tech Stack
- **Frontend:** React 18 + TypeScript + Vite + Tailwind CSS + Radix UI
- **Backend:** Express.js + JWT + Multi-tenant Auth
- **Database:** PostgreSQL (Drizzle ORM)
- **Integrations:** Pluggy, Supabase, Google Calendar, Evolution API, N8N, Sentry

### Project Structure
```
├── src/                      # Frontend React
│   ├── platforms/
│   │   ├── desktop/          # Desktop-optimized pages
│   │   ├── mobile/           # Mobile-optimized pages
│   │   └── shared/           # Shared components/hooks
│   ├── components/           # UI components
│   └── hooks/                # React Query hooks
├── server/                   # Backend Express API
│   ├── routes/               # API endpoints (14 files)
│   ├── index.ts              # Main server
│   └── db.ts                 # Database config
├── shared/                   # Shared types/schema
│   └── db-schema.ts          # Drizzle schema
└── package.json
```

### Platform Separation (Desktop vs Mobile)
- **Desktop:** Horizontal header, wide layouts, mouse/keyboard interactions
- **Mobile:** Bottom navigation, compact layouts, touch gestures, haptic feedback
- **Auto-detection:** `usePlatform()` hook automatically detects platform
- **Routing:** `PlatformRouter` renders appropriate app version
- **100% Independent:** Separate bundles, isolated components, shared data via API

---

## 🔐 Environment Variables Matrix

### Required (Production)
```bash
# Database
DATABASE_URL="postgresql://user:pass@host:5432/dbname"

# Authentication
JWT_SECRET="generate-strong-random-secret-32-chars-min"
SESSION_SECRET="generate-strong-random-secret-32-chars-min"

# User Credentials
CLIENT_LOGIN_EMAIL="admin@empresa.com"
CLIENT_LOGIN_PASSWORD_HASH="bcrypt-hash-here"
CLIENT_USER_NAME="Administrator"
CLIENT_COMPANY_NAME="Company Name"
CLIENT_PLAN_TYPE="pro"
```

### Optional Integrations

#### Pluggy (Open Banking / Billing)
```bash
PLUGGY_CLIENT_ID="your-pluggy-client-id"
PLUGGY_CLIENT_SECRET="your-pluggy-client-secret"
```
**Setup:** /faturamento → Configurações → Add Client ID/Secret

#### Supabase (Workspace Storage)
```bash
REACT_APP_SUPABASE_URL="https://your-project.supabase.co"
REACT_APP_SUPABASE_ANON_KEY="your-anon-key"
```
**Setup:** /configuracoes → Supabase section

#### Google Calendar
```bash
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
GOOGLE_REDIRECT_URI="https://your-domain.replit.app/auth/google/callback"
```
**Setup:** /configuracoes → Google Calendar section

#### Evolution API (WhatsApp Business)
```bash
EVOLUTION_API_BASE_URL="https://your-evolution-api.com"
EVOLUTION_API_KEY="your-evolution-api-key"
EVOLUTION_INSTANCE_NAME="your-instance-name"
```
**Setup:** /configuracoes → WhatsApp section

#### N8N (Automation Webhooks)
```bash
N8N_WEBHOOK_URL="https://your-n8n-webhook-url"
```
**Usage:** Automatically sends uploaded attachments to N8N for AI processing

#### Push Notifications
```bash
VAPID_PUBLIC_KEY="auto-generated-on-first-run"
VAPID_PRIVATE_KEY="auto-generated-on-first-run"
```
**Note:** Generated automatically in logs on first run. Copy from console.

#### Monitoring
```bash
# Sentry
SENTRY_DSN="your-sentry-dsn"

# Redis (optional - falls back to in-memory)
REDIS_HOST="localhost"
REDIS_PORT="6379"
REDIS_PASSWORD="your-redis-password"
```

#### Email (Resend)
```bash
RESEND_API_KEY="your-resend-api-key"
```

---

## 🔌 Integrations Guide

### 1. Pluggy (Open Banking / Billing) ⭐ RECOMMENDED

**What it does:** Connects to 200+ banks, pulls transactions, credit cards, bills

**Setup:**
1. Get API credentials: https://dashboard.pluggy.ai
2. Add credentials: `/faturamento` → **Configurações** → Pluggy section
3. Connect bank: Click "Conectar Conta Bancária"
4. Select bank and authorize

**Features:**
- Automatic transaction sync
- Credit card bills detection
- Monthly financial projections
- Expense categorization
- PDF/Image receipt upload with OCR (via N8N)

**API Endpoints:**
- `POST /api/pluggy/create-item` - Connect bank account
- `GET /api/pluggy/transactions` - Get all transactions
- `GET /api/pluggy/bills` - Get credit card bills
- `GET /api/pluggy/monthly-projections` - Financial projections

---

### 2. Supabase (Workspace Storage)

**What it does:** Stores workspace pages, databases, boards (Notion-like)

**Setup:**
1. Create project: https://supabase.com
2. Get URL and anon key from project settings
3. Add credentials: `/configuracoes` → Supabase section
4. Tables auto-created on first use

**Features:**
- Real-time collaboration
- Version history
- File uploads
- RLS (Row-level security)

**Tables:**
- `pages` - Notion-style documents
- `databases` - Custom databases with views
- `boards` - Kanban boards

---

### 3. Evolution API (WhatsApp Business)

**What it does:** Connects WhatsApp Business for client messaging

**Setup:**
1. Deploy Evolution API: https://github.com/EvolutionAPI/evolution-api
2. Create instance via Evolution API dashboard
3. Add credentials: `/configuracoes` → WhatsApp section
4. Scan QR code on `/whatsapp` page

**Features:**
- Send/receive WhatsApp messages
- QR code connection
- Message history
- Auto-reconnect
- Multi-instance support

**API Endpoints:**
- `GET /api/evolution/qrcode` - Get QR code
- `GET /api/evolution/status` - Check connection
- `POST /api/evolution/create` - Create instance
- `DELETE /api/evolution/logout` - Disconnect

---

### 4. Google Calendar

**What it does:** Syncs business events and client meetings

**Setup:**
1. Create OAuth 2.0 credentials: https://console.cloud.google.com
2. Add credentials: `/configuracoes` → Google Calendar section
3. Authorize when prompted

**Features:**
- View upcoming events
- Create events automatically
- Sync with client management
- Timezone support

---

### 5. N8N (Automation)

**What it does:** Processes uploaded receipts with AI (OCR, categorization)

**Setup:**
1. Deploy N8N: https://n8n.io
2. Create webhook workflow
3. Add webhook URL: Database or env var `N8N_WEBHOOK_URL`

**Workflow Example:**
```
Webhook → Image OCR → Extract Amount/Date → Update Database → Send Notification
```

**Automatic Triggers:**
- Upload attachment → Sends to N8N webhook
- N8N processes image
- Returns extracted data (amount, date, category)
- Updates file record in database

---

### 6. Push Notifications (VAPID)

**What it does:** Send push notifications to users (PWA)

**Setup:**
1. VAPID keys auto-generate on first run
2. Copy from console logs
3. Add to env vars (optional, auto-reused)
4. Configure in `/notificacoes`

**Features:**
- 8 notification types configurable
- Schedule notifications
- Browser push (Chrome, Edge, Safari)
- Mobile PWA support

---

## 🧪 Testing All Features

### 1. Authentication
```bash
# Test login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@empresa.com","password":"123456"}'
```

### 2. Dashboard
- Visit `/dashboard`
- Check metrics cards load
- Verify client count
- Test calendar events

### 3. Billing (Pluggy)
- Visit `/faturamento`
- Add Pluggy credentials in Configurações
- Click "Conectar Conta Bancária"
- Select bank and authorize
- Verify transactions appear

### 4. Workspace
- Visit `/workspace`
- Create new page
- Add blocks (text, heading, list)
- Save and reload
- Verify persistence

### 5. WhatsApp
- Visit `/whatsapp`
- Add Evolution API credentials in `/configuracoes`
- Click "Conectar WhatsApp"
- Scan QR code
- Verify status changes to "connected"

### 6. File Upload
- Visit `/faturamento` → Anexos
- Upload PDF/image receipt
- Verify file appears in list
- Check N8N webhook received payload (if configured)

### 7. Notifications
- Visit `/notificacoes`
- Configure notification settings
- Grant browser permission
- Send test notification

---

## 🐛 Troubleshooting

### App won't load
**Solution:**
```bash
# Restart workflow
npm run dev

# Check logs
# Look for port 5000 binding
```

### Database errors
**Solution:**
```bash
# Reset and recreate schema
npm run db:push --force
```

### Vite HMR not working
**Cause:** Replit proxy requires special config

**Fix:** Already configured in `vite.config.ts`:
```typescript
server: {
  host: '0.0.0.0',
  port: 5000,
  allowedHosts: ['localhost', '0.0.0.0'],
}
```

### Pluggy "Invalid API Key"
**Solution:**
1. Go to `/faturamento` → Configurações
2. Verify Client ID and Secret are correct
3. Test credentials: Click "Testar Credenciais"

### Supabase "anon key invalid"
**Solution:**
1. Go to `/configuracoes` → Supabase
2. Copy URL and anon key from Supabase dashboard
3. Click "Salvar"
4. Reload page

### WhatsApp QR code not loading
**Solution:**
1. Check Evolution API is running
2. Verify credentials in `/configuracoes`
3. Check instance name matches
4. Look for errors in console

### Git error "unable to read object"
**Solution:**
```bash
# Repair git repository
git fsck --full
git gc --aggressive --prune=now
```

---

## 🚀 Production Deployment

### 1. Prepare Environment
Set ALL required environment variables in Replit Deploy secrets:
- `DATABASE_URL`
- `JWT_SECRET` (NEW random secret, not dev default!)
- `SESSION_SECRET` (NEW random secret, not dev default!)
- `CLIENT_LOGIN_EMAIL`
- `CLIENT_LOGIN_PASSWORD_HASH`
- `CLIENT_USER_NAME`
- `CLIENT_COMPANY_NAME`
- `CLIENT_PLAN_TYPE`

### 2. Build
```bash
npm run build
```

### 3. Deploy
- Type: **VM** (persistent server)
- Run command: `npm start`
- Click **Deploy** in Replit

### 4. Post-Deploy Checklist
- [ ] Test login
- [ ] Verify database connection
- [ ] Check all pages load
- [ ] Test file uploads
- [ ] Verify integrations work
- [ ] Monitor errors in Sentry

---

## 📊 API Endpoints Reference

### Auth
- `POST /api/auth/login` - Login
- `POST /api/auth/validate` - Validate token

### Dashboard
- `GET /api/dashboard/metrics` - Get metrics
- `GET /api/dashboard/clients` - List clients
- `GET /api/calendar/events` - Get events

### Billing (Pluggy)
- `GET /api/pluggy/items` - List connected accounts
- `POST /api/pluggy/create-item` - Connect new account
- `GET /api/pluggy/transactions` - Get transactions
- `GET /api/pluggy/bills` - Get credit card bills
- `GET /api/pluggy/monthly-projections` - Financial projections

### Files
- `GET /api/files` - List all files
- `GET /api/attachments` - List all attachments
- `POST /api/attachments/upload` - Upload file
- `PUT /api/attachments/:id` - Update attachment
- `DELETE /api/attachments/:id` - Delete attachment

### Workspace
- `GET /api/workspace/pages` - List pages
- `POST /api/workspace/save` - Save page
- `DELETE /api/workspace/:id` - Delete page

### WhatsApp
- `GET /api/evolution/qrcode` - Get QR code
- `GET /api/evolution/status` - Check status
- `POST /api/evolution/create` - Create instance
- `DELETE /api/evolution/logout` - Disconnect

### Clients
- `GET /api/clients` - List clients
- `POST /api/clients` - Create client
- `PUT /api/clients/:id` - Update client
- `DELETE /api/clients/:id` - Delete client

---

## 🎨 UI Components

### Premium Design System
Located in `src/platforms/shared/premium/`:

- **PremiumCard** - 3 variants (default, elevated, outlined)
- **PremiumButton** - 3 variants (primary golden, secondary, danger)
- **PremiumInput** - Floating labels, icons, async sync
- **PremiumSwitch** - Golden gradient toggle
- **theme.ts** - Design tokens (glassmorphism, shadows, gradients)

### Mobile Components
Located in `src/platforms/mobile/components/premium/`:

- **GlassCard** - 3 variants with backdrop blur
- **MetricCard** - Animated metrics display
- **AnimatedNumber** - RequestAnimationFrame counters
- **BottomNav** - Haptic feedback navigation

---

## 💾 Database Schema

### Core Tables
- `users` - User accounts (multi-tenant)
- `clients` - Client management
- `biometricCredentials` - WebAuthn credentials (mobile only)

### Billing Tables
- `items` - Pluggy connected accounts
- `attachments` - Uploaded files/receipts
- `files` - Processed files (dual-write)

### Workspace Tables
- `pages` - Notion-style documents
- `databases` - Custom databases
- `boards` - Kanban boards

### Config Tables
- `pluggyConfig` - Pluggy credentials
- `n8nConfig` - N8N webhook URLs
- `redisConfig` - Redis config
- `sentryConfig` - Sentry config

---

## 🔒 Security Notes

### Development vs Production
- **Development:** Uses `start.sh` with default credentials (INSECURE)
- **Production:** MUST set all secrets via Replit Deploy environment variables

### Never Commit
- API keys
- Database passwords
- JWT secrets
- OAuth credentials

### Rate Limiting
- Auth endpoints: 5 requests per 15 minutes
- API endpoints: Rate limited per IP

### Password Hashing
```javascript
import bcrypt from 'bcryptjs';
const hash = await bcrypt.hash('password', 10);
```

---

## 📝 Development Workflow

### 1. Feature Development
```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes
# ...

# Test locally
npm run dev

# Commit
git add .
git commit -m "feat: add new feature"
```

### 2. Database Changes
```bash
# Edit schema
vim shared/db-schema.ts

# Push to database
npm run db:push

# Or force if issues
npm run db:push --force
```

### 3. Adding New Integration
1. Add env vars to `.env` (dev) and Replit secrets (prod)
2. Create config route in `server/routes/config.ts`
3. Create settings UI in `src/pages/*/SettingsPage.tsx`
4. Add API client in `server/routes/`
5. Add React Query hook in `src/hooks/`

---

## ✅ Credits Optimization

### Reduce Import Costs
**Before:**
- 21 MD files (220KB)
- node_modules (744MB)
- .git (19MB)

**After:**
- 4 MD files (50KB) - 77% reduction
- .gitignore excludes node_modules
- Git optimized

**Commands:**
```bash
# Clean node_modules before export
rm -rf node_modules

# Optimize git
git gc --aggressive --prune=now

# Import with Skip (not Agent!)
# Then run: bash import-zero-creditos.sh
```

---

**Last Updated:** October 21, 2025  
**Version:** 2.0  
**Status:** ✅ Production Ready
