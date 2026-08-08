# tsn-frer-psfp

IEEE 802.1CB FRER and 802.1Qci PSFP reference RTL for deterministic Ethernet (TSN).

## Overview

Reference implementation of IEEE 802.1CB Frame Replication and Elimination for Reliability (FRER) and 802.1Qci Per-Stream Filtering and Policing (PSFP), covering stream identification, sequence generation and recovery, and stream gating and metering. Built as a portfolio piece; not derived from any employer or client codebase.

## Planned Features

Stream identification. FRER sequence generation and recovery. Frame replication and duplicate elimination. PSFP stream gating and per-stream metering.

## Architecture

See docs/ARCHITECTURE.md for the design write-up and docs/BLOCK_DIAGRAM.md for the block diagram.

## Repository Structure

docs/ contains architecture and block diagram documentation. src/rtl/ contains SystemVerilog and Verilog source. src/tb/ contains testbenches and the verification environment.

## Status

Work in progress, portfolio reference implementation.

## Tools

SystemVerilog, Verilog, QuestaSim

## License

MIT, see LICENSE
