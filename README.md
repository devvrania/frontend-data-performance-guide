# Handling Data Fetching & Rendering in the Frontend (Without Freezing the UI)

Modern frontend apps often need to fetch and display data from APIs, sometimes a few records, sometimes tens of thousands.  
If we’re not careful, the UI becomes **slow**, **janky**, or even **completely frozen**.

This document explains:

- How to think about **small vs large datasets**
- Key techniques: **pagination, infinite scroll, virtualization, lazy loading, caching, web workers**


---

## 1. Small vs Large Data  (How I Decide)

I don’t handle all datasets the same way. I usually ask:

> **“Roughly how many records could this view show?”**

### Small / Moderate Data (up to a few hundred items)

For smaller datasets:

- I’m okay with **fetching everything in a single request**
- I can do **client-side filtering/sorting**
- Rendering the full list/table is usually fine

What I still care about:

- **Avoid unnecessary re-renders** (e.g. `React.memo`, `useMemo`, `useCallback`)
- **Good UX**: loading state, empty state, error state

---

### Large Data (thousands / millions of items)

For larger datasets:

- I **never fetch everything at once**
- I **never render everything at once**

Instead I combine:

- **Server-side pagination or infinite scroll** → control how much data is fetched
- **Virtualization** → control how much is rendered in the DOM
- **Caching** → avoid re-fetching the same page/query
- **Web Workers** (if needed) → move heavy calculations off the main thread

---

## 2. Core Concepts & Terminology

### 2.1 Pagination (Client-side vs Server-side)

**Pagination** means splitting data into pages (e.g. 20–50 items per page).

- **Client-side pagination**  
  - Fetch all data once → paginate in the browser  
  - Only acceptable for smaller datasets

- **Server-side pagination**  
  - API returns only a slice of data:  
    `GET /items?page=1&limit=50&search=...`  
  - Backend handles filtering/sorting, browser only shows one page at a time  
  - Recommended for large datasets

---

### 2.2 Infinite Scroll

**Infinite scroll** loads more data as the user scrolls down.

- Common in feeds (Instagram, Twitter, etc.)
- Reduces initial load time
- Often built on top of server-side pagination:
  - Fetch page 1 when screen loads
  - When the user nears the bottom → fetch page 2, append items
- Needs careful memory management so you don’t keep thousands of DOM nodes forever

---

### 2.3 Virtualization (Virtual Scrolling)

**Virtualization** means:

> Render only what’s visible on the screen, not the entire list.

Libraries like:

- `react-window`
- `react-virtualized`
- TanStack Table’s virtualization

Benefits:

- UI stays smooth even with *thousands* or *millions* of items
- DOM stays small: you might only render 10–20 rows at a time
- Essential for large tables/lists

Virtualization focuses on **rendering**, not **data fetching** — so it’s often combined with pagination or infinite scroll.

---

### 2.4 Lazy Loading

**Lazy loading** is a general concept:

> Only load something when it’s needed.

Examples:

- Load images only when they scroll into view
- Load a React component/page only when the user navigates to it
- Load the next page of data only when the user scrolls near the bottom

This improves:

- Initial load time
- Bandwidth usage
- Perceived performance

---

### 2.5 Data Caching

**Caching** means reusing previously fetched data instead of requesting it again.

Where caching can happen:

- In-memory (React state, context, Redux, etc.)
- Libraries like **React Query / TanStack Query**, SWR
- LocalStorage / SessionStorage
- IndexedDB

Benefits:

- Faster navigation between pages/filters
- Fewer duplicate API calls
- Better offline / flaky network experience

---

### 2.6 Background Processing with Web Workers

Sometimes the bottleneck isn’t the network or rendering. It’s **heavy computation** on the data:

- Sorting huge arrays
- Complex filtering
- Aggregating analytics data
- Parsing large JSON payloads

JavaScript runs on the **main thread** by default, which also handles:

- Rendering
- User input
- Animations

If you do heavy work on the main thread, the UI will freeze.

**Web Workers** solve this:

- They run in a *separate thread*
- You send work to the worker (`postMessage`)
- The worker computes and sends back the result (`onmessage`)
- The main UI stays responsive
