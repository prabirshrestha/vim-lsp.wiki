## [intelephense](https://www.npmjs.com/package/intelephense)

A node implementation. **Recommended** (way faster than php-language-server)

`npm -g install intelephense`

### Registering in .vimrc
```vim
au User lsp_setup call lsp#register_server({
    \ 'name': 'intelephense',
    \ 'cmd': {server_info->['node', expand('PATH_TO_GLOBAL_NODE_MODULES/intelephense/lib/intelephense.js'), '--stdio']},
    \ 'initialization_options': {"storagePath": "PATH_TO_TEMP_FOLDER/intelephense"},
    \ 'whitelist': ['php'],
    \ 'workspace_config': { 'intelephense': {
    \   'files.associations': ['*.php'],
    \ }},
    \ })
```

If you don't have a `~/.npm-global` folder, then probably `/usr/lib/node_modules/`.

## [php-language-server](https://github.com/felixfbecker/php-language-server)
A pure PHP implementation of the open [Language Server Protocol](https://github.com/Microsoft/language-server-protocol).
Provides static code analysis for PHP for any IDE.

Uses the great [Tolerant PHP Parser](https://github.com/Microsoft/tolerant-php-parser),
[phpDocumentor's DocBlock reflection](https://github.com/phpDocumentor/ReflectionDocBlock)
and an [event loop](http://sabre.io/event/loop/) for concurrency.

### Installing server with Plug in .vimrc

```vim
Plug 'felixfbecker/php-language-server', {'do': 'composer install && composer run-script parse-stubs'}
```

### Registering in .vimrc

```vim
au User lsp_setup call lsp#register_server({                                    
     \ 'name': 'php-language-server',                                            
     \ 'cmd': {server_info->['php', expand('~/.vim/plugged/php-language-server/bin/php-language-server.php')]},
     \ 'whitelist': ['php'],                                                     
     \ })
```


