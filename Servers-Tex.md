## [TexLab](https://github.com/latex-lsp/texlab)

### Installing server

See [README](https://github.com/latex-lsp/texlab#readme).

### Registering in .vimrc

```vim
if executable(expand('/path/to/texlab'))
  autocmd User lsp_setup call lsp#register_server({
        \'name': 'texlab',
        \'cmd': {server_info->[expand('/path/to/texlab')]},
        \'whitelist': ['tex']
        \})
endif
```