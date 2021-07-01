The following arguments are available for you to use when defining resource configurations.

### :warning: Required

- `hostname` - unique name to identify your server
- `os` - the operating system you want to be installed on the machine automatically
    - `ubuntu/bionic`
    - `centos/centos7`
    - `windows/srv2019std`
    - `windows/srv2019dc`
- `type` - server instance name you want to deploy
    - `s0.d1.small`, `s0.d1.medium`, `s1.c1.small`, `s1.c1.medium`, `s1.c2.medium`, `s1.c2.large`, `d1.c1.small`, `d1.c2.small`, `d1.c3.small`, `d1.c4.small`, `d1.c1.medium`, `d1.c2.medium`, `d1.c3.medium`, `d1.c4.medium`, `d1.c1.large`, `d1.c2.large`, `d1.c3.large`, `d1.c4.large`, `d1.m1.medium`, `d1.m2.medium`, `d1.m3.medium`, `d1.m4.medium`
- `location` - data center location for your server
    - `PHX` - Phoenix, Arizona (USA)
    - `ASH` - Ashburn, Virginia (USA)
    - `CHI` - Chicago, Illinois (USA)
    - `SEA` - Seattle, Washington (USA)
    - `SGP` - Singapore
    - `NLD` - Amsterdam, The Netherlands
- `ssh_keys` - one or more SSH keys because password logins are disabled by default

### Optional

- `description` - up to 250 characters allowed
- `action` - additional actions you want perform on the server 
    - `reboot`
    - `reset`
    - `powered-on`
    - `powered-off`
    - `shutdown`