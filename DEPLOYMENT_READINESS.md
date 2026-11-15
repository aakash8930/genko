# Sora deployment readiness and remaining work

## Executive summary

**Current status: early-stage, usable learning prototype; not yet ready for an
unqualified public launch.** The repository contains a small, working Japanese
lesson experience, guest and Supabase account flows, browser-local progress,
an initial Supabase schema, a lightweight Express API, and automated tests.
There is no admin/content-management interface, no production deployment or
operations configuration in the repository, and no end-to-end verification
against the live Supabase project.

The checks run for this review passed:

- `npm test`: 15 tests passed.
- `npm run build`: Vite production build succeeded.
- Installed top-level packages satisfy the manifest's version ranges.

Those checks establish that the current code builds and its mock/unit-level
flows pass. They do **not** establish that the deployed database, email,
authentication, backups, hosting, security controls, or user experience work
under real-world conditions.

## Learning-platform product readiness — the largest gap

The main product gap is not the choice of frontend framework or the number of
infrastructure components. Sora currently demonstrates a learning flow, but it
does not yet offer a substantial, validated learning experience that can
support sustained daily use. There is one Japanese beginner course with five
remote lessons and a three-lesson built-in offline fallback. Lessons primarily
present material followed by one multiple-choice question. Review is available,
but review results/history are not persisted.

Before expanding to more subjects or investing in extensive gamification,
define and validate one complete course experience:

1. **Choose the learner and outcome.** Specify who the first course serves and
   what learners should be able to understand or do when they finish.
2. **Design a coherent curriculum.** Map units, lesson sequence, learning
   objectives, prerequisites, practice, and completion criteria. Make the
   number and length of lessons support a meaningful course rather than a
   prototype-sized sample.
3. **Strengthen practice and retention.** Include appropriate variation and
   feedback in exercises, and revisit material over time. Persist review
   history or scores only where they help learners or improve instruction.
4. **Give learners a useful return path.** Make it easy to resume, understand
   what is next, and see meaningful progress. Treat streaks and reminders as
   optional tools to support learning—not substitutes for it.
5. **Validate with real learners.** Observe whether learners understand the
   material, can resume later, and retain it. Use evidence and feedback to
   decide what to improve next.

Content operations are the next connected gap: the current course is seeded
through SQL migrations, and there is no staff-facing content-authoring or
publishing interface. Manual, controlled updates may be sufficient for a small
pilot. If publishing becomes frequent, build a staff workflow for drafting,
reviewing, publishing, correcting, and auditing content, with server-enforced
staff permissions. Do not solve this by granting course-write access to
ordinary browser clients.

**Recommended product sequence:** validate one complete course and its
learning loop; test it with learners; improve based on observed outcomes; then
decide whether additional courses, persistent review, reminders, or richer
content administration are warranted. More subjects, elaborate gamification,
or a framework change are not the first priority until the initial course
demonstrates learner value.

## What exists today

- **Frontend:** static HTML/CSS and browser JavaScript bundled with Vite. It has
  a landing page, a Japanese beginner course, lesson/quiz/review flows, account
  dialogs, a responsive layout, focus-visible styling, and reduced-motion CSS.
- **Backend:** Express serves `/api/health`, public Supabase configuration,
  and a published-course lesson endpoint. In production it also serves `dist`.
  The health endpoint reports configuration, not database reachability.
- **Authentication:** Supabase email/password sign-up and sign-in, email-code
  confirmation, password recovery, and sign-out are implemented in the browser.
- **Learning data:** three initial Japanese lessons plus two more seeded in
  migrations. The UI can use built-in lessons when remote loading fails.
- **Progress:** guests save progress in browser storage. Signed-in progress is
  stored per account in Supabase and can be synchronized/imported explicitly.
- **Database:** courses, lessons, and lesson-progress tables with RLS policies
  are defined in SQL migrations. Published course content is publicly readable;
  learner progress policies are scoped to the authenticated user.
- **Tests:** Node test-runner tests cover data validation, auth flow with a
  mock, local progress migration, parts of the learning flow, and API responses.

## Priority 0 — complete before any public deployment

- [ ] **Confirm the production Supabase state.** Verify that all repository
  migrations and seed rows are present in the intended project, in the intended
  order. The README says the schema/content were applied, but this review did
  not connect to or inspect the live project. Verify production RLS behavior
  using anonymous, authenticated, and cross-account test users.
- [ ] **Configure production auth email.** Configure custom SMTP and a verified
  sender; test sign-up confirmation, resend, recovery, expired/invalid codes,
  and password update using real email delivery. Confirm the production Site
  URL and redirect allowlist for any redirect-based flows. Do not rely on
  Supabase's restricted default email service for public delivery.
- [ ] **Set up deployment and runtime configuration.** Select and document the
  host, build/release process, domain, TLS, supported Node runtime (the package
  requires Node `>=20`), environment variables, health checks, and rollback
  procedure. Test the exact production command (`npm run build` followed by
  `npm start`) in the target environment.
- [ ] **Verify secret handling.** Keep `.env` out of version control and use
  the host's secret manager for runtime configuration. Only a Supabase
  publishable/legacy anon key may be exposed to the browser; never deploy a
  service-role or secret key there. Rotate any credential if one is ever
  found in tracked history. The local `.env` was deliberately not opened as
  part of this review.
- [ ] **Review database access policies.** Test that anonymous users can read
  only published content, a learner cannot read or alter another learner's
  progress, and no client can write course/lesson content. Confirm the progress
  insert policy and foreign-key behavior remain appropriately constrained as
  content and roles grow.
- [ ] **Run real end-to-end release tests.** Exercise guest learning, sign-up,
  confirmation, sign-in, sign-out, recovery, progress synchronization across
  two devices/browsers, guest import, offline/reconnect, and a second account
  against the deployed stack. Include failure cases and verify messages/retry
  behavior.
- [ ] **Publish privacy and user-support information.** Explain what account
  and learning-progress data is collected, where it is stored, retention,
  deletion, and how users can contact support. Decide whether account deletion
  and data export are required for launch and provide a working process.
- [ ] **Set up operational visibility and recovery.** Configure application
  and database monitoring/alerts, error reporting, uptime checks, log
  retention, backup/restore expectations, and a tested recovery procedure.
  Avoid logging passwords, tokens, or other sensitive authentication data.
- [ ] **Check the production dependency/security posture.** Review direct and
  transitive dependency advisories, update intentionally, and repeat tests/build
  after updates. No dependency vulnerability scan or penetration test was run
  in this repository review.

## Priority 1 — required for a reliable daily-user launch

- [ ] **Automate verification in CI.** Run tests and the production build on
  every pull request; add a deployment smoke test. There is currently no CI
  workflow or lint/type-check script in the repository.
- [ ] **Add browser-level end-to-end coverage.** The existing tests use mocked
  Supabase clients and jsdom; they do not prove browser behavior with real
  Supabase auth/database services, email, or hosting.
- [ ] **Test accessibility and supported devices.** Verify keyboard-only
  operation, focus order and restoration in both dialogs, screen-reader
  announcements, contrast, zoom/reflow, Japanese text/font rendering, and
  mobile Safari/Chrome and desktop browsers. Fix any issues found. Existing
  responsive and reduced-motion styles are a good baseline, not a completed
  accessibility certification.
- [ ] **Add abuse and resilience controls where needed.** Define request and
  auth limits, upstream timeout/retry behavior, and protection from abusive
  traffic. Consider standard production security headers (including a carefully
  tested Content Security Policy) and ensure the deployment proxy/server
  configuration is secure.
- [ ] **Make content updates operationally safe.** Document how content is
  authored, reviewed, validated, migrated, published, and rolled back. Preserve
  stable lesson IDs because saved progress references them. Test migrations on
  a staging copy and verify backup recovery before production schema changes.
- [ ] **Decide on content administration.** No admin UI or content-management
  API exists. Either explicitly accept manual Supabase dashboard/SQL operations
  for the small initial course, with controlled access and a documented
  procedure, or build an authenticated staff-only workflow before frequent
  content publishing. Do not add client-side write access to course tables.
- [ ] **Define the initial course's learning outcome and curriculum.** Treat
  the current five remote lessons (three in the offline fallback) as prototype
  content, not a complete course. Specify the target learner, measurable
  outcome, unit/lesson sequence, and completion criteria before broadening the
  catalog.
- [ ] **Clarify product and support behavior.** Confirm the intended account
  requirements, guest-to-account transition, duplicate progress handling,
  support contact, and service-unavailable experience. The remote learning
  path currently has five lessons, while its offline built-in fallback has
  three; keep this difference and course scope clear in product copy.

## Priority 2 — scalability and product growth

- [ ] **Measure before scaling.** Establish baseline page-load, API/database
  latency, error rate, concurrent-user capacity, and Supabase usage/cost limits.
  Set alert thresholds and a capacity plan based on actual usage.
- [ ] **Scale content and progress querying.** Add pagination or bounded queries
  if courses/progress grow, appropriate database indexes for measured query
  patterns, and clear cache/invalidation rules for published content.
- [ ] **Harden synchronization for unreliable networks.** Add visible sync
  states, bounded retries/backoff, conflict rules, duplicate/out-of-order
  request handling, and automated multi-device/offline tests. Define behavior
  for content removal or lesson-ID changes.
- [ ] **Build staff roles and auditability if administration is added.** Define
  least-privilege roles, server-enforced authorization, draft/review/publish
  controls, audit logs, and tests for unauthorized access. The current app has
  no role model or staff-facing interface.
- [ ] **Improve practice and retention based on learner evidence.** The current
  lesson flow mainly presents content followed by one multiple-choice check;
  review is a lightweight session and does not persist scores or history.
  Evaluate varied exercises, feedback, and spaced review with learners before
  selecting features such as audio/pronunciation or persistent history.
- [ ] **Improve the learner return path.** Make resume, the next learning step,
  and meaningful progress clear. Consider goals, reminders, or streaks only
  after validating that they support the course's learning outcome.
- [ ] **Plan growth beyond one course.** Generalize course selection, content
  validation, lesson types, localization, and analytics deliberately instead
  of scaling the current Japanese-specific UI by duplicating screens. Add
  subjects after the initial course and learning loop are validated.

## Security and architecture observations

- Supabase's publishable key is intended to be public; the database's RLS
  policies are the actual access boundary. Verify those policies against the
  live project before launch.
- The Express API uses the public key and serves public lesson content; no
  privileged content-writing endpoint is present. That is a sound small
  starting point, but it does not provide content administration.
- The frontend inserts lesson text into HTML templates. Remote lesson content
  is validated and escaped in `learning-data.js`; retain this boundary and add
  tests if the content model or rendering paths change.
- `vite.config.js` sets `allowedHosts: true` and binds the dev server to all
  interfaces. This is a development-server setting, not a production Express
  setting; restrict it to expected hosts if the dev server may be reachable
  from an untrusted network.
- The project has no application-level staff authorization, rate limiting,
  security-header configuration, structured monitoring, or automated security
  scan configured in the repository. Which controls are required depends on
  the hosting platform and deployment exposure.
- Account progress is cached in browser local storage. Explain this to users,
  test shared-device sign-out behavior, and establish retention/deletion
  expectations.

## Compatibility and maintenance notes

- `package.json` declares Node `>=20`; pin the deployment runtime to a tested
  supported LTS release and keep local/CI/production aligned.
- The installed package versions observed in this workspace satisfy the
  declared ranges (including Vite 6 and Express 4). Keep the lockfile committed
  and use reproducible installs in CI/deployment.
- This is a framework-free browser app, not a React/Vue application. Vite
  builds static assets; Express is the production web/API process; Supabase
  supplies hosted Postgres and Auth. Keep API and browser configuration
  consistent across environments.
- `npm test` and `npm run build` are the only defined verification scripts;
  linting, type-checking, coverage thresholds, browser automation, and CI are
  not configured.

## Files and scope reviewed

Reviewed the tracked application, server, test, configuration, documentation,
and Supabase migration files. Installed dependencies and generated build output
were excluded. `.env` was not read. This is a repository-based readiness
assessment, not a live-service audit, formal penetration test, legal review,
or guarantee that production configuration is secure.
