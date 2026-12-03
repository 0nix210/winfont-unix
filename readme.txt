1. download https://github.com/0nix210/winfont-unix/archive/refs/heads/main.zip
2. extract
3. copy winfont-unix-main folder to:

mac: ~/Library/Fonts/ (local user) or/and /Library/Fonts/ (system wide)
linux/bsd: ~/.local/share/fonts/ (local user) or/and /usr/local/share/fonts/ (system wide)

linux quick:

curl -L https://github.com/0nix210/winfont-unix/archive/refs/heads/main.zip --output /tmp/winfont-unix-main.zip
mkdir ~/.local/share/fonts/
unzip /tmp/winfont-unix-main.zip ~/.local/share/fonts/
find ~/.local/share/fonts/winfont-unix-main -type d -exec chmod 755 {} +
find ~/.local/share/fonts/winfont-unix-main -type f -exec chmod 644 {} +
fc-cache -frv
