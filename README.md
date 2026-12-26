# Trader Agents

Four AI traders run a simulated stock portfolio. Each one is an agent built with the OpenAI Agents SDK, and each gets its tools through MCP (Model Context Protocol) servers.

| Trader | Style |
|---|---|
| Warren "Patience" | Long-term value investing |
| George "Bold" | Bold, contrarian macro bets |
| Ray "Systematic" | Principles-based and diversified across asset classes |
| Cathie "Crypto" | Disruptive innovation, focused on crypto ETFs |

On a timer, each trader researches the market, decides what to buy or sell, and records the trades in its account. You watch them in a live dashboard.

## How it works

- **Traders** (`backend/traders.py`) are agents. Each one has a **researcher** agent it can call as a tool.
- **MCP servers** (`backend/mcp_servers.py`) give the agents their abilities:
  - our own **Accounts** server: balance, holdings, buy and sell
  - our own **Push** server: notifications to your phone
  - **market data**: Massive (Polygon) if you have a key, otherwise a local server with simulated prices
  - for the researcher: **Fetch** (read web pages), **Tavily** (web search) and **Memory** (a small knowledge store for each trader)
- **The trading floor** (`backend/trading_floor.py`) runs all four traders together every N minutes.
- **Two ways to watch:**
  - a Gradio dashboard (`app.py` and `demo/`)
  - a FastAPI backend (`backend/api.py`) with a TypeScript and Vite frontend (`frontend/`)

## Requirements

- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- Node.js 22+ (some MCP servers run with `npx`, and the frontend needs it)
- An OpenAI API key and a Tavily API key

## Setup

```bash
git clone https://github.com/Mihir-AI/TraderAgents.git
cd TraderAgents
cp .env.example .env        # then fill in your keys
uv sync
uv run -m backend.reset     # create the four traders with their starting strategies
```

## Run

**Option A: Gradio dashboard (two terminals)**

```bash
uv run app.py                    # terminal 1: the dashboard
uv run -m backend.trading_floor  # terminal 2: start the traders
```

**Option B: API and web frontend (three terminals)**

```bash
uv run uvicorn backend.api:app --port 8000      # terminal 1: the API (docs at http://localhost:8000/docs)
cd frontend && npm install && npm run dev       # terminal 2: the frontend at http://localhost:5173
uv run -m backend.trading_floor                 # terminal 3: start the traders
```

## Settings (in `.env`)

| Variable | Default | What it does |
|---|---|---|
| `RUN_EVERY_N_MINUTES` | `60` | How often the traders run |
| `RUN_EVEN_WHEN_MARKET_IS_CLOSED` | `False` | Whether to trade outside market hours |
| `USE_MANY_MODELS` | `False` | Give each trader a different model (GPT, DeepSeek, Gemini, Grok). This needs those API keys |
| `MASSIVE_API_KEY` | *(none)* | Use real end-of-day market data instead of simulated prices |

> **Watch your API usage.** The trading floor calls the models on a loop until you stop it (Ctrl+C).

## Credits

Built while following Ed Donner's [Agentic AI course](https://github.com/ed-donner/agents) (Week 6, MCP). The original code is MIT licensed; see `LICENSE`.
