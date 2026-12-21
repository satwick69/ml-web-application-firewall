# ML-Based Web Application Firewall

**Maintained by [Siddh (@satwick69)](https://github.com/satwick69)**, who set up, configured,
documented and runs this project to study and showcase how a machine-learning WAF works.
The original implementation is credited in [Credits](#credits).

A Web Application Firewall (WAF) prototype that uses **Machine Learning (Logistic Regression)**
to classify incoming HTTP requests as **good (legitimate)** or **bad (malicious)**, such as
SQL injection, Cross-Site Scripting (XSS), command injection and path traversal attempts.

---

## Table of Contents

- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Dataset](#dataset)
- [Features used by the model](#features-used-by-the-model)
- [Limitations](#limitations)
- [Credits](#credits)

---

## How it works

1. HTTP traffic to a test site ([demo.testfire.net](http://demo.testfire.net), a deliberately
   vulnerable demo bank) was captured with **Burp Suite** as normal traffic and as attack traffic
   generated with **OWASP ZAP** scans.
2. `log_parse.py` decodes the Burp XML logs and turns every request into a row of numeric
   features (counts of quotes, dashes, brackets, SQL keywords, lengths, and so on).
3. The Jupyter notebook trains a **Logistic Regression** model on those features and saves it as
   `training_model.pkl`.
4. `Proxy_server.py` runs a local proxy. For every incoming request it extracts the same
   features, asks the model for a prediction and prints **`Intrusion Detected`** when the request
   looks malicious, then forwards the request to the target site.

## Architecture

```
            ┌──────────────┐     request      ┌─────────────────────────────┐    forward    ┌──────────────┐
            │   Client /   │ ───────────────▶ │       Proxy_server.py       │ ────────────▶ │  Target web  │
            │   Browser    │ ◀─────────────── │  1. Extract features        │ ◀──────────── │  application │
            └──────────────┘     response     │  2. Logistic Regression     │   response    └──────────────┘
                                              │  3. Good (0) / Bad (1)      │
                                              │  4. Log "Intrusion Detected"│
                                              └─────────────────────────────┘
                                                            ▲
                                                            │ training_model.pkl
          Burp logs ──▶ log_parse.py ──▶ CSV features ──▶ Notebook (train + evaluate)
```

| Component | File | Role |
|-----------|------|------|
| Request logger / parser | `log_parse.py` | Converts Burp Suite XML logs into labelled feature CSVs |
| Feature extractor | `ExtractFeatures()` in `Proxy_server.py` and the notebook | Turns a request path and body into 12 numeric features |
| ML model | `training_model.pkl` | Trained Logistic Regression classifier |
| Training and evaluation | `Web application Firewall .ipynb` | Loads data, trains, evaluates and saves the model, predicts on test data |
| Proxy and decision engine | `Proxy_server.py` | Intercepts requests on `127.0.0.1:8080`, classifies them and forwards them |

## Project structure

```
ml-web-application-firewall/
├── Proxy_server.py                    # ML-powered proxy server (entry point)
├── log_parse.py                       # Burp XML log → feature CSV converter
├── Web application Firewall .ipynb    # Model training, evaluation and testing notebook
├── training_model.pkl                 # Trained Logistic Regression model
├── requirements.txt                   # Python dependencies
├── Data_Collection/
│   ├── Good_req.csv                   # Features of legitimate requests
│   ├── Bad_req.csv                    # Features of malicious requests
│   └── All_data.csv                   # Combined training dataset
├── Log_Files/
│   └── good_request.log               # Raw Burp Suite capture of normal traffic
└── Testing_Data/
    ├── Testing_data.csv               # Unseen requests used for testing
    ├── Testing_result.csv             # Test results
    └── predicted_data.csv             # Model predictions on the test data
```

> `Log_Files/bad_request.log` (≈93 MB raw attack capture) is not included because of GitHub's
> file size limits. The parsed version of it is already in `Data_Collection/Bad_req.csv`.

## Tech stack

- **Language:** Python 3.11
- **Machine learning:** scikit-learn (Logistic Regression)
- **Data handling:** pandas, NumPy
- **Networking:** Python `http.server` and `urllib`
- **Traffic capture and attack generation:** Burp Suite, OWASP ZAP
- **Notebook:** Jupyter

## Installation

```bash
git clone https://github.com/satwick69/ml-web-application-firewall.git
cd ml-web-application-firewall

python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

## Usage

### Run the WAF proxy

```bash
python Proxy_server.py
```

The proxy listens on `http://127.0.0.1:8080`. Requests are routed by putting the target host in the
path, for example:

```
http://127.0.0.1:8080/demo.testfire.net/
http://127.0.0.1:8080/demo.testfire.net/<payload>
```

Watch the terminal: each request prints its parsed parts and the prediction (`0` = good,
`1` = bad). Malicious-looking requests print `Intrusion Detected`.

### Re-train the model

Open the notebook and run the cells in order:

```bash
pip install notebook
jupyter notebook "Web application Firewall .ipynb"
```

Run the notebook from the repository root: it reads `Data_Collection/All_data.csv` and
`Testing_Data/Testing_data.csv` using relative paths.

### Parse a new Burp Suite log

Edit the three variables at the top of `log_parse.py` (`log_path`, `output_csv_log`,
`class_flag` = `good` or `bad`) and run:

```bash
python log_parse.py
```

## Dataset

| File | Contents |
|------|----------|
| `Good_req.csv` | Normal browsing traffic to the demo site |
| `Bad_req.csv` | Attack traffic: SQLi, XSS, command injection, path traversal (OWASP ZAP payloads) |
| `All_data.csv` | Combined, labelled dataset used for training |

Columns: `method, path, body, single_q, double_q, dashes, braces, spaces, percentages, semicolons,
angle_brackets, special_chars, path_length, body_length, badwords_count, class`

## Features used by the model

| # | Feature | Why it matters |
|---|---------|----------------|
| 1 | Single quotes `'` | Common in SQL injection |
| 2 | Double quotes `"` | String breaking in SQLi and XSS |
| 3 | Dashes `--` | SQL comment sequence |
| 4 | Brackets `(` | Function calls in SQLi and XSS |
| 5 | Spaces | Long injected statements |
| 6 | Percent signs `%` (if > 3) | Heavy URL-encoding used to hide payloads |
| 7 | Semicolons `;` | Statement or command chaining |
| 8 | Angle brackets `< >` | HTML or script tags (XSS) |
| 9 | Special characters `$ & \|` | Shell command injection |
| 10 | Path length | Payloads make URLs longer |
| 11 | Body length | Payloads in POST bodies |
| 12 | Bad-word count | `select`, `union`, `drop`, `script`, `sleep`, `waitfor`, … |

## Limitations

- The proxy **detects and logs** malicious requests but still forwards them; it does not block them.
- Only `GET` requests are classified by the proxy.
- Features are hand-crafted character and keyword counts, so obfuscated payloads may be missed.
- The model was trained on traffic from a single demo application.

## Credits

- **Maintainer:** [Siddh (@satwick69)](https://github.com/satwick69): repository setup, configuration
  (portable paths, dependencies), documentation, running and studying the project.
- **Original implementation** (code, dataset and trained model): the original project [Pratham-verma/Web_Application_Firewall](https://github.com/Pratham-verma/Web_Application_Firewall), used with permission.
- Test target: [demo.testfire.net](http://demo.testfire.net) (Altoro Mutual), a public,
  intentionally vulnerable demo site.
