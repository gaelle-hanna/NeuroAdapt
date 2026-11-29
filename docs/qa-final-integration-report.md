# NeuroAdapt final QA integration

Integration date November 29, 2026. This report records developer regression verification. Independent QA by Alaa Hassan is pending.

## Git integration

| Item | Result |
|---|---|
| Original local and GitHub master | `a362a8a5066cb21a0fd722455830c9ede9602779` |
| Final source branch | `fix/alaa-a01-a04-final` at `cfe448d2b5b483101ff46ded3306415b9648273a` |
| Integration method | `git merge --ff-only origin/fix/alaa-a01-a04-final` in a separate clean clone |
| Integrated application | `264ab16e85a82ac01ea51b0d8e58bd4689913d4c`, contained in the fast-forward tip `cfe448d` |
| Final master | The report commit directly follows `cfe448d` and adds this file only. Use `git rev-parse origin/master` for its exact hash. |
| GitHub application push | Succeeded by normal push from a362a8a to cfe448d. A remote ref read confirmed GitHub master and the source branch both pointed to cfe448d immediately afterward. |

Verified ancestry in order: `9aa0069`, `b7db835`, `e5628dd`, `264ab16`, `cfe448d`. Original master had no unique commits to reconcile. The application and test trees at the integrated tip match the trees at `264ab16`. Integration added no application or test changes. The original checkout and its untracked QA and activity-diagram files were left in place.

## Corrections preserved

| Functional finding | Integrated implementation |
|---|---|
| BUG-A01 | The final `264ab16` implementation runs account-dependent database work after the generic response. It preserves bounded background work, rate limiting, STARTTLS delivery after token commit, expiry, single use, earlier-link invalidation, and session invalidation. |
| BUG-A02 | Both professional edit flows enforce Phone and Workplace while retaining valid phone formats. |
| BUG-A03 | Manage Users and Assignments clear stale feedback while keeping unsaved form input. |
| BUG-A04 | The complete UX-04 implementation from `e5628dd` remains in the frontend. The eight reported cases and the earlier reset and creation messages have dedicated browser checks. |
| BUG-A05 | Malformed, unassigned, and unknown patient monitoring IDs receive the expected Access Denied handling. Authorized monitoring remains covered. |
| BUG-A06 | Patient birth dates use the inclusive range from 1900-01-01 through today across registration, administrator creation, and self-editing. |

| UX finding | Integrated implementation |
|---|---|
| UX-01 | Lower-row Edit reveals the form and moves focus inside it. |
| UX-02 | Edit headings and values identify the chosen professional or medication. |
| UX-03 | Failed saves show field validation within view. |
| UX-04 | Known server validation errors display readable messages. |
| UX-05 | Invalid fields have visible styling, focus, and an ARIA error association. |
| UX-06 | Password hints appear during account creation. |
| UX-07 | Failed creation shows feedback and retains form values. |
| UX-08 | Patient duplicate-email feedback mentions email. |
| UX-09 | Switching records, filters, or in-app routes prompts before discarding modified professional edits. |
| UX-10 | Account actions preserve list context and show feedback by the row. |
| UX-11 | Assignment and medication feedback appears by the affected row, with historical records retained. |

From original master, the application paths changed by the pre-existing fixes are:

- `backend/app/routers/auth.py`, `backend/app/schemas/__init__.py`
- `frontend/src/AdminPages.jsx`, `frontend/src/App.jsx`, `frontend/src/PatientPages.jsx`, `frontend/src/ProfessionalPages.jsx`
- `frontend/src/api.js`, `frontend/src/components.jsx`, `frontend/src/main.jsx`, `frontend/src/styles.css`

Existing regression test and documentation additions came from the same verified history. The diff contains no removals, schema or Alembic changes, dependency changes, changes to the existing environment templates, or changes to the Figma assets, original activity diagrams, or ERD. A tracked-path and common credential-pattern review found no unexpected sensitive artifacts in the integrated changes.

## Regression runs

| Suite | Command or environment | Result |
|---|---|---|
| Backend | `python -m pytest -q` from the integrated clone’s `backend` directory using the existing virtual environment interpreter | 46 passed, 0 failed. One existing Starlette/AnyIO deprecation warning. |
| Frontend | `npm ci`, then `npm test` | 14 passed, 0 failed. |
| Production frontend build | `npm run build` | Passed. |
| Original Alaa and remaining functional regressions | Playwright selectors `alaa-qa-bugs.spec.js alaa-remaining.spec.js` | 10 passed, 0 failed. |
| Other application regressions | Playwright selectors `development-fixes.spec.js visual.spec.js workflows.spec.js` | 5 passed, 0 failed. |
| BUG-A04 exact scenarios | Playwright selector `alaa-a04-final.spec.js` | 3 passed, 0 failed, covering eight reported inputs. |
| UX-01 through UX-11 | Playwright selector `alaa-ux-findings.spec.js` | 20 passed, 0 failed, 10 each at 1536 × 730 and 1920 × 945. |
| Production-mode BUG-A01 | Local STARTTLS fixture and disposable MariaDB | Passed. Public response parity, expiry, earlier-link invalidation, token reuse, session invalidation, rate limiting, successful delivery, and sanitized delivery failure were verified. |

The Edge commands use `npm run test:e2e -- <selectors> --trace off`. The runner starts separate disposable MariaDB 11.4 containers and applies `python -m alembic upgrade head` for each batch. The first attempt stopped before any browser case ran because the Docker engine was offline. After starting Docker Desktop, the browser batches and production-mode check were retried without application or test edits.

The integrated production-mode check observed no SQL before the response body for either tested cohort. Over loopback HTTP, 40 active-versus-unknown pairs had medians of 3.314 and 3.409 ms, with a paired median of -0.162 ms. The 40-pair unknown-versus-unknown control had medians of 3.497 and 3.645 ms, with a paired median of -0.036 ms. The response body was emitted in 2.90 ms in a check with 1.2 seconds of SMTP delay. These are developer observations from one controlled environment.

Deployed-load timing, external SMTP delivery, and screen-reader operation remain unverified. Refer to the [independent QA retest guide](alaa-final-independent-qa-retest-guide.md) and the [final BUG-A01/A04 evidence](qa-a01-a04-final-corrections.md) for remaining independent checks.
