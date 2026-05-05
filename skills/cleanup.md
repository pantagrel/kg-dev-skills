# Cleanup Skill

Before pushing any commit, verify:

## Imports
- No unused imports (`Link`, `useState`, `useRef`, `useEffect` etc)
- Every import is actually referenced in the JSX or logic below

## Variables
- No declared variables that are never read
- No leftover calculated values from previous implementations

## Dead code
- No commented-out JSX blocks older than the current session
- No fallback/placeholder logic that's been superseded

## Quick check command
Run before every push:
cd app && npx tsc --noEmit && npx next lint

This surfaces unused vars and type errors before Vercel does.

## The rule
If `npx next lint` passes locally, Vercel will compile.
If it fails locally, don't push.