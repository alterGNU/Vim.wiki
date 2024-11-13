# Installation

- Make an archive of present ~/.vim to `~/vim_archive_<actualdate>` then install my configuration
```bash
if [ -d ~/.vim ];then mv ~/.vim ~/vim_archive_$(date +%Y%m%d%H%M%S);fi && git clone https://github.com/alterGNU42/.vim.git ~/.vim && echo -e "\n" | vim -c "PlugInstall" -c "qa" > /dev/null 2>&1
```

[🏠 Home](https://github.com/alterGNU/Vim/wiki/home)

