# Pokemon Battle Intelligence

An LLM-powered autonomous Pokémon battle agent that uses **Qwen 2:7B**, **Poke-env**, and **Pokémon Showdown** to analyze battle situations, evaluate available moves, make strategic decisions, and automate gameplay.

## Overview

Pokemon Battle Intelligence explores how Large Language Models (LLMs) can be used to build autonomous game-playing agents.

The project integrates a locally hosted Qwen model with the Pokémon battle environment. The agent observes the current battle state, analyzes available moves and type effectiveness, considers its team's condition, and decides whether to attack or switch Pokémon.

## Key Features

- **LLM-Based Decision Making:** Uses Qwen 2:7B through Ollama to generate battle decisions.
- **Battle State Analysis:** Collects information about active Pokémon, HP, available moves, and team conditions.
- **Move Evaluation:** Analyzes move power, type effectiveness, accuracy, and priority.
- **Strategic Switching:** Considers switching Pokémon based on battle conditions.
- **Decision Validation:** Checks whether the model's selected move or Pokémon is actually available.
- **Fallback Mechanism:** Uses a random move when the LLM produces an invalid decision or encounters an error.
- **Pokémon Showdown Integration:** Uses Pokémon Showdown as the battle simulation environment.
- **Local Model Execution:** Runs Qwen through Ollama without requiring a paid LLM API.

## Architecture

```text
       Pokémon Showdown
               |
               v
          Poke-env
               |
               v
       Battle Observation
               |
               v
       Battle State Analysis
               |
               v
          Qwen 2:7B
          (via Ollama)
               |
               v
       Decision Generation
               |
               v
       Decision Validation
               |
          +----+----+
          |         |
        Valid     Invalid
          |         |
          v         v
       Execute    Fallback
       Decision   Strategy
          |         |
          +----+----+
               |
               v
       Pokémon Showdown
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Qwen 2:7B | LLM-based decision making |
| Ollama | Local LLM execution |
| Poke-env | Pokémon battle interaction |
| Pokémon Showdown | Battle simulation environment |
| Requests | Communication with Ollama API |
| Google Colab | Development and execution environment |
| Cloudflare Tunnel | Remote browser access to the Colab server |

## Project Structure

```text
Pokemon-Battle-Intelligence/
│
├── Pokemon_Battle_Intelligence.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

*The filenames above are suggested; adjust them to match your actual repository.*

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Pokemon-Battle-Intelligence.git

cd Pokemon-Battle-Intelligence
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Install Ollama

Download and install Ollama:

https://ollama.com/

Pull the Qwen model:

```bash
ollama pull qwen2:7b
```

Start the Ollama server:

```bash
ollama serve
```

### 4. Run the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, upload the notebook to Google Colab and execute the cells in sequence.

Ensure that Ollama and the Pokémon Showdown server are running before starting the agent.

## How It Works

### 1. Battle Observation

The agent collects information from the current battle, including:

- Active Pokémon and opponent Pokémon.
- Current HP percentages.
- Available moves.
- Available switching options.
- Team status.
- Move power and type effectiveness.

### 2. Decision Making

The collected battle information is passed to Qwen 2:7B.

The model evaluates the current situation and generates a decision in JSON format.

Example:

```json
{
  "action": "attack",
  "target": "thunderbolt",
  "reason": "The move provides favorable type effectiveness."
}
```

### 3. Decision Validation

Before executing a decision, the agent checks whether the selected move or Pokémon is available.

Invalid decisions are rejected to prevent illegal actions.

### 4. Battle Execution

The validated decision is converted into a Poke-env battle action and executed in Pokémon Showdown.

## Current Development Status

The project currently implements:

- [x] Pokémon Showdown environment setup.
- [x] Poke-env integration.
- [x] Battle state observation.
- [x] Move effectiveness analysis.
- [x] Qwen 2:7B integration through Ollama.
- [x] LLM-based attack and switching decisions.
- [x] Decision validation.
- [x] Fallback handling.
- [ ] Advanced damage calculation.
- [ ] Improved switching strategy.
- [ ] Long-term battle strategy and opponent behavior analysis.
- [ ] Extensive evaluation across multiple battles.

## Current Limitations

This project is an ongoing prototype.

- LLM decisions may occasionally be inaccurate.
- Switching decisions can be inefficient.
- The current move evaluation does not fully account for every battle mechanic.
- Battle performance has not yet been extensively benchmarked.
- Local Qwen inference can be relatively slow depending on available hardware.

## Future Improvements

- Integrate advanced Pokémon damage calculations.
- Improve strategic switching and team management.
- Add opponent behavior analysis.
- Introduce memory of previous battle decisions.
- Experiment with reinforcement learning.
- Compare different LLMs for battle performance.
- Evaluate the agent against multiple opponent strategies.
- Improve decision accuracy and reduce unnecessary switching.

## Learning Objectives

This project explores practical concepts in agentic AI:

- LLM-based autonomous agents.
- Structured decision generation.
- Tool and environment integration.
- State observation and action execution.
- Decision validation and error handling.
- Local LLM deployment using Ollama.

## Acknowledgements

- [Pokémon Showdown](https://github.com/smogon/pokemon-showdown)
- [Poke-env](https://github.com/hsahovic/poke-env)
- [Ollama](https://ollama.com/)
- [Qwen](https://github.com/QwenLM)

---

**Project:** Pokemon Battle Intelligence  
**Focus:** Autonomous AI Agents | LLM Reasoning | Game AI  
**Status:** Active Development
