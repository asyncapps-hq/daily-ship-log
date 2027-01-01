# Daily ship log

Append-only craft tips (Asia/Kuala_Lumpur calendar days). One entry per day.

<!-- entries below -->
## 2026-08-03

- **playwright:** Sandbox HOME / state dirs in e2e so a suite never wipes a developer machine.
## 2026-08-04

- **playwright:** Upload HTML report + traces only on failure — cheap when green, useful when red.
## 2026-08-05

- **smoke:** Smoke after every meaningful deploy: one happy path beats zero confidence.
## 2026-08-06

- **smoke:** Smoke should fail loud and finish fast — under a few minutes or it will be skipped.
## 2026-08-07

- **a11y:** Icon-only buttons need an accessible name (aria-label) or they announce as “button”.
## 2026-08-08

- **a11y:** Use focus-visible rings — outline:none without a replacement breaks keyboard users.
## 2026-08-09

- **a11y:** Heading levels should increase by one; skip h2→h4 and axe will flag it.
## 2026-08-10

- **a11y:** WCAG AA needs ~4.5:1 for normal text — white on soft pink often fails.
## 2026-08-11

- **a11y:** aria-expanded on menu toggles tells AT whether the drawer is open.
## 2026-08-12

- **a11y:** Every document needs a non-empty title — Next metadata.title is the easy fix.
## 2026-08-13

- **a11y:** Skip-to-content links are WCAG 2.4.1 — first focusable, visible on focus.
## 2026-08-14

- **delivery:** Shortest path that works first; abstractions wait for a second real caller.
## 2026-08-15

- **delivery:** Fix root cause in the shared function, not a guard in every caller.
## 2026-08-16

- **delivery:** Leave one runnable check behind non-trivial logic — future you will thank you.
## 2026-08-17

- **delivery:** Cut speculative features — YAGNI is a delivery speed multiplier.
## 2026-08-18

- **delivery:** plan → build with AI → verify → smoke → ship.
## 2026-08-19

- **ai:** AI drafts faster when the acceptance check is already written.
## 2026-08-20

- **ai:** Ask the model for the smallest diff that passes the failing test.
## 2026-08-21

- **ai:** Review AI output like a junior PR — trust boundaries and a11y still need humans.
## 2026-08-22

- **ai:** Keep prompts tied to repo patterns; re-implementing helpers wastes tokens and time.
## 2026-08-23

- **debug:** Reproduce → isolate shared path → fix once → re-run smoke + e2e.
## 2026-08-24

- **debug:** Flakes that vanish with retries still need a root cause before you ship.
## 2026-08-25

- **debug:** Log the invariant you care about, not every intermediate variable.
## 2026-08-26

- **ci:** Schedules only read the default branch — merge the workflow before you wait on cron.
## 2026-08-27

- **ci:** Idempotent jobs: second run same day should no-op, not double-commit.
## 2026-08-28

- **playwright:** Prefer getByRole / getByLabel over CSS selectors so tests track user-visible UI.
## 2026-08-29

- **playwright:** Assert state before screenshots — a blank failure page can still produce a green PNG.
## 2026-08-30

- **playwright:** Use webServer + baseURL in config so CI and local share one entry point.
## 2026-08-31

- **playwright:** trace: on-first-retry beats always-on traces for signal vs artifact bloat.
## 2026-09-01

- **playwright:** Keep e2e workers low when tests share one server or database — races fake flakes.
## 2026-09-02

- **playwright:** Sandbox HOME / state dirs in e2e so a suite never wipes a developer machine.
## 2026-09-03

- **playwright:** Upload HTML report + traces only on failure — cheap when green, useful when red.
## 2026-09-04

- **smoke:** Smoke after every meaningful deploy: one happy path beats zero confidence.
## 2026-09-05

- **smoke:** Smoke should fail loud and finish fast — under a few minutes or it will be skipped.
## 2026-09-06

- **a11y:** Icon-only buttons need an accessible name (aria-label) or they announce as “button”.
## 2026-09-07

- **a11y:** Use focus-visible rings — outline:none without a replacement breaks keyboard users.
## 2026-09-08

- **a11y:** Heading levels should increase by one; skip h2→h4 and axe will flag it.
## 2026-09-09

- **a11y:** WCAG AA needs ~4.5:1 for normal text — white on soft pink often fails.
## 2026-09-10

- **a11y:** aria-expanded on menu toggles tells AT whether the drawer is open.
## 2026-09-11

- **a11y:** Every document needs a non-empty title — Next metadata.title is the easy fix.
## 2026-09-12

- **a11y:** Skip-to-content links are WCAG 2.4.1 — first focusable, visible on focus.
## 2026-09-13

- **delivery:** Shortest path that works first; abstractions wait for a second real caller.
## 2026-09-14

- **delivery:** Fix root cause in the shared function, not a guard in every caller.
## 2026-09-15

- **delivery:** Leave one runnable check behind non-trivial logic — future you will thank you.
## 2026-09-16

- **delivery:** Cut speculative features — YAGNI is a delivery speed multiplier.
## 2026-09-17

- **delivery:** plan → build with AI → verify → smoke → ship.
## 2026-09-18

- **ai:** AI drafts faster when the acceptance check is already written.
## 2026-09-19

- **ai:** Ask the model for the smallest diff that passes the failing test.
## 2026-09-20

- **ai:** Review AI output like a junior PR — trust boundaries and a11y still need humans.
## 2026-09-21

- **ai:** Keep prompts tied to repo patterns; re-implementing helpers wastes tokens and time.
## 2026-09-22

- **debug:** Reproduce → isolate shared path → fix once → re-run smoke + e2e.
## 2026-09-23

- **debug:** Flakes that vanish with retries still need a root cause before you ship.
## 2026-09-24

- **debug:** Log the invariant you care about, not every intermediate variable.
## 2026-09-25

- **ci:** Schedules only read the default branch — merge the workflow before you wait on cron.
## 2026-09-26

- **ci:** Idempotent jobs: second run same day should no-op, not double-commit.
## 2026-09-27

- **playwright:** Prefer getByRole / getByLabel over CSS selectors so tests track user-visible UI.
## 2026-09-28

- **playwright:** Assert state before screenshots — a blank failure page can still produce a green PNG.
## 2026-09-29

- **playwright:** Use webServer + baseURL in config so CI and local share one entry point.
## 2026-09-30

- **playwright:** trace: on-first-retry beats always-on traces for signal vs artifact bloat.
## 2026-10-01

- **playwright:** Keep e2e workers low when tests share one server or database — races fake flakes.
## 2026-10-02

- **playwright:** Sandbox HOME / state dirs in e2e so a suite never wipes a developer machine.
## 2026-10-03

- **playwright:** Upload HTML report + traces only on failure — cheap when green, useful when red.
## 2026-10-04

- **smoke:** Smoke after every meaningful deploy: one happy path beats zero confidence.
## 2026-10-05

- **smoke:** Smoke should fail loud and finish fast — under a few minutes or it will be skipped.
## 2026-10-06

- **a11y:** Icon-only buttons need an accessible name (aria-label) or they announce as “button”.
## 2026-10-07

- **a11y:** Use focus-visible rings — outline:none without a replacement breaks keyboard users.
## 2026-10-08

- **a11y:** Heading levels should increase by one; skip h2→h4 and axe will flag it.
## 2026-10-09

- **a11y:** WCAG AA needs ~4.5:1 for normal text — white on soft pink often fails.
## 2026-10-10

- **a11y:** aria-expanded on menu toggles tells AT whether the drawer is open.
## 2026-10-11

- **a11y:** Every document needs a non-empty title — Next metadata.title is the easy fix.
## 2026-10-12

- **a11y:** Skip-to-content links are WCAG 2.4.1 — first focusable, visible on focus.
## 2026-10-13

- **delivery:** Shortest path that works first; abstractions wait for a second real caller.
## 2026-10-14

- **delivery:** Fix root cause in the shared function, not a guard in every caller.
## 2026-10-15

- **delivery:** Leave one runnable check behind non-trivial logic — future you will thank you.
## 2026-10-16

- **delivery:** Cut speculative features — YAGNI is a delivery speed multiplier.
## 2026-10-17

- **delivery:** plan → build with AI → verify → smoke → ship.
## 2026-10-18

- **ai:** AI drafts faster when the acceptance check is already written.
## 2026-10-19

- **ai:** Ask the model for the smallest diff that passes the failing test.
## 2026-10-20

- **ai:** Review AI output like a junior PR — trust boundaries and a11y still need humans.
## 2026-10-21

- **ai:** Keep prompts tied to repo patterns; re-implementing helpers wastes tokens and time.
## 2026-10-22

- **debug:** Reproduce → isolate shared path → fix once → re-run smoke + e2e.
## 2026-10-23

- **debug:** Flakes that vanish with retries still need a root cause before you ship.
## 2026-10-24

- **debug:** Log the invariant you care about, not every intermediate variable.
## 2026-10-25

- **ci:** Schedules only read the default branch — merge the workflow before you wait on cron.
## 2026-10-26

- **ci:** Idempotent jobs: second run same day should no-op, not double-commit.
## 2026-10-27

- **playwright:** Prefer getByRole / getByLabel over CSS selectors so tests track user-visible UI.
## 2026-10-28

- **playwright:** Assert state before screenshots — a blank failure page can still produce a green PNG.
## 2026-10-29

- **playwright:** Use webServer + baseURL in config so CI and local share one entry point.
## 2026-10-30

- **playwright:** trace: on-first-retry beats always-on traces for signal vs artifact bloat.
## 2026-10-31

- **playwright:** Keep e2e workers low when tests share one server or database — races fake flakes.
## 2026-11-01

- **playwright:** Sandbox HOME / state dirs in e2e so a suite never wipes a developer machine.
## 2026-11-02

- **playwright:** Upload HTML report + traces only on failure — cheap when green, useful when red.
## 2026-11-03

- **smoke:** Smoke after every meaningful deploy: one happy path beats zero confidence.
## 2026-11-04

- **smoke:** Smoke should fail loud and finish fast — under a few minutes or it will be skipped.
## 2026-11-05

- **a11y:** Icon-only buttons need an accessible name (aria-label) or they announce as “button”.
## 2026-11-06

- **a11y:** Use focus-visible rings — outline:none without a replacement breaks keyboard users.
## 2026-11-07

- **a11y:** Heading levels should increase by one; skip h2→h4 and axe will flag it.
## 2026-11-08

- **a11y:** WCAG AA needs ~4.5:1 for normal text — white on soft pink often fails.
## 2026-11-09

- **a11y:** aria-expanded on menu toggles tells AT whether the drawer is open.
## 2026-11-10

- **a11y:** Every document needs a non-empty title — Next metadata.title is the easy fix.
## 2026-11-11

- **a11y:** Skip-to-content links are WCAG 2.4.1 — first focusable, visible on focus.
## 2026-11-12

- **delivery:** Shortest path that works first; abstractions wait for a second real caller.
## 2026-11-13

- **delivery:** Fix root cause in the shared function, not a guard in every caller.
## 2026-11-14

- **delivery:** Leave one runnable check behind non-trivial logic — future you will thank you.
## 2026-11-15

- **delivery:** Cut speculative features — YAGNI is a delivery speed multiplier.
## 2026-11-16

- **delivery:** plan → build with AI → verify → smoke → ship.
## 2026-11-17

- **ai:** AI drafts faster when the acceptance check is already written.
## 2026-11-18

- **ai:** Ask the model for the smallest diff that passes the failing test.
## 2026-11-19

- **ai:** Review AI output like a junior PR — trust boundaries and a11y still need humans.
## 2026-11-20

- **ai:** Keep prompts tied to repo patterns; re-implementing helpers wastes tokens and time.
## 2026-11-21

- **debug:** Reproduce → isolate shared path → fix once → re-run smoke + e2e.
## 2026-11-22

- **debug:** Flakes that vanish with retries still need a root cause before you ship.
## 2026-11-23

- **debug:** Log the invariant you care about, not every intermediate variable.
## 2026-11-24

- **ci:** Schedules only read the default branch — merge the workflow before you wait on cron.
## 2026-11-25

- **ci:** Idempotent jobs: second run same day should no-op, not double-commit.
## 2026-11-26

- **playwright:** Prefer getByRole / getByLabel over CSS selectors so tests track user-visible UI.
## 2026-11-27

- **playwright:** Assert state before screenshots — a blank failure page can still produce a green PNG.
## 2026-11-28

- **playwright:** Use webServer + baseURL in config so CI and local share one entry point.
## 2026-11-29

- **playwright:** trace: on-first-retry beats always-on traces for signal vs artifact bloat.
## 2026-11-30

- **playwright:** Keep e2e workers low when tests share one server or database — races fake flakes.
## 2026-12-01

- **playwright:** Sandbox HOME / state dirs in e2e so a suite never wipes a developer machine.
## 2026-12-02

- **playwright:** Upload HTML report + traces only on failure — cheap when green, useful when red.
## 2026-12-03

- **smoke:** Smoke after every meaningful deploy: one happy path beats zero confidence.
## 2026-12-04

- **smoke:** Smoke should fail loud and finish fast — under a few minutes or it will be skipped.
## 2026-12-05

- **a11y:** Icon-only buttons need an accessible name (aria-label) or they announce as “button”.
## 2026-12-06

- **a11y:** Use focus-visible rings — outline:none without a replacement breaks keyboard users.
## 2026-12-07

- **a11y:** Heading levels should increase by one; skip h2→h4 and axe will flag it.
## 2026-12-08

- **a11y:** WCAG AA needs ~4.5:1 for normal text — white on soft pink often fails.
## 2026-12-09

- **a11y:** aria-expanded on menu toggles tells AT whether the drawer is open.
## 2026-12-10

- **a11y:** Every document needs a non-empty title — Next metadata.title is the easy fix.
## 2026-12-11

- **a11y:** Skip-to-content links are WCAG 2.4.1 — first focusable, visible on focus.
## 2026-12-12

- **delivery:** Shortest path that works first; abstractions wait for a second real caller.
## 2026-12-13

- **delivery:** Fix root cause in the shared function, not a guard in every caller.
## 2026-12-14

- **delivery:** Leave one runnable check behind non-trivial logic — future you will thank you.
## 2026-12-15

- **delivery:** Cut speculative features — YAGNI is a delivery speed multiplier.
## 2026-12-16

- **delivery:** plan → build with AI → verify → smoke → ship.
## 2026-12-17

- **ai:** AI drafts faster when the acceptance check is already written.
## 2026-12-18

- **ai:** Ask the model for the smallest diff that passes the failing test.
## 2026-12-19

- **ai:** Review AI output like a junior PR — trust boundaries and a11y still need humans.
## 2026-12-20

- **ai:** Keep prompts tied to repo patterns; re-implementing helpers wastes tokens and time.
## 2026-12-21

- **debug:** Reproduce → isolate shared path → fix once → re-run smoke + e2e.
## 2026-12-22

- **debug:** Flakes that vanish with retries still need a root cause before you ship.
## 2026-12-23

- **debug:** Log the invariant you care about, not every intermediate variable.
## 2026-12-24

- **ci:** Schedules only read the default branch — merge the workflow before you wait on cron.
## 2026-12-25

- **ci:** Idempotent jobs: second run same day should no-op, not double-commit.
## 2026-12-26

- **playwright:** Prefer getByRole / getByLabel over CSS selectors so tests track user-visible UI.
## 2026-12-27

- **playwright:** Assert state before screenshots — a blank failure page can still produce a green PNG.
## 2026-12-28

- **playwright:** Use webServer + baseURL in config so CI and local share one entry point.
## 2026-12-29

- **playwright:** trace: on-first-retry beats always-on traces for signal vs artifact bloat.
## 2026-12-30

- **playwright:** Keep e2e workers low when tests share one server or database — races fake flakes.
## 2026-12-31

- **playwright:** Sandbox HOME / state dirs in e2e so a suite never wipes a developer machine.
## 2027-01-01

- **playwright:** Assert state before screenshots — a blank failure page can still produce a green PNG.
## 2027-01-02

- **playwright:** Use webServer + baseURL in config so CI and local share one entry point.

