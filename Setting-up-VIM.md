The following page describes the steps involved in setting up code highlight for shorte files in vim. The lexer for vim is fairly primitive at the moment.

## Step 1: Linking .tpl Files
Add the following line to then end of your ~/.vimrc file:

    source ~/.vim/filetype.vim

## Step 2: Creating ~/.vim/filetype.vim
Download [filetype.vim](https://raw.githubusercontent.com/bradfordelliott/shorte/master/src/syntax/vim/filetype.vim) and save it under ~/.vim/filetype.vim. You may need to create the .vim folder if it doesn't exist.

## Step 3: Creating ~/.vim/syntax/tpl.vim
Download [tpl.vim](https://raw.githubusercontent.com/bradfordelliott/shorte/master/src/syntax/vim/syntax/tpl.vim) and save it under ~/.vim/syntax/tpl.vim. You may need to create the .vim/syntax folder if it doesn't exist.
