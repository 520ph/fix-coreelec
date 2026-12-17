FROM ubuntu:bionic

ARG DEBIAN_FRONTEND=noninteractive
ARG UID=1001
ARG GID=1001

RUN apt-get update \
 && apt-get dist-upgrade -y \
 && apt-get install -y --no-install-recommends locales sudo ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*

RUN locale-gen en_US.UTF-8 \
 && update-locale LANG=en_US.UTF-8 LANGUAGE=en_US:en

ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
    wget bash bc gcc sed patch patchutils tar bzip2 gzip perl gawk gperf zip unzip \
    diffutils texinfo lzop python python3 g++ xfonts-utils xsltproc \
    default-jre-headless libc6-dev libncurses5-dev u-boot-tools xz-utils make file \
    libxml-parser-perl libjson-perl golang-go git openssh-client \
 && rm -rf /var/lib/apt/lists/*

RUN (getent group "${GID}" >/dev/null || groupadd -g "${GID}" builder) \
 && (id -u "${UID}" >/dev/null 2>&1 || useradd -m -u "${UID}" -g "${GID}" -s /bin/bash builder) \
 && BUILDER_USER="$(id -nu "${UID}")" \
 && usermod -aG sudo "${BUILDER_USER}" \
 && echo '%sudo ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

USER ${UID}:${GID}
WORKDIR /work
