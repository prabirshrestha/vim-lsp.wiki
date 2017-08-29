## [Rust Language Server (aka RLS)](https://github.com/rust-lang-nursery/rls)

**RLS is in the alpha stage of development.** It may not work as expected in some cases.

### Installing server

Follow instructions at https://github.com/rust-lang-nursery/rls#setup in order to install and setup rust language server.

### Registering in .vimrc

```vim
if executable('rls')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'rls',
        \ 'cmd': {server_info->['rustup', 'run', 'nightly', 'rls']},
        \ 'whitelist': ['rust'],
        \ })
endif
```