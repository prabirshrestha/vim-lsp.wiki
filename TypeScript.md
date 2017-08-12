# TypeScript

## [typescript-language-server](https://github.com/prabirshrestha/typescript-language-server)

### Installing server

```sh
npm install -g typescript typescript-language-server
```
**Note: `tsserver` is required to be in path.**

### Registering in .vimrc

```vim
if executable('typescript-language-server')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'typescript-language-server',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'typescript-language-server', '--stdio']},
        \ 'whitelist': ['typescript'],
        \ })
endif
```