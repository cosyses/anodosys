# Cosyses extension for Anodosys

This [Anodosys](https://github.com/anodosys/app) extension builds the Cosyses base images and provides the init system they use. The images have [Cosyses](https://github.com/cosyses/app) preinstalled, plus OpenSSH and Tini installed with Cosyses, use Tini as entrypoint and run `cosyses update` on start.

## Installation

```bash
ads extension install cosyses
```

The extension is listed in the public [Anodosys registry](https://github.com/anodosys/registry). Its versions are the tags of this repository; `extension.json` names it and lists what it requires. A new version is released by tagging it (`git tag 1.1.0 && git push origin 1.1.0`), and `ads extension update` installs it.

## Images

| Image | Releases | Base image |
|---|---|---|
| `cosyses/ubuntu` | 16.04, 18.04, 20.04, 22.04, 24.04, 26.04 (`-arm` for 26.04; for 20.04, 22.04, 24.04 built outside this repository) | `ubuntu` |
| `cosyses/alpine` | 3.23, 3.24 (also `-arm` for arm64) | `alpine`, `arm64v8/alpine` |
| `cosyses/debian` | 12, 13 (also `-arm`) | `debian` |
| `cosyses/rhel` | 9, 10 (also `-arm`) | `registry.access.redhat.com/ubi<release>/ubi` |
| `cosyses/fedora` | 44, 45 (also `-arm`) | `fedora` |
| `cosyses/opensuse` | 15.6, 16.0 (also `-arm`) | `opensuse/leap` |

The `-arm` images are built on amd64 under QEMU from the same base images (`<release>-arm` directories with `containerPlatform: linux/arm64`). Docker's containerd image store keeps the platforms of a tag apart, so the arm64 pull does not replace the local amd64 base image. Still, build the images of a release one after the other, never at the same time: on 2027-01-01 a parallel build published `cosyses/ubuntu:26.04` with arm64 content. Check what was published with `docker buildx imagetools inspect --format '{{json .Image.Architecture}}' <image>`.

## Building an image

The Docker Hub password goes into `~/.anodosys/credentials/cosyses/build.json`, outside the repository (copy `credentials/build.json.dist` and `chmod 600` it). Then build and push an image from its release directory:

```sh
cd build/OS/Debian/13
ads build      # fails if the image exists already
ads rebuild    # builds and pushes it again
```

The Ubuntu images install all available package updates while they are built (`apt-get upgrade`), so `ads rebuild` closes known holes in the system packages.

Each release directory only sets the release and the OpenSSH version. The distribution file next to it (`ubuntu.json`, `alpine.json`, `debian.json`, `rhel.json`, `fedora.json`, `opensuse.json`) sets the base and target image; Debian, RHEL, Fedora and openSUSE share `build/OS/linux.json`. To add a release, copy a release directory and change its values. The install script (`script/docker/software/`) installs the latest Cosyses release, so routines the image needs must be released first.

## Docker Hub texts

The short description and overview of each image on Docker Hub are kept in `build/OS/<Distribution>/dockerhub.md` and entered by hand on the repository's General tab on hub.docker.com. The overviews list the tags, so a new or removed release means updating the file and pasting the overview again.

## Container init

`script/docker/cosyses.sh` is the entrypoint. It runs the scripts in `/usr/local/lib/start` in order (fixing bind mount owners, `cosyses update`, the SSH server), then waits, and runs `/usr/local/lib/stop` when the container stops. `started.sh` tells Anodosys when a container is up. In `/usr/local/etc/.anodosys`, `NO_COSYSES_UPDATE` and `NO_SSH_SERVER` turn off the update and the SSH server on start.
