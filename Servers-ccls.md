## [ccls](https://github.com/MaskRay/ccls)

### Installing server

See [wiki/Home](https://github.com/MaskRay/ccls/wiki/Home) for build instructions.

### Registering in .vimrc

```vim
if executable('ccls')
   au User lsp_setup call lsp#register_server({
      \ 'name': 'ccls',
      \ 'cmd': {server_info->['ccls']},
      \ 'root_uri': {server_info->lsp#utils#path_to_uri(lsp#utils#find_nearest_parent_file_directory(lsp#utils#get_buffer_path(), 'compile_commands.json'))},
      \ 'initialization_options': {},
      \ 'whitelist': ['c', 'cpp', 'objc', 'objcpp', 'cc'],
      \ })
endif
```

* [ccls/wiki/vim-lsp](https://github.com/MaskRay/ccls/wiki/vim-lsp)