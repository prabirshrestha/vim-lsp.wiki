## [go-langserver](https://github.com/sourcegraph/go-langserver)

### Installing server

```sh
go get -u github.com/sourcegraph/go-langserver
```

### Registering in .vimrc

```vim
if executable('go-langserver')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'go-langserver',
        \ 'cmd': {server_info->['go-langserver', '-gocodecompletion']},
        \ 'whitelist': ['go'],
        \ })
endif
```