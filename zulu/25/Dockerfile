FROM        azul/zulu-openjdk:25-latest

RUN         apt-get update \
            && apt-get install -y --no-install-recommends \
                fontconfig \
                fonts-dejavu-core \
                iproute2 \
                libstdc++6 \
                locales \
                tzdata \
            && sed -i -e 's/# tr_TR.UTF-8 UTF-8/tr_TR.UTF-8 UTF-8/' \
                      -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
            && locale-gen \
            && apt-get clean \
            && rm -rf /var/lib/apt/lists/*

ENV         LANG=tr_TR.UTF-8 \
            LANGUAGE=tr_TR:tr \
            LC_ALL=tr_TR.UTF-8 \
            TZ=Europe/Istanbul

RUN         useradd -m container

USER        container
ENV         USER=container HOME=/home/container
WORKDIR     /home/container

COPY        ./entrypoint.sh /entrypoint.sh
CMD         ["/bin/bash", "/entrypoint.sh"]
