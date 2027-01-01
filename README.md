# LLM-Chess-Reasoning

How does an LLM choose a chess move? Explore two games between DeepSeek V4.1 Flash and Stockfish 19, with prompts, reasoning, answers, and timing for all 69 DeepSeek decisions.

| DeepSeek played | Stockfish won by | Generated tokens |
|---|---|---:|
| [White](DeepSeek%204.1%20Flash%201017/deepseek-white/game.pgn) | 37...Rxf3# | 1,929,652 |
| [Black](DeepSeek%204.1%20Flash%201017/deepseek-black/game.pgn) | 33.h8=Q# | 1,589,937 |

**Start with [30...Rh6](DeepSeek%204.1%20Flash%201017/deepseek-black/0030-black/attempt-001/reasoning.txt).** DeepSeek generated 108,370 tokens before moving its rook to h6. Stockfish took it with a bishop and delivered checkmate two moves later.

DeepSeek used low reasoning effort through Ollama Cloud. Each turn it received the position, move history, and legal moves. Stockfish searched to depth 12 with 12 threads. DeepSeek never saw its evaluations.

Each move folder contains a `move.json`. On DeepSeek turns, open `attempt-001/reasoning.txt` to read the analysis behind the move.
