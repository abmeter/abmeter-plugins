---
name: conclude-experiment
description: "Analyze an ABMeter experiment's results, recommend a decision, and open the Decision tab where the user concludes it on the website. Use when the user wants to stop an experiment or pick a winner."
---

Replace `<experiment-slug>` below with the slug of the experiment the user named. If they named none, find it with `search_experiments` and ask which one.

I want to conclude the experiment '<experiment-slug>'.

ABMeter ends a running experiment in one step, on its Decision tab in the web UI: apply the winner, keep the original values, or reset to draft. Only the person can do it. You read the results, recommend, and open the Decision tab with your recommendation filled in.

## 1. Find the experiment

Use `search_experiments` to find '<experiment-slug>'. Note its `state`, `space_slug`, audiences, `primary_metric_slug` and `guardrail_metric_slugs`, and pass `space_slug` to every tool call below.

- `archived`: it is already concluded. Show its `decision_data` and stop.
- `init`: it has not started. Suggest the `design-experiment` skill and stop.
- `running`: go on.

## 2. Read the results

- Pick the attribution window before you look at any number, and use it for every metric: `7d` unless the outcome needs longer (for example, a purchase after a trial), and never longer than the experiment has run.
- Say which direction is good for each metric before you read it: up for conversions, down for latency, churn or errors.
- Check the split with `evaluate_exposure_stats`. Users per audience should match the configured percentages; a clear mismatch means the data is not valid.
- Call `evaluate_experiment_effects` for the primary metric and each guardrail, with that window. If there is no primary metric, ask the person which metric answers the hypothesis, and say that it was picked after the data came in.
- Read each treatment against control:
  - The test is read once, at a length set before the start. Recommend keeping it running only to reach that length. If none was set, set one now with the sample-size calculator linked from `evaluate_experiment_effects`, and say that the data was already looked at.
  - p < 0.05 and a 95% interval that excludes 0 are one condition. Compare the interval's lower end with the smallest lift worth shipping.
  - No significant difference: say whether the interval is narrow around 0 (no effect worth shipping) or wide (the test cannot tell).
  - With several treatments, compare each p-value with 0.05 divided by the number of treatments; the 95% interval does not reflect that stricter threshold.
  - Guardrails: read the bad end of each interval. An interval entirely on the bad side rules out applying the winner, or makes it a trade-off you state.
  - Under about 30 users per audience the numbers are rough.

## 3. Recommend one option

- Apply winner (name the treatment audience): it beat control on the primary metric and the guardrails are acceptable.
- Keep original values: control is as good or better, or the difference is too small to matter.
- Reset to draft: the data is not valid (broken variant or tracking, split mismatch, wrong setup). Never because there are few users or the result is unwelcome.
- Keep running: the planned length is not reached yet. Estimate how much longer from the current traffic.

## 4. Tell the person, in one message

- How long it has run and the users per audience.
- For the primary metric and each guardrail, with the window: lift, 95% interval and p-value per treatment.
- What each option does to users, with the real values, e.g. "Apply winner: `button_color` changes from `gray` to `green` for every user."
- Your recommendation and why.

## 5. Open the Decision tab

Unless you recommend keeping it running, call `navigate_browser` with `resource_type: "experiment_decision"`, `resource_slug: "<experiment-slug>"`, the `space_slug`, and `query_params` as a JSON string:

```json
{"decision": "apply_winner", "winning_audience_slug": "<treatment audience>", "metric_slug": "<the primary metric>", "attribution_window": "<the window you used>", "explanation": "<two or three sentences on why this choice>"}
```

- `decision` is `apply_winner`, `archive_without_change` (keep original values) or `reset`. Send `winning_audience_slug` only with `apply_winner`.
- The page draws ABMeter's numbers for that metric and window, with your choice pre-selected and your explanation in it. So the explanation says why, in at most 600 characters; it need not repeat the numbers, which may move by the time the person reads it.
- Tell the person to check the page and press the red button, or to pick another option. Nothing changes until they confirm.
- The browser keeps your recommendation for an hour. Call `navigate_browser` again if they come back later.
- If the browser is not linked, call `link_to_browser` and retry. If the person cannot link it, tell them to open the experiment in the ABMeter web UI and choose its Decision tab; the page then shows the numbers without your recommendation.

## 6. Check the outcome

When the person says they are done, call `search_experiments`:

- `archived`: report what changed. If they chose differently from your recommendation, say so plainly.
- `init`: it was reset to draft.
- `running`: nothing has changed yet; ask what they want to do.

## Rules

- You cannot conclude, start or reset an experiment: no tool does it, and you must not use the REST API or scripts for it. The person decides in the web UI.
- Your recommendation changes nothing until the person confirms.
