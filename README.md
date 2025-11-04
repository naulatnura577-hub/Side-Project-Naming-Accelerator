# Side-Project-Naming-Accelerator

Ships catchy repo names at 10x speed so you never have to build the thing.

## Overview

Side-Project-Naming-Accelerator is a smart contract system built on Stacks blockchain using Clarity. This project provides decentralized tools for optimizing and predicting the lifecycle of side project names, helping developers make better naming decisions before committing to their next abandoned repository.

## Smart Contracts

### 1. vowel-economy-optimizer
Balances YC-friendly misspellings with readable vowels for brand vibes. This contract manages vowel reduction strategies and brand name optimization using blockchain-verified algorithms.

**Key Features:**
- Vowel count tracking and optimization
- Brand viability scoring
- YC-style name transformation
- Community voting on name variations

### 2. domain-regret-predictor
Forecasts the likelihood you'll renew a .io for the next seven unused years. This contract uses on-chain data to predict domain renewal patterns and calculate regret probability scores.

**Key Features:**
- Domain registration tracking
- Renewal probability calculations
- Regret score computation
- Historical pattern analysis

## Technology Stack

- **Blockchain:** Stacks
- **Smart Contract Language:** Clarity
- **Development Framework:** Clarinet
- **Testing:** Vitest

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/[username]/Side-Project-Naming-Accelerator.git

# Navigate to project directory
cd Side-Project-Naming-Accelerator

# Install dependencies
npm install
```

### Development

```bash
# Check contract syntax
clarinet check

# Run tests
npm test

# Start Clarinet console
clarinet console
```

## Project Structure

```
Side-Project-Naming-Accelerator/
├── contracts/
│   ├── vowel-economy-optimizer.clar
│   └── domain-regret-predictor.clar
├── tests/
│   ├── vowel-economy-optimizer.test.ts
│   └── domain-regret-predictor.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Usage

### Vowel Economy Optimizer

Optimize your project name by reducing vowels while maintaining readability:

```clarity
;; Register a name for optimization
(contract-call? .vowel-economy-optimizer register-name "awesome-project")

;; Get optimization score
(contract-call? .vowel-economy-optimizer get-optimization-score "awesome-project")
```

### Domain Regret Predictor

Predict your domain renewal regret probability:

```clarity
;; Register domain purchase
(contract-call? .domain-regret-predictor register-domain "myproject.io" u365)

;; Calculate regret probability
(contract-call? .domain-regret-predictor calculate-regret-score "myproject.io")
```

## Testing

All contracts include comprehensive test suites using Vitest:

```bash
npm test
```

## Deployment

Deploy contracts to different networks using Clarinet:

```bash
# Deploy to devnet
clarinet deployments generate --devnet

# Deploy to testnet
clarinet deployments generate --testnet

# Deploy to mainnet
clarinet deployments generate --mainnet
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - feel free to use this project for your naming needs.

## Acknowledgments

Built with Clarinet and the Stacks blockchain ecosystem.

---

**Note:** This is a humorous take on side project culture. Use responsibly and may your domains finally get renewed this year.
