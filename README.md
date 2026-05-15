# tmb

A tiny tmux session browser powered by `fzf`.

`tmb` lists existing tmux sessions and lets you pick one interactively:

- inside tmux: switches the current client to the selected session
- outside tmux: attaches to the selected session

If `fzf` is not installed and you are already inside tmux, it falls back to `tmux choose-tree -s`.

## Requirements

- Bash
- tmux
- fzf (recommended)

## Installation

Clone the repository and copy the script somewhere on your `PATH`:

```sh
git clone https://github.com/MarsDoge/tmb.git
cd tmb
install -m 0755 tmb ~/.local/bin/tmb
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```sh
tmb
```

Create tmux sessions as usual, then run `tmb` to browse and jump between them.

## License

MIT
