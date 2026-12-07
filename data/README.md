# PreScam Data

PreScam (11,573 structured scam instances across 20 scam categories) is hosted on Hugging Face: [Sweson/PreScam](https://huggingface.co/datasets/Sweson/PreScam). This folder holds the psychological-technique (PT) taxonomy (`pt_definitions.json`). Download the data files into it from the repository root:

```bash
hf download Sweson/PreScam --repo-type dataset --include "data/*" --local-dir .
```

## Original report text

Every instance comes from a report submitted to BBB Scam Tracker. In every instance, the `description` field, which held the victim's original narrative, has been replaced with the placeholder `"xxxxxxx"`. The `scam_id` field is unchanged and is the report's ID on BBB Scam Tracker, so researchers who need the original narratives can collect the reports from BBB Scam Tracker themselves and match them by `scam_id`.

## Layout

```
data/
  prescam_full.json     # all 11,573 instances (from Hugging Face)
  pt_definitions.json   # PT taxonomy
```

Real-time termination prediction reads `prescam_full.json`. Scammer action prediction reads `train.json`, `val.json` and `test.json` in the same format. These are not part of the release, so split `prescam_full.json` first (the paper uses an 8:1:1 split).

## Format

Each data file is a list of instances with these fields:

| Field | Description |
|---|---|
| `scam_id` | BBB Scam Tracker report ID |
| `scam_type` | One of 20 scam categories |
| `description` | Placeholder `"xxxxxxx"` (original victim narrative removed; see above) |
| `initial_contact` | Summary of how the scam begins (*Initial Contact* stage) |
| `engagement` | List of turns; each has `scammer_action`, `scammer_action_verbatim`, `victim_action`, `victim_action_verbatim`, and `PTs` |
| `outcome` | Summary of the final stage (*Termination* in the paper) |
| `num_engagement_rounds` | Number of engagement turns |
| `scammed` | 1 if the scammer succeeded, else 0 |
| `scammed_reason` | Explanation of the `scammed` label |
| `detected_turn` | Boundary label for scammer action prediction: the first engagement turn (1-based) by which GPT-4o-mini judged the conversation to already look like a scam |

PT labels use the 9-label taxonomy in `pt_definitions.json`.
