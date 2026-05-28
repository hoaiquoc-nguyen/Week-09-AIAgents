# AI Agents in Finance — Week 9

A Jupyter notebook exploring the design and implementation of **AI agent
architectures** applied to real financial problems, including stock analysis,
portfolio management, and credit risk assessment.

Built as part of a Financial Analytics course using Python and large language
models (LLMs).

---

## What's Inside

| Example | Agent Pattern | Financial Application |
|---------|--------------|----------------------|
| 1 | **ReAct loop** (Reason → Act → Observe) | Stock data analysis with LLM commentary |
| 2 | **Direct tool agent** | Portfolio allocation & performance reporting |
| 3 | **Tool aggregation** | Multi-metric risk assessment (VaR, stress tests) |
| 4 | **Multi-agent pipeline** | End-to-end credit risk scoring |

Each example includes:
- Agent architecture with registered Python tools
- LLM-powered reasoning and natural language output
- Performance visualisations (Matplotlib)
- Automated Word report generation (python-docx)

---

## Getting Started

```bash
# 1. Clone this repository
git clone https://github.com/quoc-h-nguyen/ai-agents-finance.git
cd ai-agents-finance

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set your LLM API key
export OPENAI_API_KEY="your-key-here"
# or use a free provider — see notebook cell 'LLM Setup'

# 4. Open the notebook
jupyter notebook Week_09_compact.ipynb
```

---

## Skills Demonstrated

- **AI agent design** — ReAct loops, tool registration, multi-agent orchestration
- **LLM integration** — OpenAI / Anthropic / Groq APIs with structured tool calls
- **Financial analytics** — Returns, Sharpe ratio, VaR, drawdown, credit scoring
- **Data visualisation** — Matplotlib with custom dark theme and KPI dashboards
- **Report generation** — Automated Word documents via python-docx
- **Python OOP** — Agent classes, method delegation, orchestration patterns

---

## Tech Stack

`Python 3.11` · `pandas` · `numpy` · `matplotlib` · `yfinance` · `openai` · `python-docx`

---

## Author

Quoc H Nguyen  
[LinkedIn](https://linkedin.com/in/quoc-h-nguyen) · [GitHub](https://github.com/quoc-h-nguyen)