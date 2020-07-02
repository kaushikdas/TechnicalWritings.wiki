### Git Configuration

- System
  - Location
    - Linux: `/etc/gitconfig`
    - Windows: `Program Files\Git\etc\gitconfig`
  - Command to edit: `git config --global` (`system` is a _modifier_)
- User
  - Location
    - Linux: `~/.gitconfig`
    - Windows: `<User Settings Folder>\.gitconfig`
  - Command to edit: `git config --user`
- Project
  - Location: `<git_project>/.gitconfig`
  - Command to edit: `git config` (_this the default one and therefore does not need any modifier_)
- Examples:
    ```shell
    $ git config --global user.name "Kaushik Das"                         # set user name
    $ git config user.name                                                # will show set config item (user.name)
    Kaushik Das
    $ git config --global user.email "xxxkaushikxxx@xxx.com"              # set user email
    $ git config --global code.editor "notepad.exe"                       # sets the editor
    $ git config --global color.ui true                                   # sets multi-color for UI
    $ git config --list                                                   # will show list of all config items
    ```
### Git Auto-completion
- By pressing `TAB` key for Git command
- For Linux and Mac, for Windows it will be enabled by default

```shell
# Edit ~/.bashrc or ~/.bash_profile

if [ -f ~/.git-completion.bash ]; then    # downloaded this file from git's github repo
    source ~/.git-completion.bash
fi 
```
a