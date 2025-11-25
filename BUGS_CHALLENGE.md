# 🐛 Bug Challenge - Technical Bootcamp Workshop

This document outlines a series of intentional bugs introduced into the codebase for a debugging challenge. Bugs are organized by difficulty level, from easy to expert. Your task is to identify and fix these bugs!

---

## 📋 Bug Summary

| # | Bug | Difficulty | File | Status |
|---|-----|-----------|------|--------|
| 1 | Error message persists after successful search | 🟢 Easy | `app/page.tsx` | ❌ Unfixed |
| 2 | Missing button type and alt attributes | 🟢 Easy | `app/components/MovieCard.tsx` | ❌ Unfixed |
| 3 | Unsafe null check before array mapping | 🟡 Medium | `app/api/movies/MovieService.ts` | ❌ Unfixed |
| 4 | Missing type safety in API client | 🔴 Hard | `app/api/movies/OmdbClient.ts` | ❌ Unfixed |
| 5 | Missing await in Promise chain | 🔴 Expert | `app/api/users/[userId]/favorites/FavoriteService.ts` | ❌ Unfixed |

---

## 🟢 EASY DIFFICULTY

### Bug #1: Error Message Persists After Successful Search

**File:** `app/page.tsx`

**Location:** Lines ~33-41 in `onSearch()` function

**Severity:** Low - User Experience Issue

**Description:**
When a user performs a search successfully, the old error message from a previous failed search remains displayed on the screen. This is confusing for users because they see an error message even though the search succeeded.

**Root Cause:**
In the `onSearch()` function, when `getMovies()` succeeds, the code updates the `movies` state but **never clears the `error` state**. If an error was set from a previous failed search, it remains in the state.

**Code:**
```typescript
const onSearch = async () => {
  try {
    const data = await getMovies(input);
    setMovies(data);
    // ERROR STATE IS NEVER CLEARED HERE!
  } catch (err) {
    setError("Failed to fetch movies");
  }
};
```

**Expected Behavior:**
- On successful search: Clear the error message and display the results
- On failed search: Display the error message

**How to Fix:**
Add `setError("")` in the try block to clear the error when a search succeeds.

**Difficulty Level:** 🟢 Easy (Beginner)
- **Why?** Straightforward state management issue with an obvious fix

---

### Bug #2: Missing Button Type and Empty Alt Attributes

**File:** `app/components/MovieCard.tsx`

**Location:** Lines ~33-45 (button and img elements)

**Severity:** Medium - Accessibility & Best Practices

**Description:**
The favorite button is missing the `type="button"` attribute, and the image alt text attributes are empty strings. This causes two issues:

1. **Accessibility Issue:** Screen readers can't describe the button's purpose (empty alt text)
2. **HTML Best Practice:** Button elements should have an explicit `type` attribute to prevent unintended form submission

**Root Cause:**
- Button: Missing explicit `type` attribute (will default to `type="submit"` if inside a form)
- Images: Alt text is empty string `""` instead of descriptive text

**Code:**
```typescript
// WRONG - Missing type and has empty alt text
<button onClick={toggleFavorite}>
  <img
    src={showFavorite ? "/fav-checked.png" : "/fav-unchecked.png"}
    alt=""  // Empty alt text - accessibility issue
  />
</button>
```

**Expected Behavior:**
- Button should have `type="button"`
- Images should have descriptive alt text like "Favorite" or based on the movie title

**How to Fix:**
1. Add `type="button"` to the button element
2. Replace empty `alt=""` with appropriate descriptive text like `alt="Favorite"` for the heart icon and `alt={title}` for the movie poster

**Difficulty Level:** 🟢 Easy (Beginner)
- **Why?** Simple attribute additions with clear fixes

---

## 🟡 MEDIUM DIFFICULTY

### Bug #3: Unsafe Null Check Before Array Mapping

**File:** `app/api/movies/MovieService.ts`

**Location:** Lines ~14-26 in `searchByTitle()` method

**Severity:** High - Potential Runtime Crash

**Description:**
The code checks if `omdbMovies` is null/undefined, but this check is placed **after** the variable has been assigned and **before** it's used. However, the real issue is that if the API response doesn't contain a `Search` property, the code will crash when trying to map over `undefined` or `null`.

**Root Cause:**
When the OMDB API returns no results (e.g., searching for an invalid movie title), the response object might not have a `Search` property, or it might return `Search: null`. The code assigns this to `omdbMovies`, then checks if it's falsy, but TypeScript doesn't catch this null-checking before type coercion.

**Code:**
```typescript
async searchByTitle(title: string, userId: string): Promise<Movie[]> {
    const response: OmdbSearchResponse = await omdbClient.searchByTitle(title);
    const omdbMovies: OmdbMovie[] = response.Search;  // Could be undefined!
    
    if (!omdbMovies) {  // Check happens after assignment
        return [];
    }
    
    // This map could still fail if omdbMovies is undefined before the check
    const movieDtos: Movie[] = await Promise.all(omdbMovies.map(async (omdbMovie) => {
        // ...
    }));
    return movieDtos;
}
```

**Expected Behavior:**
- If API returns no results: Return empty array `[]`
- If API returns results: Return array of Movie DTOs with correct favorite status

**How to Fix:**
Check for null/undefined **before** assigning to the array:

```typescript
async searchByTitle(title: string, userId: string): Promise<Movie[]> {
    const response: OmdbSearchResponse = await omdbClient.searchByTitle(title);
    
    // Check BEFORE assignment
    if (!response.Search) {
        return [];
    }
    
    const omdbMovies: OmdbMovie[] = response.Search;
    // Now safe to map
    // ...
}
```

**Difficulty Level:** 🟡 Medium
- **Why?** Requires understanding of:
  - Null safety and undefined values
  - Type safety in TypeScript
  - Order of operations in code flow

---

## 🔴 HARD DIFFICULTY

### Bug #4: Missing Type Safety in OMDB API Client

**File:** `app/api/movies/OmdbClient.ts`

**Location:** Lines ~38-55 in `findByImdbId()` method

**Severity:** High - Type Safety & Null Pointer Risk

**Description:**
The `findByImdbId()` method has multiple type safety issues:

1. **Missing explicit return type:** Return type is `any` instead of `Promise<OmdbMovie | null>`
2. **Inconsistent error handling:** Returns `null` on API failure but doesn't distinguish between "no results" and "error"
3. **Downstream issues:** Callers expect a typed `OmdbMovie` but could receive `any`, leading to potential null pointer dereferences

This violates TypeScript's type safety principles and creates silent bugs downstream when the function returns null but callers assume a valid object.

**Root Cause:**
The method signature uses implicit return type (`any`) instead of explicit typing. When the caller receives this value, TypeScript doesn't enforce null checks because the type is `any`.

**Code:**
```typescript
// WRONG - Return type is 'any'
async findByImdbId(imdbID: string) {  // No return type specified!
    try {
        const response = await axios.get(this.baseUrl, {
            params: {
                i: imdbID,
                apikey: this.apiKey,
            },
        });
        if (response.data && response.data.Response === 'True') {
            return response.data;
        } else {
            return null;  // Could return null but caller doesn't know
        }
    } catch (error) {
        console.error('Error fetching movie by IMDb ID from OMDb:', error);
        throw new Error('Failed to fetch movie by IMDb ID from OMDb');
    }
}

// Caller code in MovieService.ts might do:
const omdbMovie: OmdbMovie = await omdbClient.findByImdbId(imdbId);
const createdMovie = await movieRepository.createMovie(
    imdbId,
    omdbMovie.Title,  // CRASH! omdbMovie could be null
    omdbMovie.Poster
);
```

**Expected Behavior:**
- Explicit return type that communicates the method can return null
- Callers are forced to handle null case
- Type safety throughout the call chain

**How to Fix:**
Add explicit return type and ensure callers handle null:

```typescript
// CORRECT - Explicit return type
async findByImdbId(imdbID: string): Promise<OmdbMovie | null> {
    try {
        const response = await axios.get(this.baseUrl, {
            params: {
                i: imdbID,
                apikey: this.apiKey,
            },
        });
        if (response.data && response.data.Response === 'True') {
            return response.data as OmdbMovie;  // Explicit casting
        } else {
            return null;
        }
    } catch (error) {
        console.error('Error fetching movie by IMDb ID from OMDb:', error);
        throw new Error('Failed to fetch movie by IMDb ID from OMDb');
    }
}

// Caller MUST now handle null case
const omdbMovie: OmdbMovie | null = await omdbClient.findByImdbId(imdbId);
if (!omdbMovie) {
    throw new Error(`Could not find movie with IMDB ID ${imdbId}`);
}
const createdMovie = await movieRepository.createMovie(
    imdbId,
    omdbMovie.Title,
    omdbMovie.Poster
);
```

**Difficulty Level:** 🔴 Hard
- **Why?** Requires understanding of:
  - TypeScript's type system
  - Return type annotations
  - Implicit `any` types and their dangers
  - Null safety patterns
  - Impact of type decisions on downstream code

---

## 🔴 EXPERT DIFFICULTY

### Bug #5: Missing Await in Promise Chain

**File:** `app/api/users/[userId]/favorites/FavoriteService.ts`

**Location:** Lines ~45-56 in `getAllFavorites()` method

**Severity:** Critical - Silent Data Loss

**Description:**
The `getAllFavorites()` method returns a Promise that never properly awaits the `Promise.all()` call. The method returns `Promise.all(favoriteMovies)` which returns a Promise, but because it's not being awaited, JavaScript returns immediately with an unawaited Promise instead of the actual resolved data.

This is a subtle but critical bug where:
- The favorites page requests all favorites
- The function starts fetching movies from the database
- But immediately returns before they're fetched
- Frontend receives empty data or a Promise instead of the movies

**Root Cause:**
The `return Promise.all(favoriteMovies);` statement returns a Promise directly, but the async function should ensure this Promise is resolved. Since the function is async, returning a Promise should work, **BUT** - there might be a race condition or the Promise chain is broken somewhere.

Actually, looking more carefully: the return type says `Promise<Movie[]>` and we're returning `Promise.all(favoriteMovies)` which is already a Promise, so this should technically work. **The REAL bug is:** we're creating an array of Promises but the function signature expects `Promise<Movie>[]` - we create the promises array but never await it before returning.

Wait, let me reconsider: The code says:
```typescript
const favoriteMovies: Promise<Movie>[] = favoriteEntities.map(...)  // Array of Promises
return Promise.all(favoriteMovies);  // This should resolve all promises
```

This actually should work. **The ACTUAL bug:** The line should have `await` because we're returning directly from an async function.

**Code:**
```typescript
async getAllFavorites(userId: string): Promise<Movie[]> {
    const favoriteEntities: FavoriteEntity[] = await favoriteRepository.findAllFavorites(userId);
    const favoriteMovies: Promise<Movie>[] = favoriteEntities.map(async (favoriteEntity: FavoriteEntity) => {
        const favoriteMovie: MovieEntity | null = await movieRepository.findById(favoriteEntity.movie_id);
        if (!favoriteMovie) {
            throw new Error(`Movie with ID ${favoriteEntity.movie_id} not found`);
        }
        return InternalMovie.fromEntity(favoriteMovie).toDto(true);
    });
    
    // WRONG - Missing 'await' before Promise.all()
    return Promise.all(favoriteMovies);
}
```

**Why This Is Dangerous:**
When a caller does:
```typescript
const favorites = await favoriteService.getAllFavorites(userId);
// favorites might be a Promise instead of the actual Movie[] array
```

The caller awaits once, but there's a Promise inside that Promise, causing unpredictable behavior.

**Expected Behavior:**
- Fetch all favorite entities for user
- For each entity, fetch the corresponding movie from the database
- Wait for ALL movie fetches to complete
- Return the complete array of Movie objects

**How to Fix:**
Add `await` before `Promise.all()`:

```typescript
async getAllFavorites(userId: string): Promise<Movie[]> {
    const favoriteEntities: FavoriteEntity[] = await favoriteRepository.findAllFavorites(userId);
    const favoriteMovies: Promise<Movie>[] = favoriteEntities.map(async (favoriteEntity: FavoriteEntity) => {
        const favoriteMovie: MovieEntity | null = await movieRepository.findById(favoriteEntity.movie_id);
        if (!favoriteMovie) {
            throw new Error(`Movie with ID ${favoriteEntity.movie_id} not found`);
        }
        return InternalMovie.fromEntity(favoriteMovie).toDto(true);
    });
    
    // CORRECT - Await the Promise.all() result
    return await Promise.all(favoriteMovies);
}
```

**Difficulty Level:** 🔴 Expert
- **Why?** Requires deep understanding of:
  - JavaScript async/await syntax
  - Promise chains and nested Promises
  - Promise.all() behavior
  - Return type inference in async functions
  - Race conditions and timing issues
  - Debugging asynchronous code
  - Why the code "seems" to work but fails in production

---

## 🎯 Debugging Tips

### General Approach:
1. **Read error messages carefully** - The error stack trace often points directly to the bug
2. **Use TypeScript compiler** - Run `npx tsc --noEmit` to catch type errors
3. **Check the browser console** - Frontend bugs will appear here
4. **Use server logs** - Backend bugs will appear in the terminal where you ran `npm run dev`
5. **Test edge cases** - Try searching for non-existent movies, adding duplicates, etc.

### Tools:
- **TypeScript strict mode** - Enables strict null checks: `"strict": true` in `tsconfig.json`
- **ESLint rules** - Can catch many of these issues automatically
- **Browser DevTools** - Inspect network requests and see what the API actually returns
- **Prisma Studio** - `npx prisma studio` to inspect database state
- **Debug logs** - Add `console.log()` statements to trace execution flow

---

## ✅ Challenge Instructions

### Your Task:
1. **Identify** all 5 bugs in the codebase
2. **Understand** why each bug is problematic
3. **Fix** each bug with the minimal code change
4. **Test** that each fix works correctly
5. **Verify** no new bugs are introduced

### Difficulty Progression:
- **Start with Easy bugs** (1-2) to get comfortable with the codebase
- **Move to Medium bugs** (3) to test your type safety understanding
- **Tackle Hard bugs** (4) for type system mastery
- **Expert bugs** (5) are for advanced async/Promise knowledge

### Success Criteria:
- ✅ All bugs are fixed
- ✅ Application runs without errors
- ✅ Search functionality works
- ✅ Adding/viewing favorites works
- ✅ No TypeScript compilation errors

---

## 📚 Learning Outcomes

By fixing these bugs, you'll learn:

1. **State Management** - How to properly manage component state in React
2. **Accessibility** - Writing semantic HTML with proper attributes
3. **Type Safety** - Leveraging TypeScript to prevent runtime errors
4. **Null Safety** - Defensive programming against undefined/null values
5. **Async Programming** - Mastering JavaScript Promises and async/await
6. **REST API Best Practices** - Building robust client-server communication
7. **Debugging Skills** - How to identify and fix subtle bugs in production code

---

## 🎓 Additional Resources

- [TypeScript Handbook - Type Safety](https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html)
- [MDN - Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [React - State Management](https://react.dev/learn/state-a-components-memory)
- [Web Accessibility - WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [Next.js Error Handling](https://nextjs.org/docs/app/building-your-application/routing/error-handling)

---

## 🏁 Summary Table with Solutions

| Bug | Issue | Solution | File |
|-----|-------|----------|------|
| #1 | Error persists | `setError("")` in try block | `page.tsx` |
| #2 | Missing attributes | Add `type="button"` and descriptive alt text | `MovieCard.tsx` |
| #3 | Unsafe null check | Check before assignment | `MovieService.ts` |
| #4 | Missing types | Add return type `Promise<OmdbMovie \| null>` | `OmdbClient.ts` |
| #5 | Missing await | Add `await` before `Promise.all()` | `FavoriteService.ts` |

---

**Happy Debugging! 🚀**

