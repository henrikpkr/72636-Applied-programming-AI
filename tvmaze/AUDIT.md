# Publication audit: TVmaze (tv-place)

Audit performed with Claude Code (Anthropic) using the course audit prompt, from the `tvmaze/` folder. Two rounds were run: round 1 before the fixes and round 2 after them. No secret values are recorded here.

## What was checked

- All project files, the Git status and the tracked files, including the full history of the original `tv-place` repository (4 commits, merged here with history)
- Secrets, credentials and personal data in the working tree and every commit
- Files that should be excluded (the SQLite database in `data/`, `.env`, `node_modules/`)
- `.gitignore` rules
- Dependencies, setup instructions and configuration
- README coverage of the required topics

## Round 1 findings

### Confirmed issues (had to be resolved before publishing)

| # | Issue | Location | Action |
| --- | --- | --- | --- |
| 1 | **An API key in Git history.** A `test.py` script for a different TV API (not TVmaze) contained a hardcoded key. A later commit deleted the file, but the key was still readable in the earlier commit | `test.py` (history only) | **Fixed in this repository.** `test.py` was removed from every commit with `git filter-branch`, the backup refs and reflog were expired, and the repository was garbage-collected. **Also required:** the key must be revoked at the provider, and the original `tv-place` repository (which still contains the commit) must be made private or deleted |
| 2 | The server listened on all network interfaces. Its API has no authentication, so anyone on the same network could read or change swipes | `server.js` | **Fixed.** Binds to `127.0.0.1` by default, with an opt-in `HOST` variable |
| 3 | README was missing the Purpose, User interaction, Learning and Assistance sections and a screenshot | `README.md` | **Fixed.** Added them, plus `docs/screenshot-swipe.png` |

### Recommended improvements

| # | Improvement | Location | Action |
| --- | --- | --- | --- |
| 4 | `POST /api/swipe` trusts the title details sent by the browser | `server.js` | **Not changed.** Harmless for a single local user. Already documented under Limitations |
| 5 | No automated tests | project | **Not changed.** Listed under Limitations |

### Possible concerns (reviewed, no action needed)

- **Static file serving and path traversal.** Paths are normalised and leading `../` removed before joining with `public/`, and the URL parser also resolves `..`. No traversal outside `public/` was found.
- **XSS from TVmaze data.** Show names and summaries are inserted with `textContent`, not `innerHTML`, and summaries are stripped of HTML on the server.
- **SQL injection.** Every query with user input uses prepared statements.
- **No configuration example.** Not needed: there are no secrets or required settings, and `PORT`/`HOST` are documented in the README.

## Round 2 (after fixes)

| Check | Result |
| --- | --- |
| `test.py` or the API key in any commit (`git log --all -- test.py`, content search) | Not present |
| Other secret patterns in the tree and full history | None found |
| `git check-ignore` on `data/swipes.db`, `.env` | Both ignored |
| `node --check server.js providers.js` | OK |
| App starts, `GET /api/deck` returns TVmaze shows, UI renders | OK, see screenshot |
| README has all 7 required sections | Yes |

## Round 3 (final state, 12 to 14 December 2026)

Run on the final tree as of 14 December 2026 (after the changes of 12 December) and the fixes listed below. Read-only checks, plus a syntax check.

| Check | Result |
| --- | --- |
| Changes since round 2 (12 December 2026): `POST`/`GET` input validation (`400` on malformed JSON or an invalid `n`) and the Node engine note | Reviewed. The README API table now documents the `400` for `n` |
| Leftovers from another TV provider in `providers.js` (an `api_key` redaction regex and an unused `pick` export) | **Fixed.** Both removed. No other file used them |
| README title said "tv-place" and the Learning section said "movie-swiping" | **Fixed.** Title now names the project and TVmaze. Learning says TV-show swiping |
| `node --check server.js providers.js` | OK |
| Secret patterns in the tracked tree and in history | None found |
| `data/swipes.db` ignored, no database file tracked | Yes |
| Original `tv-place` repository, requested logged out | HTTP 404 (private or deleted). It was public when round 1 ran |

## Remaining limitations / not verified

- **Not verifiable from this repository:** whether the leaked key was revoked at the provider. The student confirms that the key was revoked at the provider.
- The original `tv-place` repository returns 404 when logged out (checked 12 December 2026), so the commit with the key is no longer publicly readable there. It was not cloned or forked while it was public.
- Finding no issues in the automated checks does not prove the project is free of problems.
