# [groovy-language-server](https://github.com/prominic/groovy-language-server)

## Requirements

- Java 8+

## Install

### Checkout the project

```sh
mkdir ~/lsp
cd ~/lsp
git clone https://github.com/prominic/groovy-language-server.git
```

### Build

```sh
cd ~/lsp/groovy-language-server
./gradlew build
```

### Registering in .vimrc

```vim
if executable('java') && filereadable(expand('$HOME/lsp/groovy-language-server/build/libs/groovy-language-server-all.jar'))
  autocmd User lsp_setup call lsp#register_server({
    \'name': 'groovy-language-server',
    \'cmd': {server_info->[
    \  'java',
    \  '-jar',
    \  expand('$HOME/lsp/groovy-language-server/build/libs/groovy-language-server-all.jar')
    \]},
    \'whitelist': ['groovy']
    \})
endif
```
