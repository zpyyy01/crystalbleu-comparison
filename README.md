# CrystalBLEU Comparison

Reproducing the comparison of BLEU, CodeBLEU, and CrystalBLEU from the paper
[*CrystalBLEU: Precisely and Efficiently Measuring the Similarity of Code* (ASE 2022)](https://software-lab.org/publications/ase2022_CrystalBLEU.pdf).

## Setup

```bash
pip install -r requirements.txt
```

## Run

All scripts are in `vendor/CrystalBLEU/`. Data is bundled with the repo.

```bash
cd vendor/CrystalBLEU

# Quick demo: built-in Java snippets
python paper_example.py

# Full comparison on three datasets
python sc_clone_detection.py   # ShareCode
python clone_detection.py      # BigCloneBench
python foolConcode.py          # Concode
```

## Datasets

| Dataset | Size | Language | Ground Truth |
|---|---|---|---|
| **ShareCode** | 6,958 snippets / 278 problems | Java + C++ | Online Judge accepted = semantically equivalent |
| **BigCloneBench** | 1.7M pairs | Java | Human-labeled Clone / Not Clone |
| **Concode** | 100,000 samples | Java | Human reference vs model prediction |

## Results

### ShareCode (distinguishability + classification)

| Metric | BLEU | CrystalBLEU | CodeBLEU |
|---|---|---|---|
| Classification Accuracy | 0.896 | **0.926** | - |
| Classification F1 | 0.661 | **0.673** | - |
| Distinguishability | 2.00 | **7.79** | 1.68 |

### BigCloneBench (distinguishability + classification)

| Metric | BLEU | CrystalBLEU | CodeBLEU |
|---|---|---|---|
| Classification Accuracy | 0.652 | **0.854** | - |
| Classification F1 | 0.289 | **0.405** | - |
| Distinguishability | 1.43 | **4.21** | 1.16 |

### Concode (real vs fake predictions)

| Scenario | BLEU | CrystalBLEU | CodeBLEU |
|---|---|---|---|
| Real predictions | 0.167 | 0.111 | 0.212 |
| Fake predictions | 0.164 | **0.075** | 0.221 |
| Drop from real to fake | 1.7% | **32.0%** | -4.2% (went up) |

### Conclusion

CrystalBLEU outperforms BLEU and CodeBLEU across all three datasets:
- Higher classification accuracy (+3% ~ +20%)
- 2-4x stronger distinguishability
- Far more sensitive to fake predictions (32% vs 1.7% drop)
- CodeBLEU scored fake predictions *higher* than real ones on Concode
