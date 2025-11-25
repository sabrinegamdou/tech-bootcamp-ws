# 🐛 Bug Challenge - Quick Reference Guide

## Quick Lookup

### Bug #1 - Error Message Persists
**File:** `app/page.tsx` (line ~35)  
**Problem:** Error message from failed search stays visible after successful search  
**Fix:** Add `setError("")` in the try block  
**Concept:** React state management

### Bug #2 - Missing Attributes  
**File:** `app/components/MovieCard.tsx` (line ~35-44)  
**Problem:** Missing `type="button"` and empty `alt=""` attributes  
**Fix:** Add `type="button"` and descriptive alt text  
**Concept:** HTML accessibility and semantic HTML

### Bug #3 - Unsafe Null Check
**File:** `app/api/movies/MovieService.ts` (line ~14-26)  
**Problem:** Null check happens after array assignment, not before  
**Fix:** Check `response.Search` before using it  
**Concept:** Type safety and null handling

### Bug #4 - Missing Type Safety
**File:** `app/api/movies/OmdbClient.ts` (line ~38-55)  
**Problem:** Return type is `any` instead of `OmdbMovie | null`  
**Fix:** Specify explicit return type `Promise<OmdbMovie | null>`  
**Concept:** TypeScript type system and null safety

### Bug #5 - Missing Await
**File:** `app/api/users/[userId]/favorites/FavoriteService.ts` (line ~45-56)  
**Problem:** Missing `await` before `Promise.all()` return  
**Fix:** Change `return Promise.all(...)` to `return await Promise.all(...)`  
**Concept:** Async/await and Promise chains

---
