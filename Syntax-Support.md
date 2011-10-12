## Vim

As of June 2011, [vim-rails](https://github.com/tpope/vim-rails/) has support for rabl templates.

To manually add syntax support to vim, put this in your vim configuration file:

    au BufRead,BufNewFile *.rabl setf ruby
