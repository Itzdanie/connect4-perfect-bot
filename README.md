# Connect 4 bot that always wins going first

Connect 4 in Python, with a computer player you can't beat if it moves first. It doesn't search
ahead. It looks up its moves in a solution someone else published, and one of the tests plays it
against every possible set of replies to make sure it holds up.

This was my midterm for ECEN 4293 (Numerical Methods) at Oklahoma State, fall 2026, built on my Lab 2
Connect 4 game. The solution data isn't mine. It's from [WeakC4](https://github.com/2swap/WeakC4) by
2swap.

## How it works

WeakC4 is a small book of positions plus 481 "steady state" diagrams. It only
guarantees a win for the player who moves first and follows it from move 1, so
the perfect bot is always Player 1. It will win, but it may take its time.

- `weakc4.py`: book lookup, mirror handling and diagram queries.
- `player.py`: `PerfectPlayer` (WeakC4), `RuleBasedPlayer` (win, block,
  then center, or a random open column when given a `seed`) and
  `CPUPlayer` (random, optional `seed`) alongside the Lab 2 players.
- Status notes: while you play, the console prints after each bot move
  whether the bot is still in the book, has left it, or has reached a
  steady state with a forced win within N more bot moves. The game window
  shows only the steady-state note. It appears once the bot reaches a
  steady state and stays up for the rest of the game, including your turns.
- `bot_vs_bot.py`: headless games, an exhaustive check, and `--show`, which
  plays one game in a window.
- `solution/`: WeakC4 data, see `solution/SOURCE.md`.

## Usage

```
python game.py                      # play second against the perfect bot
python bot_vs_bot.py                # bot vs random and rule-based opponents
python bot_vs_bot.py --exhaustive   # every Yellow reply sequence
python bot_vs_bot.py --show         # watch the bot play a random rule-based bot
python bot_vs_bot.py --show --seed 42   # replay a specific game
python -m pytest -m "not slow"      # quick tests
python -m pytest                    # includes the exhaustive test
python -m pycodestyle . --exclude=solution   # PEP 8 check
```

`--show` picks a random seed for the rule-based opponent, which plays a
random open column whenever it has no win or block, so every game differs.
The seed is printed as `Game seed: N`; pass it back with `--seed N` to
replay that game. The window stays open after the game until you close it.

## Credits and license

The solution data and `validate_solution.py` come from
[WeakC4](https://github.com/2swap/WeakC4) by 2swap, with contributions from
dave-zyx and Waffle3z, and are licensed under GPL-3.0. This project is
therefore distributed under GPL-3.0 as well (see `LICENSE`).
