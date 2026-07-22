# Foundry Setup Guide

## Installation
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

## Project Setup
```bash
forge init my-project
cd my-project
forge build
forge test
```

## Useful Commands
- `forge build` - Compile contracts
- `forge test` - Run tests
- `forge coverage` - Check coverage
- `forge fmt` - Format code
- `forge snapshot` - Gas snapshot

## Fuzzing
```bash
forge test --fuzz-runs 10000
```

## Invariant Testing
```bash
forge invariant
```
