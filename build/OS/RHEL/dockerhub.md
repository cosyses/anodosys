Docker Hub texts of cosyses/rhel (https://hub.docker.com/r/cosyses/rhel), entered by hand on the General tab.

SHORT DESCRIPTION (at most 100 characters):

RHEL (UBI) base image with Cosyses preinstalled: reproducible install routines

OVERVIEW (everything below the line):
----------------------------------------------------------------------
# Cosyses for RHEL

The Red Hat Universal Base Image (UBI) with [Cosyses](https://www.cosyses.app) preinstalled: tested, reproducible installation routines for PHP, Nginx, MySQL, Redis, Node.js and more. Instead of `dnf` and `curl` steps in your Dockerfile, install software with one command that works the same way every time. On RHEL, Cosyses covers the stack of a typical PHP web application (Nginx, PHP with the Laravel modules, MySQL, Redis, Node.js, cron, MailCatcher) plus every distribution-independent routine, such as the Composer and npm based tools. The same routines run on AlmaLinux, Rocky Linux and CentOS Stream.

## Tags

| Tag | Architecture |
|---|---|
| `9`, `10` | amd64 |
| `9-arm`, `10-arm` | arm64 |

## Usage

```dockerfile
FROM cosyses/rhel:10
RUN cosyses PHP 8.4 install.sh --type fpm
RUN cosyses Nginx 1.28
```

`cosyses list` shows the applications available for the release, `cosyses list <Name>` their versions, and `--help` after any command the options of its script. All routines with their versions and releases: [cosyses.app/tools](https://www.cosyses.app/tools).

## What the image does

- The entrypoint is [Tini](https://github.com/krallin/tini). It runs the start scripts in `/usr/local/lib/start`, including those that installed services add, and runs `/usr/local/lib/stop` when the container stops.
- On start it runs `cosyses update` to get the latest Cosyses release, and starts an SSH server.
- PHP comes from Remi's repository. The UBI repositories have no `rsvg-convert`, so there is no Librsvg routine for this image.

## Links

- Website: https://www.cosyses.app
- Source: https://github.com/cosyses/app
- Other distributions: `cosyses/ubuntu`, `cosyses/debian`, `cosyses/fedora`, `cosyses/opensuse`, `cosyses/alpine`
