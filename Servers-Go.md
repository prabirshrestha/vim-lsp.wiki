## [go-langserver](https://github.com/sourcegraph/go-langserver)

### Installing server

Pick any one of the following servers.

```sh
go install golang.org/x/tools/gopls@latest
go install github.com/sourcegraph/go-langserver@latest
```

### Registering in .vimrc
#### gopls
```vim
if executable('gopls')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'gopls',
        \ 'cmd': {server_info->['gopls', '-remote=auto']},
        \ 'allowlist': ['go'],
        \ })
    autocmd BufWritePre *.go LspDocumentFormatSync
endif
```
Alternatively if you are a Plug user you may also register the gopls lsp using:
```
Plug 'prabirshrestha/vim-lsp'
...
Plug 'piec/vim-lsp-gopls'
```

----
#### go-langserver
```vim
if executable('go-langserver')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'go-langserver',
        \ 'cmd': {server_info->['go-langserver', '-gocodecompletion']},
        \ 'whitelist': ['go'],
        \ })
    autocmd BufWritePre *.go LspDocumentFormatSync
endif
```
