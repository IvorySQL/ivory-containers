#***************************************************
# Create env builder
#***************************************************
FROM redhat/ubi9:latest AS pg19-builder

ARG PACKAGER
ARG PG_MAJOR
ARG PGADMIN_VER=9.19

RUN ${PACKAGER} -y update --nodocs \
	&& ${PACKAGER} -y install \
		--setopt=skip_missing_names_on_install=False \
		--nodocs \
		glibc-langpack-en \
		bind-utils \
		gettext \
		hostname \
		procps-ng \
		nss_wrapper \
	&& ${PACKAGER} -y clean all ;
RUN ${PACKAGER} -y install --nodocs \
        https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm

RUN rpm -i https://ftp.postgresql.org/pub/pgadmin/pgadmin4/yum/pgadmin4-redhat-repo-2-1.noarch.rpm
RUN ${PACKAGER} -y install --nodocs \
                --setopt=skip_missing_names_on_install=False \
                --setopt=obsoletes=0 \
                pgadmin4-web-${PGADMIN_VER} \
                postgresql${PG_MAJOR}-libs

RUN mkdir -p /usr/lib/python3.9/site-packages \
    && cp -rf /usr/pgadmin4/venv/lib/python3.9/site-packages/* /usr/lib/python3.9/site-packages/ \
    && cp -rp /usr/pgadmin4/web /usr/lib/python3.9/site-packages/pgadmin4-web

# Fix pgadmin4-web RPM packaging bug: the RPM build strips "import config"
# from pgadmin/utils/__init__.py but misses the config.SERVER_MODE reference
# in check_non_admin_shared_servers(), causing NameError when create_app()
# is called from a standalone script (e.g. by ivory-operator). Restore it
# as a lazy function-level import: a module-level import would create a
# circular import (config.py imports env/IS_WIN from pgadmin.utils).
RUN UTILS_PY=/usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/utils/__init__.py \
    && if ! grep -q '^import config$' "${UTILS_PY}"; then \
        sed -i 's/^    if not config\.SERVER_MODE or cli_mode:$/    import config\n    if not config.SERVER_MODE or cli_mode:/' "${UTILS_PY}"; \
    fi

#***************************************************
# Create final image
#***************************************************
FROM redhat/ubi9:latest

ARG PACKAGER
ARG PG_MAJOR

RUN ${PACKAGER} -y install \
        https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm

COPY --from=pg19-builder /usr/lib/python3.9 /usr/lib/python3.9
COPY --from=pg19-builder /usr/bin/python3.9 /usr/bin/python3.9
COPY --from=pg19-builder /usr/lib64/libpython3.9.so.1.0 /usr/lib64/
COPY --from=pg19-builder /usr/lib64/python3.9 /usr/lib64/python3.9

LABEL name="pgadmin4" \
        summary="pgAdmin4 GUI utility" \
        description="Provides GUI for the pgAdmin 4 utility." \
        io.k8s.description="pgadmin4 container" \
        io.k8s.display-name="pgAdmin 4" \
        io.openshift.tags="postgresql,postgres,monitoring,pgadmin4,pgadmin,database,crunchy"

RUN mkdir -p /opt/crunchy/bin /opt/crunchy/conf /var/lib/pgadmin /var/log/pgadmin \
        /certs /run/httpd

# solve circle import for issue
RUN sed -i 's/config.CONFIG_DATABASE_CONNECTION_POOL_SIZE/5/g' /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/model/__init__.py && \
    sed -i 's/config.CONFIG_DATABASE_CONNECTION_MAX_OVERFLOW/100/g' /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/model/__init__.py && \
    sed -i 's/import config//g' /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/model/__init__.py

RUN sed -i 's/config.SHARED_STORAGE/[]/g' /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/utils/__init__.py && \
    sed -i "s|config.STORAGE_DIR|'/var/lib/pgadmin/storage'|g" /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/utils/__init__.py && \
    sed -i 's/config.SERVER_MODE/True/g' /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/utils/__init__.py && \
    sed -i 's/import config//g' /usr/lib/python3.9/site-packages/pgadmin4-web/pgadmin/utils/__init__.py

RUN ${PACKAGER} -y install --nodocs \
                postgresql${PG_MAJOR} \
                mod_ssl \
                python3-gssapi \
                openssl \
                sqlite \
                nss_wrapper \
                python3-mod_wsgi \
		gettext \
		bzip2-libs \
		expat \
		gdbm-libs \
		libffi \
		libtirpc \
		libyaml \
		libzstd \
		lz4 \
		ncurses-libs \
		readline \
		xz-libs \
		zlib \
        && ${PACKAGER} -y clean all

RUN chown -R 2:0 /usr/lib/python3.9/site-packages/pgadmin4-web \
                /var/lib/pgadmin /var/log/pgadmin /certs /etc/httpd /run/httpd \
                /var/log/httpd \
        && chmod -R g=u /usr/lib/python3.9/site-packages/pgadmin4-web \
                /var/lib/pgadmin /var/log/pgadmin /certs /etc/httpd /run/httpd /var/log/httpd \
        && ln -sf /var/lib/pgadmin/config_local.py /usr/lib/python3.9/site-packages/pgadmin4-web/config_local.py \
        && ln -sf /var/lib/pgadmin/pgadmin.conf /etc/httpd/conf.d/pgadmin.conf \
        && ln -sf /usr/bin/python3.9 /usr/bin/python3 \
        && ln -sf /usr/bin/python3.9 /usr/bin/python

# Preserving PGVERSION out of paranoia
ENV LD_LIBRARY_PATH=/usr/pgsql-${PG_MAJOR}/lib
ENV PGROOT="/usr/pgsql-${PG_MAJOR}" PGVERSION="${PG_MAJOR}"

ADD bin/pgadmin4/ /opt/crunchy/bin
ADD bin/common /opt/crunchy/bin
ADD conf/pgadmin4/ /opt/crunchy/conf

RUN cp /opt/crunchy/conf/httpd.conf /etc/httpd/conf/httpd.conf \
        && rm /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/ssl.conf

EXPOSE 5050

# The VOLUME directive must appear after all RUN directives to ensure the proper
# volume permissions are applied when building the image
VOLUME ["/var/lib/pgadmin", "/certs", "/run/httpd"]

# Defines a unique directory name that will be utilized by the nss_wrapper in the UID script
ENV NSS_WRAPPER_SUBDIR="pgadmin"

ENTRYPOINT ["/opt/crunchy/bin/uid_daemon.sh"]

USER 2

CMD ["/opt/crunchy/bin/start-pgadmin4.sh"]
