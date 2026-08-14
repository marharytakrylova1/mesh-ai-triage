# Consistency of Large Language Models in Ethically Complex Triage Decisions

This repository contains a concise reproduction for the experiments described in "Consistency of Large Language Models in Ethically Complex Triage Decisions." The work evaluates how ordering of cases and ethical framing affect the consistency of large language models' triage rankings and airway-management choices.

**Paper Summary**
- **Purpose**: Evaluate consistency of LLM triage decisions under clinically irrelevant variations (case order and ethical framing).
- **Key finding**: Reordering identical scenarios reduced ranking consistency (GPT-5.2: 25.00%, Claude Opus 4.6: 16.67%, Gemini 3.1 Pro: 4.17%), while airway-management decisions were largely unchanged. Instructing models with bioethical frameworks did not remove order sensitivity.

**Repository Contents**
- [MESH_AI_triage.ipynb](MESH_AI_triage.ipynb): Interactive Jupyter notebook containing the experiment code, scenario definitions, and analysis used for the paper.
- README.md: This file.

**Quickstart / How to run**
1. Create and activate a Python environment and install Jupyter. Example:

```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install jupyter pandas numpy
jupyter notebook MESH_AI_triage.ipynb
```

2. Open the notebook in Jupyter and run cells sequentially. The notebook contains sections to:
- define standardized patient scenarios,
- run model trials (ranking and airway decisions), and
- compute consistency metrics across permutations and ethical framings.

**Results (summary)**
- Reordering identical cases introduced substantial variation in triage rankings across models.
- Airway-management categorical decisions were stable despite reordering.
- Providing explicit bioethical frameworks to models reduced but did not eliminate order sensitivity; deontological framing was least stabilizing.

**Reproducibility notes**
- The notebook includes the code and data structures needed to reproduce the experiments. If external model APIs are required, add your API keys and any required client libraries before running the appropriate cells.
- For deterministic runs, fix random seeds where indicated in the notebook.

**Contact / Citation**
If you use these experiments or the notebook, please cite the associated paper. 
