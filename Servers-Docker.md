## [docker-langserver](https://github.com/rcjsuen/dockerfile-language-server-nodejs)

### Installing server

```sh
npm install -g dockerfile-language-server-nodejs
```

### Registering in .vimrc

```vim
if executable('docker-langserver')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'docker-langserver',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'docker-langserver', '--stdio']},
        \ 'whitelist': ['dockerfile'],
        \ })
endif
```