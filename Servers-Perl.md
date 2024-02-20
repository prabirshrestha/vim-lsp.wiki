## [PLS](https://github.com/FractalBoy/perl-language-server)

The `PLS` Perl module implements the Language Server Protocol for Perl 5 code.  It will probably work with Perl 7 code, as well (untested).

### Installing server
```sh
cpanm PLS
```

### Registering in .vimrc

```vim
if executable('pls')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'pls',
        \ 'cmd': {server_info->['pls']},
        \ 'allowlist': ['perl'],
        \ })
endif
```