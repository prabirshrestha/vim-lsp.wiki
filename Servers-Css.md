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