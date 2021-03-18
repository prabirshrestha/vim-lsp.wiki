# Clojure

## [clojure-lsp](https://github.com/clojure-lsp/clojure-lsp)

### Installing Language Server

- Follow instructions [here](https://clojure-lsp.github.io/clojure-lsp/installation/)

### Registration
```vim
au User lsp_setup call lsp#register_server({
      \ 'name': 'clojure-lsp',
      \ 'cmd': {server_info->[&shell, &shellcmdflag, '$PATH_TO_CLOJURE_LSP']},
      \ 'allowlist': ['clojure', 'clojurescript']
      \ })
```

## [clj-kondo](https://github.com/clj-kondo/clj-kondo.lsp)

### Installation
- Navigate to the latest [clj-kondo release](https://github.com/clj-kondo/clj-kondo/releases/latest)
- Download the `clj-kondo-lsp-server-SOME-DATE-standalone.jar`
- Move it to somewhere not likely to be deleted (`~` for me)

### Registration

```vim
  au User lsp_setup call lsp#register_server({
    \ 'name': 'clj-kondo',
    \ 'cmd': {server_info->[&shell, &shellcmdflag, 'java -jar ~/clj-kondo-lsp']},
    \ 'allowlist': ['clojure', 'clojurescript']
    \ })
endif
```

> *Note:* the supported lsp feature set is wildly different between these servers.