# 🔐 Required Secrets - ExecutiveAI Pro

## Development vs Production

### Development (start.sh)
Default credentials for local testing - **NEVER use in production!**

```bash
# User Credentials (configured in start.sh)
CLIENT_LOGIN_EMAIL=daviemericko@gmail.com
CLIENT_LOGIN_PASSWORD_HASH=$2b$10$HqfozApCUbsLifSlhig9yOkjZDj4cXDHIrGVRzO4mEl5OAu1IMkLS
CLIENT_USER_NAME=Davi Emerick
CLIENT_COMPANY_NAME=Sua Empresa
CLIENT_PLAN_TYPE=pro

# Authentication Secrets (INSECURE - development only!)
JWT_SECRET=demo-secret-key-for-development-only
SESSION_SECRET=default-dev-secret-change-in-production
```

### Production (Replit Deploy)
**CRITICAL**: Set ALL these secrets in Replit Deploy before publishing:

---

## Required Production Secrets

### 1. Database
```bash
DATABASE_URL=postgresql://username:password@host:5432/database_name
```
**How to get**: Create PostgreSQL database in Replit Tools → Database

---

### 2. Authentication Secrets
```bash
JWT_SECRET=<64-character-random-string>
SESSION_SECRET=<64-character-random-string>
```

**Generate with:**
```bash
# In shell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

**Example output:**
```
a8f5c2d4e6b1f9a3c7e5d2b8f4a6c9e1d3b7f5a2c8e4d6b9f1a5c3e7d2b4f8a6
```

---

### 3. User Credentials
```bash
CLIENT_LOGIN_EMAIL=admin@yourcompany.com
CLIENT_USER_NAME=Admin Name
CLIENT_COMPANY_NAME=Your Company LLC
CLIENT_PLAN_TYPE=pro
```

**Generate password hash:**
```bash
# In Replit shell
node -e "const bcrypt = require('bcryptjs'); console.log(bcrypt.hashSync('YOUR_PASSWORD', 10))"
```

Then set:
```bash
CLIENT_LOGIN_PASSWORD_HASH=<bcrypt-hash-output>
```

---

## Optional Integration Secrets

Configure these via UI at `/configuracoes` or set as environment variables:

### Supabase (Workspace Storage)
```bash
REACT_APP_SUPABASE_URL=https://xxxxx.supabase.co
REACT_APP_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```
**Where**: Supabase Dashboard → Settings → API

---

### Push Notifications (VAPID Keys)
```bash
VAPID_PUBLIC_KEY=<public-key>
VAPID_PRIVATE_KEY=<private-key>
```

**How to get**: 
1. Start dev server with `npm run dev`
2. Check console logs for auto-generated VAPID keys
3. Copy and set as environment variables for production

---

### Pluggy.ai (Open Banking)
```bash
PLUGGY_CLIENT_ID=<your-client-id>
PLUGGY_CLIENT_SECRET=<your-client-secret>
```
**Where**: Pluggy Dashboard → API Keys  
**Note**: Can also be configured via `/configuracoes` in the app

---

### Google Calendar API
```bash
GOOGLE_CLIENT_ID=<your-client-id>
GOOGLE_CLIENT_SECRET=<your-client-secret>
```
**Where**: Google Cloud Console → APIs & Services → Credentials  
**Note**: Can also be configured via `/configuracoes` in the app

---

### Evolution API (WhatsApp)
```bash
EVOLUTION_API_URL=https://your-evolution-api.com
EVOLUTION_API_KEY=<your-api-key>
```
**Note**: Configure via `/configuracoes` in the app

---

### Sentry (Error Tracking)
```bash
SENTRY_DSN=https://xxxxx@xxxxx.ingest.sentry.io/xxxxx
```
**Where**: Sentry Dashboard → Settings → Client Keys (DSN)

---

### Redis (Caching)
```bash
REDIS_URL=redis://username:password@host:6379
REDIS_TOKEN=<optional-auth-token>
```
**Note**: App works without Redis (uses in-memory cache as fallback)

---

### Resend (Email)
```bash
RESEND_API_KEY=re_xxxxx
RESEND_FROM_EMAIL=noreply@yourdomain.com
```
**Where**: Resend Dashboard → API Keys

---

## Security Checklist

Before deploying to production:

- [ ] Generate NEW random JWT_SECRET (never use dev default)
- [ ] Generate NEW random SESSION_SECRET (never use dev default)
- [ ] Create strong password and generate bcrypt hash
- [ ] Set DATABASE_URL for production database
- [ ] Update CLIENT_LOGIN_EMAIL to your email
- [ ] Set CLIENT_USER_NAME and CLIENT_COMPANY_NAME
- [ ] Generate VAPID keys from dev logs (or generate new)
- [ ] Configure optional integrations (Supabase, Pluggy, etc.)
- [ ] Verify all secrets are set in Replit Deploy → Secrets tab
- [ ] Test login after deployment

---

## Secrets Management

### Replit Deploy
1. Go to Replit Deploy tab
2. Click on "Secrets" or "Environment Variables"
3. Add each secret as key=value pair
4. Deploy

### Local Development
- Secrets are in `start.sh` (already configured)
- Never commit production secrets to git
- Use `.env.local` for local overrides (excluded in .gitignore)

---

## How to Rotate Secrets

If secrets are compromised:

1. **JWT_SECRET**: Generate new random string, redeploy (users will be logged out)
2. **SESSION_SECRET**: Generate new random string, redeploy (sessions invalidated)
3. **Passwords**: Generate new bcrypt hash, update CLIENT_LOGIN_PASSWORD_HASH
4. **API Keys**: Revoke old keys in respective service dashboards, generate new ones

---

## Template File

A template is provided in `SECRETS_TEMPLATE.env` for reference.

**Remember**: NEVER commit actual secrets to git!

---

**Last Updated**: October 21, 2025
