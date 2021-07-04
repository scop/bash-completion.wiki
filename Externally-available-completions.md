This is a list of known "external" completions, i.e. ones that are not shipped with the bash-completion project but in respective upstream projects along with the executables they provide completions for, or repositories dedicated to just shipping completions. The list is probably never complete or completely up to date, but hopefully useful nevertheless.

Please keep the table sorted by the first listed executable.

| Executables | Upstream                               | Upstream version | Completion script                        |
|:------------|:---------------------------------------|:-----------------|:-----------------------------------------|
| `bat`       | https://github.com/sharkdp/bat         | > 0.18.1         | `assets/completions/bat.bash.in`         |
| `git`       | https://github.com/git/git             | >= 1.4.3         | `contrib/completion/git-completion.bash` |
| `slackpkg`  | https://github.com/rworkman/slackpkg   | >= 15.0.4        | `files/shell-completion/slackpkg.bash`   |
| (many)      | https://github.com/karelzak/util-linux | >= 2.23          | `bash-completion/*`                      |

The below is the list of the completions independent of `bash-completion`. These completions share the same naming convenation of the completion functions with `bash-completion`.

| Executables | Upstream                               | Upstream version               | Completion script        |
|:------------|:---------------------------------------|:-------------------------------|:-------------------------|
| `fzf`       | https://github.com/junegunn/fzf        | >= 0.5.0 (fa5617e0)            | `shell/completion.bash`  |
| (many)      | https://github.com/Bash-it/bash-it     | >= 2010-10-03 (initial commit) | `completion/available/*` |
| (many)      | https://github.com/ohmybash/oh-my-bash | >= 2017-10-10 (e65c390b)       | `completions/*`          |
