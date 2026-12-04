# PINN for the DT4LC project

Test implementation of an integro-difference physics-informed neural network (PINN) for precipitation nowcasting. It is the core of the PINN component of the DT4LC project (Digital Twin for Land Cover). The model is compared with the classical LINDA nowcasting method on pysteps radar data. The repository also contains persistence, ConvLSTM and TrajGRU baselines.

## Structure

| Path | Contents |
|------|----------|
| `app.py` | Gradio app comparing LINDA and PINN |
| `persistence_baseline.py` | persistence baseline |
| `models/` | `linda_pinn.py` (integro-difference PINN), `standard_pinn.py`, `conv_pinn.py`, `convlstm.py`, `trajgru.py` |
| `data/` | radar data loaders, preprocessing, event classification |
| `training/` | trainers, losses, hyperparameter search |
| `evaluation/` | metrics and visualisation |
| `configs/` | dataset, default and HPO configs |
| `enhancement_tasks.md` | task list for the PINN vs LINDA comparison |

## My contribution (Roman Petrov)

Task **1.2 "Event Type Classification"** from `enhancement_tasks.md`, implemented in `data/event_classification.py` (commit `597504a`):

- `classify_event_type`: labels a radar sequence as convective, stratiform or mixed, using peak intensity and the rain-covered area fraction (thresholds are configurable).
- `event_intensity_summary`: computes the intensity features used for classification.
- `filter_events_by_intensity`: selects events by an intensity statistic.
- `create_balanced_test_set`: builds a test set with an equal number of events per type.

The model architectures, app, training code and the other baselines were written by other DT4LC team members (see the commit history).
