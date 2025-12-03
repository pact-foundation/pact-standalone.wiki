_TL;DR_ - `apk --no-cache add gcompat libc6-compat`

Replace your entrypoint to other pact standalone commands, or adjust the Dockerfiles to suit your needs.

Be sure to let us know what cool stuff you get up to

`x86_64` 

```Dockerfile
FROM alpine:latest

WORKDIR ../

ENV TARGET_ARCH=x86_64
ENV PACT_VERSION=2.0.0

RUN apk --no-cache add gcompat libc6-compat
RUN wget -q https://github.com/pact-foundation/pact-ruby-standalone/releases/download/v${PACT_VERSION}/pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && tar xzf pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && rm -rf pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && ln -s /pact/bin/* /usr/local/bin

ENTRYPOINT ["pact-mock-service"]
```

arm64 / aarch64

```Dockerfile
FROM arm64v8/alpine

WORKDIR ../

ENV TARGET_ARCH=arm64
ENV PACT_VERSION=2.0.0

RUN apk --no-cache add gcompat libc6-compat
RUN wget -q https://github.com/pact-foundation/pact-ruby-standalone/releases/download/v${PACT_VERSION}/pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && tar xzf pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && rm -rf pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && ln -s /pact/bin/* /usr/local/bin

ENTRYPOINT ["pact-mock-service"]
```

x86_64 users can install replace `libc6-compat` with `glibc` directly, but gcompat is [recommended](https://wiki.alpinelinux.org/wiki/Running_glibc_programs) on Alpine's website.

```Dockerfile
FROM alpine:latest

WORKDIR ../

ENV TARGET_ARCH=x86_64
ENV PACT_VERSION=2.0.0
ENV GLIBC_VERSION=2.35-r0

RUN apk --no-cache add gcompat bash \
     && wget -O /etc/apk/keys/sgerrand.rsa.pub -q https://alpine-pkgs.sgerrand.com/sgerrand.rsa.pub \
     && wget -q https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-${GLIBC_VERSION}.apk \
     && apk --no-cache --force-overwrite add glibc-${GLIBC_VERSION}.apk

RUN wget -q https://github.com/pact-foundation/pact-ruby-standalone/releases/download/v${PACT_VERSION}/pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && tar xzf pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && rm -rf pact-${PACT_VERSION}-linux-${TARGET_ARCH}.tar.gz \
     && ln -s /pact/bin/* /usr/local/bin

ENTRYPOINT ["pact-mock-service"]
```

Note: Versions prior to v2.3.0 require bash

### error while loading shared libraries: libcrypt.so.1: cannot open shared object file: No such file or directory

This error occurs because the bundled Ruby, on Linux, is built against `libcrypt.so.1`, and you're on a distro that has moved to `libcrypt.so.2`.

To fix, install the `libxcrypt-compact` that corresponds with your distro:

- **CentOS** / **RHEL** / **Fedora** - `sudo dnf install libxcrypt-compat`
- **Arch Linux** - `sudo pacman -S libxcrypt-compat`
- Others - search your package manager for a package that provides `libcrypt.so.1`