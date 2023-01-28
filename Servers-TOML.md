## [Taplo](https://github.com/tamasfe/taplo)

### Installing server

Download `Taplo CLI` full release from [releases page](https://github.com/tamasfe/taplo/releases).

### Registering in .vimrc

```vim
if executable('taplo')
  augroup lsp_register_taplo
    autocmd!
    autocmd User lsp_setup call lsp#register_server({
          \ 'name': 'taplo',
          \ 'cmd': {server_info->['taplo', 'lsp', 'stdio']},
          \ 'allowlist': ['toml'],
          \ 'workspace_config': {},
          \ })
  augroup END
endif
```