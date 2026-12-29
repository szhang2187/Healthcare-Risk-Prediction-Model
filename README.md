# Healthcare Triage Risk Model

Predicts a patient's triage risk level from their vital signs, then turns those signs into a 0–100 urgency score. Built for a datathon in fall 2025 with Python and scikit-learn.

> Student project on a sample dataset. Not for clinical use.

## Results

A random forest predicts risk level (Normal, Low, Medium or High) for 1,000 patients:

| Test | Accuracy |
| --- | --- |
| Held-out patients (200) | 97.0% |
| 5-fold cross-validation | 95.5% |
| Always guessing the most common level | 30.6% |

**What mattered most to the model:** oxygen saturation (0.215), heart rate (0.206), systolic blood pressure (0.185), respiratory rate (0.170) and temperature (0.154).

The urgency score follows the original risk levels closely:

| Original risk | Median score |
| --- | --- |
| High | 79.7 |
| Medium | 54.1 |
| Low | 34.4 |
| Normal | 11.6 |

## How the score works

1. **Weight** each vital sign by its importance in the random forest. The weights add up to 100.
2. **Score** each patient. A reading on the abnormal side of the normal-group average adds points, scaled by how extreme it is compared with other patients.
3. **Classify** the score into an urgency level.

| Score | Level |
| --- | --- |
| 80 and up | Urgent |
| 60–79 | High |
| 40–59 | Moderate |
| 20–39 | Low |
| Under 20 | Normal |

## Files

| File | Contents |
| --- | --- |
| `Datathon (2).ipynb` | Exploration, model, scoring and reclassification |
| `Health_Risk_Dataset.csv` | Vital signs and risk level for 1,000 patients |
| `Reclassified_Health.csv` | The same patients with their score and new level |

## Run it

```bash
pip install numpy pandas matplotlib scikit-learn datascience jupyter
jupyter notebook "Datathon (2).ipynb"
```

## Limitations

- The high accuracy may partly mean the risk levels were assigned from these same vital signs by a fixed rule. Real triage would be harder to predict.
- Only high temperatures add points, so dangerously low ones are missed.
- The cutoffs between levels were chosen by hand.
