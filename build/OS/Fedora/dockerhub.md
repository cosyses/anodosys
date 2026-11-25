Docker Hub texts of cosyses/fedora (https://hub.docker.com/r/cosyses/fedora), entered by hand on the General tab.

SHORT DESCRIPTION (at most 100 characters):

Fedora base image with Cosyses preinstalled: reproducible install routines

OVERVIEW (everything below the line):
----------------------------------------------------------------------
# Cosyses for Fedora

Fedora with [Cosyses](https://www.cosyses.app) preinstalled: tested, reproducible installation routines for PHP, Nginx, MySQL, Redis, Node.js and more. Instead of `dnf` and `curl` steps in your Dockerfile, install software with one command that works the same way every time. On Fedora, Cosyses covers the stack of a typical PHP web application (Nginx, PHP with the Laravel modules, MySQL, Redis, Node.js, cron, MailCatcher) plus every distribution-independent routine, such as the Composer and npm based tools.

## Tags

| Tag | Architecture |
|---|---|
| `44`, `45` | amd64 |
| `44-arm`, `45-arm` | arm64 |

## Usage

```dockerfile
FROM cosyses/fedora:45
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
- Other distributions: `cosyses/ubuntu`, `cosyses/debian`, `cosyses/rhel`, `cosyses/opensuse`, `cosyses/alpine`
