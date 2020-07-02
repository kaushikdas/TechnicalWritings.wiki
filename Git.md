### Git Configuration

- System (Global)
  - Location
    - Linux: `/etc/gitconfig`
    - Windows: `Program Files\Git\etc\gitconfig`
  - Command to edit: `git config --global` (`global` is a _modifier_)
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
### View Git log

```shell
$ git log -n 5                             # View recent FIVE commits

$ git log --since=2019-01-01               # Commits from 01 Jan, 2019

$ git log --until=2019-01-01               # Commits till 01 Jan, 2019

$ git log --since=2019-01-01 --until=2019-01-05               # Commits between 01-05 Jan, 2019

$ git log --author="Kaushik"               # commits from "Kaushik" (any part of the name)

$ git log --grep="bug fix"                 # commit for "bug fix" (in commit message)
```

### Git "Three Trees"
```
                add                     commit  
             -------->                 -------->
    WORKING             STAGING INDEX             REPOSITORY
             \                ^                   /
              \               |                  /
               ~----<-<-------*------<-<--------*

```