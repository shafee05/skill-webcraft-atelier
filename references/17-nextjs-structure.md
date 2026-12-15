# Next.js Structure

Copyright (c) 2026 Mohammad Shafee.

Structure a Next.js site so pages stay fast, components stay findable,
and the next person (often you, three months later) can change one
thing without breaking three others.

## Folders that explain themselves

- Routes live in the app directory, one folder per route, with the
  page file doing as little as possible: fetch data, compose sections,
  pass props. Logic hides in components and helpers, not in pages.
- Shared building blocks sit in a components folder grouped by job:
  layout (nav, footer), sections (hero, pricing), ui (button, card).
  A component used by one page only lives beside that page until a
  second page needs it.
- Design tokens, site constants and copy that repeats (name, links,
  contact) each have one home file. Changing the phone number should
  be a one-line edit, never a search across twenty files.

## Server first, client where it earns it

- Render on the server by default. Add client interactivity only to
  the smallest piece that needs it: the menu toggle, the form, the
  animated counter — not the whole page around them.
- Every client component is JavaScript the visitor downloads. Before
  marking one, ask what breaks if it stays static. Often nothing does.
- Data fetching happens where the data is used, on the server, with
  loading and error states designed — a skeleton that matches the
  final shape, and an error message that says what to do next.
- Secrets never reach the browser: keys stay in server code and
  environment variables, and anything sent to the client is assumed
  public.

## Routing, metadata and sharing

- Each route sets its own title and description; a shared template
  keeps the site name consistent without repeating it by hand.
- Dynamic routes handle the missing case deliberately: a real
  not-found page with a way back, not a blank screen or a crash.
- Images go through the framework image component with explicit
  sizes, so layout does not jump while they load.
- Links between pages use the framework link component; external
  links say so where it matters and open safely.

## Build hygiene

- The production build must pass clean before deploy: no ignored
  type errors, no suppressed lint warnings left "for later".
- Bundle size is watched per route. A page that suddenly doubles
  usually imported a heavy library for a small job; replace it or
  load it lazily.
- Environment differences (local, preview, production) come from
  configuration, never from edited code. If it only works on your
  machine, it does not work.

## Failure handling

- Page works locally, breaks in production: check environment
  variables and case-sensitive file names first; they cause most
  of these.
- Hydration mismatch warnings: something renders differently on
  server and client, usually dates, random values or browser-only
  data. Render it after mount or make it deterministic.
- Slow first load on one route: look for client components that
  could be server components and images served far larger than
  displayed.

## Verification gate

- [ ] Pages compose sections; logic lives in components and helpers
- [ ] Client components are the smallest pieces that need interaction
- [ ] Each route has its own title, description and not-found path
- [ ] No secrets in client code; configuration via environment
- [ ] Production build passes clean; per-route bundle size sane
