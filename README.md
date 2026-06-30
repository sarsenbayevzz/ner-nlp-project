# English Named Entity Recognition with spaCy and BERT

## Overview
This repository contains a Jupyter notebook that explores and compares two named entity recognition (NER) approaches for English text:

- a spaCy baseline model
- a fine-tuned BERT model using Hugging Face Transformers

The workflow loads the WikiANN dataset, evaluates both approaches, and reports standard sequence-labeling metrics such as precision, recall, and F1 score.

## Features
- Downloads and inspects the English WikiANN dataset
- Visualizes entity-tag distributions in the training data
- Evaluates a spaCy baseline against a simple NER mapping strategy
- Fine-tunes a BERT-based token classifier for token-level NER
- Computes and compares evaluation metrics for both models
- Saves training outputs to a dedicated model directory

## Technology Stack
- Python 3.10+
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- spaCy
- PyTorch
- Hugging Face Datasets
- Hugging Face Transformers
- SeqEval

## Architecture
The project is organized as a notebook-driven experiment rather than a packaged application. The main flow is:

1. Load the dataset from Hugging Face
2. Prepare labels and token mappings
3. Evaluate a spaCy baseline
4. Tokenize text for BERT
5. Fine-tune a BERT model for token classification
6. Report and compare evaluation metrics

## Project Structure
- ner.ipynb: main notebook containing the full workflow
- logs/: training and experiment logs
- ner_bert_model/: output directory for trained model artifacts
- requirements.txt: Python dependencies
- .gitignore: repository hygiene rules

## Prerequisites
- Python 3.10 or newer
- pip
- Jupyter Notebook or VS Code with the Jupyter extension

## Installation
Clone the repository and install the Python dependencies:

```bash
git clone <repository-url>
cd NER
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

## Configuration
The notebook uses the following defaults:

- Dataset: WikiANN English
- Model output directory: ./ner_bert_model
- Logging directory: ./logs
- Training epochs: 3

If you want to change training behavior, update the relevant cells in the notebook before running them.

## Running the Project
Open the notebook in Jupyter:

```bash
jupyter notebook ner.ipynb
```

Run the cells in order to:
- inspect the dataset
- evaluate the spaCy baseline
- fine-tune the BERT model
- view the metrics and comparison results

## Build Instructions
No separate build step is required. The project is executed directly through the notebook.

## Testing
There is no automated test suite in the repository at the moment. Validation is currently based on notebook execution and metric inspection.

## Deployment
Deployment is not configured for this repository. It is intended as a reproducible research and experimentation notebook rather than a production service.

## Screenshots
No screenshots are currently included in the repository.

## Roadmap
- Add a standalone Python script to reproduce the workflow without Jupyter
- Add automated tests for preprocessing and metric calculation
- Introduce a configuration file for training parameters
- Add example inference code for single-text predictions

## Contributing
Contributions are welcome. Please open an issue or submit a pull request with a clear explanation of the proposed change.

## License
This project is licensed under the MIT License. See the LICENSE file for details.
