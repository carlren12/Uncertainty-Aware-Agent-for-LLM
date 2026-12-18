# DataCleanAgent: An Uncertainty-Aware Agent for LLM Data Cleaning

Official code repository for the paper:

> Hao Ren, Linghe Kong, and Guanjie Zheng. **DataCleanAgent: An Uncertainty-Aware Agent for LLM Data Cleaning.**

## Overview

DataCleanAgent is an uncertainty-aware agent framework for LLM-based data cleaning in high-stakes domains. It integrates four heterogeneous confidence estimation strategies — prompt-based (P-Conf), self-consistency (SC-Conf), logit-based (L-Conf), and hybrid (H-Conf) — through a calibrated weighted fusion, and dispatches each record to automatic cleaning, expert review, or preservation via a three-tier routing mechanism.

The framework is evaluated on 100,000 Chinese medical dialogue records and introduces **MedCleanBench**, a benchmark covering 4 major categories and 16 subtypes of Chinese medical semantic noise.

## Key Results

| Metric | Value |
|---|---|
| H-Conf ECE (before → after calibration) | 0.4692 → 0.3436 (−26.8%) |
| Three-tier distribution (HIGH/MED/LOW) | 41.0% / 48.6% / 10.4% |
| Records modified (selective cleaning) | 55.64% |
| Quality gain vs. indiscriminate cleaning | 114.4% |

## Repository Structure

```
├── config.py                      # Configuration (thresholds, weights, API settings)
├── data_loader.py                 # Data loading and preprocessing
├── confidence_strategies.py       # Four confidence estimation strategies (P/SC/L/H)
├── temperature_scaling_v2.py      # Temperature scaling calibration
├── build_all_datasets_v2.py       # MedCleanBench dataset construction
├── run_100k_v4_300anno.py         # Main experiment: 100K records with 300 annotations
├── run_1k_concurrent.py           # Small-scale concurrent experiment (1K records)
├── requirements.txt               # Python dependencies
└── LICENSE                        # License
```

## Requirements

- Python 3.10+
- Dependencies listed in `requirements.txt`
- GPU with vLLM for LLM inference (Qwen2.5-7B-Instruct)

## Usage

1. Configure `config.py` with your API settings and model endpoints
2. Build the dataset: `python build_all_datasets_v2.py`
3. Run the main experiment: `python run_100k_v4_300anno.py`
4. Or run the small-scale test: `python run_1k_concurrent.py`

## Data Availability

The MedCleanBench benchmark and the underlying MedDial-79W dataset contain real patient consultations and are therefore available from the corresponding author upon reasonable request, subject to medical privacy constraints.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
