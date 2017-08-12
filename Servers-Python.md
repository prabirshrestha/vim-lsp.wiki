# Python

## [python-language-server](https://github.com/palantir/python-language-server)

A Python 2.7 and 3.4+ implementation of the Language Server Protocol.

### Installing server

```sh
pip install python-language-server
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