---
name: uplift-scoping
description: Decide whether and where a Firefox fix needs uplifting, using a bug's Bugzilla release status flags and the current release trains. Use when the user asks which branches or releases a bug affects, whether a fix should be uplifted or backported to beta, release or ESR, or what a `cf_status_firefox*` flag means for next steps.
---

# Uplift scoping

What a bug needs on each release train is tracked by its release status flags
in Bugzilla (`cf_status_firefoxNN` and `cf_status_firefox_esrNN`; see
`docs/bug-mgmt/guides/status-flags.md`). These flags are typically used on
defects, not on tasks or enhancements, so a non-defect bug whose flags are all
`---` gives no reason to uplift by itself.

Do not count on local bookmarks or memory of which versions are on which train
to accurately determine where uplifts may be needed.

To determine if uplifts are necessary for a bug, fetch the bug with a default
`GET https://bugzilla.mozilla.org/rest/bug/{bug_id}` (i.e., without
`include_fields`), and filter keys by the `cf_status_firefox` prefix. A default
fetch includes every flag Bugzilla still offers, even when unset (i.e., has the
value `---`, which `@moz:bugzilla`'s resource timeline wouldn't show).

Flags for versions no longer on a train may also be present, often still
`affected`, but need no action. The current trains are the `nightly`, `beta`,
and `release` entries of `https://whattrainisitnow.com/api/lando/uplift/train/`,
plus the ESRs listed under the earliest version in
`https://whattrainisitnow.com/api/firefox/releases/esr/future/`.

For each current train on a defect, the flag for its version tells you how to
proceed:

- `wontfix`: don't uplift.
- `affected`: a candidate for uplift; confirm the fix applies by reading that
  branch's code.
- `fix-optional`: a fix would be welcome but isn't required.
- `unaffected`, `fixed`, or `verified`: nothing to do.
- `disabled`: the fix was backed out or disabled on that branch; ask before
  acting.
- `---` or `?`: undecided, so ask instead of assuming.

If the `release` entry's `release_date` is today or within the next two working
days, ask the user what to do for each of the `release` and `beta` trains whose
flag isn't already `wontfix`, `unaffected`, `fixed`, or `verified`. A fix this
close to a release usually rides the next train, but a severe issue (a critical
security bug, for example) may still justify an uplift, and that decision
belongs to humans.

Don't set `cf_tracking_*` flags; those belong to release management. If one
seems worth nominating (`?`), suggest it to the user instead.
