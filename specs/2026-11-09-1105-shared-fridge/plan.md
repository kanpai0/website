# Shared fridge — invite link, guest mode

Decision record: [ADR-006](../../docs/adr/ADR-006-frigo-partage-lien-sans-serveur.md). This plan is the build order and test list only.

## Goal

A host shares their fridge as a link. The recipient opens it as a **guest**: they see the host's fridge, cannot change it by accident, and can leave or keep it. No server, no account, no sync.

## Scope (minimal)

In:
- Host: "Share" button → copies / natively shares `…/?f=1.<bitmask>`
- Guest: opens the link → read-only fridge + banner with **Leave** and **Keep as mine**
- Warning when a guest tries to edit; confirmation before "Keep as mine" overwrites an existing own fridge

Out (deliberately, for now): host name, live sync, recipe count hook, history, merge (fork = replace).

## State model

| State | Source of truth | Fridge editable | Writes to `localStorage` |
|---|---|---|---|
| Host | `localStorage.fridge` | yes | yes (as today) |
| Guest | URL query param `f`, mirrored in `sessionStorage.guestFridge` | no, edit attempt opens the warning | no |

- Param `f` present and valid → guest. A new link replaces the current guest state (page reload, `init()` runs again).
- No param but `sessionStorage.guestFridge` set → still guest (survives navigation to other pages, gone with the tab).
- Neither → host, unchanged.
- Param present but invalid/empty payload → ignore it: the tab keeps its current state (session guest if any, else host). `?f=1.AAAAAA` (all bits zero) is valid: an empty fridge. A payload shorter than the registry is valid too (missing bytes are zero). Case-sensitive (base64url): case-insensitivity deliberately not supported.
- Flavors filter is not part of the share: it stays free in guest mode and keeps its own `localStorage` behaviour.

## Build order

1. **Registry + pure logic in `fridge.js`** (Pure logic section, unit-testable, never throws):
   - `FRIDGE_BITS`: append-only array of slugs, bit n = position n. Seeded from the current sorted `FRIDGE`.
   - `encodeFridge(ids)` → `"1.Ab3xYz"` (bitmask → base64url, native `btoa`/`atob`)
   - `decodeFridge(raw, validIds)` → `{ kind: 'guest', ids }` or `{ kind: 'none' }`; bits outside the registry or outside `validIds` dropped; unknown version → `none`.
2. **Unit tests** in `tests/unit/fridge-logic.test.mjs`: round trip, **golden prefix of `FRIDGE_BITS` pinned** (reorder/delete fails, append passes), unknown bit dropped, malformed / empty / unknown version → `none`, empty fridge valid, ids deduplicated.
2b. **`check-content.mjs`** (runs in `make validate` and `validate-ci`, so pre-commit and CI): extract `bitSlugs` from `FRIDGE_BITS` in `src/static/js/fridge.js` next to the existing `iconSlugs`/`panelSlugs`, then fail if any `panelSlugs` or `iconSlugs` entry is missing from `bitSlugs` (stricter than recipe-only: catches an ingredient added to the panel before any recipe uses it). Recipe `fridge[]` values are already checked against icons/panel, so they are covered transitively. Put the set comparison in `tools/lib/frontmatter.mjs` (pure) with unit tests: missing slug → error naming the slug and the remediation ("append it to FRIDGE_BITS in fridge.js"), complete → ok. Append-only itself is guarded by the golden-prefix unit test (step 2), not by this check. Update the "add an ingredient" steps in `AGENTS.md` (4th step: append to `FRIDGE_BITS`).
3. **Persistence**: `loadShareLink` (raw `?f=`), `loadGuest` / `saveGuest` / `clearGuest` (`sessionStorage.guestFridge`, stored in link format), next to `loadFridge`. Pure `resolveGuest(linkRaw, sessionRaw, validIds)` applies the state-model rules, both sources parsed by `decodeFridge`. In guest mode `saveFridge` must not run (wired in step 4).
4. **`init()`**: resolve mode first, then apply the checkboxes from the guest ids or from `localStorage` as today; in guest mode intercept `change` on fridge checkboxes (revert + show warning) instead of `saveFridge`.
5. **Markup** (`fridge-panel-body.html` / `index.html`): guest banner, Share button, warning and overwrite confirmation (inline, no `alert`/`confirm`). Reuse existing design-system components; add a design-system section for the banner if it introduces a new one (`check-design-system` is blocking).
5b. **Canonical**: add `<link rel="canonical" href="{{ .Permalink }}">` to the base head so `/?f=…` links are not indexed as duplicates (applies to every page, harmless).
6. **Share action**: `navigator.share` when available, else clipboard copy with a short confirmation.
7. **Leave**: remove the `f` param (`history.replaceState`) + `sessionStorage`, re-init in host mode. **Keep as mine**: confirm if `localStorage.fridge` exists, then write guest ids, clear guest state, host mode.

## Success criteria

- Round trip `decodeFridge(encodeFridge(x))` equals `x` for any subset of `FRIDGE`.
- A guest never triggers a `localStorage.fridge` write unless they confirm "Keep as mine" (BDD asserts the key is unchanged).
- Own fridge is intact after Leave.
- Guest state survives navigating to a recipe page and back to the home page, and refresh.
- `make validate` and `make preflight` green, including a visual snapshot of the guest banner.

## BDD scenarios (Gherkin, English, in `tests/bdd/features/`)

- Opening a share link shows the host's fridge and the guest banner
- A guest tapping an ingredient sees the warning and the fridge is unchanged
- Leave restores the guest's own fridge
- Keep as mine replaces the own fridge after confirmation
- Guest state survives going to a recipe and back
- A malformed link falls back to the normal fridge without error

## Open points (decide while building, not before)

- Check that Cloudflare analytics for `kanpai0.co` show the query string (open `/?f=test`, look under Analytics & Logs → Traffic). If not, invite measurement goes to a DDR; the query param stays anyway.

- Exact banner and warning copy (French UI text).
- Whether the Share button lives in the fridge panel header or next to the filter summary.
- Past ~32 ingredients the mask grows by a character or two; the format already handles it (variable length). Any real change goes in a new version, never by editing `1`.
