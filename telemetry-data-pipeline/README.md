[Portfolio](../README.md) / Telemetry

# Cleaning time-series telemetry with pandas

[Open the notebook](cleaning_messy_data.ipynb) · [Dependencies](requirements.txt)

The notebook generates a synthetic station dataset with known errors, then uses six functions chained with `DataFrame.pipe` to clean it. It keeps rows with partially recoverable measurements so downstream analyses can decide how to handle missing fields.

## What the pipeline recovers

The seeded generator creates 10,000 observations, adds 100 exact duplicates and shuffles the rows. Running the notebook from a clean working directory produced **10,000 rows and seven columns** after deduplication and JSON expansion.

| Field | Treatment | Missing after processing |
|---|---|---:|
| Timestamp | Parse Unix seconds and mixed date strings, then sort in UTC | 3,000 |
| Station | Normalise case, punctuation and aliases. Use `UNKNOWN` for missing labels | 0 |
| Power | Remove formatting and flag offline readings and sentinel values | 309 |
| Temperature | Mask values outside −50 to 60 °C | 147 |
| Pressure | Mask the value used for the injected flatline | 300 |
| Firmware and battery | Expand the diagnostic payload and mark `LOW` battery readings as missing | 0 and 200 |

## Run locally

From the repository root, use Python 3.12 and run the following commands.

```bash
cd telemetry-data-pipeline
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab cleaning_messy_data.ipynb
```

Run all cells in order. The notebook writes `iot_telemetry_dirty.csv` and `iot_telemetry_clean.csv` in the working directory, replacing any existing files with those names.

## Limits of this example

- **Pressure.** The injected flatline uses 1013.25 hPa, which is also a plausible measurement. A real sensor check would look for sustained runs of identical readings within each station.
- **Units.** The synthetic field is named `power_kwh`, but some strings use kW. The cleaning step extracts numbers. Physical interpretation requires resolving whether the source measures power or energy.
- **JSON.** Every multiple of 50 also matches the earlier multiple-of-10 branch. The generator therefore never emits its intended corrupted JSON example. Robustness to malformed payloads remains untested.
