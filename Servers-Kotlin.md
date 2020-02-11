# [kotlin-language-server](https://github.com/fwcd/kotlin-language-server)

## Requirements

- Java 8+

## Install

### Download zip file

```sh
mkdir -p ~/lsp/kotlin-language-server
cd ~/lsp/kotlin-language-server
curl -L https://github.com/fwcd/kotlin-language-server/releases/download/0.5.2/server.zip -O
unzip server.zip
```

### Registering in .vimrc

```vim
if executable(expand('~/lsp/kotlin-language-server/server/bin/kotlin-language-server'))
    au User lsp_setup call lsp#register_server({
        \ 'name': 'kotlin-language-server',
        \ 'cmd': {server_info->[
        \     &shell,
        \     &shellcmdflag,
        \     expand('~/lsp/kotlin-language-server/server/bin/kotlin-language-server')
        \ ]},
        \ 'whitelist': ['kotlin']
        \ })
endif
```
