# EarlyFS

EarlyFS is a Python pipeline for early Linux ransomware detection from file system events.

## Files

- `pipelines/EarlyFS.ipynb` - Google Colab notebook.
- `pipelines/EarlyFS.py` - Python script with the same pipeline steps.

## Run

The notebook is the recommended entry point. Open it in Google Colab and run the cells from top to bottom.

The pipeline uses CPU-based modelling and QEMU for the controlled benign guests. Public inputs are downloaded during execution, and generated files are written under `/content`.
