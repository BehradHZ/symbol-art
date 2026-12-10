# symbol-art

Turn images into font-aware ASCII art — locally, from a terminal-style web UI or the CLI.

## Example

**Input**

<img src="examples/behrad-input.jpg" width="420" alt="Input portrait">

**Output**

<img src="examples/behrad-output.png" width="420" alt="ASCII art output">

## Run

```bash
python -m pip install -r requirements.txt
python app.py
```

Windows: `app.cmd` · CLI: `python symbol_art.py image.png -w 60`

Enable `--colorize` in the web UI or run `python symbol_art.py image.png -w 60 --invert --colorize -o art.txt --preview art.png`. Both previews and PNG use the original image colors. Copy and TXT output contain ANSI 24-bit RGB escape sequences (displayed as colors in compatible terminals, not ordinary text editors). Without colorize, output remains plain ASCII.
