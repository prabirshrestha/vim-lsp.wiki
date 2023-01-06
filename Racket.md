# Racket
***
## [installing racket](https://download.racket-lang.org/)
### Linux
 Use package manager from the linux distribution you are using to install racket
### Windows
 Go to website and download racket
## [Installing server](https://github.com/jeapostrophe/racket-langserver/tree/master)
`
raco pkg install racket-langserver
`
## Registering in .vimrc

```vim
if (executable('racket'))
     au User lsp_setup call lsp#register_server({
         \ 'name': 'racket',
         \ 'cmd': {server_info->[&shell, &shellcmdflag, 'racket -l racket-langserver']},
         \ 'allowlist': ['racket']
         \ })
endif
```