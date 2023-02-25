# [Crystalline](https://github.com/elbywan/crystalline)


## Install crystalline

## In .vimrc

```vim
if executable('crystalline')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'crystalline',
        \ 'cmd': {server_info->['crystalline', '--stdio']},
        \ 'whitelist': ['crystal'],
        \ })
endif
```