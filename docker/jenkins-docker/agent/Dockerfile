
FROM jenkins/inbound-agent:jdk21

USER root

# Herramientas del sistema
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-venv \
        python3-pip \
        git \
        curl \
        wget \
        unzip \
        ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Entorno Python aislado
RUN python3 -m venv /opt/venv

ENV PATH="/opt/venv/bin:/opt/apache-jmeter-5.5/bin:${PATH}"

RUN pip install --no-cache-dir \
    pytest \
    flask \
    flake8 \
    bandit \
    coverage

# Apache JMeter 5.5
RUN curl -fsSL \
    https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-5.5.tgz \
    -o /tmp/jmeter.tgz && \
    tar -xzf /tmp/jmeter.tgz -C /opt && \
    rm /tmp/jmeter.tgz

# WireMock 2.28.0
RUN mkdir -p /opt/wiremock && \
    curl -fsSL \
    https://repo.maven.apache.org/maven2/com/github/tomakehurst/wiremock-jre8-standalone/2.28.0/wiremock-jre8-standalone-2.28.0.jar \
    -o /opt/wiremock/wiremock.jar

USER jenkins
