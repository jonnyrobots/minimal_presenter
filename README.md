# minimal presenter

Opens a Google Slides presentation in a minimal Chrome window so you can use presenter view and still see your notes while screen-sharing.

## Requirements

- macOS
- Google Chrome installed at `/Applications/Google Chrome.app`
- Python 3 (ships with macOS)

## Install

```bash
git clone https://github.com/YOUR_USERNAME/minimal_presenter.git
cd minimal_presenter
chmod +x minimalpresenter
ln -sf "$PWD/minimalpresenter" ~/.local/bin/minimalpresenter
```

> If `~/.local/bin` isn't on your `PATH`, add this to your shell config (`~/.zshrc` or `~/.bash_profile`):
> ```bash
> export PATH="$HOME/.local/bin:$PATH"
> ```

## Usage

**Interactive** — prompts you for the URL:
```bash
minimalpresenter
```

**Direct** — opens immediately:
```bash
minimalpresenter --url "https://docs.google.com/presentation/d/YOUR_ID/edit"
```
