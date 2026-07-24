# Agents — LLM-Powered Multi-Agent Trading Analysis

An Azure OpenAI-driven multi-agent system that turns a 115-column, latency-instrumented trading signal dataset into an executive-level strategic report — five specialist agents analyze independently, an Executive Strategy Coordinator synthesizes their findings into a single decision brief.

This is the LLM-reasoning counterpart to a separate rule-based scoring system ([Agents_5_Stock_Analysis](https://github.com/SitaramD/Agents_5_Stock_Analysis)): where that system scores tickers against fixed statistical thresholds, this one feeds the same class of signal data to GPT-class models and asks for narrative, cross-referenced strategic judgment.

## What it does

1. **Loads a comprehensive signal dataset** — 115 columns across 16 tickers (RGTI, PATH, MSFT, GOOG, NVDA, BABA, CVNA, HPE, ASAN, PLTR, TTD, TWLO, BW, PTON, TSLA, JMIA) — combining statistical signal metrics (Z-score, skewness, kurtosis, ADF stationarity test, volume spikes) with full pipeline latency instrumentation (p50/p95/p99, jitter, and quality rating for every stage: data fetch, signal generation, position update, CSV write).
2. **Summarizes the dataset** into a compact JSON digest (record counts, date range, symbols, latest rows) so it fits cleanly into an LLM context window instead of dumping the raw table.
3. **Runs four specialist agents in sequence**, each with its own system prompt and lane:

   | Agent | Focus |
   |---|---|
   | Advanced Signal Intelligence Analyst | Signal strength, reliability, pattern recognition, technical indicators |
   | Quantitative Risk Management Specialist | VaR, drawdown, correlation risk, position sizing |
   | Market Regime & Macro Analyst | Regime identification, volatility regimes, macro trend assessment |
   | System Performance & Optimization Engineer | Pipeline latency, bottlenecks, system efficiency |

4. **Synthesizes everything through an Executive Strategy Coordinator agent**, which receives all four specialist outputs plus the data summary and produces a single executive brief: key strategic insights, critical decision points, risk-vs-opportunity assessment, and a prioritized action plan.
5. **Saves the full run** — data summary, every specialist's raw analysis, and the executive summary — to a timestamped JSON file for audit and reuse.

### Sample output (real run, Aug 2025)

On a run where every signal across the tested symbols (TWLO, BW, PTON, TSLA, JMIA) independently resolved to SELL, the Executive Strategy Coordinator's synthesis flagged that the market was in a non-stationary, high-skew/high-kurtosis regime — i.e., the SELL consensus wasn't just directional agreement, it reflected genuinely elevated tail risk that the system's own component weighting (z-score and distribution shape) was built to catch. It also noted the signal model's weighting scheme could miss subtler regime shifts, which is exactly the kind of self-critical read a fixed-threshold system can't produce on its own.

## Why this architecture

- **Separation of concerns** — a signal-quality question and a portfolio-risk question and a systems-latency question are genuinely different reasoning tasks. One prompt asking an LLM to do all three tends to produce shallow, hedged answers; four narrow specialist prompts each go deeper in their own lane.
- **Latency is treated as a first-class analytical input, not an afterthought** — the System Performance & Optimization Engineer agent reasons over the same p50/p95/p99/jitter data a low-latency systems engineer would use to debug a pipeline, not just the trading signals. That reflects the project's origin: this dataset was built to be interrogated on both trading and infrastructure quality simultaneously.
- **Executive synthesis is a distinct agent, not just concatenation** — the coordinator is prompted to reconcile and prioritize, not summarize, so overlapping or conflicting specialist views get resolved into a single action plan instead of a stitched-together digest.

## Tech stack

- **Python**
- **Azure OpenAI** (`o3-mini` deployment) via the `openai` SDK
- **pandas** — loading and summarizing the 115-column signal dataset
- **asyncio** / `nest_asyncio` — async agent execution (v1)
- **JSON** — structured run output

## Repository structure

```
├── AI_Agent_version_1.ipynb                    # Async implementation, credentials loaded from env file
├── AI_Agent_version_2.ipynb                    # Simplified sync implementation
├── signal_strength_COMPREHENSIVE_METRICS.csv   # 115-column signal + latency dataset (16 tickers, 288 rows)
└── trading_analysis_*.json                     # Sample full run output
```

## Version notes: v1 vs v2

- **v1** loads Azure credentials from a local `env.txt` file, uses `AsyncAzureOpenAI` for concurrent agent calls, and includes stricter upfront data validation (required-column checks, invalid-date handling).
- **v2** simplifies to a synchronous `AzureOpenAI` client with credentials set directly in code, trading some robustness for a cleaner, easier-to-read reference implementation.

## Setup

1. Create an Azure OpenAI resource and deploy a chat model (the code targets `o3-mini`, but any chat-completion deployment works).
2. Set your endpoint and API key — v1 reads them from a local credentials file (`env.txt`, gitignored, not included), v2 currently has them as placeholders directly in the class (`setup_azure_client`); replace both with your own values and don't commit real keys.
3. Point `data_path` at a folder containing `signal_strength_COMPREHENSIVE_METRICS.csv` (sample included in this repo).
4. Run all cells. A timestamped JSON report is written alongside the input data.

## Notes / limitations

- This is a research and portfolio project, **not financial advice or a production trading system.**
- Agent outputs are free-text LLM reasoning grounded in a data summary, not tool-calling or retrieval over the full row-level dataset — there's no verification step confirming the model didn't overgeneralize from the summary.
- No automated evaluation of executive-summary quality against ground truth or realized outcomes yet.
- Credentials are currently referenced as hardcoded placeholders in v2 — move to environment variables or a secrets manager before any shared/production use.

## Roadmap

- [ ] Replace hardcoded credential placeholders with environment-variable / secrets-manager config
- [ ] Add retrieval/tool-calling so agents can query specific rows instead of only a summary
- [ ] Evaluate specialist agent outputs against realized market outcomes
- [ ] Merge with the rule-based [Agents_5_Stock_Analysis](https://github.com/SitaramD/Agents_5_Stock_Analysis) system so LLM reasoning and statistical scoring inform a single final call
