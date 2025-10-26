# Imagem base oficial do PostgreSQL
FROM postgres:16

# Define a localidade para pt_BR.UTF-8
RUN apt-get update && \
    apt-get install -y locales && \
    localedef -i pt_BR -c -f UTF-8 -A /usr/share/locale/locale.alias pt_BR.UTF-8 && \
    rm -rf /var/lib/apt/lists/*

# Define variáveis de ambiente de localidade
ENV LANG=pt_BR.utf8 \
    LANGUAGE=pt_BR:pt \
    LC_ALL=pt_BR.utf8


