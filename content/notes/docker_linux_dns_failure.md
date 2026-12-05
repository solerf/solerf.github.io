+++
title = 'docker dns failure'
date = '2026-03-23T00:34:02+01:00'
draft = false
tags = ['docker', 'linux']
+++

For problems when build image not getting internet connection:

## Docker Daemon DNS

- Example error with `go-alpine` docker build

```shell
[2/3] RUN apk update:
5.359 WARNING: updating and opening https://dl-cdn.alpinelinux.org/alpine/v3.23/main/x86_64/APKINDEX.tar.gz: DNS: transient error (try again later)
```

Just set up a dns config for the docker daemon (I think those are google's dns):
```json
{
    "dns": ["8.8.8.8", "8.8.4.4"]
}
```

at one of those two:
- `$HOME/.docker/daemon.json` (this path does not work for linux)
- `/etc/docker/daemon.json`

> Do not forget to restart the service

## Connman Blacklist

Another problem is `connman` denying internet to `docker`, so `docker` needs to be ignore at `connman` (/etc/connman/main.conf).

The _1st_ is the original line, the _2nd_ is what needs to be added:

```bash
# make sure the general header exists, otherwise add it
[General]

...

#NetworkInterfaceBlacklist = vmnet,vboxnet,virbr,ifb,ve-,vb-,ham,veth
NetworkInterfaceBlacklist = vmnet,vboxnet,virbr,ifb,docker,veth,br-
```

Once done, restart both services:
```bash
sudo sv restart connmand; sudo sv restart docker
```

Sources:

- https://stackoverflow.com/questions/44761246/temporary-failure-in-name-resolution-errno-3-with-docker
- https://medium.com/@gembit.soultan/gitlab-ci-cd-fixing-alpinelinux-temporary-error-ba73b7080ec3
- https://docs.docker.com/engine/daemon/
