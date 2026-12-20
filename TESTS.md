# Tests — Behaviour Journal demo

All results below were produced during ForgeHacks, 20 Dec 2026, against the
demo in `index.html`. Nothing here is a general performance claim: the
classifier is trained on 40 synthetic sentences and evaluated on a small
hand-written held-out set.

## Demo flow checklist (run 20 Dec 2026, all passed)

| Test | Expected | Result |
|---|---|---|
| Open demo, no account | Loads directly, fictional Max data labelled, starts at 4/6 · 67%, alert on | Pass |
| Correct Sunday 09:05 encounter to "did not bark" | 4/6 → 3/6, alert switches off | Pass |
| Ambiguous note: "O outro cão ladrou; o Max ficou calado." | Classifier abstains (subject guard), fields cleared, Save disabled, stays 3/6 | Pass |
| New confirmed positive note ("…o Max ladrou bastante ao ver outro cão perto da ponte") | Suggestion pre-filled (bark 0.87, context 0.92), saving gives 4/7, alert back on | Pass |
| Add a calm encounter ("Passámos por outro cão e o Max ficou calado e tranquilo") | calm 0.92, saving gives 4/8, alert off | Pass |
| Reset data | Back to 4/6, alert on, form cleared, 6 records | Pass |
| Mobile 390px | No horizontal overflow, nothing clipped, controls reachable, no console errors | Pass |

Note: correcting the Saturday encounter instead of the Sunday one does not
re-activate the alert at 4/7 — verified against the rate rule. The demo
script therefore corrects Sunday 09:05.

Method: the demo's real JavaScript executed in Node with a simulated DOM,
following the exact analyse → confirm → save handler sequence; mobile via
artifact audit at 390px.

## Classifier held-out evaluation

TF-IDF word unigrams + logistic regression, as implemented in
`index.html`, with abstention below the shipped 0.60 confidence threshold.
Re-run on 20 Dec 2026 against the published code on 8 scorable held-out
sentences (new phrasings, not training data):

- ML classifier: **6 correct, 2 abstentions, 0 errors**
- Keyword baseline: **5/8**

The two abstentions were negation/subject cases ("o outro cão ladrou o Max
não" and "sem ladrar passou pelo cão"), which the keyword baseline scored
as barking.

Honest limits: tiny hand-written set from the event, not a general metric.
Ambiguity ("talvez tenha ladrado…", "ouvi um ladrido ao longe") does not
always trigger abstention — which is why human confirmation is mandatory
before anything is saved.
