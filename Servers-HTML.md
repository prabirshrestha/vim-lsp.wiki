### [vscode-html-languageserver](https://github.com/vscode-langservers/vscode-html-languageserver-bin)

### Installation
Presently there is only the extracted vscode-html language server.

`npm install --global vscode-html-languageserver-bin`

### Registration
```viml
if executable('html-languageserver')                         
  au User lsp_setup call lsp#register_server({               
    \ 'name': 'html-languageserver',                     
    \ 'cmd': {server_info->[&shell, &shellcmdflag, 'html-languageserver --stdio']},                                   
    \ 'whitelist': ['html'],                             
  \ })                                                       
endif                                                        
```