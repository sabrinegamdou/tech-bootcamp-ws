# 🐛 Bug Challenge - Quick Reference Guide

## Quick Lookup

### Bug #1 - 🟢 Easy: Error Message Persists
**File:** `app/page.tsx` (line ~35)  
**Problem:** Error message from failed search stays visible after successful search  
**Fix:** Add `setError("")` in the try block  
**Concept:** React state management

### Bug #2 - 🟢 Easy: Missing Attributes  
**File:** `app/components/MovieCard.tsx` (line ~35-44)  
**Problem:** Missing `type="button"` and empty `alt=""` attributes  
**Fix:** Add `type="button"` and descriptive alt text  
**Concept:** HTML accessibility and semantic HTML

### Bug #3 - 🟡 Medium: Unsafe Null Check
**File:** `app/api/movies/MovieService.ts` (line ~14-26)  
**Problem:** Null check happens after array assignment, not before  
**Fix:** Check `response.Search` before using it  
**Concept:** Type safety and null handling

### Bug #4 - 🔴 Hard: Missing Type Safety
**File:** `app/api/movies/OmdbClient.ts` (line ~38-55)  
**Problem:** Return type is `any` instead of `OmdbMovie | null`  
**Fix:** Specify explicit return type `Promise<OmdbMovie | null>`  
**Concept:** TypeScript type system and null safety

### Bug #5 - 🔴 Expert: Missing Await
**File:** `app/api/users/[userId]/favorites/FavoriteService.ts` (line ~45-56)  
**Problem:** Missing `await` before `Promise.all()` return  
**Fix:** Change `return Promise.all(...)` to `return await Promise.all(...)`  
**Concept:** Async/await and Promise chains

---

## Debugging Checklist

- [ ] Bug #1: Test search functionality - does old error clear?
- [ ] Bug #2: Check HTML with accessibility validator
- [ ] Bug #3: Search for a non-existent movie - does app crash?
- [ ] Bug #4: Add TypeScript strict mode - does it catch the issue?
- [ ] Bug #5: Check favorites page - does it load correctly?

---

## Run Tests

```bash
# Check for TypeScript errors
npx tsc --noEmit

# Run the app
npm run dev

# Open browser
open http://localhost:3000
```

---

## Difficulty Breakdown

| Difficulty | Bugs | Time Estimate | Skills |
|-----------|------|---------------|--------|
| 🟢 Easy | #1, #2 | 15-30 min | React, HTML |
| 🟡 Medium | #3 | 30-45 min | TypeScript, Type Safety |
| 🔴 Hard | #4 | 45-60 min | Type System, Advanced TS |
| 🔴 Expert | #5 | 60+ min | Async/Await, Promises |

---

## Pro Tips

1. **Use TypeScript strict mode** - Add `"strict": true` to `tsconfig.json` to catch more bugs
2. **Check the console** - Browser console shows frontend errors, terminal shows backend errors
3. **Add console.log()** - Trace execution flow to see what's happening
4. **Read error messages carefully** - They often tell you exactly what's wrong
5. **Test edge cases** - Try things that might break (empty searches, invalid IDs, etc.)


