# Dotfiles

Dotfiles for my MacOS setup using a `bare` git repo.

I also utilise [Homebrew](https://brew.sh) within my setup as a package manager.

## Usage

-- TODO --

## Setting Up Your Own

I keep all of my development repos in my `Development` directory, but you can amend the following as needed.

I also use the alias `dots` to access the git repo from anywhere within my $HOME directory.

***NOTE:*** *I point git to the homebrew installation*

```bash
git init --bare $HOME/Development/dotfiles
alias dots="/opt/homebrew/bin/git --git-dir=$HOME/Development/dotfiles --work-tree=$HOME"
dots config --local status.showUntrackedFiles no
echo "alias dots="/opt/homebrew/bin/git --git-dir=$HOME/Development/dotfiles --work-tree=$HOME""
```

Then you can use the `dots` alias to add and commit as needed.
