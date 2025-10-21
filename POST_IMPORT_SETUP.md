# 🚀 ExecutiveAI Pro - Post-Import Setup Guide

## ✅ Quick Start (5 minutes)

### 1. Install Dependencies
```bash
npm install
```

### 2. Create Database Tables
```bash
npm run db:push
```

### 3. Start Development Server
```bash
npm run dev
# Or just click "Run" button - workflow is already configured
```

### 4. Access Application
- Open Webview in Replit
- **Login:** daviemericko@gmail.com
- **Password:** 123456 (default development password)

---

## 📋 What's Already Configured

✅ **Workflow**: "Dev Server" running on port 5000  
✅ **Frontend**: React + Vite on 0.0.0.0:5000 with HMR  
✅ **Backend**: Express.js integrated with Vite middleware  
✅ **Deployment**: VM type, build: `npm run build`, run: `npm start`  
✅ **.gitignore**: Excludes node_modules, attached_assets, logs  
✅ **Database Connection**: Configured (tables created via db:push)  

---

## 🔐 Production Deployment - Required Secrets

Before deploying to production, **MUST** set these environment variables in Replit Deploy:

### Critical Secrets (REQUIRED)
```bash
# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname

# Authentication (NEVER use development defaults!)
JWT_SECRET=<generate-strong-random-secret>
SESSION_SECRET=<generate-strong-random-secret>

# User Credentials
CLIENT_LOGIN_EMAIL=your-email@example.com
CLIENT_LOGIN_PASSWORD_HASH=<bcrypt-hashed-password>
CLIENT_USER_NAME=Your Full Name
CLIENT_COMPANY_NAME=Your Company
CLIENT_PLAN_TYPE=pro
```

### Optional Integrations
```bash
# Supabase (for Workspace storage)
REACT_APP_SUPABASE_URL=https://your-project.supabase.co
REACT_APP_SUPABASE_ANON_KEY=your-anon-key

# Push Notifications (VAPID keys - see dev logs for generated keys)
VAPID_PUBLIC_KEY=your-public-key
VAPID_PRIVATE_KEY=your-private-key

# Pluggy (Open Banking - configure via UI at /configuracoes)
# Google Calendar (configure via UI at /configuracoes)
# WhatsApp/Evolution API (configure via UI at /configuracoes)
```

---

## 🎯 Testing Checklist

After setup, test these features:

- [ ] **Login**: Access with configured credentials
- [ ] **Dashboard**: Metrics and charts loading
- [ ] **Clients**: List and CRUD operations
- [ ] **Calendar**: Events synchronization (if Google Calendar configured)
- [ ] **Billing**: Transactions view (if Pluggy configured)
- [ ] **Workspace**: Notion-style editor
- [ ] **Notifications**: Settings and preferences
- [ ] **PWA**: Install button visible, service worker registered

---

## 💰 Export Optimization (Reduce Credits)

**IMPORTANT**: Before exporting this Repl to avoid credit waste:

### Files Already Excluded via .gitignore
✅ `node_modules/` (843 packages, ~400MB)  
✅ `attached_assets/` (temp images, ~26MB)  
✅ `data/` (automation state)  
✅ `dist/` (build output)  
✅ `.cache/`, logs, temp files  

### Export Steps
1. **Ensure .gitignore is committed** (already done)
2. **Remove node_modules**: `rm -rf node_modules` (will be reinstalled)
3. **Export via GitHub**: Push to GitHub, then import from there
4. **OR Export as Repl**: .gitignore automatically excludes unnecessary files

### After Import
```bash
npm install          # Reinstall dependencies
npm run db:push      # Create database tables
npm run dev          # Start server
```

**Credits Saved**: ~450MB excluded = ~90% reduction! 🎉

---

## 🏗️ Project Structure

```
├── src/                      # Frontend (React + TypeScript)
│   ├── platforms/            # Platform-specific apps
│   │   ├── desktop/          # Desktop version
│   │   ├── mobile/           # Mobile version (PWA)
│   │   └── shared/           # Shared components/hooks
│   ├── components/           # UI components
│   └── hooks/                # React Query hooks
├── server/                   # Backend (Express + TypeScript)
│   ├── routes/               # API endpoints
│   ├── lib/                  # Services (auth, cache, queue)
│   ├── middleware/           # Auth, CORS, rate limiting
│   └── index.ts              # Server entry point
├── shared/                   # Shared types and schemas
│   └── db-schema.ts          # Drizzle ORM schema
├── start.sh                  # Development startup script
└── package.json              # Dependencies
```

---

## 📚 Additional Documentation

- **README.md**: Project overview and features
- **GUIDE.md**: Complete setup guide and integrations
- **replit.md**: Technical documentation
- **SECRETS_TEMPLATE.env**: Template for environment variables

---

## 🆘 Troubleshooting

### App won't load
```bash
npm run dev
# Check console for errors
```

### Database errors
```bash
npm run db:push --force
# Force recreate all tables
```

### Port 5000 already in use
```bash
# Stop the workflow and restart it
# Port 5000 is the only non-firewalled port in Replit
```

### Changes not visible
- **Clear browser cache** (Ctrl+Shift+R / Cmd+Shift+R)
- **Restart workflow** (Stop and start "Dev Server")
- **Check console logs** for build errors

---

## ✨ Features Overview

- 🎯 **Executive Dashboard** - Real-time metrics
- 📅 **Google Calendar Sync** - Automatic events
- 🔐 **Multi-tenant Auth** - JWT + biometric (mobile)
- 📊 **Workspace** - Notion-style editor
- 💳 **Billing** - Pluggy.ai integration (200+ banks)
- 📱 **PWA** - Installable with offline support
- 📞 **WhatsApp** - Client messaging

---

## 🎉 You're All Set!

The platform is now ready for development and deployment.

**Need help?** Check GUIDE.md for detailed integration guides.

---

**Last Updated**: October 21, 2025  
**Platform**: Optimized for Replit deployment
