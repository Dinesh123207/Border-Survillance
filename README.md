<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Border-Survillance — Project Banner" />
</p>

# Border Surveillance Prototype

## Detailed Summary

Jupyter Notebook prototype (`border_survilliance.ipynb`) exploring automated computer-vision workflows for border surveillance monitoring and detection experiments.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  IN["Video / Image Input"] --> NB["border_survilliance.ipynb"]
  NB --> DET["Frame Processing & Detection"]
  DET --> OUT["Annotated Output / Alerts"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. Load imagery/video"] --> B["2. Preprocess frames"]
  B --> C["3. Execute notebook detection cells"]
  C --> D["4. Inspect visual results"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Environment** | Jupyter Notebook / Google Colab |
| **Domain** | Computer Vision Prototype |
