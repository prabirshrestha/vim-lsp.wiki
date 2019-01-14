## [go-langserver](https://github.com/sourcegraph/go-langserver)

### Installing server

Pick any one of the following servers.

```sh
go get -u golang.org/x/tools/cmd/golsp
go get -u github.com/sourcegraph/go-langserver
go get -u github.com/saibing/bingo
```

### Registering in .vimrc

```vim
if executable('golsp')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'golsp',
        \ 'cmd': {server_info->['golsp', '-mode', 'stdio']},
        \ 'whitelist': ['go'],
        \ })
endif
```

```vim
if executable('go-langserver')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'go-langserver',
        \ 'cmd': {server_info->['go-langserver', '-gocodecompletion']},
        \ 'whitelist': ['go'],
        \ })
endif
```

```vim
if executable('bingo')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'bingo',
        \ 'cmd': {server_info->['bingo', '-mode', 'stdio']},
        \ 'whitelist': ['go'],
        \ })
endif
```