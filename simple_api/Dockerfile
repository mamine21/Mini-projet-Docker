FROM python:3.11-slim

LABEL maintainer="abbas@docker.com"

WORKDIR /

COPY student_age.py /
COPY requirements.txt /

RUN apt-get update && \
    apt-get install -y \
        gcc \
        python3-dev \
        libsasl2-dev \
        libldap2-dev \
        libssl-dev && \
    rm -rf /var/lib/apt/lists/*

RUN pip3 install --no-cache-dir -r /requirements.txt

VOLUME ["/data"]

EXPOSE 5000

CMD ["python3", "student_age.py"]
