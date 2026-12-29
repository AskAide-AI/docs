---
title: "Performance Optimization"
description: "Frontend performance work: current targets, Vite optimizations, code splitting, memoization, image handling, and layout stability."
sidebar_position: 180
---

# Performance Optimization

> Performance optimization strategies for the AskAideAI frontend.
> Last Updated: December 6, 2026

---

## Current Performance Targets

| Metric | Target | Description |
|--------|--------|-------------|
| First Contentful Paint (FCP) | < 1.8s | Time to first content visible |
| Largest Contentful Paint (LCP) | < 2.5s | Time to largest element visible |
| Time to Interactive (TTI) | < 3.8s | Time to fully interactive |
| Cumulative Layout Shift (CLS) | < 0.1 | Visual stability |
| Bundle Size | < 200KB | Gzipped JavaScript |

---

## Vite Optimizations (Built-in)

Vite provides automatic optimizations:
- ✅ **Code splitting** by route
- ✅ **Tree shaking** for unused code elimination
- ✅ **Minification** in production builds
- ✅ **Asset optimization** for images and fonts
- ✅ **Fast HMR** in development

---

## Fonts, Layout Stability and Bundle Size

What the app does today to keep first paint stable and downloads small:

| Technique | Where |
|-----------|-------|
| Self-hosted fonts, preloaded | `public/fonts/*.woff2`, `<link rel="preload">` and `@font-face` in `index.html`. On a first visit the fonts are ready in the same frame as first paint, so headings no longer re-draw in a new font. Fonts are in the service worker precache. |
| Reserved space for live numbers | The landing page's student and answer counters render from first paint, invisible until real values arrive, in a fixed-width slot of tabular digits. They no longer push the hero and CTAs down as they count up. |
| Fixed card heights while loading | `DailyGoalCard` keeps a minimum height in its skeleton and loaded states |
| Smaller prerender chunk | `src/prerender.jsx` loads pages with dynamic `import()`, so one shared chunk no longer carries every page plus the question snapshot |
| One notification poller | `useNotifications` polls the unread count once for the whole app, every 60 s, only while the tab is visible |
| Smaller offline bundle | The service worker precaches the app shell but not the SEO chapter data, the SuperAdmin dashboard or the chart chunks (5.0 MB down to 3.3 MB). The Kalam font used by the Notebook theme is also left out and cached only after first use |
| Chapter pages load one chapter | The SEO chapter page is seeded from its prerendered HTML and fetches one JSON file for in-app navigation, instead of shipping every chapter's questions |
| Google script only where shown | `FitGoogleLogin` mounts Google's provider, so the roughly 277 KB sign-in script loads only on login, signup, join, challenge, the quick-check result and the Board Sprint buy card |
| Cheaper chat and admin | A streaming chat answer re-parses only its live tail; the admin chart panels load lazily, so the chart library is out of the admin chunk |
| Lighter PDFs | Hosted previous-year PDFs are single shrunk files; the service worker never answers a `/papers/` request with the app |

---

## Code Splitting

### Route-Based Splitting
React Router with lazy loading:

```jsx
import { lazy, Suspense } from 'react';

// Lazy load heavy pages
const AdminDashboard = lazy(() => import('./components/dashboard/AdminDashboard'));
const TeacherDashboard = lazy(() => import('./components/dashboard/TeacherDashboard'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/admin" element={<AdminDashboard />} />
        <Route path="/teacher" element={<TeacherDashboard />} />
      </Routes>
    </Suspense>
  );
}
```

### Component-Based Splitting
```jsx
import { lazy, Suspense, useState } from 'react';

// Lazy load heavy components
const HeavyChart = lazy(() => import('./HeavyChart'));

function Dashboard() {
  const [showChart, setShowChart] = useState(false);
  
  return (
    <div>
      <button onClick={() => setShowChart(true)}>Show Analytics</button>
      {showChart && (
        <Suspense fallback={<ChartSkeleton />}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  );
}
```

---

## Memoization

### React.memo for Components
```jsx
import { memo } from 'react';

// Only re-renders when props change
export const ExpensiveCard = memo(function ExpensiveCard({ data }) {
  return (
    <div className="card">
      {/* Expensive rendering logic */}
    </div>
  );
});
```

### useMemo for Calculations
```jsx
import { useMemo } from 'react';

function StudentList({ students, filter }) {
  // Only recalculate when students or filter changes
  const filteredStudents = useMemo(() => {
    return students.filter(s => s.status === filter);
  }, [students, filter]);
  
  return (
    <ul>
      {filteredStudents.map(student => (
        <li key={student.id}>{student.name}</li>
      ))}
    </ul>
  );
}
```

### useCallback for Functions
```jsx
import { useCallback } from 'react';

function ParentComponent() {
  // Stable function reference
  const handleClick = useCallback((id) => {
    console.log('Clicked:', id);
  }, []);
  
  return <ChildComponent onClick={handleClick} />;
}
```

---

## Image Optimization

### Best Practices
1. **Use modern formats** (WebP, AVIF when possible)
2. **Provide multiple sizes** for responsive images
3. **Lazy load** below-the-fold images
4. **Compress images** before uploading

### Lazy Loading Images
```jsx
<img
  src="/image.jpg"
  alt="Description"
  loading="lazy"  // Native lazy loading
  decoding="async"
/>
```

### Responsive Images
```jsx
<img
  srcSet="
    /image-400w.jpg 400w,
    /image-800w.jpg 800w,
    /image-1200w.jpg 1200w
  "
  sizes="(max-width: 600px) 400px, (max-width: 1000px) 800px, 1200px"
  src="/image-800w.jpg"
  alt="Description"
/>
```

---

## List Virtualization

For large lists (100+ items), use virtualization:

```jsx
import { FixedSizeList } from 'react-window';

function VirtualizedList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );
  
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
```

> **Note:** react-window is not currently installed. Add if needed for large lists.

---

## Bundle Analysis

Analyze bundle size:

```bash
# No analyser is configured. To add one:
npm install -D rollup-plugin-visualizer
# then add visualizer() to the plugins in vite.config.ts and run
npm run build
```

### Keep Bundle Small
- ✅ Import only what you need
- ✅ Use tree-shakeable libraries
- ✅ Lazy load heavy components
- ✅ Check bundle size before adding dependencies

```jsx
// Good - named imports
import { useState, useEffect } from 'react';
import { Button } from './ui/Button';

// Bad - imports entire library
import * as React from 'react';
import * as Icons from 'lucide-react';
```

---

## API Performance

### Debounce Search Inputs
```jsx
import { useState, useMemo } from 'react';
import debounce from 'lodash/debounce'; // lodash is not installed; add it or use a timeout

function SearchInput({ onSearch }) {
  const [value, setValue] = useState('');
  
  const debouncedSearch = useMemo(
    () => debounce(onSearch, 300),
    [onSearch]
  );
  
  const handleChange = (e) => {
    setValue(e.target.value);
    debouncedSearch(e.target.value);
  };
  
  return <input value={value} onChange={handleChange} />;
}
```

### Batch API Requests
```jsx
// Instead of multiple calls
const [users, posts, comments] = await Promise.all([
  fetchUsers(),
  fetchPosts(),
  fetchComments(),
]);
```

---

## Loading States

### Skeleton Loaders
```jsx
function CardSkeleton() {
  return (
    <div className="animate-pulse">
      <div className="h-4 bg-[var(--bg-secondary)] rounded w-3/4 mb-2"></div>
      <div className="h-4 bg-[var(--bg-secondary)] rounded w-1/2"></div>
    </div>
  );
}

function DataCard({ isLoading, data }) {
  if (isLoading) return <CardSkeleton />;
  return <ActualCard data={data} />;
}
```

---

## Performance Checklist

- [ ] Routes are lazy loaded
- [ ] Heavy components are lazy loaded
- [ ] Images are optimized and lazy loaded
- [ ] Expensive calculations are memoized
- [ ] Large lists use virtualization
- [ ] API calls are debounced where appropriate
- [ ] Bundle size is monitored
- [ ] Loading states prevent layout shifts

---

*Document maintained by AskAideAI Development Team*
