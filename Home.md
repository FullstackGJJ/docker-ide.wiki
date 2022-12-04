Welcome to the docker-ide wiki!

A lot of the set up was inspired by this article https://medium.com/@ls12styler/docker-as-an-integrated-development-environment-95bc9b01d2c1

Simple code snippet that helped me figure out how to add user instead of doing everything as root in container https://gist.github.com/avishayp/33fcee06ee440524d21600e2e817b6b7 (along with adding user default shell to be zsh https://askubuntu.com/questions/1013117/i-use-zsh-as-my-regular-user-but-when-i-use-root-my-shell-is-bash-how-can-i-us)

More explanation about adding non root user to container https://engineering.bitnami.com/articles/why-non-root-containers-are-important-for-security.html

Found some useful stuff in here https://mendo.zone/fun/neovim-setup-haskell/

To allow Mac OS Docker Desktop auto complete docker commands and options https://docs.docker.com/desktop/mac/#zsh along with this blog resource when it didn't work https://daten-und-bass.io/blog/fixing-docker-command-auto-completion-in-mac-os-catalina/
```
# again: directories adapted to Catalina's default zsh installation, not e.g. via homebrew which is /usr/local/share/zsh/site-functions/

mkdir -p ~/.zsh/completion
ln -s /Applications/Docker.app/Contents/Resources/etc/docker.zsh-completion ~/.zsh/completion/_docker
ln -s /Applications/Docker.app/Contents/Resources/etc/docker-machine.zsh-completion ~/.zsh/completion/_docker-machine
ln -s /Applications/Docker.app/Contents/Resources/etc/docker-compose.zsh-completion ~/.zsh/completion/_docker-compose
```

To allow docker command auto completion while being inside of a docker zsh shell https://docs.docker.com/compose/completion/#zsh

Began exploring this for ReactJS typescript/javascript development been working great so far https://thoughtbot.com/blog/modern-typescript-and-react-development-in-vim

Exploring this for Ruby development in vim https://www.vimfromscratch.com/articles/vim-for-ruby-and-rails-in-2019

Interesting idea about using ack.vim and ripgrep vs the vanilla grep https://www.freecodecamp.org/news/how-to-search-project-wide-vim-ripgrep-ack/

Possibly useful guide on using coc.vim https://dev.to/rajikaimal/vim-auto-completion-with-coc-nvim-ie3

Post about how to make window swapping in tmux easier https://superuser.com/questions/343572/how-do-i-reorder-tmux-windows

Possible resource on running GUI apps from docker containers https://www.cloudsavvyit.com/10520/how-to-run-gui-applications-in-a-docker-container/

VIM plugin for managing windows and tabs (especially useful for checking out different branches and need to look at different things) https://github.com/tpope/vim-obsession

Using native LSP for NVIM https://www.chrisatmachine.com/Neovim/27-native-lsp/

Some cool resources for nvim https://www.notonlycode.org/neovim-lua-config/

Can write nvim plugins in aniseed that becomes lua code https://github.com/Olical/aniseed

Conjure can be used to write Scheme code in nvim https://github.com/Olical/conjure

Readline programs can use vi mode keys (https://stackoverflow.com/questions/537522/standard-python-interpreter-has-a-vi-command-mode) (http://tiswww.case.edu/php/chet/readline/rluserman.html#SEC22)

True vim functionality in shell https://github.com/ardagnir/athame

VI in ZSH https://dougblack.io/words/zsh-vi-mode.html

Opening emacs in WSL2 https://emacsredux.com/blog/2021/12/19/using-emacs-on-windows-11-with-wsl2/