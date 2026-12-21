# The details pass

An audit published before 21 December 2026 says what's wrong and groups the events, and doesn't say what the fix does to each one. This pass writes that, so the person can approve one change on one event. It isn't an audit: judge no event again, look for no new problems, and change no code, no plan and nothing in `audit.json` by hand.

## The work

`.datalyze/cache/details/*.todo.json`, each a small part of the audit. Answer each `<area>.todo.json` in `<area>.json` beside it. `_audit.json` there is the audit itself: read it when you need more, never write it. When an earlier pass wrote part of it, the files ask only for what it left.

Call `knowledge` with `job: "audit"` first. Then give each todo file to a subagent, a few at a time, in the foreground: the file's path, this page's path and nothing else. Each reads this page, opens the code at every place its file names, writes its answer file and replies with one line. With three files or fewer, do them yourself.

## The answers

```json
{
  "changes": [
    { "id": "F2@checkout_started", "changes": [
      { "property": "currency", "action": "add", "type": "string", "value_from": "cart.currency, in scope at both calls",
        "now": "Sent when checkout opens, with no currency.",
        "after": "Sends currency as well, the cart's ISO code.",
        "counts": "No change to counts. Older records stay without it.",
        "places": [{ "code": "app/checkout/page.tsx:41", "quote": "track('checkout_started', { cart_id })" }],
        "recommended": "fix" }
    ] },
    { "id": "F2@cart_viewed", "drop": "The data has currency on 98% of these records, so nothing is missing." }
  ],
  "new_events": [
    { "name": "order_refunded", "when": "After the provider confirms the refund.", "side": "server", "question": "How much is refunded, and why?",
      "properties": [{ "name": "amount", "type": "number", "from": "refund.total" }, { "name": "reason", "type": "string", "values": ["requested", "fraud"], "from": "refund.reason" }],
      "evidence": [{ "code": "server/refunds.ts:44", "quote": "await provider.refund(order)" }] }
  ],
  "folds": [{ "name": "billing_tab_clicked", "moves": "plan moves to settings_tab_opened. Nothing is lost.", "evidence": [{ "code": "app/settings/tabs.tsx:31", "quote": "track('billing_tab_clicked')" }] }],
  "no_data": [{ "name": "refund_issued", "who": "An admin with the billing role", "steps": "Open an order in Admin > Orders and press Refund.", "evidence": [{ "code": "server/refunds.ts:44", "quote": "track('refund_issued', { order_id })" }] }],
  "questions": [{ "id": "Q1", "options": [{ "id": "a", "leaves": ["F15"] }, { "id": "b", "fixes": ["F15"] }] }]
}
```

- **`changes`:** every id in the todo file, once. Under it, one entry for each thing the finding's `fix` does to this one event: three missing properties are three entries. The fields are the ones in `audit-format.md`, "Changes". Say only what's true of this event: a finding covers many, and its text may fit another one better. `now`, `after` and `counts` are for someone who has never seen the code, so name the button, page or job. `places` is every line the fix touches, all of them.
- **`arriving`** on a change lists properties the audit called missing on this event that the data does have, counted again just now. The audit's first pull read only part of the names, so what it said about these is wrong. Leave them out of the entries. When nothing else is left to change, answer with `drop` and the reason, with the figure given.
- **`drop`** is also the answer when the code shows the change isn't needed any more (someone fixed it since). The person reads the reason in place of the change, and may have picked it to fix: name the figure, or the file and line that shows it. Never for "minor": give it `"recommended": "leave"`.
- **`new_events`:** every name in the todo file, with each property from the finding's text on its own, its type, its closed set of values from the code, and where it comes from.
- **`folds`:** which of the event's properties go with it, what is lost, and every call as `evidence`.
- **`no_data`:** who can reach it, and the steps in the product that send it once.
- **`questions`:** each option, with the findings picking it settles: `fixes` gets those to fix, `leaves` those left as they are. Only ids whose fix depends on that answer; leave both out when none does.

## Checking it

When every answer file is written, give the `verifier` agent the changes on money, sign-up, onboarding and core events (`tier` in the todo files), in the foreground, each as a claim to break: the value exists at every place named, and the places are all of them. Correct what it breaks. One round.

Then call `assemble_details`. It checks that every item is answered, every change is whole and every quote is in the code, and names what isn't. Fix those files and call it again until it says it wrote the audit. Then stop: Datalyze publishes it.
