# chain-of-verification-reproduction

## :fire: Quickstart

First, create a python virtual environment and install the requirements:
```bash
python -m venv .venv
source .venv/bin/activate
```
```bash
pip install -r requirements.txt
```

Then, create a file named `.env` to store API keys. This file should look like:
```
OPENAI_API_KEY=sk-abc.....
HF_API_KEY=hf_abc.......
```

An example experiment using Gemini is in `experiment/cove_experiment.ipynb`