set nocompatible               " be iMproved
filetype off                   " required!
syntax on
set nu
set cursorline
set encoding=utf-8
colorscheme elflord
set rtp+=~/.vim/bundle/vundle
call vundle#rc()
Bundle 'gmarik/vundle'
Bundle 'JavaScript-syntax'
Bundle 'Better-Javascript-Indentation'
Bundle 'jQuery'
Bundle 'The-NERD-tree'
Bundle 'int3/vim-taglist-plus'
Bundle 'vim-jsbeautify'
filetype plugin indent on
"set foldmethod=syntax
"set foldlevelstart=1
"let javaScript_fold=1
map <c-f>:call JsBeautify()<cr>
autocmd FileType javascript noremap <buffer> <c-f>:call JsBeautify()<cr>
autocmd FileType json noremap <buffer> <c-f>:call JsonBeautify()<cr>
