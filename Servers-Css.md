## [vscode-css-languageserver-bin](https://github.com/vscode-langservers/vscode-css-languageserver-bin)

**Note: Although it is named css language server, it works with less and sass files.**

### Installing server

```sh
npm install -g vscode-css-languageserver-bin
```

### Registering in .vimrc

```vim
if executable('css-languageserver')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'css-languageserver',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'css-languageserver --stdio']},
        \ 'whitelist': ['css', 'less', 'sass'],
        \ })
endif
```

## [vscode-langservers-extracted](https://github.com/hrsh7th/vscode-langservers-extracted)

Alternatively, you can install vscode-langservers-extracted.

### [Installing server](https://www.npmjs.com/package/vscode-langservers-extracted)

```
npm install -g vscode-langservers-extracted
```

### Registering in .vimrc

```vim
if executable('vscode-css-language-server')
  " npm i -g vscode-langservers-extracted
  autocmd User lsp_setup call lsp#register_server({
        \ 'name': 'vscode-css-language-server',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'vscode-css-language-server --stdio']},
        \ 'whitelist': ['css', 'less', 'sass'],
        \ 'initialization_options': {
        \   'provideFormatter': v:true
        \ },
        \ })
endif
```