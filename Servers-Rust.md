## [Rust Analyzer](https://rust-analyzer.github.io/manual.html)

`rust-analyzer` replaces RLS, which is now deprecated.

### Installing servier

```
rustup update
rustup component add rust-analyzer
```

### Registering in .vimrc

This code requires neovim v0.2.0+; in earlier versions, *it will cause a syntax error*.

```vim
if executable('rustup')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'rust-analyzer',
        \ 'cmd': {server_info->['rustup', 'run', 'stable', 'rust-analyzer']},
        \ 'allowlist': ['rust'],
        \ })
endif
```

## [Rust Language Server (aka RLS)](https://github.com/rust-lang-nursery/rls)

### Installing server

```
rustup update
rustup component add rls rust-analysis rust-src
```

Follow instructions at https://github.com/rust-lang/rls#setup in order to install and setup rust language server.

### Registering in .vimrc

This code requires neovim v0.2.0+; in earlier versions, *it will cause a syntax error*.

```vim
if executable('rls')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'rls',
        \ 'cmd': {server_info->['rustup', 'run', 'stable', 'rls']},
        \ 'workspace_config': {'rust': {'clippy_preference': 'on'}},
        \ 'whitelist': ['rust'],
        \ })
endif
```