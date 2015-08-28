[back](https://github.com/Retiebralanak/otrs4/wiki)

**vim is not remembering last position**

[source link](http://askubuntu.com/questions/223018/vim-is-not-remembering-last-position)

    Resolved it :
    /etc/vim/vimrc

    Already contains necessary feature. Just need to uncomment it:

    " Uncomment the following to have Vim jump to the last position when
    " reopening a file
    if has("autocmd")
      au BufReadPost * if line("'\"") > 1 && line("'\"") <= line("$") | exe "normal! g'\"" | endif
    endif

    (Infact, you can refer to /usr/share/vim/vim73/vimrc_example.vim also)

[back](https://github.com/Retiebralanak/otrs4/wiki)