FROM debian:12
LABEL maintainer="jtrmal@apptek.com"

# docker build -t kaldi-debian12-cpu . --progress=plain

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        g++ \
        gfortran \
        make \
        automake \
        autoconf \
        bzip2 \
        unzip \
        wget \
        sox \
        libtool \
        git \
        python3 \
        zlib1g-dev \
        ca-certificates \
        openjdk-17-jdk \
        patch \
        python-is-python3 && \
    rm -rf /var/lib/apt/lists/*

RUN git clone --depth 1 https://github.com/ZalozbaDev/kaldi.git /opt/kaldi #EOL

RUN    cd /opt/kaldi/tools && ./extras/install_openblas.sh  

RUN    cd /opt/kaldi/tools && make -j 5

# RUN    ls -lah /opt/kaldi/tools/OpenBLAS/install/

RUN    cd /opt/kaldi/src && ./configure --shared --mathlib=OPENBLAS --openblas-root=/opt/kaldi/tools/OpenBLAS/install

RUN    cd /opt/kaldi/src && make depend -j $(nproc) && \
       make -j 5 

RUN mkdir -p /opt/kaldi/tmpdir1
RUN mkdir -p /opt/kaldi/tmpdir2

WORKDIR /opt/kaldi/
