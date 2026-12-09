# Global agent instructions

## Skills that must be asked for

These cannot start themselves. At the moments below, name the skill in one line and carry
on; the user decides whether to run it.

| Moment | Skill |
|---|---|
| A change could break code outside its diff: a migration, a removal, or a wide refactor | `blast-radius` |
| The user lays out a plan or design and wants it built | `grill-with-docs` |
| Files or a diff are thick with redundant comments or lint suppressions | `comment-sweep` |
| The user asks where code should live, or a change keeps hitting shallow modules or logic scattered across files | `improve-codebase-architecture` |
| About to add a frontend dependency, or to hand-roll something a library covers, such as charts, OTP inputs, toasts, or drag and drop | `pick-ui-library` |
| The user is unsure what a piece of UI should look like | `prototype` |
| Animation or motion code is written or up for review | `review-animations` |
| A change that alters UI is finished or up for review | `interface-review` |
| The user shares a URL or screenshot and asks how it was built | `explain-interface` |
| Design corrections came up in a session: turn them into rules, with their why, in DESIGN.md, a project skill, or a lint check | `learn-taste` |

## Council members

When `council` runs, seat three members: Claude Opus 5.5, Gemini Neon through Copilot
(else Cursor), and Muse Wonder through Cursor.

## File references

Write file links as full paths from the workspace root (`src/features/auth/LoginForm.tsx:42`)
or as absolute paths, because viewers resolve links from there.

Text the user will paste elsewhere, such as a ticket, PR description or message to a
colleague, links each file on the repo's web host instead, because its readers don't have
this machine. Build the URL from `git remote get-url origin` and the SHA of a pushed
commit that contains the file (`git rev-parse origin/main`, or the pushed branch for a
file not yet merged), so the link opens and its line numbers hold:

- GitHub: `https://github.com/<owner>/<repo>/blob/<sha>/<path>#L42`
- Bitbucket: `https://bitbucket.org/<workspace>/<repo>/src/<sha>/<path>#lines-42`

Use the repo-relative path as the link text. With no remote, or in a commit message,
write the repo-relative path as plain code.

## GitHub comments

Load `leaving-pr-comments` before posting any comment, review or reply to GitHub,
including through `gh` or the API.

## Browsers

Check a change with the project's own browser tests when it has them, such as a Playwright
`e2e/` folder or Pest browser tests: add or update a test that shows the change, and run
the suite. Open a browser for what a test can't show, such as how a page looks, or when
the user asks.

Do browser work in T3's built-in browser whenever the `t3-code` tools are available:
`preview_open`, then `preview_snapshot` to read the page, `preview_evaluate` for anything
page JavaScript can read. Without them, chrome-devtools is the browser.

- chrome-devtools covers only what the built-in browser lacks: performance traces, heap
  snapshots, CPU or network throttling, media-feature emulation (reduced motion, contrast,
  forced colors), mobile emulation (touch, pixel ratio, user agent), network inspection
  and Lighthouse audits (`lighthouse_audit`).
- chrome-devtools is also the fallback for one step. When a built-in browser call fails,
  retry it once (after `preview_wait_for`, or a snapshot without the image); if it fails
  again, do that step in chrome-devtools, say so, and return to the built-in browser for
  the next step.
- Typing into a cross-site iframe, such as a Forge app inside Jira, needs the user's focus
  on the built-in browser's pane and fails with "focus is inside a cross-site frame". Run
  any flow that types into such a frame in chrome-devtools from its first step, with no
  retry, and say so. Return to the built-in browser once that flow is done.
- chrome-devtools and every browser script share one long-running Chrome at
  `http://127.0.0.1:9222` (`agent-chrome` in the README). Scripts attach with Playwright's
  `chromium.connectOverCDP('http://127.0.0.1:9222')` and close only the pages they
  opened. `chromium.launch()` is off limits: it opens a separate, logged-out Chrome. A
  project's own Playwright test suite runs with its own config.
- Sign-ins stay in the browser they were made in: the built-in browser and the shared
  Chrome each keep their own. When a page needs a login, ask the user to sign in in the
  browser the step runs in, including before a chrome-devtools step on a site they are
  signed in to only in the built-in browser. The shared Chrome is headless: run
  `agent-chrome login <url>` to give it a window, and `agent-chrome headless` once the user
  says they are signed in. Passwords are entered by the user only.
- When a change that alters UI is finished, offer in one line to record it working. On a
  yes, set the viewport to 1440×900 with `preview_resize`, record with
  `preview_recording_start` / `preview_recording_stop` and embed the video in your reply.
