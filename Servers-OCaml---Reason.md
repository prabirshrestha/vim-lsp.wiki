## [ocaml-language-server](https://github.com/freebroccolo/ocaml-language-server)

### Installing server
```sh
npm install -g ocaml-language-server
```

```vim
  if executable('ocaml-language-server')
    au User lsp_setup call lsp#register_server({
          \ 'name': 'ocaml-language-server',
          \ 'cmd': {server_info->[&shell, &shellcmdflag, 'ocaml-language-server --stdio']},
          \ 'whitelist': ['reason', 'ocaml'],
          \ })
  endif
```