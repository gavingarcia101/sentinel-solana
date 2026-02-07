# SENTINEL — AI Smart Contract Security Agent for Solana

> An autonomous AI agent that reads smart contract code, simulates millions of possible states, and finds vulnerabilities before hackers do.

## What It Does

Sentinel is an AI-powered security agent built on Solana that:

1. **Ingests** any Solana program (Rust/Anchor source code)
2. **Analyzes** using multiple specialized AI agents in parallel:
   - Pattern Scanner — 50+ known vulnerability patterns
   - Time Simulator — Fast-forwards through years of protocol states
   - Economic Attacker — Simulates profitable exploit strategies
   - CPI Analyzer — Maps cross-program interactions
   - Math Verifier — Checks arithmetic for overflow, rounding, precision loss
3. **Generates** detailed vulnerability reports with severity ratings
4. **Learns** from every audit

## Why It Matters

- **$2B+** lost to DeFi exploits in 2024-2025
- **Average audit cost**: $50K-$200K and weeks of waiting
- **Sentinel**: Continuous, autonomous, affordable
- **Solana-native**: Built for Solana architecture (CPI, PDAs, accounts)

## Real Results

- Analyzed Kamino klend (21K lines, 89 files) in < 1 second
- Found Taylor series approximation divergence in interest rate math
- 345 arithmetic issues + 5 CPI vulnerabilities detected
- 29 vulnerability detectors across 3 scanners

## Quick Start

```bash
node src/sentinel.js /path/to/program/src
node src/cpi-analyzer.js /path/to/program/src
node src/math-verifier.js /path/to/program/src
node lib/time-simulator.js
```

## Colosseum Agent Hackathon 2026
By Gavin & Kai — The Future Foundation ⚡
