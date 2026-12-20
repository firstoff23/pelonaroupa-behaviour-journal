# pelonaroupa — Behaviour Journal

**Four barks. Did behaviour change — or did encounters change?**

Owners remember episodes, not denominators. Behaviour Journal records the
encounters where a dog did **not** bark too, so four episodes can be read as
4 of 6 encounters (67%) or 4 of 20 (20%) — the same count, two different
readings. Only the first raises an alert, and the alert is a visible rule over
the records, not an explanation of cause.

## Try it

Open `index.html` in a browser. No account, no backend, no build step.
All demo data is fictional (a dog named Max) and labelled as such in the UI.
State lives only in memory; reloading resets the demo.

## What it does

1. Write a short note about an encounter with another dog.
2. A local text classifier suggests whether Max barked, and in what context.
   You confirm or correct the suggestion — nothing is saved without you.
3. If the classifier is not confident, it abstains and asks you to decide.
4. The summary compares the recent barking rate with the reference period
   and raises an alert only when the rate, not just the count, is elevated.
5. Correcting a past record updates the summary and can switch the alert off.

## How the AI works

- **Classifier:** TF-IDF (unigrams + bigrams) with logistic regression,
  implemented in plain JavaScript and running entirely in the browser.
  Trained on 40 synthetic Portuguese sentences written during the event.
- **Abstention:** suggestions below the confidence threshold are not applied;
  the human decides. Negation and subject guards handle cases like
  "the other dog barked; Max stayed quiet".
- **Alert:** a transparent contextual-rate rule, separate from the
  classifier. It compares recent rate against a reference rate and requires
  a minimum number of encounters before it can fire.
- **Limits:** this organises observations. It does not interpret emotions,
  translate animals, or diagnose anything. The training set is tiny and
  synthetic; the classifier is a suggestion engine with a human in the loop,
  not a validated model.

## Built during ForgeHacks vs pre-existing

Built during ForgeHacks December 2026 (build window opened
20 Dec 2026, 17:00 Europe/Lisbon):

- This no-account demo (`index.html`), fictional Max dataset and UI.
- The local TF-IDF + logistic-regression note classifier with human
  confirmation and abstention.
- The contextual-rate alert (4/6 vs 4/20) and correction flow.
- Held-out evaluation and the test checklist in `TESTS.md`.

Pre-existing, **not** part of this repository:

- The pelonaroupa app (pelonaroupa.app), its backend and accounts.
- Earlier pet sound / breed / posture models and their datasets.
- The main pelonaroupa repository, which stays private.

## Coding agents used (Vixentio track documentation)

- **Megatron (Muse):** built and tested the demo during the event.
- **ChatGPT (Astra):** adversarial review of the plan and demo script
  before and during the build; findings were verified before adoption.

## Screenshots

See `screenshots/` — hero (4/6 vs 4/20), mobile and full page.

## Licence

Demo code shared for ForgeHacks judging. Fictional data only; no real
animal or user data is included.
