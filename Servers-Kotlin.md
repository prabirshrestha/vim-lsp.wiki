# [KotlinLanguageServer](https://github.com/fwcd/KotlinLanguageServer)

## Requirements

- Java 8+

## Install

### Download jar file

```sh
mkdir -p ~/lsp/KotlinLanguageServer
cd ~/lsp/KotlinLanguageServer
curl -L https://github.com/fwcd/KotlinLanguageServer/releases/download/0.1.13/server-0.1.13.zip -O
unzip server-0.1.13.zip
```

### Registering in .vimrc

```vim
if executable(expand('~/lsp/KotlinLanguageServer/server-0.1.13/bin/server'))
    au User lsp_setup call lsp#register_server({
        \ 'name': 'KotlinLanguageServer',
        \ 'cmd': {server_info->[
        \     &shell,
        \     &shellcmdflag,
        \     expand('~/lsp/KotlinLanguageServer/server-0.1.13/bin/server')
        \ ]},
        \ 'whitelist': ['kotlin']
        \ })
endif
```
