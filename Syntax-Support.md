## Vim

To make Vim treat `.rabl` files as `.rb` files, add this in your vim configuration file:

```vim
au BufRead,BufNewFile *.rabl setf ruby
```

Additionally, if you want Vim to highlight RABL DSL methods, create a `~/.vim/after/plugin/rabl.vim` file with this content:

```vim
au BufRead,BufNewFile *.rabl syn keyword rubyRabl node attribute object child collection attributes glue extends cache
au BufRead,BufNewFile *.rabl hi def link rubyRabl Function
```

If you're using a plugin manager such as [Pathogen][pathogen], you can use the (tiny) [vim-rabl plugin][vim-rabl].

[pathogen]: https://github.com/tpope/vim-pathogen
[vim-rabl]: https://github.com/yaymukund/vim-rabl

## [Sublime Text 2](http://www.sublimetext.com/2)

To make Sublime Text 2 treat `.rabl` files as `.rb` files, use [rabl syntax highlighter](https://github.com/nickgartmann/rabl-syntax-highlighter)

## [Atom](https://atom.io/)

To make Atom treat `.rabl` files as `.rb` files, install the [language-rabl](https://github.com/MatthewCallis/language-rabl) package from the Settings view.
