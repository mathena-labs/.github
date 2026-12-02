![Mathena Labs: open-source AI security tools. The six Phylakes tools: Kampe, Astraea, Arethusa, Circe, Pheme and Castalia.](banner.png)

# Mathena Labs

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

We build free, open-source security tools for people who work with AI. They are called the **Phylakes**, the Greek word for guardians, and each one is named for a figure from Greek myth. Every tool is defensive, runs on your own machine, and is licensed under Apache 2.0.

Each tool does one job and explains its findings in plain English. Each repository has install steps and examples in its README.

## The six tools

| Tool | What it does | Repository |
| --- | --- | --- |
| <a href="https://github.com/mathena-labs/kampe"><img src="https://raw.githubusercontent.com/mathena-labs/kampe/main/docs/assets/kampe-banner.png" width="220" alt="Kampe"></a> | **Kampe.** Ward the tools your agent can touch, and what they can do together. A local scanner for the config files that tell an AI assistant which tools it may use. | [mathena-labs/kampe](https://github.com/mathena-labs/kampe) |
| <a href="https://github.com/mathena-labs/astraea"><img src="https://raw.githubusercontent.com/mathena-labs/astraea/main/docs/assets/astraea-banner.png" width="220" alt="Astraea"></a> | **Astraea.** Weigh every finding. Keep the ones that matter. A triage layer for the SARIF, Gitleaks, Semgrep and npm audit reports you already have. | [mathena-labs/astraea](https://github.com/mathena-labs/astraea) |
| <a href="https://github.com/mathena-labs/arethusa"><img src="https://raw.githubusercontent.com/mathena-labs/arethusa/main/docs/assets/arethusa-banner.png" width="220" alt="Arethusa"></a> | **Arethusa.** Stop keys and customer data before they reach the prompt. Scans the files an assistant will read, and can sit in front of an outgoing model request. | [mathena-labs/arethusa](https://github.com/mathena-labs/arethusa) |
| <a href="https://github.com/mathena-labs/circe"><img src="https://raw.githubusercontent.com/mathena-labs/circe/main/docs/assets/circe-banner.png" width="220" alt="Circe"></a> | **Circe.** Ask your own app if it can be enchanted. A prompt-injection test kit for an LLM app or AI agent you operate. | [mathena-labs/circe](https://github.com/mathena-labs/circe) |
| <a href="https://github.com/mathena-labs/pheme"><img src="https://raw.githubusercontent.com/mathena-labs/pheme/main/docs/assets/pheme-banner.png" width="220" alt="Pheme"></a> | **Pheme.** Hear a dangerous package name before you install it. Checks the package names in a project for lookalikes on PyPI and npm. | [mathena-labs/pheme](https://github.com/mathena-labs/pheme) |
| <a href="https://github.com/mathena-labs/castalia"><img src="https://raw.githubusercontent.com/mathena-labs/castalia/main/docs/assets/castalia-banner.png" width="220" alt="Castalia"></a> | **Castalia.** A clear spring of advice a non-technical owner can act on. A plain-English security report card for a small-business domain and website. | [mathena-labs/castalia](https://github.com/mathena-labs/castalia) |

## Pick a tool

| If your problem is... | Start with |
| --- | --- |
| "My AI assistant has a lot of tools turned on and I don't know if that is safe." | [Kampe](https://github.com/mathena-labs/kampe) |
| "My scanners produce hundreds of findings and I can't tell which matter." | [Astraea](https://github.com/mathena-labs/astraea) |
| "Passwords, keys or customer data keep ending up in prompts and AI files." | [Arethusa](https://github.com/mathena-labs/arethusa) |
| "I built a chatbot or agent and want to know if it can be tricked by hidden instructions." | [Circe](https://github.com/mathena-labs/circe) |
| "I install packages an AI suggested and want to know if the names are real." | [Pheme](https://github.com/mathena-labs/pheme) |
| "I run a small business website and want to know what to fix, in plain English." | [Castalia](https://github.com/mathena-labs/castalia) |

## How to get started

1. Pick the tool above that matches your problem.
2. Open its repository and follow the **Install** section of the README.
3. Run it on something you own or are allowed to check. Every tool says so in its README.
4. If it helps, star the repository. If something breaks or confuses you, open an issue.

## More

- Website: [mathena.ai](https://mathena.ai)
- A projects page at [mathena.ai/projects](https://mathena.ai/projects) is coming soon.
- License: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). Free to use, change and share, including in commercial work.
