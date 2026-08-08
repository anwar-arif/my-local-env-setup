## cmux setup
cmux is a lightweight, native macOS terminal built on Ghostty for managing multiple AI coding agents.  
It features vertical tabs, a notification panel, and a socket-based control API.  

cmux looks for configuration in these locations (in order):
```shell
~/.config/ghostty/config
~/Library/Application Support/com.mitchellh.ghostty/config
```

### Install cmux
```shell
brew tap manaflow-ai/cmux
brew install --cask cmux
```

### Configure theme
Read the full doc from here [https://ghostty.org/docs/features/theme](https://ghostty.org/docs/features/theme)  

1. list available themes
```shell
ghostty +list-themes
```
2. use the theme (e.g. `Dracula`)
```shell
echo "theme = Dracula" >> ~/.config/ghostty/config
```