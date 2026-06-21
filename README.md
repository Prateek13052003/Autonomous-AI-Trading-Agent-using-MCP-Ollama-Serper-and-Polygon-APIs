#  Autonomous AI Trading Agent using MCP, Ollama, Serper & Polygon APIs

## Overview

This project implements an end-to-end Autonomous AI Trading Agent capable of performing real-time market research, generating investment insights, evaluating portfolio constraints, retrieving live stock prices, and executing trades through the Model Context Protocol (MCP).

Unlike traditional trading bots that rely on predefined rules, this system combines Large Language Models (LLMs), MCP Tool Calling, Real-Time Market Data, and Portfolio Management to simulate an autonomous decision-making workflow.

The project was built using Ollama running Qwen 2.5 locally, Serper Search API for financial news retrieval, Polygon API for live market data, and custom MCP servers for account management and trade execution.

---

# Project Goals

The objective of this project was to understand and implement:

* Model Context Protocol (MCP)
* Tool Calling with AI Agents
* Autonomous Decision Making
* Portfolio Management Systems
* Real-Time Data Integration
* Financial AI Workflows
* Local LLM Deployment using Ollama
* Agentic AI Architectures

---

# System Architecture

```text
                    ┌────────────────────┐
                    │   Financial News   │
                    │     (Serper)       │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │  Research Agent    │
                    │   (Qwen 2.5)       │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │  Market Analysis   │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │   Trader Agent     │
                    │   (Qwen 2.5)       │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │ Polygon Market API │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │ Accounts MCP       │
                    │ Tool Server        │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │ Portfolio Database │
                    └────────────────────┘
```

---

# Agent Workflow

The system follows a multi-stage reasoning pipeline:

### Step 1: Market Research

The Research Agent gathers current financial information using the Serper Search API.

Example:

```text
latest AI stock market news
```

Retrieved information includes:

* Market trends
* AI sector developments
* Company announcements
* IPO news
* Institutional investment activity

---

### Step 2: Market Analysis

Qwen 2.5 analyzes the collected news and generates:

* Bullish signals
* Bearish signals
* Sector trends
* Companies worth monitoring
* Market outlook

---

### Step 3: Trading Decision

A dedicated Trader Agent evaluates:

* Research report
* Portfolio state
* Investment strategy
* Available capital

The agent generates:

* Buy recommendations
* Sell recommendations
* Risk assessment
* Position sizing suggestions

---

### Step 4: Market Validation

Before executing trades, Polygon API provides:

* Live stock prices
* Market statistics
* Historical trading information

Example:

```python
latest_price("AAPL")
```

Returned:

```text
AAPL Close Price: 298.01
```

---

### Step 5: Trade Execution

The agent executes trades through MCP Tools:

```python
get_balance()
get_holdings()
buy_shares()
sell_shares()
change_strategy()
```

These tools communicate with the Account Management System through the MCP protocol.

---

# MCP Implementation

## Accounts MCP Server

Implemented using FastMCP.

### Exposed Tools

```python
get_balance()
get_holdings()
buy_shares()
sell_shares()
change_strategy()
```

### Exposed Resources

```python
accounts://accounts_server/{name}

accounts://strategy/{name}
```

The MCP server acts as the bridge between the AI Agent and portfolio management layer.

---

# Portfolio Management System

Implemented in:

```text
accounts.py
```

Features:

* Portfolio Tracking
* Holdings Management
* Buy Orders
* Sell Orders
* Transaction History
* Profit & Loss Calculation
* Portfolio Valuation
* Strategy Management

---

# Technologies Used

## AI & LLM

* Ollama
* Qwen 2.5

## Agent Framework

* MCP (Model Context Protocol)
* FastMCP

## Market Intelligence

* Serper Search API
* Polygon Market Data API

## Backend

* Python 3.10
* AsyncIO
* Requests

## Data Validation

* Pydantic

## Storage

* Local Database Layer
* JSON Persistence

---

# Project Structure

```text
autonomous-ai-trading-agent-mcp/

│
├── 4_lab4.ipynb
│
├── accounts.py
├── accounts_server.py
├── market.py
├── database.py
├── util.py
│
├── requirements.txt
├── .env.example
├── README.md
│
└── screenshots/
```

---

# Technical Challenges & Fixes

## 1. MCP Connection Closed Error

Problem:

```text
McpError: Connection closed
```

Cause:

Missing dependencies and MCP server startup issues.

Solution:

* Installed missing packages
* Verified MCP server execution
* Tested server independently

---

## 2. Polygon Dependency Issues

Problem:

```text
ModuleNotFoundError:
No module named 'polygon'
```

Solution:

```bash
pip install polygon-api-client
```

---

## 3. Python Command Resolution Issue

Problem:

```text
FileNotFoundError:
No such file or directory: 'python'
```

Cause:

macOS environment using Python 3.

Solution:

```python
command="python3"
```

instead of

```python
command="python"
```

---

## 4. MCP Output Schema Validation Error

Problem:

```text
Input should be a valid number
```

Cause:

Tool definition expected:

```python
-> float
```

while Account methods returned:

```python
str
```

Solution:

Updated MCP tool definitions:

```python
buy_shares() -> str

sell_shares() -> str
```

Result:

```text
isError=False
```

and successful trade execution.

---

# Example Trade Execution

Account:

```text
Balance: $10,000
```

Trade:

```python
buy_shares(
    "prateek",
    "AAPL",
    1,
    "Testing autonomous trader execution"
)
```

Result:

```text
AAPL Holdings: 2
Updated Balance: $9402.79
Portfolio Updated Successfully
```

---

# Key Learnings

Through this project I gained hands-on experience with:

* MCP Architecture
* Tool Calling
* Agentic AI Systems
* Portfolio Management
* Financial Data APIs
* Real-Time Market Intelligence
* Local LLM Deployment
* Multi-Agent Design
* Autonomous Decision Systems
* Async Python Programming
* MCP Server Development
* Debugging Distributed AI Workflows

---

# Future Improvements

* Automated Ticker Extraction
* Dynamic Position Sizing
* Portfolio Rebalancing
* Stop-Loss & Risk Controls
* Multi-Agent Collaboration
* Scheduled Trading Loops
* Long-Term Memory Integration
* MCP Memory Server Integration
* Performance Analytics Dashboard
* Multi-Portfolio Management

---

# Author

Prateek Choudhary


