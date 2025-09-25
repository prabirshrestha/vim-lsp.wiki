## [vscode-html-languageserver](https://github.com/vscode-langservers/vscode-html-languageserver-bin)

### Installation

`npm install --global vscode-html-languageserver-bin`

### Registration
```viml
if executable('html-languageserver')
  au User lsp_setup call lsp#register_server({
    \ 'name': 'html-languageserver',
    \ 'cmd': {server_info->[&shell, &shellcmdflag, 'html-languageserver --stdio']},
    \ 'whitelist': ['html'],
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
if executable('vscode-html-language-server')
  autocmd User lsp_setup call lsp#register_server({
        \ 'name': 'vscode-html-language-server',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'vscode-html-language-server --stdio']},
        \ 'whitelist': ['html'],
        \ 'initialization_options': {
        \   'provideFormatter': v:true,
        \   'embeddedLanguages': {'css': v:true, 'javascript': v:true}
        \ },
        \ })
endif
```