## [vscode-langservers-extracted](https://github.com/hrsh7th/vscode-langservers-extracted)

### [Installing server](https://www.npmjs.com/package/vscode-langservers-extracted)

```
npm install -g vscode-langservers-extracted
```

### Registering in .vimrc

```vim
if executable('vscode-json-language-server')
  augroup LspJSON
    autocmd!
    autocmd User lsp_setup call lsp#register_server({
          \ 'name': 'vscode-json-language-server',
          \ 'cmd': {server_info->[&shell, &shellcmdflag, 'vscode-json-language-server --stdio']},
          \ 'whitelist': ['json', 'jsonc'],
          \ 'initialization_options': {
          \   'provideFormatter': v:true
          \ }})
  augroup END
endif
```