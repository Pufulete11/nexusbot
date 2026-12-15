# Contributing to TicketFlow Engine

Thank you for contributing to `ticketflow-engine`!

## Getting Started

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/Pufulete11/ticketflow-engine.git
   cd ticketflow-engine
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the unit test suite (uses Node's built-in test runner):
   ```bash
   npm test
   ```

## Adding a New Language

1. Copy `locales/en.json` to `locales/<lang>.json` (e.g., `locales/es.json`).
2. Translate all string values while keeping `{placeholder}` tokens intact.
3. Add the language code under `localization.supportedLanguages` in `config.yml`.
