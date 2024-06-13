# [Erlang LS](https://github.com/erlang-ls/erlang_ls)

## Installing Erlang LS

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

# [ELP](https://github.com/whatsapp/erlang-language-platform)

## Installing ELP

Please refer to the [official documentation](https://whatsapp.github.io/erlang-language-platform/docs/get-started/install/) for how to install ELP from binary or from source.

## In .vimrc

```vim
if executable('elp')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'elp',
        \ 'cmd': {server_info->['elp', 'server']},
        \ 'allowlist': ['erlang'],
        \ })
endif
```
