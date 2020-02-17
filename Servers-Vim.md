## [vim-language-server](https://github.com/iamcco/vim-language-server)

### [Installing server](https://www.npmjs.com/package/vim-language-server)

```
npm install -g vim-language-server
```

### Registering in .vimrc

```vim
if executable('vim-language-server')
  augroup LspVim
    autocmd!
    autocmd User lsp_setup call lsp#register_server({
        \ 'name': 'vim-language-server',
        \ 'cmd': {server_info->['vim-language-server', '--stdio']},
        \ 'whitelist': ['vim'],
        \ 'initialization_options': {
        \   'iskeyword': '@,48-57,_,192-255,-#',
        \   'vimruntime': expand($VIMRUNTIME),
        \   'suggest': { 'fromVimruntime': v:true },
        \ }})
  augroup END
endif
```