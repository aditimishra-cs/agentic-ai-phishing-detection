# Agentic AI Phishing Email Detection and Explanation System

An educational Python and Google Colab project that analyses email text using a three-agent Google Gemini workflow and provides a local rule-based fallback when the Gemini API is unavailable.

## Problem Statement

Phishing emails often use urgency, impersonation, credential requests, and suspicious payment instructions to manipulate recipients. Identifying these warning signs can be difficult, especially for users unfamiliar with common phishing techniques.

## Proposed Solution

This project uses three specialised AI agents to analyse email content, assess potential threats, and generate understandable security recommendations.

1. **Email Analyst:** Identifies observable suspicious indicators and separates evidence from assumptions.
2. **Threat Assessor:** Evaluates the findings and assigns a verdict, risk level, and confidence level.
3. **Security Advisor:** Generates a final security report with explanations and recommended protective actions.

If the Gemini API is unavailable, the system switches to a local rule-based fallback for basic email analysis.

## Key Features

- Three-agent AI workflow powered by Google Gemini.
- Evidence-based email analysis and threat assessment.
- Local rule-based fallback using regular expressions.
- Retry handling for temporary Gemini API failures.
- Synthetic test cases for evaluating the local classifier.
- Interactive email input interface using IPython widgets.
- Security recommendations and explanations in the final report.

## System Architecture

```text
             Email Input
                  |
                  v
          Email Analyst
                  |
                  v
          Threat Assessor
                  |
                  v
         Security Advisor
                  |
                  v
       Final Security Report
                  |
       ---------------------
       |                   |
 Gemini Available    Gemini Unavailable
       |                   |
 Three-Agent AI       Local Rule-Based
    Workflow             Fallback
```

## Technology Stack

- **Python** – Core programming language
- **Google Gemini API** – LLM-based email analysis
- **google-genai** – Gemini API integration
- **Google Colab** – Notebook development and execution
- **Regular Expressions** – Local fallback classification
- **IPython and ipywidgets** – Interactive user interface
- **pandas** – Test-result presentation

## How to Run in Google Colab

1. Open the `phishing_detection_cleaned.ipynb` notebook from this repository.
2. Open it in Google Colab.
3. Run the dependency installation cell.
4. To enable Gemini analysis, add your API key to Google Colab Secrets using the name `GEMINI_API_KEY`.
5. Enable notebook access to the secret.
6. Run the notebook cells from top to bottom.
7. Use the interactive input box to paste an email and click **Analyze Email**.

The local rule-based fallback is available when Gemini is not configured or an API request fails.

## Sample Analysis

The system was tested using synthetic email examples, including:

- **Phishing email:** A fake bank security message requesting passwords and OTPs under the threat of account suspension.
- **Ordinary email:** A routine project meeting reminder without suspicious links or credential requests.
- **Additional test cases:** Synthetic payment-related and credential-request scenarios.

The system successfully executed all three Gemini agents during interactive testing.

## Evaluation

The notebook includes five hand-written synthetic test cases for the local rule-based classifier.

The match rate on these examples is only an illustrative check against predefined expected labels. It does not represent real-world phishing detection accuracy or performance on an independent dataset.

## Limitations and Responsible Use

- This project is an academic prototype, not a production-grade email security system.
- The local fallback uses a limited set of text patterns and may produce false positives and false negatives.
- LLM-generated assessments may be incomplete or incorrect and should be reviewed by a human.
- The system does not inspect attachments, visit URLs, verify sender identities, check SPF/DKIM/DMARC records, or access external threat intelligence.
- Avoid submitting confidential emails, passwords, OTPs, or personal information to external AI services without proper authorisation.

## Repository Structure

```text
agentic-ai-phishing-detection/
│
├── README.md
├── phishing_detection_cleaned.ipynb
├── requirements.txt
└── .gitignore
```

## Author

**Aditi Mishra**

B.Tech – Computer Science and Engineering (Cyber Security)
