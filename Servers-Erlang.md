# [Erlang_ls](https://github.com/erlang-ls/erlang_ls)

## Installing erlang_ls

```sh
$ git clone --depth 1 https://github.com/erlang-ls/erlang_ls.git
$ cd erlang_ls
$ make && make install
```

## In .vimrc

```vim
if executable('erlang_ls')                                                                     
    au User lsp_setup call lsp#register_server({                                                 
        \ 'name': 'erlang_ls',                                                                     
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'erlang_ls --transport stdio']},            
        \ 'whitelist': ['erlang'],                                                                 
        \ })                                                                                         
endif
```
 