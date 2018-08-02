# [Solargraph](https://github.com/castwide/solargraph)

## Installing solargraph

```sh
$ gem install solargraph
```

## In .vimrc

```vim
if executable('solargraph')
    " gem install solargraph
    au User lsp_setup call lsp#register_server({
        \ 'name': 'solargraph',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'solargraph stdio']},
        \ 'initialization_options': {"diagnostics": "true"},
        \ 'whitelist': ['ruby'],
        \ })
endif
```
 