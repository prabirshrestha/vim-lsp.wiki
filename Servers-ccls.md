## [ccls](https://github.com/MaskRay/ccls)

### Installing server

See [Getting-started](https://github.com/MaskRay/ccls/wiki/Getting-started) for build instructions.

### Registering in .vimrc

```vim
if executable('ccls')
   au User lsp_setup call lsp#register_server({
      \ 'name': 'ccls',
      \ 'cmd': {server_info->['ccls']},
      \ 'root_uri': {server_info->lsp#utils#path_to_uri(lsp#utils#find_nearest_parent_file_directory(lsp#utils#get_buffer_path(), 'compile_commands.json'))},
      \ 'initialization_options': { 'cacheDirectory': '.ccls-cache' },
      \ 'whitelist': ['c', 'cpp', 'objc', 'objcpp', 'cc'],
      \ })
endif
```

* [ccls/wiki/vim-lsp](https://github.com/MaskRay/ccls/wiki/vim-lsp)