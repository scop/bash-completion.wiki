This is a list of known "external" completions, i.e. ones that are not shipped with the bash-completion project but in respective upstream projects along with the executables they provide completions for, or repositories dedicated to just shipping completions. The list is probably never complete or completely up to date, but hopefully useful nevertheless.

Please keep the table sorted by the first listed executable.

| Executables | Upstream (available versions)                                                              | Path to completion script(s)              | Requires bash-completion |
|:------------|:-------------------------------------------------------------------------------------------|:------------------------------------------|:-------------------------|
| `adb`       | TODO: Android SDK | TODO | ? |
| `bat`       | [sharkdp/bat](https://github.com/sharkdp/bat) (> 0.18.1)                                   | [`/assets/completions/bat.bash.in`](https://github.com/sharkdp/bat/blob/master/assets/completions/bat.bash.in)         | &#x2705;                 |
| `fzf`       | [junegunn/fzf](https://github.com/junegunn/fzf) (>= 0.5.0 (fa5617e0))                      | [`/shell/completion.bash`](https://github.com/junegunn/fzf/blob/master/shell/completion.bash)                  | &#x2B1C;                 |
| `git`       | [git/git](https://github.com/git/git) (>= 1.4.3)                                           | [`/contrib/completion/git-completion.bash`](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) | &#x2B1C;                 |
| `mock`      | [rpm-software-management/mock](https://github.com/rpm-software-management/mock) (> 1.1.0) | [`/mock/etc/bash_completion.d/mock`](https://github.com/rpm-software-management/mock/blob/main/mock/etc/bash_completion.d/mock) | &#x2705; |
| `module`, `ml` | [cea-hpc/modules](https://github.com/cea-hpc/modules) (>= 3.2.7)                        | [`/init/bash_completion.in`](https://github.com/cea-hpc/modules/blob/master/init/bash_completion.in) | &#x2B1C;                 |
| `nmcli`     | [NetworkManager/NetworkManager](https://gitlab.freedesktop.org/NetworkManager/NetworkManager) (>= 0.9.8.0) | [`/src/nmcli/nmcli-completion`](https://gitlab.freedesktop.org/NetworkManager/NetworkManager/-/blob/main/src/nmcli/nmcli-completion) | &#x2705;                 |
| `op`        | TODO: op (>= 1.2.0) | TODO | ? |
| `reptyr`    | [nelhage/reptyr](https://github.com/nelhage/reptyr) (>= 0.7.0)                             | [`/reptyr.bash`](https://github.com/nelhage/reptyr/blob/master/reptyr.bash) | &#x2B1C;                 |
| `slackpkg`  | [rworkman/slackpkg](https://github.com/rworkman/slackpkg) (>= 15.0.4)                      | [`/files/shell-completion/slackpkg.bash`](https://github.com/rworkman/slackpkg/blob/master/files/shell-completion/slackpkg.bash)   | &#x2705;                 |
| `svn`, various `svn*` | [subversion](https://subversion.apache.org/) (>= 0.12.0) | [`/tools/client-side/bash_completion`](https://svn.apache.org/viewvc/subversion/trunk/tools/client-side/bash_completion?view=markup) | &#x2B1C; |
| `systemctl`, many more | [systemd/systemd](https://github.com/systemd/systemd) (>= 196) | [`/shell-completion/bash`](https://github.com/systemd/systemd/tree/main/shell-completion/bash) | &#x2B1C; |
| `yum`       | [rpm-software-management/yum](https://github.com/rpm-software-management/yum) (>= 3.2.26)  | [`/etc/yum.bash`](https://github.com/rpm-software-management/yum/blob/master/etc/yum.bash)                 | &#x2B1C;                 |
| (many)      | [Bash-it/bash-it](https://github.com/Bash-it/bash-it) (>= 2010-10-03 (initial commit))     | [`/completion/available/*`](https://github.com/Bash-it/bash-it/tree/master/completion/available)                 | &#x2B1C;                 |
| (many)      | [ohmybash/oh-my-bash](https://github.com/ohmybash/oh-my-bash) (>= 2017-10-10 (e65c390b))   | [`/completions/*`](https://github.com/ohmybash/oh-my-bash/tree/master/completions)                          | &#x2B1C;                 |
| (many)      | [karelzak/util-linux](https://github.com/karelzak/util-linux) (>= 2.23)                    | [`/bash-completion/*`](https://github.com/karelzak/util-linux/tree/master/bash-completion)                      | &#x2B1C;                 |
| (many)      | [rpm-software-management/yum-utils](https://github.com/rpm-software-management/yum-utils) (>= 1.1.24) | [`/yum-utils.bash`](https://github.com/rpm-software-management/yum-utils/blob/master/yum-utils.bash) | &#x2B1C;                  |
| (generator) | [spf13/cobra](https://github.com/spf13/cobra) (>= 2015-04-08 (9b2e6822, older than 0.0.5)) | [`/bash_completions.go`](https://github.com/spf13/cobra/blob/master/bash_completions.go), [`/bash_completionsV2.go`](https://github.com/spf13/cobra/blob/master/bash_completionsV2.go)                    | &#x2705;                 |
| (generator) | [kislyuk/argcomplete](https://github.com/kislyuk/argcomplete) | [`/argcomplete/shell_integration.py`](https://github.com/kislyuk/argcomplete/blob/develop/argcomplete/shell_integration.py), [`/argcomplete/bash_completion.d/python-argcomplete`](https://github.com/kislyuk/argcomplete/blob/develop/argcomplete/bash_completion.d/python-argcomplete)                    | &#x2B1C;                 |

- The checkbox in the last column shows whether the completion script has dependencies on `bash-completion`.
  The *standalone* completion scripts, which doesn't have dependencies on `bash-completion`, are listed to avoid possible name collisions with `bash-completion`.
  Also, some of the sdandalone completion scripts are forks of `bash-completions`, so that it may be useful for porting fixes in `bash-completion` to these scripts.
- The items with the first column being `(generator)` are automatic generator for completion scripts. They can be considered as an upstream of many automatically-generated completions.
