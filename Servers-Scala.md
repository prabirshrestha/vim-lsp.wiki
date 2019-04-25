## [metals-vim](https://github.com/sourcegraph/go-langserver)

### Installing server

Check [metals' vim integration](https://scalameta.org/metals/docs/editors/vim.html) for how to download and build it the server.

### Registering in .vimrc

```vim
if executable('metals-vim')
   au User lsp_setup call lsp#register_server({
      \ 'name': 'metals',
      \ 'cmd': {server_info->['metals-vim']},
      \ 'initialization_options': { 'rootPatterns': 'build.sbt' },
      \ 'whitelist': [ 'scala', 'sbt' ],
      \ })
endif
```