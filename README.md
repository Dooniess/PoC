# PoC — Proof of Concepts

A collection of proof-of-concept exploits developed during my personal security research. Each PoC is self-contained and targets a specific, publicly disclosed CVE, with a focus on understanding the root cause and demonstrating the full attack chain in a controlled lab environment.

## Structure

Each PoC lives in its own directory named after the CVE it targets, and includes:
- A technical write-up explaining the vulnerability and the exploit chain
- The exploit script(s) with usage instructions
- Notes on specific conditions required for exploitation

## Purpose

These PoCs are built for **educational and research purposes only**. They are developed in isolated lab environments and are not intended to be used against any system without explicit authorization.

## CVEs

| CVE | Product | Type | Status |
|-----|---------|------|--------|
| [CVE-2026-78006](./CVE-2026-78006_The_Events_Calendar/) | The Events Calendar ≤ 6.12.0 | Unauthenticated RCE | ✅ |

## Disclaimer

All research is conducted in isolated environments. The author is not responsible for any misuse of the content in this repository.
