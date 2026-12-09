Docker Hub texts of cosyses/ubuntu (https://hub.docker.com/r/cosyses/ubuntu), entered by hand on the General tab.

SHORT DESCRIPTION (at most 100 characters):

Ubuntu base image with Cosyses preinstalled: reproducible install routines

OVERVIEW (everything below the line):
----------------------------------------------------------------------
# Cosyses for Ubuntu

Ubuntu with [Cosyses](https://www.cosyses.app) preinstalled: tested, reproducible installation routines for PHP, Nginx, MySQL, Redis, Node.js and 50+ more tools. Instead of `apt-get` and `curl` steps in your Dockerfile, install software with one command that works the same way every time. Ubuntu has the most routines of all distributions.

## Tags

| Tag | Architecture |
|---|---|
| `16.04`, `18.04`, `20.04`, `22.04`, `24.04`, `26.04` | amd64 |
| `20.04-arm`, `22.04-arm`, `24.04-arm`, `26.04-arm` | arm64 |

## Usage

```dockerfile
FROM cosyses/ubuntu:24.04
RUN cosyses PHP 8.4 install.sh --type fpm
RUN cosyses Nginx 1.28
```

`cosyses list` shows the applications available for the release, `cosyses list <Name>` their versions, and `--help` after any command the options of its script. All routines with their versions and releases: [cosyses.app/tools](https://www.cosyses.app/tools).

## What the image does

- The entrypoint is [Tini](https://github.com/krallin/tini). It runs the start scripts in `/usr/local/lib/start`, including those that installed services add, and runs `/usr/local/lib/stop` when the container stops.
- On start it runs `cosyses update` to get the latest Cosyses release, and starts an SSH server.

## Links

- Website: https://www.cosyses.app
- Source: https://github.com/cosyses/app
- Other distributions: `cosyses/debian`, `cosyses/rhel`, `cosyses/fedora`, `cosyses/opensuse`, `cosyses/alpine`
