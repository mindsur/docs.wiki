# LXC cheat sheet
`lxc-ls           # List existing containers`


# Create container
## Method1 : Download Images

`lxc-create -n cent-lxc1 -t download -- -d centos -r 7 -a amd64`

`lxc-create -t download -n container1 -- -d ubuntu -r trusty -a amd64`

Method2 : create image from repo

`ls /usr/share/lxc/templates/`

lxc-alpine    lxc-archlinux  lxc-centos  lxc-debian    lxc-fedora  lxc-openmandriva  lxc-oracle  lxc-sshd    lxc-ubuntu-cloud
lxc-altlinux  lxc-busybox    lxc-cirros  lxc-download  lxc-gentoo  lxc-opensuse      lxc-plamo   lxc-ubuntu

`lxc-create -n centos7 -t centos -- --release 7`

`lxc-create -t ubuntu -n test01`

`lxc-create -n web01 -t download -- -d centos -r 7 -a amd64`


## Note: all commands take -n  as parameter to specify the container 
`lxc-start`        # Start and attach

`lxc-start -d`     # Start in background

`lxc-console`      # Attach to running container

`lxc-stop`

`lxc-clone <source> <target>`

`lxc-create -t <template> -f <config file>`

`lxc-destroy`

`lxc-execute -n <name> -- <command>`  # Run command in new container

`lxc-attach  -n <name> -- <command>`  # Run command in running container

`lxc-monitor`    # Monitor containers for state changes

`lxc-wait`       # Wait for a state change

`lxc-info`       # Give details on a container

`lxc-freeze`

`lxc-unfreeze`

`lxc-netstat`

`lxc-ps`