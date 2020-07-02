## [intelephense](https://github.com/bmewburn/intelephense-docs)

A node implementation. **Recommended** (way faster than php-language-server)

### [Installing server](https://www.npmjs.com/package/intelephense)

```
npm -g install intelephense
```

### Registering in .vimrc

- Please set `storagePath` to any directory, e.g. `'storagePath': '/tmp/intelephense'`
- Refer to "Configuration Options" in [intellephens-docs](https://github.com/bmewburn/intelephense-docs) for configuration of `workspace_config`.

```vim
if executable('intelephense')
  augroup LspPHPIntelephense
    au!
    au User lsp_setup call lsp#register_server({
        \ 'name': 'intelephense',
        \ 'cmd': {server_info->[&shell, &shellcmdflag, 'intelephense --stdio']},
        \ 'whitelist': ['php'],
        \ 'initialization_options': {'storagePath': '/tmp/intelephense'},
        \ 'workspace_config': {
        \   'intelephense': {
        \     'files': {
        \       'maxSize': 1000000,
        \       'associations': ['*.php', '*.phtml'],
        \       'exclude': [],
        \     },
        \     'completion': {
        \       'insertUseDeclaration': v:true,
        \       'fullyQualifyGlobalConstantsAndFunctions': v:false,
        \       'triggerParameterHints': v:true,
        \       'maxItems': 100,
        \     },
        \     'format': {
        \       'enable': v:true
        \     },
        \   },
        \ }
        \})
  augroup END
endif
```

## [php-language-server](https://github.com/felixfbecker/php-language-server)
A pure PHP implementation of the open [Language Server Protocol](https://github.com/Microsoft/language-server-protocol).
Provides static code analysis for PHP for any IDE.

Uses the great [Tolerant PHP Parser](https://github.com/Microsoft/tolerant-php-parser),
[phpDocumentor's DocBlock reflection](https://github.com/phpDocumentor/ReflectionDocBlock)
and an [event loop](http://sabre.io/event/loop/) for concurrency.

### Installing server with Plug in .vimrc

```vim
Plug 'felixfbecker/php-language-server', {'do': 'composer install && composer run-script parse-stubs', for: []}
```

### Registering in .vimrc

```vim
au User lsp_setup call lsp#register_server({                                    
     \ 'name': 'php-language-server',                                            
     \ 'cmd': {server_info->['php', expand('~/.vim/plugged/php-language-server/bin/php-language-server.php')]},
     \ 'whitelist': ['php'],                                                     
     \ })
```
