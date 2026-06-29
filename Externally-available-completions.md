This is a list of known "external" completions, i.e. ones that are not shipped with the bash-completion project but in respective upstream projects along with the executables they provide completions for, or repositories dedicated to just shipping completions. The list is probably never complete or completely up to date, but hopefully useful nevertheless.

Please keep the table sorted by the first listed executable.

Executables that can output their completion script to stdout are not listed here; rather we should add a "fallback 3rd party completion loader" for them in the repo, search for "fallback 3rd party" in git logs for examples. A part of the information is given in the next table.

| Executables | Upstream (available versions)                                                              | Path to completion script(s)              | Requires bash-completion |
|:------------|:-------------------------------------------------------------------------------------------|:------------------------------------------|:-------------------------|
| `adb`       | [Android SDK, adb](https://android.googlesource.com/platform/packages/modules/adb/) | [`/adb.bash`](https://android.googlesource.com/platform/packages/modules/adb/+/refs/heads/master/adb.bash) | &#x2B1C; |
| `bat`       | [sharkdp/bat](https://github.com/sharkdp/bat) (> 0.18.1)                                   | [`/assets/completions/bat.bash.in`](https://github.com/sharkdp/bat/blob/master/assets/completions/bat.bash.in)         | &#x2705;                 |
| `bpftool`   | [libbpf/bpftool](https://github.com/libbpf/bpftool) | [`/bash-completion/bpftool`](https://github.com/libbpf/bpftool/blob/master/bash-completion/bpftool) | &#x2705; |
| `dmidecode`,`biosdecode`,`ownership`,`vpidecode` | [dmidecode](https://www.nongnu.org/dmidecode/) (>= 3.6)                      | [`/completion/*`](https://git.savannah.nongnu.org/cgit/dmidecode.git/tree/completion)                  | &#x2B1C;                 |
| `fzf`       | [junegunn/fzf](https://github.com/junegunn/fzf) (>= 0.5.0 (fa5617e0))                      | [`/shell/completion.bash`](https://github.com/junegunn/fzf/blob/master/shell/completion.bash)                  | &#x2B1C;                 |
| `git`       | [git/git](https://github.com/git/git) (>= 1.4.3)                                           | [`/contrib/completion/git-completion.bash`](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) | &#x2B1C;                 |
| `hub`       | [github/hub](https://github.com/github/hub) (>= 1.8.4 eadde0a7)                            | [`/etc/hub.bash_completion.sh`](https://github.com/github/hub/blob/master/etc/hub.bash_completion.sh) | &#x2B1C;                 |
| `make` | [TobiasFaller/custom-makefile-completion](https://github.com/TobiasFaller/custom-makefile-completion) (all) | [/custom-makefile-completion.patch](https://github.com/TobiasFaller/custom-makefile-completion/blob/main/custom-makefile-completion.patch) | &#x2705; |
| `mock`      | [rpm-software-management/mock](https://github.com/rpm-software-management/mock) (> 1.1.0) | [`/mock/etc/bash_completion.d/mock`](https://github.com/rpm-software-management/mock/blob/main/mock/etc/bash_completion.d/mock) | &#x2705; |
| `module`, `ml` | [cea-hpc/modules](https://github.com/cea-hpc/modules) (>= 3.2.7)                        | [`/init/bash_completion.in`](https://github.com/cea-hpc/modules/blob/master/init/bash_completion.in) | &#x2B1C;                 |
| `nmcli`     | [NetworkManager/NetworkManager](https://gitlab.freedesktop.org/NetworkManager/NetworkManager) (>= 0.9.8.0) | [`/src/nmcli/nmcli-completion`](https://gitlab.freedesktop.org/NetworkManager/NetworkManager/-/blob/main/src/nmcli/nmcli-completion) | &#x2705;                 |
| `osslsigncode`| [mtrojnar/osslsigncode](https://github.com/mtrojnar/osslsigncode) (> 2.2) | [`/osslsigncode.bash`](https://github.com/mtrojnar/osslsigncode/blob/master/osslsigncode.bash) | &#x2705;                 |
| `p11-kit`, `trust` | [p11-glue/p11-kit](https://github.com/p11-glue/p11-kit/) (>= 0.23.19)| `/bash-completion/{`[`p11-kit`](https://github.com/p11-glue/p11-kit/tree/master/bash-completion/p11-kit),[`trust`](https://github.com/p11-glue/p11-kit/tree/master/bash-completion/trust)`}` | &#x2705; |
| `reptyr`    | [nelhage/reptyr](https://github.com/nelhage/reptyr) (>= 0.7.0)                             | [`/reptyr.bash`](https://github.com/nelhage/reptyr/blob/master/reptyr.bash) | &#x2B1C;                 |
| `ruby`, etc. | [mernen/completion-ruby](https://github.com/mernen/completion-ruby) | `/completion-*` | &#x2705; |
| `slackpkg`  | [rworkman/slackpkg](https://github.com/rworkman/slackpkg) (>= 15.0.4)                      | [`/files/shell-completion/slackpkg.bash`](https://github.com/rworkman/slackpkg/blob/master/files/shell-completion/slackpkg.bash)   | &#x2705;                 |
| `stunnel`| [mtrojnar/stunnel](https://github.com/mtrojnar/stunnel) (>= 5.62) | [`/tools/stunnel.bash`](https://github.com/mtrojnar/stunnel/blob/master/tools/stunnel.bash) | &#x2705;                 |
| `svn`, various `svn*` | [subversion](https://subversion.apache.org/) (>= 0.12.0) | [`/tools/client-side/bash_completion`](https://svn.apache.org/viewvc/subversion/trunk/tools/client-side/bash_completion?view=markup) | &#x2B1C; |
| `systemctl`, many more | [systemd/systemd](https://github.com/systemd/systemd) (>= 196) | [`/shell-completion/bash`](https://github.com/systemd/systemd/tree/main/shell-completion/bash) | &#x2B1C; |
| `whois`, `mkpasswd`    | [rfc1036/whois](https://github.com/rfc1036/whois) (>= 5.5.16)  | [`/whois.bash`](https://github.com/rfc1036/whois/blob/next/whois.bash), [`/mkpasswd.bash`](https://github.com/rfc1036/whois/blob/next/mkpasswd.bash) | &#x2B1C; (uses `_known_hosts_real` if available) |
| `yum`       | [rpm-software-management/yum](https://github.com/rpm-software-management/yum) (>= 3.2.26)  | [`/etc/yum.bash`](https://github.com/rpm-software-management/yum/blob/master/etc/yum.bash)                 | &#x2B1C;                 |
| (many)      | [Bash-it/bash-it](https://github.com/Bash-it/bash-it) (>= 2010-10-03 (initial commit))     | [`/completion/available/*`](https://github.com/Bash-it/bash-it/tree/master/completion/available)                 | &#x2B1C;                 |
| (many)      | [ohmybash/oh-my-bash](https://github.com/ohmybash/oh-my-bash) (>= 2017-10-10 (e65c390b))   | [`/completions/*`](https://github.com/ohmybash/oh-my-bash/tree/master/completions)                          | &#x2B1C;                 |
| (many)      | [karelzak/util-linux](https://github.com/karelzak/util-linux) (>= 2.23)                    | [`/bash-completion/*`](https://github.com/karelzak/util-linux/tree/master/bash-completion)                      | &#x2B1C;                 |
| (many)      | [rpm-software-management/yum-utils](https://github.com/rpm-software-management/yum-utils) (>= 1.1.24) | [`/yum-utils.bash`](https://github.com/rpm-software-management/yum-utils/blob/master/yum-utils.bash) | &#x2B1C;                  |
| (many) | [OpenSC/OpenSC](https://github.com/OpenSC/OpenSC/) (>= 0.15.0) | `/doc/tools/*` generated from `./{`[`completion-template`](https://github.com/OpenSC/OpenSC/blob/master/doc/tools/completion-template),[`Makefile.am`](https://github.com/OpenSC/OpenSC/blob/master/doc/tools/Makefile.am)`}` | &#x2705; |
| (generator) | [kislyuk/argcomplete](https://github.com/kislyuk/argcomplete) | [`/argcomplete/shell_integration.py`](https://github.com/kislyuk/argcomplete/blob/develop/argcomplete/shell_integration.py), [`/argcomplete/bash_completion.d/python-argcomplete`](https://github.com/kislyuk/argcomplete/blob/develop/argcomplete/bash_completion.d/python-argcomplete)                    | &#x2B1C;                 |

- The checkbox in the last column shows whether the completion script has dependencies on `bash-completion`.
  The *standalone* completion scripts, which don't have dependencies on `bash-completion`, are listed to avoid possible name collisions with `bash-completion`.
  Also, some of the standalone completion scripts are forks of `bash-completions`, so it may be useful for porting fixes in `bash-completion` to these scripts.
- The items with the first column being `(generator)` are automatic generators for completion scripts. They can be considered as an upstream of many automatically-generated completions.

## Fallback 3rd-party completions

The following is a table of fallback 3rd-party completions that the `bash-completion` loader supports. This is maintained to keep the version and dependency information and is not a complete list.

| Executables | Upstream (available versions)                                                              | Path to completion script(s)              | Requires bash-completion |
|:------------|:-------------------------------------------------------------------------------------------|:------------------------------------------|:-------------------------|
| `op`        | [op (1Password)](https://support.1password.com/command-line/) (>= 1.2.0) | N/A (not open source); `op completion bash` outputs | &#x2B1C; |
| (generator, [upstream list](https://github.com/spf13/cobra/blob/main/site/content/projects_using_cobra.md) ([last seen](https://github.com/spf13/cobra/commit/b197a24504fb0c99318ad0f07cb899e6074d315a))) | [spf13/cobra](https://github.com/spf13/cobra) (>= 2015-04-08 (9b2e6822, older than 0.0.5)) | [`/bash_completions.go`](https://github.com/spf13/cobra/blob/master/bash_completions.go), [`/bash_completionsV2.go`](https://github.com/spf13/cobra/blob/master/bash_completionsV2.go)                    | &#x2705;                 |
| (generator, [dependents](https://lib.rs/crates/clap_complete/rev)) | [clap_complete](https://docs.rs/clap_complete) | [`/src/shells/bash.rs`](https://github.com/clap-rs/clap/blob/master/clap_complete/src/shells/bash.rs) | &#x2B1C;                 |
