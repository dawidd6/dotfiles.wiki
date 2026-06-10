1. Install [Homebrew](https://brew.sh).

1. Initialize dotfiles:

    ```sh
    git clone --bare https://github.com/dawidd6/dotfiles ~/.dotfiles
    git --git-dir ~/.dotfiles config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
    git --git-dir ~/.dotfiles fetch origin
    git --git-dir ~/.dotfiles branch --set-upstream-to origin/master master
    git --git-dir ~/.dotfiles --work-tree ~ checkout --force
    ```

1. Install things:

    ```sh
    brew bundle install --global
    ```

1. Set shell:

    ```sh
    echo /home/linuxbrew/.linuxbrew/bin/fish | sudo tee --append /etc/shells
    sudo chsh --shell /home/linuxbrew/.linuxbrew/bin/fish "$(whoami)"
    ```

1. Profit.
