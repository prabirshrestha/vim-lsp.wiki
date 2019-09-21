# [KotlinLanguageServer](https://github.com/fwcd/kotlin-language-server)

## Requirements

- Java 8+

## Install

### Download jar file

```sh
mkdir -p ~/lsp/KotlinLanguageServer
cd ~/lsp/KotlinLanguageServer
curl -L https://github.com/fwcd/kotlin-language-server/releases/download/0.3.0/server.zip -O
unzip server.zip
```

### Registering in .vimrc

```vim
if executable(expand('~/lsp/KotlinLanguageServer/server/bin/kotlin-language-server'))
    au User lsp_setup call lsp#register_server({
        \ 'name': 'KotlinLanguageServer',
        \ 'cmd': {server_info->[
        \     &shell,
        \     &shellcmdflag,
        \     expand('~/lsp/KotlinLanguageServer/server/bin/kotlin-language-server')
        \ ]},
        \ 'whitelist': ['kotlin']
        \ })
endif
```
