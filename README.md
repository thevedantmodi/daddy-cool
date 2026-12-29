# daddycool

Chat with a local LLM in your terminal. It runs entirely on your Mac: no
account, no API key, and no network access once the model is downloaded.

It is one Python script built on [mlx-vlm](https://pypi.org/project/mlx-vlm/).
By default it runs
[Gemma 4 26B (heretic, 4-bit)](https://huggingface.co/mlx-community/gemma-4-26B-A4B-it-heretic-4bit).

> **Note:** the default model is an uncensored variant of Gemma, with its
> refusals largely removed. You can [use a different model](#use-a-different-model).

## Requirements

- A Mac with Apple silicon. The default model uses about 15 GB of memory, so
  32 GB is recommended (developed on an M1 Pro with 32 GB).
- About 15 GB of free disk space
- [uv](https://docs.astral.sh/uv/), which installs Python and the dependencies
  the first time you run the script
- The Hugging Face CLI (`hf`), to download the model

## Install

```bash
brew install uv hf

# Download the model (about 15 GB)
hf download mlx-community/gemma-4-26B-A4B-it-heretic-4bit

# Get the script and put it on your PATH
git clone https://github.com/thevedantmodi/daddy-cool.git
cd daddy-cool
mkdir -p ~/.local/bin
ln -s "$PWD/daddycool" ~/.local/bin/daddycool
```

Then start chatting:

```bash
daddycool
```

The first run takes longer while uv installs the dependencies.

If you get `command not found`, add this line to `~/.zshrc` and open a new
terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Keep the cloned folder where it is, because the command links to it.

### Update

Run this inside the cloned folder:

```bash
git pull
```

### Uninstall

```bash
rm ~/.local/bin/daddycool
```

Then delete the cloned folder. The model stays in `~/.cache/huggingface/hub`
until you delete it too.

## Usage

```bash
daddycool                                # interactive chat
daddycool "explain DNS simply"           # one answer, then exit
daddycool -f notes.pdf "summarize this"  # include a file (repeat -f for more)
cat log.txt | daddycool "what broke?"    # include piped text
daddycool "write a haiku" > haiku.md     # save a reply as markdown
```

### Chat commands

| Command | What it does |
|---|---|
| `/file <path>...` | Attach files to your next message |
| `/max <number>` | Limit reply length in tokens, from now on |
| `/max` | Show the current limit |
| `/clear` | Start a new chat |
| `/help` | List the commands |
| `/exit` | Quit (or press Ctrl-D) |
| `"""` | Start and end a multi-line message |
| Ctrl-C | Stop a reply |

You can attach text and code files, PDFs that contain text (not scans), and
images. Quote paths that contain spaces: `/file "my notes.txt"`.

### Options

| Option | Default | What it does |
|---|---|---|
| `-f`, `--file PATH` | | Include a file |
| `--max-tokens N` | 4096 | Longest reply allowed |
| `--temperature T` | 0.7 | 0 is predictable, higher is more varied |
| `--raw` | off | Show the markdown source instead of formatting it |

## Use a different model

Download another MLX model that mlx-vlm supports, then set `DADDYCOOL_MODEL`:

```bash
hf download <owner>/<model>
DADDYCOOL_MODEL=<owner>/<model> daddycool
```

Only the default model has been tested.

## Good to know

- **The model loads on every run**, which takes several seconds. To avoid
  that, keep one chat open and use `/clear` to start over.
- **Each running copy loads its own model.** Two at once need twice the memory.
- **Chats are not saved** when you exit.
- **Offline by default.** The script won't download a missing model, so run
  `hf download` first.
- **Pasting several lines** sends each one as its own message unless you wrap
  them in `"""`.
