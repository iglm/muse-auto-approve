# Safe operation notes for this fork

This branch (`casa-seguridad`) is documentation only. The fork's `main`
branch remains a clean mirror of `homieyangg/muse-auto-approve` so upstream
changes can be reviewed without local drift.

## House decision

We do not deploy this extension to click approval cards in Lucas Mateo
Tabares Franco's agent workflow. An approval card is the point where a person
decides before a consequential action: sending, publishing, buying, sharing
data, or granting broader access. Automating that click would let an agent
approve itself, even when partial guards exist for purchases or unknown cards.

The goal is still valid: a task delegated for the night should not silently
stall. The safe way to reach it is to move the decision earlier and make the
wait visible, not to remove the decision.

## Safe alternative

1. **Preapprove narrowly before delegating.** Name the concrete action,
   destination, data scope, expiry, and maximum number of uses when the
   platform supports bounded preapproval.
2. **Use standing permission only for low-risk work.** Internal, reversible,
   read-only or workspace-local operations may be standing; external,
   irreversible, financial, publishing, messaging, and credential actions
   keep a human decision.
3. **Make waiting a first-class queue state.** A blocked mission records what
   it waits for, who must decide, when it was requested, when it expires, and
   the checkpoint from which it resumes. A heartbeat must distinguish
   "waiting for approval" from "frozen".
4. **Resume only after a recorded human decision.** Approval, denial, expiry,
   and cancellation are explicit events. Silence is never treated as consent.
5. **Never broaden a narrow grant.** A one-time or one-site decision must not
   become an all-actions or all-sites rule by inference.

## Minimum audit record

Every approval-related event should be reconstructable without storing secrets:

| Field | Purpose |
|---|---|
| `event_id` | Deduplicate the same approval seen in more than one surface |
| `mission_id` | Connect the decision to the delegated work |
| `requested_at` / `decided_at` | Measure waiting time and detect stale requests |
| `actor` | Identify the human or system component that recorded the event |
| `action_type` | Classify read, write, send, publish, purchase, upload, or grant |
| `destination` | Name the site, connector, recipient class, or repository |
| `scope` | State exactly what was allowed, denied, or left pending |
| `expires_at` / `max_uses` | Prevent an old decision from becoming permanent by drift |
| `checkpoint` | Resume the mission without repeating completed work |
| `evidence` | Link or hash for the result that the decision enabled |

Do not record passwords, tokens, cookies, one-time codes, full message bodies,
or private file contents in an approval log. Prefer identifiers and hashes.
Set a retention limit and make export/delete behavior explicit.

## If someone evaluates the extension anyway

These are harm-reduction limits, not a house deployment recommendation:

- Prefer the narrowest trust mode; do not use allow-everything for unattended
  work.
- Keep action cards and purchases manual.
- Scope trust by site or action and, where possible, by chat; review and
  expire rules instead of accumulating them forever.
- Use a dedicated browser profile. Remember that settings and trusted lists
  may sync through the browser account, while the activity log described by
  `PRIVACY.md` is local. Treat exported settings as sensitive because they can
  reveal trusted sites, actions, and chat names.
- Do not expose a remote browser UI to the internet. A signed-in browser that
  can approve actions is a high-value target.
- Re-audit after upstream changes to matching, permissions, storage, or the
  approval-card data model. A redesign can turn a narrow rule into a broad or
  wrong click.

## Pull-request criterion for this fork

Open an upstream PR only for a reproduced, safe, and generally useful issue:
for example, a privacy disclosure mismatch, an audit-log redaction problem, or
a guard that fails closed less reliably than documented. Do not propose
changes whose purpose is to make automatic approval broader, faster, or harder
for the person to notice.

## Credit

Ideas reviewed from `homieyangg/muse-auto-approve` (MIT): scoped trust rules,
fail-closed handling for purchases and unknown cards, approval deduplication,
cooldowns, and an activity record. No upstream code was copied into this
document.
