# Relational schema and data quality assessment — 2025 research artifacts

This directory preserves the manuscript and representative historical artifacts from the relational database analysis study, a precursor to the RDBScore research project.

## Contents

| Path | Description |
|---|---|
| [VLDB_2025.pdf](VLDB_2025.pdf) | Research manuscript supplied with the original artifacts |
| [models/](models/) | Banking and orders schema descriptions |
| [notebooks/Auditoria_modelos_openai.ipynb](notebooks/Auditoria_modelos_openai.ipynb) | Prompt-based assessment and scoring notebook |
| [notebooks/matilda.py](notebooks/matilda.py) | Historical consolidated Python prototype for metadata extraction, dynamic prompting, and reporting |
| [reports/](reports/) | Example audit reports for banking, orders, and WebKeePass models |

The notebook preserves the original analysis prompt and model input. Credentials are supplied at runtime through the environment or a hidden prompt; previous notebook outputs have been cleared. The Python prototype is preserved as a historical code listing, including its original component/module organization; it is not a turnkey standalone application.

## Usage notes

Review the supplied schema descriptions and reports before using them. The notebook is designed for Jupyter or Colab and uses the OpenAI API; a valid API key and access to the specified model are required. Do not commit credentials or send restricted organizational information to external services.

Model-generated findings and suggested SQL are advisory research outputs. Validate them independently in a disposable or non-production environment before considering any remediation.

The files illustrate the historical research workflow; they do not constitute a complete replication package for the later studies or current RDBScore.
