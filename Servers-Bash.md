## [bash-language-server](https://github.com/bash-lsp/bash-language-server)

### [Installing server](https://www.npmjs.com/package/bash-language-server)

```
npm i -g bash-language-server
```

### Registering in .vimrc

```vim
if executable('bash-language-server')
  augroup LspBash
    autocmd!
    autocmd User lsp_setup call lsp#register_server({
          \ 'name': 'bash-language-server',
          \ 'cmd': {server_info->[&shell, &shellcmdflag, 'bash-language-server start']},
          \ 'allowlist': ['sh'],
          \ })
  augroup END
endif
```