# Agentic AI Phishing Email Detection and Explanation System

An educational Python/Google Colab project that analyses email text through a three-role Gemini workflow and provides a local rule-based fallback when the Gemini API is unavailable.

## Problem

Phishing messages often use urgency, impersonation, credential requests, or suspicious payment instructions to pressure recipients. Manually reviewing messages can be difficult, especially for users who are unfamiliar with common warning signs.

## Proposed solution

The notebook organises analysis into three specialised roles:

1. **Email Analyst** — identifies observable indicators and separates evidence from assumptions.
2. **Threat Assessor** — assigns a proportional verdict and risk level based on the supplied evidence.
3. **Security Advisor** — explains the assessment and recommends safe next steps.

If Gemini is not configured or an API request fails, the notebook uses a deterministic, pattern-based local fallback.

## Features

- Three-role LLM analysis workflow using the Google Gemini API.
- Prompt instructions that treat email content as untrusted input.
- Local rule-based fallback for basic indicators.
- Limited retry handling for API requests.
- Synthetic test cases for the local classifier.
- Interactive email input using IPython widgets.

## Architecture

```text
Email text
   |
   v
Email Analyst (LLM)
   |
   v
Threat Assessor (LLM)
   |
   v
Security Advisor (LLM)
   |
   v
Explanation and recommendations

If Gemini is unavailable:
Email text -> Local pattern rules -> Fallback report
```

## Technology stack

- Python
- Google Gemini API (`google-genai`)
- Google Colab Secrets for API-key handling
- Regular expressions for the local fallback
- IPython and ipywidgets for notebook interaction
- pandas for optional test-result display

## Run in Google Colab

1. Open `phishing_detection.ipynb` in Google Colab.
2. Install dependencies by running the first setup cell.
3. To enable the LLM workflow, add a Gemini API key to Colab Secrets with the name `GEMINI_API_KEY` and allow the notebook to access it.
4. Run the notebook cells from top to bottom.
5. Use the interactive input box to analyse sample email text.

If no API key is configured, the local rule-based fallback remains available.

## Run locally

The notebook is designed for Google Colab because it reads the API key from Colab Secrets. For local use, install the dependencies and adapt the key-loading cell to read `GEMINI_API_KEY` from an environment variable. Do not hardcode credentials in the notebook.

```bash
python -m pip install -r requirements.txt
```

## Evaluation note

The notebook includes five hand-written, synthetic test cases for the local fallback. The resulting match count is only a check against those examples; it is **not** a measure of real-world phishing detection accuracy and should not be reported as a benchmark.

## Limitations and responsible use

- Academic prototype; not a production email security gateway.
- The local fallback uses a small set of text patterns and may produce false positives and false negatives.
- LLM outputs may be incomplete or incorrect and require human judgement.
- The system does not visit URLs, inspect attachments, verify sender identity, check SPF/DKIM/DMARC, or query external threat intelligence.
- Do not submit confidential emails, passwords, OTPs, or personal data to external AI services without authorisation.

## Repository contents

- `phishing_detection.ipynb` — cleaned, documented Google Colab notebook.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes local secrets, environment files, and notebook checkpoints.

## Author

Aditi Mishra
