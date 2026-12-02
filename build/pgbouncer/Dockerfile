FROM redhat/ubi9:latest AS builder

ARG PGBOUNCER_VER

RUN dnf install -y --allowerasing \
		gcc \
		make \
		autoconf \
		automake \
		libtool \
		m4 \
		libevent-devel \
		openssl-devel \
		pkgconf-pkg-config \
		curl \
		tar \
	&& dnf -y clean all

RUN PGBOUNCER_TAG="pgbouncer_$(echo "${PGBOUNCER_VER}" | tr . _)" \
	&& curl -fsSL -o /tmp/pgbouncer.tar.gz \
		"https://github.com/pgbouncer/pgbouncer/archive/refs/tags/${PGBOUNCER_TAG}.tar.gz" \
	&& tar -xzf /tmp/pgbouncer.tar.gz -C /tmp \
	&& cd "/tmp/pgbouncer-${PGBOUNCER_TAG}" \
	&& ./autogen.sh \
	&& ./configure --prefix=/usr/local \
	&& sed -i 's|^SUBDIRS = .*|SUBDIRS = src|' Makefile \
	&& sed -i '/pgbouncer\.1/d' Makefile \
	&& make -j"$(nproc)" \
	&& make install

FROM redhat/ubi9:latest

ARG PACKAGER
ARG PG_MAJOR

LABEL name="pgbouncer" \
	summary="Lightweight connection pooler for ivory" \
	description="The aim of pgbouncer is to lower the performance impact of opening new connections to PostgreSQL; clients connect through this service. It offers session, transaction and statement pooling." \
	io.k8s.description="pgBouncer" \
	io.k8s.display-name="pgBouncer" \
	io.openshift.tags="postgresql,postgres,pooling,pgbouncer,database,ivory,ivorysql"

RUN ${PACKAGER} -y install \
		libevent \
		openssl-libs \
		nss_wrapper \
		gettext \
	&& ${PACKAGER} -y clean all

COPY --from=builder /usr/local/bin/pgbouncer /usr/local/bin/pgbouncer

ENV PGVERSION="${PG_MAJOR}"

RUN mkdir -p /opt/crunchy/bin /opt/crunchy/conf /pgconf

ADD bin/pgbouncer /opt/crunchy/bin
ADD bin/common /opt/crunchy/bin
ADD conf/pgbouncer /opt/crunchy/conf

RUN chown -R 2:0 /opt/crunchy /pgconf && \
	chmod -R g=u /opt/crunchy /pgconf

EXPOSE 6432

# The VOLUME directive must appear after all RUN directives to ensure the proper
# volume permissions are applied when building the image
VOLUME ["/pgconf"]

# Defines a unique directory name that will be utilized by the nss_wrapper in the UID script
ENV NSS_WRAPPER_SUBDIR="pgbouncer"

ENTRYPOINT ["/opt/crunchy/bin/uid_daemon.sh"]

USER 2

CMD ["/opt/crunchy/bin/start.sh"]
