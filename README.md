# Python for Risk

Risk models built in Python while completing an applied programme in
Python for Financial Risk Management.

Each notebook answers one question a risk function has to answer:
**how much can we lose, how confident are we in that number, and does
the model still hold when the market breaks?**

## Notebooks

| Notebook | Question | Methods |
|---|---|---|
| `01_value_at_risk` | How much can this portfolio lose in a day? | Historical, parametric and Monte Carlo VaR; rolling VaR; Expected Shortfall |

> Le altre righe si aggiungono man mano che pubblichi i notebook.

## Running it

```bash
git clone https://github.com/Enzo30257/python-for-risk.git
cd python-for-risk
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/
```

## Data

Raw price series are not committed. Each notebook downloads what it
needs and caches it under `data/`.

## Author

**Vincenzo Giuseppe Grillo** — MSc Finance (110/110 summa cum laude)
[LinkedIn](https://www.linkedin.com/in/vincenzo-giuseppe-grillo-076614394/) · vinc.cri@gmail.com
