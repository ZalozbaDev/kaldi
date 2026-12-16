FROM debian:12
LABEL maintainer="jtrmal@apptek.com"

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
        patch \
        python-is-python3 && \
    rm -rf /var/lib/apt/lists/*

RUN touch ab
RUN git clone --depth 1 https://github.com/ZalozbaDev/kaldi.git /opt/kaldi #EOL
RUN    cd /opt/kaldi/tools && ./extras/install_openblas.sh  

RUN    cd /opt/kaldi/tools && make -j 5

RUN    cd /opt/kaldi/src && ./configure --shared --mathlib=OPENBLAS 

RUN    cd /opt/kaldi/src && make depend -j $(nproc) && \
       make -j 5 

WORKDIR /opt/kaldi/
