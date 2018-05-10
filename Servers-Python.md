## [python-language-server](https://github.com/palantir/python-language-server)

A Python 2.7 and 3.4+ implementation of the Language Server Protocol.

### Installing server

```sh
pip install python-language-server
```

### Using [vim-lsp-python](https://github.com/ryanolsonx/vim-lsp-python) plugin

You can either register the `python-language-server` in your .vimrc yourself (as described below) or you can simply install the `vim-lsp-python` plugin, which will handle all of that for you.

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