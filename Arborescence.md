# Arborescence

$> tree -L 3 ~/.vim

~/.vim
- ├── after/               | files in this directory will be loaded at every Vim starts, AFTER the files in ~/.vim/plugin
- │   └── ftplugin/        | files in this directory are config. files specific to a filetype: (overwrite vimrc global settings)
- │       ├── cpp.vim      | configuration file of cpp filetype
- │       ├── c.vim        | configuration file of c filetype
- │       ├── markdown.vim | configuration file of markdown filetype
- │       ├── python.vim   | configuration file of python filetype
- │       ├── sh.vim       | configuration file of bash filetype
- │       └── vim.vim      | configuration file of vim filetype
- ├── autoload/            | files in this directory will be loaded only when needed (slighty performance optimization)
- │   └── plug.vim         | plug-vim (pluggin manager)
- ├── plugin/              | files in this directory will each be run once every time Vim start (my vim homemade plugin)
- │   ├── header42.vim     | Create and insert the mandatory 42 school header
- │   ├── templateur.vim   | Create and insert templates/skeletons
- │   └── titres.vim       | Create title line
- ├── plugged/             | Default plug-vim plugin directory
- │   ├── calendar.vim     | by @itchyny      : Calendar Sync with google calendar and Tasks
- │   ├── gruvbox          | by @morhetz      : Theme & coloration retro groove
- │   ├── nerdtree         | by @scrooloose   : File system explorer
- │   ├── norminette-vim   | by @alexandregv  : Norminette checking using syntastic pluggin
- │   ├── syntastic        | by @scrooloose   : Syntax checking plugin
- │   ├── vim-man          | by @vim-utils    : View man pages in vim
- │   ├── vim-markdown-toc | by @mzlogin      : TOC for Markdown
- │   └── vimwiki          | by @vimwiki      : Personnal Wiki for vim
- ├── README.md            | github project readme file
- ├── templates/           | files in this directory are templates/skeletons used by my `templateur` plugin.
- │   └── wiki_page.txt    | templates used when a wiki page of GPW project is created
- └── vimrc                | main configuration file

[🏠 Home](https://github.com/alterGNU/Vim/wiki/home)
