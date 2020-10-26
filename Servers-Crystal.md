## [Scry](https://github.com/crystal-lang-tools/scry)

### Installing Server

Follow these steps to install Scry: https://github.com/crystal-lang-tools/scry#installation

If you are archlinux user, you can also get from [AUR](https://aur.archlinux.org/packages/scry-git/).

### Registering in .vimrc

```vim
if executable('scry')
    au User lsp_setup call lsp#register_server({
        \ 'name': 'scry',
        \ 'cmd': {server_info->['scry', '--stdio']},
        \ 'whitelist': ['crystal', 'ecrystal'],
        \ })
endif

```