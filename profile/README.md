# Deckodex

Card databases, deck builders, tournament meta and prices at [deckodex.com](https://deckodex.com).

[![npm](https://img.shields.io/npm/v/%40deckodex%2Ftcg-data?label=npm&color=cb3837)](https://www.npmjs.com/package/@deckodex/tcg-data)
[![JSR](https://jsr.io/badges/@deckodex/tcg-data)](https://jsr.io/@deckodex/tcg-data)
[![PyPI](https://img.shields.io/pypi/v/deckodex?label=PyPI&color=3775a9)](https://pypi.org/project/deckodex/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Deckodex%2Ftcg--cards-ffd21e?logo=huggingface&logoColor=000)](https://huggingface.co/datasets/Deckodex/tcg-cards)
[![Kaggle](https://img.shields.io/badge/Kaggle-tcg--card--database-20beff?logo=kaggle&logoColor=fff)](https://www.kaggle.com/datasets/marko507/tcg-card-database)
[![Postman](https://img.shields.io/badge/Postman-Deckodex%20API-ff6c37?logo=postman&logoColor=fff)](https://www.postman.com/deckodex/deckodex)
[![API](https://img.shields.io/badge/API-deckodex.com%2Fdevelopers-f59e0b)](https://deckodex.com/developers)

### Games
- [Cyberpunk TCG](https://deckodex.com/cyberpunk): cards, sets, tournament meta and prices
- [Gundam Card Game](https://deckodex.com/gundam): cards, GD07 spoilers, meta tier lists and prices
- [Naruto Card Game](https://deckodex.com/naruto): cards, glossary and deck builder

### Repositories & API
- [`deckodex/tcg-data`](https://github.com/deckodex/tcg-data): weekly JSON, CSV and JSONL snapshots plus [npm](https://www.npmjs.com/package/@deckodex/tcg-data), [JSR](https://jsr.io/@deckodex/tcg-data), [PyPI](https://pypi.org/project/deckodex/) [Hugging Face](https://huggingface.co/datasets/Deckodex/tcg-cards) and [Kaggle](https://www.kaggle.com/datasets/marko507/tcg-card-database) datasets
- [`deckodex/tcg-discord-bot`](https://github.com/deckodex/tcg-discord-bot): self-hosted Discord lookup bot template (TypeScript & Python) using `@deckodex/tcg-data` and `deckodex`
- [`deckodex/deckodex-mcp`](https://github.com/deckodex/deckodex-mcp): remote MCP connector (`https://deckodex.com/mcp`) for Claude, ChatGPT and Cursor ([setup guide](https://deckodex.com/assistant))
- [Public API](https://deckodex.com/developers): read-only JSON endpoints (`CORS: *`, cached hourly) at `https://deckodex.com/api/v1/games` ([Postman](https://www.postman.com/deckodex/deckodex))
