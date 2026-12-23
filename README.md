# yottayoshida/homebrew-tap

Homebrew formulae for [yottayoshida](https://github.com/yottayoshida) projects.

## Usage

```bash
brew install yottayoshida/tap/<formula>
```

Since 6.0.0, Homebrew refuses to load a formula from a third-party tap until you trust the formula or its tap. The full name above trusts that one formula for you. To install by short name, trust it first:

```bash
brew tap yottayoshida/tap
brew trust --formula yottayoshida/tap/<formula>
brew install <formula>
```

## Available Formulae

| Formula | Description | Source |
|---------|-------------|--------|
| [lkr](Formula/lkr.rb) | LLM Key Ring — manage LLM API keys via macOS Keychain | [llm-key-ring](https://github.com/yottayoshida/llm-key-ring) |
| [omamori](Formula/omamori.rb) | AI Agent's Omamori — protect your system from dangerous AI CLI commands | [omamori](https://github.com/yottayoshida/omamori) |
| [sideeye](Formula/sideeye.rb) | Deterministic crash-consistency checker for command-line tools | [sideeye](https://github.com/yottayoshida/sideeye) |
