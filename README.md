# Wallapop Cars — Scraping + Modeling Pipeline

This project scrapes car listings from Wallapop and uses the collected data to train visual, textual (NLP), and multimodal models to predict car prices.

Resumen en español: este repositorio recopila anuncios de coches desde Wallapop, procesa los datos (imágenes y texto) y entrena modelos visuales, textuales y multimodales para la predicción del precio.

## Repository structure

- modelos/
  - data/: processed and raw CSV datasets (e.g., `datos_coches_procesados.csv`).
  - src/: notebooks and model code for Visual, Textual and Multimodal models.
    - [modelos/src/Visual/ModeloVisual.ipynb](modelos/src/Visual/ModeloVisual.ipynb)
    - [modelos/src/Visual/ModeloGhost.ipynb](modelos/src/Visual/ModeloGhost.ipynb)
    - [modelos/src/Textual/ModelTextual.ipynb](modelos/src/Textual/ModelTextual.ipynb)
    - [modelos/src/Multimodal/Clip_Model.ipynb](modelos/src/Multimodal/Clip_Model.ipynb)
    - [modelos/src/Multimodal/GhostNet + DistilBERT.ipynb](modelos/src/Multimodal/GhostNet + DistilBERT.ipynb)

- web_scraping/
  - scraped_data/: collected CSV exports and images.
  - src/: scraping and preprocessing scripts.
    - `web_scraping/src/Extraer.py` — main extraction script (entry point varies by implementation).
    - `web_scraping/src/ProcesamientoDatos.py` — data cleaning and preprocessing helpers.
    - `web_scraping/src/escrapeo/WallapopMain.py` — site-specific scraping logic.

## Quick start

1. Create a Python virtual environment and activate it:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install required packages. There is no single `requirements.txt` in the repo; install packages used in the notebooks such as `requests`, `beautifulsoup4`, `pandas`, `numpy`, `scikit-learn`, `torch`, `transformers`, `opencv-python`, `Pillow`, and `tqdm`:

```bash
pip install requests beautifulsoup4 pandas numpy scikit-learn torch torchvision transformers opencv-python Pillow tqdm
```

(Adjust versions as needed for compatibility.)

## Scraping and data

- The scraping code and helpers are in [web_scraping/src](web_scraping/src).
- Scraped outputs are stored in [web_scraping/scraped_data](web_scraping/scraped_data) and some processed copies in [modelos/data](modelos/data).

Typical workflow:
- Run the scraping scripts in `web_scraping/src` to collect raw data (CSV and images). Entrypoints and parameters depend on the specific script; inspect `Extraer.py` and `WallapopMain.py` for usage.
- Run preprocessing in `web_scraping/src/procesado_csv` and `web_scraping/src/ProcesamientoDatos.py` to clean and normalize CSVs and image files.

Example (conceptual):

```bash
python3 web_scraping/src/Extraer.py --output web_scraping/scraped_data
python3 web_scraping/src/ProcesamientoDatos.py --input web_scraping/scraped_data --output modelos/data/datos_coches_procesados.csv
```

## Data format

The main processed dataset used for modeling is `modelos/data/datos_coches_procesados.csv` (contains text fields, numeric price, image paths, and any derived features). Check the CSV columns before training.

## Notebooks and models

- Visual models: use images and image-based architectures (see notebooks in `modelos/src/Visual`).
- Textual model: uses title/description fields and an NLP architecture (see `modelos/src/Textual/ModelTextual.ipynb`).
- Multimodal: two approaches combining visual and textual features (see `modelos/src/Multimodal`).

Open the notebooks with Jupyter or JupyterLab and run cells sequentially. Notebooks include data-loading, model definition, training loops, and evaluation snippets.

## Training & evaluation

- Notebooks contain training pipelines; adapt GPU/CPU settings at the top of each notebook.
- Save model checkpoints and logging artifacts to a dedicated directory (e.g., `modelos/checkpoints/`).
- Use a validation split and report metrics such as MAE, RMSE, and R^2 for price prediction.

## Reproduction tips

- Ensure paths in notebooks and scripts point to the correct CSV and image directories.
- For large-scale training, prefer a GPU-enabled environment and pin library versions.
- If a `requirements.txt` is desired, generate it from your environment:

```bash
pip freeze > requirements.txt
```

## Notes & caveats

- Respect Wallapop's terms of service and robots.txt before scraping. Use polite scraping (rate limits, backoff, user-agent headers).
- Some filenames contain special characters (e.g., spaces, accents). Normalize paths if you encounter I/O issues.

## Contributing

- Add issues or PRs for bugs, improvements, or adding a `requirements.txt` and run scripts.

## Contact

For questions about the project, open an issue or contact the maintainer.

---

*Generated README — adapt commands and dependency lists to your environment.*
