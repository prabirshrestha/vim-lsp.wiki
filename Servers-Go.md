## [go-langserver](https://github.com/sourcegraph/go-langserver)

**NOTE:** As of Dec 10 2017, the go-langserver does NOT support autocompletion.

### Installing server

```sh
go get -u github.com/sourcegraph/go-langserver
```

### Registering in .vimrc

```vim
if executable('go-langserver')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'go-langserver',
        \ 'cmd': {server_info->['go-langserver', '-mode', 'stdio']},
        \ 'whitelist': ['go'],
        \ })
endif
```