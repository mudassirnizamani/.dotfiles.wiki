In Linux, you do:

1. Download (any) Nerdfont.
   You can download from here: \\
   https://www.nerdfonts.com/font-downloads

I like to use JetBrainsMono
https://github.com/ryanoasis/nerd-fonts/releases/download/v3.2.1/JetBrainsMono.zip

2. Extract.

3. put the extracted folder into `/usr/.local/share/fonts` if you want them to be installed only to your user, or '/usr/share/fonts' if you want them installed globally.

4. Rebuild font cache by running 'fc-cache -f -v'

5. Now if you open preferences in your terminal, you should be able to select the font you just installed.

That should be it. For terminal emulators like alacritty, you need to specify fonts in the alacritty.toml file, or kitty.conf for kitty terminal