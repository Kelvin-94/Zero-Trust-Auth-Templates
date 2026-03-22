# 🛡️ Zero-Trust Authentication Templates

> **"Never trust, always verify."**
>
> A collection of production-ready, zero-trust authentication templates for common web stacks. Copy, paste, find the `EDIT:` markers, and your app has enterprise-grade auth from day one.

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-brightgreen?logo=node.js)](node-express/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](python-fastapi/)
[![React](https://img.shields.io/badge/React-18%2B-61dafb?logo=react)](react-frontend/)

---

## Author

**Kelvin Chipili**
GitHub: [@YOUR GITHUB USERNAME](https://github.com/YOUR_GITHUB_USERNAME)

> Feel free to open an issue, fork the repo, or submit a pull request.
> If this saved you time, a ⭐ is always appreciated!

---

## Table of Contents

- [What is Zero-Trust?](#what-is-zero-trust)
- [What's Included](#whats-included)
- [Security Features](#security-features)
- [Quick Start](#quick-start)
  - [Node.js / Express](#nodejs--express)
  - [Python / FastAPI](#python--fastapi)
  - [React Frontend](#react-frontend)
- [Architecture](#architecture)
- [Customisation Checklist](#customisation-checklist)
- [Production Hardening](#production-hardening)
- [Token Security Model](#token-security-model)
- [API Reference](#api-reference)
- [FAQ](#faq)
- [License](#license)

---

## What is Zero-Trust?

Traditional security models assume everything inside a network perimeter is safe. Zero-trust rejects this assumption entirely:

| Traditional Security | Zero-Trust Security |
|---|---|
| Trust by network location | Trust nobody by default |
| Verify once at the perimeter | Verify every single request |
| Long-lived sessions | Short-lived tokens + continuous validation |
| No device awareness | Device fingerprinting on every request |
| Login audit only | Full audit trail for every auth event |

Zero-trust is especially important for:
- Applications deployed across cloud environments
- Services accessed by remote or mobile workers
- Multi-tenant applications with sensitive data
- Any app where a breach would be costly

---

## What's Included

```
zero-trust-auth-templates/
├── node-express/
│   └── zero-trust-auth.js      ← Express middleware + route handlers
├── python-fastapi/
│   └── zero_trust_auth.py      ← FastAPI dependencies + route handlers
├── react-frontend/
│   └── zero-trust-auth.jsx     ← React Context, hooks, and guard components
└── README.md
```

Every file is **self-contained** — no shared code between files. Pick only the stack you need.

---

## Security Features

| Feature | Node.js | Python | React |
|---|:---:|:---:|:---:|
| JWT access tokens (15 min) | ✅ | ✅ | ✅ |
| JWT refresh token rotation | ✅ | ✅ | ✅ |
| JTI token blacklist | ✅ | ✅ | — |
| Device fingerprinting | ✅ | ✅ | ✅ |
| Brute-force lockout | ✅ | ✅ | — |
| Rate limiting | ✅ | ✅ | — |
| Role-Based Access Control | ✅ | ✅ | ✅ |
| TOTP / MFA hook | ✅ | ✅ | ✅ |
| Structured audit logging | ✅ | ✅ | — |
| Silent token refresh | — | — | ✅ |
| Activity-based timeout | — | — | ✅ |
| In-memory secure storage | — | — | ✅ |
| Concurrent refresh queue | — | — | ✅ |

---

## Quick Start

### Node.js / Express

**1. Install dependencies**

```bash
npm install express jsonwebtoken bcryptjs express-rate-limit speakeasy uuid winston
```

**2. Copy the template**

```bash
cp zero-trust-auth-templates/node-express/zero-trust-auth.js ./src/auth/
```

**3. Set environment variables**

```env
# .env
JWT_ACCESS_SECRET=your-random-32+-character-access-secret
JWT_REFRESH_SECRET=your-random-32+-character-refresh-secret
```

**4. Replace the mock user lookup**

Open `zero-trust-auth.js` and find the `mockFindUser` function. Replace it with your database query:

```js
// Before (mock):
async function mockFindUser(identifier) {
  return { id: 'user-001', email: 'user@example.com', ... };
}

// After (your database — example with Mongoose):
async function mockFindUser(identifier) {
  return await User.findOne({ email: identifier }).select('+passwordHash');
}
```

**5. Wire into your Express app**

```js
const express = require('express');
const {
  authenticate, authorize, requireMFA,
  globalRateLimiter, authRateLimiter,
  loginHandler, refreshHandler,
  logoutHandler, trustDeviceHandler, logoutAllHandler,
} = require('./src/auth/zero-trust-auth');

const app = express();
app.use(express.json());
app.use(globalRateLimiter);

// Auth routes (public)
app.post('/auth/login',   authRateLimiter, loginHandler);
app.post('/auth/refresh', authRateLimiter, refreshHandler);

// Auth routes (protected)
app.post('/auth/logout',       authenticate, logoutHandler);
app.post('/auth/logout-all',   authenticate, logoutAllHandler);
app.post('/auth/trust-device', authenticate, trustDeviceHandler);

// Your API routes
app.get('/api/data',    authenticate, authorize('read'),    yourHandler);
app.post('/api/data',   authenticate, authorize('write'),   yourHandler);
app.delete('/api/data', authenticate, authorize('delete'),  yourHandler);
app.get('/admin',       authenticate, requireMFA, authorize('manage'), adminHandler);
```

---

### Python / FastAPI

**1. Install dependencies**

```bash
pip install fastapi uvicorn "python-jose[cryptography]" \
            "passlib[bcrypt]" pyotp slowapi structlog
```

**2. Copy the template**

```bash
cp zero-trust-auth-templates/python-fastapi/zero_trust_auth.py ./app/auth/
```

**3. Set environment variables**

```env
# .env
JWT_ACCESS_SECRET=your-random-32+-character-access-secret
JWT_REFRESH_SECRET=your-random-32+-character-refresh-secret
```

**4. Replace the mock user lookup**

Find `find_user()` in `zero_trust_auth.py` and replace it:

```python
# Before (mock):
async def find_user(identifier: str):
    return {"id": "user-001", "email": "user@example.com", ...}

# After (SQLAlchemy async example):
async def find_user(identifier: str):
    result = await db.execute(select(User).where(User.email == identifier))
    return result.scalar_one_or_none()
```

**5. Mount on your existing FastAPI app**

```python
from fastapi import FastAPI, Depends
from app.auth.zero_trust_auth import (
    get_current_user, require_permissions,
    login, refresh, logout, logout_all, trust_device_endpoint,
)
from slowapi import Limiter
from slowapi.util import get_remote_address

app = FastAPI()
limiter = Limiter(key_func=get_remote_address)

# Auth routes
app.post("/auth/login")(limiter.limit("10/minute")(login))
app.post("/auth/refresh")(refresh)
app.post("/auth/logout")(logout)
app.post("/auth/logout-all")(logout_all)
app.post("/auth/trust-device")(trust_device_endpoint)

# Protected routes
@app.get("/api/data")
async def read_data(user: dict = Depends(require_permissions("read"))):
    return {"data": "...", "user": user["user_id"]}
```

---

### React Frontend

**1. Install dependencies**

```bash
npm install axios jwt-decode react-router-dom
```

**2. Copy the template**

```bash
cp zero-trust-auth-templates/react-frontend/zero-trust-auth.jsx ./src/auth/
```

**3. Set environment variable**

```env
# .env
REACT_APP_API_URL=https://your-api.example.com
```

**4. Wrap your app**

```jsx
// src/App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthProvider, ProtectedRoute } from './auth/zero-trust-auth';
import { LoginPage, Dashboard, AdminPanel } from './pages';

function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Routes>
          <Route path="/login" element={<LoginPage />} />
          <Route path="/dashboard" element={
            <ProtectedRoute><Dashboard /></ProtectedRoute>
          } />
        </Routes>
      </BrowserRouter>
    </AuthProvider>
  );
}
```

**5. Use the hook in your components**

```jsx
// src/pages/LoginPage.jsx
import { useAuth } from './auth/zero-trust-auth';

function LoginPage() {
  const { login, mfaRequired } = useAuth();

  const handleSubmit = async (identifier, password) => {
    const result = await login(identifier, password);
    if (result.success) navigate('/dashboard');
    // if result.mfaRequired — show TOTP input and call login(id, pw, totpCode)
  };

  return <form>...</form>;
}
```

**6. Use apiClient for all authenticated requests**

```jsx
import { apiClient } from './auth/zero-trust-auth';

// Bearer token is attached automatically
// Token is silently refreshed automatically
const { data } = await apiClient.get('/api/data');
```

---

## Architecture

```
Client                                               Server
  │                                                    │
  │  POST /auth/login { identifier, password }         │
  │ ──────────────────────────────────────────────►   │
  │                                                    │  1. Verify credentials
  │                                                    │  2. Check MFA if enabled
  │                                                    │  3. Record device fingerprint
  │  { accessToken (15m), refreshToken (7d) }          │
  │ ◄──────────────────────────────────────────────   │
  │                                                    │
  │  GET /api/data                                     │
  │  Authorization: Bearer <accessToken>               │
  │ ──────────────────────────────────────────────►   │
  │                                                    │  authenticate()
  │                                                    │  ├── verify JWT signature
  │                                                    │  ├── check expiry
  │                                                    │  ├── check JTI blacklist
  │                                                    │  ├── check device fingerprint
  │                                                    │  └── authorize() → RBAC
  │  200 OK                                            │
  │ ◄──────────────────────────────────────────────   │
  │                                                    │
  │  (access token expiring — client detects this)     │
  │  POST /auth/refresh { refreshToken }               │
  │ ──────────────────────────────────────────────►   │
  │                                                    │  ├── verify refresh token
  │                                                    │  ├── REVOKE old refresh JTI
  │                                                    │  └── issue new token pair
  │  { new accessToken, new refreshToken }             │
  │ ◄──────────────────────────────────────────────   │
```

---

## Customisation Checklist

After copying a template, search for `// EDIT:` (JS/JSX) or `# EDIT:` (Python) comments and work through each one.

### 🔴 Must Change (security risk if left as defaults)

- [ ] `JWT_ACCESS_SECRET` — generate with `openssl rand -hex 32`
- [ ] `JWT_REFRESH_SECRET` — generate with `openssl rand -hex 32` (different from access secret)
- [ ] User lookup function — replace `mockFindUser()` / `find_user()` with your database query
- [ ] `issuer` and `audience` JWT claims — set to your app name
- [ ] Allowed CORS origins

### 🔵 Should Review (have sensible defaults but may need adjusting)

- [ ] `accessExpiry` — default 15 minutes (shorter = more secure, more refreshes)
- [ ] `refreshExpiry` — default 7 days (shorter = more secure, more logins)
- [ ] `ROLE_PERMISSIONS` map — align with your application's roles
- [ ] `maxLoginAttempts` and `lockoutDurationMs` — tune to your user tolerance
- [ ] `sessionTimeoutMs` (React) — default 30 minutes inactivity
- [ ] `requireMFA` — set to `true` to enforce TOTP for all users globally

### 🟢 Nice to Have (not required to get started)

- [ ] Add custom claims to the JWT payload (tenant ID, subscription tier, etc.)
- [ ] Extend device fingerprinting with additional signals
- [ ] Add email/push notification on new device login
- [ ] Implement TOTP setup flow (QR code generation)

---

## Production Hardening

The templates ship with in-memory stores and console logging that work perfectly for development. Before going to production, make these changes:

### 1. Use Redis for shared state

The token blacklist and login attempt counters are in-memory. With multiple server instances, each instance has its own copy — a token revoked on server A is still valid on server B.

Replace with Redis (example using `ioredis`):

```js
// Node.js example
const redis = require('ioredis');
const client = new redis(process.env.REDIS_URL);

// Instead of: tokenBlacklist.add(jti)
await client.setex(`blacklist:${jti}`, 7 * 24 * 3600, '1');

// Instead of: tokenBlacklist.has(jti)
const revoked = await client.exists(`blacklist:${jti}`);
```

### 2. Switch to RS256 (asymmetric JWT signing)

HS256 uses the same secret to sign and verify tokens. If your API is accessed by multiple services, each one needs the secret — increasing the blast radius of a leak.

RS256 uses a private key to sign (only your auth server has it) and a public key to verify (safe to distribute).

```js
// Generate keys:
// openssl genrsa -out private.pem 2048
// openssl rsa -in private.pem -pubout -out public.pem

ZT_CONFIG.jwt.algorithm   = 'RS256';
ZT_CONFIG.jwt.accessSecret = fs.readFileSync('private.pem');
// Verification uses public.pem
```

### 3. Store refresh tokens in httpOnly cookies

Memory-only storage means tokens are lost on page refresh. Using httpOnly, Secure, SameSite=Strict cookies means:
- Tokens survive page refresh
- JavaScript can't read them (XSS protection)
- They're not sent cross-origin (CSRF protection)

```js
// Set on login:
res.cookie('refreshToken', refreshToken, {
  httpOnly: true,
  secure:   true,
  sameSite: 'strict',
  maxAge:   7 * 24 * 60 * 60 * 1000,
});
```

### 4. Enable HTTPS

Never run auth over plain HTTP in production. Use a reverse proxy (nginx, Caddy, AWS ALB) to terminate TLS.

### 5. Ship logs to an observability stack

```js
// Winston — add a remote transport
new winston.transports.Http({
  host: 'logs.example.com',
  path: '/ingest',
  ssl: true,
})
```

---

## Token Security Model

| | Access Token | Refresh Token |
|---|---|---|
| **Storage** | Memory only | Memory (or httpOnly cookie) |
| **Lifetime** | 15 minutes | 7 days |
| **Rotation** | New one on every refresh | Revoked on each use (one-time-use) |
| **Revocation** | JTI blacklist | Removed from active store |
| **Contents** | userId, role, fingerprint | userId, role, fingerprint |
| **Signature** | HS256 / RS256 | HS256 / RS256 (different secret) |

**Never** store tokens in:
- `localStorage` — readable by any JavaScript on the page (XSS risk)
- `sessionStorage` — same risk as localStorage
- URL query parameters — logged in server logs and browser history
- Non-httpOnly cookies — readable by JavaScript

---

## API Reference

### Endpoints (backend templates)

| Method | Path | Auth Required | Description |
|---|---|---|---|
| `POST` | `/auth/login` | No | Authenticate and get tokens |
| `POST` | `/auth/refresh` | No (refresh token) | Rotate token pair |
| `POST` | `/auth/logout` | Yes | Revoke current session |
| `POST` | `/auth/logout-all` | Yes | Revoke all user sessions |
| `POST` | `/auth/trust-device` | Yes | Trust the current device |

### Request / Response

**POST /auth/login**
```json
// Request
{ "identifier": "user@example.com", "password": "...", "mfaToken": "123456" }

// Response (success)
{ "accessToken": "eyJ...", "refreshToken": "eyJ...", "expiresIn": "15m", "newDevice": false }

// Response (MFA required)
{ "mfaRequired": true }
```

**POST /auth/refresh**
```json
// Request
{ "refreshToken": "eyJ..." }

// Response
{ "accessToken": "eyJ...", "refreshToken": "eyJ...", "expiresIn": "15m" }
```

### Headers

All protected endpoints require:
```
Authorization: Bearer <accessToken>
```

MFA-protected endpoints additionally require:
```
X-MFA-Token: 123456
```

---

## FAQ

**Q: Why are tokens stored in memory and not localStorage?**

localStorage is accessible to any JavaScript running on your page. If your app ever has an XSS vulnerability, an attacker's script can steal every token from localStorage. Memory-only storage limits the damage to the current page load.

**Q: If tokens are in memory, how do users stay logged in after a page refresh?**

They don't by default — that's the trade-off. To persist sessions across refreshes, store the refresh token in an `httpOnly, Secure` cookie (which JavaScript can't read) and call `silentRefresh()` on page load.

**Q: What's the purpose of token rotation?**

When a refresh token is used, the old one is immediately revoked and a new one is issued. If an attacker steals a refresh token, they have a narrow window to use it. Once either the attacker or the legitimate user uses it, the other will get a rejection — alerting you to a potential theft.

**Q: Why is the lockout combined IP + username?**

Separately, locking by IP is bypassed by distributed attacks (different IPs), and locking by username causes too many legitimate lockouts. Combining them raises the bar for both. For distributed protection, add a global per-user counter in Redis.

**Q: Can I use these with GraphQL?**

Yes. The middleware functions (authenticate, authorize) work the same way — attach them as middleware in your GraphQL server setup, or call them inside resolvers. The route handlers need adapting to your GraphQL mutation pattern.

---

## License

MIT License — free to use, modify, and distribute in personal and commercial projects.

See [LICENSE](LICENSE) for full text.

---

*Made with care by Kelvin Chipili. If you find a security issue, please open a private issue or contact me directly rather than posting it publicly.*
