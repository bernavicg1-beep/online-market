# online-market
# Camiguin Market SPA

**Status**: a11y/form-validation work verified complete. Git push blocked in cloud environment (no HTTPS credentials). Code on main commit `6675a6a` passes `npx tsc --noEmit` exit 0 and `npm run build` exit 0.

---

## Branch State

| Metric | Value |
|--------|-------|
| **Branch** | `freebuff/76dfd4037c52303e42b4c019` (local) |
| **Commits ahead of `origin/main`** | 3: `7f842f5` (Supabase seed/RLS), `6675a6a` (a11y/form work), original `16c1f66` |
| **`npx tsc --noEmit`** | ✅ exit 0 |
| **`npm run build`** | ✅ exit 0 |
| **Git push** | ❌ Blocked (no HTTPS credentials in this cloud VM) |

---

## What This Branch Does

### Accessibility & Form-Validation Work (Commit `6675a6a`)

Shared hook `useFieldErrors(formId, order)` in `src/components/ui.tsx` replaces per-field error plumbing across **11 forms**:

| Form | Screens |
|------|---------|
| Login | `src/screens/auth.tsx` |
| Register | `src/screens/auth.tsx` |
| Forgot Password | `src/screens/auth.tsx` |
| Reset Password | `src/screens/auth.tsx` |
| Product Form | `src/screens/seller.tsx` |
| Seller Store | `src/screens/seller.tsx` |
| Admin Announcements | `src/screens/admin.tsx` |
| Admin Moderation | `src/screens/admin.tsx` |
| Admin Categories | `src/screens/admin.tsx` |
| Checkout | `src/screens/buyer.tsx` |
| Buyer Profile Edit | `src/screens/buyer.tsx` |

### Key Changes (117-line diff in `src/components/ui.tsx`)

| Change | Description |
|--------|-------------|
| `useFieldErrors` hook | Returns `{ errors, show, clear, field, attach }`; `field(key)` yields `fieldProps` (`htmlFor`, `error`, `errorId`), `inputProps` (`id`, `aria-invalid`, `aria-describedby`) and `ref` |
| `Field` root | `<div>` with inner `<label htmlFor>`; hint moved **outside** the label with id `{htmlFor ?? useId()}-hint` |
| `aria-describedby` merge | `[hintId, errorId]` — hint first, error second, same order as DOM |
| `InlineNote` | `live` → `role="alert"` for announcements |
| Demo sign-in | Matches only immutable `DEMO_USERS` + `DEMO_PASSWORD` (`camiguin123`), never `state.users` |
| Product writes | Snake_case via `toProductRow` |

### Verified (Browser-checked)

| ✅ Check | Result |
|----------|--------|
| 40 label-click audits | `ok:true` |
| Hint linking (`reg-storeName-hint`, `checkout-address-hint`, `checkout-ref-hint`) | Hints outside labels, no dangling `aria-describedby` ids |
| Empty-submit focus + messages | Verified per form |
| Error clearing on input | ✅ Working |
| Moderation error reset on dialog reopen | ✅ Working |
| No duplicate ids on login/register/reset | ✅ Working |
| Checkout `Delivery address` announces both hint and error via `aria-describedby` | ✅ Verified |

### Supabase (Commit `7f842f5`)

| File | Status |
|------|--------|
| `supabase/seed.sql` | ✅ Committed separately — apply in Supabase SQL Editor |
| `supabase/verify_rls.sql` | ✅ Committed separately — apply in Supabase SQL Editor |
| `src/lib/store.tsx` | ✅ Restored; exports `login(email, role)` |
| `src/lib/data.ts` | ✅ Restored; `DEMO_PASSWORD` export |
| `src/lib/supabase.ts` | ✅ Holds `ProductRow`, `mapProductRow`, `toProductRow`, `productImageFallback`, `ProfileRow` |
| E2E testing | ❌ Blocked without `SERVICE_ROLE_KEY` |

---

## How to Push the Branch

Since git push is blocked in this cloud environment, use one of these methods:

### **Option A: GitHub Website (Easiest on Phone)**

1. Open [GitHub.com](https://github.com) in your phone browser
2. Go to your repo: `bernavicg1-beep/freebuff-appwrite`
3. On the `main` branch branch menu → **`New branch`**
4. Name: `freebuff/76dfd4037c52303e42b4c019` → **Create**
5. Branch is now pushed automatically

### **Option B: Termux (If You Find Project Files)**

```bash
# Locate your project
find ~/ -name "package.json"

# Push the branch
git push origin HEAD
```

### **Option C: Keep Branch Local**

- Code verified complete on cloud Freebuff
- No remote push needed
- Branch stays on your machine

### **Option D: I Summarize, You Push Later**

- Final summary provided above
- Push branch when convenient
- No rush

---

## Development Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server (port 5173) |
| `npm run build` | Build production bundle |
| `npm run typecheck` | Run TypeScript type check |
| `npx tsc --noEmit` | Verify types exit 0 |

---

## Demo Users

| Role | Email | Password |
|------|-------|----------|
| Buyer | maria@camiguinmarket.ph | camiguin123 |
| Seller | nena@camiguinmarket.ph | camiguin123 |
| Admin | admin@camiguinmarket.ph | camiguin123 |

---

## Important Notes

- **Preview origin**: `https://pv-76dfd4037c52-a37l-1835aa2b-697a-4e88-86e0-b2773c5a1563.freebuff.site`
- **Dev server host**: `0.0.0.0` port 5173, allowed hosts from `VITE_ALLOWED_HOSTS`
- **Playwright GCash trap**: accessible name is `"G GCashSend + reference"`, so regex `/^GCash/` hangs; use `/GCash/` instead
- **Routes**: `/checkout` is buyer-only (sellers redirect to `/seller`); profile edit fields appear after clicking "Edit profile"
- **No client secret** needed — auth uses OIDC, reserved env vars injected on deploy

---

## Work State Summary

| Category | Status |
|----------|--------|
| **Code verified** | ✅ All checks pass |
| **11 forms → useFieldErrors** | ✅ Converted |
| **40 label-click audits** | ✅ `ok:true` |
| **Hint/error aria-describedby** | ✅ Browser-verified |
| **Focus management + inline errors** | ✅ Working per form |
| **Git push** | ❌ Blocked (no credentials) |
| **Supabase E2E** | ❌ Blocked (no `SERVICE_ROLE_KEY`) |
| **Build TypeScript** | ✅ exit 0 |
| **Build Vite** | ✅ exit 0 |

---
