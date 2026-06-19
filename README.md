# pc-former-flood-forecasting

Physics-constrained transformer for predicting extreme flood peaks.

## What this is

Most deep learning streamflow models use LSTMs. There is a known problem with
them. They struggle to predict floods that are bigger than what they mostly saw
during training. A 2025 paper by Acuna Espinoza et al. (HESS) showed this pretty
clearly. Even when the LSTM had seen very large events many times in training,
its predicted peaks stayed capped well below the real values.

This project tries a different approach. Instead of an LSTM it uses a
transformer, and adds a physics constraint based on water balance
(storage change = precipitation - evapotranspiration - discharge). The question
I want to answer is simple: does this help the model do better on the extreme
floods, which are the ones that actually matter for warnings.

## Method (planned)

- Transformer backbone instead of LSTM
- A physics layer that enforces mass balance
- Focal loss so the model pays more attention to rare extreme events
- MC dropout to get an uncertainty estimate on the predictions

## Data

- CAMELS-US (671 basins, daily) for the main experiments
- CAMELSH (9008 basins, hourly) for scaling up later

The actual data is not stored in this repo because it is too large. See
04_Data for notes on where to download it.

## Status

Early stage. Right now I am setting up the baselines (EA-LSTM) before building
the transformer. This README will change a lot as the project grows.

## Repo layout

- 01_Planning - planning notes
- 02_Literature - papers and my notes on them
- 03_Code - notebooks, scripts, source modules
- 04_Data - data download info (raw data not committed)
- 05_Experiments - logs and saved models (not committed)
- 06_Writing - paper drafts, figures, references
- 07_Journal - daily and weekly progress notes

## Author

Naimul Islam, Water Resources Engineering undergrad, CUET.
