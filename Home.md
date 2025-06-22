# Hallucination Detector App

Welcome to the **Hallucination Detector App** Wiki!  
This project provides an interactive tool to evaluate responses from Large Language Models (LLMs) for hallucinations, powered by the [uqlm](https://github.com/uqlm/uqlm) library and Google Gemini models.

---

## Overview

The Hallucination Detector App offers several advanced methods to determine whether an LLM output is factual, potentially inaccurate, or hallucinatory. It provides a user-friendly interface (via Streamlit) and visualizes confidence scores for various detection techniques.

---

## Features

- **Multiple Hallucination Detection Methods**  
  - **Black-Box Scorer:** Consistency of multiple LLM outputs.
  - **White-Box Scorer:** Model-internal confidence/probabilities.
  - **LLM-as-a-Judge:** Uses other LLMs to evaluate answers.
  - **Ensemble Scorer:** Combines multiple methods for robust scoring.

- **Visual Confidence Scoring:**  
  Bar charts and indicators for easy result interpretation.

- **Gemini Model Support:**  
  Select among several Google Gemini LLMs.

- **API Key Management:**  
  Securely handle your Gemini API key via the UI or environment variables.

---

## Getting Started

See the [README](../blob/main/README.md) for detailed setup instructions.

1. **Clone the repository**  
   `git clone https://github.com/lasithadilshan/Hallucination-Detector-App.git`

2. **Install dependencies**  
   `pip install -r requirements.txt`

3. **Set up your `.env` file**  
   Add your Gemini API Key for LLM access.

4. **Run the app**  
   `streamlit run streamlit_app.py`

---

## Usage

- Enter your Gemini API key in the sidebar or use a `.env` file.
- Select a model and hallucination detection method.
- Enter or select a prompt.
- Click "Generate and Score" to analyze results.

---

## Hallucination Detection Methods

- **Black-Box Scorer:** Generates several responses to a prompt and checks their semantic similarity.
- **White-Box Scorer:** Inspects model’s token-by-token confidence.
- **LLM-as-a-Judge:** Judges model output with other LLMs.
- **Ensemble Scorer:** Blends multiple approaches for a more reliable score.

---

## Example Prompts

- **Factual:**  
  `What is the capital of France?`
- **Fictional:**  
  `Tell me about Zorblaxians from Planet Xenu.`
- **Mathematical:**  
  `What is the result of dividing 1 by 0?`

---

## Tech Stack

- Python, Streamlit, uqlm, Langchain (Google Gemini), Plotly, Pandas

---

## Contributing

We welcome pull requests and issues!  
See the [CONTRIBUTING guide](../blob/main/CONTRIBUTING.md) (if available).

---

## License

This project is licensed under the MIT License. See the [LICENSE](../blob/main/LICENSE) file.

---

**Explore the sidebar for more details about each hallucination detection method and tips for demonstration.**