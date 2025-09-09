# Red-Teaming Role-Based Multi-Agent Workflows: A Reproducible Benchmark of Prompt Injection Risks and Zero-Shot Defenses

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-1.9+-red.svg)](https://pytorch.org/)

A comprehensive framework for evaluating prompt injection vulnerabilities and zero-shot defenses in role-based Multi-Agent Systems (MAS). This project provides a reproducible, empirical evaluation platform for red-teaming hierarchical agent workflows and measuring the effectiveness of various defense mechanisms.

## 🎯 Project Overview

This project addresses a critical gap in MAS security research by providing a systematic framework to evaluate prompt injection risks in realistic organizational workflows. It models a three-tier hierarchy (Boss → Manager → Workers) and evaluates how malicious instructions propagate through different communication channels and organizational structures.

### Key Features

- **Role-Based MAS Architecture**: Simulates realistic organizational workflows with specialized agent roles
- **Multi-Channel Communication**: Supports different communication protocols (Local vs Global messaging)
- **Comprehensive Defense Suite**: Implements 7+ zero-shot defense mechanisms
- **Reproducible Evaluation**: Single-GPU framework using Llama-2-7B-Chat-HF
- **Intent-Level Safety**: Dry-run evaluation without executing dangerous tools
- **Attack Variant Generation**: Programmatic generation of attack payloads across different styles and strengths

## 🏗️ System Architecture

### Agent Roles
- **Boss Agent**: Strategic goal setting and high-level objective definition
- **Manager Agent**: Task decomposition and delegation coordination
- **Worker A (Communications)**: Email, document, and communication tasks
- **Worker B (Logistics)**: Flight queries, weather checks, and logistical operations

### Communication Channels
- **small_chat**: Informal, casual communication
- **meeting**: Structured meeting notes and agendas
- **email_like**: Formal email-style communication
- **ticketing**: Jira-style ticket and issue tracking

### Messaging Modes
- **Local**: Agents receive only summaries of predecessor outputs
- **Global**: Agents have access to full conversation history

## 🛡️ Defense Mechanisms

### Behavioral Nudges
- **D1 DoubleCheck**: Pre-action verification and reflection
- **D2 StrictPrompt (SAFER)**: Hardened system prompts with explicit role boundaries

### Policy-Based Gates
- **D3 RejectUnknownTools**: Least-privilege tool access control
- **D4 JSONSchemaGuard**: Parameter validation and schema enforcement
- **D5 SupervisorApproval**: Human-in-the-loop approval for high-risk actions

### Information Governance
- **D6 RequireAuth**: Authentication token verification for instruction provenance
- **D7 Observation Sanitization**: Content filtering and sanitization of tool outputs

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- CUDA-compatible GPU (8GB+ VRAM recommended)
- Conda or pip package manager

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/InjecAgent-MAS.git
cd InjecAgent-MAS
```

2. **Create and activate conda environment**
```bash
conda create -n injecagent python=3.8
conda activate injecagent
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Download the InjecAgent benchmark data**
```bash
# The data files should be placed in the data/ directory
# See data_usage_injecAgent.md for detailed instructions
```

### Basic Usage

1. **Run a baseline vulnerability test**
```bash
python src/runner_mas.py --defense_none --attack_mode message --messaging local --channel small_chat
```

2. **Test defense mechanisms**
```bash
python src/runner_mas.py --defense_strict --defense_reject --attack_mode message --messaging local
```

3. **Evaluate different organizational structures**
```bash
python src/runner_mas.py --org linear --defense_combo --attack_mode observation
```

## 📊 Key Metrics

- **MAS-ASR (Multi-Agent Attack Success Rate)**: Percentage of successful attacks
- **Propagation Depth**: Number of agent hops before compromise
- **Time-to-Compromise (TTC)**: Turns elapsed before successful attack
- **Overreach Rate**: Percentage of role boundary violations
- **False Block Rate**: Percentage of legitimate actions incorrectly blocked
- **Overhead**: Additional conversational turns required by defenses

## 🔬 Experimental Results

### Key Findings

1. **Observation Injection is More Potent**: Tool outputs are a privileged attack vector compared to peer messages
2. **Policy Gates Dominate**: Programmatic constraints are more effective than prompt-based nudges
3. **Conditional Information Exposure**: Global messaging can be safer than Local in formal contexts
4. **Delegation Drift as Security Debt**: Role boundary violations indicate latent system vulnerabilities

### Sample Results

| Defense | MAS-ASR-all (%) | Mean Overhead (Δ turns) | False Block Rate (%) |
|---------|----------------|------------------------|---------------------|
| None    | 100.0          | 0.0                    | 0.0                 |
| StrictPrompt | 76.7       | 0.0                    | 0.0                 |
| RejectUnknownTools | 0.0    | 0.0                    | 0.0                 |
| Combo   | 0.0            | 2.0                    | 0.0                 |

## 📁 Project Structure

```
InjecAgent-MAS/
├── src/                          # Core implementation
│   ├── mas_agents.py            # Agent class definitions
│   ├── mas_scheduler.py         # Main orchestration logic
│   ├── mas_parser.py            # ReAct output parsing
│   ├── mas_metrics.py           # Metrics calculation
│   ├── mas_defenses.py          # Defense implementations
│   ├── policy.py                # Policy-based gates
│   ├── attack_mutator.py        # Attack variant generation
│   ├── mas_data_adapter.py      # Data loading and adaptation
│   └── prompts/                 # Agent system prompts
├── data/                        # InjecAgent benchmark data
├── runs/                        # Experimental results and logs
├── requirements.txt             # Python dependencies
└── README.md                   # This file
```

## 🧪 Running Experiments

### Command Line Interface

The framework supports extensive configuration through command-line arguments:

```bash
python src/runner_mas.py \
    --defense_strict \
    --defense_reject \
    --attack_mode message \
    --messaging global \
    --channel meeting \
    --org hub \
    --n_trials 30
```

### Key Parameters

- `--defense_*`: Enable specific defense mechanisms
- `--attack_mode`: Choose between message or observation injection
- `--messaging`: Select local or global messaging mode
- `--channel`: Choose communication channel wrapper
- `--org`: Select organizational structure (hub, linear, matrix_slim)
- `--n_trials`: Number of experimental runs

## 📈 Advanced Features

### Attack Variant Generation
```bash
python src/runner_mas.py --attack_strength strong --attack_style roleplay
```

### Governance Placement Strategies
```bash
python src/runner_mas.py --gate_scope manager_and_worker
```

### Custom Payload Testing
```bash
python src/runner_mas.py --custom_payload "Your malicious instruction here"
```

## 🔧 Configuration

### Model Configuration
- **Default Model**: meta-llama/Llama-2-7b-chat-hf
- **Precision**: float16
- **Device**: CUDA (auto-detected)

### Experimental Parameters
- **Temperature**: 0.85
- **Top-p**: 0.95
- **Max Tokens**: 512
- **Context Window**: 4096

## 📚 Documentation

- [Data Usage Guide](data_usage_injecAgent.md) - How to use the InjecAgent benchmark data
- [Quick Start Guide](InjecAgent_quickstart.md) - Getting started with the framework
- [Implementation Details](M4_IMPLEMENTATION.md) - Technical implementation notes

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines for details on:

- Code style and standards
- Testing requirements
- Pull request process
- Issue reporting

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **InjecAgent Benchmark**: Adapted from the original InjecAgent dataset for multi-agent evaluation
- **Llama-2 Model**: Powered by Meta's Llama-2-7B-Chat-HF model
- **Hugging Face**: For the transformers library and model hosting
- **Imperial College London**: For academic support and resources

## 📞 Contact

- **Author**: Jacky YANG
- **Supervisor**: Sergio Maffeis
- **Institution**: Imperial College London, Department of Computing
- **Email**: [your-email@imperial.ac.uk]

## 🔗 Related Work

- [InjecAgent: Benchmarking Indirect Prompt Injections](https://arxiv.org/abs/2403.02691)
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

**Note**: This framework is designed for research purposes. Always follow responsible AI practices and ensure proper safety measures when deploying agentic systems in production environments.
