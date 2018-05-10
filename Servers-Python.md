## [python-language-server](https://github.com/palantir/python-language-server)

A Python 2.7 and 3.4+ implementation of the Language Server Protocol.

### Installing server

```sh
pip install python-language-server
```

Once the `python-language-server` is installed, you can either:
1. Install [vim-lsp-python](https://github.com/ryanolsonx/vim-lsp-python)
OR
2. Register the `python-language-server` yourself in your .vimrc

### Installing [vim-lsp-python](https://github.com/ryanolsonx/vim-lsp-python)

If you'd like the `vim-lsp-python` plugin to manage registering the `python-language-server`, you can install the plugin using `vim-plug`:

```vim
" After vim-lsp, etc
Plug 'ryanolsonx/vim-lsp-python'
```

### Registering in .vimrc

```vim
if executable('pyls')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'pyls',
        \ 'cmd': {server_info->['pyls']},
        \ 'whitelist': ['python'],
        \ })
endif
```